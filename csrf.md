# CSRF Protection

- [Introduction](#csrf-introduction)
- [Preventing CSRF Requests](#preventing-csrf-requests)
    - [Forms That Put, Patch or Delete](#csrf-and-method-spoofing)
    - [Excluding URIs](#csrf-excluding-uris)
- [X-CSRF-Token](#csrf-x-csrf-token)
- [X-XSRF-Token](#csrf-x-xsrf-token)
- [Token Mismatches](#token-mismatches)
- [CSRF and Tests](#csrf-and-tests)

<a name="csrf-introduction"></a>
## Introduction

Cross-site request forgeries are a type of malicious exploit whereby unauthorized commands are performed on behalf of an authenticated user. Thankfully, Venom makes it easy to protect your application from cross-site request forgery (CSRF) attacks.

<a name="csrf-explanation"></a>
#### An Explanation of the Vulnerability

In case you're not familiar with cross-site request forgeries, let's discuss an example of how this vulnerability can be exploited. Imagine your application has a `/user/email` route that accepts a `POST` request to change the authenticated user's email address. Most likely, this route expects an `email` input field to contain the email address the user would like to begin using.

Without CSRF protection, a malicious website could create an HTML form that points to your application's `/user/email` route and submits the malicious user's own email address:

```fang
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

If the malicious website automatically submits the form when the page is loaded, the malicious user only needs to lure an unsuspecting user of your application to visit their website and their email address will be changed in your application.

To prevent this vulnerability, we need to inspect every incoming `POST`, `PUT`, `PATCH`, or `DELETE` request for a secret session value that the malicious application is unable to access.

<a name="preventing-csrf-requests"></a>
## Preventing CSRF Requests

Venom automatically generates a CSRF "token" for each active user session managed by the application. This token is used to verify that the authenticated user is the person actually making the requests to the application. Since this token is stored in the user's session, a malicious application is unable to access it.

The current session's CSRF token can be accessed via the request's session or via the `csrf_token` helper function:

```python
from venom import Route, csrf_token, ctx


@Route.get('/token')
def token(request: ctx.Request):
    token = request.session().token()

    token = csrf_token()

    return token
```

Anytime you define a `POST`, `PUT`, `PATCH`, or `DELETE` HTML form in your application, you should include a hidden CSRF `_token` field in the form so that the CSRF protection middleware can validate the request. For convenience, you may use the `@csrf` Fang directive to generate the hidden token input field:

```fang
<form method="POST" action="/profile">
    @csrf

    <!-- Equivalent to... -->
    <input type="hidden" name="_token" value="{{ csrf_token() }}" />
</form>
```

The `csrf_field()` helper returns the same hidden input as a string, for HTML built in Python:

```python
from venom import csrf_field

csrf_field()   # '<input type="hidden" name="_token" value="...">'
```

The `venom.http.core_middleware.VerifyCsrfToken` middleware, which is included in the `web` middleware group by default, will automatically verify that the token in the request input matches the token stored in the session. When these two tokens match, we know that the authenticated user is the one initiating the request.

`GET`, `HEAD` and `OPTIONS` requests are never checked, since they should not change anything. Routes in `routes/api.py` run the `api` middleware group, which has no session and no CSRF check: API clients prove who they are with a token instead.

> [!NOTE]
> The token stays the same for the life of the session. Call `session.regenerateToken()` when you want a fresh one, for example after a user logs in.

<a name="csrf-tokens-and-spas"></a>
#### CSRF Tokens and SPAs

If you are building a single-page application that talks to routes in `routes/web.py`, send the token in a header, as described in [X-CSRF-Token](#csrf-x-csrf-token) and [X-XSRF-Token](#csrf-x-xsrf-token) below.

<a name="csrf-and-method-spoofing"></a>
### Forms That Put, Patch or Delete

HTML forms can only send `GET` and `POST`. A form that edits or deletes something is sent as a `POST` with a hidden `_method` field, written by the `@method` directive, and it needs the CSRF token like any other form:

```fang
<form method="POST" action="{{ route('posts.update', ['post' => $post->id]) }}">
    @csrf
    @method('PUT')

    <input name="title" value="{{ $post->title }}">
    <button>Save</button>
</form>
```

Venom routes the request by its `_method` field, so it reaches a `Route.put` route, and the token is checked the same way as for a plain `POST`. This is [form method spoofing](/docs/{{version}}/routing#form-method-spoofing). API clients may send the `X-HTTP-Method-Override` header instead of a `_method` field.

<a name="csrf-excluding-uris"></a>
### Excluding URIs From CSRF Protection

Sometimes you may wish to exclude a set of URIs from CSRF protection. For example, if you are using a payment provider to process payments and are utilizing their webhook system, you will need to exclude your webhook handler route from CSRF protection, since the provider will not know what CSRF token to send to your routes.

Typically, you should place these kinds of routes in `routes/api.py`, outside of the `web` middleware group. However, you may also exclude a single route with `withoutMiddleware`. `csrf` is the alias of the CSRF middleware:

```python
from venom import Route
from app.Http.Controllers import StripeWebhookController

Route.post('/stripe/webhook', [StripeWebhookController, 'handle']).withoutMiddleware('csrf')
```

To exclude many URIs, or URIs by pattern, list them with the `validateCsrfTokens` method in your application's `bootstrap/app.py` file. Patterns may use `*` wildcards:

```python
from pathlib import Path

from venom import Application

app = Application.configure(Path(__file__).resolve().parent.parent).withMiddleware(
    lambda middleware: middleware.validateCsrfTokens(exclude=[
        'stripe/*',
        'webhooks/github',
    ])
).create()
```

Or, you may extend the middleware and list them in its `exclude` attribute:

```python
# app/Http/Middleware/VerifyCsrfToken.py
from venom.http.core_middleware import VerifyCsrfToken as Middleware


class VerifyCsrfToken(Middleware):
    exclude = [
        'stripe/*',
        'webhooks/github',
    ]
```

Patterns are matched against the request path, without the leading slash. Then put your class in the `web` group in place of Venom's, in `bootstrap/app.py`, and point the `csrf` alias at it so `withoutMiddleware('csrf')` keeps working:

```python
from pathlib import Path

from venom import Application
from venom.http.core_middleware import EncryptCookies, StartSession

app = Application(Path(__file__).resolve().parent.parent)

from app.Http.Middleware import VerifyCsrfToken  # noqa: E402

app.middleware.group('web', [EncryptCookies, StartSession, VerifyCsrfToken])
app.middleware.alias('csrf', VerifyCsrfToken)
```

The patterns from `validateCsrfTokens` and from the `exclude` attribute are both applied.

> [!NOTE]
> Laravel's `except` property is called `exclude` in Venom, because `except` is a reserved word in Python. Patterns are compared with the path only, so write `'foo/bar'` rather than a full URL.

<a name="csrf-x-csrf-token"></a>
## X-CSRF-TOKEN

In addition to checking for the CSRF token as a POST parameter, the `VerifyCsrfToken` middleware will also check for the `X-CSRF-TOKEN` request header. You could, for example, store the token in an HTML `meta` tag:

```fang
<meta name="csrf-token" content="{{ csrf_token() }}">
```

Then, you can instruct a library like jQuery to automatically add the token to all request headers. This provides simple, convenient CSRF protection for your AJAX based applications using legacy JavaScript technology:

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

With `fetch`:

```js
fetch('/posts', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content,
    },
    body: JSON.stringify({ title: 'Hello' }),
});
```

<a name="csrf-x-xsrf-token"></a>
## X-XSRF-TOKEN

Venom stores the current CSRF token in an `XSRF-TOKEN` cookie that is included with each response the CSRF middleware lets through. You can use the cookie value to set the `X-XSRF-TOKEN` request header.

This cookie is primarily sent as a developer convenience since some JavaScript frameworks and libraries, like Angular and Axios, automatically place its value in the `X-XSRF-TOKEN` header on same-origin requests. The cookie is not `HttpOnly`, so your own JavaScript may read it too.

> [!NOTE]
> Laravel encrypts the `XSRF-TOKEN` cookie. Venom sends the token as it is, and the middleware compares the `X-XSRF-TOKEN` header with the session's token directly. The [cookie encryption](/docs/{{version}}/responses#cookie-encryption) middleware leaves this cookie alone for that reason.

To stop sending the cookie, set `addHttpCookie = False` on your own subclass of the middleware:

```python
from venom.http.core_middleware import VerifyCsrfToken as Middleware


class VerifyCsrfToken(Middleware):
    addHttpCookie = False
```

<a name="token-mismatches"></a>
## Token Mismatches

When the token is missing or wrong, the middleware raises `venom.http.exceptions.TokenMismatchException`, an [HTTP exception](/docs/{{version}}/errors#http-exceptions) with the status `419`. A browser sees a "419 Page Expired" page; a request that expects JSON receives:

```json
{"message": "CSRF token mismatch."}
```

The most common cause is a form left open long enough for its session to expire. Sessions last for `lifetime` minutes in `config/session.py`; see the [session documentation](/docs/{{version}}/session#configuration).

<a name="csrf-and-tests"></a>
## CSRF and Tests

The CSRF middleware is automatically disabled when running tests. Venom skips the check when `APP_ENV` is `testing` and a test runner (pytest, or Venom's `TestCase`) is running, the way Laravel skips it under PHPUnit, so your feature tests can post forms without fetching a token first:

```ini
APP_ENV=testing
```

Both must be true. A server started with `APP_ENV=testing` by mistake still checks every token.
