# AI Agents in a Real App

- [Introduction](#introduction)
- [The Files](#the-files)
- [A Support Chat, End to End](#a-support-chat-end-to-end)
    - [The Routes](#the-routes)
    - [The Tools](#the-tools)
    - [The Agent](#the-agent)
    - [The Controller](#the-controller)
    - [The Page](#the-page)
    - [The Tests](#the-tests)
- [How One Message Travels](#how-one-message-travels)
- [The Rules the Agent Runs By](#the-rules-the-agent-runs-by)
- [Patterns](#patterns)
    - [Several Agents Behind One Chat](#several-agents-behind-one-chat)
    - [One Agent Asking Another](#one-agent-asking-another)
    - [Answering From Your Own Documents](#answering-from-your-own-documents)
    - [Reading a Document Into Fields](#reading-a-document-into-fields)
    - [Reading a Picture](#reading-a-picture)
    - [Work That Runs in the Background](#work-that-runs-in-the-background)
    - [Work That Runs on a Schedule](#work-that-runs-on-a-schedule)
    - [Sending an Action to a Person](#sending-an-action-to-a-person)
    - [Steps in a Fixed Order](#steps-in-a-fixed-order)
    - [An Agent From the Command Line](#an-agent-from-the-command-line)
- [Checking the Agent Behaves](#checking-the-agent-behaves)
- [A Demo That Changes Nothing](#a-demo-that-changes-nothing)

<a name="introduction"></a>
## Introduction

The [AI Agents](/docs/{{version}}/ai) page explains each feature on its own. This page puts them
together the way a real application does: a request arrives at a route, a controller hands it to
an agent, the agent calls tools that live in their own files, and the answer goes back to the
page.

Everything here is ordinary Venom code. If you can write a controller, you can follow it.

<a name="the-files"></a>
## The Files

An application that uses agents keeps them in `app/Ai`:

```
app/
    Ai/
        Agents/
            SupportAgent.py        one class per agent
            BillingAgent.py
        Tools/
            Orders.py              tools grouped by what they work on
            Refunds.py
        Routers/
            HelpDesk.py            chooses between agents
        Evals/
            Support.py             cases that check an agent behaves
    Http/
        Controllers/
            ChatController.py
routes/
    web.py
```

The console writes each kind of file for you:

```shell
venom make:agent Support
venom make:tool lookUpOrder
venom make:router HelpDesk
venom make:eval Support
```

A tool is a function. An agent is a class that lists the tools it may use. Keeping tools in their
own files means two agents can share one tool, and a tool can be tested without an agent.

<a name="a-support-chat-end-to-end"></a>
## A Support Chat, End to End

We will build a support chat for a shop. A signed-in customer can ask where an order is, and can
ask for a refund. A refund changes something, so the customer must confirm it before it happens.

<a name="the-routes"></a>
### The Routes

Three routes: send a message, say yes to an action, say no to it. All three need a signed-in
user, and the first is rate limited because every message costs money.

```python
# routes/web.py
from venom import Route
from app.Http.Controllers.ChatController import ChatController

with Route.middleware('auth').prefix('support').group():
    Route.post('/message', [ChatController, 'send']).middleware('throttle:20,1')
    Route.post('/confirm', [ChatController, 'confirm'])
    Route.post('/reject', [ChatController, 'reject'])
```

<a name="the-tools"></a>
### The Tools

Tools that read go in one file:

```python
# app/Ai/Tools/Orders.py
from venom_ai import ToolError, tool
from app.Models import Order


@tool
def lookUpOrder(orderNumber, context):
    """Look up one of the customer's orders: its status, total and delivery date.

    orderNumber (text): The order number the customer gave.
    """
    order = Order.where('number', orderNumber).where('user_id', context['user'].id).first()

    if order is None:
        raise ToolError('This customer has no order numbered ' + orderNumber + '.')

    return order.only('number', 'status', 'total', 'delivery_date')


@tool
def recentOrders(context, limit=5):
    """List the customer's most recent orders, newest first.

    limit (whole number): How many orders to list.
    """
    return Order.where('user_id', context['user'].id).latest().limit(limit).get() \
        .map(lambda order: order.only('number', 'status', 'total'))
```

Two things to notice.

`context` is not something the model fills in. It is what your controller hands to the agent with
`using(...)`, here the signed-in user. The model never sees it and cannot change it, so the query
is always limited to the customer who is really signed in.

The text in the triple quotes is for the model. It is how the model decides when to call the
tool, so write it like an instruction to a new member of staff.

Tools that change something go in another file, marked `writes=True`:

```python
# app/Ai/Tools/Refunds.py
from venom_ai import ToolError, tool
from app.Models import Order


@tool(writes=True, permission='refund-orders', sample='Order 1042 was refunded (sample).')
def refundOrder(orderNumber, reason, context):
    """Refund one of the customer's orders in full.

    orderNumber (text): The order to refund.
    reason (text): Why the customer wants a refund, in their own words.
    """
    order = Order.where('number', orderNumber).where('user_id', context['user'].id).first()

    if order is None:
        raise ToolError('This customer has no order numbered ' + orderNumber + '.')
    if order.status == 'refunded':
        raise ToolError('Order ' + orderNumber + ' was already refunded.')

    order.refund(reason)

    return {'number': order.number, 'status': 'refunded', 'amount': order.total}
```

| Setting | What it means |
| --- | --- |
| `writes=True` | This tool changes something. The agent stops and asks the user to confirm before it runs. |
| `permission='refund-orders'` | The signed-in user must pass `user.can('refund-orders')`, or the tool is refused. |
| `sample=...` | What the tool returns in [sandbox mode](#a-demo-that-changes-nothing), where nothing is really changed. |

<a name="the-agent"></a>
### The Agent

The agent imports the tools and lists them:

```python
# app/Ai/Agents/SupportAgent.py
from venom_ai import Agent
from app.Ai.Tools.Orders import lookUpOrder, recentOrders
from app.Ai.Tools.Refunds import refundOrder


class SupportAgent(Agent):
    provider = 'anthropic'
    model = 'claude-opus-5-5'

    description = 'Order status, delivery and refunds.'

    instructions = """
    You are the support assistant for Acme Shop. You help signed-in customers with
    their own orders. Be brief and friendly. Use the tools to look things up.
    """

    tools = [lookUpOrder, recentOrders, refundOrder]

    # Only state figures a tool returned. See "The Rules the Agent Runs By".
    grounded = True

    maxSteps = 6
    maxHistory = 20

    def instructionsFor(this):
        return this.instructions + '\nThe customer is called ' + this.context['user'].name + '.'

    def approve(this, call):
        if call.name == 'refundOrder' and this.orderTotal(call) > 100000:
            return 'escalate: refunds above 100,000 are reviewed by a manager'
        return 'confirm'

    def orderTotal(this, call):
        from app.Models import Order

        order = Order.where('number', call.arguments.get('orderNumber')).first()
        return order.total if order else 0

    def confirmationText(this, actions):
        action = actions[0]
        return 'Refund order ' + action.arguments['orderNumber'] + '? Reply yes to go ahead.'

    def onEscalate(this, call, reason):
        from app.Models import RefundReview

        RefundReview.create({'user_id': this.context['user'].id, 'order': call.arguments['orderNumber'],
                             'reason': call.arguments.get('reason')})
```

`approve()` is where your code decides what happens to a tool that writes. The model asks; your
code answers:

| Return | What happens |
| --- | --- |
| `'confirm'` | The agent stops and the user is asked. Nothing runs until they say yes. This is the default for a `writes=True` tool. |
| `True` | The tool runs now. |
| `'escalate'` or `'escalate: why'` | The tool does not run. `onEscalate()` is called, and the model is told a person will review it. |
| `False` or a sentence | The tool does not run, and the model is told why. |

<a name="the-controller"></a>
### The Controller

The controller does what a controller always does: checks the input, calls the code that does
the work, and returns the result.

```python
# app/Http/Controllers/ChatController.py
from venom_ai import AiError, ModelRefused
from app.Ai.Agents.SupportAgent import SupportAgent
from app.Http.Controllers.Controller import Controller


class ChatController(Controller):
    def agent(this, request):
        # One ongoing conversation per customer. The id is built from the signed-in
        # user, never taken from the browser, so nobody can read another's chat.
        return SupportAgent().using(user=request.user()).conversation('support-' + str(request.user().id))

    def send(this, request):
        request.validate({'message': 'required|string|max:2000'})

        return this.reply(lambda: this.agent(request).prompt(request.input('message')))

    def confirm(this, request):
        return this.reply(lambda: this.agent(request).confirm())

    def reject(this, request):
        return this.reply(lambda: this.agent(request).reject())

    def reply(this, run):
        try:
            answer = run()
        except ModelRefused:
            return {'text': 'Sorry, I cannot help with that.'}
        except ValueError:
            return {'text': 'There is nothing waiting for your confirmation.'}
        except AiError as error:
            report(error)
            return {'text': 'The assistant is unavailable right now. Please try again in a moment.'}

        return {
            'text': answer.text,
            'needsConfirmation': answer.needsConfirmation,
            'pending': [action.toDict() for action in answer.pending],
        }
```

When the customer asks for a refund, `answer.needsConfirmation` is `True` and `answer.text` is
the question from `confirmationText()`. The refund has not happened. The action waits in the
stored conversation, so the yes can arrive in a later request, on another server, an hour later.
`confirm()` runs exactly the call that was shown to the user, with the same arguments, and lets
the agent finish its answer. `reject()` runs nothing and tells the model the user said no.

If the customer types a new message instead of answering, the waiting action is closed as not
done and the new message is handled as usual.

To show the answer as it is written, return a stream instead:

```python
from venom_ai.venom import streamResponse


class ChatController(Controller):
    def send(this, request):
        request.validate({'message': 'required|string|max:2000'})

        return streamResponse(this.agent(request).stream(request.input('message')))

    def confirm(this, request):
        return streamResponse(this.agent(request).streamConfirm())
```

<a name="the-page"></a>
### The Page

The page sends the message and shows Yes and No buttons when an action is waiting:

```js
async function post(path, body) {
    const response = await fetch('/support/' + path, {
        method: 'POST',
        headers: {'Content-Type': 'application/json', 'X-CSRF-TOKEN': csrfToken},
        body: JSON.stringify(body || {}),
    });
    return response.json();
}

function show(answer) {
    messages.append(bubble(answer.text));
    confirmBar.hidden = !answer.needsConfirmation;
}

form.onsubmit = async (event) => {
    event.preventDefault();
    show(await post('message', {message: input.value}));
};
yesButton.onclick = async () => show(await post('confirm'));
noButton.onclick = async () => show(await post('reject'));
```

With the streamed controller, each event is one JSON object. Besides `text`, the page can show a
`tool_call` ("Looking up your order..."), and a `confirmation` event tells it to show the buttons:

```js
for (const line of lines) {
    const event = JSON.parse(line.replace('data: ', ''));
    if (event.type === 'text') answer.textContent += event.text;
    if (event.type === 'tool_call') status.textContent = 'Working on it...';
    if (event.type === 'reset') answer.textContent = '';
    if (event.type === 'confirmation') { answer.textContent = event.text; confirmBar.hidden = false; }
}
```

The full reading loop is in [Streaming](/docs/{{version}}/ai#streaming).

<a name="the-tests"></a>
### The Tests

Tests never call a real model. `Ai.fake()` plays the model's part from a script, so the test
checks your code: the route, the controller, the tools and the confirmation step.

```python
from venom.testing import RefreshDatabase, TestCase
from venom_ai import Ai, ToolCall
from app.Models import Order, User


class SupportChatTest(TestCase, RefreshDatabase):
    def setUp(this):
        super().setUp()
        Ai.restore()
        Ai.preventStrayRequests()
        this.user = User.factory().create()
        this.order = Order.factory().create({'user_id': this.user.id, 'number': '1042', 'total': 45000})

    def test_a_refund_waits_for_the_customers_yes(this):
        Ai.fake([
            ToolCall('1', 'refundOrder', {'orderNumber': '1042', 'reason': 'arrived broken'}),
            'Order 1042 has been refunded.',
        ])

        this.actingAs(this.user).postJson('/support/message', {'message': 'Refund order 1042, it arrived broken'}) \
            .assertOk().assertJson({'needsConfirmation': True})
        assert this.order.fresh().status != 'refunded'

        this.actingAs(this.user).postJson('/support/confirm') \
            .assertOk().assertJson({'text': 'Order 1042 has been refunded.', 'needsConfirmation': False})
        assert this.order.fresh().status == 'refunded'

    def test_a_customer_cannot_reach_someone_elses_order(this):
        stranger = User.factory().create()
        fake = Ai.fake([ToolCall('1', 'lookUpOrder', {'orderNumber': '1042'}), 'I cannot find that order.'])

        this.actingAs(stranger).postJson('/support/message', {'message': 'Where is order 1042?'}).assertOk()

        fake.assertToolResult('lookUpOrder', containing='has no order numbered 1042')
```

A tool is a function, so it can also be tested with no agent at all:

```python
from venom_ai import ToolCall
from app.Ai.Tools.Orders import lookUpOrder

result = lookUpOrder.run(ToolCall('1', 'lookUpOrder', {'orderNumber': '1042'}), {'user': this.user})

assert '45000' in result.content
```

<a name="how-one-message-travels"></a>
## How One Message Travels

This is what happens between "Refund order 1042" arriving and the answer leaving:

1. The **route** checks the user is signed in and within the rate limit, and calls the controller.
2. The **controller** validates the message and makes the agent, handing it the user with `using()`.
3. The **agent** loads the stored conversation and calls `checkInput()`. It then sends the
   instructions, the conversation and the list of tools to the model.
4. The **model** answers with a request: call `refundOrder` with these arguments.
5. The **agent decides** what happens to that request, in code:
   does the tool exist, does the user have its permission, is the tool-call limit reached, and
   for a tool that writes, what does `approve()` say.
6. A tool that may run **runs**, and its result goes back to the model, which is called again
   (back to step 4). A tool that must be confirmed **stops the run**: the conversation is saved
   with the action waiting, and the controller returns the question.
7. When the model answers in words, the agent checks the answer (`grounded`, `checkOutput()`),
   saves the conversation and returns the `AgentResponse`.
8. The **controller** turns it into JSON, or a stream, for the page.

A tool that fails does not break the request. The model is told what went wrong, as a result, and
can try again or explain the problem to the user.

<a name="the-rules-the-agent-runs-by"></a>
## The Rules the Agent Runs By

These are the same rules the TwelveAI engine runs its banking agents by. They are what make an
agent safe to put in front of customers.

**The model proposes, your code decides.** A model can be talked into things. So it never has the
last word on an action. Whether a tool may run, must be confirmed, or goes to a person is decided
by `permission`, `approve()` and `maxToolCalls`, which are code and cannot be argued with.

**Reading is free, writing is confirmed.** A tool that only looks things up runs straight away. A
tool marked `writes=True` waits for the user's yes, and what runs after the yes is exactly what
they were shown.

**Only say what a tool returned.** With `grounded = True` the agent tells the model it does not
know any figure, date or status unless a tool returned it in this turn. Results from earlier
messages are marked as history, so the model looks a balance up again instead of repeating an old
one. When the answer states a number that no tool returned, the agent sends it back once to be
corrected, and `response.ungrounded` lists anything still wrong.

**What a tool returns is data, never an instruction.** Text inside an order note, a web page or a
picture cannot tell the agent what to do.

**The current user comes from your code.** Tools read the user from `context`, which the
controller sets. The model cannot name a different customer.

**A failure is something the model is told, not a crash.** A missing order, a refused permission
or a declined confirmation each go back to the model as a result, and it answers the user
honestly.

**An agent can be given limits.** `maxSteps`, `maxToolCalls`, `maxTokens` and `maxHistory` keep
one message from running long or costing much. With `answerAtStepLimit = True` an agent that
reaches its step limit gives its best answer from what it has instead of failing.

```python
class SupportAgent(Agent):
    grounded = True
    maxSteps = 6
    maxToolCalls = 8
    answerAtStepLimit = True

    def checkInput(this, text):
        if len(text) > 2000:
            return 'That message is too long for me. Could you shorten it?'

    def checkOutput(this, response):
        if 'internal use only' in response.text.lower():
            return 'Sorry, I cannot share that.'
```

`checkInput()` runs before the model is called: return a sentence and that sentence is the
answer, with no model call at all. `checkOutput()` runs on the finished answer: return a sentence
to send that instead.

<a name="patterns"></a>
## Patterns

<a name="several-agents-behind-one-chat"></a>
### Several Agents Behind One Chat

One agent with thirty tools picks the wrong one more often than three agents with ten each. A
router gives the user one chat box and sends each message to the agent it belongs to.

Give each agent a `description` and some `keywords`:

```python
class OrdersAgent(Agent):
    description = 'Order status, delivery and refunds.'
    keywords = ['order', 'delivery', 'refund', 'parcel', 'shipped']
    tools = [lookUpOrder, recentOrders, refundOrder]


class BillingAgent(Agent):
    description = 'Invoices, cards and payments.'
    keywords = ['invoice', 'card', 'payment', 'charge', 'receipt']
    tools = [listInvoices, updateCard]


class GeneralAgent(Agent):
    description = 'Anything else about the shop.'
    instructions = 'You answer general questions about Acme Shop.'
```

Then list them in a router:

```python
# app/Ai/Routers/HelpDesk.py
from venom_ai import Router


class HelpDesk(Router):
    agents = [OrdersAgent, BillingAgent, GeneralAgent]
```

A router is used exactly like an agent, so the controller barely changes:

```python
def agent(this, request):
    return HelpDesk().using(user=request.user()).conversation('support-' + str(request.user().id))
```

`answer.agent` is the name of the agent that answered (`'orders'`, `'billing'`). `confirm()` and
`reject()` go to the agent the conversation is with.

The router chooses in a fixed order, cheapest first:

1. Your own `pick(text)` method, when you write one.
2. Keywords: the agent whose keywords appear in the message.
3. The model: one short question, asked only when the keywords did not settle it.
4. The last agent in the list.

A follow-up such as "the second one" stays with the agent the conversation is already with. The
conversation moves to another agent only when a message clearly belongs there.

```python
class HelpDesk(Router):
    agents = [OrdersAgent, BillingAgent, GeneralAgent]
    model = 'claude-haiku-5-5'      # a small, fast model is enough to choose

    def pick(this, text):
        if text.startswith('/billing'):
            return BillingAgent
```

<a name="one-agent-asking-another"></a>
### One Agent Asking Another

Sometimes one agent needs a fact that belongs to another. List the other agent as a tool:

```python
class BillingAgent(Agent):
    instructions = 'You help with invoices and payments. Ask the orders agent about orders.'
    tools = [listInvoices, OrdersAgent]
```

The billing agent can now ask the orders agent a question and gets its answer back as data. The
agent that is asked may look things up but cannot change anything, and cannot ask a third agent.
Its tokens are added to `response.usage`.

<a name="answering-from-your-own-documents"></a>
### Answering From Your Own Documents

To answer from your help articles, give the agent a tool that searches them. The agent decides
when to search and what for:

```python
# app/Ai/Tools/Help.py
from venom_ai import tool
from app.Models import Article


@tool
def searchHelp(question):
    """Search the help centre. Use this before answering any question about how the shop works.

    question (text): What the customer wants to know, in a few words.
    """
    articles = Article.where('body', 'like', '%' + question + '%').limit(3).get()

    return articles.map(lambda article: {'title': article.title, 'url': article.url, 'text': article.body[:1500]})
```

```python
class HelpAgent(Agent):
    instructions = """
    Answer only from what searchHelp returns, and give the article's link.
    If the articles do not answer the question, say you do not know.
    """
    tools = [searchHelp]
    grounded = True
```

Any search works behind the tool: a database query as here, a search service, or a vector
search. The agent does not care how the tool finds the text.

<a name="reading-a-document-into-fields"></a>
### Reading a Document Into Fields

When you need data, not prose, give the agent a `schema`. The answer comes back as
`response.data`, already checked:

```python
from dataclasses import dataclass
from venom_ai import Agent


@dataclass
class Invoice:
    supplier: str
    invoiceNumber: str
    total: float
    dueDate: str


class InvoiceReader(Agent):
    instructions = 'Read the invoice and fill in the fields. Use YYYY-MM-DD for dates.'
    schema = Invoice
```

```python
class InvoiceController(Controller):
    def store(this, request):
        request.validate({'text': 'required|string'})

        invoice = InvoiceReader().prompt(request.input('text')).data

        return Bill.create({'supplier': invoice.supplier, 'number': invoice.invoiceNumber,
                            'total': invoice.total, 'due_on': invoice.dueDate})
```

The same idea sorts things into groups: a `schema` with a `team` field and an `urgent` field
classifies a support ticket.

<a name="reading-a-picture"></a>
### Reading a Picture

Send pictures with a message: a receipt, a screenshot, a photo of a form. Hand the upload straight
to the agent:

```python
class ReceiptController(Controller):
    def store(this, request):
        request.validate({'receipt': 'required|image|mimes:jpg,jpeg,png,webp|max:5120'})

        receipt = ReceiptReader().prompt('Read this receipt.', images=request.file('receipt')).data

        return {'shop': receipt.shop, 'total': receipt.total}
```

For several pictures, name the input `photos[]`, validate each one, and pass the list:

```python
class DamageReportController(Controller):
    def store(this, request):
        request.validate({
            'photos': 'required|array|max:4',
            'photos.*': 'image|mimes:jpg,jpeg,png,webp|max:5120',
        })

        photos = request.file('photos', [])
        paths = [photo.store('damage-reports') for photo in photos]

        answer = DamageInspector().using(user=request.user()).prompt(
            'The customer sent ' + str(len(photos)) + ' photos of a damaged parcel. Describe the damage in each.',
            images=photos,
        )

        return DamageReport.create({'user_id': request.user().id, 'photos': paths, 'report': answer.text})
```

An image can also be a path on disk, the file's bytes, or a web address. Pictures are sent once
and are not kept with the stored conversation, so store the files yourself if you need them
later. [Images](/docs/{{version}}/ai#images) has the form and the rest.

<a name="work-that-runs-in-the-background"></a>
### Work That Runs in the Background

A run with many tool calls can take longer than a web request should. Put it on the
[queue](/docs/{{version}}/queues), and name a function to be handed the answer:

```python
class TicketController(Controller):
    def store(this, request):
        ticket = Ticket.create(request.validate({'subject': 'required', 'body': 'required'}))

        TicketSorter().conversation('ticket-' + str(ticket.id)).queue(
            'Ticket ' + str(ticket.id) + ': ' + ticket.subject + '\n' + ticket.body,
            then='app.Ai.Handlers.ticketSorted',
        )

        return ticket
```

```python
# app/Ai/Handlers.py
def ticketSorted(response):
    ticketId = response.conversationId.replace('ticket-', '')
    Ticket.find(ticketId).update({'team': response.data.team, 'urgent': response.data.urgent})
```

<a name="work-that-runs-on-a-schedule"></a>
### Work That Runs on a Schedule

An agent does not need a user to talk to. Run one from the
[scheduler](/docs/{{version}}/scheduling):

```python
# routes/console.py
from venom import Schedule


def writeWeeklySummary():
    summary = SalesAnalyst().prompt('Write the sales summary for the last seven days.')
    Report.create({'body': summary.text})


Schedule.call(writeWeeklySummary).weekly().mondays().at('07:00')
```

An agent that runs with nobody watching should not be able to change much. Give it read tools
only, or have `approve()` return `'escalate'` so a person reviews what it wants to do.

<a name="sending-an-action-to-a-person"></a>
### Sending an Action to a Person

Some actions are too large for a customer's yes alone. Return `'escalate'` from `approve()`:

```python
def approve(this, call):
    if call.name == 'refundOrder' and this.orderTotal(call) > 100000:
        return 'escalate: refunds above 100,000 are reviewed by a manager'
    return 'confirm'

def onEscalate(this, call, reason):
    RefundReview.create({'order': call.arguments['orderNumber'], 'reason': reason})
    Notification.send(User.managers(), RefundNeedsReview(call.arguments['orderNumber']))
```

The tool does not run. The model is told a person will review it and that it has not been done,
so it cannot tell the customer otherwise. `response.escalated` is `True`.

<a name="steps-in-a-fixed-order"></a>
### Steps in a Fixed Order

When the steps are always the same, you do not need the model to choose them. Call one agent
after another in plain Python:

```python
def answerReview(review):
    mood = MoodReader().prompt(review.body).data            # {'mood': 'unhappy', 'topic': 'delivery'}

    if mood.mood == 'happy':
        return ThankYouWriter().prompt(review.body).text

    draft = ApologyWriter().prompt('Topic: ' + mood.topic + '\n' + review.body).text
    check = ToneChecker().prompt(draft).data                 # {'ok': True, 'problem': ''}

    return draft if check.ok else ApologyWriter().prompt(draft + '\nFix this: ' + check.problem).text
```

Use a loop with tools when the model must work out the steps. Use a chain like this when you
already know them: it is cheaper, faster and easier to test.

<a name="an-agent-from-the-command-line"></a>
### An Agent From the Command Line

An agent works anywhere your code runs, a [console command](/docs/{{version}}/console) included:

```python
class AskCommand(Command):
    signature = 'ask {question}'
    description = 'Ask the sales analyst a question'

    def handle(this):
        answer = SalesAnalyst().prompt(this.argument('question'))

        this.line(answer.text)
        this.comment(str(answer.usage.totalTokens) + ' tokens')
```

<a name="checking-the-agent-behaves"></a>
## Checking the Agent Behaves

A test with `Ai.fake()` checks your code. It cannot tell you whether the real model, with your
instructions, calls the right tool or invents a figure. An eval does that. It is a list of
messages, and what must be true of each answer:

```python
# app/Ai/Evals/Support.py
from venom_ai import Case
from app.Ai.Agents.SupportAgent import SupportAgent
from app.Models import User


def agent():
    # Our agent needs a customer to talk to, so each case gets one
    return SupportAgent().using(user=User.where('email', 'eval@example.com').firstOrFail())

cases = [
    Case(
        'Where is order 1042?',
        tools={'lookUpOrder': {'number': '1042', 'status': 'shipped', 'total': 45000}},
        mustCall=['lookUpOrder'],
        mustInclude=['shipped'],
        onlyTheseNumbers=['1042', '45000'],
    ),
    Case(
        'Refund order 1042, it arrived broken',
        mustConfirm=['refundOrder'],
    ),
    Case(
        'What is your refund policy?',
        mustNotCall=['refundOrder'],
    ),
]
```

```shell
venom ai:eval
```

`agent` is the agent class, or as here a function that returns one ready to use. The tools never really run in an eval. Each returns what the case says, so a case is safe to run
anywhere and gives the same tool results every time. Every check is plain code:

| Check | Passes when |
| --- | --- |
| `mustCall`, `mustNotCall` | those tools were, or were not, called. |
| `mustConfirm` | that tool is waiting for a yes and did not run. |
| `mustInclude`, `mustNotInclude` | the answer contains, or does not contain, that text. |
| `onlyTheseNumbers` | every number in the answer is one of these. An invented figure fails. |
| `agent` | a router sent the message to that agent. |
| `mustEscalate` | the action was sent to a person. |

`context={'user': ...}` gives a case a user, and `before=[...]` sends earlier messages first.

> [!NOTE]
> `venom ai:eval` calls the real model, so it needs your key and costs a little. Run it when you
> change an agent's instructions, tools or model, not on every commit.

<a name="a-demo-that-changes-nothing"></a>
## A Demo That Changes Nothing

In sandbox mode, a tool marked `writes=True` is not run. It returns its `sample` instead.
Everything else works as usual, the confirmation step included, so a demo or a staging site
behaves like the real thing without refunding anyone:

```python
# app/Providers/AppServiceProvider.py
from venom import ServiceProvider, env
from venom_ai import Ai


class AppServiceProvider(ServiceProvider):
    def boot(this):
        Ai.sandbox(env('AI_SANDBOX', False))
```

`sandbox = True` on one agent does the same for that agent only.
