# HTTP Requests

- [Introduction](#introduction)
- [Interacting With the Request](#interacting-with-the-request)
    - [Accessing the Request](#accessing-the-request)
    - [Request Path, Host, and Method](#request-path-and-method)
    - [Request Headers](#request-headers)
    - [Request IP Address](#request-ip-address)
    - [Configuring Trusted Proxies](#configuring-trusted-proxies)
    - [Content Negotiation](#content-negotiation)
- [Input](#input)
    - [Retrieving Input](#retrieving-input)
    - [Input Presence](#input-presence)
    - [Old Input](#old-input)
    - [Cookies](#cookies)
- [Files](#files)
    - [Retrieving Uploaded Files](#retrieving-uploaded-files)
    - [Storing Uploaded Files](#storing-uploaded-files)
- [The Session and the User](#the-session-and-the-user)

<a name="introduction"></a>
## Introduction

Venom's `venom.Request` class provides an object-oriented way to interact with the current HTTP request being handled by your application as well as retrieve the input, cookies, and files that were submitted with the request.

The request's body has already been read by the time your action runs, so every method on the request is a plain, synchronous call. You never need `await` to read input.

<a name="interacting-with-the-request"></a>
## Interacting With the Request

<a name="accessing-the-request"></a>
### Accessing the Request

To obtain an instance of the current HTTP request via dependency injection, you should type-hint `ctx.Request` on your route action or controller method. The incoming request instance will automatically be injected by Venom:

```python
from venom import ctx, public, redirect
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    @public
    def store(this, request: ctx.Request):
        name = request.input('name')

        # Store the user...

        return redirect('/users')
```

As mentioned, you may also type-hint `ctx.Request` on a route function. Venom will automatically inject the incoming request into the function when it is executed:

```python
from venom import Route, ctx


@Route.get('/')
def home(request: ctx.Request):
    # ...
    return 'home'
```

A parameter called `request` receives the request even without a type hint, which is how a lambda asks for it:

```python
Route.get('/search', lambda request: {'q': request.query('q', '')})
```

<a name="dependency-injection-route-parameters"></a>
#### Dependency Injection and Route Parameters

If your controller method is also expecting input from a route parameter, list your route parameters with your other dependencies. For example, if your route is defined like so:

```python
Route.put('/user/{id}', [UserController, 'update'])
```

You may still type-hint the `ctx.Request` and access your `id` route parameter by defining your controller method as follows:

```python
class UserController(Controller):
    @public
    def update(this, request: ctx.Request, id):
        # Update the user...
        return redirect('/users')
```

Code that is not an action can reach the current request through the [context](/docs/{{version}}/container#injecting-the-context):

```python
from venom import context

request = context().request   # None outside a request
```

<a name="request-path-and-method"></a>
### Request Path, Host, and Method

The request instance provides a variety of methods for examining the incoming HTTP request. We will discuss a few of the most important methods below.

<a name="retrieving-the-request-path"></a>
#### Retrieving the Request Path

The `path` attribute holds the request's path. So, if the incoming request is targeted at `http://example.com/foo/bar`, `request.path` is `/foo/bar`:

```python
uri = request.path
```

> [!NOTE]
> In Laravel `path()` is a method and leaves out the leading slash. In Venom `path` is an attribute and keeps it.

<a name="inspecting-the-request-path"></a>
#### Inspecting the Request Path / Route

The `is_` method allows you to verify that the incoming request path matches a given pattern. You may use the `*` character as a wildcard when utilizing this method. Leading and trailing slashes are ignored on both sides:

```python
if request.is_('admin/*'):
    # ...
    pass
```

> [!NOTE]
> Laravel's `is()` is `is_()` in Venom, since `is` is a reserved word in Python.

The route that matched the request is `request.route_()`; its name is `request.route_().routeName`. See [accessing the current route](/docs/{{version}}/routing#accessing-the-current-route).

<a name="retrieving-the-request-url"></a>
#### Retrieving the Request URL

To retrieve the URL for the incoming request you may use the `url` or `fullUrl` methods. The `url` method will return the URL without the query string, while the `fullUrl` method includes the query string:

```python
url = request.url()            # 'https://example.com/posts'

urlWithQueryString = request.fullUrl()   # 'https://example.com/posts?page=2'
```

The scheme and host are returned by `root`. Behind a [trusted proxy](#configuring-trusted-proxies), the `X-Forwarded-Proto` header wins. The `secure` method tells you whether the visitor is on HTTPS:

```python
request.root()                 # 'https://example.com'
```

`schemeAndHttpHost()` is another name for `root()`.

<a name="retrieving-the-request-method"></a>
#### Retrieving the Request Method

The `method` attribute holds the HTTP verb of the request, in capitals. You may use the `isMethod` method to verify that the HTTP verb matches a given string; the comparison ignores case:

```python
method = request.method       # 'POST'

if request.isMethod('post'):
    # ...
    pass
```

A form posted with a hidden `_method` field reports the method it spoofs. A `<form method="POST">` that contains `@csrf` and `@method('PUT')` reaches your `PUT` route, and there `request.method` is `'PUT'` and `request.isMethod('put')` is `True`. An API client can do the same with the `X-HTTP-Method-Override` header. See [form method spoofing](/docs/{{version}}/routing#form-method-spoofing).

<a name="request-headers"></a>
### Request Headers

You may retrieve a request header from the request instance using the `header` method. If the header is not present on the request, `None` will be returned. However, the `header` method accepts an optional second argument that will be returned if the header is not present on the request. Header names are not case sensitive:

```python
value = request.header('X-Header-Name')

value = request.header('X-Header-Name', 'default')
```

All of the headers are in the `headers` dict, with lower-case names:

```python
request.headers['content-type']
```

For convenience, the `bearerToken` method may be used to retrieve a bearer token from the `Authorization` header. If no such header is present, `None` will be returned:

```python
token = request.bearerToken()
```

The `User-Agent` header has its own method:

```python
agent = request.userAgent()
```

<a name="request-ip-address"></a>
### Request IP Address

The `ip` method may be used to retrieve the IP address of the client that made the request to your application:

```python
ipAddress = request.ip()
```

Behind a [trusted proxy](#configuring-trusted-proxies), the address comes from the `X-Forwarded-For` header: Venom reads it from the right and returns the first address that is not a trusted proxy. A proxy appends the address it saw, so anything further left was written by the visitor and is not believed.

<a name="configuring-trusted-proxies"></a>
### Configuring Trusted Proxies

`X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto` are ordinary headers, and anyone can send them. Venom believes them only when the connection comes from a trusted proxy. Otherwise a visitor could pick their own IP address, getting around rate limits, or make `root` and `url().current()` point at another host.

By default, a proxy on the same machine or on a private network is trusted: `127.0.0.0/8`, `::1`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` and `fc00::/7`. That covers nginx, Caddy, Docker and most load balancers in front of an app. Set `TRUSTED_PROXIES` in your `.env` file, or `trusted_proxies` in `config/app.py`, to change it:

```ini
# Only these addresses and ranges, instead of the private ones
TRUSTED_PROXIES=203.0.113.0/24,10.0.0.7

# Every proxy: only when nothing can reach the application except through the proxy
TRUSTED_PROXIES=*

# No proxy: forwarded headers are always ignored
TRUSTED_PROXIES=none
```

`X-Forwarded-Host` is believed only when you set `TRUSTED_PROXIES`. A proxy may pass that header on exactly as the visitor wrote it, and it decides which host your links point at. Most proxies send the visitor's host in `Host`, as the [nginx configuration](/docs/{{version}}/deployment#nginx) in this documentation does, and then you need nothing more.

<a name="content-negotiation"></a>
### Content Negotiation

Venom provides several methods for inspecting the incoming request's requested content types and the type of content it sent:

```python
request.isJson()        # the body was sent as application/json
request.isApi()         # the route comes from routes/api.py
request.wantsJson()     # an API route, the Accept header asks for application/json, or the body is JSON
request.ajax()          # sent with X-Requested-With: XMLHttpRequest
request.expectsJson()   # wantsJson() or ajax()
```

Every route in `routes/api.py` is an API request, so `isApi()`, `wantsJson()` and `expectsJson()` return `True` there even when the client sends no `Accept` header. See [API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

`expectsJson` is what Venom itself uses to decide between a JSON error and an HTML page, or between a 422 response and a redirect back when validation fails. You can use it the same way:

```python
@Route.get('/posts')
def posts(request: ctx.Request):
    posts = Post.latest().get()
    if request.expectsJson():
        return posts
    return view('posts.index', {'posts': posts})
```

```python async
@Route.get('/posts')
async def posts(request: ctx.Request):
    posts = await Post.latest().get()
    if request.expectsJson():
        return posts
    return view('posts.index', {'posts': posts})
```

<a name="input"></a>
## Input

<a name="retrieving-input"></a>
### Retrieving Input

<a name="retrieving-all-input-data"></a>
#### Retrieving All Input Data

You may retrieve all of the incoming request's input data as a dict using the `all` method. This method may be used regardless of whether the incoming request is from an HTML form or is a JSON request:

```python
data = request.all()
```

`all` merges the query string, the body and the uploaded files. When a key appears in more than one place, the body wins over the query string, and files win over both.

<a name="retrieving-an-input-value"></a>
#### Retrieving an Input Value

Using a few simple methods, you may access all of the user input from your request without worrying about which HTTP verb was used for the request. Regardless of the HTTP verb, the `input` method may be used to retrieve user input:

```python
name = request.input('name')
```

You may pass a default value as the second argument to the `input` method. This value will be returned if the requested input value is not present on the request:

```python
name = request.input('name', 'Sally')
```

You may call the `input` method without any arguments in order to retrieve all of the input values as a dict:

```python
data = request.input()
```

<a name="nested-input"></a>
#### Arrays and Nested Input

Form field names follow PHP's rules, as Laravel applications expect. A name ending in `[]` collects a list, and `user[name]` builds a nested dict:

```html
<input name="tags[]" value="python">
<input name="tags[]" value="laravel">
<input name="user[name]" value="Ada">
<input name="user[role]" value="admin">
```

```python
request.input('tags')            # ['python', 'laravel']
request.input('user')            # {'name': 'Ada', 'role': 'admin'}
request.input('user')['name']    # 'Ada'
```

When a plain name repeats, the last value wins. That is what makes the usual hidden-field trick for checkboxes work: a hidden `published=0` followed by a checked `published=1` reads `'1'`.

> [!NOTE]
> Laravel's `input('user.name')` dot notation is not available. Read the nested dict, or use `data_get(request.all(), 'user.name')`.

<a name="retrieving-input-from-the-query-string"></a>
#### Retrieving Input From the Query String

While the `input` method retrieves values from the entire request payload (including the query string), the `query` method will only retrieve values from the query string:

```python
name = request.query('name')
```

If the requested query string value data is not present, the second argument to this method will be returned:

```python
name = request.query('name', 'Helen')
```

You may call the `query` method without any arguments in order to retrieve all of the query string values as a dict:

```python
query = request.query()
```

Its counterpart, `post`, reads only the body:

```python
title = request.post('title')

body = request.post()
```

<a name="retrieving-json-input-values"></a>
#### Retrieving JSON Input Values

When sending JSON requests to your application, you may access the JSON data via the `input` method as long as the `Content-Type` header of the request is properly set to `application/json`. The `json` method reads the body alone:

```python
name = request.json('name')

payload = request.json()
```

If a client sends a JSON value that is not an object, such as a list, it is available under the `_json` key: `request.json('_json')`.

<a name="retrieving-stringable-input-values"></a>
#### Retrieving String Input Values

The `string` method returns the input value as a string, and an empty string when the value is missing:

```python
name = request.string('name').strip()
```

<a name="retrieving-integer-input-values"></a>
#### Retrieving Integer Input Values

To retrieve input values as integers, you may use the `integer` method. This method will attempt to cast the input value to an integer. If the input is not present or the cast fails, the default value you specify will be returned. This is especially useful for pagination or other numeric inputs:

```python
perPage = request.integer('per_page')     # 0 when missing or not a number

page = request.integer('page', 1)
```

<a name="retrieving-boolean-input-values"></a>
#### Retrieving Boolean Input Values

When dealing with HTML elements like checkboxes, your application may receive "truthy" values that are actually strings. For example, "true" or "on". For convenience, you may use the `boolean` method to retrieve these values as booleans. The `boolean` method returns `True` for 1, "1", true, "true", "on", and "yes". All other values will return `False`:

```python
archived = request.boolean('archived')
```

<a name="retrieving-a-portion-of-the-input-data"></a>
#### Retrieving a Portion of the Input Data

If you need to retrieve a subset of the input data, you may use the `only` and `exclude` methods. Both of these methods accept any number of keys:

```python
data = request.only('username', 'password')

data = request.exclude('credit_card')
```

> [!WARNING]
> The `only` method returns all of the key / value pairs that you request; however, it will not return key / value pairs that are not present on the request.

> [!NOTE]
> `exclude` is Laravel's `except`, a reserved word in Python.

<a name="input-presence"></a>
### Input Presence

You may use the `has` method to determine if a value is present on the request. The `has` method returns `True` if the value is present on the request:

```python
if request.has('name'):
    # ...
    pass
```

When given several keys, the `has` method will determine if all of the specified values are present:

```python
if request.has('name', 'email'):
    # ...
    pass
```

If you would like to determine if a value is present on the request and is not an empty string, you may use the `filled` method. A value of `None`, `''` or an empty list does not count as filled:

```python
if request.filled('name'):
    # ...
    pass
```

To determine if a given key is absent from the request, you may use the `missing` method:

```python
if request.missing('name'):
    # ...
    pass
```

<a name="old-input"></a>
### Old Input

Venom allows you to keep input from one request during the next request. This feature is particularly useful for re-populating forms after detecting validation errors. However, if you are using Venom's included [validation features](/docs/{{version}}/validation), it is possible that you will not need to manually use these session input flashing methods directly, as Venom's built-in validation facilities will call them automatically.

<a name="flashing-input-to-the-session"></a>
#### Flashing Input to the Session

The `flash` method on the request will flash the current input to the [session](/docs/{{version}}/session) so that it is available during the user's next request to the application:

```python
request.flash()
```

You may also use the `flashOnly` and `flashExcept` methods to flash a subset of the request data to the session. These methods are useful for keeping sensitive information such as passwords out of the session:

```python
request.flashOnly('username', 'email')

request.flashExcept('password')
```

<a name="flashing-input-then-redirecting"></a>
#### Flashing Input Then Redirecting

Since you often will want to flash input to the session and then redirect to the previous page, you may easily chain input flashing onto a redirect using the `withInput` method:

```python
return redirect('/form').withInput()

return redirect().route('user.create').withInput()

return redirect('/form').withInput(request.exclude('password'))
```

<a name="retrieving-old-input"></a>
#### Retrieving Old Input

To retrieve flashed input from the previous request, invoke the `old` method on an instance of the request. The `old` method will pull the previously flashed input data from the session:

```python
username = request.old('username')
```

Venom also provides a global `old` helper. If you are displaying old input within a [Fang template](/docs/{{version}}/fang), it is more convenient to use the `old` helper to repopulate the form. If no old input exists for the given field, `None` will be returned, or the default you pass:

```fang
<input type="text" name="username" value="{{ old('username') }}">

<input type="text" name="title" value="{{ old('title', $post.title) }}">
```

When validation fails, Venom flashes the input for you, leaving out `password`, `password_confirmation`, `current_password`, `_token`, `_method` and uploaded files.

<a name="cookies"></a>
### Cookies

<a name="retrieving-cookies-from-requests"></a>
#### Retrieving Cookies From Requests

To retrieve a cookie value from the request, use the `cookie` method on the request instance. A second argument is returned when the cookie is missing:

```python
value = request.cookie('name')

theme = request.cookie('theme', 'light')

if request.hasCookie('theme'):
    pass
```

All of the request's cookies are in the `cookies` dict.

On routes in the `web` middleware group, the cookies Venom sets are encrypted with your `APP_KEY`, and `request.cookie` returns them already decrypted. A cookie that cannot be decrypted, because a visitor changed it or because it was written before encryption was on, reads as missing. Cookies you [exclude from encryption](/docs/{{version}}/responses#cookie-encryption) are read as plain text.

The `Cookie` class reads cookies the same way from anywhere in the request, and sees cookies queued earlier in the same request too:

```python
from venom import Cookie

theme = Cookie.get('theme', 'light')

if Cookie.has('theme'):
    pass
```

To set cookies on the response, see [attaching cookies to responses](/docs/{{version}}/responses#attaching-cookies-to-responses).

<a name="files"></a>
## Files

<a name="retrieving-uploaded-files"></a>
### Retrieving Uploaded Files

You may retrieve uploaded files from a `multipart/form-data` request using the `file` method. The `file` method returns an instance of the `UploadedFile` class, which provides a variety of methods for interacting with the file, or `None` when no file was sent:

```python
file = request.file('photo')
```

Remember that the form must use the multipart encoding:

```fang
<form method="POST" action="/profile/photo" enctype="multipart/form-data">
    @csrf
    <input type="file" name="photo">
    <button>Upload</button>
</form>
```

You may determine if a file is present on the request using the `hasFile` method. A file counts only when it arrived without an error and is not empty:

```python
if request.hasFile('photo'):
    # ...
    pass
```

A field named `photos[]` gives a list of `UploadedFile` objects, and `allFiles` returns every upload keyed by field name:

```python
for photo in request.file('photos', []):
    photo.store('gallery')

uploads = request.allFiles()
```

<a name="validating-successful-uploads"></a>
#### Validating Successful Uploads

In addition to checking if the file is present, you may verify that there were no problems uploading the file via the `isValid` method:

```python
if request.file('photo').isValid():
    # ...
    pass
```

The `file`, `image`, `mimes`, `max` and `dimensions` [validation rules](/docs/{{version}}/validation#available-validation-rules) check uploads before your action sees them.

<a name="file-paths-extensions"></a>
#### File Names, Extensions, Types and Sizes

The `UploadedFile` class also contains methods for accessing the file's name, extension and type. The `extension` method will attempt to guess the file's extension based on its contents. This extension may be different from the extension that was supplied by the client:

```python
file = request.file('photo')

file.getClientOriginalName()        # 'holiday.jpg', as the browser sent it
file.getClientOriginalExtension()   # 'jpg', from the name
file.extension()                    # guessed from the content
file.getClientMimeType()            # the type the browser claimed
file.getMimeType()                  # the type read from the content, when it can tell
file.getSize()                      # in bytes
file.dimensions()                   # (width, height) for an image, otherwise None
```

The bytes themselves are `file.get()`. Uploads are kept in memory until you store them; nothing is written to a temporary folder.

<a name="storing-uploaded-files"></a>
### Storing Uploaded Files

To store an uploaded file, you will typically use one of your configured [filesystems](/docs/{{version}}/filesystem). The `UploadedFile` class has a `store` method that will move an uploaded file to one of your disks, which may be a location on your local filesystem or a cloud storage location like Amazon S3.

The `store` method accepts the path where the file should be stored relative to the filesystem's configured root directory. This path should not contain a filename, since a unique ID will automatically be generated to serve as the filename.

The `store` method also accepts an optional second argument for the name of the disk that should be used to store the file. The method will return the path of the file relative to the disk's root:

```python
path = request.file('avatar').store('avatars')

path = request.file('avatar').store('avatars', 's3')
```

```python async
path = await request.file('avatar').store('avatars')

path = await request.file('avatar').store('avatars', 's3')
```

If you do not want a filename to be automatically generated, you may use the `storeAs` method, which accepts the path, filename, and disk name as its arguments:

```python
path = request.file('avatar').storeAs('avatars', 'avatar.jpg')

path = request.file('avatar').storeAs('avatars', 'avatar.jpg', 's3')
```

```python async
path = await request.file('avatar').storeAs('avatars', 'avatar.jpg')

path = await request.file('avatar').storeAs('avatars', 'avatar.jpg', 's3')
```

`storePublicly` and `storePubliclyAs` work the same way and give the stored file public visibility. A complete action:

```python
@public
def updateAvatar(this, request: ctx.Request):
    request.validate({'avatar': 'required|image|max:2048'})
    path = request.file('avatar').store('avatars', 'public')
    request.user().update({'avatar_path': path})
    return back().with_('status', 'Avatar updated.')
```

```python async
from venom import Storage


@public
async def updateAvatar(this, request: ctx.Request):
    await request.validate({'avatar': 'required|image|max:2048'})
    path = await Storage.disk('public').putFile('avatars', request.file('avatar'))
    await request.user().update({'avatar_path': path})
    return back().with_('status', 'Avatar updated.')
```

<a name="the-session-and-the-user"></a>
## The Session and the User

On `web` routes, the request also gives you the [session](/docs/{{version}}/session) and the logged-in [user](/docs/{{version}}/authentication):

```python
request.session().get('cart', [])

request.hasSession()     # False on api routes

user = request.user()          # the default guard's user, or None
user = request.user('api')     # a named guard
```

To your editor, `request.user()`, `auth().user()` and `ctx.Auth`'s `user()` return your application's `app.Models.User` model when the project has [model types](/docs/{{version}}/venomorm-types), so `request.user().email` completes and is checked. Without model types the user is typed loosely, as any object with `getAuthIdentifier()`. The typing changes nothing at run time.

And it validates itself, returning only the validated fields; see [validation](/docs/{{version}}/validation):

```python
validated = request.validate({
    'title': 'required|string|max:255',
    'body': 'required',
})
```

```python async
validated = await request.validate({
    'title': 'required|string|max:255',
    'body': 'required',
})
```
