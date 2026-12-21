# Async

- [Introduction](#introduction)
    - [When to Use Async](#when-to-use-async)
- [Awaiting Calls](#awaiting-calls)
    - [Forgetting an Await](#forgetting-an-await)
    - [Finding Missing Awaits](#finding-missing-awaits)
    - [Missing Awaits in Your Editor](#missing-awaits-in-your-editor)
- [Installation](#installation)
    - [What install:async Changes](#what-install-async-changes)
    - [The Configuration File](#the-configuration-file)
- [Async Controllers](#async-controllers)
    - [Closures and Invokable Controllers](#closures-and-invokable-controllers)
    - [What Works the Same](#what-works-the-same)
- [Async Middleware](#async-middleware)
    - [Mixing Sync and Async Middleware](#mixing-sync-and-async-middleware)
    - [Middleware for Both Kinds of Route](#middleware-for-both-kinds-of-route)
- [Streaming Responses](#streaming-responses)
    - [Server-Sent Events](#server-sent-events)
- [Mixing Sync and Async Code](#mixing-sync-and-async-code)
    - [Sync Code From an Async Action](#sync-code-from-an-async-action)
    - [Async Code From Sync Code](#async-code-from-sync-code)
- [Not Blocking the Event Loop](#not-blocking-the-event-loop)
    - [The Blocking Warning](#the-blocking-warning)
- [The Thread Pool](#the-thread-pool)
- [Testing Async Code](#testing-async-code)
    - [Async Test Methods](#async-test-methods)
    - [Async Test Functions](#async-test-functions)
- [Async in the Rest of Venom](#async-in-the-rest-of-venom)

<a name="introduction"></a>
## Introduction

Venom runs every controller you have written so far on a worker thread. A request that waits for the database, an API or a mail server keeps its thread busy while it waits, and a server has a fixed number of threads. For most applications that is plenty, and you never need to think about it.

Async lets a request wait without holding a thread. An action written with `async def` runs on the event loop, and every `await` hands the loop to other requests until the answer comes back. One process can then keep thousands of slow requests open at once: chat streams, long polling, calls to slow third-party APIs.

Async is opt-in, route by route. Nothing changes for code you have already written: a `def` controller keeps running on a worker thread exactly as before, and sync and async code mix freely in one application, even in one request.

> [!TIP]
> Across the documentation, code that waits on something (a query, a cache read, an HTTP call, a mail send, a dispatched job) has an **Async** tab at the top of its code card, showing the same code with `await`. Choose it once and every page shows the async version.

<a name="when-to-use-async"></a>
### When to Use Async

Reach for async when a request spends most of its time waiting on something else:

- streaming a response as it is produced, such as tokens from a language model or rows of a large export;
- calling several APIs at once and combining the answers;
- many requests that each wait a long time on the network.

```python
import asyncio

from venom import Http, ctx, public
from app.Http.Controllers.Controller import Controller


class DashboardController(Controller):
    @public
    async def show(this, request: ctx.Request):
        weather, rates = await asyncio.gather(
            Http.get('https://weather.example.com/today'),
            Http.get('https://rates.example.com/latest'),
        )

        return {'weather': weather.json(), 'rates': rates.json()}
```

A plain create-read-update-delete page gains little from async. Keep those sync: they are simpler to write and just as fast.

<a name="awaiting-calls"></a>
## Awaiting Calls

Async in Venom works the way it does in AdonisJS: there is one name for each call. Inside an `async def`, you `await` the call you already know. Everywhere else, the same call runs sync and returns its result, as it always has:

```python
user = await User.find(1)                      # inside an async def
user = User.find(1)                            # anywhere else
```

The same goes for every call that waits on something, across the framework and VenomORM:

```python
posts = await Post.where('published', True).latest().paginate(15)
await user.save()

await Cache.put('stats', stats, 600)
contents = await Storage.get('reports/june.csv')
await Mail.to(user).send(OrderShipped(order))
await ProcessPodcast.dispatch(podcast).onQueue('audio')

data = await request.validate({'title': 'required|max:255'})
if await Auth.attempt(credentials):
    ...
```

Builders and chains stay as they are: `where`, `latest`, `onQueue` and `to` only describe the work, and the `await` goes in front of the whole expression. The call that does the I/O at the end of it is the one that runs async.

"Inside async code" means an event loop is running in the current thread. A sync controller, middleware or listener runs on a worker thread, so its calls keep returning plain results even in an application that serves async requests. Console commands, scheduled tasks and tests are sync unless you make them `async def`.

<a name="forgetting-an-await"></a>
### Forgetting an Await

Inside async code, a call without `await` does not run yet: it hands back something to await. Venom makes sure the mistake never passes quietly. Using what came back as if it were the result raises `MissingAwait`, naming the call:

```python
async def show(this, request: ctx.Request):
    user = User.find(1)
    return user.name
    # MissingAwait: User.find() was called in async code without await, so this is not its result yet.
    # Write `await User.find(...)`.
```

The same happens for `if user:`, `for post in posts`, `len(posts)`, `str(user)` and comparisons. A call whose result is never used, such as `Cache.put('key', value, 60)` on a line of its own, is remembered instead: the next `await` in the same request raises `MissingAwait` for it, and an async action that finishes with one still pending fails its request with that error rather than answering as if the work had been done.

Templates and error pages are sync code. They are rendered in place even inside an async action, so `auth().user()` and other calls in a template need no `await`.

<a name="finding-missing-awaits"></a>
### Finding Missing Awaits

`MissingAwait` tells you when the code runs. The `check:async` command tells you before: it reads your `async def` functions and lists every call that does I/O without `await`, with its file and line:

```shell
venom check:async
```

```
app/Http/Controllers/ReportController.py:14  User.find() is not awaited
app/Http/Controllers/ReportController.py:21  Cache.put() is not awaited

2 calls in async code are not awaited. Add `await` in front of each, or move the code to a sync function.
```

It reads `app` and `routes` by default; name other folders or files to read those instead. It exits with `1` when it finds a missing await, so it fits in CI next to your tests. Names that plain Python objects also have, such as `get` or `count`, are only reported when they are called on a class, a facade or a query (`Cache.get(...)`, `User.where(...).count()`), so `data.get('key')` on a dict is left alone.

<a name="missing-awaits-in-your-editor"></a>
### Missing Awaits in Your Editor

The same check runs in your editor as you type, through [flake8](https://flake8.pycqa.org). Installing Venom 0.0.24 or later registers it with flake8 as `VEN001`, so there is nothing to configure: install flake8 in your project's virtual environment, and editors that run it underline a missing await on the line where you wrote it.

```shell
pip install flake8
flake8 app routes
```

```
app/Http/Controllers/ReportController.py:14:16: VEN001 User.find() is not awaited
```

In VS Code, install the Flake8 extension and select your project's interpreter. PyCharm and Neovim run flake8 through their usual linter settings. If your flake8 configuration lists the codes it checks with `select`, add Venom's:

```ini
[flake8]
extend-select = VEN
```

Ruff does not load plugins, so a project that lints only with Ruff does not see `VEN001`. Run flake8 with `--select VEN` beside it, or rely on `venom check:async` in CI.

<a name="installation"></a>
## Installation

Switch an application to async with the `install:async` command:

```shell
venom install:async
```

The command adds the async packages to your `pyproject.toml`, installs them with pip, and writes `config/async.py`. Pass `--no-install` to record the packages without installing them, for example when your deployment installs from `pyproject.toml` itself:

```shell
venom install:async --no-install
```

The command never edits code you wrote, and it is safe to run again: a second run finds everything in place and changes nothing.

<a name="what-install-async-changes"></a>
### What install:async Changes

The command reads the default database connection from `DB_CONNECTION` (in the environment or `.env`) and `config/database.py`, and adds these packages:

| Default connection | Packages |
| --- | --- |
| `sqlite` | `venom-framework[async]`, `venom-orm[async-sqlite]` |
| `pgsql` | `venom-framework[async]`, `venom-orm[async-pgsql]` |
| `mysql`, `mariadb` | `venom-framework[async]`, `venom-orm[async-mysql]` |
| `sqlsrv` | `venom-framework[async]` |

SQL Server has no async driver. Awaited queries still work there: they run on worker threads, so they never block the event loop.

When your `pyproject.toml` already lists a package, the extra is added to that entry and its versions are kept. The one exception is a minimum older than the first release with async as it works now, Venom 0.0.23 and venom-orm 0.0.12: that minimum is raised, because pip would otherwise keep the older release installed. So `"venom-orm>=0.0.7,<0.1"` becomes `"venom-orm[async-sqlite]>=0.0.12,<0.1"`, and `"venom-framework>=0.0.21"` becomes `"venom-framework[async]>=0.0.23"`. A `requirements.txt`, if the project has one, is updated the same way.

From then on, the `make:controller`, `make:middleware`, `make:listener` and `make:job` commands write async classes. Add `--sync` to write a sync one anyway:

```shell
venom make:controller ReportController --resource

venom make:middleware EnsureTeamIsActive --sync
```

> [!NOTE]
> `make:job` already had a `--sync` option, for a job that runs in the same process instead of on the queue. It keeps that meaning, and such a job is written sync.

<a name="the-configuration-file"></a>
### The Configuration File

`install:async` writes `config/async.py`. If the file already exists it is left alone; pass `--force` to write it again:

```python
from venom import env

config = {
    'enabled': True,
    'threads': 40,
    'warnBlockingMs': 100 if env('APP_DEBUG', False) else 0,
    'pool': {
        'min': 1,
        'max': 10,
    },
}
```

`enabled` tells the `make:` commands to write async classes, and `asyncEnabled()` returns it. `threads` sizes the [thread pool](#the-thread-pool), `warnBlockingMs` turns on [the blocking warning](#the-blocking-warning), and `pool` sizes the async database pool of each connection.

> [!NOTE]
> `async def` actions work even without `config/async.py`. The file only changes what the generators write and turns on the settings above.

<a name="async-controllers"></a>
## Async Controllers

To make an action async, write it with `async def`. Everything else about the controller stays the same:

```python
from venom import ctx, public, view
from app.Http.Controllers.Controller import Controller
from app.Models.Post import Post


class PostController(Controller):
    @public
    async def index(this, request: ctx.Request):
        posts = await Post.query().latest().get()

        return view('posts.index', {'posts': posts})

    @public
    def show(this, post: Post):
        return view('posts.show', {'post': post})
```

Venom awaits `index` on the event loop, and keeps running `show` on a worker thread. One controller can hold both kinds of action.

<a name="closures-and-invokable-controllers"></a>
### Closures and Invokable Controllers

Route closures and single-action controllers can be async too:

```python
from venom import Route, ctx


@Route.get('/status')
async def status(request: ctx.Request):
    return {'ok': True}
```

```python
from venom import ctx, public
from app.Http.Controllers.Controller import Controller


class ExportController(Controller):
    @public
    async def __call__(this, request: ctx.Request):
        ...
```

<a name="what-works-the-same"></a>
### What Works the Same

An async action receives its arguments the way a sync one does: `ctx` types, route parameters, [route model binding](/docs/{{version}}/routing#route-model-binding) and [form requests](/docs/{{version}}/validation#form-request-validation). Because binding a model and validating a form request may query the database, Venom resolves them on a worker thread before your action starts, so they never block the event loop.

The rest behaves as it does for a sync action:

- `await request.validate()` failures become a redirect back with the errors, or a 422 JSON response for API routes;
- `abort(403)` and other HTTP exceptions give their status;
- exceptions pass through your `withExceptions` render and respond callbacks and are reported;
- `auth()`, `session()` and `context()` see the current request;
- [Precognition](/docs/{{version}}/precognition) requests validate without running the action;
- maintenance mode answers before the action is reached.

<a name="async-middleware"></a>
## Async Middleware

A middleware becomes async when its `handle` method is `async def`. It awaits the rest of the request with `await next(request)`:

```python
import time

from venom import Middleware, ctx, public


class AddServerTiming(Middleware):
    @public
    async def handle(this, request: ctx.Request, next):
        started = time.perf_counter()

        response = await next(request)

        elapsed = (time.perf_counter() - started) * 1000
        response.headers['Server-Timing'] = f'app;dur={elapsed:.1f}'

        return response
```

Middleware parameters work as they do for sync middleware: `'role:editor'` passes `'editor'` after `next`. A [terminable middleware](/docs/{{version}}/middleware#terminable-middleware) may write `async def terminate(this, request, response)`; it is awaited after the response has been sent.

<a name="mixing-sync-and-async-middleware"></a>
### Mixing Sync and Async Middleware

Sync and async middleware can wrap each other and any kind of action. A sync middleware around an async action runs on a worker thread, and its `next(request)` waits there while the rest of the request runs on the event loop. An async middleware around a sync action awaits it while the action runs on a worker thread. You do not have to do anything for this to work.

A route with no async action and no async middleware runs exactly as it always has, entirely on a worker thread.

The framework's own `web` group middleware (cookie encryption, sessions and CSRF protection) keep the event loop free on async routes: the session is read and saved on a worker thread.

<a name="middleware-for-both-kinds-of-route"></a>
### Middleware for Both Kinds of Route

A middleware that should stay sync for sync routes but not hold a thread on async ones can offer both methods. Venom calls `handleAsync` when the route is async anyway, and `handle` otherwise:

```python
from venom import Middleware


class TrackVisits(Middleware):
    def handle(this, request, next):
        this.record(request)
        return next(request)

    async def handleAsync(this, request, next):
        this.record(request)
        return await next(request)

    def record(this, request):
        ...
```

`handleAsync` alone never makes a route async; only an `async def` action or an `async def handle` does.

<a name="streaming-responses"></a>
## Streaming Responses

An async generator action streams its response: each value it yields is sent to the browser as soon as it is produced, instead of when the action finishes:

```python
import asyncio

from venom import Route


@Route.get('/countdown')
async def countdown():
    for number in range(5, 0, -1):
        yield f'{number}...\n'
        await asyncio.sleep(1)

    yield 'Lift off!'
```

The request stays current while the response streams, so `auth()`, `session()` and `context()` keep working inside the generator.

To choose the status, headers or content type, return `response().stream(...)` instead. It takes an async generator, or a sync one, which then runs on a worker thread:

```python
from venom import Route, response
from app.Models.Order import Order


def rows():
    yield 'id,total\n'
    for order in Order.query().cursor():
        yield f'{order.id},{order.total}\n'


@Route.get('/orders.csv')
def exportOrders():
    return response().stream(rows(), headers={'Content-Disposition': 'attachment; filename=orders.csv'},
                             mediaType='text/csv')
```

> [!NOTE]
> A sync generator returned on its own is not streamed, as before. Wrap it in `response().stream(...)`.

<a name="server-sent-events"></a>
### Server-Sent Events

`response().eventStream(...)` sends what a generator yields as [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), as Laravel's `eventStream` does. Strings are sent as they are and dicts and lists as JSON:

```python
from venom import Route, response


@Route.get('/prices')
async def prices():
    async def updates():
        async for price in priceFeed():
            yield {'symbol': price.symbol, 'price': price.value}

    return response().eventStream(updates())
```

Each item is sent as an `update` event. When the generator finishes, one last event with the data `</stream>` tells the browser the stream is over. Both can be changed with the `event` and `endStreamWith` arguments; `endStreamWith=None` sends no final event:

```javascript
const source = new EventSource('/prices');

source.addEventListener('update', (event) => {
    if (event.data === '</stream>') {
        source.close();
        return;
    }

    console.log(JSON.parse(event.data));
});
```

<a name="mixing-sync-and-async-code"></a>
## Mixing Sync and Async Code

Most of your code can stay sync. Two helpers in `venom.support.asynchronous` cross between the two worlds.

<a name="sync-code-from-an-async-action"></a>
### Sync Code From an Async Action

`runSync` runs a sync function on a worker thread and awaits its result, so a slow sync call does not stop other requests. Pass the function and its arguments, not the result of calling it:

```python
from venom.support.asynchronous import runSync

from app.Reports import buildYearlyReport


class ReportController(Controller):
    @public
    async def yearly(this, year: int):
        report = await runSync(buildYearlyReport, year)

        return view('reports.yearly', {'report': report})
```

The worker thread sees the current request: `auth()`, `session()`, `context()` and the database connection in use are the same there.

<a name="async-code-from-sync-code"></a>
### Async Code From Sync Code

`runAsync` does the reverse: it runs async work from sync code and returns its result. Use it in console commands, scheduled tasks and other sync code that needs to call an `async def` function of yours:

```python
from venom import Command
from venom.support.asynchronous import runAsync

from app.Feeds import fetchFeeds


class RefreshFeeds(Command):
    signature = 'feeds:refresh'

    def handle(this):
        feeds = runAsync(fetchFeeds())

        this.info(f'{len(feeds)} feeds refreshed')
```

Give it a function instead of a coroutine and the calls inside run as async code, taking their async path: `runAsync(lambda: Http.get(url))`. Venom's own calls need neither in sync code; `Order.query().count()` just runs.

Inside async code, `await` the work instead. Calling `runAsync` there raises a `RuntimeError`, because waiting would stop the very event loop the work needs.

<a name="not-blocking-the-event-loop"></a>
## Not Blocking the Event Loop

Every async action shares one event loop. While an action runs code between two `await`s, no other async request on that process can run. A sync database query, `time.sleep()` or a large computation inside an `async def` action holds up everyone.

Inside an async action:

- `await` every call that waits on something: `get`, `first`, `save`, `send` and the rest;
- wrap sync calls that wait on something in `await runSync(...)`;
- use `await asyncio.sleep(...)`, never `time.sleep(...)`.
- validate with `await request.validate(rules)`: rules such as `exists` and `unique` query the database, so the check runs on a worker thread;
- read the user with `await auth().user()`; with the `auth` middleware on the route the user is already loaded, so the await answers at once.

If an action is mostly sync calls, leave it as a `def` action. A sync action on a worker thread never blocks the loop.

<a name="the-blocking-warning"></a>
### The Blocking Warning

Set `warnBlockingMs` in `config/async.py` and Venom times every stretch an async request holds the event loop without awaiting. When one is longer than the limit, it logs a warning that names the route and the action:

```
[2026-12-12 10:15:02] local.WARNING: Route GET /reports (app.Http.Controllers.ReportController.ReportController.index) held the event loop for 240 ms without awaiting. ... {"heldMs": 240, "limitMs": 100}
```

Time spent awaiting does not count, so a slow query or API call that is awaited is never reported. The `config/async.py` that `install:async` writes turns the warning on at 100 milliseconds while `APP_DEBUG` is on, and off otherwise. Set it to `0` to turn it off.

<a name="the-thread-pool"></a>
### The Thread Pool

Sync actions, sync middleware, `runSync`, route model binding and form requests on async routes all run on one pool of worker threads. Its size is `threads` in `config/async.py`, 40 by default. Raise it if many sync requests wait on slow I/O at once; each thread costs memory. Without the setting, Venom leaves the pool at its default size.

<a name="testing-async-code"></a>
## Testing Async Code

[HTTP tests](/docs/{{version}}/http-tests) work the same for async routes: `this.get('/countdown')` waits for the whole response, streamed or not.

<a name="async-test-methods"></a>
### Async Test Methods

A test method on Venom's `TestCase` may be `async def`, so it can await calls directly. Add `asyncSetUp` and `asyncTearDown` for async preparation; they run on the same event loop as the test:

```python
from venom.testing import TestCase, RefreshDatabase
from app.Models.Order import Order


class OrderTest(TestCase, RefreshDatabase):
    async def asyncSetUp(this):
        await Order({'total': 30}).save()

    async def test_the_order_is_saved(this):
        order = await Order.query().first()

        this.assertEqual(order.total, 30)

    async def test_the_orders_page(this):
        this.get('/orders').assertOk().assertSee('30')
```

Sync test methods in the same class keep working as before.

<a name="async-test-functions"></a>
### Async Test Functions

Plain pytest functions can be `async def` too. `venom test` runs them without another plugin:

```python
async def test_the_feed_is_parsed():
    feed = await fetchFeed()

    assert feed.items
```

To run the same tests with `pytest` itself, name the plugin in `tests/conftest.py`:

```python
pytest_plugins = ['venom.support.async_testing']
```

Each async test function gets an event loop of its own. A test marked for another async plugin (`@pytest.mark.asyncio`, `@pytest.mark.anyio` or `@pytest.mark.trio`) is left to that plugin.

<a name="async-in-the-rest-of-venom"></a>
## Async in the Rest of Venom

Every Venom service that does I/O can be awaited, under the names you already use. Builders and chains stay as they are; only the final call is awaited. Each page shows its own, in an Async section or in the Async tab of its code cards:

- [HTTP Client](/docs/{{version}}/http-client#async)
- [Cache](/docs/{{version}}/cache#async)
- [Session](/docs/{{version}}/session#async)
- [Mail](/docs/{{version}}/mail#async)
- [File Storage](/docs/{{version}}/filesystem#async)
- [Queues](/docs/{{version}}/queues#async)
- [Events](/docs/{{version}}/events#async)
- [Notifications](/docs/{{version}}/notifications#async)
- [Broadcasting](/docs/{{version}}/broadcasting#broadcasting-events)
- [File Uploads](/docs/{{version}}/requests#storing-uploaded-files)
- [Validation](/docs/{{version}}/validation#manually-creating-validators)
- [Authentication](/docs/{{version}}/authentication#manually-authenticating-users)
- [Authorization](/docs/{{version}}/authorization#authorizing-actions-via-gates)
- [Hashing](/docs/{{version}}/hashing#hashing-passwords)
- [Password Reset](/docs/{{version}}/passwords#handling-the-form-submission)
- [Rate Limiting](/docs/{{version}}/rate-limiting#basic-usage)
- [VenomORM](/docs/{{version}}/venomorm-async)

`Auth`, `Gate`, `Hash`, `Password`, two-factor authentication and validators you run yourself have no async driver: awaited, they run the sync call on a worker thread, which sees the current request, so a query, a policy or a slow password hash never blocks the event loop.

A mail transport, notification channel, cache store, session store or queue connection of your own can be written with `async def` methods (`async def send(this, message)`): async code awaits them, and sync code runs them to the end.

When an awaited call needs a package that is not installed, it raises `AsyncNotInstalled`, which names the package. Running `venom install:async` installs them.
