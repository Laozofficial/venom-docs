# AI Agents: Observability

- [Introduction](#introduction)
- [Turning Tracing On](#turning-tracing-on)
    - [In the Configuration](#in-the-configuration)
    - [In Code](#in-code)
- [What a Trace Holds](#what-a-trace-holds)
    - [Keeping Content Out](#keeping-content-out)
- [Exporters](#exporters)
    - [Log and Console](#log-and-console)
    - [JSON Lines File](#json-lines-file)
    - [OpenTelemetry](#opentelemetry)
    - [Writing an Exporter](#writing-an-exporter)
- [Opening Your Own Spans](#opening-your-own-spans)
- [Testing](#testing)
- [The Playground](#the-playground)

<a name="introduction"></a>
## Introduction

When an agent gives a strange answer, you want to see what it did: which model it called, how
many tokens that took, which tools ran with which arguments, and what they returned. Tracing
records exactly that, step by step, with how long each step took.

One run of an agent is one **trace**. Inside it, every step is a **span**: one for the run, one for
every call to the model, and one for every tool call. An agent asked by another agent appears
under the tool call that asked it, in the same trace.

Tracing is off until you add an exporter, and while it is off it costs nothing: the agent runs
exactly as it does without it.

<a name="turning-tracing-on"></a>
## Turning Tracing On

<a name="in-the-configuration"></a>
### In the Configuration

Name the exporters in `config/ai.py`:

```python
'tracing': {
    'exporters': ['log', 'file'],
    'path': 'storage/logs/ai-traces.jsonl',
    'content': True,
},
```

The exporters are `log`, `console`, `file` and `otel`. `path` is where `file` writes, and defaults
to `storage/logs/ai-traces.jsonl`. With an empty list, tracing is off.

<a name="in-code"></a>
### In Code

`Tracing` is the shared tracer. Add exporters in a service provider's `boot()`, or in a script:

```python
from venom_ai import Tracing

Tracing.toLog()
Tracing.toFile('storage/logs/ai-traces.jsonl')
Tracing.toOpenTelemetry()
```

`Tracing.stop()` removes every exporter, and tracing costs nothing again.

<a name="what-a-trace-holds"></a>
## What a Trace Holds

Every span has a `traceId` (shared by every span of the trace), a `spanId`, the `parentId` of the
span it sits under, a `name`, a `kind`, its start and end times, its `duration` in milliseconds,
a `status` of `'ok'` or `'error'` with the `error`, and its `attributes`:

| Span | Kind | Attributes |
| --- | --- | --- |
| The run, named after the agent | `agent` | `agent`, `agentClass`, `conversationId`, `input`, `output`, `model`, `provider`, `steps`, `inputTokens`, `outputTokens`, `totalTokens`, `toolCalls`, `stopReason` |
| Each model call, named `step 1`, `step 2`... | `model` | `step`, `requestedModel`, `messages`, `tools`, `model`, `provider`, `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`, `totalTokens`, `stopReason`, `toolCalls` (the names), `output` |
| Each tool call, named after the tool | `tool` | `tool`, `callId`, `input` (the arguments), `output` (the result), `isError` |

A retry or a failover is recorded as an event on the model call's span, and an action waiting for
confirmation, an escalation or an ungrounded number as an event on the run's span. A tool that
fails, or a run that raises, ends its span with the `error` status. A streamed run is traced as it
is read; one that is stopped before it finishes ends with an error saying so.

<a name="keeping-content-out"></a>
### Keeping Content Out

Prompts, answers, tool arguments and tool results are recorded, cut to 2,000 characters. When they
may hold personal data you would rather not keep in your logs, keep them out, and only names,
timings and token counts are recorded:

```python
Tracing.withoutContent()
```

or `'content': False` in the configuration.

<a name="exporters"></a>
## Exporters

<a name="log-and-console"></a>
### Log and Console

`Tracing.toLog()` writes one line per span on the `venom_ai.trace` logger, so it lands wherever your
[logs](/docs/{{version}}/logging) go. A failed span is logged as an error. Pass a logger and a level
to change either: `Tracing.toLog(logger, logging.DEBUG)`. `Tracing.toConsole()` prints the same
lines on standard error, for a script.

```text
[4f1c9a2e] model step 1 812.4ms step=1 messages=1 tools=3 model=gpt-5 provider=openai inputTokens=412 outputTokens=38 cacheReadTokens=0 cacheWriteTokens=0 totalTokens=450 stopReason=tools
[4f1c9a2e] tool orderStatus 21.7ms tool=orderStatus callId=call_1 isError=False
[4f1c9a2e] model step 2 655.0ms step=2 messages=3 tools=3 model=gpt-5 provider=openai inputTokens=489 outputTokens=39 cacheReadTokens=0 cacheWriteTokens=0 totalTokens=528 stopReason=end
[4f1c9a2e] agent support 1490.2ms agent=support agentClass=SupportAgent model=gpt-5 provider=openai steps=2 inputTokens=901 outputTokens=77 totalTokens=978 toolCalls=1 stopReason=end
```

<a name="json-lines-file"></a>
### JSON Lines File

`Tracing.toFile(path)` appends one JSON object per span to the file, so it is easy to tail, search
and load:

```shell
tail -f storage/logs/ai-traces.jsonl
```

Each line is the span's `toDict()`: `traceId`, `spanId`, `parentId`, `name`, `kind`, `startedAt`,
`endedAt`, `duration`, `status`, `error`, `attributes` and `events`.

<a name="opentelemetry"></a>
### OpenTelemetry

`Tracing.toOpenTelemetry()` sends the spans to OpenTelemetry, so they reach Jaeger, Grafana Tempo,
Honeycomb, Datadog, Langfuse or anything else that reads it. Install the extra:

```shell
pip install "venom-ai[otel]"
```

The exporter uses the tracer provider your application already set up (with `opentelemetry-sdk`
and the exporter for your backend), and nests the spans the same way. Attributes are named the way
OpenTelemetry's tools for generative AI expect: `gen_ai.operation.name`, `gen_ai.request.model`,
`gen_ai.usage.input_tokens`, `gen_ai.tool.name` and so on; the others start with `venom_ai.`. Pass
a tracer of your own with `Tracing.toOpenTelemetry(tracer)`.

<a name="writing-an-exporter"></a>
### Writing an Exporter

An exporter is a class with `export(span)`, called when a span ends. Write `start(span)` too when it
must know a span the moment it opens, and `shutdown()` for anything to close:

```python
from venom_ai import Exporter, Tracing


class SlowCallAlert(Exporter):
    def export(this, span):
        if span.kind == 'model' and span.duration > 10000:
            notifyTheTeam(f'A model call took {span.duration / 1000:.0f} seconds.')


Tracing.export(SlowCallAlert())
```

An exporter that raises is logged and skipped: it never breaks an agent's run.

<a name="opening-your-own-spans"></a>
## Opening Your Own Spans

Code built on agents can put its own steps in the trace with `Tracing.span()`. Agents that run
inside the block appear under it:

```python
from venom_ai import Tracing

with Tracing.span('refund request', kind='workflow', order=order.id) as span:
    decision = RefundReviewer().prompt(order.summary())
    span.set('approved', decision.data['approved'])
    if decision.data['approved']:
        refund(order)
```

`span.set(name, value)` adds an attribute and `span.event(name, ...)` records a moment inside the
step. An exception raised in the block ends the span with the error, and is raised as usual. With no
exporter, the block runs as it is and the span goes nowhere.

For a step that does not fit in one block, open and close the span yourself:
`span = Tracing.start('import', kind='job')`, then `Tracing.end(span)`, or
`Tracing.end(span, error)` when it failed. `Tracing.current()` is the span open on this thread.

<a name="testing"></a>
## Testing

`Tracing.fake()` records spans in memory and nowhere else, and returns the recorder:

```python
from venom_ai import Ai, ToolCall, Tracing


def test_the_agent_looks_the_order_up():
    spans = Tracing.fake()
    Ai.fake([ToolCall('1', 'orderStatus', {'orderNumber': '1042'}), 'It has shipped.'])

    SupportAgent().prompt('Where is order 1042?')

    spans.assertTraced('tool', 'orderStatus')
    [trace] = spans.traces()
    assert [span.kind for span in trace] == ['agent', 'model', 'tool', 'model']
    assert spans.ofKind('model')[0].attributes['inputTokens'] == 10

    Tracing.stop()
```

The recorder has `spans`, `traces()` (grouped by trace, oldest first), `named(name)`,
`ofKind(kind)`, `clear()`, `assertTraced(kind, name)` and `assertNothingTraced()`. Call
`Tracing.stop()` at the end so the next test starts with tracing off.

<a name="the-playground"></a>
## The Playground

While you develop, open `/ai/playground` in the browser. It lists your agents (every `Agent` class
in `app/Ai/Agents`), lets you chat with each one with the answer streaming in, asks you to confirm
an action the way your users will be asked, and shows the last traces beside the chat: every model
call with its model, tokens and time, and every tool call with what went in and what came out.

The page is one file with no build step and nothing fetched from elsewhere.

> [!WARNING]
> The playground runs your agents for real, tools included. Point the app at test data while you
> use it.

The routes exist only while `APP_DEBUG` is on and `APP_ENV` is not `production`. Every request
checks both again, and the playground answers `404 Not Found` the moment either changes, so a
playground left in your code is never reachable in production. It also refuses requests from pages
on another site. Choose its address and its agents, or turn it off, in `config/ai.py`:

```python
'playground': {
    'path': '/ai/playground',
    'agents': ['app.Ai.Agents.SupportAgent.SupportAgent', 'app.Ai.Agents.BillingAgent.BillingAgent'],
},

'playground': False,     # never registered, even while developing
```
