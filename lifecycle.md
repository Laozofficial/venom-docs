# Request Lifecycle

- [Introduction](#introduction)
- [Lifecycle Overview](#lifecycle-overview)
    - [First Steps](#first-steps)
    - [Creating the Application](#creating-the-application)
    - [Booting the Application](#booting-the-application)
    - [Service Providers](#service-providers)
    - [Building the Routes](#building-the-routes)
- [Handling a Request](#handling-a-request)
    - [The Request and Its Context](#the-request-and-its-context)
    - [The Middleware Pipeline](#the-middleware-pipeline)
    - [Calling the Action](#calling-the-action)
    - [Turning the Result Into a Response](#turning-the-result-into-a-response)
    - [When Something Goes Wrong](#when-something-goes-wrong)
    - [Finishing Up](#finishing-up)
- [Console Commands and Tests](#console-commands-and-tests)
- [Focus on Service Providers](#focus-on-service-providers)

<a name="introduction"></a>
## Introduction

A framework is easier to trust once you know what it does with each request. Nothing on this page is
needed to build an application, but knowing the order in which things happen tells you where each
piece of your own setup code belongs, and why an error appears where it does.

This page follows Venom from the moment the server starts to the moment a response leaves. Skim it
now and come back later; the details make more sense once you have used routes, middleware and
providers.

<a name="lifecycle-overview"></a>
## Lifecycle Overview

<a name="first-steps"></a>
### First Steps

Every request enters the application through one of a few entry points, depending on how it is
served:

| Served by | Entry point |
|---|---|
| `venom serve` | uvicorn, with the factory `venom.foundation.asgi:create` |
| uvicorn in production | `app` in `public/index.py` |
| mod_wsgi, Passenger, gunicorn | `application` in `public/index.py`, or `passenger_wsgi.py`, which imports it |
| Plain Apache with CGI | `public/index.cgi`, which imports `application` from `public/index.py` |

All of them end up in the same place: `bootstrap/app.py`, which creates your `Application`.
`public/index.py` imports it and asks for the two shapes servers understand:

```python
from bootstrap.app import app as venomApp

app = venomApp.asgi()
application = venomApp.wsgi()
```

`venom serve` finds the project, then loads `bootstrap/app.py` the same way, so the development
server and every production server run the same object, with the same middleware and providers.

> [!NOTE]
> Laravel's `public/index.php` builds the application and hands the request to the HTTP kernel. In
> Venom, the `Application` is also the kernel: `asgi()` boots it and returns an ASGI app built on
> Starlette, and `wsgi()` wraps that same ASGI app for WSGI servers.

<a name="creating-the-application"></a>
### Creating the Application

`bootstrap/app.py` creates the application with the project's root folder:

```python
from pathlib import Path

from venom import Application

app = Application(Path(__file__).resolve().parent.parent)
```

Creating the `Application` does very little. It remembers the base path and registers the default
middleware:

- the `web` group: `EncryptCookies`, `StartSession` and `VerifyCsrfToken`;
- the `api` group, empty;
- the aliases `auth`, `auth.basic`, `guest`, `verified`, `can`, `abilities`, `ability`, `scopes`,
  `scope`, `csrf`, `throttle`, `signed`, `encrypt.cookies` and `precognitive`;
- the middleware that runs before routing, `HandleCors` and `PreventRequestsDuringMaintenance`;
- the [priority list](/docs/{{version}}/middleware#sorting-middleware).

Code after that line in `bootstrap/app.py` can change the middleware before anything boots, the way
Laravel 11's `withMiddleware` does:

```python
from app.Http.Middleware import AddResponseTime  # noqa: E402

app.middleware.alias('response.time', AddResponseTime)
app.middleware.appendToGroup('web', AddResponseTime)
```

The application also knows the project's folders: `app.path('...')`, `app.appPath()`,
`app.configPath()`, `app.databasePath()`, `app.publicPath()`, `app.resourcePath()`,
`app.routesPath()` and `app.storagePath()`, each returning a `Path` and accepting more path parts:

```python
app.storagePath('logs', 'venom.log')
```

<a name="configuring-the-application"></a>
#### Configuring the Application

`bootstrap/app.py` may also build the application in Laravel 11's chained style. `Application.configure`
creates the application, each `with...` method configures one part of it, and `create` returns it:

```python
from pathlib import Path

from venom import Application


def middleware(middleware):
    middleware.alias('response.time', AddResponseTime)


def exceptions(exceptions):
    exceptions.dontReport([PaymentDeclined])


app = Application.configure(Path(__file__).resolve().parent.parent).withRouting(
    web='routes/web.py',
    api='routes/api.py',
    commands='routes/console.py',
    health='/up',
).withMiddleware(middleware).withExceptions(exceptions).create()
```

| Method | What it configures |
|---|---|
| `withRouting(web, api, commands, channels, health, apiPrefix, then)` | The route files, relative to the project root, and the [health route](/docs/{{version}}/deployment#the-health-route). `apiPrefix` is the prefix for the API routes (`'api'`), and `then` is a function called with the application after the routes are loaded. |
| `withMiddleware(callback)` | The [middleware](/docs/{{version}}/middleware#registering-middleware) registry, passed to `callback`. |
| `withExceptions(callback)` | How [exceptions are reported and rendered](/docs/{{version}}/errors#configuration), passed to `callback`. |

Each method may be left out. A route file you do not name keeps its default path, and `health=None`
turns the health route off. The callbacks run at once, before the application boots.

<a name="booting-the-application"></a>
### Booting the Application

The first call to `asgi()` (or `wsgi()`) boots the application. Booting happens once per process,
in this order:

1. **The environment.** `.env` is read into the process's environment. Variables that are already set
   are kept.
2. **The configuration.** The built-in defaults are loaded, then every file in `config` is merged over
   them. When the [configuration is cached](/docs/{{version}}/configuration#configuration-caching),
   the cached file is read instead. `config/middleware.py`, if you have one, is applied to the
   middleware registry.
3. **The import path.** The project root is put on Python's import path, so `from app.Models import
   User` works.
4. **The framework's services**, each from its configuration file: logging, events, cache (and the
   rate limiter), storage, views, sessions, authentication, validation, mail, queues, notifications
   and translations.
5. **The database.** The router and the database connections are reset, and the connections in
   `config/database.py` are made available to `DB` for raw SQL.
6. **Service providers are registered.** Every provider is created, then each one's `register` method
   is called.
7. **Routes are loaded.** `routes/web.py` runs inside the `web` middleware group, `routes/api.py`
   inside the `/api` prefix and the `api` group, then `routes/console.py` defines the closure
   commands and the schedule. When the [routes are cached](/docs/{{version}}/routing#route-caching),
   the cached routes are registered and the web and API route files are not run. The health route is
   added after your routes.
8. **Listeners are discovered** in `app/Listeners`, or read from the
   [event cache](/docs/{{version}}/deployment#caching-events).
9. **Service providers are booted.** Each provider's `boot` method is called.

Calling `boot()` again on a booted application does nothing.

<a name="service-providers"></a>
### Service Providers

Step 6 is where most of the application comes to life. Providers come from two places, and load in
this order:

1. **Discovered providers.** Installed packages offer providers through the `venom.providers` entry
   point, as Laravel discovers a package's providers. VenomORM offers
   `venomorm.venom.DatabaseServiceProvider`, which connects `config/database.py`, makes `findOrFail`
   answer 404 and gives `venom tinker` its database names.
2. **Your providers**, listed in `bootstrap/providers.py`:

```python
providers = [
    'app.Providers.AppServiceProvider',
]
```

Every provider's `register` runs before any route file, and every provider's `boot` runs after all
routes and listeners are known. So `boot` is the place for anything that needs the rest of the
application: gates, morph maps, Fang directives, rate limiters. See
[service providers](/docs/{{version}}/providers).

<a name="building-the-routes"></a>
### Building the Routes

Once booted, `asgi()` builds the Starlette application that the server talks to:

1. One route for every route your route files and providers defined, each checking its
   [constraints](/docs/{{version}}/routing#parameters-regular-expression-constraints) and
   [domain](/docs/{{version}}/routing#route-group-subdomain-routing), so a request that fails them
   falls through to the next route.
2. A mount for every local disk that has `serve` turned on and a `url`, such as the `public` disk at
   `/storage`.
3. A mount at `/` for the `public` folder, so `favicon.ico`, `robots.txt` and your assets are served
   as they are. It only answers for files that exist.
4. The fallback route, when you defined one with `Route.fallback()`.

The 404 and 405 handlers and the error handler are attached last, and the whole application is
wrapped in the middleware that runs before routing: `HandleCors`, then
`PreventRequestsDuringMaintenance`. This list is built once; the routes do not change while the
process runs.

<a name="handling-a-request"></a>
## Handling a Request

<a name="the-request-and-its-context"></a>
### The Request and Its Context

When a request matches a route, Venom reads the whole body first, then wraps it in a `Request`.
Because the body is already read, every method on the request is synchronous and your code never needs
`await`.

Venom then creates the request's `Context`, the object behind [`ctx`](/docs/{{version}}/ctx), and
puts the first things in it:

- `route`, the matched route;
- `cookies`, the request's cookie jar, which collects cookies to send back;
- `auth`, the request's authentication, which resolves the user on first use.

The `Context` is current for the rest of the request. Code anywhere can reach it with `context()`,
without it being passed around.

<a name="the-middleware-pipeline"></a>
### The Middleware Pipeline

The rest of the request runs on a worker thread, inside a copy of the request's context, so
synchronous code never blocks the server.

The request is sent through the route's middleware, in this order:

1. global middleware, added with `app.middleware.append()` or `prepend()`;
2. the route's middleware, which starts with the route file's group (`web` or `api`) and continues
   with every `.middleware(...)` from groups and the route itself;
3. the controller's own middleware, listed in its `middleware` attribute.

Groups and aliases are expanded into classes, each middleware runs once even if it is named twice, and
anything named in `withoutMiddleware(...)` is removed. Middleware in the
[priority list](/docs/{{version}}/middleware#sorting-middleware) are then put in that list's order.
Venom builds this list the first time a route is called and reuses it.

Each middleware decides whether the request goes further by calling `next(request)`, and can change
the response on its way back out:

```python
from venom import Middleware


class AddResponseTime(Middleware):
    def handle(this, request, next):
        import time

        started = time.perf_counter()
        response = next(request)
        response.headers['X-Response-Time'] = f'{(time.perf_counter() - started) * 1000:.1f}ms'
        return response
```

In the `web` group, `EncryptCookies` decrypts the incoming cookies and encrypts the outgoing ones,
`StartSession` loads the session before the action and saves it after, and `VerifyCsrfToken` rejects
a state-changing request without a valid token. See [middleware](/docs/{{version}}/middleware).

<a name="calling-the-action"></a>
### Calling the Action

At the end of the pipeline, Venom calls the route's action: a closure, a `[Controller, 'method']`
pair, a `'module.Controller@method'` string, or a single-action controller class. Each controller class
is created once and reused for later requests.

Before the call, every parameter of the action is filled in, by name and by type hint:

```python
class PostController(Controller):
    def update(this, request: UpdatePostRequest, gate: ctx.Gate, post: Post):
        ...
```

Here `UpdatePostRequest` is a form request, validated before the action is entered, `gate` comes from
the context, and `post` is loaded from the `{post}` route parameter or answers 404. Route model
bindings are resolved first, in the order the parameters appear in the URI, including
[explicit bindings](/docs/{{version}}/routing#explicit-binding) and
[scoped bindings](/docs/{{version}}/routing#implicit-model-binding-scoping). The full rules are on the
[service container](/docs/{{version}}/container) page.

<a name="turning-the-result-into-a-response"></a>
### Turning the Result Into a Response

An action may return many kinds of values. Venom turns the result into a response right away,
before the middleware unwinds, so a middleware such as `StartSession` always sees a real response:

| The action returns | The response |
|---|---|
| a response object | sent as it is |
| an object with `toResponse()`: `view(...)`, `redirect(...)`, a JSON resource | what `toResponse()` returns |
| `None` | an empty `200` |
| a `dict` or `list` | JSON |
| a model or collection (anything with `toArray()` or `toDict()`) | JSON; `201` when the model was just created |
| `bytes` | the bytes, as they are |
| a tuple `(content, status)` | `content` turned into a response, with that status |
| anything else, such as a string | `str(value)` as HTML |

```python
@Route.get('/status')
def status():
    return {'ok': True}                 # JSON


@Route.post('/posts')
def store(request: ctx.Request):
    post = Post.create(request.validate({'title': 'required|string'}))
    return post                         # JSON, status 201


@Route.get('/teapot')
def teapot():
    return 'I am a teapot', 418         # HTML, status 418
```

<a name="when-something-goes-wrong"></a>
### When Something Goes Wrong

An exception raised by the action or a middleware is turned into a response as well:

| Exception | Response |
|---|---|
| A missing record (`findOrFail`, route model binding) | 404 |
| `AuthenticationException` | 401 JSON, or a redirect to the login page |
| `AuthorizationException` | 403 (or its own status) |
| `ValidationException` | 422 JSON for API clients; otherwise a redirect back with the errors and old input |
| `HttpException`, from `abort(403)` and friends | its status, as JSON or a small HTML page |
| anything else | logged, then a 500 |

Before any of these, the exception's own `render` method and the render callbacks from
[`withExceptions`](/docs/{{version}}/errors#render-callbacks) get the chance to answer, and every
exception passes through the handler's reporting rules.

A request that asks for JSON gets JSON in every case. For an unexpected exception, debug mode decides
what the 500 shows: with `APP_DEBUG` on, Venom's teaching error page; with it off, a plain `500
Server Error`. See [configuration](/docs/{{version}}/configuration#debug-mode).

<a name="finishing-up"></a>
### Finishing Up

On the way out, the middleware runs in reverse order: `StartSession` saves the session and sets its
cookie. Every cookie queued on the request's cookie jar is added to the response, the request's
`Context` is closed, and the response goes back to the server and on to the browser.

Once the response has been sent, the `terminate` method of every
[terminable middleware](/docs/{{version}}/middleware#terminable-middleware) that handled the request
is called.

<a name="console-commands-and-tests"></a>
## Console Commands and Tests

Not every lifecycle starts with a request. A console command that needs the application, such as
`venom tinker` or `venom migrate`, loads `bootstrap/app.py` and boots the application in the same
order, without building the Starlette app. Outside a request, `context()` still returns a `Context`,
with `request` set to `None`.

A test that extends `venom.testing.TestCase` creates a brand-new application from `bootstrap/app.py`
for every test, so each test starts from a clean configuration and database, and sends its requests
through the full lifecycle described above.

<a name="focus-on-service-providers"></a>
## Focus on Service Providers

Almost all of an application's setup happens in service providers. The application is created, the
providers are registered, the routes are loaded and the providers are booted. Once that order is
familiar, it is clear where each piece of setup code goes.

Your application's own `app/Providers/AppServiceProvider.py` starts out empty. It is a great place to
add your application's own bootstrapping:

```python
from venom import Gate, RateLimiter, Limit, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Gate.define('publish-posts', lambda user: user.is_editor)
        RateLimiter.for_('uploads', lambda request: Limit.perMinute(10).by(request.ip()))
```

For a large application, you may create several providers, each for one area. See
[service providers](/docs/{{version}}/providers).
