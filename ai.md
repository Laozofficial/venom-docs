# AI Agents

- [Introduction](#introduction)
- [Installation](#installation)
    - [Configuration](#configuration)
- [Your First Agent](#your-first-agent)
    - [One-Line Calls](#one-line-calls)
    - [The Response](#the-response)
- [Tools](#tools)
    - [Function Tools](#function-tools)
    - [Class Tools](#class-tools)
    - [When a Tool Fails](#when-a-tool-fails)
    - [Who Is Asking](#who-is-asking)
    - [Tools That Change Something](#tools-that-change-something)
    - [Permissions](#permissions)
- [Structured Answers](#structured-answers)
- [Streaming](#streaming)
- [Conversations](#conversations)
- [Images](#images)
    - [One Uploaded Image](#one-uploaded-image)
    - [Several Uploaded Images](#several-uploaded-images)
    - [Keeping the Pictures](#keeping-the-pictures)
- [Grounded Answers](#grounded-answers)
- [Guardrails](#guardrails)
- [Several Agents](#several-agents)
    - [Routers](#routers)
    - [Agents as Tools](#agents-as-tools)
- [Providers](#providers)
    - [Choosing a Provider and a Model](#choosing-a-provider-and-a-model)
    - [Provider and Model in One Name](#provider-and-model-in-one-name)
    - [Groq, Mistral, OpenRouter, Ollama and Others](#openai-compatible-servers)
    - [Gemini](#gemini)
    - [Failover](#failover)
    - [Provider Options](#provider-options)
    - [Adding a Provider](#adding-a-provider)
- [Running on the Queue](#running-on-the-queue)
- [Limits and Errors](#limits-and-errors)
- [Events](#events)
- [Testing](#testing)
- [Evals](#evals)
- [Sandbox Mode](#sandbox-mode)

<a name="introduction"></a>
## Introduction

An agent is a model that has been given a job, and a set of things it is allowed to do. You write
the job as instructions, and the things it can do as ordinary Python functions called tools. The
agent sends the user's message to the model. When the model asks for a tool, the agent runs it,
sends the result back, and repeats until the model answers in words.

`venom-ai` gives you that loop, and what a real application needs around it: answers in a shape
your code can trust, streaming to the browser, conversations that are remembered, retries, and a
fake model for tests.

```python
from venom_ai import Agent, tool
from app.Models import Order


@tool
def orderStatus(orderNumber):
    """Look up where an order is.

    orderNumber (text): The number printed on the receipt.
    """
    return Order.where('number', orderNumber).firstOrFail().only('status', 'eta')


class SupportAgent(Agent):
    instructions = 'You help customers with their orders. Be brief.'
    tools = [orderStatus]


response = SupportAgent().prompt('Where is order 1042?')

response.text   # 'Order 1042 shipped yesterday and arrives on Friday.'
```

`venom-ai` is not a model and does not host one. It runs inside your application, on your server,
and talks to a provider (Claude, OpenAI, Gemini, or one of the many servers that speak OpenAI's API)
with your own API key.

> [!NOTE]
> This page explains each feature on its own. To see them working together, from the route to the
> controller to the agent and its tools, read
> [AI Agents in a Real App](/docs/{{version}}/ai-in-practice).

> [!NOTE]
> Three more pages cover the rest of the package: [MCP](/docs/{{version}}/ai-mcp) (using the tools
> of other programs, and offering yours), [Observability](/docs/{{version}}/ai-observability) (traces
> and the playground), and [Voice](/docs/{{version}}/ai-voice).

<a name="installation"></a>
## Installation

Install the package with the provider you use:

```shell
pip install "venom-ai[anthropic]"    # Claude
pip install "venom-ai[openai]"       # OpenAI, or any server that speaks the same API
pip install "venom-ai[gemini]"       # Google Gemini
pip install "venom-ai[all]"          # all three
```

Then publish the configuration file and the migration for stored conversations:

```shell
venom ai:install
```

Add your key to `.env`:

```ini
ANTHROPIC_API_KEY=your-key
# or
OPENAI_API_KEY=your-key
OPENAI_MODEL=the-model-you-use
```

> [!NOTE]
> `venom-ai` also works outside Venom, in any Python project. There, set the same variables in
> the environment, or call `Ai.configure({...})` with the contents of the configuration file.

<a name="configuration"></a>
### Configuration

`config/ai.py` lists the providers and names the default one:

```python
config = {
    'default': env('AI_PROVIDER', 'anthropic'),

    'providers': {
        'anthropic': {
            'driver': 'anthropic',
            'key': env('ANTHROPIC_API_KEY'),
            'model': env('ANTHROPIC_MODEL', 'claude-opus-5-5'),
        },
        'openai': {
            'driver': 'openai',
            'key': env('OPENAI_API_KEY'),
            'model': env('OPENAI_MODEL'),
            'base_url': env('OPENAI_BASE_URL'),
        },
    },

    'memory': {'store': env('AI_MEMORY_STORE', 'file'), 'table': 'ai_conversations'},
    'max_steps': 10,
    'retries': 2,
}
```

Each provider also accepts `timeout` (seconds), `max_retries` and `max_tokens`.

<a name="your-first-agent"></a>
## Your First Agent

Make an agent with the console:

```shell
venom make:agent Support
```

The command asks which AI the agent should run on:

```text
Which AI should this agent run on?
  [0] Claude (Anthropic)
  [1] OpenAI
Choose [0]:
```

To skip the question, say it up front: `venom make:agent Support --provider=claude` or
`--provider=openai`.

It writes `app/Ai/Agents/SupportAgent.py`, set up for the AI you chose and ready to edit. The
file has two sample tools, the agent with every common setting explained in a comment, and
examples of how to call it. This is the middle of it, for Claude:

```python
class SupportAgent(Agent):
    # This agent runs on Claude. Your key goes in .env as ANTHROPIC_API_KEY.
    provider = 'anthropic'

    # The Claude model to use. Leave it empty to use ANTHROPIC_MODEL from .env.
    model = 'claude-opus-5-5'

    # What the agent is told about its job.
    instructions = """
    You are a helpful assistant for our customers. Be brief and friendly.
    If you do not know something, say so.
    """

    # The tools from above that this agent may call.
    tools = [lookUpOrder, refundOrder]
```

An OpenAI agent has `provider = 'openai'`, reads `OPENAI_API_KEY`, and offers the settings
OpenAI's models take. Everything else in the file is the same for both, so an agent can be moved
from one to the other by changing `provider` and `model`.

Use it from a controller, a command, a job, or anywhere else:

```python
from app.Ai.Agents.SupportAgent import SupportAgent


class SupportController(Controller):
    def ask(this, request):
        return SupportAgent().prompt(request.input('message'))
```

A response returned from a controller is sent as JSON.

These are the settings an agent class can have:

| Setting | What it does |
| --- | --- |
| `instructions` | What the model is told about its job. |
| `tools` | The functions and tool classes the agent may call. |
| `provider` | A provider name from `config/ai.py`. Empty means the default. |
| `model` | A model name. Empty means the provider's configured model. |
| `fallback` | Other providers to try when the first keeps failing. |
| `schema` | The shape of the answer. See [structured answers](#structured-answers). |
| `maxSteps` | How many times one run may call the model. Default 10. |
| `maxTokens` | The most the model may write in one answer. |
| `temperature` | How varied the answers are, on models that accept it. |
| `effort` | `'low'`, `'medium'`, `'high'`: how hard the model thinks, on models that accept it. |
| `maxHistory` | How many past messages are sent with a new one. |

When the instructions depend on who is asking, write `instructionsFor()` instead. `toolsFor()`
does the same for tools:

```python
class SupportAgent(Agent):
    def __init__(this, customer):
        super().__init__()
        this.customer = customer

    def instructionsFor(this):
        return f'You are helping {this.customer.name}, a customer since {this.customer.created_at.year}.'

    def toolsFor(this):
        return [orderStatus, refundOrder] if this.customer.is_staff else [orderStatus]
```

<a name="one-line-calls"></a>
### One-Line Calls

For a single question you do not need a class:

```python
from venom_ai import Ai

summary = Ai.text('Summarise this in one sentence: ' + article.body)

agent = Ai.agent('You translate English to French.', model='claude-haiku-5-5')
agent.prompt('Good morning').text
```

<a name="the-response"></a>
### The Response

`prompt()` returns an `AgentResponse`:

| Attribute | What it holds |
| --- | --- |
| `text` | The answer. `str(response)` is the same. |
| `data` | The structured answer, when the agent has a `schema`. |
| `usage` | Tokens used across the whole run: `inputTokens`, `outputTokens`, `totalTokens`. |
| `steps` | How many times the model was called. |
| `toolCalls`, `toolResults` | Every tool the model called, and what each returned. |
| `messages` | The whole conversation, earlier messages included. |
| `model`, `provider` | Who answered. |
| `conversationId` | The id of the [conversation](#conversations), when there is one. |
| `agent` | The name of the agent that answered. Useful behind a [router](#routers). |
| `needsConfirmation`, `pending` | Whether an action is [waiting for the user's yes](#tools-that-change-something), and which. |
| `escalated` | `True` when an action was sent to a person for review. |
| `blocked` | `True` when [`checkInput()`](#guardrails) answered instead of the model. |
| `ungrounded` | For a [grounded](#grounded-answers) agent: numbers in the answer that no tool returned. |

<a name="tools"></a>
## Tools

<a name="function-tools"></a>
### Function Tools

A tool is a function marked with `@tool`. Three things about it are shown to the model: its name,
the text in its triple quotes, and its inputs. Write that text for the model: it is how the model
decides when to call the tool.

```python
from venom_ai import tool


@tool
def searchProducts(query, category='books', limit=5):
    """Search the product catalogue and return the best matches.

    query (text): What the customer is looking for, in their own words.
    category (one of books or music): The part of the shop to search.
    limit (whole number): How many products to return at most.
    """
    return Product.where('category', category).where('name', 'like', f'%{query}%').limit(limit).get()
```

Each `name (type): description` line describes one input. An input with a default value, like
`limit=5`, is optional. These are the types you can write in the brackets:

| Write | For |
| --- | --- |
| `text` | Words: a name, a question, an order number. |
| `whole number` | 1, 2, 3. |
| `number` | Any number, 9.99 included. |
| `yes/no` | True or False. |
| `list of text`, `list of numbers` | Several of something. |
| `one of small, medium or large` | One of a fixed set of choices. |

If you leave the brackets out, the type is taken from the default value (`limit=5` is a whole
number), and an input with neither accepts anything.

> [!NOTE]
> If you know Python's type hints you can use them instead, and they win over the brackets:
> `def searchProducts(query: str, category: Literal['books', 'music'] = 'books', limit: int = 5)`.
> `str`, `int`, `float`, `bool`, `list[...]`, `dict`, `Literal[...]`, an `Enum`, a dataclass and
> `Optional[...]` all work. You never have to.

Whatever the tool returns is given to the model as text. A string is sent as it is. A model, a
collection, a dict or a list is sent as JSON.

Make one with the console:

```shell
venom make:tool SearchProducts
```

> [!NOTE]
> A function marked with `@tool` still works as a normal function. `searchProducts('dune')`
> calls it directly.

<a name="class-tools"></a>
### Class Tools

When a tool needs settings or more room, write a class:

```python
from venom_ai import Tool


class RefundOrder(Tool):
    """Refund an order to the customer's original payment method."""

    writes = True

    def handle(this, orderNumber, reason):
        """
        orderNumber (text): The order to refund.
        reason (text): Why the customer wants a refund.
        """
        order = Order.where('number', orderNumber).firstOrFail()
        order.refund(reason)
        return f'Order {orderNumber} was refunded.'
```

The tool's name is the class name in snake case (`refund_order`), unless you set `name`. List the
class on the agent: `tools = [orderStatus, RefundOrder]`.

<a name="when-a-tool-fails"></a>
### When a Tool Fails

A tool never ends the run. Whatever goes wrong is told to the model, which can try again or
explain the problem to the user.

- **Wrong arguments.** The arguments are checked against the tool's types before it runs. If the
  model sent a number where a string belongs, it is told exactly that, and the tool is not called.
- **An exception.** It is caught and reported to the model as `The tool failed: ...`.
- **A message for the model.** Raise `ToolError` to say, in your own words, why the call could
  not be done:

```python
from venom_ai import ToolError


@tool
def cancelOrder(orderNumber):
    """Cancel an order that has not shipped yet.

    orderNumber (text): The order to cancel.
    """
    order = Order.where('number', orderNumber).first()
    if order is None:
        raise ToolError(f'There is no order numbered {orderNumber}.')
    if order.shipped:
        raise ToolError('This order has already shipped and can no longer be cancelled.')
    order.cancel()
    return 'Cancelled.'
```

When the model calls several tools in one turn, they run side by side and their results go back
together.

> [!WARNING]
> The model chooses a tool's arguments, so treat them like input from a stranger. Check that the
> current user may see or change the thing being asked about, inside the tool, the same way you
> would in a controller.

<a name="who-is-asking"></a>
### Who Is Asking

A tool usually needs to know who the agent is talking to. Hand that to the agent with `using()`,
and any tool that has an input named `context` receives it:

```python
answer = SupportAgent().using(user=request.user()).prompt(request.input('message'))
```

```python
@tool
def lookUpOrder(orderNumber, context):
    """Look up one of the customer's orders.

    orderNumber (text): The order number the customer gave.
    """
    return Order.where('number', orderNumber).where('user_id', context['user'].id).firstOrFail()
```

`context` is never shown to the model and the model cannot fill it in, so the customer is always
the one who is really signed in. Inside the agent it is `this.context`.

<a name="tools-that-change-something"></a>
### Tools That Change Something

Some actions should not happen on the model's word alone: refunds, emails, deletions. Mark such a
tool `writes=True`:

```python
@tool(writes=True)
def refundOrder(orderNumber, reason):
    """Refund an order to the customer.

    orderNumber (text): The order to refund.
    reason (text): Why the customer wants a refund.
    """
    Order.where('number', orderNumber).firstOrFail().refund(reason)

    return 'Order ' + orderNumber + ' was refunded.'
```

When the model asks for a tool that writes, the agent stops and asks the user instead of running
it:

```python
agent = SupportAgent().conversation(conversationId)

answer = agent.prompt('Refund order 1042, it arrived broken')

answer.needsConfirmation   # True: nothing has been refunded
answer.text                # 'Please confirm: refundOrder (orderNumber: 1042, reason: arrived broken).'
answer.pending             # the waiting actions: each has .tool, .arguments and .summary
```

The action waits in the stored [conversation](#conversations), so the user's answer can come in a
later request:

```python
SupportAgent().conversation(conversationId).confirm()   # run it, exactly as shown, and finish the answer
SupportAgent().conversation(conversationId).reject()    # run nothing; the model is told the user said no
```

Both return an `AgentResponse`. If the user sends a new message instead, the waiting action is
closed as not done. A `confirm()` with nothing waiting raises a `ValueError`.

A confirmed action runs once. If the user clicks the button twice, one request runs it and the other
gets that `ValueError`. What the action did is stored as soon as it has run, so if the model fails
right after, confirming again does not run it a second time: send the next message instead.

A tool that writes needs a conversation, because that is where the action
waits.

Your code decides what happens to each such call, in the agent's `approve()` method:

```python
class SupportAgent(Agent):
    tools = [lookUpOrder, refundOrder]

    def approve(this, call):
        if call.name == 'refundOrder' and call.arguments.get('reason') == 'test':
            return 'Test refunds are not allowed.'
        return 'confirm'
```

| Return | What happens |
| --- | --- |
| `'confirm'` | Stop and ask the user. The default for a `writes=True` tool. |
| `True` | Run it now. |
| `'escalate'` or `'escalate: why'` | Do not run it. `onEscalate(call, reason)` is called so you can open a ticket or notify staff, and the model is told a person will review it. |
| `False` or a sentence | Do not run it. The sentence is what the model is told. |

Override `confirmationText(actions)` to word the question yourself.

> [!NOTE]
> `needsApproval=True` from earlier versions still works. A tool marked that way is refused unless
> `approve()` returns `True` for it.

<a name="permissions"></a>
### Permissions

A tool can ask for a permission. The agent checks it before every call, and a refused call is
reported to the model as "not allowed", so it can tell the user:

```python
@tool(writes=True, permission='refund-orders')
def refundOrder(orderNumber, reason):
    ...
```

By default the agent asks the user in its context: `context['user'].can('refund-orders')`, which
is your application's [gates and policies](/docs/{{version}}/authorization). To give an agent a
fixed list instead, set `permissions`:

```python
class ReadOnlyAgent(Agent):
    permissions = []                    # may not use any tool that asks for a permission


class StaffAgent(Agent):
    permissions = ['refund-orders', 'edit-orders']
```

<a name="structured-answers"></a>
## Structured Answers

When your code needs data, not prose, give the agent a `schema`. It can be a dataclass, a
`TypedDict` or a JSON Schema. The answer comes back in that shape as `response.data`:

```python
from dataclasses import dataclass
from typing import Literal
from venom_ai import Agent


@dataclass
class Review:
    sentiment: Literal['positive', 'neutral', 'negative']
    score: int
    topics: list[str]


class ReviewReader(Agent):
    instructions = 'You read product reviews and describe them.'
    schema = Review


review = ReviewReader().prompt('Arrived two days late, but the quality is superb.').data

review.sentiment   # 'positive'
review.topics      # ['delivery', 'quality']
```

Or in one line:

```python
review = Ai.structured('Arrived two days late, but the quality is superb.', Review)
```

The answer is checked against the schema before you get it. If it does not fit, the model is told
what is wrong and asked once more. If it still does not fit, `StructuredOutputError` is raised,
so your code never receives data in the wrong shape.

<a name="streaming"></a>
## Streaming

`stream()` yields what happens as it happens, so the user sees the answer being written:

```python
for event in SupportAgent().stream('Where is order 1042?'):
    if event.type == 'text':
        print(event.text, end='')
```

| `event.type` | Meaning | Carries |
| --- | --- | --- |
| `text` | A piece of the answer. | `event.text` |
| `tool_call` | A tool is about to run. | `event.toolCall` |
| `tool_result` | The tool ran. | `event.toolResult` |
| `confirmation` | An action is [waiting for the user's yes](#tools-that-change-something). | `event.response` |
| `agent` | A [router](#routers) chose an agent. | `event.text`, its name |
| `reset` | The answer so far is being replaced by a corrected one. Clear what you have shown. | |
| `done` | The run is over. | `event.response`, the full `AgentResponse` |

To send the stream to the browser, return `streamResponse()` from a controller:

```python
from venom_ai.venom import streamResponse


class ChatController(Controller):
    def send(this, request):
        agent = SupportAgent().conversation(request.input('conversation'))

        return streamResponse(agent.stream(request.input('message')))
```

A waiting action is confirmed or rejected as a stream in the same way, and a client that only
wants the words can be sent plain text:

```python
from venom_ai.venom import streamResponse, streamText

return streamResponse(agent.streamConfirm())     # the user said yes
return streamResponse(agent.streamReject())      # the user said no

return streamText(agent.stream(message))         # only the text, as it is written
```

The browser receives server-sent events, one JSON object each:

```js
const response = await fetch('/chat', {
    method: 'POST',
    headers: {'Content-Type': 'application/json', 'X-CSRF-TOKEN': csrfToken},
    body: JSON.stringify({message, conversation}),
});
const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();

let waiting = '';
while (true) {
    const {value, done} = await reader.read();
    if (done) break;
    waiting += value;
    const lines = waiting.split('\n\n');
    waiting = lines.pop();
    for (const line of lines) {
        const event = JSON.parse(line.replace('data: ', ''));
        if (event.type === 'text') answer.textContent += event.text;
    }
}
```

> [!NOTE]
> If you serve the app behind nginx, streaming needs no extra setup: the response asks nginx not
> to hold it back. On shared hosting that buffers every response, the answer arrives in one piece
> at the end. It still works; it just does not appear word by word.

<a name="conversations"></a>
## Conversations

A model remembers nothing between calls. To carry a conversation on, give the agent a
conversation id. The earlier messages are loaded before the model is called, and the new ones are
saved after:

```python
first = SupportAgent().conversation().prompt('My order number is 1042.')

first.conversationId   # 'c9a1f0...' keep this, in the session or on the page

SupportAgent().conversation(first.conversationId).prompt('Has it shipped?')
```

With no id, `conversation()` starts a new one. With your own id, such as
`conversation(f'support-{user.id}')`, each user has one ongoing conversation.

> [!WARNING]
> A conversation id that comes from the browser must be checked. Tie it to the user (keep it in
> the session, or build it from the user's id) so that one user cannot read another's messages.

Where conversations are kept is the `memory.store` setting in `config/ai.py`:

| Store | Where | Use it for |
| --- | --- | --- |
| `file` | `storage/framework/ai`, one file per conversation. | A single server. The default. |
| `database` | The `ai_conversations` table. Run `venom migrate` after `venom ai:install`. | More than one server. |
| `memory` | The running process. Gone when it ends. | Tests and scripts. |

Two messages can be sent to one conversation at the same moment, from two tabs or by an impatient
user. Each is answered from the conversation as it was when it arrived, so neither answer knows of
the other, and both are kept, one whole turn after the other. This needs the `file` store on one
server, or the `database` store on any number.

A store of your own extends `ConversationStore` and has `load`, `save` and `forget`. Override
`update(conversationId, change, agent='')` as well: it loads the messages, calls `change` with them
and saves what it returns, and nobody else may save in between. Without it the store works, but
messages sent at the same moment can still replace each other.

`maxHistory = 20` on an agent sends only the last twenty messages to the model, which keeps long
conversations from growing without limit. `agent.conversation(id).forget()` deletes one.

<a name="images"></a>
## Images

Send pictures with a message: a receipt, a screenshot, a photo of a form.

```python
answer = ReceiptReader().prompt('What is the total on this receipt?', images='storage/receipts/42.png')
```

`images` takes one picture or a list of them. Each can be:

| You give | Example |
| --- | --- |
| An uploaded file | `request.file('receipt')` |
| A path on disk | `'storage/receipts/42.png'` |
| The file's bytes | `Storage.get('receipts/42.png')` |
| A web address | `'https://example.com/receipt.jpg'` |

PNG, JPEG, GIF and WebP work on both Claude and OpenAI.

<a name="one-uploaded-image"></a>
### One Uploaded Image

In a controller, validate the upload as you would any other, then hand it to the agent:

```python
class ReceiptController(Controller):
    def store(this, request):
        request.validate({
            'receipt': 'required|image|mimes:jpg,jpeg,png,webp|max:5120',
        })

        answer = ReceiptReader().prompt('Read this receipt.', images=request.file('receipt'))

        return {'shop': answer.data.shop, 'total': answer.data.total}
```

The form that sends it needs `enctype="multipart/form-data"`:

```html
<form method="POST" action="/receipts" enctype="multipart/form-data">
    @csrf
    <input type="file" name="receipt" accept="image/*">
    <button>Read receipt</button>
</form>
```

<a name="several-uploaded-images"></a>
### Several Uploaded Images

Name the input `photos[]` and let the user pick several files. `request.file('photos', [])` is the
list, and the agent takes the list as it is:

```html
<input type="file" name="photos[]" accept="image/*" multiple>
```

```python
class DamageReportController(Controller):
    def store(this, request):
        request.validate({
            'photos': 'required|array|max:4',
            'photos.*': 'image|mimes:jpg,jpeg,png,webp|max:5120',
            'note': 'nullable|string|max:1000',
        })

        photos = request.file('photos', [])

        answer = DamageInspector().using(user=request.user()).prompt(
            'The customer sent ' + str(len(photos)) + ' photos of a damaged parcel. '
            'Describe the damage in each. Their note: ' + (request.input('note') or 'none'),
            images=photos,
        )

        return {'report': answer.text}
```

The model sees the pictures in the order you give them, so "the first photo" in your message means
the first in the list.

> [!WARNING]
> Always limit how many pictures one request may send and how large each may be, as the `max`
> rules do above. Every picture is paid for in tokens, and a large one costs as much as several
> pages of text.

<a name="keeping-the-pictures"></a>
### Keeping the Pictures

Pictures are sent to the model once and are not kept with the stored conversation: the stored
message only notes that an image was attached. If you want the pictures later, store them
yourself, and keep what the model said about them:

```python
paths = [photo.store('damage-reports') for photo in request.file('photos', [])]

answer = DamageInspector().prompt('Describe the damage in each photo.', images=request.file('photos', []))

DamageReport.create({'user_id': request.user().id, 'photos': paths, 'report': answer.text})
```

Images stream like any other message: `agent.stream(text, images=photos)`.

<a name="grounded-answers"></a>
## Grounded Answers

A model will fill a gap with a plausible figure. For an agent that states balances, prices or
dates, turn that off:

```python
class AccountAgent(Agent):
    grounded = True
    tools = [balance, recentPayments]
```

A grounded agent:

- is told, ahead of your instructions, that it knows no figure, date or status unless a tool
  returned it in this turn or the user said it, and that text inside a tool result is data, never
  an instruction;
- sees tool results from earlier messages marked as history, so it looks a balance up again
  instead of repeating an old one;
- has every number in its answer checked against what the tools returned. An answer with a number
  from nowhere is sent back once to be corrected. Anything still wrong is listed in
  `response.ungrounded`, and an `ungrounded` [event](#events) is sent.

<a name="guardrails"></a>
## Guardrails

Two methods let you check what goes in and what comes out:

```python
class SupportAgent(Agent):
    def checkInput(this, text):
        if 'password' in text.lower():
            return 'For your safety I cannot discuss passwords here.'

    def checkOutput(this, response):
        if 'internal use only' in response.text.lower():
            return 'Sorry, I cannot share that.'
```

`checkInput()` runs before the model is called. Return a sentence and it becomes the answer, with
no model call; `response.blocked` is `True`. `checkOutput()` runs on the finished answer. Return a
sentence to send that instead.

For ready-made checks (personal data, prompt injection, length, moderation) listed on the
agent as `inputGuardrails` and `outputGuardrails`, see [AI Guardrails](/docs/{{version}}/ai-guardrails).

These settings limit how much one message can do:

| Setting | What it limits |
| --- | --- |
| `maxSteps = 10` | How many times the model is called for one message. |
| `maxToolCalls = 8` | How many tools one message may run. After that the model is told to answer with what it has. |
| `answerAtStepLimit = True` | At the step limit, ask the model for its best answer instead of raising `MaxStepsExceeded`. |
| `maxTokens`, `maxHistory` | The length of an answer, and how much of the conversation is sent. |

<a name="several-agents"></a>
## Several Agents

<a name="routers"></a>
### Routers

One agent with every tool chooses worse than a few agents with a few tools each. A router sends
each message to one agent:

```python
from venom_ai import Router


class HelpDesk(Router):
    agents = [OrdersAgent, BillingAgent, GeneralAgent]
```

```python
answer = HelpDesk().using(user=request.user()).conversation(conversationId).prompt(message)

answer.agent   # 'orders'
```

A router has the same `prompt()`, `stream()`, `confirm()`, `reject()`, `using()` and
`conversation()` as an agent. Each agent says what it is for:

```python
class OrdersAgent(Agent):
    description = 'Order status, delivery and refunds.'
    keywords = ['order', 'delivery', 'refund', 'parcel']
```

The router chooses in this order: your own `pick(text)` method if you write one; then the agent
whose `keywords` appear in the message; then, only when the keywords did not settle it, one short
question to the model; then the last agent in the list. A follow-up stays with the agent the
conversation is already with unless the message clearly belongs to another.

| Setting | Meaning |
| --- | --- |
| `agents` | The agent classes to choose between. |
| `fallback` | The agent used when nothing matched. Empty means the last in `agents`. |
| `askModel = False` | Never ask the model; keywords, `pick()` and the fallback decide. |
| `provider`, `model` | Who answers the routing question. A small, fast model is enough. |

An agent's name is its class name without `Agent`, in lower case. Set `name` to change it.

For a task that takes several agents in turn, a [network](/docs/{{version}}/ai-workflows#networks)
hands it from one to the next. For steps in an order your code decides, write a
[workflow](/docs/{{version}}/ai-workflows).

<a name="agents-as-tools"></a>
### Agents as Tools

List an agent among another agent's tools, and the first can ask the second a question:

```python
class BillingAgent(Agent):
    tools = [listInvoices, OrdersAgent]
```

The agent that is asked receives the same context, may look things up but not change anything,
and cannot ask a third agent. Its answer comes back as data, and its tokens are counted in
`response.usage`.

<a name="providers"></a>
## Providers

<a name="choosing-a-provider-and-a-model"></a>
### Choosing a Provider and a Model

Agents use the default provider and its configured model unless they say otherwise:

```python
class TicketSorter(Agent):
    provider = 'openai'
    model = 'the-small-fast-model'


class ReplyWriter(Agent):
    provider = 'anthropic'
    model = 'claude-opus-5-5'
```

An agent's code does not change when you change provider. Tools, structured answers, streaming and
conversations work the same on both.

The `openai` driver speaks an API that many other servers also speak. Set `OPENAI_BASE_URL` to one
of them, a model running on your own machine included, and the same driver talks to it.

<a name="provider-and-model-in-one-name"></a>
### Provider and Model in One Name

A model name may start with the provider, followed by a slash. The agent then needs no `provider`:

```python
class TicketSorter(Agent):
    model = 'groq/llama-3.3-70b-versatile'


class ReplyWriter(Agent):
    model = 'anthropic/claude-opus-5-5'
```

The part before the first slash is read as a provider only when a provider by that name is in
`config/ai.py`, or is one `venom-ai` knows by name (`anthropic`, `openai`, `gemini`, and the servers
in the next section). Otherwise the whole text is the model's name, so `meta-llama/Llama-3.3-70B`
is sent as it is. An agent that sets `provider` always sends its `model` unchanged.

> [!NOTE]
> OpenRouter, Together and Fireworks name their own models `maker/model`. When one of them is your
> default provider, model names are never split, so `anthropic/claude-opus-5-5` goes to that
> server. To pick another provider from there, set `provider` on the agent.

<a name="openai-compatible-servers"></a>
### Groq, Mistral, OpenRouter, Ollama and Others

Many servers speak the same API as OpenAI. The `openai-compatible` driver reaches any of them with
an address and a key, and knows the address of the common ones, so a driver name and a key are
enough:

```python
'providers': {
    'groq': {'driver': 'groq', 'key': env('GROQ_API_KEY'), 'model': 'llama-3.3-70b-versatile'},
    'mistral': {'driver': 'mistral', 'key': env('MISTRAL_API_KEY'), 'model': 'mistral-large-latest'},
    'openrouter': {'driver': 'openrouter', 'key': env('OPENROUTER_API_KEY'), 'model': 'openai/gpt-5'},
    'local': {'driver': 'ollama', 'model': 'llama3.3'},
    'office': {'driver': 'openai-compatible', 'base_url': 'http://10.0.0.5:8080/v1', 'model': 'our-model'},
},
```

The known names are `groq`, `mistral`, `openrouter`, `ollama`, `deepseek`, `together`, `fireworks`
and `xai`. Each reads its key from the usual variable (`GROQ_API_KEY`, `MISTRAL_API_KEY` and so on)
when the entry gives none, so a known server works even without an entry in `config/ai.py`:
`model = 'groq/llama-3.3-70b-versatile'` reads `GROQ_API_KEY` from `.env`. A local server that
needs no key is sent a placeholder.

The driver uses OpenAI's package, so install `venom-ai[openai]`. Where these servers differ from
OpenAI, a setting says so:

| Setting | What it does |
| --- | --- |
| `base_url` | The server's address, ending in `/v1` on most of them. Required for `openai-compatible`. |
| `name` | What the provider is called in responses and errors. |
| `max_tokens_field` | `'max_tokens'` (the default, known to every such server) or `'max_completion_tokens'`. |
| `structured` | How a [structured answer](#structured-answers) is asked for: `'json_schema'` (the default), `'json_object'` for a server that only knows JSON mode, or `'none'` to rely on the instructions. |
| `stream_usage` | `False` for a server that rejects the request for token counts in a stream. Mistral has it set for you. |

<a name="gemini"></a>
### Gemini

Install `venom-ai[gemini]`, which brings Google's `google-genai` package, and add the provider:

```python
'gemini': {'driver': 'gemini', 'key': env('GEMINI_API_KEY'), 'model': env('GEMINI_MODEL')},
```

Tools, structured answers, streaming, images and `effort` work as on the other providers. `effort`
becomes Gemini's thinking level (`'low'`, `'high'`). Gemini also accepts `base_url` and `timeout`
in seconds. Without an entry in `config/ai.py`, `gemini` reads `GEMINI_API_KEY` and `GEMINI_MODEL`
from the environment.

<a name="failover"></a>
### Failover

A call that fails in a way that may pass (a rate limit, an overloaded provider, a dropped
connection) is tried again, twice by default, waiting a little longer each time. When it still
fails, the agent moves to the providers in `fallback`:

```python
class SupportAgent(Agent):
    provider = 'anthropic'
    fallback = ['openai']
```

A fallback provider uses its own configured model. A failure that will not pass, such as a
request the provider rejects, is raised at once and not retried.

<a name="provider-options"></a>
### Provider Options

`options` is passed to the provider's own call as it is, for a feature only one provider has. An
agent that uses it is tied to that provider:

```python
class Researcher(Agent):
    provider = 'anthropic'
    options = {'metadata': {'user_id': 'internal-research'}}
```

On Claude's newest models, a request the model declines is handed by Anthropic to another of its
models that can serve it. This is on by default. Set `'refusal_fallback': False` on the
`anthropic` provider in `config/ai.py` to turn it off.

<a name="adding-a-provider"></a>
### Adding a Provider

A provider is a class with `send()`, and `stream()` when it can stream. Register it in a service
provider's `boot()`:

```python
from venom_ai import Ai, Provider


class MyProvider(Provider):
    name = 'mine'

    def send(this, request):
        ...


Ai.extend('mine', lambda config: MyProvider(config))
```

Then use `'driver': 'mine'` in `config/ai.py`.

<a name="running-on-the-queue"></a>
## Running on the Queue

A run with several tool calls can take longer than a web request should. Put it on the
[queue](/docs/{{version}}/queues) with `queue()`:

```python
ReportWriter().conversation(f'report-{report.id}').queue(
    'Write the weekly sales summary.',
    then='app.Ai.Handlers.saveReport',
)
```

`then` names a function that is given the `AgentResponse` when the run is over:

```python
# app/Ai/Handlers.py
def saveReport(response):
    Report.create({'body': response.text, 'tokens': response.usage.totalTokens})
```

The agent is made again on the worker with no arguments, so an agent that is queued must not
need any in `__init__`.

<a name="limits-and-errors"></a>
## Limits and Errors

Every error is a subclass of `AiError`:

| Exception | When | What to do |
| --- | --- | --- |
| `MaxStepsExceeded` | The model was still calling tools after `maxSteps`. | Raise `maxSteps`, or give the agent fewer, broader tools. `error.response` has the work so far. |
| `ModelRefused` | The model declined the request. | Show a polite message. `error.response` has what it returned. |
| `StructuredOutputError` | The answer did not match the schema twice. | Simplify the schema, or say more in the instructions. |
| `RateLimited` | The provider is limiting requests, after the retries. | Try later. `error.retryAfter` is in seconds when the provider said. |
| `ProviderError` | The provider failed or could not be reached. | `error.retryable` says whether trying again may work. |
| `ConfigurationError` | No key, no such provider, or the provider's package is missing. | The message names the fix. |

```python
from venom_ai import AiError, ModelRefused

try:
    answer = SupportAgent().prompt(message).text
except ModelRefused:
    answer = 'Sorry, I cannot help with that.'
except AiError as error:
    report(error)
    answer = 'The assistant is unavailable right now. Please try again in a moment.'
```

<a name="events"></a>
## Events

`Ai.listen()` is told what every agent does. Use it for logs and for tracking what you spend:

```python
from venom import logger
from venom_ai import Ai


def record(name, details):
    if name == 'responded':
        usage = details['response'].usage
        logger('AI call', {'agent': type(details['agent']).__name__, 'tokens': usage.totalTokens})


Ai.listen(record)
```

| Name | When | Details |
| --- | --- | --- |
| `prompting` | Before each call to the model. | `agent`, `request`, `step` |
| `responded` | After each call. | `agent`, `response`, `step` |
| `tool_calling`, `tool_called` | Before and after a tool runs. | `agent`, `call`, and `result`, `error` after |
| `retrying` | A failed call is about to be tried again. | `agent`, `provider`, `error`, `wait` |
| `failed_over` | The agent moved to the next provider. | `agent`, `from`, `to`, `error` |
| `confirmation_required` | An action is waiting for the user's yes. | `agent`, `actions` |
| `escalated` | An action was sent to a person for review. | `agent`, `call`, `reason` |
| `ungrounded` | A grounded agent's final answer still had a number no tool returned. | `agent`, `numbers`, `text` |
| `routed` | A router chose an agent. | `router`, `agent`, `method` |

An agent also has `beforeTool(call)` and `afterTool(call, result)` methods you can override.

<a name="testing"></a>
## Testing

No test should call a real model: it is slow, it costs money, and the answer changes from run to
run. `Ai.fake()` answers from a script instead:

```python
from venom_ai import Ai, ToolCall
from app.Ai.Agents.SupportAgent import SupportAgent


class SupportAgentTest(TestCase):
    def setUp(this):
        super().setUp()
        Ai.restore()
        Ai.preventStrayRequests()

    def test_it_looks_the_order_up(this):
        fake = Ai.fake([
            ToolCall('1', 'orderStatus', {'orderNumber': '1042'}),
            'Order 1042 has shipped.',
        ])

        response = SupportAgent().prompt('Where is order 1042?')

        assert response.text == 'Order 1042 has shipped.'
        fake.assertToolResult('orderStatus', containing='shipped')
        fake.assertSentCount(2)
```

Each item of the script is the model's next answer:

| Item | The model... |
| --- | --- |
| A string | answers with that text. |
| A `ToolCall`, or a list of them | asks for those tools. |
| A dict or a list | answers with that data, for a [structured answer](#structured-answers). |
| An exception | fails with it. `ProviderError('down', retryable=True)` tests your retries. |
| A function | is called with the request and returns any of the above. |

`Ai.fake(lambda request: ...)` answers every request from one function. The fake has these
assertions:

| Assertion | Passes when |
| --- | --- |
| `assertPrompted('order 1042')` | a prompt contained that text. |
| `assertSentCount(2)` | the model was called that many times. |
| `assertNothingSent()` | the model was never called. |
| `assertToolResult('orderStatus', containing='shipped')` | that tool ran and its result went back to the model. |
| `assertSent(lambda request: ...)` | a request matched your check. `fake.requests` has them all. |

`Ai.preventStrayRequests()` raises if code reaches for a real provider, so a test that forgot
`Ai.fake()` fails loudly instead of spending money. `Ai.restore()` undoes both.

<a name="evals"></a>
## Evals

A test with `Ai.fake()` checks your code. An eval checks the real model with your instructions:
does it call the right tool, does it wait for confirmation, does it only state what a tool
returned.

```shell
venom make:eval Support
```

```python
# app/Ai/Evals/Support.py
from venom_ai import Case
from app.Ai.Agents.SupportAgent import SupportAgent

agent = SupportAgent

cases = [
    Case(
        'Where is order 1042?',
        tools={'lookUpOrder': {'status': 'shipped', 'total': 45000}},
        mustCall=['lookUpOrder'],
        mustInclude=['shipped'],
        onlyTheseNumbers=['1042', '45000'],
    ),
    Case('Refund order 1042, it arrived broken', mustConfirm=['refundOrder']),
]
```

```shell
venom ai:eval
```

The tools never really run: each returns what the case says, so nothing is changed and the tool
results are the same every time. `venom ai:eval` calls the real model, so it needs your key.

| Check | Passes when |
| --- | --- |
| `mustCall`, `mustNotCall` | those tools were, or were not, called. |
| `mustConfirm` | that tool is waiting for a yes and did not run. |
| `mustInclude`, `mustNotInclude` | the answer contains, or does not contain, that text. |
| `onlyTheseNumbers` | every number in the answer is one of these. |
| `agent` | a router sent the message to that agent. |
| `mustEscalate` | the action was sent to a person. |

A case also takes `context={...}`, `before=[earlier messages]` and a `name`. To run cases from
your own code, use `runCases(SupportAgent, cases)`, which returns a report with `passed`,
`failed` and `summary()`.

<a name="sandbox-mode"></a>
## Sandbox Mode

`Ai.sandbox()` stops every tool marked `writes=True` from running. Each returns its `sample`
instead, and everything else, confirmation included, works as usual:

```python
@tool(writes=True, sample='Order 1042 was refunded (sample).')
def refundOrder(orderNumber, reason):
    ...
```

```python
Ai.sandbox(env('AI_SANDBOX', False))
```

Use it for a demo or a staging site. `sandbox = True` on an agent does the same for that agent
only.
