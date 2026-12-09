# Middleware

- [Introduction](#introduction)
- [Defining Middleware](#defining-middleware)
    - [Middleware and Responses](#middleware-and-responses)
    - [Handing Data to the Action](#handing-data-to-the-action)
    - [Function Middleware](#function-middleware)
- [Registering Middleware](#registering-middleware)
    - [Global Middleware](#global-middleware)
    - [Assigning Middleware to Routes](#assigning-middleware-to-routes)
    - [Middleware Groups](#middleware-groups)
    - [Venom's Default Middleware Groups](#default-middleware-groups)
    - [Middleware Aliases](#middleware-aliases)
    - [Controller Middleware](#controller-middleware)
    - [The Order Middleware Runs In](#middleware-order)
- [Middleware Parameters](#middleware-parameters)
- [Registering From a Service Provider](#registering-from-a-service-provider)

<a name="introduction"></a>
## Introduction

Middleware provide a convenient mechanism for inspecting and filtering HTTP requests entering your application. For example, Venom includes a middleware that verifies the user of your application is authenticated. If the user is not authenticated, the middleware will redirect the user to your application's login screen. However, if the user is authenticated, the middleware will allow the request to proceed further into the application.

Additional middleware can be written to perform a variety of tasks besides authentication. For example, a logging middleware might log all incoming requests to your application. Venom itself ships middleware for sessions, CSRF protection, authentication, authorization and rate limiting. User-defined middleware live in your application's `app/Http/Middleware` directory.

<a name="defining-middleware"></a>
## Defining Middleware

To create a new middleware, use the `make:middleware` command:

```shell
venom make:middleware EnsureTokenIsValid
```

This command will place a new `EnsureTokenIsValid` class within your `app/Http/Middleware` directory, and add it to the folder's `__init__.py` so `from app.Http.Middleware import EnsureTokenIsValid` works. The generated file looks like this:

```python
from venom import Middleware, ctx, public


class EnsureTokenIsValid(Middleware):
    @public
    def handle(this, request: ctx.Request, next):
        """Run before the request reaches the route. Return next(request) to continue."""
        return next(request)
```

In this middleware, we will only allow access to the route if the supplied `token` input matches a specified value. Otherwise, we will redirect the users back to the `/home` URI:

```python
from venom import Middleware, ctx, public, redirect


class EnsureTokenIsValid(Middleware):
    @public
    def handle(this, request: ctx.Request, next):
        if request.input('token') != 'my-secret-token':
            return redirect('/home')

        return next(request)
```

As you can see, if the given `token` does not match our secret token, the middleware will return an HTTP redirect to the client; otherwise, the request will be passed further into the application. To pass the request deeper into the application (allowing the middleware to "pass"), call the `next` callback with the `request`.

It's best to envision middleware as a series of "layers" HTTP requests must pass through before they hit your application. Each layer can examine the request and even reject it entirely.

A middleware may also stop the request by raising. `abort()` raises an HTTP exception that becomes the matching error page or JSON message:

```python
from venom import Middleware, abort, public


class EnsureUserIsSubscribed(Middleware):
    @public
    def handle(this, request, next):
        user = request.user()
        if user is None or not user.subscribed:
            abort(402, 'A subscription is required.')
        return next(request)
```

> [!NOTE]
> Middleware run synchronously on the same worker thread as the action, so a middleware never needs `async` or `await`.

<a name="middleware-and-responses"></a>
### Middleware and Responses

Of course, a middleware can perform tasks before or after passing the request deeper into the application. For example, the following middleware would perform some task **before** the request is handled by the application:

```python
from venom import Middleware, public


class BeforeMiddleware(Middleware):
    @public
    def handle(this, request, next):
        # Perform action

        return next(request)
```

However, this middleware would perform its task **after** the request is handled by the application:

```python
from venom import Middleware, public


class AfterMiddleware(Middleware):
    @public
    def handle(this, request, next):
        response = next(request)

        # Perform action

        return response
```

By the time `next(request)` returns, whatever the action returned (a string, a dict, a view, a redirect) has already been turned into a response object, so an "after" middleware can always read and change the status and headers. This is the demo application's `AddResponseTime` middleware:

```python
import time

from venom import Middleware, ctx, public


class AddResponseTime(Middleware):
    """Adds an X-Response-Time header saying how long the app took to answer."""

    @public
    def handle(this, request: ctx.Request, next):
        started = time.perf_counter()
        response = next(request)
        elapsed = (time.perf_counter() - started) * 1000
        response.headers['X-Response-Time'] = f'{elapsed:.1f}ms'
        return response
```

<a name="handing-data-to-the-action"></a>
### Handing Data to the Action

A middleware often works something out that the action needs, such as the current tenant. Put it on the request's [context](/docs/{{version}}/container#injecting-the-context) with `set`, and read it in the action with `get`:

```python
from venom import Middleware, context, public
from app.Models import Team


class ResolveTeam(Middleware):
    @public
    def handle(this, request, next):
        team = Team.where('domain', request.header('host')).firstOrFail()
        context().set('team', team)
        return next(request)
```

```python
from venom import ctx, public
from app.Http.Controllers.Controller import Controller


class DashboardController(Controller):
    @public
    def index(this, c: ctx.Context):
        team = c.get('team')
        return {'team': team.name}
```

The request also has an `attributes` dict for the same purpose: `request.attributes['team'] = team`.

<a name="function-middleware"></a>
### Function Middleware

A middleware does not have to be a class. Any function that takes the request and `next` works, which is handy for a small global middleware registered in `bootstrap/app.py`:

```python
def addServerHeader(request, next):
    response = next(request)
    response.headers['X-Served-By'] = 'venom'
    return response


app.middleware.append(addServerHeader)
```

<a name="registering-middleware"></a>
## Registering Middleware

Middleware is registered in your application's `bootstrap/app.py` file, on the application's `middleware` registry. This is the same place Laravel 11 configures middleware:

```python
"""Build the application. `venom serve` and public/index.py both start here."""

from pathlib import Path

from venom import Application

app = Application(Path(__file__).resolve().parent.parent)

# Middleware, Laravel 11 style. An alias lets routes name it: .middleware('response.time')
from app.Http.Middleware import AddResponseTime  # noqa: E402

app.middleware.alias('response.time', AddResponseTime)
```

<a name="global-middleware"></a>
### Global Middleware

If you want a middleware to run during every HTTP request to your application, you may append it to the global middleware stack:

```python
from app.Http.Middleware import EnsureTokenIsValid

app.middleware.append(EnsureTokenIsValid)
```

`append` adds middleware to the end of the global stack. If you would like to add a middleware to the beginning of the list, use the `prepend` method:

```python
app.middleware.prepend(EnsureTokenIsValid)
```

`use` is another name for `append`. Both accept several middleware at once:

```python
app.middleware.use(LogRequests, AddResponseTime)
```

`remove` takes a middleware off the global stack and out of every middleware group:

```python
app.middleware.remove(LogRequests)
```

<a name="assigning-middleware-to-routes"></a>
### Assigning Middleware to Routes

If you would like to assign middleware to specific routes, you may chain the `middleware` method when defining the route. You may pass the class itself, or a registered [alias](#middleware-aliases):

```python
from venom import Route
from app.Http.Middleware import EnsureTokenIsValid

Route.get('/profile', [ProfileController, 'show']).middleware(EnsureTokenIsValid)
```

You may assign multiple middleware to the route by passing several names:

```python
Route.get('/', [HomeController, 'index']).middleware('first', 'second')
```

A group of routes shares middleware through a `with` block:

```python
with Route.middleware('auth').group():
    Route.get('/dashboard', [DashboardController, 'index'])
    Route.resource('posts', PostController)
```

<a name="excluding-middleware"></a>
#### Excluding Middleware

When assigning middleware to a group of routes, you may occasionally need to prevent the middleware from being applied to an individual route within the group. You may accomplish this using the `withoutMiddleware` method:

```python
from app.Http.Middleware import EnsureTokenIsValid

with Route.middleware(EnsureTokenIsValid).group():
    Route.get('/', [HomeController, 'index'])

    Route.get('/profile', [ProfileController, 'show']).withoutMiddleware(EnsureTokenIsValid)
```

`withoutMiddleware` also reaches into middleware groups. Every route in `routes/web.py` runs the `web` group, and a single route can leave out the group's CSRF check:

```python
Route.post('/webhooks/github', [GithubWebhookController, 'handle']).withoutMiddleware('csrf')
```

<a name="middleware-groups"></a>
### Middleware Groups

Sometimes you may want to group several middleware under a single key to make them easier to assign to routes. You may accomplish this using the `group` method of the registry:

```python
from app.Http.Middleware import First, Second

app.middleware.group('group-name', [First, Second])
```

Middleware groups may be assigned to routes and groups using the same syntax as individual middleware:

```python
Route.get('/', [HomeController, 'index']).middleware('group-name')

with Route.middleware('group-name').group():
    ...
```

`appendToGroup`, `prependToGroup` and `removeFromGroup` change a group that already exists:

```python
app.middleware.appendToGroup('group-name', Third)
app.middleware.prependToGroup('group-name', Zeroth)
app.middleware.removeFromGroup('group-name', Second)
```

A group may contain aliases and other group names as well as classes; they are expanded when the route first runs.

<a name="default-middleware-groups"></a>
### Venom's Default Middleware Groups

Venom includes predefined `web` and `api` middleware groups that contain common middleware you may want to apply to your web and API routes. Remember, Venom automatically applies these middleware groups to the corresponding `routes/web.py` and `routes/api.py` files:

| The `web` Middleware Group |
|---|
| `venom.http.core_middleware.StartSession` |
| `venom.http.core_middleware.VerifyCsrfToken` |

The `api` group is empty by default. Add token authentication or rate limiting to it as your API needs them.

If you would like to append or prepend middleware to these groups, you may use the `web` and `api` methods. The `web` and `api` methods are convenient alternatives to the `appendToGroup` method:

```python
from app.Http.Middleware import EnsureTokenIsValid, EnsureUserIsSubscribed

app.middleware.web(append=[EnsureUserIsSubscribed])

app.middleware.api(prepend=[EnsureTokenIsValid])
```

You may even replace one of Venom's default middleware group entries with a custom middleware of your own:

```python
from venom.http.core_middleware import VerifyCsrfToken
from app.Http.Middleware import VerifyCsrfToken as MyVerifyCsrfToken

app.middleware.web(append=[MyVerifyCsrfToken], remove=[VerifyCsrfToken])
```

Or, you may redefine the group entirely:

```python
from venom.http.core_middleware import StartSession
from app.Http.Middleware import VerifyCsrfToken

app.middleware.group('web', [StartSession, VerifyCsrfToken])
```

> [!WARNING]
> `StartSession` must stay ahead of `VerifyCsrfToken` and of anything else that reads the session, since it is what loads the session for the request.

<a name="middleware-aliases"></a>
### Middleware Aliases

You may assign aliases to middleware in your application's `bootstrap/app.py` file. Middleware aliases allow you to define a short name for a given middleware class, which can be especially useful for middleware with long class names:

```python
from app.Http.Middleware import EnsureUserIsSubscribed

app.middleware.alias('subscribed', EnsureUserIsSubscribed)
```

Several aliases can be registered at once with a dict:

```python
app.middleware.alias({
    'subscribed': EnsureUserIsSubscribed,
    'response.time': AddResponseTime,
})
```

Once the middleware alias has been defined, you may use the alias when assigning the middleware to routes:

```python
Route.get('/profile', [ProfileController, 'show']).middleware('subscribed')
```

A route that names an alias nobody registered fails on its first request with a message that tells you to add `app.middleware.alias(...)`.

For convenience, some of Venom's built-in middleware are aliased by default. For example, the `auth` middleware is an alias for the authentication middleware. Below is a list of the default middleware aliases:

| Alias | Middleware |
|---|---|
| `auth` | Authenticate |
| `auth.basic` | AuthenticateWithBasicAuth |
| `guest` | RedirectIfAuthenticated |
| `verified` | EnsureEmailIsVerified |
| `can` | Authorize |
| `abilities` | CheckAbilities |
| `ability` | CheckForAnyAbility |
| `scopes` | CheckAbilities |
| `scope` | CheckForAnyAbility |
| `csrf` | `venom.http.core_middleware.VerifyCsrfToken` |
| `throttle` | ThrottleRequests |

The authentication and authorization middleware are described in the [authentication](/docs/{{version}}/authentication) and [authorization](/docs/{{version}}/authorization) documentation, and `throttle` in [rate limiting](/docs/{{version}}/routing#rate-limiting).

On a web route, `auth` redirects a guest to the login page and `verified` redirects to the verification notice. On a route in `routes/api.py` they answer in JSON instead: `auth` answers `401` with `{"message": "Unauthenticated."}`, and `verified`, `can` and `throttle` answer `403` or `429` with a JSON `message`. See [API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

<a name="controller-middleware"></a>
### Controller Middleware

A controller may list middleware for all of its actions in a `middleware` class attribute:

```python
from venom import public, view
from app.Http.Controllers.Controller import Controller


class BillingController(Controller):
    middleware = ['auth', 'subscribed']

    @public
    def show(this):
        return view('billing.show')
```

These run after the route's own middleware. See [controller middleware](/docs/{{version}}/controllers#controller-middleware).

<a name="middleware-order"></a>
### The Order Middleware Runs In

For each route, Venom builds one pipeline in this order:

1. global middleware, in the order of `append` and `prepend`;
2. the route's middleware: the `web` or `api` group of its route file, then each enclosing `with` group from the outside in, then the route's own `.middleware(...)`;
3. the controller's `middleware` attribute.

Groups and aliases are expanded in place. A middleware named twice with the same parameters runs only once. Middleware listed with `withoutMiddleware` are then taken out.

The pipeline is built on the route's first request and reused after that, so register middleware while the application boots (in `bootstrap/app.py` or a service provider), not inside a route.

<a name="middleware-parameters"></a>
## Middleware Parameters

Middleware can also receive additional parameters. For example, if your application needs to verify that the authenticated user has a given "role" before performing a given action, you could create an `EnsureUserHasRole` middleware that receives a role name as an additional argument.

Additional middleware parameters will be passed to the middleware after the `next` argument:

```python
from venom import Middleware, abort, ctx, public


class EnsureUserHasRole(Middleware):
    @public
    def handle(this, request: ctx.Request, next, role):
        user = request.user()
        if user is None or user.role != role:
            abort(403, f'Only a {role} can do that.')

        return next(request)
```

Middleware parameters may be specified when defining the route by separating the middleware name and parameters with a `:`:

```python
app.middleware.alias('role', EnsureUserHasRole)
```

```python
Route.put('/post/{id}', [PostController, 'update']).middleware('role:editor')
```

Multiple parameters may be delimited by commas:

```python
Route.put('/post/{id}', [PostController, 'update']).middleware('role:editor,publisher')
```

```python
class EnsureUserHasRole(Middleware):
    @public
    def handle(this, request, next, *roles):
        if request.user() is None or request.user().role not in roles:
            abort(403)
        return next(request)
```

Parameters always arrive as strings. Give them defaults when a route may leave them out: `def handle(this, request, next, maxAttempts='60', decayMinutes='1')`. A `handle` that takes only `request` and `next` is simply called without them.

<a name="registering-from-a-service-provider"></a>
## Registering From a Service Provider

The registry is also reachable from any [service provider](/docs/{{version}}/providers) as `this.app.middleware`, which is the way a package adds its own middleware:

```python
from venom import ServiceProvider, public
from app.Http.Middleware import EnsureUserIsSubscribed


class AppServiceProvider(ServiceProvider):
    @public
    def register(this):
        this.app.middleware.alias('subscribed', EnsureUserIsSubscribed)
```

> [!NOTE]
> Venom does not have terminable middleware (Laravel's `terminate` method) yet. Work that should happen after the response is sent belongs in a [queued job](/docs/{{version}}/queues).
