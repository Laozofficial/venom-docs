# AI Workflows and Networks

- [Introduction](#introduction)
- [Workflows](#workflows)
    - [Writing a Workflow](#writing-a-workflow)
    - [Steps](#steps)
    - [What a Step Is Given](#what-a-step-is-given)
    - [Agents, Tools and Workflows as Steps](#agents-tools-and-workflows-as-steps)
- [Arranging Steps](#arranging-steps)
    - [One After Another](#one-after-another)
    - [Side by Side](#side-by-side)
    - [Branches](#branches)
    - [Once per Item](#once-per-item)
    - [Loops](#loops)
    - [Workflows Inside Workflows](#workflows-inside-workflows)
- [Checking Input and Output](#checking-input-and-output)
- [Retries](#retries)
- [The Run](#the-run)
    - [When a Step Fails](#when-a-step-fails)
- [Suspend and Resume](#suspend-and-resume)
    - [Waiting for a Person](#waiting-for-a-person)
    - [Where Runs Are Kept](#where-runs-are-kept)
    - [Agent Steps That Need a Yes](#agent-steps-that-need-a-yes)
- [Streaming a Workflow](#streaming-a-workflow)
- [A Workflow as a Tool](#a-workflow-as-a-tool)
- [Networks](#networks)
    - [Writing a Network](#writing-a-network)
    - [What the Supervisor Does](#what-the-supervisor-does)
    - [Network Settings](#network-settings)
    - [Routers or Networks](#routers-or-networks)
- [Events](#events)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

An [agent](/docs/{{version}}/ai) decides its own next move: the model reads the message and chooses
which tool to call. That is right when you cannot know the moves in advance. Often you can. A
refund is always "find the order, ask a manager if it is large, refund it, tell the customer". A
workflow is that list of moves, written in code, where each step receives what the step before it
returned.

A step can be a plain function, an agent, a tool, or a whole other workflow. Steps run one after
another, side by side, once per item of a list, in a loop, or down one branch of several. A step
can stop the run to wait for a person, and the run is saved as plain JSON so it can be picked up
days later, by another request or another process.

When you cannot write the moves down but you do know who can do the work, use a
[network](#networks): a supervisor model hands pieces of a task to your agents, workflows and
tools until the task is done.

<a name="workflows"></a>
## Workflows

<a name="writing-a-workflow"></a>
### Writing a Workflow

The `make:workflow` command writes a workflow to `app/Ai/Workflows`, with comments that explain
each part:

```shell
venom make:workflow Refund
```

A workflow is a class with a `define()` method that lists its steps:

```python
from venom_ai import Workflow, step
from app.Models import Order


@step
def findOrder(data):
    """Look the order up."""
    order = Order.where('number', data['order']).firstOrFail()

    return {'order': order.number, 'total': order.total}


@step
def addFee(data):
    return {**data, 'total': data['total'] + 50}


class RefundWorkflow(Workflow):
    description = 'Refund an order.'

    def define(this):
        this.then(findOrder).then(addFee)
```

`start()` runs it and returns the run:

```python
run = RefundWorkflow().start({'order': '1042'})

run.status   # 'success'
run.output   # {'order': '1042', 'total': 45050}
```

A workflow's name is its class name without `Workflow`, with a lower case first letter:
`RefundWorkflow` is `refund`. Set `name` to change it. For a quick workflow you do not need a
class at all:

```python
run = Workflow('refund').then(findOrder).then(addFee).start({'order': '1042'})
```

<a name="steps"></a>
### Steps

`@step` turns a function into a step. It is still a function, so you can call it and test it on
its own. Its name is the function's name, and every step in a workflow needs its own:

```python
@step(retries=2, name='lookUp')
def findOrder(data):
    ...
```

| Argument | Meaning |
| --- | --- |
| `name` | The step's name in the run. The function's name by default. |
| `description` | What it does. The first line of the docstring by default. |
| `input`, `output` | What it takes and returns, [checked](#checking-input-and-output) when set. |
| `retries`, `retryDelay` | How often it is [tried again](#retries) when it raises, and the seconds between tries. |

A step can also be a class. Write `handle()`:

```python
from venom_ai import Step


class Double(Step):
    retries = 1

    def handle(this, data):
        return data * 2
```

A class step's name is its class name with a lower case first letter: `double`. A lambda can be a
step when you give it a name, and `map()` reshapes the data between two steps without one:

```python
Workflow('sums').then(Double).then(lambda data: data + 1, name='addOne').map(lambda data: {'answer': data})
```

To use one step twice in a workflow, give the second one another name with `called()`:

```python
this.then(addFee).then(addFee.called('addFeeAgain'))
```

> [!NOTE]
> A run is saved as JSON, so what a step returns is kept as plain data: a dataclass becomes a
> dict, a tuple a list. Return text, numbers, lists and dicts, and look models up again in the
> step that needs them.

<a name="what-a-step-is-given"></a>
### What a Step Is Given

A step that names a second input, `flow`, is given the run around it:

```python
@step
def notify(data, flow):
    flow.state['notified'] = True
    user = flow.context['user']
    order = flow.result('findOrder')

    return {**data, 'sentTo': user.email}
```

| On `flow` | What it holds |
| --- | --- |
| `flow.state` | A dict every step of the run shares, saved with the run. Keep it plain. |
| `flow.context` | What the workflow was given with `using()`. Not saved. |
| `flow.input` | What the workflow was started with. |
| `flow.result('name')` | What an earlier step returned. |
| `flow.attempt` | 1 on the first try, 2 on the first [retry](#retries). |
| `flow.iteration` | In a [loop](#loops), which round this is, from 1. |
| `flow.index` | In [foreach](#once-per-item), the position of this item. |
| `flow.suspend(payload)` | Stop and [wait for a person](#waiting-for-a-person). |
| `flow.resumed`, `flow.resumeData` | Whether the step is running again after it waited, and what it was resumed with. |
| `flow.memo` | A dict kept with the step while it waits and given back when it is resumed. |
| `flow.runId`, `flow.step`, `flow.path` | The run's id, the step's name, and where it is in the run. |

`using()` gives every step what the request is about, such as the signed-in user. Agent and tool
steps receive it as their [context](/docs/{{version}}/ai#who-is-asking):

```python
run = RefundWorkflow().using(user=request.user()).start({'order': '1042'})
```

<a name="agents-tools-and-workflows-as-steps"></a>
### Agents, Tools and Workflows as Steps

List an agent, a tool or another workflow where you would list a step:

```python
class RefundWorkflow(Workflow):
    def define(this):
        this.then(findOrder).then(refundOrder).then(SummaryAgent)
```

An agent step sends what it receives as the prompt (a dict or a list is sent as JSON) and returns
the agent's text, or `response.data` when the agent has a
[schema](/docs/{{version}}/ai#structured-answers). To write the prompt yourself, wrap the agent in
`AgentStep`:

```python
from venom_ai import AgentStep

this.then(AgentStep(SummaryAgent, prompt=lambda data: 'Summarise order ' + data['order'], retries=1))
```

A tool step receives the tool's arguments as a dict and returns what the tool returns. Your code
already decided the tool runs, so a tool marked `writes=True` is not held for the user's yes. In
[sandbox mode](/docs/{{version}}/ai#sandbox-mode) it returns its `sample` instead. Wrap a tool in
`ToolStep` to name it: `ToolStep(refundOrder, name='refund')`.

The tokens agent steps use are added up in `run.usage`.

<a name="arranging-steps"></a>
## Arranging Steps

<a name="one-after-another"></a>
### One After Another

`then()` runs a step next. It receives what the step before it returned; the first step receives
what the workflow was started with.

```python
this.then(findOrder).then(addFee).then(notify)
```

<a name="side-by-side"></a>
### Side by Side

`parallel()` runs several steps at the same time, each with the same input. The next step
receives a dict of their outputs, by step name:

```python
@step
def summarise(data):
    return f"{data['checkStock']} and {data['checkCredit']}"


this.then(findOrder).parallel([checkStock, checkCredit]).then(summarise)
```

When one of them fails, the others still finish, so their work is kept for a
[retry](#when-a-step-fails).

<a name="branches"></a>
### Branches

`branch()` runs the step of the first case whose condition is true. A condition receives the data,
and `flow` too if it names it:

```python
this.then(findOrder).branch([
    (lambda data: data['total'] > 100000, askManager),
    (lambda data, flow: data['total'] > flow.input['limit'], review),
], otherwise=refundNow)
```

With no case true and no `otherwise`, the data passes through unchanged. A run that is
[resumed](#suspend-and-resume) takes the branch it took the first time, even when the data or the
state has changed since.

<a name="once-per-item"></a>
### Once per Item

`foreach()` runs a step once for every item of the list the step before it returned, and the next
step receives the list of outputs, in the same order:

```python
@step
def label(item, flow):
    return f'{flow.index}: {item}'


this.then(listItems).foreach(label, concurrency=4)
```

`concurrency` is how many items run at once (at most 8). Given something that is not a list, the
step fails and says so.

<a name="loops"></a>
### Loops

`dountil()` runs a step, then again until the condition is true. `dowhile()` runs it again for as
long as the condition is true. Each round receives what the round before it returned:

```python
@step
def checkPayment(data, flow):
    return {**data, 'paid': Payment.isPaid(data['reference']), 'round': flow.iteration}


this.dountil(checkPayment, lambda data: data['paid'], maxLoops=20)
```

A loop that goes round `maxLoops` times (100 by default) fails the run, so a condition that is
never met cannot run forever. `sleep(seconds)` waits between two steps:
`this.then(sendReminder).sleep(60).then(checkReply)`.

<a name="workflows-inside-workflows"></a>
### Workflows Inside Workflows

A workflow can be a step of another. Its steps appear in the run under its name, as
`pricing.findOrder`:

```python
class PricingWorkflow(Workflow):
    def define(this):
        this.then(findOrder).then(addFee)


class RefundWorkflow(Workflow):
    def define(this):
        this.then(PricingWorkflow).then(refundOrder)
```

`PricingWorkflow().asStep('prices')` uses it under another name. A step inside a nested workflow
that suspends is resumed in its place, like any other.

<a name="checking-input-and-output"></a>
## Checking Input and Output

Give a workflow or a step an `input` or `output` and it is checked as the run goes. Use the same
shapes as an agent's [schema](/docs/{{version}}/ai#structured-answers): a dataclass, a
`TypedDict` or a JSON Schema dict.

```python
class RefundWorkflow(Workflow):
    input = {
        'type': 'object',
        'properties': {'order': {'type': 'string'}, 'reason': {'type': 'string'}},
        'required': ['order'],
    }
    output = {'type': 'object', 'required': ['refunded']}

    def define(this):
        this.then(findOrder).then(refundOrder)
```

Input that does not fit fails the run before any step runs, with a reason such as `The input of
refund is not valid: order is required.` A step's input is checked before it runs, and its output
after.

<a name="retries"></a>
## Retries

A step that raises can be tried again. Set `retries` on the step, or on the workflow for every step
that does not set its own:

```python
@step(retries=3, retryDelay=2)
def chargeCard(data):
    return Payments.charge(data['card'], data['total'])


class CheckoutWorkflow(Workflow):
    retries = 1        # every other step: one more try
    retryDelay = 0.5

    def define(this):
        this.then(reserveStock).then(chargeCard)
```

`flow.attempt` tells a step which try it is on. Only a step that raises is tried again: input or
output that does not fit its schema fails at once, since trying again would not change it.

<a name="the-run"></a>
## The Run

`start()` returns a `WorkflowRun`:

| On the run | What it holds |
| --- | --- |
| `run.id` | The run's id. Keep it to [resume](#suspend-and-resume) the run later. |
| `run.status` | `'success'`, `'failed'` or `'suspended'`. Also `run.succeeded`, `run.failed`, `run.suspended`. |
| `run.output` | What the last step returned. |
| `run.steps` | What every step did, by name: a `StepResult` each. |
| `run.result('name')` | What one step returned. |
| `run.state` | The dict the steps shared. |
| `run.error`, `run.failedStep` | Why it failed, and where. |
| `run.suspendPayload`, `run.suspendedSteps` | What a waiting step asked, and which steps wait. |
| `run.usage` | The tokens agent steps used. |
| `run.toDict()` | The whole run as plain data, ready for `json.dumps`. |

Each `StepResult` has a `status`, its `output`, its `error`, how many `attempts` it took, the
`payload` it suspended with, and for a loop, its `iterations`:

```python
run.steps['findOrder'].status     # 'success'
run.steps['chargeCard'].attempts  # 2
```

<a name="when-a-step-fails"></a>
### When a Step Fails

A step that raises after its retries fails the run. Later steps do not run, and `start()` does not
raise: the run says what happened.

```python
run = CheckoutWorkflow().start({'order': '1042'})

if run.failed:
    logger('Checkout failed', {'step': run.failedStep, 'error': run.error})
```

To raise instead, call `throw()`. It raises `WorkflowFailed`, which carries the run and the step,
and returns the run when nothing failed:

```python
run = CheckoutWorkflow().start({'order': '1042'}).throw()
```

`run.retry()` runs a failed run again from the step that failed. The steps that succeeded are not
run again; they give back what they returned the first time.

<a name="suspend-and-resume"></a>
## Suspend and Resume

<a name="waiting-for-a-person"></a>
### Waiting for a Person

A step can stop the run to wait for something only a person can give: a manager's approval, a
missing address, a second look. `flow.suspend()` stops the run with a payload, which is what you
show the person:

```python
@step
def askManager(data, flow):
    if data['total'] > 100000 and not flow.resumed:
        flow.suspend({'question': 'Refund order ' + data['order'] + '?', 'total': data['total']})

    return {**data, 'approved': flow.resumeData['approved'] if flow.resumed else True}


class RefundWorkflow(Workflow):
    def define(this):
        this.then(findOrder).then(askManager).then(refundOrder)
```

```python
run = RefundWorkflow().start({'order': '1042'})

run.status          # 'suspended'
run.suspendPayload  # {'question': 'Refund order 1042?', 'total': 150000}
run.id              # keep this
```

The run is saved. In another request, resume it by its id with the person's answer. The waiting
step runs again from its start, with `flow.resumed` set to `True` and the answer in
`flow.resumeData`. The steps before it are not run again:

```python
class RefundApprovalController(Controller):
    def update(this, request, runId):
        run = RefundWorkflow().using(user=request.user()).resume(runId, {'approved': request.boolean('approved')})

        return {'status': run.status, 'output': run.output}
```

A resumed step can suspend again, for a second question. When several steps wait at once (two
side by side, or several items of a `foreach`), name the one you resume:
`resume(runId, data, step='askManager')`. `RefundWorkflow().find(runId)` loads a saved run without
resuming it, and a loaded run has its own `resume()`. `forget(runId)` deletes a saved run.

> [!NOTE]
> What `using()` was given is not saved with the run. Pass it again when you resume.

`flow.memo` is a dict the step can fill before it suspends, and it is given back when the step is
resumed. Use it for what the step worked out the first time and should not work out again.

<a name="where-runs-are-kept"></a>
### Where Runs Are Kept

A run that suspends is always saved. A finished run is saved only when you call `run.save()`.
Runs are kept in a store, set in `config/ai.py`:

```python
'workflows': {
    'store': 'file',                              # or 'memory'
    'path': 'storage/framework/ai/workflows',
},
```

| Store | Where |
| --- | --- |
| `memory` | In the process, gone when it ends. The default, for tests and scripts. |
| `file` | One JSON file per run in `path`. |

A workflow can name its own store with `store`:

```python
from venom_ai import FileRunStore, MemoryRunStore


class RefundWorkflow(Workflow):
    store = FileRunStore('storage/app/refunds')
```

To keep runs anywhere else, a database table or Redis, extend `RunStore` and write its three
methods. A snapshot is a dict of plain data, so `json.dumps` can always write it:

```python
import json

from venom import DB
from venom_ai import RunStore


class DatabaseRunStore(RunStore):
    def load(this, runId):
        row = DB.table('workflow_runs').where('id', runId).first()

        return json.loads(row['snapshot']) if row else None

    def save(this, runId, snapshot):
        DB.table('workflow_runs').updateOrInsert({'id': runId}, {'snapshot': json.dumps(snapshot)})

    def forget(this, runId):
        DB.table('workflow_runs').where('id', runId).delete()
```

<a name="agent-steps-that-need-a-yes"></a>
### Agent Steps That Need a Yes

When an agent step calls a tool that [changes something](/docs/{{version}}/ai#tools-that-change-something),
the agent stops for the user's yes, and so does the run. The payload lists the actions:

```python
run.suspendPayload   # {'confirm': [{'tool': 'refundOrder', ...}], 'text': 'Shall I refund order 1042?'}

RefundWorkflow().resume(run.id, True)                                       # run the action
RefundWorkflow().resume(run.id, {'confirm': False, 'reason': 'Too late.'})  # decline it
```

<a name="streaming-a-workflow"></a>
## Streaming a Workflow

`stream()` runs the workflow and yields what happens as it happens. The last event is `done`, and
carries the run:

```python
for event in RefundWorkflow().stream({'order': '1042'}):
    if event.type == 'step_done':
        print(event.step, event.output)
```

| `event.type` | Meaning | Carries |
| --- | --- | --- |
| `start` | The run began or was resumed. | `event.run` |
| `step_start` | A step is about to run. | `event.step`, `event.path` |
| `step_done` | It returned. | `event.output` |
| `step_retry` | It raised and is about to be tried again. | `event.error`, `event.attempt` |
| `step_failed` | It failed for good. | `event.error` |
| `step_suspended` | It is waiting. | `event.payload` |
| `text` | A piece of an agent step's answer, as it is written. | `event.text` |
| `suspended` | The run stopped to wait. | `event.run` |
| `done` | The run is over for now, whatever its status. | `event.run` |

`event.path` says where a step is: `notify`, `label[2]` for an item of a `foreach`, `checkPayment#3`
for a round of a loop, `pricing.findOrder` inside a nested workflow.

Events have the same `toDict()` as an agent's, so `streamResponse()` sends a workflow's progress to
the browser too. `streamResume()` resumes a run as a stream:

```python
from venom_ai.venom import streamResponse


class RefundController(Controller):
    def store(this, request):
        return streamResponse(RefundWorkflow().stream({'order': request.input('order')}))

    def approve(this, request, runId):
        return streamResponse(RefundWorkflow().streamResume(runId, {'approved': True}))
```

<a name="a-workflow-as-a-tool"></a>
## A Workflow as a Tool

List a workflow among an agent's tools, and the agent can run it. The tool is named `run_` and the
workflow's name, its description is the workflow's `description`, and its arguments are the
workflow's `input`:

```python
class PricingWorkflow(Workflow):
    description = 'Work out what an order costs with fees.'
    input = {'type': 'object', 'properties': {'order': {'type': 'string'}}, 'required': ['order']}

    def define(this):
        this.then(findOrder).then(addFee)


class SupportAgent(Agent):
    tools = [PricingWorkflow]   # the model sees run_pricing
```

The agent is given the output. When the workflow fails, the agent is told why. When it suspends,
the agent is told plainly that it is waiting for a person and is not done, with the run's id.
`PricingWorkflow().asTool()` makes the tool yourself.

<a name="networks"></a>
## Networks

<a name="writing-a-network"></a>
### Writing a Network

A network finishes a task by handing parts of it to a team. A supervisor (a model) reads the task,
hands a piece to an agent, a workflow or a tool, reads what came back, and decides what is next,
until the task is done or it reaches its step limit:

```python
from venom_ai import Network


class Operations(Network):
    instructions = 'Finish the task with as few hand-offs as you can.'
    agents = [ResearchAgent, WriterAgent]
    workflows = [PublishWorkflow]
    tools = [todayDate]
```

```python
response = Operations().using(user=request.user()).prompt('Write a short post on our new delivery times and publish it.')

response.text          # the supervisor's final answer
response.delegations   # who was given what, in order
```

The response is an [`AgentResponse`](/docs/{{version}}/ai#the-response) with one more field,
`delegations`. Each `Delegation` has the member's `kind` (`'agent'`, `'workflow'` or `'tool'`),
its name as `member`, the `task` it was given, the `result` that came back, and whether it
`failed`.

A network has the same `prompt()`, `stream()`, `using()` and `conversation()` as an agent. With
`conversation()`, the supervisor remembers earlier tasks, so a follow-up can build on them.

<a name="what-the-supervisor-does"></a>
### What the Supervisor Does

Every member is a tool to the supervisor. An agent becomes `agent_` and its name, taking one
argument, `task`: the supervisor writes everything the member needs into it, because a member
sees only that, never the conversation. A workflow becomes `run_` and its name, and a tool stays
itself. The supervisor reads each member's `description` (for an agent, the first line of its
docstring when it has none), so describe each one in a sentence:

```python
class ResearchAgent(Agent):
    description = 'Finds facts about our deliveries.'
```

A member agent does its whole job, its own tools included, and its tokens are added to the
response's `usage`. What `using()` was given reaches every member.

A member agent that calls a tool needing the user's yes does not get it inside a hand-off: the
action is left undone and the supervisor is told it is waiting. A tool of the network's own marked
`writes=True` waits for the user as it would on an agent, so `confirm()` and `reject()` work as
they do on an agent, with `conversation()`.

<a name="network-settings"></a>
### Network Settings

| Setting | Meaning |
| --- | --- |
| `agents`, `workflows`, `tools` | The members. |
| `instructions` | Extra guidance for the supervisor, added to its own rules. |
| `provider`, `model` | What the supervisor runs on. Empty means the defaults. |
| `maxSteps = 8` | How many times the supervisor may think before it must answer. |
| `answerAtStepLimit = True` | At the limit, ask for its best answer. `False` raises `MaxStepsExceeded`. |
| `maxDelegations` | The most hand-offs one task may make. After that the supervisor is told to answer. |
| `inputGuardrails`, `outputGuardrails`, `blockedAnswer` | [Guardrails](/docs/{{version}}/ai-guardrails) on the task and on the final answer. |

<a name="routers-or-networks"></a>
### Routers or Networks

A [router](/docs/{{version}}/ai#routers) sends one message to one agent and is done: one routing
decision, often with no model call at all. A network keeps going, and every step is a model call.
Use a router for a help desk, where each message belongs to one agent. Use a network for a task
that takes several members in turn.

<a name="events"></a>
## Events

[`Ai.listen()`](/docs/{{version}}/ai#events) is told about workflows and networks too:

| Name | When | Details |
| --- | --- | --- |
| `workflow_start`, `workflow_done` | A run began, and is over for now. | `workflow`, `run`, `event` |
| `workflow_step_start`, `workflow_step_done` | A step began and returned. | `workflow`, `run`, `event` |
| `workflow_step_retry`, `workflow_step_failed` | A step raised. | `workflow`, `run`, `event` |
| `workflow_step_suspended`, `workflow_suspended` | A step, and so the run, is waiting. | `workflow`, `run`, `event` |
| `delegated` | A network's supervisor handed work to a member. | `network`, `delegation` |

<a name="testing"></a>
## Testing

A workflow with only function steps needs no fake at all: call `start()` and look at the run. For
agent steps and networks, script the model with [`Ai.fake()`](/docs/{{version}}/ai#testing) as
you would for an agent. `retryDelay` and `sleep()` wait through `Ai.sleep`, which a test can
replace so nothing really waits:

```python
from venom_ai import Ai, MemoryRunStore


class RefundWorkflowTest(TestCase):
    def setUp(this):
        super().setUp()
        Ai.restore()
        Ai.preventStrayRequests()
        Ai.sleep = lambda seconds: None

    def test_a_large_refund_waits_for_a_manager(this):
        workflow = RefundWorkflow(store=MemoryRunStore())

        run = workflow.start({'order': '1042'})
        assert run.suspended
        assert run.suspendPayload['question'] == 'Refund order 1042?'

        finished = workflow.resume(run.id, {'approved': True})
        assert finished.succeeded
        assert finished.steps['refundOrder'].status == 'success'
```

A network's supervisor and its member agents share one fake. Answer from a function that looks at
who is asking, so each has its own script:

```python
def answer(request):
    if 'supervisor of a team' in request.instructions:
        return supervisorAnswers.pop(0)

    return 'Deliveries now take 2 days.'


fake = Ai.fake(answer)
```
