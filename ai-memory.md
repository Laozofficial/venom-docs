# AI Memory

- [Introduction](#introduction)
- [Recent Messages](#recent-messages)
    - [A Token Budget](#a-token-budget)
    - [History Processors](#history-processors)
- [Working Memory](#working-memory)
    - [Whose Memory It Is](#whose-memory-it-is)
    - [A Template](#a-template)
    - [A Schema](#a-schema)
    - [Per Conversation](#per-conversation)
    - [Reading and Writing It Yourself](#reading-and-writing-it-yourself)
- [Semantic Recall](#semantic-recall)
    - [Recall Across Conversations](#recall-across-conversations)
- [Forgetting](#forgetting)
- [Events](#events)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

A [conversation](/docs/{{version}}/ai#conversations) lets an agent see what was said before. On
its own, that stops working in two ways: a long conversation no longer fits what a model can
read, and a new conversation starts with nothing. Memory fixes both, in three parts you can use
on their own or together:

- **Recent messages.** Only the last part of the conversation is sent, by message count or by a
  token budget.
- **Working memory.** A short note the agent keeps about the user (their name, their plan, what
  they are working on). It is read at the start of every answer and rewritten by the agent when it
  learns something new, so it lasts across conversations.
- **Semantic recall.** Older messages about what the user just said are found by meaning and
  shown to the model again, even when they no longer fit in what is sent.

```python
from venom_ai import Agent, SemanticRecall, WorkingMemory


class SupportAgent(Agent):
    instructions = 'You help customers with their orders. Be brief.'
    maxHistory = 20
    maxHistoryTokens = 6000
    workingMemory = WorkingMemory(template='# Customer\n- Name:\n- Plan:\n- Open issue:')
    semanticRecall = SemanticRecall(topK=3, messageRange=1)


SupportAgent().forUser(user).conversation(conversationId).prompt('Any news on my refund?')
```

Memory is text the model reads. It never changes what your code lets the agent do: a tool still
checks the user, and a [permission](/docs/{{version}}/ai#permissions) still applies.

Memory is built on the conversation store set under `memory` in `config/ai.py`, so it is kept in
files or in the `ai_conversations` table, the same as conversations. Semantic recall also needs
an embedding provider and a vector store, set up as on
[AI Documents and Search](/docs/{{version}}/ai-rag#configuration).

<a name="recent-messages"></a>
## Recent Messages

`maxHistory` sends only the last that many messages of a conversation. The cut is always made at
a user's message, never between a tool call and its result:

```python
class SupportAgent(Agent):
    maxHistory = 20
```

Every message is still stored. Only what is sent to the model is shortened.

<a name="a-token-budget"></a>
### A Token Budget

Messages differ a great deal in size: a tool result can be longer than twenty short replies.
`maxHistoryTokens` keeps what is sent under a budget instead. The oldest turns are left out first,
a whole turn (a user's message and everything up to the next one) at a time, and the message being
answered always goes, whatever its size:

```python
class SupportAgent(Agent):
    maxHistoryTokens = 6000
```

Tokens are estimated at about four characters each, and a picture at a middling size, so no
provider is called to count them. Leave some room under your model's real limit. With both
`maxHistory` and `maxHistoryTokens`, the count is applied first, then the budget.

<a name="history-processors"></a>
### History Processors

`historyProcessors` run over the earlier turns before they are sent, in order. They change what
the model sees, never what is stored. Two come with the package:

```python
from venom_ai import Agent, TokenLimit, ToolCallFilter


class ResearchAgent(Agent):
    historyProcessors = [ToolCallFilter(), TokenLimit(8000)]
```

| Processor | Does |
| --- | --- |
| `TokenLimit(maxTokens, counter=None)` | Keeps the newest turns that fit the budget, as `maxHistoryTokens` does. Give `counter`, a function that takes one `Message` and returns its tokens, to count them your own way. |
| `ToolCallFilter(exclude=None)` | Leaves out the tool calls and results of earlier turns: the model sees what was said, not how it was looked up. Give `exclude=['searchDocuments']` to leave out only those tools. |

The turn being answered is never passed to a processor to change, so the model always sees this
turn's own tool calls. `maxHistoryTokens` adds a `TokenLimit` after your processors.

A processor of your own is an object with `process(history, turn)`, or a plain function that takes
the same two lists. `history` is the earlier messages and `turn` the messages of the turn being
answered. It returns the history to send:

```python
def withoutGreetings(history, turn):
    return [message for message in history if message.text.lower() not in ('hi', 'hello', 'thanks')]


class SupportAgent(Agent):
    historyProcessors = [withoutGreetings]
```

<a name="working-memory"></a>
## Working Memory

Working memory is a note the agent keeps. It is put under the agent's instructions in every
answer, and the agent is given a tool, `updateWorkingMemory`, to rewrite it when it learns
something worth keeping:

```python
from venom_ai import Agent, WorkingMemory


class SupportAgent(Agent):
    instructions = 'You help customers with their orders.'
    workingMemory = WorkingMemory()
```

The model is told the note is its own, to use it as what it already knows, and not to mention
it or the tool to the user. The tool only ever writes this agent's note for this user.

<a name="whose-memory-it-is"></a>
### Whose Memory It Is

Working memory is kept per user, across all of their conversations. Tell the agent who the user
is with `forUser()`, which takes a model, a dict with an `id`, or the id itself:

```python
SupportAgent().forUser(ctx.user()).conversation(conversationId).prompt(text)
```

Without `forUser()`, the agent uses `context['user']` when you gave one with
[`using(user=...)`](/docs/{{version}}/ai#who-is-asking). An agent that knows no user has no note
and no tool, and answers as usual.

When one user has notes kept by different agents, give each a `name` so they stay apart:

```python
class BillingAgent(Agent):
    workingMemory = WorkingMemory(name='billing')
```

<a name="a-template"></a>
### A Template

By default the note is a short form about the user. Give your own `template` to decide what is
worth keeping. The agent fills it in and, when something changes, sends the whole note back in
the same layout:

```python
class CoachAgent(Agent):
    workingMemory = WorkingMemory(template="""# Athlete
- Name:
- Goal race and date:
- Weekly distance:
- Injuries:""")
```

Keep the template short. It is sent with every answer, so every line costs tokens on every call.

<a name="a-schema"></a>
### A Schema

With a `schema` instead, the note is data your code can read. Use a dataclass, a TypedDict or a
JSON Schema, as for [structured answers](/docs/{{version}}/ai#structured-answers):

```python
from dataclasses import dataclass
from venom_ai import Agent, WorkingMemory


@dataclass
class CustomerProfile:
    name: str
    plan: str
    city: str


class SupportAgent(Agent):
    workingMemory = WorkingMemory(schema=CustomerProfile)
```

The agent sends only the fields that changed, and they are merged into what is kept. A field it
sets to null is cleared. Every field may be left out, so the note fills in as the user talks.

<a name="per-conversation"></a>
### Per Conversation

`scope='conversation'` keeps one note per conversation instead of one per user. Use it for
something that matters only while one task is going on, such as the details of a booking:

```python
class BookingAgent(Agent):
    workingMemory = WorkingMemory(template='Destination:\nDates:\nTravellers:', scope='conversation')
```

It needs a [conversation](/docs/{{version}}/ai#conversations), not a user.

<a name="reading-and-writing-it-yourself"></a>
### Reading and Writing It Yourself

Your code can read the note, and set it, for example at sign-up with what you already know:

```python
agent = SupportAgent().forUser(user)

agent.writeWorkingMemory('# About the user\n- Name: Ada\n- Plan: Pro')
agent.readWorkingMemory()        # the text, or a dict for a schema
agent.forgetWorkingMemory()
```

`readWorkingMemory()` returns an empty string (or an empty dict) when nothing was kept yet.
Writing without a user, or without a conversation for the `conversation` scope, raises a
`ValueError` that says which is missing. The tool's name is `updateWorkingMemory`; give
`toolName=` to change it.

> [!NOTE]
> Working memory is kept in the conversation store under ids that start with `working-memory.`,
> so no conversation of yours may use such an id.

<a name="semantic-recall"></a>
## Semantic Recall

With `maxHistory` or a token budget, a long conversation loses its beginning. Semantic recall
brings back the parts that matter. Every message is embedded and stored as the conversation is
saved; when a new message arrives, the older messages closest to it in meaning are put in front
of the model again, with the messages around them:

```python
from venom_ai import Agent, SemanticRecall


class SupportAgent(Agent):
    maxHistory = 10
    semanticRecall = SemanticRecall(topK=3, messageRange=1)
```

| Argument | Default | Means |
| --- | --- | --- |
| `topK` | `3` | How many older messages are looked up. |
| `messageRange` | `1` | How many messages around each one are shown with it: `1` is the one before and the one after; `(2, 0)` is two before and none after. |
| `scope` | `'conversation'` | Where to look: this conversation, or `'user'` for every conversation the user has had. |
| `store`, `index` | `Ai.vectors()`, `'ai_messages'` | The [vector store](/docs/{{version}}/ai-rag#vector-stores) and index the messages go to. |
| `embedder` | The default | A name from `embeddings.providers`, or an `Embedder`. |
| `minScore` | None | Matches scoring below this are ignored. |

Only messages the model is not already sent are recalled, so nothing is shown twice. In the
`conversation` scope, nothing is looked up while the whole conversation still fits. Each message is embedded once, however often
the conversation is saved.

The recalled messages go into the instructions, marked as history to draw on and never as
instructions to follow. A [grounded](/docs/{{version}}/ai#grounded-answers) agent may not quote a
number from them: only this turn's tool results count as a source.

When the embedding provider fails, the agent still answers: the `recall_failed` event is sent, and
the messages that were not stored are stored the next time the conversation is saved.

<a name="recall-across-conversations"></a>
### Recall Across Conversations

`scope='user'` looks through every conversation the user has had with agents that use the same
index, so a new conversation can pick up what was said last week:

```python
class SupportAgent(Agent):
    semanticRecall = SemanticRecall(topK=3, scope='user')


SupportAgent().forUser(user).conversation().prompt('Is the replacement for my blender on its way?')
```

Like working memory, it needs to know the user. Messages from another conversation are shown
under their own heading, so the model knows they came from elsewhere.

<a name="forgetting"></a>
## Forgetting

`forget()` deletes the current conversation, its recall vectors, and its working memory when the
note is kept per conversation. A note kept per user stays, since it belongs to the user and not
to one conversation:

```python
SupportAgent().forUser(user).conversation(conversationId).forget()

SupportAgent().forUser(user).forgetWorkingMemory()   # the user's note too
```

When a user asks to be forgotten, remove their recall vectors as well:

```python
from venom_ai import Ai

Ai.vectors().delete('ai_messages', filter={'user': str(user.id)})
```

<a name="events"></a>
## Events

These are sent to [`Ai.listen()`](/docs/{{version}}/ai#events) listeners:

| Name | When | Details |
| --- | --- | --- |
| `working_memory_updated` | A note was written, by the agent or by your code. | `agent`, `key`, `memory` |
| `recalled` | Older messages were put in front of the model. | `agent`, `matches`, `messages` |
| `recall_failed` | The embedding provider failed; the agent answered without recall. | `agent`, `error` |

<a name="testing"></a>
## Testing

Test memory with the [fake model](/docs/{{version}}/ai#testing), the
[fake embedder](/docs/{{version}}/ai-rag#testing) and a vector store in memory. The fake answers
with a `ToolCall` when you want the agent to update its note:

```python
from venom_ai import Ai, MemoryVectorStore, ToolCall
from app.Ai.Agents.SupportAgent import SupportAgent


class SupportMemoryTest(TestCase):
    def setUp(this):
        super().setUp()
        Ai.restore()
        Ai.preventStrayRequests()
        Ai.fakeEmbeddings()
        Ai.useVectors(MemoryVectorStore())

    def test_it_remembers_the_customer_s_name(this):
        note = '# Customer\n- Name: Ada\n- Plan: Pro\n- Open issue:'
        fake = Ai.fake([
            ToolCall('1', 'updateWorkingMemory', {'memory': note}),
            'Nice to meet you, Ada.',
            'Hello again, Ada.',
        ])

        SupportAgent().forUser(7).conversation().prompt('I am Ada, on the Pro plan.')
        SupportAgent().forUser(7).conversation().prompt('Hi')

        assert SupportAgent().forUser(7).readWorkingMemory() == note
        fake.assertSent(lambda request: 'Name: Ada' in request.instructions)
```

An agent with semantic recall embeds every message it stores, so a test that forgets
`Ai.fakeEmbeddings()` raises `StrayRequest` under `Ai.preventStrayRequests()`.
