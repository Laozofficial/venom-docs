# Routing

- [Basic Routing](#basic-routing)
    - [What Is a Lambda?](#what-is-a-lambda)
    - [Why Chains Are Wrapped in Brackets](#chains-in-brackets)
    - [The Default Route Files](#the-default-route-files)
    - [API Routes Answer in JSON](#api-routes-answer-in-json)
    - [Decorated Routes and Lambda Routes](#decorated-routes-and-lambda-routes)
    - [Available Router Methods](#available-router-methods)
    - [Redirect Routes](#redirect-routes)
    - [View Routes](#view-routes)
    - [Listing Your Routes](#listing-your-routes)
- [Route Parameters](#route-parameters)
    - [Required Parameters](#required-parameters)
    - [Parameters and Dependency Injection](#parameters-and-dependency-injection)
    - [Optional Parameters](#parameters-optional-parameters)
    - [Parameter Types](#parameter-types)
    - [Regular Expression Constraints](#parameters-regular-expression-constraints)
    - [Global Constraints](#parameters-global-constraints)
- [Named Routes](#named-routes)
    - [Checking That a Route Exists](#checking-that-a-route-exists)
- [Route Groups](#route-groups)
    - [Middleware](#route-group-middleware)
    - [Controllers](#route-group-controllers)
    - [Subdomain Routing](#route-group-subdomain-routing)
    - [Route Prefixes](#route-group-prefixes)
    - [Route Name Prefixes](#route-group-name-prefixes)
    - [Nested Groups](#nested-groups)
    - [The Keyword Form](#the-keyword-form)
    - [The Callback Form](#the-callback-form)
- [Route Middleware](#route-middleware)
    - [Excluding Middleware](#excluding-middleware)
- [Route Model Binding](#route-model-binding)
    - [Implicit Binding](#implicit-binding)
    - [Customizing the Key](#customizing-the-key)
    - [Custom Keys and Scoping](#implicit-model-binding-scoping)
    - [Customizing Missing Model Behavior](#customizing-missing-model-behavior)
    - [Binding Any Class](#binding-any-class)
    - [Explicit Binding](#explicit-binding)
    - [Customizing the Resolution Logic](#customizing-the-resolution-logic)
- [Resource Routes](#resource-routes)
    - [Partial Resource Routes](#restful-partial-resource-routes)
    - [API Resource Routes](#api-resource-routes)
    - [Nested Resources](#restful-nested-resources)
    - [Naming Resource Routes](#restful-naming-resource-routes)
    - [Constraints and Missing Models](#restful-constraints-and-missing-models)
    - [Singleton Resources](#singleton-resources)
- [Fallback Routes](#fallback-routes)
- [Rate Limiting](#rate-limiting)
    - [Quick Limits](#quick-limits)
    - [Defining Rate Limiters](#defining-rate-limiters)
    - [Attaching Rate Limiters to Routes](#attaching-rate-limiters-to-routes)
- [Form Method Spoofing](#form-method-spoofing)
- [Accessing the Current Route](#accessing-the-current-route)
- [Cross-Origin Resource Sharing (CORS)](#cors)
- [Route Caching](#route-caching)

<a name="basic-routing"></a>
## Basic Routing

The most basic Venom routes accept a URI and an action, which gives you a very simple and expressive way of defining routes and behavior without complicated configuration files:

```python
from venom import Route

Route.get('/greeting', lambda: 'Hello World')
```

The action can be a function, a [lambda](#what-is-a-lambda), a controller action written as `[Controller, 'method']`, or a single-action controller class. Whatever the action returns becomes the response: a string becomes an HTML page, and a dict or a list becomes JSON. The [responses documentation](/docs/{{version}}/responses) covers every return value Venom understands.

<a name="what-is-a-lambda"></a>
### What Is a Lambda?

You will see the word `lambda` all through these docs. A lambda is Python's way to write a small function right where it is used, without giving it a name. It is what PHP calls a closure or an arrow function, and what JavaScript calls an arrow function:

```python
lambda: 'Hello World'           # takes nothing, returns 'Hello World'
lambda id: 'User ' + id         # takes id, returns 'User ' + id
lambda user: user.age >= 18     # takes user, returns True or False
```

Read it as: the names before the colon are what the function receives, and the expression after the colon is what it returns. There is no `return` keyword; the value of the expression is the result. If you know Laravel, these two lines say the same thing:

```php
Route::get('/user/{id}', fn ($id) => 'User '.$id);
```

```python
Route.get('/user/{id}', lambda id: 'User ' + id)
```

A lambda is always optional. It holds one expression and nothing more, so when the work needs a second line, or you simply prefer a name, write an ordinary function and pass that instead. Everywhere these docs pass a lambda, a function works the same way:

```python
def isAdult(user):
    return user.age >= 18

adults = users.filter(isAdult)                        # a named function
adults = users.filter(lambda user: user.age >= 18)    # the same thing, inline
```

For routes there is a third spelling, the [decorated route](#decorated-routes-and-lambda-routes), which puts the route on top of a function.

<a name="chains-in-brackets"></a>
### Why Chains Are Wrapped in Brackets

Many examples in these docs put a pair of brackets around a chain of method calls:

```python
posts = (Post.where('published', True)
    .with_('author')
    .latest()
    .get())
```

The brackets are there because of how Python reads lines. PHP keeps reading a statement until it reaches the `;`, so a chain can run over as many lines as you like. Python has no `;`. It ends a statement at the end of the line, so without the brackets it would stop after `Post.where('published', True)` and then fail on the next line, because a line cannot begin with `.with_('author')`.

Wrapping the chain in `( ... )` tells Python to keep reading until the closing bracket. The brackets change nothing about what the code does. They only let you put each call on its own line.

A chain that fits on one line needs no brackets at all:

```python
posts = Post.where('published', True).with_('author').latest().get()
```

If you would rather not use them, there are two other ways to break a long chain. You can end each line with a backslash, though a stray space after a backslash is an error:

```python
posts = Post.where('published', True)     .with_('author')     .latest()     .get()
```

Or you can build the query one step at a time, which is also the way to add a step only under some condition:

```python
query = Post.where('published', True)
query = query.with_('author')
posts = query.latest().get()
```

All four forms run the same query. The docs use the brackets because Python's own style guide recommends them for long lines.

<a name="the-default-route-files"></a>
### The Default Route Files

All Venom routes are defined in your route files, which are located in the `routes` directory. These files are loaded automatically when the application boots. The `routes/web.py` file defines routes for your web interface. These routes are assigned the `web` middleware group, which provides features like session state and CSRF protection.

For most applications, you will begin by defining routes in your `routes/web.py` file. The routes defined there may be reached by entering the route's URL in your browser:

```python
from venom import Route
from app.Http.Controllers import UserController

Route.get('/user', [UserController, 'index'])
```

Routes defined in `routes/api.py` are nested inside a route group that adds the `/api` URI prefix and the `api` middleware group, so you do not need to apply the prefix to every route in the file:

```python
from venom import Route


@Route.get('/ping')
def ping():
    return {'pong': True}
```

The route above answers `GET /api/ping`. The `api` group has no session and no CSRF protection, since API clients authenticate with tokens rather than cookies.

A third file, `routes/console.py`, holds closure commands and the task schedule. It is described in the [console documentation](/docs/{{version}}/console).

> [!NOTE]
> Route files are ordinary Python files. Venom runs each one once when the application boots, so a route file may import controllers and models like any other module.

<a name="api-routes-answer-in-json"></a>
### API Routes Answer in JSON

Every route defined in `routes/api.py` (and any other route you give the `api` middleware group) is marked as an API request, so Venom answers it in JSON even when the client sends no `Accept: application/json` header. Inside such a route, `request.isApi()` and `request.expectsJson()` both return `True`, and everything Venom answers for you follows:

| Situation | Answer from an API route |
|---|---|
| Validation fails | `422`, `{"message": ..., "errors": {...}}` |
| `abort(403, 'Not yours.')` | `403`, `{"message": "Not yours."}` |
| The `auth` middleware finds no user | `401`, `{"message": "Unauthenticated."}`, instead of a redirect to the login page |
| The `verified` middleware, a failed authorization, or throttling | `403` or `429`, with a JSON `message` |
| A URL under `/api` that matches no route | `404`, `{"message": "Not Found"}` |
| An unhandled exception | `500` as JSON, with the [debug payload](/docs/{{version}}/errors#json-errors) when `APP_DEBUG` is on |

```python
# routes/api.py
from venom import Route, ctx


@Route.post('/users')
def store(request: ctx.Request):
    return request.validate({'email': 'required|email'})
```

```python async
# routes/api.py
from venom import Route, ctx


@Route.post('/users')
async def store(request: ctx.Request):
    return await request.validate({'email': 'required|email'})
```

A `POST /api/users` with an invalid email answers `422` with the errors as JSON, whatever headers the client sent. Routes in `routes/web.py` are unchanged: they answer JSON only when the request [asks for it](/docs/{{version}}/requests#content-negotiation), and HTML pages and redirects otherwise.

<a name="decorated-routes-and-lambda-routes"></a>
### Decorated Routes and Lambda Routes

A Python lambda can only hold a single expression. When a route needs more than one line, write a function and put the route above it as a decorator. The decorated function becomes the route's action:

```python
from venom import Route, view


@Route.get('/')
def welcome():
    return view('welcome')
```

A decorated route may still be named or given middleware, because every route method returns the route definition, and the definition is what decorates the function:

```python
@Route.get('/posts/{post}').name('posts.show')
def showPost(post):
    return {'post': post}
```

When the action is a single expression, a lambda keeps the route on one line. The two forms below are the same route:

```python
Route.get('/ping', lambda: 'pong')


@Route.get('/ping')
def ping():
    return 'pong'
```

> [!NOTE]
> Laravel passes a closure as the second argument: `Route::get('/', function () { ... })`. Python closures cannot hold statements, so Venom uses a decorator for anything longer than one expression. This and `with` blocks for groups are the only structural differences from a Laravel routes file.

<a name="available-router-methods"></a>
### Available Router Methods

The router allows you to register routes that respond to any HTTP verb:

```python
Route.get(uri, action)
Route.post(uri, action)
Route.put(uri, action)
Route.patch(uri, action)
Route.delete(uri, action)
Route.options(uri, action)
```

A `get` route also answers `HEAD` requests. Sometimes you may need to register a route that responds to multiple HTTP verbs. You may do so using the `match` method. Or, you may even register a route that responds to all HTTP verbs using the `any` method:

```python
Route.match(['GET', 'POST'], '/', lambda: 'Hello World')

Route.any('/', lambda: 'Hello World')
```

`any` answers `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE` and `OPTIONS`. Inside the action, `request.method` tells you which verb arrived:

```python
from venom import Route, ctx


@Route.any('/webhook')
def webhook(request: ctx.Request):
    if request.isMethod('get'):
        return 'Send a POST to this URL.'
    return {'received': request.all()}
```

A controller action is written as a list of the controller class and the method name:

```python
from app.Http.Controllers import PostController

Route.get('/latest', [PostController, 'index'])
```

Laravel's string form also works. Give the dotted module path of the controller, an `@`, and the method:

```python
Route.post('/login', 'app.Http.Controllers.Auth.LoginController@login')
```

<a name="redirect-routes"></a>
### Redirect Routes

If you are defining a route that redirects to another URI, you may use the `Route.redirect` method. This method provides a convenient shortcut so that you do not have to define a full route or controller for performing a simple redirect:

```python
Route.redirect('/here', '/there')
```

By default, `Route.redirect` returns a `302` status code. You may customize the status code using the optional third argument:

```python
Route.redirect('/blog', '/posts', 301)
```

Or, you may use the `Route.permanentRedirect` method to return a `301` status code:

```python
Route.permanentRedirect('/here', '/there')
```

<a name="view-routes"></a>
### View Routes

If your route only needs to return a [view](/docs/{{version}}/views), you may use the `Route.view` method. Like the `redirect` method, this method provides a simple shortcut so that you do not have to define a full route or controller. The `view` method accepts a URI as its first argument and a view name as its second argument. In addition, you may provide a dict of data to pass to the view as an optional third argument:

```python
Route.view('/welcome', 'welcome')

Route.view('/welcome', 'welcome', {'name': 'Taylor'})
```

A fourth argument sets the status code of the response, which is `200` by default:

```python
Route.view('/gone', 'errors.gone', {}, 410)
```

Redirect and view routes hold no closure, so the [route cache](#route-caching) can store them.

<a name="listing-your-routes"></a>
### Listing Your Routes

The `route:list` command can easily provide an overview of all of the routes that are defined by your application:

```shell
venom route:list
```

The table shows each route's methods, URI, name, action and middleware. `HEAD` is left out of the methods column, since every `GET` route answers it. A lambda prints as `Closure`, a decorated function as `Closure` followed by its name, a controller action as `PostController@index`, and a single-action controller as its class name.

You may ask the command to only show routes whose URI contains a given string:

```shell
venom route:list --path=api
```

<a name="route-parameters"></a>
## Route Parameters

<a name="required-parameters"></a>
### Required Parameters

Sometimes you will need to capture segments of the URI within your route. For example, you may need to capture a user's ID from the URL. You may do so by defining route parameters:

```python
Route.get('/user/{id}', lambda id: 'User ' + id)
```

You may define as many route parameters as required by your route:

```python
@Route.get('/posts/{post}/comments/{comment}')
def showComment(post, comment):
    return {'post': post, 'comment': comment}
```

Route parameters are always encased within `{}` braces and should consist of letters, digits and underscores. Parameters reach the action **by name**: the `{post}` segment fills the argument called `post`. The order of the arguments in the function does not matter.

Unless you give the parameter a [type](#parameter-types), its value arrives as a string, exactly as it appeared in the URL:

```python
Route.get('/user/{id}', lambda id: {'id': id})   # GET /user/7 answers {"id": "7"}
```

<a name="parameters-and-dependency-injection"></a>
### Parameters and Dependency Injection

If your route has dependencies that you would like Venom to inject into your action, type-hint them. Because parameters are matched by name, route parameters and injected dependencies can be listed in any order:

```python
from venom import Route, ctx


@Route.get('/user/{id}')
def showUser(request: ctx.Request, id):
    return {'id': id, 'ip': request.ip()}
```

An argument named `request` receives the request even without a type hint, so a lambda can ask for it too:

```python
Route.get('/search', lambda request: {'q': request.query('q')})
```

The [controllers documentation](/docs/{{version}}/controllers#dependency-injection-and-controllers) lists everything an action can receive.

<a name="parameters-optional-parameters"></a>
### Optional Parameters

Occasionally you may need to specify a route parameter that may not always be present in the URI. You may do so by placing a `?` mark after the parameter name. Make sure to give the route's corresponding argument a default value:

```python
@Route.get('/user/{name?}')
def showUser(name='John'):
    return f'Hello, {name}!'
```

`GET /user/Ada` answers `Hello, Ada!` and `GET /user` answers `Hello, John!`. When an optional parameter is left off, the action receives the argument's default value, or `None` when the argument has no default:

```python
@Route.get('/posts/{post}/{page:int?}')
def showPage(post, page):
    return {'post': post, 'page': page}   # GET /posts/7 answers {"post": "7", "page": null}
```

As the example shows, an optional parameter may also have a [type](#parameter-types): `{page:int?}`. Only trailing optional parameters may be left off. A route such as `/users/{name?}/posts` always needs its `name` segment, because the segments after it are not optional.

When you generate a URL for the route with [`route()`](/docs/{{version}}/urls#urls-for-named-routes), a missing optional parameter is simply left off:

```python
Route.get('/users/{name?}', showUser).name('users.show')

route('users.show', {'name': 'ada'})   # 'https://example.com/users/ada'
route('users.show')                     # 'https://example.com/users'
```

<a name="parameter-types"></a>
### Parameter Types

A parameter may name a type after a colon. The segment must then match that type, or the route does not match at all, and the value reaches the action already converted:

```python
Route.get('/user/{id:int}', lambda id: {'id': id, 'next': id + 1})
```

`GET /user/5` answers `{"id": 5, "next": 6}`, while `GET /user/abc` does not match this route and answers 404. The available types are:

| Type | Matches | Value |
|---|---|---|
| `str` (the default) | anything except a `/` | `str` |
| `int` | digits | `int` |
| `float` | a decimal number | `float` |
| `uuid` | a UUID such as `0b6f5c1e-...` | `uuid.UUID` |
| `path` | anything, including `/` | `str` |

The `path` type is how you capture a value that contains slashes:

```python
Route.get('/docs/{page:path}', lambda page: f'You asked for {page}')   # GET /docs/routing/groups
```

`route()` and `redirect().route()` fill a typed parameter by its name, the same as a plain one, so `route('users.show', {'id': 5})` gives `/user/5` for a `/user/{id:int}` route named `users.show`.

<a name="parameters-regular-expression-constraints"></a>
### Regular Expression Constraints

You may constrain the format of your route parameters using the `where` method on a route definition. The `where` method accepts the name of the parameter and a regular expression defining how the parameter should be constrained:

```python
Route.get('/user/{name}', lambda name: name).where('name', '[A-Za-z]+')

Route.get('/user/{id}', lambda id: id).where('id', '[0-9]+')

Route.get('/user/{id}/{name}', lambda id, name: name).where({'id': '[0-9]+', 'name': '[a-z]+'})
```

The expression must match the whole segment. For convenience, some commonly used regular expression patterns have helper methods that allow you to quickly add pattern constraints to your routes:

```python
Route.get('/user/{id}/{name}', showUser).whereNumber('id').whereAlpha('name')

Route.get('/user/{name}', showUser).whereAlphaNumeric('name')

Route.get('/user/{id}', showUser).whereUuid('id')

Route.get('/user/{id}', showUser).whereUlid('id')

Route.get('/category/{category}', showCategory).whereIn('category', ['movie', 'song', 'painting'])
```

`whereNumber`, `whereAlpha`, `whereAlphaNumeric`, `whereUuid` and `whereUlid` accept several parameter names at once: `whereNumber('year', 'month')`.

If the incoming request does not match the route pattern constraints, the route does not match and Venom tries the routes registered after it. This lets two routes share a URI shape:

```python
Route.get('/users/{id}', lambda id: f'User number {id}').whereNumber('id')
Route.get('/users/{name}', lambda name: f'User called {name}').whereAlpha('name')
```

`GET /users/42` reaches the first route, `GET /users/ada` the second, and `GET /users/ada1` neither, so it answers 404.

A group may constrain every route inside it:

```python
with Route.where('slug', '[a-z-]+').prefix('posts').group():
    Route.get('/{slug}', [PostController, 'show'])
```

<a name="parameters-global-constraints"></a>
### Global Constraints

If you would like a route parameter to always be constrained by a given regular expression, you may use the `Route.pattern` method. You should define these patterns in the `boot` method of your application's `app/Providers/AppServiceProvider.py`:

```python
from venom import Route, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Route.pattern('id', '[0-9]+')
```

Once the pattern has been defined, it is automatically applied to all routes using that parameter name. `Route.patterns({'id': '[0-9]+', 'slug': '[a-z-]+'})` defines several at once. A `where` on the route itself wins over the global pattern.

<a name="named-routes"></a>
## Named Routes

Named routes allow the convenient generation of URLs or redirects for specific routes. You may specify a name for a route by chaining the `name` method onto the route definition:

```python
Route.get('/user/profile', [UserProfileController, 'show']).name('profile')
```

The decorator form chains the same way:

```python
@Route.get('/').name('home')
def welcome():
    return view('welcome')
```

> [!WARNING]
> Route names should always be unique. When two routes share a name, `route()` uses the first one registered.

<a name="generating-urls-to-named-routes"></a>
#### Generating URLs to Named Routes

Once you have assigned a name to a given route, you may use the route's name when generating URLs or redirects via the `route` and `redirect` helper functions:

```python
from venom import redirect, route

# Generating URLs...
url = route('profile')

# Generating redirects...
return redirect().route('profile')
```

If the named route defines parameters, you may pass the parameters as the second argument to the `route` function. The given parameters will automatically be inserted into the generated URL in their correct positions:

```python
Route.get('/user/{id}/profile', [UserProfileController, 'show']).name('profile')

url = route('profile', {'id': 1})   # 'https://example.com/user/1/profile'
```

Instead of a dict, you may pass a model. Venom fills the route's first parameter with the model's route key (its `getRouteKey()`, or its `id`):

```python
url = route('posts.show', post)   # 'https://example.com/posts/7'
```

`route()` returns an absolute URL. For the path alone, pass `False` as the third argument: `route('profile', None, False)`. The [URL generation documentation](/docs/{{version}}/urls) has more.

<a name="checking-that-a-route-exists"></a>
### Checking That a Route Exists

`Route.has` tells you whether a route with the given name is registered. Given several names, it returns `True` only when all of them exist:

```python
if Route.has('profile'):
    ...

Route.has('login', 'register')
```

To find out whether the current request was routed to a given named route, see [accessing the current route](#accessing-the-current-route).

<a name="route-groups"></a>
## Route Groups

Route groups allow you to share route attributes, such as middleware, across a large number of routes without needing to define those attributes on each individual route.

A group is a `with` block. Every route registered inside the block receives the group's attributes:

```python
with Route.middleware('auth').group():
    Route.get('/dashboard', [DashboardController, 'index'])
    Route.get('/settings', [SettingsController, 'edit'])
```

> [!NOTE]
> Laravel passes a closure to `group()`. Venom uses a `with` block because a Python lambda cannot contain several statements. The block may contain anything a route file can: decorated functions, resources, and other groups.

<a name="route-group-middleware"></a>
### Middleware

To assign [middleware](/docs/{{version}}/middleware) to all routes within a group, you may use the `middleware` method before defining the group. Middleware are executed in the order they are listed:

```python
with Route.middleware('first', 'second').group():

    @Route.get('/')
    def home():
        # Uses first & second middleware...
        return 'home'

    @Route.get('/user/profile')
    def profile():
        # Uses first & second middleware...
        return 'profile'
```

<a name="route-group-controllers"></a>
### Controllers

If a group of routes all utilize the same [controller](/docs/{{version}}/controllers), you may use the `controller` method to define the common controller for all of the routes within the group. Then, when defining the routes, you only need to provide the controller method that they invoke:

```python
from app.Http.Controllers import OrderController

with Route.controller(OrderController).group():
    Route.get('/orders/{id}', 'show')
    Route.post('/orders', 'store')
```

A string that contains an `@` is still read as a full `module.Controller@method` action, so the two forms can be mixed inside the group.

<a name="route-group-subdomain-routing"></a>
### Subdomain Routing

Route groups may also be used to handle subdomain routing. Subdomains may be assigned route parameters just like route URIs, allowing you to capture a portion of the subdomain for usage in your route or controller. The subdomain may be specified by calling the `domain` method before defining the group:

```python
with Route.domain('{account}.example.com').group():

    @Route.get('/user/{id}')
    def showUser(account, id):
        return f'User {id} of {account}'
```

The routes only answer requests whose `Host` header matches the pattern. A request for any other host falls through to the routes registered after the group. The subdomain parameter reaches the action by name, like a URI parameter.

When you generate the URL of a named route in a domain group, `route()` returns an absolute URL with the scheme taken from `APP_URL`, and fills the domain's parameters from the parameters you pass:

```python
with Route.domain('{account}.example.com').group():
    Route.get('/', [TenantController, 'home']).name('tenant.home')

route('tenant.home', {'account': 'acme'})   # 'http://acme.example.com/'
```

> [!WARNING]
> In order to ensure your subdomain routes are reachable, you should register subdomain routes before registering root domain routes. This will prevent root domain routes from overwriting subdomain routes which have the same URI path.

<a name="route-group-prefixes"></a>
### Route Prefixes

The `prefix` method may be used to prefix each route in the group with a given URI. For example, you may want to prefix all route URIs within the group with `admin`:

```python
with Route.prefix('admin').group():

    @Route.get('/users')
    def users():
        # Matches the "/admin/users" URL
        return 'users'
```

Leading and trailing slashes are tidied for you, so `prefix('admin')`, `prefix('/admin')` and `prefix('/admin/')` are the same.

<a name="route-group-name-prefixes"></a>
### Route Name Prefixes

The `name` method may be used to prefix each route name in the group with a given string. For example, you may want to prefix the names of all of the routes in the group with `admin`. The given string is prefixed to the route name exactly as it is specified, so we will be sure to provide the trailing `.` character in the prefix:

```python
with Route.name('admin.').group():

    @Route.get('/users').name('users')
    def users():
        # Route assigned name "admin.users"...
        return 'users'
```

The attribute methods chain, so a group can set all three at once. This is the admin area of the demo application:

```python
from venom import Route, redirect

with Route.prefix('admin').name('admin.').group():

    @Route.get('/dashboard').name('dashboard')
    def dashboard():
        return redirect().route('posts.index').with_('status', 'Welcome to the admin area.')
```

The route answers `GET /admin/dashboard` and is named `admin.dashboard`.

<a name="nested-groups"></a>
### Nested Groups

Groups nest. An inner group adds its prefix after the outer one, its name prefix after the outer one, and its middleware after the outer group's middleware:

```python
with Route.prefix('admin').middleware('auth').name('admin.').group():
    Route.get('/dashboard', [AdminController, 'index']).name('dashboard')

    with Route.prefix('reports').group():
        Route.get('/{year}', [ReportController, 'show']).name('reports.show')
```

The second route answers `/admin/reports/{year}`, is named `admin.reports.show` and runs the `auth` middleware.

<a name="the-keyword-form"></a>
### The Keyword Form

You may also give all of a group's attributes as keyword arguments to `Route.group`. Middleware is a list in this form:

```python
with Route.group(prefix='account', name='account.', middleware=['auth']):
    Route.get('/billing', [BillingController, 'show']).name('billing')
```

The keyword form also accepts `domain`, `where` (a dict of constraints), `controller` and `withoutMiddleware`.

<a name="the-callback-form"></a>
### The Callback Form

When you prefer Laravel's shape, `group()` also accepts a function. The function is called at once, inside the group:

```python
def adminRoutes():
    Route.get('/users', [AdminUserController, 'index'])
    Route.get('/reports', [ReportController, 'index'])


Route.prefix('admin').middleware('auth').group(adminRoutes)

Route.prefix('status').group(lambda: Route.get('/ping', lambda: 'pong'))
```

> [!NOTE]
> In Laravel you can write `Route::middleware('auth')->get(...)` to give a single route middleware. In Venom the attribute methods only start a group; give a single route its middleware with `.middleware()` on the route itself, as shown below.

<a name="route-middleware"></a>
## Route Middleware

To assign [middleware](/docs/{{version}}/middleware) to a single route, chain the `middleware` method onto the route definition. You may name several middleware at once:

```python
Route.get('/profile', [ProfileController, 'show']).middleware('auth')

Route.get('/admin', [AdminController, 'index']).middleware('auth', 'verified')
```

Middleware may be named by alias, by group name, with parameters after a colon, or by passing the class itself:

```python
from app.Http.Middleware import AddResponseTime

Route.get('/posts/{post}/edit', [PostController, 'edit']).middleware('auth', 'can:update,post')

Route.get('/about', AboutController).middleware(AddResponseTime)
```

<a name="excluding-middleware"></a>
### Excluding Middleware

When assigning middleware to a group of routes, you may occasionally need to prevent the middleware from being applied to an individual route within the group. You may accomplish this using the `withoutMiddleware` method:

```python
with Route.middleware('auth').group():
    Route.get('/', [HomeController, 'index'])

    Route.get('/profile', [ProfileController, 'show']).withoutMiddleware('auth')
```

`withoutMiddleware` also removes middleware that a middleware group brought in. Every route in `routes/web.py` runs the `web` group, which includes CSRF protection; a webhook that a third party posts to can opt out:

```python
Route.post('/webhooks/stripe', [StripeWebhookController, 'handle']).withoutMiddleware('csrf')
```

You may also exclude a given set of middleware from an entire [group](#route-groups) of route definitions:

```python
with Route.middleware('auth', 'verified').group():
    Route.get('/dashboard', [DashboardController, 'index'])

    with Route.withoutMiddleware('verified').group():
        Route.get('/profile', [ProfileController, 'show'])
```

<a name="route-model-binding"></a>
## Route Model Binding

When injecting a model ID to a route or controller action, you will often query the database to retrieve the model that corresponds to that ID. Venom route model binding provides a convenient way to automatically inject the model instances directly into your routes. For example, instead of injecting a user's ID, you can inject the entire `User` model instance that matches the given ID.

<a name="implicit-binding"></a>
### Implicit Binding

Venom automatically resolves models defined in routes or controller actions whose type-hinted argument names match a route segment name. For example:

```python
from venom import Route
from app.Models import User


@Route.get('/users/{user}')
def showUser(user: User):
    return {'email': user.email}
```

Since the `user` argument is type-hinted as the `User` model and the argument name matches the `{user}` URI segment, Venom will automatically inject the model instance that has an ID matching the corresponding value from the request URI. If a matching model instance is not found in the database, a 404 HTTP response will automatically be generated.

Implicit binding is also possible when using controller actions. Again, note the `{user}` URI segment matches the `user` argument in the controller, which is type-hinted as `User`:

```python
from app.Http.Controllers import UserController

Route.get('/users/{user}', [UserController, 'show'])
```

```python
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import User


class UserController(Controller):
    @public
    def show(this, user: User):
        user.load('country', 'posts')
        return view('users.show', {'user': user})
```

```python async
from venom import public, view
from app.Http.Controllers.Controller import Controller
from app.Models import User


class UserController(Controller):
    @public
    async def show(this, user: User):
        await user.load('country', 'posts')
        return view('users.show', {'user': user})
```

Resource routes bind the same way. `Route.resource('posts', PostController)` names its parameter `{post}`, so `def update(this, request: UpdatePostRequest, post: Post)` receives the `Post`.

> [!NOTE]
> Binding needs a type hint, and a lambda cannot carry one. Use a decorated function or a controller action when you want a model.

When nothing is found, an API client that sends `Accept: application/json`, or calls a route in `routes/api.py`, receives `{"message": "Not Found"}` with a 404 status. With `APP_DEBUG` on, the message names the model and the value, for example `No query results for model [User] 42`.

<a name="implicit-soft-deleted-models"></a>
#### Soft Deleted Models

Typically, implicit model binding will not retrieve models that have been soft deleted. However, you may instruct the implicit binding to retrieve these models by chaining the `withTrashed` method onto your route's definition:

```python
@Route.get('/users/{user}').withTrashed()
def showUser(user: User):
    return {'email': user.email}
```

`withTrashed()` may also be called on a [route group](#route-groups), so every route inside it finds soft deleted models.

<a name="customizing-the-key"></a>
### Customizing the Key

Sometimes you may wish to resolve models using a column other than `id`. With VenomORM, override the model's `getRouteKeyName` class method:

```python
from venomorm import Model


class Post(Model):
    @classmethod
    def getRouteKeyName(cls):
        return 'slug'
```

Now `/posts/{post}` looks the post up by its `slug`, and `route('posts.show', post)` fills the URL with the slug too, since a model's route key is read through the same method.

Sometimes you only want a different column on one route. You may specify the column in the route parameter definition:

```python
@Route.get('/posts/{post:slug}').name('posts.show')
def showPost(post: Post):
    return {'title': post.title}
```

Venom passes the column to the model's `resolveRouteBinding(value, field)`, and when you hand `route()` a model it fills the parameter from that column: `route('posts.show', post)` gives `/posts/my-first-post`.

> [!NOTE]
> The word after the colon is read as a [parameter type](#parameter-types) when it is one of `str`, `int`, `float`, `uuid` or `path`. Any other word is a binding column. To bind by a column named after one of the types, override `getRouteKeyName` instead.

<a name="implicit-model-binding-scoping"></a>
### Custom Keys and Scoping

When implicitly binding multiple models in a single route definition, you may wish to scope the second model such that it must be a child of the previous model. For example, consider this route definition that retrieves a blog post by slug for a specific user:

```python
@Route.get('/users/{user}/posts/{post:slug}')
def showPost(user: User, post: Post):
    return post
```

When using a custom keyed implicit binding as a nested route parameter, Venom automatically scopes the query to retrieve the nested model by its parent, using conventions to guess the name of the relationship on the parent. In this case, it is assumed that the `User` model has a relationship named `posts` (the plural form of the route parameter name) which can be used to retrieve the `Post` model. A post that belongs to another user answers 404.

If you wish, you may instruct Venom to scope "child" bindings even when a custom key is not provided. To do so, you may invoke the `scopeBindings` method when defining your route:

```python
@Route.get('/users/{user}/posts/{post}').scopeBindings()
def showPost(user: User, post: Post):
    return post
```

Or, you may instruct an entire group of route definitions to use scoped bindings:

```python
with Route.scopeBindings().group():
    Route.get('/users/{user}/posts/{post}', [UserPostController, 'show'])
```

Similarly, you may explicitly instruct Venom to not scope bindings by invoking the `withoutScopedBindings` method:

```python
Route.get('/users/{user}/posts/{post:slug}', [UserPostController, 'show']).withoutScopedBindings()
```

> [!NOTE]
> When the parent has no relationship of that name, the request fails with an error that names the missing method. Add the relationship, or call `withoutScopedBindings()`. A parent class may also take over the lookup by defining `resolveChildRouteBinding`, described [below](#customizing-the-resolution-logic).

<a name="customizing-missing-model-behavior"></a>
### Customizing Missing Model Behavior

Typically, a 404 HTTP response will be generated if an implicitly bound model is not found. However, you may customize this behavior by calling the `missing` method when defining your route. The `missing` method accepts a function that will be invoked if an implicitly bound model cannot be found:

```python
from venom import Route, redirect


@Route.get('/locations/{location:slug}').name('locations.view').missing(
    lambda request: redirect().route('locations.index'))
def showLocation(location: Location):
    return location
```

The function receives the request, and may take the not found exception as a second argument. Whatever it returns becomes the response. Route groups accept `missing` too.

> [!NOTE]
> The [route cache](#route-caching) cannot store a route with a `missing` callback, since the callback is a closure.

<a name="binding-any-class"></a>
### Binding Any Class

Route model binding is not tied to VenomORM. Venom binds any type-hinted class that has a `resolveRouteBinding(value, field=None)` class method, Laravel's own name for it. Return the object, or `None` for a 404:

```python
class Country:
    def __init__(this, code, name):
        this.code = code
        this.name = name

    @classmethod
    def resolveRouteBinding(cls, value, field=None):
        known = {'ng': 'Nigeria', 'gh': 'Ghana'}
        return cls(value, known[value]) if value in known else None


@Route.get('/countries/{country}')
def showCountry(country: Country):
    return {'code': country.code, 'name': country.name}
```

This is also how a model from another ORM takes part in binding; see the [database contracts](/docs/{{version}}/database#using-another-orm).

<a name="explicit-binding"></a>
### Explicit Binding

You are not required to use type hints to bind models. You may also explicitly define how route parameters correspond to models. To register an explicit binding, use the router's `model` method to specify the class for a given parameter. You should define your explicit model bindings at the beginning of the `boot` method of your `AppServiceProvider` class:

```python
from venom import Route, ServiceProvider, public
from app.Models import User


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Route.model('user', User)
```

Next, define a route that contains a `{user}` parameter:

```python
Route.get('/users/{user}', lambda user: {'email': user.email})
```

Since we have bound all `{user}` parameters to the `User` model, an instance of that class will be injected into the route, even into a lambda. So, for example, a request to `users/1` will inject the `User` instance from the database which has an ID of `1`. If a matching model instance is not found in the database, a 404 HTTP response will be automatically generated.

`Route.model` takes an optional third argument: a function that receives the request and returns the response to use when the model is not found:

```python
Route.model('user', User, lambda request: redirect('/users'))
```

<a name="customizing-the-resolution-logic"></a>
### Customizing the Resolution Logic

If you wish to define your own model binding resolution logic, you may use the `Route.bind` method. The function you pass to the `bind` method will receive the value of the URI segment and should return the instance of the class that should be injected into the route. Returning `None` answers 404:

```python
from venom import Route, ServiceProvider, public
from app.Models import User


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Route.bind('user', lambda value: User.where('name', value).first())
```

Alternatively, you may override the `resolveRouteBinding` class method on your model, as shown in [binding any class](#binding-any-class). If a route is utilizing [implicit binding scoping](#implicit-model-binding-scoping), the parent model's `resolveChildRouteBinding` method will be used to resolve the child binding instead of its relationship:

```python
class User(Model):
    def resolveChildRouteBinding(this, childType, value, field):
        # childType is the route parameter name, such as 'post'
        return this.posts().where(field or 'id', value).first()
```

> [!NOTE]
> Bindings registered in a provider's `boot` method keep working with the [route cache](#route-caching). Bindings registered in a routes file do not, since an application with cached routes does not run its routes files.

<a name="resource-routes"></a>
## Resource Routes

Resource routing assigns the typical create, read, update, and delete ("CRUD") routes to a controller with a single line of code:

```python
from app.Http.Controllers import PhotoController

Route.resource('photos', PhotoController)
```

This single route declaration creates multiple routes to handle a variety of actions on the resource:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/photos` | index | photos.index |
| GET | `/photos/create` | create | photos.create |
| POST | `/photos` | store | photos.store |
| GET | `/photos/{photo}` | show | photos.show |
| GET | `/photos/{photo}/edit` | edit | photos.edit |
| PUT/PATCH | `/photos/{photo}` | update | photos.update |
| DELETE | `/photos/{photo}` | destroy | photos.destroy |

The parameter is the singular of the resource name: `photos` becomes `{photo}`, `categories` becomes `{category}`. You can generate a controller with all seven actions using `venom make:controller PhotoController --resource`; see [resource controllers](/docs/{{version}}/controllers#resource-controllers).

A resource accepts middleware for all of its routes:

```python
Route.resource('posts', PostController).middleware('response.time')
```

<a name="restful-partial-resource-routes"></a>
### Partial Resource Routes

When declaring a resource route, you may specify a subset of actions the controller should handle instead of the full set of default actions:

```python
Route.resource('photos', PhotoController).only(['index', 'show'])

Route.resource('photos', PhotoController).exclude(['create', 'store', 'update', 'destroy'])
```

> [!NOTE]
> `exclude` is Laravel's `except`. `except` is a reserved word in Python.

> [!WARNING]
> `only` and `exclude` register the routes again. Call them before `middleware` and `names` in the chain, or the routes they create will not have them: `Route.resource('photos', PhotoController).only(['index', 'show']).middleware('auth')`.

<a name="api-resource-routes"></a>
### API Resource Routes

When declaring resource routes that will be consumed by APIs, you will commonly want to exclude routes that present HTML templates such as `create` and `edit`. For convenience, you may use the `apiResource` method to automatically exclude these two routes:

```python
Route.apiResource('photos', PhotoController)
```

`apiResource` registers `index`, `store`, `show`, `update` and `destroy`. It accepts `only`, `exclude`, `names` and `middleware` like `resource`:

```python
Route.apiResource('posts', PostController).only(['store', 'update', 'destroy'])
```

Inside `routes/api.py` the group prefix and name prefix still apply. This is the demo application's API:

```python
from venom import Route
from app.Http.Controllers.Api import PostController

# GET /api/posts, POST /api/posts, GET|PUT|PATCH|DELETE /api/posts/{post}, named api.posts.*
with Route.name('api.').group():
    Route.apiResource('posts', PostController)
```

To quickly generate an API resource controller that does not include the `create` or `edit` methods, use the `--api` switch when executing the `make:controller` command:

```shell
venom make:controller PhotoController --api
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

The routes are named `photos.comments.index`, `photos.comments.show` and so on, and the actions receive both parameters:

```python
class PhotoCommentController(Controller):
    @public
    def show(this, photo, comment):
        return {'photo': photo, 'comment': comment}
```

<a name="restful-shallow-nesting"></a>
#### Shallow Nesting

Often, it is not entirely necessary to have both the parent and the child IDs within a URI since the child ID is already a unique identifier. You may use "shallow nesting" by calling `shallow`:

```python
Route.resource('photos.comments', CommentController).shallow()
```

This route definition will define the following routes:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/photos/{photo}/comments` | index | photos.comments.index |
| GET | `/photos/{photo}/comments/create` | create | photos.comments.create |
| POST | `/photos/{photo}/comments` | store | photos.comments.store |
| GET | `/comments/{comment}` | show | photos.comments.show |
| GET | `/comments/{comment}/edit` | edit | photos.comments.edit |
| PUT/PATCH | `/comments/{comment}` | update | photos.comments.update |
| DELETE | `/comments/{comment}` | destroy | photos.comments.destroy |

<a name="restful-scoping-resource-routes"></a>
#### Scoping Resource Routes

Venom's [scoped implicit model binding](#implicit-model-binding-scoping) can automatically scope nested bindings such that the resolved child model is confirmed to belong to the parent model. By using the `scoped` method when defining your nested resource, you may enable automatic scoping as well as instruct Venom which field the child resource should be retrieved by:

```python
Route.resource('photos.comments', PhotoCommentController).scoped({
    'comment': 'slug',
})
```

This route will register a scoped nested resource that may be accessed with URIs like the following:

```
/photos/{photo}/comments/{comment:slug}
```

Call `scoped()` with no arguments to scope the child without changing its column.

<a name="restful-naming-resource-routes"></a>
### Naming Resource Routes

By default, all resource controller actions have a route name; however, you can override these names by passing a `names` dict with your desired route names:

```python
Route.resource('photos', PhotoController).names({
    'create': 'photos.build',
})
```

You may register many resource controllers at once by passing a dict to the `resources` method, or to `apiResources` for API resources:

```python
Route.resources({
    'photos': PhotoController,
    'posts': PostController,
})
```

<a name="restful-constraints-and-missing-models"></a>
### Constraints and Missing Models

A resource accepts the same `where`, `missing` and `withTrashed` methods as a single route, and applies them to each of its routes:

```python
Route.resource('photos', PhotoController).where('photo', '[0-9]+').missing(
    lambda request: redirect().route('photos.index'))
```

`withTrashed()` lets every action bind soft deleted models. To allow them for some actions only, pass the action names:

```python
Route.resource('photos', PhotoController).withTrashed(['show'])
```

<a name="singleton-resources"></a>
### Singleton Resources

Sometimes, your application will have resources that may only have a single instance. For example, a user's "profile" can be edited or updated, but a user may not have more than one "profile". Likewise, an image may have a single "thumbnail". These resources are called "singleton resources", meaning one and only one instance of the resource may exist. In these scenarios, you may register a "singleton" resource controller:

```python
from app.Http.Controllers import ProfileController

Route.singleton('profile', ProfileController)
```

The singleton resource definition above will register the following routes. As you can see, "creation" routes are not registered for singleton resources, and the registered routes do not accept an identifier since only one instance of the resource may exist:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/profile` | show | profile.show |
| GET | `/profile/edit` | edit | profile.edit |
| PUT/PATCH | `/profile` | update | profile.update |

Singleton resources may also be nested within a standard resource:

```python
Route.singleton('photos.thumbnail', ThumbnailController)
```

In this example, the `photos` resource would receive all of the standard resource routes; however, the `thumbnail` resource would be a singleton resource with the following routes:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/photos/{photo}/thumbnail` | show | photos.thumbnail.show |
| GET | `/photos/{photo}/thumbnail/edit` | edit | photos.thumbnail.edit |
| PUT/PATCH | `/photos/{photo}/thumbnail` | update | photos.thumbnail.update |

<a name="creatable-singleton-resources"></a>
#### Creatable Singleton Resources

Occasionally, you may want to define creation and storage routes for a singleton resource. To accomplish this, you may invoke the `creatable` method when registering the singleton resource route:

```python
Route.singleton('photos.thumbnail', ThumbnailController).creatable()
```

In this example, the following routes will be registered. As you can see, a `DELETE` route will also be registered for creatable singleton resources:

| Verb | URI | Action | Route Name |
|---|---|---|---|
| GET | `/photos/{photo}/thumbnail/create` | create | photos.thumbnail.create |
| POST | `/photos/{photo}/thumbnail` | store | photos.thumbnail.store |
| GET | `/photos/{photo}/thumbnail` | show | photos.thumbnail.show |
| GET | `/photos/{photo}/thumbnail/edit` | edit | photos.thumbnail.edit |
| PUT/PATCH | `/photos/{photo}/thumbnail` | update | photos.thumbnail.update |
| DELETE | `/photos/{photo}/thumbnail` | destroy | photos.thumbnail.destroy |

If you would like Venom to register the `DELETE` route for a singleton resource but not register the creation or storage routes, you may utilize the `destroyable` method:

```python
Route.singleton('profile', ProfileController).destroyable()
```

<a name="api-singleton-resources"></a>
#### API Singleton Resources

The `apiSingleton` method may be used to register a singleton resource that will be manipulated via an API, thus rendering the `create` and `edit` routes unnecessary:

```python
Route.apiSingleton('profile', ProfileController)
```

API singleton resources may also be `creatable`, which will register `store` and `destroy` routes for the resource:

```python
Route.apiSingleton('photos.thumbnail', ThumbnailController).creatable()
```

Singletons accept `only`, `exclude`, `names`, `middleware`, `withoutMiddleware`, `where`, `missing` and `withTrashed`, like `resource`.

<a name="fallback-routes"></a>
## Fallback Routes

Using the `Route.fallback` method, you may define a route that will be executed when no other route matches the incoming request. Typically, unhandled requests will automatically render a "404" page. The fallback route runs the `web` middleware group, so the session is available inside it. `Route.fallback` works as a decorator too:

```python
from venom import Route, response


@Route.fallback
def notFound():
    return response().view('errors.missing', {}, 404)
```

Return a status with the content, or the fallback page answers `200`:

```python
Route.fallback(lambda: ('Nothing lives here.', 404))
```

The fallback route should always be the last route registered by your application.

Files in `public/` are served before the fallback is tried, but only when the file exists: a URL with no file and no route reaches the fallback.

> [!NOTE]
> Before Venom 0.0.11 the `public/` folder answered every URL it had no file for with a plain 404, so a project with a `public/` folder never reached its fallback route. Upgrade with `pip install -U venom-framework`.

<a name="rate-limiting"></a>
## Rate Limiting

Venom includes Laravel's `throttle` middleware, backed by your [cache](/docs/{{version}}/cache), to restrict the amount of traffic for a given route or group of routes.

<a name="quick-limits"></a>
### Quick Limits

The simplest form gives the number of attempts and the number of minutes after a colon. The route below allows 60 requests per minute for each user, or for each IP address when no one is logged in:

```python
with Route.middleware('throttle:60,1').group():
    Route.get('/user', [UserController, 'show'])
```

Once the limit is reached, the route answers `429 Too Many Requests` with a `Retry-After` header. Every response from a throttled route carries `X-RateLimit-Limit` and `X-RateLimit-Remaining` headers.

<a name="defining-rate-limiters"></a>
### Defining Rate Limiters

For anything richer, define a named rate limiter. Rate limiters are typically defined in the `boot` method of your application's `app/Providers/AppServiceProvider.py`:

```python
from venom import Limit, RateLimiter, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        RateLimiter.for_('api', lambda request: Limit.perMinute(60).by(
            request.user().id if request.user() else request.ip()))
```

> [!NOTE]
> Laravel's `RateLimiter::for` is `RateLimiter.for_` because `for` is a reserved word in Python.

The `Limit` class offers `perSecond(maxAttempts)`, `perMinute(maxAttempts)`, `perMinutes(decayMinutes, maxAttempts)`, `perHour(maxAttempts)` and `perDay(maxAttempts)`. Each of them takes an optional second argument that widens the window: `Limit.perMinute(5, 10)` allows five attempts every ten minutes.

`by` segments the limit, so each value gets its own counter. Without `by`, the limit is counted per user, or per IP address for guests.

If the incoming request should not be limited at all, return `Limit.none()`:

```python
RateLimiter.for_('uploads', lambda request: Limit.none() if request.user() and request.user().isAdmin()
                 else Limit.perMinute(100).by(request.ip()))
```

<a name="custom-rate-limit-responses"></a>
#### Custom Responses

When a limit is exceeded, Venom raises a 429. To answer with something else, give the limit a `response` callback. It receives the request and the rate limit headers:

```python
from venom import Limit, RateLimiter, response

RateLimiter.for_('global', lambda request: Limit.perMinute(1000).response(
    lambda request, headers: response('Custom response...', 429, headers)))
```

<a name="multiple-rate-limits"></a>
#### Multiple Rate Limits

A rate limiter may return a list of limits. Each one is checked in order:

```python
RateLimiter.for_('login', lambda request: [
    Limit.perMinute(500),
    Limit.perMinute(3).by(request.input('email')),
])
```

<a name="attaching-rate-limiters-to-routes"></a>
### Attaching Rate Limiters to Routes

Rate limiters are attached to routes or groups using the `throttle` middleware followed by the limiter's name:

```python
with Route.middleware('throttle:uploads').group():
    Route.post('/audio', [AudioController, 'store'])
    Route.post('/video', [VideoController, 'store'])
```

The `RateLimiter` class can also count attempts by hand, outside of a route. It is described in the [rate limiting documentation](/docs/{{version}}/rate-limiting).

<a name="form-method-spoofing"></a>
## Form Method Spoofing

HTML forms do not support `PUT`, `PATCH`, or `DELETE` actions. Laravel lets a form add a hidden `_method` field, and Venom's templates write that field for you with the `@method` Fang directive or the `method_field()` helper:

```fang
<form action="/example" method="POST">
    @method('PUT')
    @csrf
</form>
```

```python
from venom import method_field

method_field('PUT')   # '<input type="hidden" name="_method" value="PUT">'
```

A `POST` whose `_method` field says `PUT`, `PATCH` or `DELETE` is routed as that method, in
urlencoded and multipart forms alike, so the edit form above reaches a `Route.put` route.
`request.method` reports the spoofed method. API clients that cannot send the real verb can set
the `X-HTTP-Method-Override` header instead. Only `PUT`, `PATCH` and `DELETE` can be spoofed,
and only from a `POST`.

```python
Route.put('/example', [ExampleController, 'update'])     # reached by the form above
Route.delete('/example', [ExampleController, 'destroy'])  # reached by @method('DELETE')
```

> [!NOTE]
> Spoofing arrived in Venom 0.0.2. On 0.0.1 the form answers `405 Method Not Allowed`; upgrade with `pip install -U venom-framework`.

<a name="accessing-the-current-route"></a>
## Accessing the Current Route

The request knows the route that matched it. `request.route_()` returns the route definition, whose `routeName`, `uri`, `methods` and `middlewares` you can read, and `request.route()` returns the route's parameters:

```python
from venom import Route, ctx


@Route.get('/posts/{post}').name('posts.show')
def show(request: ctx.Request, post):
    current = request.route_()

    current.routeName        # 'posts.show'
    current.uri              # '/posts/{post}'
    request.route()          # {'post': '7'}
    request.route('post')    # '7'

    return 'ok'
```

> [!NOTE]
> Laravel's `$request->route()` returns the route itself. In Venom `request.route()` returns the parameters, Laravel's `$request->route('post')` shape, and the route object is `request.route_()`.

To check the URL rather than the route name, `request.is_()` matches the path against a pattern with `*` wildcards:

```python
if request.is_('admin/*'):
    ...
```

Code that is not an action reaches the same route through the current [context](/docs/{{version}}/container#injecting-the-context):

```python
from venom import context

route = context().get('route')
```

The `Route` class offers the same information from anywhere in the request, as Laravel's `Route` facade does:

```python
from venom import Route

route = Route.current()               # the route definition, or None outside a request
name = Route.currentRouteName()       # 'posts.show'
action = Route.currentRouteAction()   # 'app.Http.Controllers.PostController.PostController@show'
```

`currentRouteAction` returns `None` when the route's action is a function or a lambda rather than a controller. To check the current route's name against one or more patterns, use `currentRouteNamed`. The `*` character may be used as a wildcard:

```python
if Route.currentRouteNamed('admin.*', 'profile'):
    ...
```

<a name="cors"></a>
## Cross-Origin Resource Sharing (CORS)

Venom can automatically respond to CORS `OPTIONS` HTTP requests with values that you configure. The `OPTIONS` requests are handled by the `HandleCors` middleware, which runs in front of the router for every request, so a preflight is answered even when the route itself only accepts `GET` or `POST`.

Out of the box, `HandleCors` answers requests whose path matches `api/*` or `sanctum/csrf-cookie`, and allows any origin, method and header. To change that, create a `config/cors.py` file. Every key is optional; the values below are the defaults:

```python
config = {
    'paths': ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods': ['*'],
    'allowed_origins': ['*'],
    'allowed_origins_patterns': [],
    'allowed_headers': ['*'],
    'exposed_headers': [],
    'max_age': 0,
    'supports_credentials': False,
}
```

| Key | Meaning |
|---|---|
| `paths` | Request paths that get CORS headers, with `*` wildcards. Other paths are left alone. |
| `allowed_methods` | Methods a preflight may ask for. `*` echoes back the requested method. |
| `allowed_origins` | Origins that may call the application. `*` allows any origin. |
| `allowed_origins_patterns` | Regular expressions an origin may fully match instead, such as `r'https://.*\.example\.com'`. |
| `allowed_headers` | Request headers a preflight may ask for. `*` echoes back the requested headers. |
| `exposed_headers` | Response headers the browser lets the calling script read (`Access-Control-Expose-Headers`). |
| `max_age` | Seconds a browser may cache the preflight answer (`Access-Control-Max-Age`). |
| `supports_credentials` | Send `Access-Control-Allow-Credentials: true`, so the browser includes cookies. |

A request from an origin that is not allowed is still handled, but its response carries no `Access-Control-Allow-Origin` header, so the browser refuses to hand it to the calling script. When `supports_credentials` is on, an allowed origin is echoed back rather than answered with `*`, as browsers require.

> [!NOTE]
> The configuration is read once, when the application is built. Restart the server after changing `config/cors.py`.

<a name="route-caching"></a>
## Route Caching

When deploying your application to production, you should take advantage of Venom's route cache. Using the route cache will decrease the amount of time it takes to register all of your application's routes, since the routes files are not run at all. To generate a route cache, execute the `route:cache` command:

```shell
venom route:cache
```

After running this command, your cached routes file will be loaded on every boot. Remember, if you add any new routes you will need to generate a fresh route cache. Because of this, you should only run the `route:cache` command during your project's deployment.

You may use the `route:clear` command to clear the route cache:

```shell
venom route:clear
```

The cache is written to `bootstrap/cache/routes.json`. Only routes whose actions can be named can be stored: controller actions, single-action controllers, [redirect routes](#redirect-routes) and [view routes](#view-routes). A lambda or a decorated function cannot be written to a file, so `route:cache` stops with an error naming the route:

```
Unable to prepare route [GET|HEAD] /inline for serialization. Uses Closure.
```

The [deployment documentation](/docs/{{version}}/deployment#optimization) lists the other caches and the `optimize` command that builds them all.
