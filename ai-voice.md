# AI Agents: Voice

- [Introduction](#introduction)
- [Configuration](#configuration)
- [Speaking](#speaking)
- [Listening](#listening)
- [Agents That Answer Aloud](#agents-that-answer-aloud)
    - [A Voice Note In, a Spoken Answer Out](#a-voice-note-in-a-spoken-answer-out)
    - [An Agent's Own Voice](#an-agents-own-voice)
- [Audio](#audio)
- [Adding a Voice](#adding-a-voice)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Some users would rather talk than type: a driver asking where a delivery is, a customer sending a
voice note. `Voice` turns text into speech and speech into text, and an agent can take a recording
as its question and give its answer as sound.

```python
from venom_ai import Voice

audio = Voice.speak('Your order has shipped and arrives on Friday.')
audio.save('storage/app/replies/1042.mp3')

text = Voice.listen(request.file('recording'))
```

<a name="configuration"></a>
## Configuration

Voices are listed under `voice` in `config/ai.py`. The `openai` driver uses OpenAI's speech and
transcription APIs through its package, so install `venom-ai[openai]`:

```python
'voice': {
    'default': 'openai',
    'drivers': {
        'openai': {
            'driver': 'openai',
            'key': env('OPENAI_API_KEY'),
            'speaker': 'coral',
            'instructions': 'Speak calmly and warmly.',
        },
    },
},
```

| Setting | What it does |
| --- | --- |
| `speaker` | The voice it speaks in. `'alloy'` unless you set one. |
| `speech_model` | The model that speaks: `'gpt-4o-mini-tts'` unless you set one. |
| `listening_model` | The model that listens: `'gpt-4o-mini-transcribe'` unless you set one. |
| `format` | The sound it writes: `'mp3'` (the default), `'opus'`, `'aac'`, `'flac'`, `'wav'` or `'pcm'`. |
| `instructions` | How to speak: the tone, the pace, an accent. |
| `language` | The language it listens for, such as `'en'`, when you know it. |

The driver also takes the `key`, `base_url`, `organization` and `timeout` settings of the
[OpenAI provider](/docs/{{version}}/ai#configuration). With no `voice` section at all, the `openai`
voice uses the key and address of your `openai` provider.

<a name="speaking"></a>
## Speaking

`Voice.speak()` returns an `Audio`. Choose the voice it speaks in, and any setting above, per call:

```python
audio = Voice.speak('Welcome back.', speaker='verse', format='wav')
```

Return it from a controller and it is sent as sound, with the right content type:

```python
def greeting(this, request):
    return Voice.speak('Good morning. How can I help?')
```

<a name="listening"></a>
## Listening

`Voice.listen()` returns what was said, as text. Give it an uploaded file, the path of a file, raw
bytes, or an `Audio`:

```python
text = Voice.listen(request.file('recording'))
text = Voice.listen('storage/app/calls/81.m4a')
```

The file's name and type travel with it, so the service knows how to read it. Pass `language` for
one call when you know it: `Voice.listen(upload, language='fr')`.

<a name="agents-that-answer-aloud"></a>
## Agents That Answer Aloud

<a name="a-voice-note-in-a-spoken-answer-out"></a>
### A Voice Note In, a Spoken Answer Out

`answerAloud()` runs the agent and speaks its answer. Give it text, or a recording, which is
listened to first:

```python
class VoiceController:
    def ask(this, request):
        response = SupportAgent().conversation(request.input('conversation')).answerAloud(request.file('recording'))

        response.heard     # 'Where is order 1042?'
        response.text      # 'Order 1042 shipped yesterday.'
        response.audio     # the answer as an Audio

        return response
```

Everything else is the agent you already have: its tools, its conversation, its confirmation
step. An action waiting for the user's yes is read out too, so they can answer by voice and you
call `agent.confirm()`. Returned from a controller, the response is JSON as usual, with two more
fields: `audio`, a `data:` address an `<audio>` element plays as it is, and `heard`.

```javascript
const answer = await fetch('/voice/ask', { method: 'POST', body: form }).then(response => response.json());
new Audio(answer.audio).play();
```

<a name="an-agents-own-voice"></a>
### An Agent's Own Voice

`speaker` picks the voice an agent speaks in, and `voice` the configured voice it uses:

```python
class ConciergeAgent(Agent):
    instructions = 'You are the hotel concierge.'
    voice = 'studio'
    speaker = 'marin'
```

`agent.speak(text)` and `agent.listen(audio)` use the agent's voice outside a run.

<a name="audio"></a>
## Audio

An `Audio` holds the bytes of a sound and what kind of file they are:

```python
audio.data          # the bytes
audio.mediaType     # 'audio/mpeg'
audio.extension     # 'mp3'
audio.save('storage/app/replies/1042.mp3')
audio.base64()
audio.dataUrl()     # 'data:audio/mpeg;base64,...'
audio.toResponse()

Audio.of(request.file('recording'))     # from an upload, a path or bytes
```

<a name="adding-a-voice"></a>
## Adding a Voice

A voice is a class with `speak()` and `listen()`. Register it in a service provider's `boot()`:

```python
from venom_ai import Audio, Voice, VoiceProvider


class StudioVoice(VoiceProvider):
    name = 'studio'

    def speak(this, text, speaker=None, **options):
        return Audio(studioClient.synthesize(text, voice=speaker or 'default'), 'audio/mpeg')

    def listen(this, audio, **options):
        return studioClient.transcribe(Audio.of(audio).data)


Voice.extend('studio', lambda config: StudioVoice(config))
```

Then use `'driver': 'studio'` under `voice.drivers` in `config/ai.py`. `Voice.use(name, voice)`
gives a voice by hand.

<a name="testing"></a>
## Testing

`Voice.fake()` speaks and listens without calling any service. What it speaks is the bytes
`speech:` followed by the text; what it hears comes from the list you give it, in order:

```python
from venom_ai import Ai, ToolCall, Voice


def test_a_voice_note_is_answered_aloud():
    voice = Voice.fake(['Where is order 1042?'])
    Ai.fake([ToolCall('1', 'orderStatus', {'orderNumber': '1042'}), 'It shipped yesterday.'])

    response = SupportAgent().answerAloud(b'recorded speech')

    assert response.heard == 'Where is order 1042?'
    voice.assertSpoke('It shipped yesterday.')
    voice.assertListened(1)

    Voice.restore()
```

With `Ai.preventStrayRequests()` on, a test that uses a real voice without faking it fails at once.
`voice.spoken` and `voice.listened` hold everything the fake was given, and `assertNothingSpoken()`
checks that nothing was said.
