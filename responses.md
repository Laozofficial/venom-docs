# HTTP Responses

- [Creating Responses](#creating-responses)
    - [Strings and Dicts](#strings-and-dicts)
    - [Status Codes](#status-codes)
    - [Models and Collections](#models-and-collections)
    - [Response Objects](#response-objects)
    - [Attaching Headers to Responses](#attaching-headers-to-responses)
    - [Attaching Cookies to Responses](#attaching-cookies-to-responses)
    - [Cookies and Encryption](#cookie-encryption)
- [Redirects](#redirects)
    - [Redirecting to Named Routes](#redirecting-named-routes)
    - [Redirecting Back](#redirecting-back)
    - [Redirecting to the Intended URL](#redirecting-intended)
    - [Redirecting With Flashed Session Data](#redirecting-with-flashed-session-data)
- [Other Response Types](#other-response-types)
    - [View Responses](#view-responses)
    - [JSON Responses](#json-responses)
    - [Empty Responses](#empty-responses)
    - [File Downloads](#file-downloads)
    - [File Responses](#file-responses)
    - [Streamed Responses](#streamed-responses)
    - [Event Streams](#event-streams)

<a name="creating-responses"></a>
## Creating Responses

<a name="strings-and-dicts"></a>
### Strings and Dicts

All routes and controllers should return a response to be sent back to the user's browser. Venom provides several different ways to return responses. The most basic response is returning a string from a route or controller. The framework will automatically convert the string into a full HTTP response with a `text/html` content type:

```python
Route.get('/', lambda: 'Hello World')
```

In addition to returning strings from your routes and controllers, you may also return dicts and lists. The framework will automatically convert them into a JSON response:

```python
Route.get('/', lambda: {'ok': True, 'framework': 'Venom'})

Route.get('/numbers', lambda: [1, 2, 3])
```

Everything an action can return, and what it becomes:

| Return value | Response |
|---|---|
| a `str` (or any value not listed below) | an HTML page with status 200 |
| a `dict` or a `list` | JSON |
| `None` | an empty 200 response |
| `bytes` | the bytes as they are |
| a `(content, status)` tuple | the content's response with that status |
| a model, collection, paginator or [API resource](/docs/{{version}}/venomorm-resources) | JSON |
| a `view(...)` | the rendered view as HTML |
| `redirect(...)` | a redirect |
| a response object (`response(...)`, `response().json(...)`, ...) | that response |

<a name="status-codes"></a>
### Status Codes

Return a tuple of the content and a status code to choose the status:

```python
Route.post('/jobs', lambda: ('Queued', 202))

@Route.get('/teapot')
def teapot():
    return {'message': "I'm a teapot"}, 418
```

<a name="models-and-collections"></a>
### Models and Collections

You may also return VenomORM models and collections directly from your routes and controllers. When you do, Venom will automatically convert the models and collections to JSON responses:

```python
from app.Models import User


@Route.get('/user/{user}')
def showUser(user: User):
    return user
```

A model that has just been created answers `201 Created` instead of `200`:

```python
@Route.post('/users')
def storeUser(request: ctx.Request):
    return User.create(request.validate({'name': 'required', 'email': 'required|email'}))
```

<a name="response-objects"></a>
### Response Objects

Typically, you won't just be returning simple strings or dicts from your route actions. Instead, you will be returning full response objects or [views](/docs/{{version}}/views).

Returning a full response lets you customize the response's HTTP status code and headers. The `response` helper takes the content, the status and a dict of headers:

```python
from venom import Route, response

Route.get('/home', lambda: response('Hello World', 200, {'Content-Type': 'text/plain'}))
```

Given a dict or a list, `response` answers JSON:

```python
return response({'queued': True}, 202)
```

Called with no arguments, `response()` returns the response factory, whose methods are described [below](#other-response-types): `make`, `json`, `view`, `noContent` and `redirectTo`.

```python
return response().make('Hello World', 200, {'X-Header': 'Value'})
```

An action may also ask for the factory by type hint:

```python
@public
def index(this, response: ctx.Response):
    return response.json({'ok': True})
```

<a name="attaching-headers-to-responses"></a>
### Attaching Headers to Responses

Pass the headers when you build the response:

```python
return response(content, 200, {
    'Content-Type': 'text/plain',
    'X-Header-One': 'Header Value',
    'X-Header-Two': 'Header Value',
})
```

Or set them on the response object before returning it. Its `headers` behave like a dict:

```python
result = response().json({'ok': True})
result.headers['X-Request-Id'] = requestId
return result
```

A middleware that adds a header to every response does the same thing with the response `next(request)` returns; see [middleware and responses](/docs/{{version}}/middleware#middleware-and-responses).

> [!NOTE]
> Laravel's `->header()` and `->withHeaders()` chain on the response. In Venom you pass a headers dict or assign to `response.headers`.

<a name="attaching-cookies-to-responses"></a>
### Attaching Cookies to Responses

Venom attaches cookies through a cookie jar. You queue a cookie, and it is written onto whatever response the action returns. Ask for the jar with `ctx.Cookies`, or get it from the `cookie()` helper:

```python
from venom import Route, ctx


@Route.get('/theme/dark')
def darkTheme(cookies: ctx.Cookies):
    cookies.queue('theme', 'dark', 60 * 24 * 30)   # name, value, minutes
    return 'Dark mode on.'
```

```python
from venom import cookie

cookie().queue('theme', 'dark', 60)
```

Or use the `Cookie` class, Laravel's `Cookie` facade, which works on the current request's jar:

```python
from venom import Cookie

Cookie.queue('theme', 'dark', 60)

Cookie.queued('theme').value   # 'dark', not sent yet
Cookie.hasQueued('theme')      # True
```

`queue` accepts the cookie's options as keyword arguments: `path`, `domain`, `secure`, `httpOnly` and `sameSite`. Without them a cookie uses the path, domain and `secure` setting of `config/session.py`, is `HttpOnly`, and has `SameSite=lax`:

```python
cookies.queue('consent', 'yes', 60 * 24 * 365, httpOnly=False, sameSite='strict')
```

A cookie with no minutes lasts until the browser closes. For one that should last for years, make it with `forever` and queue the result:

```python
cookies.queue(cookies.forever('remember_locale', 'fr'))

Cookie.queue(Cookie.forever('remember_locale', 'fr'))
```

`Cookie.make(name, value, minutes)` makes a cookie without queueing it, like the jar's `make`.

A redirect queues a cookie with `withCookie`:

```python
return redirect('/dashboard').withCookie('welcomed', '1', 60)
```

<a name="expiring-cookies-early"></a>
#### Expiring Cookies Early

You may remove a cookie by expiring it via the `forget` method of the cookie jar:

```python
cookies.forget('theme')

Cookie.forget('theme')
```

`unqueue` drops a cookie that was queued earlier in the same request, and `hasQueued` tells you whether one is:

```python
if cookies.hasQueued('theme'):
    cookies.unqueue('theme')
```

<a name="cookie-instances"></a>
#### Cookie Instances

The `cookie` helper with a name and a value makes a cookie without queueing it. Queue it, or apply it to a response yourself:

```python
from venom import cookie, response

theme = cookie('theme', 'dark', 60)

page = response('Hello World')
theme.applyTo(page)
return page
```

`cookie('theme')` with only a name reads the cookie: the queued value if there is one, otherwise the request's.

<a name="cookie-encryption"></a>
### Cookies and Encryption

By default, thanks to the `EncryptCookies` middleware in the `web` group, all cookies generated by Venom are encrypted and signed so that they can't be modified or read by the client. This covers cookies you queue on the jar and cookies you set on a response object yourself. The value is encrypted with your [application key](/docs/{{version}}/encryption), and tied to the cookie's name, so one cookie's value cannot be replayed under another name. Incoming cookies are decrypted before your action sees them; one that does not decrypt reads as missing.

Two cookies are always left as they are: the session cookie, whose id is already signed with `APP_KEY`, and `XSRF-TOKEN`, which JavaScript must be able to read. When `APP_KEY` is not set, cookies are not encrypted at all.

If you would like to disable encryption for a subset of cookies generated by your application, you may use the `encryptCookies` method in your application's `bootstrap/app.py` file:

```python
from pathlib import Path

from venom import Application

app = Application.configure(Path(__file__).resolve().parent.parent).withMiddleware(
    lambda middleware: middleware.encryptCookies(exclude=['cookie_name'])
).create()
```

A subclass of `EncryptCookies` with an `exclude` list does the same:

```python
from venom import EncryptCookies


class EncryptCookiesExceptTheme(EncryptCookies):
    exclude = ['theme']
```

> [!NOTE]
> Routes in the `api` group do not run `EncryptCookies`, so cookies they set are plain text. Add the `encrypt.cookies` middleware to an API route that sets cookies a client should not read. Cookies written by Venom before 0.0.11 were plain text; after upgrading they read as missing once, and are encrypted the next time they are set.

<a name="redirects"></a>
## Redirects

Redirect responses send the browser to another URL. There are several ways to generate one. The simplest method is to use the global `redirect` helper:

```python
from venom import Route, redirect

Route.get('/dashboard', lambda: redirect('/home/dashboard'))
```

The second argument is the status code, `302` by default:

```python
return redirect('/new-home', 301)
```

`redirect()` with no URL returns a redirector, whose `to` method does the same thing:

```python
return redirect().to('/home/dashboard')
```

The redirector's methods chain, and the result is turned into a response when your action returns it. `getTargetUrl()` tells you where it will go.

<a name="redirecting-named-routes"></a>
### Redirecting to Named Routes

When you call the `redirect` helper with no parameters, a redirector is returned, allowing you to call any method on it. For example, to generate a redirect to a named route, you may use the `route` method:

```python
return redirect().route('login')
```

If your route has parameters, you may pass them as the second argument to the `route` method:

```python
# For a route with the following URI: /profile/{id}

return redirect().route('profile', {'id': 1})
```

<a name="populating-parameters-via-eloquent-models"></a>
#### Populating Parameters via Models

If you are redirecting to a route with an "ID" parameter that is being populated from a model, you may pass the model itself. The ID will be extracted automatically:

```python
# For a route with the following URI: /profile/{id}

return redirect().route('profile', user)
```

The model fills the route's first parameter with its route key (`getRouteKey()`, which is the `id` unless the model [names another column](/docs/{{version}}/routing#customizing-the-key)).

A status code is the third argument:

```python
return redirect().route('posts.index', None, 303)
```

<a name="redirecting-back"></a>
### Redirecting Back

Sometimes you may wish to redirect the user to their previous location, such as when a submitted form is invalid. You may do so by using the global `back` helper function:

```python
from venom import back


@Route.post('/user/profile')
def updateProfile(request: ctx.Request):
    # Validate the request...

    return back().withInput()
```

The previous location is the last full-page `GET` the session saw, then the `Referer` header, then `/`. You may pass your own fallback, and a status:

```python
return back('/dashboard')

return redirect().back('/dashboard', 303)
```

Since the previous URL is kept in the session, it is most reliable on `web` routes.

<a name="redirecting-intended"></a>
### Redirecting to the Intended URL

When the `auth` middleware sends a guest to the login page, it remembers the page they were trying to reach. After they log in, `intended` takes them there, or to the default you give:

```python
return redirect().intended('/dashboard')
```

`home()` redirects to `/home`:

```python
return redirect().home()
```

<a name="redirecting-with-flashed-session-data"></a>
### Redirecting With Flashed Session Data

Redirecting to a new URL and [flashing data to the session](/docs/{{version}}/session#flash-data) are usually done at the same time. Typically, this is done after successfully performing an action when you flash a success message to the session. For convenience, you may create a redirect and flash data to the session in a single, fluent method chain:

```python
@Route.post('/user/profile')
def updateProfile():
    # ...

    return redirect('/dashboard').with_('status', 'Profile updated!')
```

> [!NOTE]
> Laravel's `with()` is `with_()` in Venom, because `with` is a reserved word in Python.

`with_` also accepts a dict, to flash several values at once:

```python
return redirect().route('posts.show', post).with_({'status': 'Saved.', 'level': 'success'})
```

After the user is redirected, you may display the flashed message from the session. For example, using Fang syntax:

```fang
@if (session('status'))
    <div class="alert alert-success">
        {{ session('status') }}
    </div>
@endif
```

<a name="redirecting-with-input"></a>
#### Redirecting With Input

You may use the `withInput` method to flash the current request's input data to the session before redirecting the user to a new location. This is typically done if the user has encountered a validation error. Once the input has been flashed to the session, you may easily [retrieve it](/docs/{{version}}/requests#retrieving-old-input) during the next request to repopulate the form:

```python
return back().withInput()
```

Pass a dict to flash something other than the whole input:

```python
return back().withInput(request.exclude('password'))
```

<a name="redirecting-with-errors"></a>
#### Redirecting With Errors

`withErrors` flashes error messages, which templates read through `$errors` and `@error`. It accepts a dict of field names to messages, a string, a validator, or a validation exception:

```python
return back().withErrors({'email': 'These credentials do not match our records.'}).withInput()
```

Validation failures do this for you, so you only need `withErrors` for errors you discover yourself.

<a name="other-response-types"></a>
## Other Response Types

The `response` helper may be used to generate other types of response instances. When the `response` helper is called without arguments, an implementation of the response factory is returned. This factory provides several helpful methods for generating responses.

<a name="view-responses"></a>
### View Responses

Most of the time, returning `view()` is all you need. It renders the template and answers with HTML:

```python
from venom import Route, view

Route.get('/', lambda: view('welcome', {'name': 'Ada'}))
```

`view()` returns a view object, so you can add data with `with_` before returning it:

```python
return view('posts.index').with_('posts', posts)
```

If you need control over the response's status as well as returning a view, use the factory's `view` method. It takes the view name, the data and the status:

```python
return response().view('hello', {'name': 'Ada'}, 200)

return response().view('errors.missing', {}, 404)
```

A view object can also become a response with a status and headers of your choosing:

```python
return view('hello', {'name': 'Ada'}).toResponse(200, {'Cache-Control': 'no-store'})
```

<a name="json-responses"></a>
### JSON Responses

The `json` method takes the data, the status and a dict of headers. It understands models, collections, paginators, resources and dates, the same way a returned dict does:

```python
return response().json({
    'name': 'Abigail',
    'state': 'CA',
})

return response().json({'id': post.id}, 201, {'Location': route('posts.show', post)})
```

What your action returns is up to you, but the responses Venom writes for you depend on who is asking. A failed validation, an `abort()`, a guest stopped by the `auth` middleware or an unhandled exception answers JSON when the request asks for it, and always on a route in `routes/api.py`. A web route that the browser reaches gets an HTML page or a redirect instead:

```python
# routes/api.py
Route.get('/posts/{id}', lambda id: abort(403, 'Not yours.'))   # 403, {"message": "Not yours."}
```

See [API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

<a name="empty-responses"></a>
### Empty Responses

`noContent` answers `204 No Content`, the usual reply to a successful `DELETE`:

```python
@public
def destroy(this, post: Post):
    post.delete()
    return response().noContent()
```

<a name="redirect-responses"></a>
#### Redirect Responses

The factory can also redirect, given a URL and a status:

```python
return response().redirectTo('/login', 302)
```

<a name="file-downloads"></a>
### File Downloads

Files are sent through [file storage](/docs/{{version}}/filesystem). The `download` method returns a response that forces the user's browser to download the file at the given path. It accepts a filename as its second argument, which determines the filename seen by the user, and a dict of headers as its third:

```python
from venom import Storage

return Storage.download('invoices/2026-001.pdf')

return Storage.download('invoices/2026-001.pdf', 'invoice.pdf')

return Storage.disk('s3').download('reports/q4.csv', 'report.csv', {'Cache-Control': 'no-store'})
```

When the file does not exist, the download answers 404.

<a name="file-responses"></a>
### File Responses

The `response` method of a disk displays a file, such as an image or PDF, directly in the user's browser instead of initiating a download:

```python
return Storage.disk('public').response('avatars/ada.png')

return Storage.response('reports/q4.pdf', 'q4.pdf', {'Cache-Control': 'private'})
```

> [!NOTE]
> Laravel's `response()->download()` and `response()->file()` are not on Venom's response factory yet. Use a storage disk's `download` and `response` for files.

<a name="streamed-responses"></a>
### Streamed Responses

A streamed response is sent while it is produced, a chunk at a time, instead of when the action returns. Pass a generator to `response().stream(...)`, with optional `status`, `headers` and `mediaType` arguments (`text/html` by default):

```python
from venom import Route, response


def lines():
    for number in range(1, 4):
        yield f'line {number}
'


@Route.get('/lines')
def showLines():
    return response().stream(lines(), mediaType='text/plain')
```

A sync generator runs on a worker thread; an async generator runs on the event loop. An `async def` action that itself yields values is streamed without calling `stream`. See [Streaming Responses](/docs/{{version}}/async#streaming-responses).

<a name="event-streams"></a>
### Event Streams

`response().eventStream(...)` sends what a generator yields as server-sent events. Each item becomes an `update` event, with dicts and lists sent as JSON, and a last event with the data `</stream>` closes the stream. The `event` and `endStreamWith` arguments change both:

```python
import asyncio

from venom import Route, response


@Route.get('/progress')
async def progress():
    async def steps():
        for percent in (25, 50, 75, 100):
            yield {'percent': percent}
            await asyncio.sleep(1)

    return response().eventStream(steps(), event='progress')
```
