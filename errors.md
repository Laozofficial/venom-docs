# Error Handling

- [Introduction](#introduction)
- [Configuration](#configuration)
- [The Error Page That Teaches](#the-error-page-that-teaches)
    - [What the Page Shows](#what-the-page-shows)
    - [JSON Errors](#json-errors)
    - [Built-in Solutions](#built-in-solutions)
- [Teaching Your Own Exceptions](#teaching-your-own-exceptions)
    - [Explanations on the Exception](#explanations-on-the-exception)
    - [Registering Solutions](#registering-solutions)
- [Reporting Exceptions](#reporting-exceptions)
- [HTTP Exceptions](#http-exceptions)
    - [The abort Helpers](#the-abort-helpers)
    - [Raising an HttpException](#raising-an-httpexception)
    - [How HTTP Exceptions Are Rendered](#how-http-exceptions-are-rendered)
- [Not Found Responses](#not-found-responses)
    - [Missing Routes](#missing-routes)
    - [Missing Records](#missing-records)
    - [Registering "Not Found" Exceptions](#registering-not-found-exceptions)
- [Exceptions Venom Renders for You](#exceptions-venom-renders-for-you)

<a name="introduction"></a>
## Introduction

When you start a new Venom project, error and exception handling is already configured for you. Exceptions your code raises are caught, reported to your [log](/docs/{{version}}/logging), and turned into a response: a helpful error page while you develop, a plain one in production.

Venom's error page has one job beyond Laravel's: to teach. When something goes wrong, it says in plain English what happened and how to fix it, and it shows your own code with the framework's code folded out of the way.

<a name="configuration"></a>
## Configuration

The `debug` option in your `config/app.py` configuration file determines how much information about an error is actually displayed to the user. By default, this option is set to respect the value of the `APP_DEBUG` environment variable, which is stored in your `.env` file.

During local development, you should set the `APP_DEBUG` environment variable to `true`. **In your production environment, this value should always be `false`. If the variable is set to `true` in production, you risk exposing sensitive configuration values and your source code to your application's end users.**

```ini
APP_DEBUG=true
```

With `APP_DEBUG` off, a visitor who hits an unexpected error sees a plain `500 Server Error` page, and an API client receives:

```json
{"message": "Server Error"}
```

<a name="the-error-page-that-teaches"></a>
## The Error Page That Teaches

<a name="what-the-page-shows"></a>
### What the Page Shows

With `APP_DEBUG` on, an unhandled exception renders a page with:

- the exception's class and message, and the file, line and function in **your** code where it happened;
- the request's method and URL;
- a green "How to fix it" box, when Venom recognises the mistake, with an explanation, the fix, and the command to run if there is one;
- the stack, newest frame first. Frames from your project are open, with the surrounding source lines and the failing line highlighted. Frames from Venom, its packages and Python's own libraries are folded into a "framework frames" line you can expand;
- the request's headers, with `Cookie`, `Authorization`, `Proxy-Authorization`, `X-CSRF-TOKEN`, `X-XSRF-TOKEN` and `X-Api-Key` shown as `(hidden)`;
- the exception that caused it, when the exception was raised while handling another one.

For example, a route that queries a table before its migration has run:

```python
from venom import DB, Route

Route.get('/posts', lambda: DB.select('select * from posts'))
```

renders a page headed "The table does not exist yet", which explains that tables come from migrations, suggests creating one with `venom make:model Post --migration`, and offers the command:

```shell
venom migrate
```

<a name="json-errors"></a>
### JSON Errors

A request that sends `Accept: application/json`, and any request to a route in `routes/api.py` or to a URL under `/api`, receives the same information as JSON, with status 500:

```json
{
    "message": "no such table: posts
  SQL: select * from posts
  Bindings: []",
    "exception": "venomorm.exceptions.QueryException",
    "file": "routes/web.py",
    "line": 3,
    "trace": [
        {"file": "starlette/middleware/errors.py", "line": 164, "function": "__call__", "application": false},
        ...
        {"file": "routes/web.py", "line": 3, "function": "<lambda>", "application": true}
    ],
    "solution": {
        "title": "The table does not exist yet",
        "explanation": "The query asked the database for a table it does not have. ...",
        "fix": "Run the migrations. ...",
        "command": "venom migrate",
        "docs": null
    }
}
```

The trace runs from the oldest frame to the newest, and `application` marks the frames that belong to your project; `file` and `line` point at the newest of those. The `solution` key is present only when Venom recognised the error.

<a name="built-in-solutions"></a>
### Built-in Solutions

Venom recognises the mistakes beginners make most often. Among them:

| What happened | The page suggests |
|---|---|
| An import of `app.`, `routes.`, `database.` or `config.` found no file | checking the spelling and capitals of the import, and using the generators |
| A package is not installed | `python -m pip install <package>` in the project's environment |
| The table does not exist | `venom migrate` |
| The column does not exist | a new migration, and `venom migrate:status` |
| An attribute is not fillable | adding it to the model's `fillable` list |
| A relationship is not declared on the model | declaring it, and matching the name used in `with_()` and `load()` |
| A model has no such attribute | checking the column name or declaring the relationship |
| A view file was not found | creating it, `venom make:view posts.index` |
| A Fang template has an error | the usual causes: a missing `@endif` or `@endforeach`, a variable the controller did not pass |
| An action is missing an argument | making the route's parameter names match the action's |
| `APP_KEY` is missing | `venom key:generate` |
| No database package is installed | `pip install "venom-framework[venomorm]"`, or a driver that needs no database |
| A model has no factory | `venom make:factory <Model>Factory` |
| A faked HTTP test made a real request | adding a pattern to `Http.fake()` |
| A remote server could not be reached | `Http.timeout()` and `Http.retry()` |
| The database could not be reached | checking the `DB_*` settings in `.env` |
| A unique column got a duplicate value | validating with `Rule.unique(...)` first |
| A validation exception escaped a command or job | catching it and reading `error.errors()` |
| A key was not in a dict | `.get(key, default)`, or `request.input()` |
| A function kept calling itself | breaking the loop, or `saveQuietly()` in model events |

<a name="teaching-your-own-exceptions"></a>
## Teaching Your Own Exceptions

<a name="explanations-on-the-exception"></a>
### Explanations on the Exception

An exception class can teach on its own. Give it an `explanation` and a `solution`, and optionally a `title`, a `command` and a `docsUrl`:

```python
class InvoiceAlreadyPaid(Exception):
    title = 'The invoice is already paid'
    explanation = 'An invoice can only be charged once, and this one has a payment recorded against it.'
    solution = 'Check invoice.paid_at before charging, or issue a new invoice for the extra amount.'
    command = None
    docsUrl = 'https://example.com/docs/billing#charging'
```

When it reaches the error page, the page shows your explanation and fix. The attributes may also be set per instance in `__init__`, so the text can mention the invoice's number.

<a name="registering-solutions"></a>
### Registering Solutions

For exceptions you do not own, such as one from a payment library, register a solution with `Solutions.register`. The first argument is a function that receives the exception and returns whether this solution applies:

```python
from venom import ServiceProvider, public
from venom.foundation.errors import Solutions
from payments import PaymentDeclined


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Solutions.register(
            lambda error: isinstance(error, PaymentDeclined),
            explanation='The card was declined by the payment provider.',
            solution='Ask the customer for another card, or retry with a smaller amount.',
            title='The payment was declined',
        )
```

`register` accepts `title`, `docsUrl` and `command` as keyword arguments. `explanation`, `solution`, `title` and `command` may be functions of the exception instead of strings, which lets the text use the error's details:

```python
Solutions.register(
    lambda error: isinstance(error, PaymentDeclined),
    explanation=lambda error: f'The provider declined the card with code {error.code}.',
    solution='Ask the customer for another card.',
    command=lambda error: f'venom payments:retry {error.paymentId}',
)
```

Your solutions are checked before the built-in ones, newest first, so you can also replace a built-in explanation with one that fits your team. A matcher that raises is skipped, so a broken matcher never hides the real error.

<a name="reporting-exceptions"></a>
## Reporting Exceptions

Every unhandled exception is written to your default [log channel](/docs/{{version}}/logging) at the `error` level, with the request's URL, its method and the full traceback:

```
[2026-12-09 10:15:02] local.ERROR: RuntimeError: kaboom {"exception": "Traceback (most recent call last): ...", "url": "http://localhost:8000/boom", "method": "GET"}
```

This happens whether `APP_DEBUG` is on or off, so production errors are always in `storage/logs`. HTTP exceptions, validation failures and the other exceptions Venom [renders for you](#exceptions-venom-renders-for-you) are expected outcomes, not errors, and are not reported.

To report an exception you caught yourself, log it. Passing the exception as the message records its traceback:

```python
from venom import Log

try:
    chargeCard(order)
except PaymentDeclined as error:
    Log.warning(error, {'order': order.id})
    return back().withErrors({'card': 'Your card was declined.'})
```

<a name="http-exceptions"></a>
## HTTP Exceptions

Some exceptions describe an HTTP error code from the server. For example, this may be a "page not found" error (404), an "unauthorized error" (401), or even a developer generated 500 error.

<a name="the-abort-helpers"></a>
### The abort Helpers

In order to generate such a response from anywhere in your application, you may use the `abort` helper:

```python
from venom import abort

abort(404)
```

`abort` raises, so nothing after it runs. You may pass a message, and a dict of response headers:

```python
abort(403, 'You do not own this post.')

abort(503, 'Down for maintenance.', {'Retry-After': '3600'})
```

`abortIf` and `abortUnless` abort only when a condition holds, or does not:

```python
from venom import abortIf, abortUnless

abortIf(post.locked, 423, 'This post is locked.')

abortUnless(request.user().isAdmin, 403)
```

<a name="raising-an-httpexception"></a>
### Raising an HttpException

`abort` raises a `venom.HttpException`. You may raise one yourself, or use the `throw` helper, which reads more naturally to someone new to Python:

```python
from venom import HttpException, throw

throw(HttpException(422, 'That coupon has expired.'))
```

Subclass it for errors your application raises in several places:

```python
from venom import HttpException


class PaymentRequired(HttpException):
    def __init__(this, message='Upgrade your plan to use this feature.'):
        super().__init__(402, message)
```

An `HttpException` has `status`, `message` and `headers` attributes. When you give no message, the message is the status's standard text:

| Status | Text |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 410 | Gone |
| 419 | Page Expired |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Server Error |
| 503 | Service Unavailable |

<a name="how-http-exceptions-are-rendered"></a>
### How HTTP Exceptions Are Rendered

A request that expects JSON (`request.expectsJson()`), which includes every request to a [route in `routes/api.py`](/docs/{{version}}/routing#api-routes-answer-in-json), receives the message with the exception's status:

```json
{"message": "You do not own this post."}
```

A browser receives a small, centred HTML page with the status, its standard text and your message. The exception's headers are added to either response.

> [!NOTE]
> Laravel renders `resources/views/errors/404.blade.php` when it exists. Venom's HTTP error pages are built in and cannot be replaced by a view yet.

<a name="not-found-responses"></a>
## Not Found Responses

<a name="missing-routes"></a>
### Missing Routes

A URL that matches no route answers `404 Not Found`, as JSON (`{"message": "Not Found"}`) when the request asks for it or the URL is under `/api`. A URL that matches a route but not its HTTP verb answers `405 Method Not Allowed`. To answer unmatched URLs with your own page, define a [fallback route](/docs/{{version}}/routing#fallback-routes).

<a name="missing-records"></a>
### Missing Records

[Route model binding](/docs/{{version}}/routing#route-model-binding) answers 404 when no record matches the URL, by raising `venom.http.exceptions.RecordNotFoundException`. So does VenomORM's `findOrFail` and `firstOrFail` inside an action:

```python
@public
def show(this, id):
    post = Post.findOrFail(id)   # a 404 page when there is no such post
    return view('posts.show', {'post': post})
```

With `APP_DEBUG` on, the 404 response carries the exception's message, for example `No query results for model [Post] 42`, so you can see which lookup failed. In production it says only `Not Found`.

You can raise the binding exception yourself. It takes the model's name and the value that was looked up:

```python
from venom.http.exceptions import RecordNotFoundException

raise RecordNotFoundException('Invoice', number)
```

<a name="registering-not-found-exceptions"></a>
### Registering "Not Found" Exceptions

Venom's core does not depend on an ORM, so it does not know in advance which exception means "no such record". A database package tells it with `NotFound.register`, and from then on that exception becomes a 404 wherever it is raised during a request. VenomORM's service provider registers `ModelNotFound` this way. A provider for another ORM does the same:

```python
from venom import ServiceProvider, public
from venom.http.exceptions import NotFound
import my_orm


class MyOrmServiceProvider(ServiceProvider):
    @public
    def register(this):
        NotFound.register(my_orm.DoesNotExist)
```

`register` accepts several exception classes at once. `NotFound.exceptions()` lists the registered ones, and `NotFound.matches(error)` tells you whether an exception is one of them.

<a name="exceptions-venom-renders-for-you"></a>
## Exceptions Venom Renders for You

These exceptions are turned into the response Laravel gives for them, both when an action raises them and when a middleware does:

| Exception | Browser | JSON client |
|---|---|---|
| `ValidationException` | redirect back, with the errors and old input flashed | 422, `{"message": ..., "errors": {...}}` |
| `AuthenticationException` | redirect to the login page, remembering the intended URL (401 when no login page is set) | 401, `{"message": "Unauthenticated."}` |
| `AuthorizationException` | 403 page | 403, `{"message": ...}` |
| `TokenMismatchException` (CSRF) | 419 page | 419, `{"message": "CSRF token mismatch."}` |
| `ThrottleRequestsException` | 429 page, with `Retry-After` | 429, `{"message": "Too Many Attempts."}` |
| `HttpException` and its subclasses | the status page | `{"message": ...}` with the status |
| a registered "not found" exception | 404 | 404, `{"message": "Not Found"}` |

A request to a route in `routes/api.py` always gets the JSON column, whatever headers it sent. See [API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

Anything else is reported and becomes a 500. See [validation](/docs/{{version}}/validation), [authentication](/docs/{{version}}/authentication), [authorization](/docs/{{version}}/authorization) and [CSRF protection](/docs/{{version}}/csrf).
