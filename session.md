# HTTP Session

- [Introduction](#introduction)
    - [Configuration](#configuration)
    - [Driver Prerequisites](#driver-prerequisites)
- [Interacting With the Session](#interacting-with-the-session)
    - [Retrieving Data](#retrieving-data)
    - [Storing Data](#storing-data)
    - [Flash Data](#flash-data)
    - [Deleting Data](#deleting-data)
    - [Regenerating the Session ID](#regenerating-the-session-id)
- [Adding Custom Session Drivers](#adding-custom-session-drivers)
    - [Implementing the Driver](#implementing-the-driver)
    - [Registering the Driver](#registering-the-driver)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Since HTTP driven applications are stateless, sessions provide a way to store information about the user across multiple requests. That user information is typically placed in a persistent store / backend that can be accessed from subsequent requests.

Venom ships with a variety of session backends that are accessed through an expressive, unified API.

The session is started by the `StartSession` middleware in the `web` middleware group, so every route in `routes/web.py` has one. Routes in `routes/api.py` do not: API clients are expected to send a token with each request instead.

<a name="configuration"></a>
### Configuration

Your application's session configuration file is stored at `config/session.py`. Be sure to review the options available to you in this file. By default, Venom is configured to use the `file` session driver, which stores your sessions in `storage/framework/sessions`.

The session `driver` configuration option defines where session data will be stored for each request. Venom includes a variety of drivers:

- `file` - sessions are stored in `storage/framework/sessions`.
- `cookie` - sessions are stored in the browser, in a cookie encrypted with your `APP_KEY`.
- `database` - sessions are stored in a relational database.
- `redis` - sessions are stored in Redis, each under a key that expires with the session.
- `array` - sessions are stored in a Python dict and will not be persisted.

> [!NOTE]
> The array driver is primarily used during testing and prevents the data stored in the session from being persisted.

The configuration file a new project receives:

```python
from venom import env

config = {
    'driver': env('SESSION_DRIVER', 'file'),  # file, cookie, database, redis or array
    'lifetime': env('SESSION_LIFETIME', 120),
    'expire_on_close': False,
    'files': 'storage/framework/sessions',
    'connection': env('SESSION_CONNECTION'),
    'table': env('SESSION_TABLE', 'sessions'),
    'lottery': [2, 100],
    'cookie': env('SESSION_COOKIE'),
    'path': '/',
    'domain': env('SESSION_DOMAIN'),
    'secure': env('SESSION_SECURE_COOKIE'),
    'http_only': True,
    'same_site': 'lax',
}
```

| Option | Meaning |
|---|---|
| `driver` | where sessions are kept: `file`, `cookie`, `database`, `redis`, `array`, or a [custom driver](#adding-custom-session-drivers) |
| `lifetime` | minutes a session may sit idle before it expires |
| `expire_on_close` | when `True`, the session cookie has no expiry and ends when the browser closes |
| `files` | the folder the `file` driver writes to, relative to the project |
| `connection` | the database connection the `database` driver uses, or the Redis connection the `redis` driver uses; empty means the default |
| `table` | the table the `database` driver uses |
| `lottery` | on `lottery[0]` out of `lottery[1]` requests, expired sessions are swept away |
| `cookie` | the name of the session cookie; empty means your app's name followed by `_session` |
| `path`, `domain`, `secure`, `http_only`, `same_site` | the session cookie's attributes, also the defaults for cookies you [queue](/docs/{{version}}/responses#attaching-cookies-to-responses). Left unset, `secure` sends the cookie with the Secure flag on HTTPS requests (directly or through a [trusted proxy](/docs/{{version}}/requests#configuring-trusted-proxies)) and without it on plain HTTP; `true` or `false` always wins |

The session cookie holds only the session's ID, signed with `APP_KEY`, so a visitor cannot forge another visitor's ID. Without an `APP_KEY` sessions refuse to start, because a signature under an empty key is one anyone could compute; `venom key:generate` writes one.

<a name="driver-prerequisites"></a>
### Driver Prerequisites

<a name="database"></a>
#### Database

When using the `database` session driver, you will need to ensure that you have a database table to contain the session data. A new project's first migration already creates a `sessions` table, alongside `users`. If your application does not have one, you may use the `session:table` command to generate the migration:

```shell
venom session:table

venom migrate
```

The table has Laravel's columns: `id`, `user_id`, `ip_address`, `user_agent`, `payload` and `last_activity`. Each request records the visitor's IP address and user agent with the session.

> [!WARNING]
> The `database` driver needs a database package. With VenomORM installed (every new project has it), nothing else is required. Without one, the first request fails with a message that explains which package to install, or which driver to pick instead: `file`, `cookie` and `array` need no database. `session:table` writes a VenomORM migration, so it needs VenomORM too.

<a name="cookie"></a>
#### Cookie

The `cookie` driver keeps the whole session in the browser, encrypted with `APP_KEY`, so the visitor can neither read nor change it. It needs no storage on the server, but browsers limit a cookie to about 4 KB, so keep cookie sessions small.

<a name="redis"></a>
#### Redis

The `redis` driver keeps each session in Redis through Venom's built-in client, so there is nothing to install. Its `connection` option names a Redis connection from the `redis` section of `config/database.py`; without one, the `default` connection is used, or the server described by the `REDIS_HOST`, `REDIS_PORT` and `REDIS_PASSWORD` environment variables:

```ini
SESSION_DRIVER=redis
SESSION_CONNECTION=default
```

Each session is stored as JSON under a key made of your app's name in snake case, `_session:` and the session ID (`shop_app_session:...` for an app named Shop App), and the key expires after the session's `lifetime`, so Redis sweeps old sessions away by itself and the `lottery` is not needed. Add a `prefix` option to `config/session.py` to choose another key prefix:

```python
'prefix': 'shop_session:',
```

<a name="interacting-with-the-session"></a>
## Interacting With the Session

<a name="retrieving-data"></a>
### Retrieving Data

There are three primary ways of working with session data in Venom: the global `session` helper, the request's `session()` method, and a `ctx.Session` type hint. First, let's look at accessing the session via a type hint on a controller method:

```python
from venom import ctx, public, view
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    @public
    def show(this, session: ctx.Session, id):
        value = session.get('key')

        # ...

        return view('user.profile', {'value': value})
```

When you retrieve an item from the session, you may also pass a default value as the second argument to the `get` method:

```python
value = session.get('key', 'default')
```

The request returns the same session object:

```python
value = request.session().get('key')
```

> [!NOTE]
> Laravel's `get` also accepts a closure as the default. In Venom, use `remember` (below) when the default is expensive to compute.

<a name="the-global-session-helper"></a>
#### The Global Session Helper

You may also use the global `session` Python function to retrieve and store data in the session. When the `session` helper is called with a single, string argument, it will return the value of that session key. When the helper is called with a dict, the dict's keys and values will be stored in the session:

```python
from venom import Route, session


@Route.get('/home')
def home():
    # Retrieve a piece of data from the session...
    value = session('key')

    # Specifying a default value...
    value = session('key', 'default')

    # Store a piece of data in the session...
    session({'key': 'value'})

    return 'home'
```

Called with no arguments, `session()` returns the session object itself. The helper is also available in Fang templates:

```fang
@if (session('status'))
    <div class="alert">{{ session('status') }}</div>
@endif
```

> [!NOTE]
> Asking for the session on a route without one (an `api` route, a queued job, a console command) raises a `RuntimeError` that says so. `request.hasSession()` tells you first.

<a name="retrieving-all-session-data"></a>
#### Retrieving All Session Data

If you would like to retrieve all the data in the session, you may use the `all` method:

```python
data = session.all()
```

Keys starting with `_` (`_token`, `_flash.new`, `_previous.url` and the like) are Venom's own bookkeeping.

<a name="retrieving-a-portion-of-the-session-data"></a>
#### Retrieving a Portion of the Session Data

The `only` method may be used to retrieve a subset of the session data. It takes a list of keys:

```python
data = session.only(['username', 'email'])
```

<a name="determining-if-an-item-exists-in-the-session"></a>
#### Determining if an Item Exists in the Session

To determine if an item is present in the session, you may use the `has` method. The `has` method returns `True` if the item is present and is not `None`:

```python
if session.has('users'):
    # ...
    pass
```

To determine if an item is present in the session, even if its value is `None`, you may use the `exists` method:

```python
if session.exists('users'):
    # ...
    pass
```

To determine if an item is not present in the session, you may use the `missing` method. The `missing` method returns `True` if the item is not present:

```python
if session.missing('users'):
    # ...
    pass
```

The session also works like a dict for reading and writing single keys:

```python
if 'cart' in session:
    items = session['cart']

session['cart'] = []
```

<a name="storing-data"></a>
### Storing Data

To store data in the session, you will typically use the session's `put` method or the global `session` helper:

```python
# Via the session...
session.put('key', 'value')

# Several values at once...
session.put({'key': 'value', 'other': 'value'})

# Via the global "session" helper...
session({'key': 'value'})
```

Session values are saved as JSON, so store strings, numbers, booleans, lists and dicts. Store a model's ID rather than the model.

<a name="pushing-to-array-session-values"></a>
#### Pushing to List Session Values

The `push` method may be used to push a new value onto a session value that is a list. For example, if the `user.teams` key contains a list of team names, you may push a new value onto the list like so:

```python
session.push('user.teams', 'developers')
```

> [!NOTE]
> Session keys are plain keys: `'user.teams'` above is one key with a dot in its name, not a `teams` key nested in a `user` dict.

<a name="retrieving-deleting-an-item"></a>
#### Retrieving and Deleting an Item

The `pull` method will retrieve and delete an item from the session in a single statement. `remove` is another name for it:

```python
value = session.pull('key', 'default')
```

<a name="incrementing-and-decrementing-session-values"></a>
#### Incrementing and Decrementing Session Values

If your session data contains an integer you wish to increment or decrement, you may use the `increment` and `decrement` methods. Both return the new value, and a missing key starts at zero:

```python
session.increment('count')

session.increment('count', 2)

session.decrement('count')

session.decrement('count', 2)
```

<a name="remembering-a-value"></a>
#### Remembering a Value

`remember` returns the value stored under a key, and when there is none, calls the function, stores its result and returns it:

```python
plan = session.remember('plan', lambda: Subscription.currentPlanFor(user.id))
```

<a name="flash-data"></a>
### Flash Data

Sometimes you may wish to store items in the session for the next request. You may do so using the `flash` method. Data stored in the session using this method will be available immediately and during the subsequent HTTP request. After the subsequent HTTP request, the flashed data will be deleted. Flash data is primarily useful for short-lived status messages:

```python
session.flash('status', 'Task was successful!')
```

Most of the time you flash while redirecting, with the redirect's `with_` method:

```python
return redirect('/tasks').with_('status', 'Task was successful!')
```

If you need to persist your flash data for several requests, you may use the `reflash` method, which will keep all of the flash data for an additional request. If you only need to keep specific flash data, you may use the `keep` method:

```python
session.reflash()

session.keep(['username', 'email'])
```

To persist your flash data only for the current request, you may use the `now` method:

```python
session.now('status', 'Task was successful!')
```

Old input is flash data too: `request.flash()` and `redirect().withInput()` store the input, and `session.getOldInput('email')` or the `old('email')` helper reads it on the next request. `session.hasOldInput('email')` tells you whether there is any. See [old input](/docs/{{version}}/requests#old-input).

<a name="deleting-data"></a>
### Deleting Data

The `forget` method will remove a piece of data from the session. If you would like to remove all data from the session, you may use the `flush` method:

```python
# Forget a single key...
session.forget('name')

# Forget multiple keys...
session.forget(['name', 'status'])

session.flush()
```

<a name="regenerating-the-session-id"></a>
### Regenerating the Session ID

Regenerating the session ID is often done in order to prevent malicious users from exploiting a [session fixation](https://owasp.org/www-community/attacks/Session_fixation) attack on your application.

Venom's authentication regenerates the session ID when a user logs in; however, if you need to manually regenerate the session ID, you may use the `regenerate` method. The data stays, under the new ID:

```python
session.regenerate()
```

```python async
await session.regenerate()
```

Pass `True` to also delete the old session from the store:

```python
session.regenerate(True)
```

```python async
await session.regenerate(True)
```

If you need to regenerate the session ID and remove all data from the session in a single statement, you may use the `invalidate` method:

```python
session.invalidate()
```

```python async
await session.invalidate()
```

The [CSRF token](/docs/{{version}}/csrf) belongs to the session. To issue a new one, call `regenerateToken`:

```python
session.regenerateToken()

session.token()   # the current token
```

The current ID is `session.getId()`.

<a name="adding-custom-session-drivers"></a>
## Adding Custom Session Drivers

<a name="implementing-the-driver"></a>
### Implementing the Driver

If none of the existing session drivers fit your application's needs, Venom makes it possible to write your own session handler. Your custom session driver should extend `venom.session.store.SessionStore` and implement its methods. A Redis implementation might look like this:

```python
import json

from venom.session.store import SessionStore


class RedisSessionStore(SessionStore):
    def __init__(this, client, lifetimeMinutes):
        this.client = client
        this.lifetime = lifetimeMinutes

    def read(this, identifier):
        raw = this.client.get('session:' + identifier)
        return json.loads(raw) if raw else None

    def write(this, identifier, data):
        this.client.setex('session:' + identifier, this.lifetime * 60, json.dumps(data, default=str))

    def destroy(this, identifier):
        this.client.delete('session:' + identifier)
```

- The `read` method should return the session's data as a dict for the given identifier, or `None` when there is none.
- The `write` method should store the given `data` dict under the session's identifier.
- The `destroy` method should remove the data for the identifier.
- The `gc` method, which you may also define, receives the lifetime in minutes and should remove sessions older than that. Stores that expire keys themselves, like Redis, can leave it out.

<a name="registering-the-driver"></a>
### Registering the Driver

Once your driver has been implemented, you are ready to register it with Venom. Call `extend` on the application's session manager, `app.sessions`, from the `boot` method of a [service provider](/docs/{{version}}/providers). The function you give receives the session manager and returns the store:

```python
import redis

from venom import ServiceProvider, public
from app.Sessions.RedisSessionStore import RedisSessionStore


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        client = redis.Redis()
        this.app.sessions.extend('redis', lambda manager: RedisSessionStore(client, manager.lifetime))
```

Once the session driver has been registered, you may specify the `redis` driver as your application's session driver using the `SESSION_DRIVER` environment variable or within the application's `config/session.py` configuration file:

```ini
SESSION_DRIVER=redis
```

<a name="async"></a>
## Async

An `async def` controller reads and writes the session as any other: the session is loaded before the action runs, so `get`, `put` and `flash` work on memory and never wait.

```python
async def checkout(request):
    cart = request.session().get('cart', [])
    request.session().flash('status', 'Order placed!')
    ...
```

When the action is async, the `StartSession` middleware loads and saves the session without blocking the event loop. The `redis` driver talks to Redis through `redis.asyncio`, the `array` and `cookie` drivers answer in place, and the `file` and `database` drivers read and write on a worker thread.

In async code, the methods that touch the store are awaited: `await session.regenerate()`, `await session.invalidate()`, `await session.save()`. A custom driver may write `read`, `write`, `destroy` and `gc` as `async def`; sync ones run on a worker thread.

> [!NOTE]
> The Redis driver needs the `redis` package for async requests, which `venom install:async` installs. See [Async](/docs/{{version}}/async).
