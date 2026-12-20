# Controllers

- [Introduction](#introduction)
- [Writing Controllers](#writing-controllers)
    - [Basic Controllers](#basic-controllers)
    - [The Base Controller](#the-base-controller)
    - [The @public Decorator](#the-public-decorator)
    - [Single Action Controllers](#single-action-controllers)
    - [Controllers in Subfolders](#controllers-in-subfolders)
- [Controller Middleware](#controller-middleware)
- [Resource Controllers](#resource-controllers)
    - [Actions Handled by Resource Controllers](#actions-handled-by-resource-controllers)
    - [Update and Destroy From a Form](#resource-forms-method-spoofing)
    - [Specifying the Resource Model](#specifying-the-resource-model)
    - [Partial Resource Routes](#restful-partial-resource-routes)
    - [API Resource Controllers](#api-resource-controllers)
    - [Nested Resources](#restful-nested-resources)
    - [Naming Resource Routes](#restful-naming-resource-routes)
- [Dependency Injection and Controllers](#dependency-injection-and-controllers)
    - [What an Action Can Receive](#what-an-action-can-receive)
    - [The Whole Context](#the-whole-context)
    - [Form Requests](#form-requests)
    - [Route Parameters and Models](#route-parameters-and-models)
- [Controller Instances](#controller-instances)
- [Generator Options](#generator-options)

<a name="introduction"></a>
## Introduction

Instead of defining all of your request handling logic as functions in your route files, you may wish to organize this behavior using "controller" classes. Controllers can group related request handling logic into a single class. For example, a `UserController` class might handle all incoming requests related to users, including showing, creating, updating, and deleting users. By default, controllers are stored in the `app/Http/Controllers` directory.

<a name="writing-controllers"></a>
## Writing Controllers

<a name="basic-controllers"></a>
### Basic Controllers

To quickly generate a new controller, you may run the `make:controller` command. By default, all of the controllers for your application are stored in the `app/Http/Controllers` directory:

```shell
venom make:controller UserController
```

Let's take a look at an example of a basic controller. A controller may have any number of public methods which will respond to incoming HTTP requests:

```python
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import User


class UserController(Controller):
    @public
    def show(this, id):
        """Show the profile for a given user."""
        return view('user.profile', {
            'user': User.findOrFail(id),
        })
```

```python async
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import User


class UserController(Controller):
    @public
    async def show(this, id):
        """Show the profile for a given user."""
        return view('user.profile', {
            'user': await User.findOrFailAsync(id),
        })
```

Once you have written a controller class and method, you may define a route to the controller method like so:

```python
from venom import Route
from app.Http.Controllers import UserController

Route.get('/user/{id}', [UserController, 'show'])
```

When an incoming request matches the specified route URI, the `show` method on the `UserController` class will be invoked and the route parameters will be passed to the method.

> [!NOTE]
> Every method takes `this` as its first parameter, where Laravel writes `public function show()`. Python does not care what the first parameter is called, and `this` reads the way a Laravel developer expects. It is the one new rule.

`make:controller` adds the new class to `app/Http/Controllers/__init__.py`, so `from app.Http.Controllers import UserController` works without any import bookkeeping.

<a name="the-base-controller"></a>
### The Base Controller

Controllers are not required to extend a base class. However, a new project's controllers extend `app/Http/Controllers/Controller.py`, which itself extends Venom's `Controller`:

```python
from venom import Controller as BaseController


class Controller(BaseController):
    """Every controller in this app extends this one. Shared helpers go here."""
```

Helpers that every controller should share go in this class.

<a name="the-public-decorator"></a>
### The @public Decorator

Generated controllers put `@public` above every action. Python has no access modifiers, so `@public`, `@protected` and `@private` exist to make a Venom class read like a Laravel class:

```python
from venom import private, public
from app.Http.Controllers.Controller import Controller


class ReportController(Controller):
    @public
    def index(this):
        return {'total': this._total()}

    @private
    def _total(this):
        return 42
```

> [!NOTE]
> The visibility decorators are documentation only; nothing is enforced. Any method of the controller can be routed to. A leading underscore, as in `_total`, is the real Python signal for "do not call this from outside".

<a name="single-action-controllers"></a>
### Single Action Controllers

If a controller action is particularly complex, you might find it convenient to dedicate an entire controller class to that single action. To accomplish this, you may define a single `__call__` method within the controller. `__call__` is Python's name for Laravel's `__invoke`:

```python
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class AboutController(Controller):
    """A single-action controller: Route.get('/about', AboutController) calls __call__."""

    @public
    def __call__(this):
        return view('about', {'postCount': Post.count()})
```

```python async
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class AboutController(Controller):
    """A single-action controller: Route.get('/about', AboutController) calls __call__."""

    @public
    async def __call__(this):
        return view('about', {'postCount': await Post.countAsync()})
```

When registering routes for single action controllers, you do not need to specify a controller method. Instead, you may simply pass the name of the controller to the router:

```python
from app.Http.Controllers import AboutController

Route.get('/about', AboutController).name('about')
```

You may generate an invokable controller by using the `--invokable` option of the `make:controller` command:

```shell
venom make:controller AboutController --invokable
```

The generated `__call__` returns a view named after the controller, `view('about')` here, ready for you to create with `venom make:view about`.

<a name="controllers-in-subfolders"></a>
### Controllers in Subfolders

Give a path to `make:controller` to place the controller in a subfolder, as Laravel does. The demo application keeps its JSON API controllers apart from its page controllers this way:

```shell
venom make:controller Api/PostController --api
```

The class lands in `app/Http/Controllers/Api/PostController.py`, the `Api` folder becomes a package, and you import it from there:

```python
from app.Http.Controllers.Api import PostController
```

<a name="controller-middleware"></a>
## Controller Middleware

[Middleware](/docs/{{version}}/middleware) may be assigned to the controller's routes in your route files:

```python
Route.get('/profile', [UserController, 'show']).middleware('auth')
```

Or, you may find it convenient to specify middleware within your controller class. List them in the controller's `middleware` attribute, and they apply to every action of the controller:

```python
from venom import public, view
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    middleware = ['auth', 'verified']

    @public
    def show(this, id):
        return view('user.profile', {'id': id})
```

Entries may be aliases, group names, aliases with parameters such as `'role:editor'`, or middleware classes. They run after the route's own middleware.

> [!NOTE]
> Laravel controllers can limit a middleware to some actions with `only` and `except`. A Venom controller's `middleware` applies to all of its actions; give individual routes their middleware in the route file instead.

<a name="resource-controllers"></a>
## Resource Controllers

If you think of each model in your application as a "resource", it is typical to perform the same sets of actions against each resource in your application. For example, imagine your application contains a `Photo` model and a `Movie` model. It is likely that users can create, read, update, or delete these resources.

Because of this common use case, Venom resource routing assigns the typical create, read, update, and delete ("CRUD") routes to a controller with a single line of code. To get started, we can use the `make:controller` command's `--resource` option to quickly create a controller to handle these actions:

```shell
venom make:controller PhotoController --resource
```

This command will generate a controller at `app/Http/Controllers/PhotoController.py`. The controller will contain a method for each of the available resource operations. Next, you may register a resource route that points to the controller:

```python
from venom import Route
from app.Http.Controllers import PhotoController

Route.resource('photos', PhotoController)
```

This single route declaration creates multiple routes to handle a variety of actions on the resource. The generated controller will already have methods stubbed for each of these actions:

```python
from venom import ctx, public, redirect, view
from app.Http.Controllers.Controller import Controller


class PhotoController(Controller):
    @public
    def index(this, request: ctx.Request):
        """Display a listing of the resource."""
        return view('photos.index')

    @public
    def create(this, request: ctx.Request):
        """Show the form for creating a new resource."""
        return view('photos.create')

    @public
    def store(this, request: ctx.Request):
        """Store a newly created resource in storage."""
        return redirect().to('/photos')

    @public
    def show(this, request: ctx.Request, photo):
        """Display the specified resource."""
        return view('photos.show', {'photo': photo})

    @public
    def edit(this, request: ctx.Request, photo):
        """Show the form for editing the specified resource."""
        return view('photos.edit', {'photo': photo})

    @public
    def update(this, request: ctx.Request, photo):
        """Update the specified resource in storage."""
        return redirect().to('/photos')

    @public
    def destroy(this, request: ctx.Request, photo):
        """Remove the specified resource from storage."""
        return redirect().to('/photos')
```

Remember, you can always get a quick overview of your application's routes by running the `route:list` command.

<a name="actions-handled-by-resource-controllers"></a>
### Actions Handled by Resource Controllers

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/photos` | index | photos.index |
| GET | `/photos/create` | create | photos.create |
| POST | `/photos` | store | photos.store |
| GET | `/photos/{photo}` | show | photos.show |
| GET | `/photos/{photo}/edit` | edit | photos.edit |
| PUT/PATCH | `/photos/{photo}` | update | photos.update |
| DELETE | `/photos/{photo}` | destroy | photos.destroy |

Here is a complete resource controller from the demo application. The `Post` type hints bind the `{post}` parameter to a model, and the form requests validate the input before the actions run:

```python
from venom import ctx, public, redirect, view
from app.Http.Controllers.Controller import Controller
from app.Http.Requests import StorePostRequest, UpdatePostRequest
from app.Models import Post


class PostController(Controller):
    """The blog's pages. Route.resource('posts', PostController) maps all seven actions."""

    @public
    def index(this, request: ctx.Request):
        posts = Post.with_('author').withCount('comments').latest().paginate(5)
        return view('posts.index', {'posts': posts})

    @public
    def create(this):
        return view('posts.create')

    @public
    def store(this, request: StorePostRequest):
        post = Post.create(request.validated())
        return redirect().route('posts.show', {'post': post.id}).with_('status', 'Post created.')

    @public
    def show(this, post: Post):
        post.load('author', 'tags', 'comments.author')
        return view('posts.show', {'post': post})

    @public
    def edit(this, post: Post):
        return view('posts.edit', {'post': post})

    @public
    def update(this, request: UpdatePostRequest, post: Post):
        post.update(request.validated())
        return redirect().route('posts.show', {'post': post.id}).with_('status', 'Post updated.')

    @public
    def destroy(this, post: Post):
        post.delete()
        return redirect().route('posts.index').with_('status', 'Post deleted.')
```

```python async
from venom import ctx, public, redirect, view
from app.Http.Controllers.Controller import Controller
from app.Http.Requests import StorePostRequest, UpdatePostRequest
from app.Models import Post


class PostController(Controller):
    """The blog's pages. Route.resource('posts', PostController) maps all seven actions."""

    @public
    async def index(this, request: ctx.Request):
        posts = await Post.with_('author').withCount('comments').latest().paginateAsync(5)
        return view('posts.index', {'posts': posts})

    @public
    def create(this):
        return view('posts.create')

    @public
    async def store(this, request: StorePostRequest):
        post = await Post.createAsync(request.validated())
        return redirect().route('posts.show', {'post': post.id}).with_('status', 'Post created.')

    @public
    async def show(this, post: Post):
        await post.loadAsync('author', 'tags', 'comments.author')
        return view('posts.show', {'post': post})

    @public
    def edit(this, post: Post):
        return view('posts.edit', {'post': post})

    @public
    async def update(this, request: UpdatePostRequest, post: Post):
        await post.updateAsync(request.validated())
        return redirect().route('posts.show', {'post': post.id}).with_('status', 'Post updated.')

    @public
    async def destroy(this, post: Post):
        await post.deleteAsync()
        return redirect().route('posts.index').with_('status', 'Post deleted.')
```

<a name="resource-forms-method-spoofing"></a>
### Update and Destroy From a Form

The `update` action answers `PUT` and `PATCH`, and `destroy` answers `DELETE`, but an HTML form can only send `GET` and `POST`. The edit and delete forms therefore post with a hidden `_method` field, written by the `@method` directive, and Venom routes the request to the right action. This is [form method spoofing](/docs/{{version}}/routing#form-method-spoofing):

```fang
<form method="POST" action="{{ route('posts.update', ['post' => $post->id]) }}">
    @csrf
    @method('PUT')
    <input name="title" value="{{ $post->title }}">
    <button>Save</button>
</form>

<form method="POST" action="{{ route('posts.destroy', ['post' => $post->id]) }}">
    @csrf
    @method('DELETE')
    <button>Delete</button>
</form>
```

API clients call the real verbs, or send the `X-HTTP-Method-Override` header when they cannot.

<a name="specifying-the-resource-model"></a>
### Specifying the Resource Model

The `--model` option generates a resource controller whose parameter and view folder are named after the model:

```shell
venom make:controller PhotoController --model=Photo
```

The actions take a `photo` parameter and render views under `photos.`. Add the type hint (`photo: Photo`) and the import to turn on [route model binding](/docs/{{version}}/routing#route-model-binding), so each action receives the model instead of its ID.

<a name="restful-partial-resource-routes"></a>
### Partial Resource Routes

When declaring a resource route, you may specify a subset of actions the controller should handle instead of the full set of default actions:

```python
Route.resource('photos', PhotoController).only(['index', 'show'])

Route.resource('photos', PhotoController).exclude(['create', 'store', 'update', 'destroy'])
```

> [!NOTE]
> `exclude` is Laravel's `except`, a reserved word in Python. Call `only` or `exclude` before `middleware` and `names` in the chain.

<a name="api-resource-controllers"></a>
### API Resource Controllers

When declaring resource routes that will be consumed by APIs, you will commonly want to exclude routes that present HTML templates such as `create` and `edit`. For convenience, you may use the `apiResource` method to automatically exclude these two routes:

```python
Route.apiResource('photos', PhotoController)
```

To quickly generate an API resource controller that does not include the `create` or `edit` methods, use the `--api` switch when executing the `make:controller` command:

```shell
venom make:controller PhotoController --api
```

The generated controller validates in `store` and `update` and answers JSON:

```python
from venom import ctx, public, response
from app.Http.Controllers.Controller import Controller


class PhotoController(Controller):
    @public
    def index(this, request: ctx.Request):
        """Display a listing of the resource."""
        return []

    @public
    def store(this, request: ctx.Request):
        """Store a newly created resource in storage."""
        data = request.validate({
            # 'title': 'required|string|max:255',
        })
        return response().json(data, 201)

    @public
    def show(this, request: ctx.Request, photo):
        """Display the specified resource."""
        return {'photo': photo}

    @public
    def update(this, request: ctx.Request, photo):
        """Update the specified resource in storage."""
        data = request.validate({
            # 'title': 'sometimes|string|max:255',
        })
        return {'photo': photo, **data}

    @public
    def destroy(this, request: ctx.Request, photo):
        """Remove the specified resource from storage."""
        return response().noContent()
```

A finished API controller usually returns [API resources](/docs/{{version}}/venomorm-resources). From the demo application:

```python
from venom import public, response
from app.Http.Controllers.Controller import Controller
from app.Http.Requests import StorePostRequest, UpdatePostRequest
from app.Http.Resources import PostResource
from app.Models import Post


class PostController(Controller):
    """The JSON API. Route.apiResource('posts', PostController) maps five actions."""

    @public
    def index(this):
        return PostResource.collection(Post.published().latest().paginate(10))

    @public
    def store(this, request: StorePostRequest):
        # Validation errors answer 422 with the messages as JSON; a new model answers 201
        return PostResource(Post.create(request.validated()))

    @public
    def show(this, post: Post):
        return PostResource(post)

    @public
    def update(this, request: UpdatePostRequest, post: Post):
        post.update(request.validated())
        return PostResource(post)

    @public
    def destroy(this, post: Post):
        post.delete()
        return response().noContent()
```

<a name="restful-nested-resources"></a>
### Nested Resources

Sometimes you may need to define routes to a nested resource. For example, a photo resource may have multiple comments that may be attached to the photo. To nest the resource controllers, you may use "dot" notation in your route declaration:

```python
Route.resource('photos.comments', PhotoCommentController)
```

This route will register a nested resource that may be accessed with URIs like the following:

```
/photos/{photo}/comments/{comment}
```

The controller's actions receive both parameters by name, and both may be bound to models:

```python
class PhotoCommentController(Controller):
    @public
    def show(this, photo: Photo, comment: Comment):
        return {'photo': photo.id, 'comment': comment.body}
```

<a name="restful-naming-resource-routes"></a>
### Naming Resource Routes

By default, all resource controller actions have a route name; however, you can override these names by passing a `names` dict with your desired route names:

```python
Route.resource('photos', PhotoController).names({
    'create': 'photos.build',
})
```

<a name="dependency-injection-and-controllers"></a>
## Dependency Injection and Controllers

Venom fills a controller action's parameters for you. You ask for what you need by type hint, and the framework hands it over. Every type you can ask for lives in one namespace, `ctx`, so autocomplete on `ctx.` is a tour of the framework:

```python
from venom import ctx, public, redirect
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    @public
    def store(this, request: ctx.Request, session: ctx.Session):
        name = request.input('name')

        # Store the user...
        session.flash('status', f'Welcome, {name}!')

        return redirect('/users')
```

If your controller method is also expecting input from a route parameter, list your route arguments with the other dependencies. Since parameters are matched by name, the order does not matter. For example, if your route is defined like so:

```python
Route.put('/user/{id}', [UserController, 'update'])
```

You may still type-hint the request and access your `id` parameter by defining your controller method as follows:

```python
class UserController(Controller):
    @public
    def update(this, request: ctx.Request, id):
        # Update the user...
        return redirect('/users')
```

> [!NOTE]
> Laravel resolves dependencies through its service container. Venom's actions receive the slices of the current request that the `ctx` types describe; there is no general container to bind your own classes into.

<a name="what-an-action-can-receive"></a>
### What an Action Can Receive

Venom looks at each parameter in turn and fills it from the first rule that applies:

| Parameter | Receives |
|---|---|
| a subclass of `FormRequest` | the request, validated before the action runs |
| `ctx.Request`, or any parameter named `request` | the current request |
| `ctx.Context`, or a parameter named `c` or `context` | the whole request [context](#the-whole-context) |
| a name matching a route segment, type-hinted with a class that has `resolveRouteBinding` | the bound model, or a 404 |
| any other name matching a route segment | the segment's value |
| `ctx.Session` | the session (on `web` routes) |
| `ctx.Cookies` | the cookie jar: read cookies, queue new ones |
| `ctx.Auth` | the request's authentication: `auth.user()`, `auth.guard('api')` |
| `ctx.Gate` | the authorization gate: `gate.authorize('update', post)` |
| `ctx.Redirect` | a redirector, like `redirect()` |
| `ctx.Response` | the response factory, like `response()` |
| `ctx.Config` | the configuration: `config.get('app.name')` |

A parameter with a default value that none of these fill keeps its default. Any other parameter is an error that names the parameter and tells you how to fix it.

A short example that asks for several at once:

```python
from venom import ctx, public
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class PostController(Controller):
    @public
    def update(this, request: ctx.Request, gate: ctx.Gate, post: Post):
        gate.authorize('update', post)
        post.update(request.validate({'title': 'sometimes|string|max:255'}))
        return {'id': post.id, 'title': post.title}
```

> [!NOTE]
> Autocomplete on `ctx.` shows every type an action can ask for, such as `ctx.Cache`, `ctx.Log`, `ctx.Storage`, `ctx.Params` and `ctx.Url`. Each one is listed in [ctx](/docs/{{version}}/ctx#available-types).

<a name="the-whole-context"></a>
### The Whole Context

Instead of a slice, an action may take the whole request context. It carries the request and whatever middleware handed forward with `set`:

```python
from venom import ctx, public
from app.Http.Controllers.Controller import Controller


class DashboardController(Controller):
    @public
    def index(this, c: ctx.Context):
        team = c.get('team')
        return {'path': c.request.path, 'team': team.name if team else None}
```

Code that is not an action, such as a helper or a model method, calls `context()` instead of having `ctx` passed through every function:

```python
from venom import context


def currentTeam():
    return context().get('team')
```

Outside a request, in a queued job or a console command, `context()` still returns a context; its `request` is `None`.

<a name="form-requests"></a>
### Form Requests

A parameter type-hinted with a form request receives the request after its rules have passed. If they fail, the action never runs: the user is redirected back with the errors, or an API client receives a 422 response:

```python
from venom import FormRequest, public


class StorePostRequest(FormRequest):
    @public
    def authorize(this):
        return True

    @public
    def rules(this):
        return {
            'title': 'required|string|max:120',
            'body': 'required|string|min:10',
        }
```

```python
@public
def store(this, request: StorePostRequest):
    post = Post.create(request.validated())
    return redirect().route('posts.show', {'post': post.id})
```

Form requests are created with `venom make:request StorePostRequest` and covered in the [validation documentation](/docs/{{version}}/validation#form-request-validation).

<a name="route-parameters-and-models"></a>
### Route Parameters and Models

A route parameter arrives as a string unless it has a [type](/docs/{{version}}/routing#parameter-types). Type-hint it with a model and it arrives as the model, or the request ends in a 404:

```python
@public
def show(this, post: Post):
    return view('posts.show', {'post': post})
```

[Route model binding](/docs/{{version}}/routing#route-model-binding) explains how to bind by another column and how to bind classes that are not models.

<a name="controller-instances"></a>
## Controller Instances

Venom creates one instance of each controller class the first time one of its routes runs, and reuses it for every later request.

> [!WARNING]
> Because the instance is shared between requests (and between the threads that serve them), never keep request data on `this`. Pass values between methods as arguments, or keep them on the [context](#the-whole-context).

<a name="generator-options"></a>
## Generator Options

`make:controller` accepts these options:

| Option | Writes |
|---|---|
| (none) | an empty controller class |
| `--resource`, `-r` | the seven resource actions, rendering views and redirecting |
| `--model=Photo`, `-m Photo` | a resource controller with a `photo` parameter and `photos.` views |
| `--api` | the five API actions, validating and answering JSON |
| `--invokable`, `-i` | a single-action controller with `__call__` |
| `--force` | overwrites a controller that already exists |

The name may include folders (`Admin/UserController`), and the `Controller` suffix is added when you leave it off:

```shell
venom make:controller Photo --api       # writes PhotoController
```
