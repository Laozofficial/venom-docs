# Logging

- [Introduction](#introduction)
- [Configuration](#configuration)
    - [Available Channel Drivers](#available-channel-drivers)
    - [Channel Prerequisites](#channel-prerequisites)
    - [The Line Format](#the-line-format)
- [Building Log Stacks](#building-log-stacks)
- [Writing Log Messages](#writing-log-messages)
    - [Contextual Information](#contextual-information)
    - [Writing to Specific Channels](#writing-to-specific-channels)
    - [Logging Exceptions](#logging-exceptions)
- [Creating Custom Channels](#creating-custom-channels)
    - [Channels Via a Callable](#channels-via-a-callable)
    - [Registering a Driver](#registering-a-driver)
- [Listening for Log Messages](#listening-for-log-messages)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

To help you learn more about what's happening within your application, Venom provides robust logging services that allow you to log messages to files, the system error log, and even to services of your own.

Venom logging is based on "channels". Each channel represents a specific way of writing log information. For example, the `single` channel writes log files to a single log file, while the `daily` channel starts a new file every day. Log messages may be written to multiple channels based on their severity.

Logging lives in Venom's core: `from venom import Log`. Every unhandled exception in a request is [reported](/docs/{{version}}/errors#reporting-exceptions) to the default channel automatically.

<a name="configuration"></a>
## Configuration

All of the configuration options that control your application's logging behavior are housed in the `config/logging.py` configuration file. This file allows you to configure your application's log channels, so be sure to review each of the available channels and their options. We'll review a few common options below.

By default, Venom will use the `stack` channel when logging messages. The `stack` channel is used to aggregate multiple log channels into a single channel. For more information on building stacks, check out the [documentation below](#building-log-stacks).

A new project's `config/logging.py`:

```python
from venom import env

config = {
    'default': env('LOG_CHANNEL', 'stack'),
    'channels': {
        'stack': {'driver': 'stack', 'channels': ['single']},
        'single': {'driver': 'single', 'path': 'storage/logs/venom.log', 'level': env('LOG_LEVEL', 'debug')},
    },
}
```

`default` names the channel `Log.info(...)` and the other level methods write to. `channels` defines every channel, each with a `driver` and the driver's options. Relative paths are relative to your project folder.

When the project has no `config/logging.py`, or the file has no `channels`, Venom uses its own defaults: the `stack`, `single`, `daily`, `stderr`, `null` and `emergency` channels, writing to `storage/logs/venom.log`, with `LOG_CHANNEL` and `LOG_LEVEL` read from `.env`.

<a name="available-channel-drivers"></a>
### Available Channel Drivers

Each log channel is powered by a "driver". The driver determines how and where the log message is actually recorded. The following log channel drivers are available in every Venom application:

| Name | Description |
|---|---|
| `single` | a single file channel, `storage/logs/venom.log` unless `path` says otherwise |
| `daily` | a file per day, `venom-2026-12-09.log`, keeping `days` of them |
| `stack` | a wrapper that writes to several channels at once |
| `stderr` | writes to standard error, which container platforms collect |
| `stdout` | writes to standard output |
| `errorlog` / `python` | hands each line to Python's standard `logging` module |
| `syslog` | writes to the system log |
| `slack` | posts each message to a Slack incoming webhook |
| `null` | discards every message |
| `array` | keeps messages in memory, for tests |
| `custom` | calls a factory you name to build the channel |

> [!NOTE]
> Laravel's channels are built on Monolog. Venom writes the same lines without it, and a `monolog` driver name is accepted as another name for `python`.

<a name="configuring-the-channel-name"></a>
#### The Options Every Channel Accepts

Every channel accepts a `level` option: the minimum level of messages it records. The levels, from least to most severe, are Laravel's (the RFC 5424 levels): **debug**, **info**, **notice**, **warning**, **error**, **critical**, **alert** and **emergency**:

```python
'alerts': {'driver': 'stderr', 'level': 'critical'},
```

<a name="configuring-the-single-and-daily-channels"></a>
#### Configuring the Single and Daily Channels

The `single` and `daily` channels have these options:

| Name | Description | Default |
|---|---|---|
| `path` | the log file; `daily` adds the date before the extension | `storage/logs/venom.log` |
| `permission` | the log file's permissions, as an octal string such as `'0664'` | left as created |
| `days` | (`daily` only) how many days of files to keep | `14` |

```python
'daily': {
    'driver': 'daily',
    'path': 'storage/logs/venom.log',
    'level': env('LOG_LEVEL', 'debug'),
    'days': 14,
},
```

<a name="configuring-the-python-and-syslog-channels"></a>
#### Configuring the Python and Syslog Channels

The `errorlog` and `python` channels write through Python's `logging` module, to the logger named by `logger` (`venom` by default). Use them when your host collects the standard logging output, or to reuse handlers you already configured:

```python
'python': {'driver': 'python', 'logger': 'myapp'},
```

The `syslog` channel identifies itself with `ident` (`venom` by default). On Windows, which has no syslog, it writes through the `logging` module instead:

```python
'syslog': {'driver': 'syslog', 'ident': 'shop', 'level': 'warning'},
```

<a name="configuring-the-slack-channel"></a>
#### Configuring the Slack Channel

The `slack` driver posts each message to a Slack [incoming webhook](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks), through Venom's [HTTP client](/docs/{{version}}/http-client). It requires a `url` option, the webhook URL Slack gave you:

```python
'slack': {
    'driver': 'slack',
    'url': env('LOG_SLACK_WEBHOOK_URL'),
    'username': 'Venom Log',
    'emoji': ':boom:',
    'level': 'critical',
},
```

The channel only records `critical` messages and above unless you set another `level`, so Slack hears about what someone must see, not every line. Its other options:

| Name | Description | Default |
|---|---|---|
| `username` | the name the message is posted as | `Venom Log` |
| `emoji` | the icon: an emoji such as `:boom:`, or an image URL | `:boom:` |
| `channel` | a Slack channel to post to, instead of the webhook's own | the webhook's |
| `short` | post a one-line title (`production.CRITICAL: Disk full`) instead of the message with its level, environment and context | `False` |
| `context` | include the message's context as JSON | `True` |

A failed post raises an exception. Inside a [stack](#building-log-stacks) with `ignore_exceptions` set to `True`, the other channels still write when Slack cannot be reached.

<a name="channel-prerequisites"></a>
### Channel Prerequisites

The file channels create `storage/logs` (or the folder of their `path`) when they first write. Make sure the user your web server runs as may write there.

<a name="the-line-format"></a>
### The Line Format

Lines look like Laravel's: the time, the environment (`APP_ENV`) and the level, the message, and the context as JSON when there is any:

```
[2026-12-09 10:15:02] local.INFO: User signed in {"id": 7}
[2026-12-09 10:15:04] local.ERROR: Payment failed {"order": 9}
```

<a name="building-log-stacks"></a>
## Building Log Stacks

As mentioned previously, the `stack` driver allows you to combine multiple channels into a single log channel for convenience. To illustrate how to use log stacks, let's take a look at an example configuration that you might see in a production application:

```python
from venom import env

config = {
    'default': env('LOG_CHANNEL', 'stack'),
    'channels': {
        'stack': {
            'driver': 'stack',
            'channels': ['daily', 'stderr'],
            'ignore_exceptions': False,
        },
        'daily': {
            'driver': 'daily',
            'path': 'storage/logs/venom.log',
            'level': 'debug',
            'days': 14,
        },
        'stderr': {
            'driver': 'stderr',
            'level': 'error',
        },
    },
}
```

Let's dissect this configuration. First, notice our `stack` channel aggregates two other channels via its `channels` option: `daily` and `stderr`. So, when logging messages, both of these channels will have the opportunity to log the message. However, as we will see below, whether these channels actually log the message may be determined by the message's severity / "level".

<a name="log-levels"></a>
#### Log Levels

Take note of the `level` configuration option present on the `daily` and `stderr` channel configurations in the example above. This option determines the minimum "level" a message must be in order to be logged by the channel.

So, imagine we log a message using the `debug` method:

```python
Log.debug('An informational message.')
```

Given our configuration, the `daily` channel will write the message to its file; however, since the message is not `error` or higher, it will not be written to standard error. However, if we log an `emergency` message, it will be written to both, since the `emergency` level is above the minimum level threshold for both channels:

```python
Log.emergency('The system is down!')
```

When `ignore_exceptions` is `True`, a channel in the stack that fails (a full disk, say) is skipped and the others still write. When it is `False`, the failure is raised.

<a name="writing-log-messages"></a>
## Writing Log Messages

You may write information to the logs using the `Log` facade. As previously mentioned, the logger provides the eight logging levels defined in the RFC 5424 specification: **emergency**, **alert**, **critical**, **error**, **warning**, **notice**, **info** and **debug**:

```python
from venom import Log

Log.emergency(message)
Log.alert(message)
Log.critical(message)
Log.error(message)
Log.warning(message)
Log.notice(message)
Log.info(message)
Log.debug(message)
```

You may call any of these methods to log a message for the corresponding level. By default, the message will be written to the default log channel as configured by your `logging` configuration file:

```python
from venom import Log, public, view
from app.Http.Controllers.Controller import Controller
from app.Models import User


class UserController(Controller):
    @public
    def show(this, id):
        """Show the profile for the given user."""
        Log.info('Showing the user profile for user: {id}'.format(id=id))

        return view('user.profile', {
            'user': User.findOrFail(id),
        })
```

`Log.log` takes the level as its first argument, which is handy when the level is decided at run time. An unknown level raises a `ValueError` that lists the valid ones:

```python
Log.log('warning', 'Disk usage at 90%')
```

<a name="contextual-information"></a>
### Contextual Information

A dict of contextual data may be passed to the log methods. This contextual data will be formatted and displayed with the log message:

```python
Log.info('User {id} failed to login.'.format(id=user.id), {'id': user.id})
```

Occasionally, you may wish to specify some contextual information that should be included with all subsequent log entries in a particular channel. `withContext` returns a logger that adds the given context to every message written through it:

```python
from venom import Log, Str

logger = Log.withContext({'request_id': Str.uuid()})

logger.info('Starting checkout')
logger.info('Payment captured', {'amount': 4500})   # both lines carry request_id
```

`withoutContext()` returns the same logger without it.

> [!NOTE]
> In Laravel, `Log::withContext` changes the context of the channel for the rest of the request. Venom's returns a new logger and leaves the facade as it was; keep the returned logger, or use `shareContext` below.

If you would like to share contextual information across *all* logging channels, you may use `Log.shareContext`. This method will provide the contextual information to all created channels and any channels that are subsequently created. Typically, `shareContext` should be called from a middleware:

```python
import uuid

from venom import Log, Middleware, public


class AssignRequestId(Middleware):
    @public
    def handle(this, request, next):
        requestId = str(uuid.uuid4())

        Log.shareContext({'request-id': requestId})

        response = next(request)
        response.headers['Request-Id'] = requestId
        return response
```

Shared context stays until it is cleared, across requests too, so clear it once it no longer applies:

```python
Log.flushSharedContext()
```

The context a message carries is merged in this order, later entries winning: the shared context, the logger's `withContext`, then the dict passed to the call.

<a name="writing-to-specific-channels"></a>
### Writing to Specific Channels

Sometimes you may wish to log a message to a channel other than your application's default channel. You may use the `channel` method on the `Log` facade to retrieve and log to any channel defined in your configuration file:

```python
Log.channel('slack').info('Something happened!')
```

If you would like to create an on-demand logging stack consisting of multiple channels, you may use the `stack` method:

```python
Log.stack(['single', 'slack']).info('Something happened!')
```

`driver` is another name for `channel`, and `Log.getDefaultDriver()` returns the name of the default channel. Asking for a channel that is not configured raises a `ValueError` that tells you to add it to `config/logging.py`.

<a name="on-demand-channels"></a>
#### On-Demand Channels

It is also possible to create an on-demand channel by providing the configuration at runtime without that configuration being present in your application's `logging` configuration file. To accomplish this, you may pass a configuration dict to the `Log` facade's `build` method:

```python
Log.build({
    'driver': 'single',
    'path': 'storage/logs/custom.log',
}).info('Something happened!')
```

Channels are built once and reused. `Log.forgetChannel('daily')` drops one so it is built again from the configuration, and `Log.forgetChannel()` drops them all.

<a name="logging-exceptions"></a>
### Logging Exceptions

Pass an exception as the message and Venom writes its class and message as the line, and its full traceback in the context under `exception`:

```python
try:
    importProducts(feed)
except Exception as error:
    Log.error(error, {'feed': feed.url})
```

```
[2026-12-09 10:20:11] production.ERROR: ValueError: price is not a number {"feed": "https://...", "exception": "Traceback (most recent call last): ..."}
```

An exception anywhere in the context is written as its traceback too, so `Log.error('Import failed', {'exception': error})` gives the same detail with a message of your own.

<a name="creating-custom-channels"></a>
## Creating Custom Channels

<a name="channels-via-a-callable"></a>
### Channels Via a Callable

If you would like to define an entirely custom channel, you may specify a `custom` driver type in your `config/logging.py` configuration file. Your configuration should include a `via` option that names the function which will be invoked to create the channel:

```python
'channels': {
    'example-custom-channel': {
        'driver': 'custom',
        'via': 'app.Logging.CreateCustomLogger.create',
    },
},
```

`via` is a dotted path, or `module:function`. The function receives the channel's configuration dict. It may return a function that is called with every record:

```python
# app/Logging/CreateCustomLogger.py
import json
import urllib.request


def create(config):
    def send(record):
        body = json.dumps({'level': record.level, 'message': record.message}).encode()
        urllib.request.urlopen(config['url'], body)

    return send
```

Or it may return a `Channel` of its own, as below. A record has `level`, `message`, `context`, `channel` and `time` attributes, and `record.formatted(environment)` gives the Laravel-shaped line.

<a name="registering-a-driver"></a>
### Registering a Driver

To use a driver name of your own in `config/logging.py`, extend `venom.log.Channel`, implement `write`, and register a factory with `Log.extend`. The factory receives the channel's configuration. Register it in a [service provider](/docs/{{version}}/providers):

```python
from venom.log import Channel


class PapertrailChannel(Channel):
    def __init__(this, config):
        super().__init__('papertrail', config)

    def write(this, record):
        sendToPapertrail(this.config['endpoint'], record.formatted('production'))
```

```python
from venom import Log, ServiceProvider, public
from app.Logging import PapertrailChannel


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Log.extend('papertrail', lambda config: PapertrailChannel(config))
```

```python
'papertrail': {'driver': 'papertrail', 'endpoint': 'logs.example.com:12345', 'level': 'warning'},
```

A `Channel` filters by its `level` option for you: `write` is only called for records at or above it.

<a name="listening-for-log-messages"></a>
## Listening for Log Messages

`Log.listen` registers a function that receives every record written through the facade, after its channel has written it. It is useful for counting errors or forwarding them somewhere else:

```python
from venom import Log

Log.listen(lambda record: record.level in ('error', 'critical') and alertTeam(record.message))
```

<a name="testing"></a>
## Testing

`Log.fake()` stops every channel from writing and records the messages instead. It returns a fake with assertions:

```python
from venom import Log
from venom.testing import TestCase


class CheckoutTest(TestCase):
    def test_a_declined_card_is_logged(this):
        fake = Log.fake()

        this.post('/checkout', {'card': '4000000000000002'})

        fake.assertLogged('warning', 'declined')
        fake.assertLogged('warning', lambda record: record.context.get('order') is not None)
        fake.assertNotLogged('error')

        Log.restore()
```

| Method | Asserts |
|---|---|
| `assertLogged(level, match=None)` | a message was logged at the level; `match` is text the message contains, or a function of the record |
| `assertNotLogged(level, match=None)` | no such message was logged |
| `assertNothingLogged()` | nothing was logged at all |

`fake.records()` returns every record, and `fake.logged(level)` the ones at a level. `Log.restore()` puts the real channels back.

The `array` driver is the other way to keep logs in memory. Its records are on the channel:

```python
records = Log.channel('memory').getLogger().records
```
