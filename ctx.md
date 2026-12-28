# ctx

- [Introduction](#introduction)
    - [ctx and Facades](#ctx-and-facades)
- [Using ctx](#using-ctx)
    - [Three Ways In](#three-ways-in)
    - [Naming Rules](#naming-rules)
    - [Editor Support](#editor-support)
- [The Context Object](#the-context-object)
    - [What the Framework Puts in the Context](#what-the-framework-puts-in-the-context)
- [Available Types](#available-types)
    - [ctx.Request](#ctx-request)
    - [ctx.Context](#ctx-context)
    - [ctx.Auth](#ctx-auth)
    - [ctx.Gate](#ctx-gate)
    - [ctx.Session](#ctx-session)
    - [ctx.Cookies](#ctx-cookies)
    - [ctx.Redirect](#ctx-redirect)
    - [ctx.Response](#ctx-response)
    - [ctx.Config](#ctx-config)
    - [ctx.Params](#ctx-params)
    - [ctx.Files](#ctx-files)
    - [ctx.View](#ctx-view)
    - [ctx.Validator](#ctx-validator)
    - [ctx.Url](#ctx-url)
    - [The Facade Types](#the-facade-types)
- [The context Helper](#the-context-helper)
    - [Outside a Request](#outside-a-request)
- [Sharing Values Between Middleware and Actions](#sharing-values-between-middleware-and-actions)
- [Facades and Helpers](#facades-and-helpers)
    - [Facade Reference](#facade-reference)
    - [Helper Reference](#helper-reference)

<a name="introduction"></a>
## Introduction

`ctx` is the framework behind one word. It is a namespace that lists every piece of Venom a
controller action can ask for by type hint:

```python
from venom import Controller, ctx
from app.Models import Post


class PostController(Controller):
    def update(this, request: ctx.Request, gate: ctx.Gate, post: Post):
        gate.authorize('update', post)
        post.update(request.validate({'title': 'sometimes|string|max:255'}))
        return post
```

Because every injectable type lives in one place, one import line covers them all, and autocomplete
on `ctx.` is a tour of the framework: type `ctx.` in your editor and you see everything an action can
receive.

<a name="ctx-and-facades"></a>
### ctx and Facades

> [!NOTE]
> Laravel gives you the framework in three ways: facades (`Auth::user()`), helpers (`auth()->user()`)
> and type-hinted injection (`Request $request`). Venom keeps all three, and `ctx` is its form of the
> third. Where a Laravel action would type-hint `Illuminate\Http\Request`, a Venom action type-hints
> `ctx.Request`; where Laravel resolves a contract from the container, Venom resolves a `ctx` type
> from the current request's `Context`. The facades are still there under Laravel's names, imported
> from `venom` (`from venom import Auth, Cache, Log`), and so are the helpers (`auth()`,
> `session()`, `redirect()`). Use whichever reads best: `auth: ctx.Auth` and `Auth.user()` reach the
> same user. See the [facade reference](#facade-reference).

<a name="using-ctx"></a>
## Using ctx

Import `ctx` from `venom` and use its names as type hints on an action's parameters. The parameter
name is yours to choose:

```python
from venom import Route, ctx


@Route.get('/search')
def search(request: ctx.Request):
    return {
        'searching_for': request.query('q', ''),
        'page': request.integer('page', 1),
    }
```

Generators write the import for you, so every generated controller already has it.

<a name="three-ways-in"></a>
### Three Ways In

An action can take the whole context, a slice of it, or a form request. All three work through the
same mechanism and can be mixed freely:

```python
def store(this, c: ctx.Context):              # the whole bag
    data = c.request.validate({'title': 'required'})

def store(this, request: ctx.Request):        # a slice, what tutorials teach
    data = request.validate({'title': 'required'})

def store(this, request: StorePostRequest):   # a form request, validated before entry
    data = request.validated()
```

A slice is the most common: ask for exactly what the action uses, and the signature documents it.

<a name="naming-rules"></a>
### Naming Rules

`ctx` is the namespace. The full object is `Context`, and its parameter is named `c` or `context`,
never `ctx`:

```python
def index(this, c: ctx.Context):       # yes
def index(this, context: ctx.Context): # yes
def index(this, ctx: ctx.Context):     # no: two things called ctx in one file
```

A parameter named `request` receives the request, and one named `c` or `context` receives the
context, even without a type hint. Writing the hint is still recommended, for autocomplete.

<a name="editor-support"></a>
### Editor Support

Editors and type checkers see each `ctx` name as the object it injects, so `auth: ctx.Auth`
autocompletes `auth.user()`, `auth.check()` and `auth.attempt(...)`, `db: ctx.Db` knows
`db.table(...)`, and a misspelled method is underlined before the code runs. At run time the names
are small marker classes the application resolves for the current request; they live in
`venom.ctx_markers` and you never need to import them.

The injected object is the auth itself, not a function, so call its methods directly:

```python
def show(this, post: Post, auth: ctx.Auth):
    if not auth.check() or auth.user().id != post.author_id:
        return redirect().route('posts.index')
```

<a name="the-context-object"></a>
## The Context Object

Every request gets one `Context`, created when the request arrives and closed when the response
leaves. It holds the request and a small store of named values:

| Member | What it does |
|---|---|
| `c.request` | The current `Request`, or `None` outside a request. |
| `c.get(key, default=None)` | A value shared for this request, or the default. |
| `c.set(key, value)` | Shares a value for the rest of the request. Returns the context, so calls chain. |
| `c.has(key)` | Whether a value was shared under that key. |

```python
def show(this, c: ctx.Context):
    if c.has('team'):
        return {'team': c.get('team').name, 'path': c.request.path}
    return {'team': None}
```

<a name="what-the-framework-puts-in-the-context"></a>
### What the Framework Puts in the Context

Venom itself shares a few values on every request:

| Key | Value | Set by |
|---|---|---|
| `route` | The matched route. `c.get('route').uri` is its URI, such as `/posts/{post}`. | the router |
| `cookies` | The request's cookie jar, also `ctx.Cookies`. | the router |
| `auth` | The request's authentication, also `ctx.Auth`. | the router |
| `session` | The session, also `ctx.Session`. Only in the `web` middleware group. | `StartSession` |
| `boundModels` | A dict of the records route model binding loaded, keyed by parameter name. | route model binding |

<a name="available-types"></a>
## Available Types

These types can be injected today:

| Type | Receives |
|---|---|
| `ctx.Request` | The current request. |
| `ctx.Context` | The whole request context. |
| `ctx.Auth` | The request's authentication: `user()`, `check()`, `attempt()`, `guard()`. |
| `ctx.Gate` | The authorization gate: `allows()`, `denies()`, `authorize()`. |
| `ctx.Session` | The session. Only in the `web` middleware group. |
| `ctx.Cookies` | The cookie jar: read cookies and queue new ones. |
| `ctx.Redirect` | A redirect builder: `to()`, `route()`, `back()`, `with_()`. |
| `ctx.Response` | A response builder: `make()`, `json()`, `view()`, `noContent()`. |
| `ctx.Config` | The configuration: `get()`, `has()`, `set()`, `all()`. |

<a name="ctx-request"></a>
### ctx.Request

The request the action is handling. Its body is already read, so every method is synchronous:

```python
def store(this, request: ctx.Request):
    request.input('title')                 # from the body or the query string
    request.input('title', 'Untitled')     # with a default
    request.query('page')                  # from the query string only
    request.integer('page', 1)             # as an int
    request.boolean('published')           # as a bool
    request.all()                          # every input
    request.only('title', 'body')          # some inputs
    request.exclude('password')            # every input but these
    request.has('title')                   # present?
    request.filled('title')                # present and not empty?
    request.file('avatar')                 # an uploaded file
    request.header('accept')               # a header
    request.bearerToken()                  # the token from Authorization: Bearer ...
    request.cookie('theme')                # a cookie
    request.ip()                           # the client's address
    request.url()                          # the URL without the query string
    request.fullUrl()                      # the URL with it
    request.isMethod('post')               # the HTTP method
    request.expectsJson()                  # does the client want JSON?
    request.route('post')                  # a route parameter
    request.user()                         # the logged-in user
```

`request.validate(rules)` validates the input and returns the validated data, or stops the request
with the errors:

```python
data = request.validate({
    'title': 'required|string|max:255',
    'body': 'required|string',
})
```

See [requests](/docs/{{version}}/requests) for every method.

<a name="ctx-context"></a>
### ctx.Context

The whole context, described [above](#the-context-object). Ask for it when an action needs a value a
middleware shared, or when you prefer one parameter to several:

```python
def index(this, c: ctx.Context):
    return {'user': c.request.user(), 'team': c.get('team')}
```

<a name="ctx-auth"></a>
### ctx.Auth

The request's authentication. Calls go to the default guard; `guard(name)` picks another:

```python
from venom import Controller, ctx, redirect


class LoginController(Controller):
    def store(this, request: ctx.Request, auth: ctx.Auth):
        credentials = request.validate({'email': 'required|email', 'password': 'required'})
        if auth.attempt(credentials, remember=request.boolean('remember')):
            return redirect().intended('/dashboard')
        return redirect().back().withErrors({'email': 'These credentials do not match our records.'})

    def destroy(this, auth: ctx.Auth):
        auth.logout()
        return redirect('/')
```

The usual methods are `user()`, `check()`, `guest()`, `id()`, `attempt(credentials, remember=False)`,
`validate(credentials)`, `login(user, remember=False)` and `logout()`. For an API guard:

```python
def me(this, auth: ctx.Auth):
    return auth.guard('api').user()
```

See [authentication](/docs/{{version}}/authentication).

<a name="ctx-gate"></a>
### ctx.Gate

The application's gate, whose user is the request's logged-in user:

```python
def update(this, request: ctx.Request, gate: ctx.Gate, post: Post):
    gate.authorize('update', post)       # 403 unless the policy allows it
    ...

def show(this, gate: ctx.Gate, post: Post):
    return {'post': post.toArray(), 'canEdit': gate.allows('update', post)}
```

The gate also has `denies`, `check`, `any`, `none`, `inspect` and `forUser(user)`. See
[authorization](/docs/{{version}}/authorization).

<a name="ctx-session"></a>
### ctx.Session

The visitor's session. It exists in routes that run the `web` middleware group, which every route in
`routes/web.py` does:

```python
def store(this, request: ctx.Request, session: ctx.Session):
    session.put('cart', request.input('items'))
    session.flash('status', 'Added to your cart.')
    return redirect().back()

def show(this, session: ctx.Session):
    return {'cart': session.get('cart', []), 'status': session.get('status')}
```

Other methods include `has`, `all`, `pull`, `forget`, `push`, `increment`, `regenerate` and `token`.

> [!WARNING]
> Routes in `routes/api.py` have no session. Asking for `ctx.Session` there stops the request with an
> error that says sessions run in the `web` group.

See [session](/docs/{{version}}/session).

<a name="ctx-cookies"></a>
### ctx.Cookies

The request's cookie jar. Read the cookies that came with the request, and queue cookies to send back
with the response, whatever the action returns:

```python
def update(this, request: ctx.Request, cookies: ctx.Cookies):
    previous = cookies.get('theme', 'light')
    theme = request.input('theme', 'light')
    cookies.queue('theme', theme, 60 * 24 * 365)   # minutes
    return {'theme': theme, 'previous': previous}

def reset(this, cookies: ctx.Cookies):
    cookies.forget('theme')
    return {'reset': True}
```

`get` returns a cookie queued during this request first, then the one the browser sent. The jar also
has `has`, `make`, `forever`, `unqueue` and `hasQueued`.

<a name="ctx-redirect"></a>
### ctx.Redirect

A redirect builder, the same object `redirect()` returns. Return it from the action:

```python
def store(this, request: ctx.Request, redirect: ctx.Redirect):
    post = Post.create(request.validate({'title': 'required'}))
    return redirect.route('posts.show', post).with_('status', 'Post created.')
```

| Method | Redirects to |
|---|---|
| `to(url)` | a URL |
| `route(name, params)` | a named route; `params` may be a dict or a model |
| `back()` | the previous page |
| `intended(default)` | the page the visitor wanted before logging in |
| `home()` | `/home` |

`with_(key, value)` flashes data for the next request, `withInput()` flashes the input and
`withErrors(errors)` flashes validation errors. `withCookie(name, value, minutes)` adds a cookie.

<a name="ctx-response"></a>
### ctx.Response

A response builder, the same object `response()` returns with no arguments:

```python
def download(this, response: ctx.Response):
    return response.json({'ok': True}, 201)

def destroy(this, post: Post, response: ctx.Response):
    post.delete()
    return response.noContent()

def about(this, response: ctx.Response):
    return response.view('about', {'team': 'Venom'}, 200)
```

It has `make(content, status, headers)`, `json(data, status, headers)`, `noContent(status)`,
`redirectTo(url, status)` and `view(name, data, status)`. See
[responses](/docs/{{version}}/responses).

<a name="ctx-config"></a>
### ctx.Config

The application's configuration, with `get(key, default)`, `has(key)`, `set(key, value)` and `all()`:

```python
def show(this, config: ctx.Config):
    return {'name': config.get('app.name'), 'debug': config.get('app.debug')}
```

See [configuration](/docs/{{version}}/configuration#injecting-the-configuration).

<a name="ctx-params"></a>
### ctx.Params

The route's parameters, by name. A parameter can be received on its own (`def show(this, post)`),
but `ctx.Params` hands over all of them at once, which suits an action shared by several routes:

```python
from venom import Route, ctx

Route.get('/teams/{team}/posts/{post}', [PostController, 'show'])


class PostController(Controller):
    def show(this, params: ctx.Params):
        params.get('team')            # '7'
        params['post']                # '42'
        params.integer('post')        # 42
        params.get('page', 1)         # 1, the route has no {page}
        params.has('team')            # True
        params.all()                  # {'team': '7', 'post': '42'}
```

Values are the strings from the URL; `integer(key, default)` converts one. `ctx.Params` also works
with `in`, `len()` and iteration, like a dict.

<a name="ctx-files"></a>
### ctx.Files

The request's uploaded files:

```python
def update(this, files: ctx.Files):
    if files.has('avatar'):
        path = files.get('avatar').store('avatars', 'public')

    files.all()   # {'avatar': UploadedFile, ...}
```

`get(key)` returns an `UploadedFile`, or `None` when nothing was sent under that name;
`files['avatar']` raises a `KeyError` instead. They are the same objects as `request.file('avatar')`
and `request.allFiles()`. See [file uploads](/docs/{{version}}/requests#files).

<a name="ctx-view"></a>
### ctx.View

The view factory, Laravel's `View` facade:

```python
def show(this, views: ctx.View, post: Post):
    if views.exists(f'posts.layouts.{post.layout}'):
        return views.make(f'posts.layouts.{post.layout}', {'post': post})

    return views.first(['posts.custom', 'posts.show'], {'post': post})
```

| Method | What it does |
|---|---|
| `make(name, data)` | The view, the same as `view(name, data)` |
| `first(names, data)` | The first view in the list that exists; a `LookupError` when none do |
| `exists(name)` | Whether `resources/views/<name>.fang.html` is there |
| `share(key, value)` | Data every view receives from now on; a dict shares several keys |

See [views](/docs/{{version}}/views).

<a name="ctx-validator"></a>
### ctx.Validator

The validator factory, Laravel's `Validator` facade. `make` returns a validator you run yourself,
and `validate` raises when the data fails, which answers `422` with the errors for JSON and
redirects back with them for a form:

```python
def store(this, request: ctx.Request, validators: ctx.Validator):
    checker = validators.make(request.all(), {
        'title': 'required|max:255',
        'body': 'required',
    })

    if checker.fails():
        return redirect('/posts/create').withErrors(checker.errors()).withInput()

    # ...

def update(this, request: ctx.Request, validators: ctx.Validator):
    data = validators.validate(request.all(), {'title': 'required|max:255'})
```

Both take custom `messages` and `attributes` as the third and fourth arguments. Most actions are
shorter with `request.validate(...)`; `ctx.Validator` is for validating data that did not come from
the request. See [manually creating validators](/docs/{{version}}/validation#manually-creating-validators).

<a name="ctx-url"></a>
### ctx.Url

The URL generator, what Laravel's `url()` returns with no arguments:

```python
def show(this, urls: ctx.Url):
    urls.to('/posts')                       # 'https://example.com/posts'
    urls.route('posts.show', {'post': 1})   # 'https://example.com/posts/1'
    urls.asset('css/app.css')               # 'https://example.com/css/app.css'
    urls.current()                          # the current URL, without the query string
    urls.full()                             # the current URL, with the query string
    urls.previous('/')                      # the last page this visitor saw, or the fallback
    urls.root()                             # 'https://example.com', as the visitor reached it
```

`to`, `route` and `asset` are built from `APP_URL` (and `ASSET_URL` for assets). `current`, `full`
and `root` are built from the request, so behind a proxy they give the address the visitor typed.
`previous` reads the URL the session remembered on `web` routes, then the `Referer` header, then
the fallback. See [URL generation](/docs/{{version}}/urls).

<a name="the-facade-types"></a>
### The Facade Types

The other types hand over a facade itself, so an action can declare what it uses in its signature
instead of in its imports:

| Type | Is the facade | Example |
|---|---|---|
| `ctx.Cache` | `Cache` | `cache.remember('stats', 60, compute)` |
| `ctx.Crypt` | `Crypt` | `crypt.encryptString(token)` |
| `ctx.Db` | `DB` | `db.select('select * from posts where id = ?', [1])` |
| `ctx.Events` | `Event` | `events.dispatch(OrderShipped(order))` |
| `ctx.Log` | `Log` | `log.info('Order shipped', {'id': order.id})` |
| `ctx.Mail` | `Mail` | `mail.to(user).send(OrderShippedMail(order))` |
| `ctx.Queue` | `Queue` | `queue.push(ProcessPodcast(podcast))` |
| `ctx.Storage` | `Storage` | `storage.disk('public').put('a.txt', 'hi')` |

```python
from venom import Controller, ctx
from app.Models import Post


class StatsController(Controller):
    def index(this, request: ctx.Request, cache: ctx.Cache, log: ctx.Log):
        log.info('Stats viewed', {'ip': request.ip()})
        return cache.remember('stats', 60, lambda: {'posts': Post.count()})
```

Because the injected object is the facade, the [fakes](/docs/{{version}}/mocking) apply to it too:
after `Mail.fake()` in a test, the `mail: ctx.Mail` an action receives is the faked one.

> [!NOTE]
> Every name in `ctx` can be injected since Venom 0.0.3. On 0.0.2 and earlier, `ctx.Cache`, `ctx.Db`,
> `ctx.Events`, `ctx.Files`, `ctx.Log`, `ctx.Mail`, `ctx.Params`, `ctx.Queue`, `ctx.Storage`,
> `ctx.Url`, `ctx.Validator` and `ctx.View` were reserved and could not be injected; upgrade with
> `pip install -U venom-framework`.

<a name="the-context-helper"></a>
## The context Helper

Code that is not a controller action does not receive anything by type hint, and it should not have
`ctx` threaded through every signature either. It calls `context()` instead, which returns the
current request's `Context`:

```python
from venom import context


def currentTeam():
    team = context().get('team')
    return team.name if team else 'personal'
```

`context()` works anywhere the request is being handled: in middleware, in a model method, in a helper
of your own, deep inside a call chain. It is backed by Python's `contextvars`, so each request sees its
own context, even when many requests run at once on different threads.

```python
from venom import context


class AuditLog:
    @classmethod
    def record(cls, action: str) -> None:
        request = context().request
        Log.info(action, {'path': request.path if request else None})
```

<a name="outside-a-request"></a>
### Outside a Request

In a console command, a queued job, the scheduler or `venom tinker` there is no request. `context()`
still returns a `Context`, so your code does not have to check for `None` first, but its `request` is
`None`:

```python
from venom import context

current = context()
if current.request is None:
    ...  # running from the console or a job
```

This is a documented fact, not an error. Values you `set` on it stay available for the rest of that
process's context.

<a name="sharing-values-between-middleware-and-actions"></a>
## Sharing Values Between Middleware and Actions

The context is how a middleware hands something to the action that follows. The middleware sets the
value; the action asks for `ctx.Context` and reads it:

```python
# app/Http/Middleware/ResolveTeam.py
from venom import Middleware, abort, context
from app.Models import Team


class ResolveTeam(Middleware):
    def handle(this, request, next):
        team = Team.where('slug', request.route('team')).first()
        if team is None:
            abort(404, 'There is no such team.')
        context().set('team', team)
        return next(request)
```

```python
# routes/web.py
with Route.middleware(ResolveTeam).prefix('teams/{team}').group():
    Route.get('/projects', [ProjectController, 'index'])
```

```python
# app/Http/Controllers/ProjectController.py
class ProjectController(Controller):
    def index(this, c: ctx.Context):
        team = c.get('team')
        return {'team': team.name, 'projects': team.projects.toArray()}
```

The value lives for this request only. The next request starts with a fresh context.

<a name="facades-and-helpers"></a>
## Facades and Helpers

<a name="facade-reference"></a>
### Facade Reference

Every Laravel facade you use in an action has a Venom counterpart. Many also have a `ctx` type:

| Laravel | Venom facade or helper | ctx type |
|---|---|---|
| `Request $request`, `request()` | `context().request` | `ctx.Request` |
| `Auth` | `from venom import Auth`, `auth()` | `ctx.Auth` |
| `Gate` | `from venom import Gate` | `ctx.Gate` |
| `Session`, `session()` | `session()` | `ctx.Session` |
| `Cookie`, `cookie()` | `cookie()` | `ctx.Cookies` |
| `Redirect`, `redirect()` | `redirect()`, `back()` | `ctx.Redirect` |
| `Response`, `response()` | `response()` | `ctx.Response` |
| `Config`, `config()` | `config()` | `ctx.Config` |
| `Cache`, `cache()` | `from venom import Cache`, `cache()` | `ctx.Cache` |
| `DB` | `from venom import DB` | `ctx.Db` |
| `Event`, `event()` | `from venom import Event`, `event()` | `ctx.Events` |
| `Log` | `from venom import Log` | `ctx.Log` |
| `Mail` | `from venom import Mail` | `ctx.Mail` |
| `Queue`, `dispatch()` | `from venom import Queue`, `dispatch()` | `ctx.Queue` |
| `Storage` | `from venom import Storage` | `ctx.Storage` |
| `URL`, `url()`, `route()` | `url()`, `route()` | `ctx.Url` |
| `Validator`, `validator()` | `from venom import Validator`, `validator()` | `ctx.Validator` |
| `View`, `view()` | `view()` | `ctx.View` |
| `Route` | `from venom import Route` | |
| `Hash` | `from venom import Hash` | |
| `Http` | `from venom import Http` | |
| `Lang`, `__()` | `from venom import Lang`, `__()` | |
| `Artisan` | `from venom import Artisan` | |
| `Schedule` | `from venom import Schedule` | |

The facade and the `ctx` type reach the same object for the current request, so these are the same:

```python
from venom import Auth, Controller, ctx


class AccountController(Controller):
    def show(this, auth: ctx.Auth):
        assert auth.user() == Auth.user()
        return auth.user()
```

<a name="helper-reference"></a>
### Helper Reference

The global helpers all read the current context, so they work in actions, middleware, views and your
own code during a request:

| Helper | Returns |
|---|---|
| `context()` | The current `Context`. |
| `auth()`, `auth('api')` | The request's authentication, or one guard. |
| `session()` | The session. `session('key')` reads a value, `session({'key': value})` writes. |
| `cookie()` | The cookie jar. `cookie('name')` reads a cookie, `cookie('name', 'value', minutes)` makes one. |
| `old('title')` | The input flashed by the previous request, for refilling a form. |
| `csrf_token()` | The session's CSRF token. |
| `redirect('/home')` | A redirect builder, optionally to a URL. |
| `back()` | A redirect to the previous page. |
| `response()` | A response builder, or `response(content, status)` for a response. |
| `view('posts.index', data)` | A rendered view. |
| `config('app.name')` | A configuration value. |
| `url('posts')` | An absolute URL, built from `APP_URL`. |
| `route('posts.show', post)` | The URL of a named route. |
| `abort(404)` | Stops the request with an HTTP error. `abortIf` and `abortUnless` take a condition first. |
| `throw(error)` | Raises the exception, so you never have to write `raise`. |

```python
from venom import abortUnless, auth, redirect, session


def publish(this, post: Post):
    abortUnless(auth().user().is_editor, 403)
    post.update({'published': True})
    session().flash('status', 'Published.')
    return redirect().route('posts.show', post)
```
