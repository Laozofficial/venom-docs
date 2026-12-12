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
    - [Report Callbacks](#report-callbacks)
    - [The report Helper](#the-report-helper)
    - [Exception Log Levels](#exception-log-levels)
    - [Exception Log Context](#exception-log-context)
    - [Ignoring Exceptions by Type](#ignoring-exceptions-by-type)
    - [Throttling Reported Exceptions](#throttling-reported-exceptions)
    - [Deduplicating Reported Exceptions](#deduplicating-reported-exceptions)
- [Rendering Exceptions](#rendering-exceptions)
    - [Render Callbacks](#render-callbacks)
    - [Reportable and Renderable Exceptions](#renderable-exceptions)
    - [Changing the Final Response](#changing-the-final-response)
    - [Input That Is Never Flashed](#input-that-is-never-flashed)
- [HTTP Exceptions](#http-exceptions)
    - [The abort Helpers](#the-abort-helpers)
    - [Raising an HttpException](#raising-an-httpexception)
    - [How HTTP Exceptions Are Rendered](#how-http-exceptions-are-rendered)
    - [Custom HTTP Error Pages](#custom-http-error-pages)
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

How exceptions are reported and rendered is configured in your application's `bootstrap/app.py` file, with the `withExceptions` method, as in Laravel 11. Your function receives the application's exception settings:

```python
from pathlib import Path

from venom import Application
from app.Exceptions import PaymentDeclined


def exceptions(exceptions):
    exceptions.dontReport([PaymentDeclined])


app = Application.configure(Path(__file__).resolve().parent.parent).withExceptions(exceptions).create()
```

The same object is `app.exceptions`, so a `bootstrap/app.py` that builds the application with `Application(...)` may call `app.exceptions.dontReport(...)` instead, and a [service provider](/docs/{{version}}/providers) may use `this.app.exceptions`.

<a name="the-error-page-that-teaches"></a>
## The Error Page That Teaches

<a name="what-the-page-shows"></a>
### What the Page Shows

With `APP_DEBUG` on, an unhandled exception renders a page with:

- the exception's class and message, a `500` badge with the request's method and URL, and the file, line and function in **your** code where it happened;
- a "Likely problem" box. When Venom recognises the mistake it holds an explanation, a line starting "How to fix it:", and the command to run if there is one. When it does not, the box points you at the line to start from;
- the stack, laid out as Laravel's error page is: the frames in a list on the left, newest first, and the source of the chosen frame on the right with the failing line marked. The newest frame in your own code is open when the page loads. Frames from Venom, its packages and Python's own libraries are folded into a "framework frames" line; expand it and any of them can be opened too;
- for an error inside a Fang template, a frame for the template itself, showing its own lines;
- the exceptions that led to this one, when it was raised while handling another;
- the request: its query string and its headers. `Cookie`, `Authorization`, `Proxy-Authorization`, `X-CSRF-TOKEN`, `X-XSRF-TOKEN` and `X-Api-Key` are shown as `(hidden)`, and so is the value of any query field whose name contains `password`, `secret`, `token`, `key`, `card`, `cvv` or `pin`, in the address as well.

The bar at the top shows the Python and Venom versions, switches the page between light and dark, and has a "Copy as Markdown" button that copies the error, the likely problem and the stack for pasting into an issue or a chat.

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
| A PHP function is called in a Fang template, such as `implode()` or `strlen()` | the Python to write in its place: `', '.join(items)`, `len(text)` |
| A Fang template has an error | the usual causes: a missing `@endif` or `@endforeach`, a variable the controller did not pass |
| An action is missing an argument | making the route's parameter names match the action's |
| `APP_KEY` is missing | `venom key:generate` |
| No database package is installed | `pip install -U venom-framework` (it brings VenomORM), check `dontDiscover`, or pick a driver that needs no database |
| A model has no factory | `venom make:factory <Model>Factory` |
| A faked HTTP test made a real request | adding a pattern to `Http.fake()` |
| A remote server could not be reached | `Http.timeout()` and `Http.retry()` |
| The database could not be reached | checking the `DB_*` settings in `.env` |
| A unique column got a duplicate value | validating with `Rule.unique(...)` first |
| A validation exception escaped a command or job | catching it and reading `error.errors()` |
| A key was not in a dict | `.get(key, default)`, or `request.input()` |
| A function kept calling itself | breaking the loop, or `saveQuietly()` in model events |
| A value that was expected is `None` | `findOrFail()` and `firstOrFail()`, or checking the value first |
| A name is not defined | checking the spelling and the import; in a view, passing it from the controller |
| Something was called that is not a function | removing the brackets, as in `page.items` |
| A function was called with the wrong arguments | comparing the call with the definition |
| An object has no such attribute | checking the spelling, and what the object really is with `dump()` |
| A list was read past its end | checking the length, or `collection.first()` |
| A file is missing, or a path was refused | `basePath()` and `storagePath()`, and write access to `storage/` |
| A number was divided by zero | checking for zero first |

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

When Venom recognises the error, the entry also carries a `likely_problem` key: the title of the solution and its fix, the same words the error page shows. A visitor in production sees none of it, so the log is where you read what probably went wrong.

This happens whether `APP_DEBUG` is on or off, so production errors are always in `storage/logs`. HTTP exceptions, validation failures and the other exceptions Venom [renders for you](#exceptions-venom-renders-for-you) are expected outcomes, not errors, and are not reported.

When a user is logged in, their id is added to the log context as `userId`.

<a name="report-callbacks"></a>
### Report Callbacks

Exception reporting is used to log exceptions or send them to an external service. If you need to report different types of exceptions in different ways, you may use the `report` method to register a function that should be executed when an exception of a given type needs to be reported. Venom will determine what type of exception the function reports by examining the type annotation of its first parameter:

```python
from app.Exceptions import InvalidOrderException


def reportInvalidOrder(error: InvalidOrderException):
    # ...
    pass


app = Application.configure(basePath).withExceptions(
    lambda exceptions: exceptions.report(reportInvalidOrder)).create()
```

A function without an annotation is called for every reported exception. A union annotation, such as `error: InvalidOrderException | PaymentDeclined`, matches each of its members.

When you register a custom exception reporting callback using the `report` method, Venom will still log the exception using the default logging configuration for the application. If you wish to stop the propagation of the exception to the default logging stack, you may use the `stop` method when defining your reporting callback or return `False` from the callback:

```python
def exceptions(exceptions):
    exceptions.report(reportInvalidOrder).stop()

    exceptions.report(lambda error: False)
```

Callbacks run in the order they were registered, and the first one that stops the exception also keeps the later callbacks from running.

<a name="the-report-helper"></a>
### The report Helper

Sometimes you may need to report an exception but continue handling the current request. The `report` helper function allows you to quickly report an exception without rendering an error page to the user:

```python
from venom import report


def isValid(value):
    try:
        # Validate the value...
        pass
    except Exception as error:
        report(error)
        return False
```

`report` goes through everything on this page: `dontReport`, report callbacks, levels, context and throttling all apply. `report_if` and `report_unless` report only when a condition holds, or does not. The condition may be a value or a function:

```python
from venom import report_if, report_unless

report_if(order.total < 0, ValueError('Negative order total.'))

report_unless(lambda: gateway.isHealthy(), RuntimeError('The payment gateway is down.'))
```

The [`rescue`](/docs/{{version}}/helpers#method-rescue) helper runs a function and reports any exception it raises. You may still log an exception yourself; passing it as the message records its traceback:

```python
from venom import Log

try:
    chargeCard(order)
except PaymentDeclined as error:
    Log.warning(error, {'order': order.id})
    return back().withErrors({'card': 'Your card was declined.'})
```

<a name="exception-log-levels"></a>
### Exception Log Levels

When messages are written to your application's [logs](/docs/{{version}}/logging), the messages are written at a specified log level, which indicates the severity or importance of the message being logged. Venom reports exceptions at the `error` level. You may configure the log level for a given exception type, and its subclasses, using the `level` method:

```python
from app.Exceptions import DatabaseDown


def exceptions(exceptions):
    exceptions.level(DatabaseDown, 'critical')
```

<a name="exception-log-context"></a>
### Exception Log Context

If available, Venom automatically adds the current user's ID to every exception's log message as contextual data. You may define your own global contextual data using the `context` method. Its function receives the exception, and the dict it returns will be included in every exception's log message written by your application:

```python
def exceptions(exceptions):
    exceptions.context(lambda error: {'tenant': currentTenantId()})
```

Sometimes it can be useful to add context unique to a particular exception. By defining a `context` method on one of your application's exceptions, you may specify any data relevant to that exception that should be added to the exception's log entry:

```python
class InvalidOrderException(Exception):
    def __init__(this, orderId):
        super().__init__('The order is invalid.')
        this.orderId = orderId

    def context(this):
        return {'orderId': this.orderId}
```

<a name="ignoring-exceptions-by-type"></a>
### Ignoring Exceptions by Type

When building your application, there will be some types of exceptions you never want to report. To ignore these exceptions, you may use the `dontReport` method. Any class provided to this method, and its subclasses, will never be reported; however, they may still have custom rendering logic:

```python
from app.Exceptions import InvalidOrderException


def exceptions(exceptions):
    exceptions.dontReport([InvalidOrderException])
```

Internally, Venom already ignores some types of errors for you, such as exceptions resulting from 404 HTTP errors or 419 HTTP responses generated by invalid CSRF tokens: every exception in [the table below](#exceptions-venom-renders-for-you). If you would like to instruct Venom to stop ignoring a given type of exception, you may use the `stopIgnoring` method:

```python
from venom.http.exceptions import HttpException


def exceptions(exceptions):
    exceptions.stopIgnoring(HttpException)
```

<a name="throttling-reported-exceptions"></a>
### Throttling Reported Exceptions

If your application reports a very large number of exceptions, you may want to throttle how many exceptions are actually logged or sent to your application's external error tracking service.

To take a random sample rate of exceptions, you may return a `Lottery` instance from the `throttle` method. Its function receives the exception:

```python
from venom import Lottery


def exceptions(exceptions):
    exceptions.throttle(lambda error: Lottery.odds(1, 1000))
```

It is also possible to conditionally sample based on the exception type. If you would like to only sample instances of a specific exception class, you may return a `Lottery` instance only for that class. Returning `None` means the exception is not throttled:

```python
from venom import Lottery
from app.Exceptions import ApiMonitoringException


def throttle(error):
    if isinstance(error, ApiMonitoringException):
        return Lottery.odds(1, 1000)
    return None


app = Application.configure(basePath).withExceptions(
    lambda exceptions: exceptions.throttle(throttle)).create()
```

You may also rate limit exceptions logged or sent to an external error tracking service by returning a `Limit` instance instead of a `Lottery`. This is useful if you want to protect against sudden bursts of exceptions flooding your logs, for example, when a third-party service used by your application is down:

```python
from venom import Limit


def throttle(error):
    if isinstance(error, BroadcastException):
        return Limit.perMinute(300)
    return None
```

By default, limits will use the exception's class as the rate limit key. You can customize this by specifying your own key using the `by` method on the `Limit`:

```python
def throttle(error):
    if isinstance(error, BroadcastException):
        return Limit.perMinute(300).by(str(error))
    return None
```

The counts are kept in your [cache](/docs/{{version}}/cache). A number between `0` and `1` works too, as the share of exceptions to report: `lambda error: 0.1` reports about one in ten.

<a name="deduplicating-reported-exceptions"></a>
### Deduplicating Reported Exceptions

If you use the `report` function throughout your application, you may occasionally report the same exception multiple times, creating duplicate entries in your logs. Venom reports the same exception instance only once, so a second `report(error)` for an exception that was already reported does nothing. Laravel turns this on with `dontReportDuplicates()`; Venom accepts the call too, so code written for Laravel keeps its meaning:

```python
def exceptions(exceptions):
    exceptions.dontReportDuplicates()
```

<a name="rendering-exceptions"></a>
## Rendering Exceptions

<a name="render-callbacks"></a>
### Render Callbacks

By default, Venom will convert exceptions into an HTTP response for you, as described on the rest of this page. However, you are free to register a custom rendering function for exceptions of a given type. You may accomplish this by using the `render` method.

The function passed to the `render` method receives the exception and the request, and should return a response. As with report callbacks, Venom determines which exceptions it renders from the type annotation of its first parameter. Anything an action may return works: a [response](/docs/{{version}}/responses), a string, a dict, or a tuple with a status:

```python
from venom import response
from app.Exceptions import InvalidOrderException


def renderInvalidOrder(error: InvalidOrderException, request):
    return response().view('errors.invalid-order', {}, 500)


app = Application.configure(basePath).withExceptions(
    lambda exceptions: exceptions.render(renderInvalidOrder)).create()
```

You may also use the `render` method to override the rendering behavior for built-in Venom exceptions such as `HttpException`. If the function given to the `render` method does not return a value, Venom's default exception rendering will be utilized:

```python
from venom.http.exceptions import HttpException


def renderApiErrors(error: HttpException, request):
    if request.is_('api/*'):
        return {'message': 'Record not found.'}, 404
    return None
```

A rendered exception is still [reported](#reporting-exceptions), unless it is ignored.

<a name="renderable-exceptions"></a>
### Reportable and Renderable Exceptions

Instead of defining custom reporting and rendering behavior in your application's `bootstrap/app.py` file, you may define `report` and `render` methods directly on your application's exceptions. When these methods exist, they will automatically be called by the framework, before any callbacks:

```python
from venom import response


class InvalidOrderException(Exception):
    def report(this):
        # Report the exception...
        pass

    def render(this, request):
        return response().view('errors.invalid-order', {}, 500)
```

If your `report` method returns `False`, the exception will also be written to the log; otherwise the method has handled it. If your `render` method returns `None`, the render callbacks and Venom's default rendering are used.

<a name="changing-the-final-response"></a>
### Changing the Final Response

The `respond` method lets you change any response an exception was rendered into, including Venom's own error pages. Its function receives the response, the exception and the request. Return a response to use it, or `None` to keep the one you were given:

```python
def addSupportHeader(response, error, request):
    response.headers['X-Support'] = 'support@example.com'
    return response


app = Application.configure(basePath).withExceptions(
    lambda exceptions: exceptions.respond(addSupportHeader)).create()
```

<a name="input-that-is-never-flashed"></a>
### Input That Is Never Flashed

When validation fails, Venom redirects back and flashes the request's input, so the form can show it again. A few fields are never flashed: `current_password`, `password` and `password_confirmation`. The `dontFlash` method adds your own:

```python
def exceptions(exceptions):
    exceptions.dontFlash(['card_number', 'cvv'])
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

<a name="custom-http-error-pages"></a>
### Custom HTTP Error Pages

As in Laravel, you may give a status code a page of your own. Create a view named after the status in `resources/views/errors`, and Venom renders it in place of the built-in page: `resources/views/errors/404.fang.html` for a 404, `500.fang.html` for the 500 page visitors see when `APP_DEBUG` is off, `403.fang.html`, `419.fang.html`, `503.fang.html` and so on.

```fang
@extends('layouts.app')

@section('content')
    <h1>{{ $status }}</h1>
    <p>{{ $message }}</p>
    <a href="/">Back to the home page</a>
@endsection
```

The view receives four values:

| Variable | Holds |
| --- | --- |
| `$status` | the status code, such as `404` |
| `$title` | the status's standard words, such as `Not Found` |
| `$message` | the exception's message, or the standard words when it has none |
| `$exception` | the exception, when there is one |

A client that asks for JSON still gets JSON. With `APP_DEBUG` on, an unhandled exception still shows the developer's error page, so your `500` view is only seen in production.

> [!NOTE]
> If the error view itself fails, Venom falls back to the built-in page, so one error never turns into another. Keep the `500` view simple: when the database is what failed, a layout that reads from the database fails with it.

For anything beyond a page per status, register a [render callback](#render-callbacks) for `HttpException`.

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

Anything else is reported and becomes a 500, unless a [render callback](#render-callbacks) answers it. See [validation](/docs/{{version}}/validation), [authentication](/docs/{{version}}/authentication), [authorization](/docs/{{version}}/authorization) and [CSRF protection](/docs/{{version}}/csrf).
