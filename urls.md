# URL Generation

- [Introduction](#introduction)
- [The Basics](#the-basics)
    - [Generating URLs](#generating-urls)
    - [Accessing the Current URL](#accessing-the-current-url)
    - [The Previous URL](#the-previous-url)
- [URLs for Named Routes](#urls-for-named-routes)
    - [Models as Parameters](#models-as-parameters)
    - [Parameters the Route Does Not Have](#parameters-the-route-does-not-have)
- [URLs in Views](#urls-in-views)
- [URLs for Files](#urls-for-files)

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

> [!NOTE]
> Laravel's `url()` with no arguments returns a URL generator with methods such as `current()` and `previous()`. Venom's returns the base URL as a string, so code written for earlier releases keeps working. The generator is [`ctx.Url`](/docs/{{version}}/ctx#ctx-url), with `to`, `route`, `asset`, `current`, `full`, `previous` and `root`.

<a name="accessing-the-current-url"></a>
### Accessing the Current URL

The request knows where it was sent. Its `url` method returns the path without the query string, `fullUrl` includes the query string, and `root` returns the scheme and host the client used:

```python
from venom import Route, ctx


@Route.get('/posts')
def posts(request: ctx.Request):
    # Get the path without the query string...
    request.url()          # '/posts'

    # Get the path including the query string...
    request.fullUrl()      # '/posts?page=2'

    # Get the scheme and host...
    request.root()         # 'https://example.com'

    # The full current URL...
    return request.root() + request.fullUrl()
```

`root` is built from the request itself, while `url()` is built from `APP_URL`. Behind a proxy, `root` follows the `X-Forwarded-Proto` and `X-Forwarded-Host` headers, so it gives the address the visitor typed.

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
previous = request.session().previousUrl()
```

<a name="urls-for-named-routes"></a>
## URLs for Named Routes

The `route` helper may be used to generate URLs to [named routes](/docs/{{version}}/routing#named-routes). Named routes allow you to generate URLs without being coupled to the actual URL defined on the route. Therefore, if the route's URL changes, no changes need to be made to your calls to the `route` function. For example, imagine your application contains a route defined like the following:

```python
Route.get('/post/{post}', [PostController, 'show']).name('post.show')
```

To generate a URL to this route, you may use the `route` helper like so:

```python
from venom import route

route('post.show', {'post': 1})   # '/post/1'
```

Of course, the `route` helper may also be used to generate URLs for routes with multiple parameters:

```python
Route.get('/post/{post}/comment/{comment}', [CommentController, 'show']).name('comment.show')

route('comment.show', {'post': 1, 'comment': 3})   # '/post/1/comment/3'
```

`route` returns the path. Put it behind `url()` when you need an absolute URL, for an email or an API response:

```python
url(route('post.show', {'post': 1}))   # 'https://example.com/post/1'
```

If the name is not registered, `route` raises a `LookupError` that says `Route [post.show] not defined.`

> [!NOTE]
> Laravel's `route()` returns an absolute URL by default. Venom's returns the path, which a browser treats the same way in a link or a redirect.

<a name="models-as-parameters"></a>
### Models as Parameters

You will often be generating URLs using the route key (typically the primary key) of models. For this reason, you may pass a model as the parameter value. The `route` helper will automatically extract the model's route key and use it for the route's first parameter:

```python
route('post.show', post)   # '/post/7'
```

The key is the model's `getRouteKey()`, which is its `id` unless the model's `getRouteKeyName()` [names another column](/docs/{{version}}/routing#customizing-the-key), such as a slug. Inside a dict, pass the key itself:

```python
route('comment.show', {'post': post.id, 'comment': comment.id})
```

<a name="parameters-the-route-does-not-have"></a>
### Parameters the Route Does Not Have

Keys that do not match one of the route's parameters are added to the URL's query string, as in Laravel:

```python
route('post.show', {'post': 1, 'search': 'rocket'})   # '/post/1?search=rocket'
```

A missing [optional parameter](/docs/{{version}}/routing#parameters-optional-parameters) is left off the URL, while a missing required one raises a `ValueError` that names it:

```python
Route.get('/users/{name?}', [UserController, 'show']).name('users.show')

route('users.show')                                   # '/users'
route('users.show', {'name': 'ada', 'tab': 'posts'})  # '/users/ada?tab=posts'

route('post.show')   # ValueError: Missing required parameter for the route: post.
```

Parameter values are inserted into the path as they are, without URL encoding (query string values are encoded). Encode a value that may contain spaces or slashes with `urllib.parse.quote`:

```python
from urllib.parse import quote

route('tags.show', {'tag': quote('rock & roll')})
```

[Typed parameters](/docs/{{version}}/routing#parameter-types) such as `{id:int}` are filled by their name too: `route('users.find', {'id': 5})` gives `/users/5` for a `/users/{id:int}` route.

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

> [!NOTE]
> Laravel's signed route URLs (`URL::signedRoute`) and URL defaults are not available in Venom yet.
