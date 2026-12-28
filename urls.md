# URL Generation

- [Introduction](#introduction)
- [The Basics](#the-basics)
    - [Generating URLs](#generating-urls)
    - [Accessing the Current URL](#accessing-the-current-url)
    - [The Previous URL](#the-previous-url)
- [URLs for Named Routes](#urls-for-named-routes)
    - [Models as Parameters](#models-as-parameters)
    - [Parameters the Route Does Not Have](#parameters-the-route-does-not-have)
- [Signed URLs](#signed-urls)
    - [Validating Signed Route Requests](#validating-signed-route-requests)
    - [Responding to Invalid Signed Routes](#responding-to-invalid-signed-routes)
- [URLs in Views](#urls-in-views)
- [URLs for Files](#urls-for-files)
- [Default Values](#default-values)

<a name="introduction"></a>
## Introduction

Venom provides several helpers to assist you in generating URLs for your application. These helpers are primarily helpful when building links in your templates and API responses, or when generating redirect responses to another part of your application.

<a name="the-basics"></a>
## The Basics

<a name="generating-urls"></a>
### Generating URLs

The `url` helper may be used to generate arbitrary URLs for your application. The generated URL will automatically use the `url` value of your `config/app.py` file, which is read from `APP_URL` in your `.env`:

```python
from venom import url

post = Post.find(1)

url(f'/posts/{post.id}')   # 'http://example.com/posts/1'
```

Leading slashes on the path are optional, and a trailing slash on `APP_URL` is ignored:

```ini
APP_URL=https://example.com
```

```python
url('posts/1')     # 'https://example.com/posts/1'
url('/posts/1')    # 'https://example.com/posts/1'
```

To build a URL with query string parameters, add them to the path yourself. Python's `urllib.parse.urlencode` escapes the values for you:

```python
from urllib.parse import urlencode

url('/posts?' + urlencode({'search': 'Venom', 'page': 2}))   # 'https://example.com/posts?search=Venom&page=2'
```

Called with no arguments, `url()` returns the application's base URL:

```python
url()   # 'https://example.com'
```

As in Laravel, the value `url()` returns also gives you the URL generator's methods: `to`, `route`, `asset`, `current`, `full`, `previous` and `root`:

```python
url().current()        # the current URL without the query string
url().full()           # the current URL with the query string
url().previous()       # the previous URL
url().to('posts')      # 'https://example.com/posts'
```

> [!NOTE]
> The value is still a plain string, so code that used `url()` as the base URL keeps working. The same generator is available as the `URL` class (`from venom import URL`) and as [`ctx.Url`](/docs/{{version}}/ctx#ctx-url) in an action.

<a name="accessing-the-current-url"></a>
### Accessing the Current URL

The request knows where it was sent. Its `url` method returns the URL without the query string, `fullUrl` includes the query string, and `root` returns the scheme and host the client used:

```python
from venom import Route, ctx


@Route.get('/posts')
def posts(request: ctx.Request):
    # Get the current URL without the query string...
    request.url()          # 'https://example.com/posts'

    # Get the current URL including the query string...
    request.fullUrl()      # 'https://example.com/posts?page=2'

    # Get the scheme and host...
    request.root()         # 'https://example.com'

    # Get the path alone...
    return request.path    # '/posts'
```

`root` is built from the request itself, while `url()` is built from `APP_URL`. Behind a [trusted proxy](/docs/{{version}}/requests#configuring-trusted-proxies), `root` follows the `X-Forwarded-Proto` header, and `X-Forwarded-Host` when `TRUSTED_PROXIES` names the proxy, so it gives the address the visitor typed.

> [!WARNING]
> The host of a request is whatever the visitor sent. For a link you email, such as a password reset, build it from `APP_URL`: `url(route('password.reset', {'token': token}, False))`.

Code outside an action reaches the request through the [context](/docs/{{version}}/container#injecting-the-context):

```python
from venom import context

request = context().request
current = request.fullUrl() if request is not None else None
```

<a name="the-previous-url"></a>
### The Previous URL

On `web` routes, the session remembers the last full page the user visited with `GET`. That is what [`back()`](/docs/{{version}}/responses#redirecting-back) redirects to, and you can read it yourself:

```python
from venom import URL, url

previous = url().previous()

previous = URL.previous()
```

When the session has no previous page, `previous` falls back to the request's `Referer` header, and then to the URL of the path you pass, or the base URL when you pass none:

```python
url().previous('/dashboard')   # 'https://example.com/dashboard' when nothing came before
```

The session also offers the raw value: `request.session().previousUrl()`.

<a name="urls-for-named-routes"></a>
## URLs for Named Routes

The `route` helper may be used to generate URLs to [named routes](/docs/{{version}}/routing#named-routes). Named routes allow you to generate URLs without being coupled to the actual URL defined on the route. Therefore, if the route's URL changes, no changes need to be made to your calls to the `route` function. For example, imagine your application contains a route defined like the following:

```python
Route.get('/post/{post}', [PostController, 'show']).name('post.show')
```

To generate a URL to this route, you may use the `route` helper like so:

```python
from venom import route

route('post.show', {'post': 1})   # 'https://example.com/post/1'
```

Of course, the `route` helper may also be used to generate URLs for routes with multiple parameters:

```python
Route.get('/post/{post}/comment/{comment}', [CommentController, 'show']).name('comment.show')

route('comment.show', {'post': 1, 'comment': 3})   # 'https://example.com/post/1/comment/3'
```

The scheme and host are those of the current request, or of `APP_URL` outside a request, such as in a queued job. Pass `False` as the third argument to get the path alone:

```python
route('post.show', {'post': 1}, False)   # '/post/1'
```

If the name is not registered, `route` raises a `LookupError` that says `Route [post.show] not defined.`

<a name="models-as-parameters"></a>
### Models as Parameters

You will often be generating URLs using the route key (typically the primary key) of models. For this reason, you may pass a model as the parameter value. The `route` helper will automatically extract the model's route key and use it for the route's first parameter:

```python
route('post.show', post)   # 'https://example.com/post/7'
```

The key is the model's `getRouteKey()`, which is its `id` unless the model's `getRouteKeyName()` [names another column](/docs/{{version}}/routing#customizing-the-key), such as a slug. Models may also be values inside a dict:

```python
route('comment.show', {'post': post, 'comment': comment})
```

When the route names a binding column, such as `/posts/{post:slug}`, the model's value for that column fills the parameter instead of its key.

<a name="parameters-the-route-does-not-have"></a>
### Parameters the Route Does Not Have

Keys that do not match one of the route's parameters are added to the URL's query string, as in Laravel:

```python
route('post.show', {'post': 1, 'search': 'rocket'})   # 'https://example.com/post/1?search=rocket'
```

A missing [optional parameter](/docs/{{version}}/routing#parameters-optional-parameters) is left off the URL, while a missing required one raises a `ValueError` that names it:

```python
Route.get('/users/{name?}', [UserController, 'show']).name('users.show')

route('users.show')                                   # 'https://example.com/users'
route('users.show', {'name': 'ada', 'tab': 'posts'})  # 'https://example.com/users/ada?tab=posts'

route('post.show')   # ValueError: Missing required parameter for the route: post.
```

Parameter values are inserted into the path as they are, without URL encoding (query string values are encoded). Encode a value that may contain spaces or slashes with `urllib.parse.quote`:

```python
from urllib.parse import quote

route('tags.show', {'tag': quote('rock & roll')})
```

[Typed parameters](/docs/{{version}}/routing#parameter-types) such as `{id:int}` are filled by their name too: `route('users.find', {'id': 5})` gives `/users/5` for a `/users/{id:int}` route.

A route in a [subdomain group](/docs/{{version}}/routing#route-group-subdomain-routing) is the exception to the "path only" rule: its URL needs the host, so `route` returns an absolute URL for it.

<a name="signed-urls"></a>
## Signed URLs

Venom allows you to easily create "signed" URLs to named routes. These URLs have a "signature" hash appended to the query string which allows Venom to verify that the URL has not been modified since it was created. Signed URLs are especially useful for routes that are publicly accessible yet need a layer of protection against URL manipulation.

For example, you might use signed URLs to implement a public "unsubscribe" link that is emailed to your customers. To create a signed URL to a named route, use the `signedRoute` method of the `URL` class:

```python
from venom import URL

URL.signedRoute('unsubscribe', {'user': 1})
```

The signature is an HMAC of the whole URL made with your [application key](/docs/{{version}}/configuration#the-application-key), so changing any part of the URL, or the key, makes it invalid. `signature` and `expires` are reserved: passing either as a parameter raises a `ValueError`.

A signed URL is absolute by default, built from the host of the current request (or `APP_URL` outside a request). You may exclude the domain from the signed URL hash by providing `absolute=False` to the `signedRoute` method:

```python
URL.signedRoute('unsubscribe', {'user': 1}, absolute=False)
```

If you would like to generate a temporary signed route URL that expires after a specified amount of time, you may use the `temporarySignedRoute` method. When Venom validates a temporary signed route URL, it will ensure that the expiration timestamp that is encoded into the signed URL has not elapsed. The expiration may be a number of seconds from now, a `timedelta`, or a `datetime`:

```python
from datetime import timedelta

URL.temporarySignedRoute('unsubscribe', timedelta(minutes=30), {'user': 1})

URL.temporarySignedRoute('unsubscribe', 1800, {'user': 1})
```

<a name="validating-signed-route-requests"></a>
### Validating Signed Route Requests

To verify that an incoming request has a valid signature, you should call the `hasValidSignature` method on the incoming request:

```python
from venom import Route, abort, ctx


@Route.get('/unsubscribe/{user}').name('unsubscribe')
def unsubscribe(request: ctx.Request, user):
    if not request.hasValidSignature():
        abort(401)

    # ...
```

`hasValidSignature` is `False` when the signature is missing or wrong, and when a temporary URL has expired. For a URL signed with `absolute=False`, call `request.hasValidRelativeSignature()`. Sometimes, you may need to allow your application's frontend to append data to a signed URL. You may name query parameters that should be ignored when validating the signature with the `ignoreQuery` argument:

```python
if not request.hasValidSignature(ignoreQuery=['page', 'order']):
    abort(401)
```

`URL.hasValidSignature()` checks the current request the same way, from code that has no request in hand.

Instead of validating signed URLs using the incoming request instance, you may assign the `signed` [middleware](/docs/{{version}}/middleware) to the route. If the incoming request does not have a valid signature, the middleware will automatically return a `403` HTTP response:

```python
Route.post('/unsubscribe/{user}', [UnsubscribeController, 'store']).name('unsubscribe').middleware('signed')
```

If your signed URLs do not include the domain in the URL hash, you should provide the `relative` argument to the middleware:

```python
Route.post('/unsubscribe/{user}', [UnsubscribeController, 'store']).name('unsubscribe').middleware('signed:relative')
```

Query parameters the `signed` middleware should always ignore, such as tracking tags an email service adds to links, are listed in `bootstrap/app.py`. The names must match exactly:

```python
app = Application.configure(basePath).withMiddleware(
    lambda middleware: middleware.validateSignatures(exclude=['utm_source', 'utm_campaign'])).create()
```

<a name="responding-to-invalid-signed-routes"></a>
### Responding to Invalid Signed Routes

When someone visits a signed URL that has expired or been changed, the `signed` middleware raises an `InvalidSignatureException`, which renders as a generic error page for the `403` HTTP status code. However, you can customize this behavior by defining a custom "render" function for the `InvalidSignatureException` exception in your application's `bootstrap/app.py` file:

```python
from venom import InvalidSignatureException, response


def renderInvalidSignature(error: InvalidSignatureException, request):
    return response().view('errors.link-expired', {}, 403)


app = Application.configure(basePath).withExceptions(
    lambda exceptions: exceptions.render(renderInvalidSignature)).create()
```

The [error handling documentation](/docs/{{version}}/errors#rendering-exceptions) explains render callbacks.

<a name="urls-in-views"></a>
## URLs in Views

The `route` and `url` helpers are available inside every Fang template:

```fang
<a href="{{ route('posts.index') }}">All posts</a>

<a href="{{ route('posts.show', ['post' => $post->id]) }}">{{ $post->title }}</a>

<link rel="canonical" href="{{ url('/posts') }}">
```

A form posts to a named route the same way:

```fang
<form method="post" action="{{ route('posts.store') }}">
    @csrf
    ...
</form>
```

<a name="urls-for-files"></a>
## URLs for Files

Files on a public [storage disk](/docs/{{version}}/filesystem) have URLs of their own. A disk's `url` method builds one from the disk's configured `url`, and an S3 disk can also make a temporary URL that stops working after a time:

```python
from venom import Storage

Storage.disk('public').url('avatars/ada.png')   # 'http://localhost:8000/storage/avatars/ada.png'

Storage.disk('s3').temporaryUrl('reports/q4.pdf', 300)   # valid for five minutes
```

<a name="default-values"></a>
## Default Values

For some applications, you may wish to specify request-wide default values for certain URL parameters. For example, imagine many of your routes define a `{locale}` parameter:

```python
Route.get('/{locale}/posts', [PostController, 'index']).name('post.index')
```

It is cumbersome to always pass the `locale` every time you call the `route` helper. So, you may use the `URL.defaults` method to define a default value for this parameter that will always be applied:

```python
from venom import URL

URL.defaults({'locale': 'en'})

route('post.index')                   # 'https://example.com/en/posts'
route('post.index', {'locale': 'fr'})   # 'https://example.com/fr/posts'
```

A value you pass to `route` always wins over the default.

> [!WARNING]
> Venom keeps these defaults for the whole process, not for one request. Set them where every request shares them, such as the `boot` method of a service provider, rather than per user in a middleware.

A single route can carry its own default with the `defaults` method. It is used when you generate that route's URL without the parameter:

```python
Route.get('/{locale}/docs', [DocsController, 'index']).name('docs').defaults('locale', 'en')

route('docs')   # 'https://example.com/en/docs'
```
