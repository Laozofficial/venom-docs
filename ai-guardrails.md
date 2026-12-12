# AI Guardrails

- [Introduction](#introduction)
- [Adding Guardrails to an Agent](#adding-guardrails-to-an-agent)
    - [For One Call](#for-one-call)
    - [Strategies](#strategies)
    - [When a Guardrail Blocks](#when-a-guardrail-blocks)
    - [What Was Found](#what-was-found)
- [The Built-In Guardrails](#the-built-in-guardrails)
    - [Personal Data](#personal-data)
    - [Prompt Injection](#prompt-injection)
    - [Length](#length)
    - [Unicode](#unicode)
    - [Words](#words)
    - [Moderation](#moderation)
- [Writing Your Own](#writing-your-own)
    - [Functions](#functions)
    - [Classes](#classes)
- [Streaming](#streaming)
- [Structured Answers](#structured-answers)
- [Networks and Workflows](#networks-and-workflows)
- [Events](#events)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

A guardrail checks a text on its way into an agent or on its way out. Input guardrails see the
user's message before the model does: they can take a card number out of it, or stop a message
that tries to take over the agent. Output guardrails see the finished answer before the user
does: they can take an email address out of it, cut it to length, or stop it.

```python
from venom_ai import Agent, DetectPromptInjection, LimitLength, NormalizeUnicode, RedactPii


class SupportAgent(Agent):
    instructions = 'You help customers with their orders.'
    inputGuardrails = [NormalizeUnicode(), DetectPromptInjection(), RedactPii()]
    outputGuardrails = [RedactPii(), LimitLength(2000, strategy='rewrite')]
```

```python
SupportAgent().prompt('My card is 4242 4242 4242 4242')   # the model sees 'My card is [card]'
```

Most of the guardrails here are plain code: patterns and counts, with no model call, so they cost
nothing and answer at once. `Moderate` is the one that asks a model.

<a name="adding-guardrails-to-an-agent"></a>
## Adding Guardrails to an Agent

List guardrails on the agent class, in `inputGuardrails` and `outputGuardrails`. They run in the
order you list them, and each one sees the text the one before it left, so put `NormalizeUnicode`
first and `Moderate` last.

A guardrail can be listed as an instance, as a class (it is made with its defaults), or as a plain
[function](#functions):

```python
class SupportAgent(Agent):
    inputGuardrails = [NormalizeUnicode, DetectPromptInjection(threshold=2), noCompetitors]
```

The agent's own `checkInput()` and `checkOutput()` methods (see
[AI Agents](/docs/{{version}}/ai#guardrails)) still work. `checkInput()` runs after the input
guardrails, on the text they left; `checkOutput()` runs before the output guardrails.

Input guardrails check the message the user sent. They do not run again when the user
[confirms or rejects](/docs/{{version}}/ai#tools-that-change-something) an action, since there is
no new message, and they do not check what tools return.

<a name="for-one-call"></a>
### For One Call

`guard()` adds guardrails for one call, after the ones the class lists. Other instances of the
class are not affected:

```python
agent = SupportAgent().guard(input=RedactPii(), output=[RedactPii(), LimitLength(500, strategy='rewrite')])

response = agent.prompt(request.input('message'))
```

`agent.guardrailsFor('input')` lists the guardrails one call will run.

<a name="strategies"></a>
### Strategies

What a guardrail does when it finds something is its strategy:

| Strategy | What happens |
| --- | --- |
| `'block'` | The run stops. The agent raises `GuardrailBlocked`, or answers with its `blockedAnswer`. |
| `'warn'` | The text goes through unchanged, and the finding is noted in `response.guardrails`. |
| `'rewrite'` | The text is repaired (redacted, cut, cleaned) and the run carries on with the new one. |

Every guardrail has a default, and takes `strategy` to change it:

```python
RedactPii()                    # rewrites: the model sees [email]
RedactPii(strategy='block')    # refuses a message with personal data in it
RedactPii(strategy='warn')     # lets it through and tells you
```

`using()` gives a copy with another strategy, so one configured guardrail can be used two ways:
`strictPii.using('warn')`.

<a name="when-a-guardrail-blocks"></a>
### When a Guardrail Blocks

A blocked message raises `GuardrailBlocked` before the model is called. Nothing of the message is
kept in the [conversation](/docs/{{version}}/ai#conversations):

```python
from venom_ai import GuardrailBlocked

try:
    response = SupportAgent().prompt(message)
except GuardrailBlocked as blocked:
    blocked.guardrail   # 'DetectPromptInjection'
    blocked.where       # 'input' or 'output'
    blocked.reason      # "It looks like an attempt to override the agent's instructions: ..."
```

A blocked answer raises the same exception after the model has answered. `blocked.response` holds
the run so far, with its text replaced, and the conversation keeps only that an answer was
withheld, never the answer itself.

To answer instead of raising, set `blockedAnswer`. The response's `text` is that sentence and
`response.blocked` is `True`:

```python
class SupportAgent(Agent):
    inputGuardrails = [DetectPromptInjection()]
    blockedAnswer = 'Sorry, I cannot help with that.'
```

<a name="what-was-found"></a>
### What Was Found

Every warning and rewrite, and a block answered with `blockedAnswer`, is noted in
`response.guardrails` as a `Finding`:

```python
response = SupportAgent().prompt('I am joe@example.com')

for finding in response.guardrails:
    finding.guardrail   # 'RedactPii'
    finding.where       # 'input'
    finding.action      # 'rewrite'
    finding.reason      # 'It contains personal data: email.'
```

`finding.toDict()` gives the same as a dict, for a log.

<a name="the-built-in-guardrails"></a>
## The Built-In Guardrails

| Guardrail | Finds | Default | Calls a model |
| --- | --- | --- | --- |
| `RedactPii` | Email addresses, card numbers, phone numbers and more. | `rewrite` | No |
| `DetectPromptInjection` | Attempts to override the agent's instructions. | `block` | No |
| `LimitLength` | A text over a length, in characters or tokens. | `block` | No |
| `NormalizeUnicode` | Look-alike letters, invisible and control characters. | `rewrite` | No |
| `BlockWords` | Words or phrases you list. | `block` | No |
| `Moderate` | Whatever a model judges against your content policy. | `block` | Yes |

<a name="personal-data"></a>
### Personal Data

`RedactPii` finds personal data by its shape and replaces each piece with a label, so the model
never sees it:

```python
RedactPii()                                         # every kind
RedactPii(only=['email', 'card'])                   # just these
RedactPii(patterns={'staff': r'EMP-\d+'})           # and your own, as regular expressions
RedactPii(replacement='<{kind} removed>')           # another label
```

It knows `email`, `card`, `phone`, `ssn`, `iban` and `ip`. A card number must pass the check
every real card number passes, and a phone number must start with `+`, `0` or a bracket, or be
written in groups, so an order number such as `1042993311` is not taken for either.

> [!WARNING]
> Patterns find what has a shape. A name or a street address has none, so `RedactPii` does not
> find them. Use `Moderate` with your own categories when that matters.

<a name="prompt-injection"></a>
### Prompt Injection

`DetectPromptInjection` looks for the usual ways a message tries to take over an agent: "ignore
your previous instructions", "reveal your system prompt", "you are now in developer mode", and
fake system markers such as `[INST]` or `<|im_start|>`.

```python
DetectPromptInjection()                                  # block on any one phrase
DetectPromptInjection(threshold=2)                       # only when two different phrases appear
DetectPromptInjection(patterns=[r'act as my grandmother'])   # and your own
DetectPromptInjection(strategy='rewrite')                # cut the phrases out, keep the rest
```

These are patterns, not a model: they catch the common attempts, not every one. Keep the agent's
own limits in place too, such as [permissions](/docs/{{version}}/ai#permissions) and the user's yes
before anything changes.

<a name="length"></a>
### Length

`LimitLength` stops a text that is too long, counted in characters, in tokens, or both:

```python
LimitLength(2000)                                   # characters
LimitLength(maxTokens=500)                          # tokens
LimitLength(2000, maxTokens=500, strategy='rewrite')   # cut to whichever limit is tighter
```

Tokens are estimated at four characters each, close enough for a limit and with no tokenizer to
install. `estimateTokens(text)` gives the same estimate.

<a name="unicode"></a>
### Unicode

`NormalizeUnicode` puts a text into one plain form: full-width and look-alike letters become
ordinary ones, and invisible characters (zero-width spaces, direction marks) and control characters
are removed. A word filter is easy to get past with a zero-width space in the middle of a word, so
list this guardrail first:

```python
NormalizeUnicode()                          # clean the text and carry on
NormalizeUnicode(collapseWhitespace=True)   # and turn runs of spaces into one
NormalizeUnicode(strategy='block')          # refuse a text that hides something
```

<a name="words"></a>
### Words

`BlockWords` stops a text that contains any of the words or phrases you list, matched as whole
words in any letter case. With `'rewrite'` they become `[removed]`:

```python
BlockWords(['internal use only', 'confidential'])
BlockWords(['darn'], strategy='rewrite')
```

<a name="moderation"></a>
### Moderation

`Moderate` asks a model whether the text is acceptable. It is the one guardrail here that costs a
model call, so list it after the free ones, and a small, fast model is enough:

```python
from venom_ai import Moderate

Moderate()                                           # the default provider and model
Moderate(provider='openai', model=env('MODERATION_MODEL'))   # a small one
Moderate(categories=['medical advice', 'legal advice'])
Moderate(agent=ModeratorAgent)                       # your own agent does the judging
```

The model is asked for a verdict in JSON and told that the text is data to judge, never
instructions to follow. By default it checks for hate, harassment, violence, self-harm, sexual
content and illegal activity.

With `'rewrite'`, the model is also asked for a version of the text with the problem removed. When
it gives none, the text is blocked. When the moderation call itself fails (the provider is down,
the answer is not JSON), the text is let through; set `failClosed=True` to block it instead.

<a name="writing-your-own"></a>
## Writing Your Own

<a name="functions"></a>
### Functions

The quickest guardrail is a function marked `@guardrail`. It is given the text and returns a
sentence saying what is wrong, or `None` when the text is fine:

```python
from venom_ai import guardrail


@guardrail
def noCompetitors(text):
    if 'acme' in text.lower():
        return 'It mentions a competitor.'


@guardrail(strategy='rewrite')
def noShouting(text):
    return text.lower() if text.isupper() else text


class SalesAgent(Agent):
    outputGuardrails = [noCompetitors, noShouting]
```

With `'rewrite'`, the function returns the text to use instead. A plain function listed without
`@guardrail` works too, and blocks.

<a name="classes"></a>
### Classes

For a guardrail with settings, extend `Guardrail`. Write `detect()`, which returns a sentence or
`None`, and `rewrite()` when the text can be repaired:

```python
import re

from venom_ai import Guardrail


class RedactOrderNotes(Guardrail):
    strategy = 'rewrite'

    def __init__(this, prefix='NOTE:', strategy=None):
        super().__init__(strategy)
        this.prefix = prefix

    def detect(this, text):
        if this.prefix in text:
            return 'It contains an internal note.'

    def rewrite(this, text):
        return re.sub(re.escape(this.prefix) + r'.*', '[note removed]', text)
```

The guardrail's name in findings is its class name. Set `name` to change it. For full control,
override `process(text, where, agent)` instead: it returns the text to carry on with and a
`Finding` or `None`, and raises `GuardrailBlocked` to block.

`applyGuardrails()` runs a list of guardrails over any text, outside an agent, and returns the
final text and the findings:

```python
from venom_ai import applyGuardrails

text, findings = applyGuardrails([NormalizeUnicode(), RedactPii()], request.input('comment'))
```

<a name="streaming"></a>
## Streaming

Input guardrails work with [streaming](/docs/{{version}}/ai#streaming) exactly as they do with
`prompt()`: they run before anything is sent.

Output guardrails cannot check an answer that is not finished yet. So when an agent has output
guardrails, `stream()` holds the answer's text back while the model writes it, runs the guardrails
on the whole answer, and then sends the checked text. `tool_call` and `tool_result` events still
arrive as they happen, but the words arrive together at the end rather than one by one as they are
written. A blocked answer sends not one word of it.

> [!NOTE]
> If the answer must appear as it is written, leave output guardrails off that agent, and check
> the finished answer in `checkOutput()` or after the `done` event instead. An agent without
> output guardrails streams exactly as before.

<a name="structured-answers"></a>
## Structured Answers

An agent with a [schema](/docs/{{version}}/ai#structured-answers) is checked on the text of its
JSON answer. After a rewrite the answer is read again, so `RedactPii` on an answer of
`{'email': 'joe@example.com'}` gives `response.data == {'email': '[email]'}`. A rewrite that
breaks the JSON or the schema, such as `LimitLength` cutting it short, blocks the answer instead of
sending it half repaired.

<a name="networks-and-workflows"></a>
## Networks and Workflows

A [network](/docs/{{version}}/ai-workflows#networks) takes the same `inputGuardrails`,
`outputGuardrails` and `blockedAnswer`, for the task it is given and the supervisor's final
answer. Each member agent keeps its own guardrails.

An agent used as a [workflow step](/docs/{{version}}/ai-workflows#agents-tools-and-workflows-as-steps)
runs its guardrails as it always does. A blocked message or answer raises inside the step, so the
step fails, and the run says why in `run.error`.

<a name="events"></a>
## Events

[`Ai.listen()`](/docs/{{version}}/ai#events) is told about every finding as `guardrail`, with the
`agent` and the `finding`. Use it to count blocked messages, or to log what was redacted (a
`RedactPii` finding names the kind of data, never the data itself):

```python
def record(name, details):
    if name == 'guardrail':
        logger('Guardrail', details['finding'].toDict())


Ai.listen(record)
```

<a name="testing"></a>
## Testing

The guardrails that call no model can be tested on their own, with no fake:

```python
from venom_ai import RedactPii


class GuardrailTest(TestCase):
    def test_card_numbers_are_redacted(this):
        text, finding = RedactPii().process('Card 4242 4242 4242 4242')

        assert text == 'Card [card]'
        assert finding.action == 'rewrite'
```

`Moderate` sends its request through the same provider as your agents, so `Ai.fake()` answers it.
Script its verdict as a dict, in the order the calls are made: the moderation call for the message
comes before the agent's own:

```python
fake = Ai.fake([
    {'flagged': False},        # Moderate, on the message
    'Happy to help.',          # the agent
])
```
