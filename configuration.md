# Configuration

- [Introduction](#introduction)
    - [The Configuration Files](#the-configuration-files)
- [Environment Configuration](#environment-configuration)
    - [The .env File](#the-env-file)
    - [Environment Variable Types](#environment-variable-types)
    - [Retrieving Environment Configuration](#retrieving-environment-configuration)
    - [Real Environment Variables Win](#real-environment-variables-win)
    - [Securing Your Environment File](#securing-your-environment-file)
- [Determining the Current Environment](#determining-the-current-environment)
    - [What the Environment Changes](#what-the-environment-changes)
- [Accessing Configuration Values](#accessing-configuration-values)
    - [Injecting the Configuration](#injecting-the-configuration)
    - [Setting Configuration Values at Runtime](#setting-configuration-values-at-runtime)
- [Writing Your Own Configuration Files](#writing-your-own-configuration-files)
    - [Defaults](#defaults)
- [Configuration Caching](#configuration-caching)
- [Debug Mode](#debug-mode)
- [Maintenance Mode](#maintenance-mode)
    - [Bypassing Maintenance Mode](#bypassing-maintenance-mode)
    - [Pre-Rendering the Maintenance Mode View](#pre-rendering-the-maintenance-mode-view)
    - [Redirecting Maintenance Mode Requests](#redirecting-maintenance-mode-requests)
    - [Excluding Paths](#maintenance-mode-excluding-paths)
    - [Disabling Maintenance Mode](#disabling-maintenance-mode)
    - [Maintenance Mode and Queues](#maintenance-mode-queues)
- [The Application Key](#the-application-key)
- [Configuration in Tests](#configuration-in-tests)

<a name="introduction"></a>
## Introduction

All of the configuration files for a Venom application live in the `config` folder. Each file
configures one part of the framework, and every option is written out in the file, so you can read
what is available without looking anywhere else.

A configuration file is an ordinary Python file that defines a dict named `config`, the way Laravel's
`config/*.php` files return an array:

```python
# config/app.py
from venom import env

config = {
    'name': env('APP_NAME', 'Venom'),
    'env': env('APP_ENV', 'production'),
    'debug': env('APP_DEBUG', False),
    'url': env('APP_URL', 'http://localhost'),
    'timezone': 'UTC',
    'locale': 'en',
    'key': env('APP_KEY'),
}
```

<a name="the-configuration-files"></a>
### The Configuration Files

A new application comes with these files:

| File | Configures |
|---|---|
| `config/app.py` | The application's name, environment, debug mode, URL, timezone, locale and key. |
| `config/auth.py` | Authentication guards, user providers and password reset brokers. |
| `config/cache.py` | Cache stores (`array`, `database`, `file`, `redis`, `null`) and the key prefix. |
| `config/database.py` | Database connections for SQLite, MySQL, MariaDB and PostgreSQL. |
| `config/filesystems.py` | Storage disks (`local`, `public`, `s3`) and the links `storage:link` creates. |
| `config/hashing.py` | The password hashing driver (`pbkdf2`, `bcrypt` or `argon2`) and its cost. |
| `config/logging.py` | Log channels. |
| `config/mail.py` | Mailers (SMTP, SES, Postmark, Resend, Mailgun, sendmail, log, array, failover, round robin), the from address and Markdown mail. |
| `config/queue.py` | Queue connections (`sync`, `database`, `redis`, `null`) and failed job storage. |
| `config/services.py` | Credentials for third-party services, such as Socialite's GitHub and Google providers. |
| `config/session.py` | The session driver, lifetime and cookie settings. |

The `app` keys the framework reads are `name`, `env`, `debug`, `url`, `timezone`, `locale`,
`fallback_locale`, `schedule_timezone` and `key`. A new `config/app.py` leaves out `fallback_locale`
and `schedule_timezone`; add them when you need them:

```python
config = {
    # ...
    'locale': 'en',
    'fallback_locale': 'en',              # used when a translation is missing in the current locale
    'schedule_timezone': 'Africa/Lagos',  # the timezone scheduled tasks run in
}
```

<a name="environment-configuration"></a>
## Environment Configuration

It is often helpful to have different configuration values for each environment the application runs
in. You may want a different database on your computer than on the production server, or debug mode
on locally and off in production.

<a name="the-env-file"></a>
### The .env File

Venom reads a `.env` file in the root of your project when the application boots. Each line is one
variable, `KEY=value`:

```ini
APP_NAME=Blog
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog
DB_USERNAME=root
DB_PASSWORD="my secret password"
```

The rules are short:

- Blank lines, lines starting with `#`, and lines with no `=` are ignored.
- Spaces around the key and the value are removed.
- A value wrapped in matching double or single quotes has the quotes removed:
  `DB_PASSWORD="my secret password"` reads as `my secret password`.
- Everything after the first `=` is the value, so a `#` later on the line is part of the value, not a
  comment.

The `.env` file is read once, when the application boots. After you edit it, stop the development
server and start it again.

<a name="environment-variable-types"></a>
### Environment Variable Types

Every value in `.env` is text. To make configuration files easier to write, `env()` turns a few
special values into Python values, the way Laravel's `env()` does:

| `.env` value | `env()` value |
|---|---|
| `true`, `1`, `yes`, `on` | `True` |
| `false`, `0`, `no`, `off` | `False` |
| `null` | `None` |
| empty (`KEY=`) | `''` |
| anything else | the text, unchanged |

The comparison ignores case, so `TRUE` and `Yes` are `True` too.

Numbers stay text: `DB_PORT=3306` is the string `'3306'`. Convert it where you use it if you need a
number:

```python
'lifetime': int(env('SESSION_LIFETIME', 120)),
```

<a name="retrieving-environment-configuration"></a>
### Retrieving Environment Configuration

Read an environment variable with the `env()` helper. The second argument is the default, returned
when the variable is not set at all:

```python
from venom import env

debug = env('APP_DEBUG', False)
region = env('AWS_DEFAULT_REGION', 'us-east-1')
```

Call `env()` only inside your configuration files, and read the configured value everywhere else with
`config()`. That keeps every environment variable your application depends on listed in one place,
next to its default.

<a name="real-environment-variables-win"></a>
### Real Environment Variables Win

A variable that is already set in the process's environment is never overwritten by `.env`. On a
server you can therefore leave `.env` out and set the values in your hosting panel, your process
manager or your container instead:

```shell
APP_ENV=production APP_DEBUG=false venom serve
```

<a name="securing-your-environment-file"></a>
### Securing Your Environment File

Your `.env` file should not be committed to source control: each developer and each server needs its
own, and it holds secrets such as database passwords and the application key. A new project's
`.gitignore` already lists `.env`.

Commit `.env.example` instead, with placeholder values, so the next person knows which variables to
fill in. They copy it and generate their own key:

```shell
cp .env.example .env
venom key:generate
```

> [!WARNING]
> `venom new` writes the generated `APP_KEY` into `.env.example` as well. Empty that value before
> your first commit.

<a name="determining-the-current-environment"></a>
## Determining the Current Environment

The current environment is the `APP_ENV` variable, read into `config('app.env')`. A new project sets
`APP_ENV=local`; when the variable is missing, the environment is `production`.

```python
from venom import config

if config('app.env') == 'local':
    ...

if config('app.env') in ('staging', 'production'):
    ...
```

You may name your environments as you like. Venom itself gives two names a meaning, `testing` and
`production`, and the scheduler can filter on any name.

<a name="what-the-environment-changes"></a>
### What the Environment Changes

| Where | What happens |
|---|---|
| CSRF protection | Skipped when `APP_ENV` is `testing`, as Laravel skips it under its test runner. |
| `RefreshDatabase` | Refuses to run when `APP_ENV` is `production`, because it drops every table. |
| The scheduler | A task with `.environments('production')` runs only in the environments it names. |
| Logging | Every log line carries the environment name, for example `[2026-12-09 10:00:00] local.ERROR: ...`. |

For example, a task that should only run on the production server:

```python
# routes/console.py
from venom import Schedule

Schedule.command('reports:send').daily().environments('production')
```

<a name="accessing-configuration-values"></a>
## Accessing Configuration Values

Read a configuration value anywhere in your application with the `config()` helper. Use "dot" syntax:
the file name first, then the keys inside the dict.

```python
from venom import config

name = config('app.name')
host = config('database.connections.mysql.host')
```

The second argument is a default, returned when the key does not exist:

```python
timezone = config('app.timezone', 'UTC')
```

`config('mail.mailers')` returns a whole nested dict, `config('app')` the whole dict of a file, and
`config()` with no argument every file:

```python
everything = config()
mailers = config('mail.mailers')
```

`config()` works in controllers, middleware, commands, jobs and your own classes.

<a name="injecting-the-configuration"></a>
### Injecting the Configuration

A controller action may also ask for the configuration by type hint, with `ctx.Config`. The object it
receives has `get`, `has`, `set` and `all`:

```python
from venom import Controller, ctx


class SettingsController(Controller):
    def show(this, config: ctx.Config):
        return {
            'name': config.get('app.name'),
            'timezone': config.get('app.timezone', 'UTC'),
            'has_github': config.has('services.github.client_id'),
        }
```

`has` is true when the key exists, even if its value is `None`. `all()` returns every file, like
`config()`.

<a name="setting-configuration-values-at-runtime"></a>
### Setting Configuration Values at Runtime

`set` changes a value for the rest of the running process:

```python
def preview(this, config: ctx.Config):
    config.set('app.debug', True)
    ...
```

> [!NOTE]
> Laravel sets values with `config(['app.debug' => true])`. Venom's `config()` only reads; use
> `ctx.Config`'s `set` in an action, or `setConfig('app.debug', True)` from `venom.support.config`
> anywhere else.

A value set at runtime is not written to any file, and it does not reconfigure a service the framework
has already built from the old value. Sessions, cache stores, mailers and the rest are configured once,
when the application boots.

<a name="writing-your-own-configuration-files"></a>
## Writing Your Own Configuration Files

Any Python file in `config` becomes a configuration file, named after the file. Create
`config/billing.py`:

```python
from venom import env

config = {
    'currency': env('BILLING_CURRENCY', 'NGN'),
    'trial_days': 14,
    'plans': {
        'starter': {'price': 5000, 'seats': 3},
        'team': {'price': 20000, 'seats': 20},
    },
}
```

And read it like any other:

```python
config('billing.currency')
config('billing.plans.team.seats')   # 20
```

A few rules apply to the folder:

- Files whose name starts with `_`, such as `__init__.py`, are skipped.
- Every other file must define a dict named `config`. A file that does not stops the application with
  an error that names the file.
- The files are loaded in alphabetical order when the application boots.

<a name="defaults"></a>
### Defaults

Venom has built-in defaults for the `app` file, so an application without `config/app.py` still
boots. They read the same environment variables:

| Key | Default |
|---|---|
| `app.name` | `env('APP_NAME', 'Venom')` |
| `app.env` | `env('APP_ENV', 'production')` |
| `app.debug` | `env('APP_DEBUG', False)` |
| `app.url` | `env('APP_URL', 'http://localhost:8000')` |
| `app.timezone` | `'UTC'` |
| `app.locale` | `'en'` |

Your `config/app.py` is merged over these defaults key by key, so a key you leave out of your file
keeps its default.

<a name="configuration-caching"></a>
## Configuration Caching

To give your application a speed boost, you should cache all of your configuration files into a single
file using the `config:cache` command. This will combine all of the configuration options for your
application into a single file which can be quickly loaded by the framework:

```shell
venom config:cache
```

The cache is written to `bootstrap/cache/config.json`. While it exists, Venom reads it at boot instead
of running the files in `config/`. You should typically run the `config:cache` command as part of your
production deployment process. The command should not be run during local development as
configuration options will frequently need to be changed during the course of your application's
development.

The cached file holds the values as they were when you ran the command, including everything read from
`.env`. A change to `config/` or `.env` has no effect until you cache again. The `config:clear` command
may be used to purge the cached configuration:

```shell
venom config:clear
```

Because the cache is a JSON file, every configuration value must be a string, a number, a boolean,
`None`, a list or a dict. If a value is anything else, such as a class or a function, `config:cache`
stops and names it:

```
Your configuration files are not serializable: config('custom.handler') is a object. ...
```

Name a class by its dotted path in a string instead, as `config/middleware.py` does.

<a name="debug-mode"></a>
## Debug Mode

The `debug` option in `config/app.py` decides how much an error tells the visitor. It follows the
`APP_DEBUG` environment variable.

With debug mode on, an unhandled exception renders Venom's error page: what went wrong in plain
English, a suggested fix and, where it helps, the command to run, followed by the stack with your own
code shown and the framework's frames folded away. A request that asks for JSON (`Accept:
application/json`) gets the same information as JSON. A 404 caused by a missing record also says which
record was not found.

With debug mode off, visitors see a plain `500 Server Error` page (or `{"message": "Server Error"}`
for JSON). Every unhandled exception is written to your log in both modes.

```ini
# Local development
APP_DEBUG=true

# Production
APP_DEBUG=false
```

> [!WARNING]
> In production, `APP_DEBUG` must always be `false`. With debug mode on, the error page shows your
> source code, file paths and error messages to anyone who can make your application fail.

<a name="maintenance-mode"></a>
## Maintenance Mode

When your application is in maintenance mode, a custom view will be displayed for all requests into
your application. This makes it easy to "disable" your application while it is updating or when you
are performing maintenance. A maintenance mode check runs in front of the router, so every request is
covered, even one no route matches. When the application is in maintenance mode, a `503` status code
is returned.

To enable maintenance mode, execute the `down` command:

```shell
venom down
```

The command writes the file `storage/framework/down`, and every web server process sees it at once;
nothing needs restarting. A request that expects JSON, or any request under `/api`, receives
`{"message": "Service Unavailable"}`.

If you would like the `Refresh` HTTP header to be sent with all maintenance mode responses, you may
provide the `refresh` option when invoking the `down` command. The `Refresh` header will instruct the
browser to automatically refresh the page after the specified number of seconds:

```shell
venom down --refresh=15
```

You may also provide a `retry` option to the `down` command, which will be set as the `Retry-After`
HTTP header's value, although browsers generally ignore this header:

```shell
venom down --retry=60
```

The `status` option changes the status code of the maintenance response, which is `503` by default:

```shell
venom down --status=200
```

Your code can ask whether the application is down:

```python
if app.isDownForMaintenance():
    ...
```

<a name="bypassing-maintenance-mode"></a>
### Bypassing Maintenance Mode

To allow maintenance mode to be bypassed using a secret token, you may use the `secret` option to
specify a maintenance mode bypass token:

```shell
venom down --secret="1630542a-246b-4b66-afa1-dd72a4c43515"
```

After placing the application in maintenance mode, you may navigate to the application URL matching
this token and Venom will issue a maintenance mode bypass cookie to your browser:

```
https://example.com/1630542a-246b-4b66-afa1-dd72a4c43515
```

If you would like Venom to generate the secret token for you, you may use the `with-secret` option.
The secret will be displayed to you once the application is in maintenance mode:

```shell
venom down --with-secret
```

When accessing this hidden route, you will then be redirected to the `/` route of the application.
Once the cookie has been issued to your browser, you will be able to browse the application normally
as if it was not in maintenance mode. The cookie, `venom_maintenance`, lasts twelve hours and is
signed with the secret, so it cannot be forged and stops working once the application is brought back
up and taken down with another secret.

> [!NOTE]
> Your maintenance mode secret should typically consist of alpha-numeric characters and, optionally,
> dashes. You should avoid using characters that have special meaning in URLs such as `?` or `&`.

<a name="pre-rendering-the-maintenance-mode-view"></a>
### Pre-Rendering the Maintenance Mode View

If you utilize the `venom down` command during deployment, your users may still occasionally
encounter errors if they access the application while your dependencies or configuration are
updating. To avoid this, you may pre-render a maintenance mode view that will be returned at the very
beginning of the request cycle. This view is rendered once, when you run the `down` command, and the
HTML is stored in the down file:

```shell
venom down --render=errors.maintenance
```

The view receives a `retryAfter` variable with the value of the `retry` option.

<a name="redirecting-maintenance-mode-requests"></a>
### Redirecting Maintenance Mode Requests

While in maintenance mode, Venom will display the maintenance mode view for all application URLs the
user attempts to access. If you wish, you may instruct Venom to redirect all requests to a specific
URL. This may be accomplished using the `redirect` option. For example, you may wish to redirect all
requests to the `/status` URI:

```shell
venom down --redirect=/status
```

The `/status` page itself is still answered with the maintenance response, unless you
[exclude](#maintenance-mode-excluding-paths) it.

<a name="maintenance-mode-excluding-paths"></a>
### Excluding Paths

Some URLs should keep working while the application is down, such as a payment provider's webhook.
List them, with `*` wildcards, using the `preventRequestsDuringMaintenance` method in your
application's `bootstrap/app.py` file:

```python
from pathlib import Path

from venom import Application

app = Application.configure(Path(__file__).resolve().parent.parent).withMiddleware(
    lambda middleware: middleware.preventRequestsDuringMaintenance(exclude=['webhooks/*', 'status'])
).create()
```

<a name="disabling-maintenance-mode"></a>
### Disabling Maintenance Mode

To disable maintenance mode, use the `up` command:

```shell
venom up
```

<a name="maintenance-mode-queues"></a>
### Maintenance Mode and Queues

While your application is in maintenance mode, no [queued jobs](/docs/{{version}}/queues) will be
handled. The jobs will continue to be handled as normal once the application is out of maintenance
mode. A worker started with `venom queue:work --force` keeps working anyway; see [workers and maintenance mode](/docs/{{version}}/queues#workers-and-maintenance-mode).

Scheduled tasks are skipped too, unless they are marked with
[`evenInMaintenanceMode`](/docs/{{version}}/scheduling#maintenance-mode).

<a name="the-application-key"></a>
## The Application Key

`config('app.key')` is read from `APP_KEY`. The framework signs the session cookie with it, so a
visitor cannot change the cookie's value without the application noticing. It also
[encrypts your other cookies](/docs/{{version}}/responses#cookie-encryption) and signs
[signed URLs](/docs/{{version}}/urls#signed-urls). `venom new` writes a random key into `.env`.
Generate a new one with:

```shell
venom key:generate
```

The key has the same shape as Laravel's: `base64:` followed by 32 random bytes, base64 encoded. If
`.env` already has a key, the command refuses to replace it unless you pass `--force`. With `--show`
it prints a new key and changes nothing. If there is no `.env` file, it asks you to copy
`.env.example` first.

```shell
venom key:generate --force
venom key:generate --show
```

> [!WARNING]
> Changing the key signs everyone out: existing session cookies no longer verify. Encrypted cookies
> read as missing, and signed URLs made with the old key are rejected.

<a name="configuration-in-tests"></a>
## Configuration in Tests

Tests boot a fresh application for every test, with `APP_ENV` set to `testing` unless your
environment already sets it. A test class can set more variables with its `environment` dict, the way
`<env>` lines in Laravel's `phpunit.xml` do. Values already set in the environment win:

```python
from venom.testing import TestCase


class CheckoutTest(TestCase):
    environment = {
        'BILLING_CURRENCY': 'USD',
        'MAIL_MAILER': 'array',
    }

    def test_the_price_is_shown_in_dollars(this):
        response = this.get('/pricing')
        response.assertStatus(200)
```

A test that uses `RefreshDatabase` also gets `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:`, so
tests never touch your development database. See [testing](/docs/{{version}}/testing).
