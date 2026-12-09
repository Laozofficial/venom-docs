# Service Container

- [Introduction](#introduction)
- [Automatic Injection](#automatic-injection)
    - [Where Injection Happens](#where-injection-happens)
- [Resolution Rules](#resolution-rules)
- [Injecting the Request](#injecting-the-request)
    - [Form Requests](#form-requests)
- [Injecting the Context](#injecting-the-context)
- [Route Parameters](#route-parameters)
    - [Route Model Binding](#route-model-binding)
    - [Binding Your Own Classes](#binding-your-own-classes)
- [Injecting ctx Types](#injecting-ctx-types)
- [Optional Parameters](#optional-parameters)
- [Parameters That Cannot Be Resolved](#parameters-that-cannot-be-resolved)
- [Controller Instances](#controller-instances)
- [Sharing Your Own Services](#sharing-your-own-services)
    - [Module-Level Services](#module-level-services)
    - [Per-Request Values](#per-request-values)

<a name="introduction"></a>
## Introduction

In Laravel, the service container builds your controllers and injects whatever their methods ask for
by type hint. Venom keeps the part you use every day, asking for what you need by type hint in a
controller action, and leaves out the rest.

```python
from venom import Controller, ctx
from app.Models import Post


class PostController(Controller):
    def update(this, request: ctx.Request, gate: ctx.Gate, post: Post):
        gate.authorize('update', post)
        post.update(request.validate({'title': 'sometimes|string|max:255'}))
        return post
```

Nothing in this action is created by hand. The request, the gate and the post are all handed to it.

> [!NOTE]
> Venom has no service container object. There is no `app.bind()`, `app.singleton()` or
> `app.make()`, and constructors are never injected. Everything an action can receive by type hint is
> listed in one namespace, [`ctx`](/docs/{{version}}/ctx), and the framework's services are reached
> through imports such as `from venom import Cache`. The rules on this page are the whole mechanism.

<a name="automatic-injection"></a>
## Automatic Injection

When a route is called, Venom looks at the parameters of its action and fills each one in, from its
name and its type hint. The same rules apply to every kind of action:

```python
# A closure route
@Route.get('/search')
def search(request: ctx.Request):
    return {'searching_for': request.query('q', '')}


# A controller action
class UserController(Controller):
    def show(this, user: User):
        return user


# A single-action controller
class AboutController(Controller):
    def __call__(this, request: ctx.Request):
        return view('about')
```

The first parameter of a method, `this`, is always skipped.

<a name="where-injection-happens"></a>
### Where Injection Happens

Injection happens for route actions only: closures, controller methods and single-action controllers.
Middleware, console commands, jobs, listeners and your own classes are called with fixed arguments.
They reach the current request with [`context()`](/docs/{{version}}/ctx#the-context-helper) instead.

<a name="resolution-rules"></a>
## Resolution Rules

Each parameter is resolved by the first rule that matches it:

| # | The parameter | Receives |
|---|---|---|
| 1 | is type-hinted with a form request (a subclass of `Request`) | the form request, already validated |
| 2 | is type-hinted `ctx.Request`, or is named `request` | the current `Request` |
| 3 | is type-hinted `ctx.Context`, or is named `context` or `c` | the current `Context` |
| 4 | is named like a route parameter, and its type hint has a `resolveRouteBinding` class method | the record that method finds, or a 404 |
| 5 | is named like a route parameter | the parameter's value, as a string |
| 6 | is type-hinted with an injectable `ctx` type | that type's object for this request |
| 7 | has a default value | its default |
| 8 | none of the above | an error that says how to fix it |

The sections below show each rule.

<a name="injecting-the-request"></a>
## Injecting the Request

Type-hint `ctx.Request` to receive the current request:

```python
from venom import Controller, ctx


class SearchController(Controller):
    def index(this, request: ctx.Request):
        term = request.query('q', '')
        page = request.integer('page', 1)
        return {'term': term, 'page': page}
```

A parameter named `request` receives the request even without a type hint, so `def index(this,
request):` works too. The type hint is still worth writing: it gives your editor autocomplete on every
request method.

<a name="form-requests"></a>
### Form Requests

Type-hint a form request instead, and the request is validated before your action is entered. If
validation fails, the action never runs: the visitor is redirected back with the errors, or an API
client receives a 422 response.

```python
from app.Http.Requests import StorePostRequest


class PostController(Controller):
    def store(this, request: StorePostRequest):
        post = Post.create(request.validated())
        return redirect().route('posts.show', post)
```

Any subclass of `Request` counts as a form request, so the parameter can have any name. See
[validation](/docs/{{version}}/validation).

<a name="injecting-the-context"></a>
## Injecting the Context

Type-hint `ctx.Context` to receive the whole request context: the request, plus everything middleware
and the framework shared for this request.

```python
from venom import Controller, ctx


class DashboardController(Controller):
    def index(this, c: ctx.Context):
        team = c.get('team')
        return {'path': c.request.path, 'team': team.name if team else None}
```

A parameter named `c` or `context` receives it without a type hint. Generated code uses `c` or
`context`, never `ctx`, because `ctx` is the namespace you import.

<a name="route-parameters"></a>
## Route Parameters

A parameter with the same name as a route parameter receives its value:

```python
@Route.get('/greet/{name}')
def greet(name):
    return f'Hello, {name}!'


@Route.get('/posts/{post}/comments/{comment}')
def showComment(post, comment):
    return {'post': post, 'comment': comment}
```

The value is always a string, as it appears in the URL. Convert it yourself when you need a number:

```python
@Route.get('/orders/{id}')
def show(id):
    return {'next': int(id) + 1}
```

<a name="route-model-binding"></a>
### Route Model Binding

When the parameter's type hint is a model, Venom loads the record instead of handing you the raw
value. `/posts/7` gives you the post with key 7:

```python
from app.Models import Post


@Route.get('/posts/{post}')
def show(post: Post):
    return post
```

If no post has that key, the action never runs and the visitor gets a 404. The parameter's name must
match the route parameter's name: `{post}` binds to `post`.

Every record bound this way is also kept on the request's context, under `boundModels`, keyed by
parameter name:

```python
def show(this, post: Post, c: ctx.Context):
    assert c.get('boundModels')['post'] is post
```

<a name="binding-your-own-classes"></a>
### Binding Your Own Classes

Route model binding is not tied to VenomORM. Any class with a `resolveRouteBinding(value, field=None)`
class method is bound, Laravel's own method name. Return the object, or `None` for a 404:

```python
class Plan:
    catalogue = {'starter': 5000, 'team': 20000}

    def __init__(this, name, price):
        this.name = name
        this.price = price

    @classmethod
    def resolveRouteBinding(cls, value, field=None):
        if value not in cls.catalogue:
            return None
        return cls(value, cls.catalogue[value])

    def toDict(this):
        return {'name': this.name, 'price': this.price}


@Route.get('/plans/{plan}')
def showPlan(plan: Plan):
    return plan            # {"name": "team", "price": 20000}
```

<a name="injecting-ctx-types"></a>
## Injecting ctx Types

The `ctx` namespace lists every type an action can ask for. Type-hint one and you receive the object
for the current request:

```python
from venom import Controller, ctx


class ProfileController(Controller):
    def update(this, request: ctx.Request, auth: ctx.Auth, session: ctx.Session, redirect: ctx.Redirect):
        auth.user().update(request.validate({'name': 'required|string|max:255'}))
        session.flash('status', 'Profile saved.')
        return redirect.back()
```

The injectable types are `ctx.Request`, `ctx.Context`, `ctx.Auth`, `ctx.Gate`, `ctx.Session`,
`ctx.Cookies`, `ctx.Redirect`, `ctx.Response` and `ctx.Config`. The [ctx](/docs/{{version}}/ctx) page
describes each one.

<a name="optional-parameters"></a>
## Optional Parameters

A parameter that matches none of the rules but has a default value keeps its default:

```python
@Route.get('/report')
def report(request: ctx.Request, format='html'):
    ...
```

This is also how you give an action a value Venom does not know about without an error.

<a name="parameters-that-cannot-be-resolved"></a>
## Parameters That Cannot Be Resolved

A parameter with no default that matches no rule is a mistake in the code, so the request fails with an
error that names the parameter and the action, and says what to do:

```
Cannot resolve parameter "mailer" for ReportController.send. Type-hint it with a ctx type
(request: ctx.Request) or match a route parameter.
```

The most common causes are a typo in a route parameter name (`{post_id}` in the route, `postId` in the
action) and a type hint that is not injectable.

<a name="controller-instances"></a>
## Controller Instances

Venom creates each controller class once, with no arguments, the first time one of its routes is
called, and reuses that instance for every later request. A controller's constructor therefore cannot
ask for anything, and a controller should never keep per-request data on `this`:

```python
class PostController(Controller):
    def show(this, post: Post):
        this.current = post      # Do not do this: every request shares this controller
        return post
```

Keep per-request values in local variables, in the session or on the request's
[context](#per-request-values).

<a name="sharing-your-own-services"></a>
## Sharing Your Own Services

Without a container, you share your own services the way Python shares anything: with an import.

<a name="module-level-services"></a>
### Module-Level Services

Create the service once in a module and import it where you need it. A class with class methods, as
Venom's own `Cache` and `Log` are, reads like a Laravel facade:

```python
# app/Services/Exchange.py
from venom import Http, config


class Exchange:
    @classmethod
    def rate(cls, currency: str) -> float:
        response = Http.withToken(config('services.exchange.key')).get(
            f"{config('services.exchange.url')}/rates/{currency}")
        return response.json()['rate']
```

```python
from app.Services.Exchange import Exchange


class PriceController(Controller):
    def show(this, currency):
        return {'rate': Exchange.rate(currency)}
```

Configure such a service in a [service provider](/docs/{{version}}/providers)'s `register` or `boot`
method when it needs setup at start-up.

<a name="per-request-values"></a>
### Per-Request Values

A value that belongs to one request, such as the current tenant found by a middleware, goes on the
request's `Context`. Middleware sets it with `context().set()`, and the action reads it from
`ctx.Context`:

```python
from venom import Middleware, abort, context
from app.Models import Team


class ResolveTeam(Middleware):
    def handle(this, request, next):
        team = Team.where('slug', request.header('x-team')).first()
        if team is None:
            abort(404, 'Unknown team.')
        context().set('team', team)
        return next(request)
```

```python
class ProjectController(Controller):
    def index(this, c: ctx.Context):
        return c.get('team').projects
```

See [ctx](/docs/{{version}}/ctx#sharing-values-between-middleware-and-actions).
