# HTTP Client

- [Introduction](#introduction)
- [Making Requests](#making-requests)
    - [The Response Object](#the-response-object)
    - [Request Data](#request-data)
    - [Headers](#headers)
    - [Authentication](#authentication)
    - [Timeout](#timeout)
    - [Retries](#retries)
    - [Error Handling](#error-handling)
    - [Request and Response Middleware](#request-and-response-middleware)
    - [Client Options](#client-options)
    - [Conditional Options](#conditional-options)
- [Concurrent Requests](#concurrent-requests)
- [Macros](#macros)
- [Testing](#testing)
    - [Faking Responses](#faking-responses)
    - [Faking Response Sequences](#faking-response-sequences)
    - [Fake Callback](#fake-callback)
    - [Faking Connection Exceptions](#faking-connection-exceptions)
    - [Preventing Stray Requests](#preventing-stray-requests)
    - [Inspecting Requests](#inspecting-requests)
    - [Recording Requests and Responses](#recording-requests-and-responses)
    - [Resetting the Client Between Tests](#resetting-the-client-between-tests)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Venom provides an expressive, minimal API for making outgoing HTTP requests, allowing you to quickly communicate with other web applications. Venom's wrapper focuses on the most common use cases and a wonderful developer experience, and it mirrors Laravel's `Http` facade method for method.

The client sends requests with [httpx](https://www.python-httpx.org) when that package is installed, and with Python's built-in `urllib` otherwise. You do not need to install anything to get started, and your code is the same either way.

<a name="making-requests"></a>
## Making Requests

To make requests, you may use the `head`, `get`, `post`, `put`, `patch`, `delete` and `options` methods provided by the `Http` facade. First, let's examine how to make a basic `GET` request to another URL:

```python
from venom import Http

response = Http.get('http://example.com')
```

```python async
from venom import Http

response = await Http.get('http://example.com')
```

The `get` method returns an instance of `venom.http.client.Response`, which provides a variety of methods that may be used to inspect the response. The [next section](#the-response-object) lists them.

Every option method (`withHeaders`, `withToken`, `timeout` and the rest) may be called directly on the `Http` facade. Each call starts a fresh pending request, so the options you chain apply only to the request that chain sends:

```python
response = Http.withToken(token).acceptJson().get('https://api.example.com/user')
```

If you would like a pending request you can configure step by step, `Http.createPendingRequest()` returns one. Every option method also returns the pending request, so a configured request may be kept and used for several calls:

```python
request = Http.createPendingRequest()
request.acceptJson()
request.withToken(token)

user = request.get('https://api.example.com/user')
repositories = request.get('https://api.example.com/user/repos')
```

<a name="the-response-object"></a>
### The Response Object

The response object offers these methods for reading the body and the status:

```python
response.body()            # the body as a string
response.text()            # the same as body()
response.content()         # the raw bytes
response.json()            # the decoded JSON body, or None when it is not JSON
response.json('data.0.name', 'default')
response.object()          # the same as json()
response.collect()         # the JSON body as a Collection
response.collect('data')
response.status()          # 200
response.reason()          # 'OK'
response.successful()      # 200 to 299
response.redirect()        # 300 to 399
response.failed()          # 400 and above
response.clientError()     # 400 to 499
response.serverError()     # 500 and above
response.header('Content-Type')
response.headers()
response.hasHeader('ETag')
response.cookies()         # {'session': 'abc'}
response.effectiveUri()    # the URL the request was sent to
response.onError(callback)
```

`json` accepts a key written in "dot" notation, so nested values are one call away. The response also supports Python's item access, so you may read a value of a JSON response directly on the response, and check for a key with `in`:

```python
name = Http.get('http://example.com/users/1')['name']

if 'email' in response:
    ...
```

Calling `str(response)` gives the body.

In addition to the general methods above, the following methods may be used to determine if the response has a given status code:

```python
response.ok()                    # 200 OK
response.created()               # 201 Created
response.accepted()              # 202 Accepted
response.noContent()             # 204 No Content
response.movedPermanently()      # 301 Moved Permanently
response.found()                 # 302 Found
response.badRequest()            # 400 Bad Request
response.unauthorized()          # 401 Unauthorized
response.paymentRequired()       # 402 Payment Required
response.forbidden()             # 403 Forbidden
response.notFound()              # 404 Not Found
response.requestTimeout()        # 408 Request Timeout
response.conflict()              # 409 Conflict
response.unprocessableEntity()   # 422 Unprocessable Entity
response.unprocessableContent()  # 422 Unprocessable Content
response.tooManyRequests()       # 429 Too Many Requests
```

<a name="uri-templates"></a>
#### URI Templates

The HTTP client also allows you to construct request URLs using URI templates. To define the URL parameters that can be expanded by your template, you may use the `withUrlParameters` method. A `{name}` placeholder is URL-encoded, while a `{+name}` placeholder is inserted as it is, which suits a base address:

```python
Http.withUrlParameters({
    'endpoint': 'https://venom.example.com',
    'page': 'docs',
    'version': '1.x',
    'topic': 'validation',
}).get('{+endpoint}/{page}/{version}/{topic}')
```

<a name="base-urls"></a>
#### Base URLs

When many requests go to the same service, give the pending request a base URL with `baseUrl`. Relative URLs are then appended to it, while a full URL is sent as it is:

```python
github = Http.baseUrl('https://api.github.com').acceptJson()

repositories = github.get('/users/ada/repos')
profile = github.get('users/ada')
```

<a name="request-data"></a>
### Request Data

Of course, it is common when making `POST`, `PUT` and `PATCH` requests to send additional data with your request, so these methods accept data as their second argument. By default, data will be sent using the `application/json` content type:

```python
response = Http.post('http://example.com/users', {
    'name': 'Steve',
    'role': 'Network Administrator',
})
```

```python async
response = await Http.post('http://example.com/users', {
    'name': 'Steve',
    'role': 'Network Administrator',
})
```

Dates are sent as ISO 8601 strings, and any object with a `toArray` method (a model, for example) is sent as the result of that method. `delete` and `options` accept data in the same way.

<a name="get-request-query-parameters"></a>
#### GET Request Query Parameters

When making `GET` requests, you may either append a query string to the URL directly or pass a dict of key and value pairs as the second argument to the `get` method. A list becomes a repeated parameter:

```python
response = Http.get('http://example.com/users', {
    'name': 'Taylor',
    'page': 1,
    'tags': ['a', 'b'],
})
```

The request above is sent to `http://example.com/users?name=Taylor&page=1&tags=a&tags=b`. Alternatively, the query string may be given as a string, or with the `withQueryParameters` method:

```python
Http.get('http://example.com/users', 'name=Taylor&page=1')

Http.withQueryParameters({
    'name': 'Taylor',
    'page': 1,
}).get('http://example.com/users')
```

<a name="sending-form-url-encoded-requests"></a>
#### Sending Form URL Encoded Requests

If you would like to send data using the `application/x-www-form-urlencoded` content type, you should call the `asForm` method before making your request. Nested dicts are written in the bracket form, `meta[city]=Lagos`:

```python
response = Http.asForm().post('http://example.com/users', {
    'name': 'Sara',
    'role': 'Privacy Consultant',
})
```

`asJson` switches a request back to JSON.

<a name="sending-a-raw-request-body"></a>
#### Sending a Raw Request Body

You may use the `withBody` method if you would like to provide a raw request body when making a request. The content type may be provided via the method's second argument, and it defaults to `application/json`:

```python
response = Http.withBody(
    '<user><name>Ada</name></user>', 'application/xml'
).post('http://example.com/users')
```

<a name="multi-part-requests"></a>
#### Multi-Part Requests

If you would like to send files as multi-part requests, you should call the `attach` method before making your request. This method accepts the name of the file and its contents. If needed, you may provide a third argument which will be considered the file's filename, and a fourth argument with the file's headers:

```python
response = Http.attach(
    'attachment', b'...image bytes...', 'photo.jpg', {'Content-Type': 'image/jpeg'}
).post('http://example.com/attachments')
```

The contents may be bytes, a string, an open file, or a `Path` to a file on disk, which is read for you. The name of the file becomes the filename unless you give one:

```python
from pathlib import Path

with open('photo.jpg', 'rb') as photo:
    response = Http.attach('attachment', photo).post('http://example.com/attachments')

response = Http.attach('attachment', Path('storage/app/photo.jpg')).post('http://example.com/attachments')
```

A string is always the contents, never a path, so text from a visitor cannot send a file of your server.

The data you pass to `post` is sent as ordinary form fields next to the files. When the request carries no file, `asMultipart` still sends the data as `multipart/form-data`.

<a name="headers"></a>
### Headers

Headers may be added to requests using the `withHeaders` method. This `withHeaders` method accepts a dict of key and value pairs:

```python
response = Http.withHeaders({
    'X-First': 'foo',
    'X-Second': 'bar',
}).post('http://example.com/users', {
    'name': 'Taylor',
})
```

`withHeader` adds a single header. You may use the `accept` method to specify the content type that your application is expecting in response to your request:

```python
response = Http.accept('application/json').get('http://example.com/users')
```

For convenience, you may use the `acceptJson` method to quickly specify that your application expects the `application/json` content type in response to your request:

```python
response = Http.acceptJson().get('http://example.com/users')
```

The `replaceHeaders` method replaces the headers you name, whatever their case, and leaves the rest alone. `withoutHeader` removes one, and `contentType` sets the `Content-Type` header:

```python
request = Http.withHeaders({
    'X-Original': 'foo',
    'X-Replacement': 'foo',
})

request.replaceHeaders({
    'X-Replacement': 'bar',
})

request.withoutHeader('X-Original')

request.post('http://example.com/users', {'name': 'Taylor'})
```

Every request sends a `User-Agent` of `Venom/1.0` unless you give another with `withUserAgent`. Cookies are sent with `withCookies`:

```python
response = Http.withUserAgent('Lydia/2.0').withCookies({
    'session': 'abc123',
}).get('http://example.com')
```

<a name="authentication"></a>
### Authentication

You may specify basic authentication credentials using the `withBasicAuth` method:

```python
response = Http.withBasicAuth('taylor@example.com', 'secret').post(...)
```

<a name="bearer-tokens"></a>
#### Bearer Tokens

If you would like to quickly add a bearer token to the request's `Authorization` header, you may use the `withToken` method:

```python
response = Http.withToken('token').post(...)
```

The token type defaults to `Bearer`. Pass a second argument to use another one, and call `withoutToken` to remove the header again:

```python
response = Http.withToken('token', 'Token').get(...)
```

<a name="timeout"></a>
### Timeout

The `timeout` method may be used to specify the maximum number of seconds to wait for a response. By default, the HTTP client will time out after 30 seconds:

```python
response = Http.timeout(3).get(...)
```

If the given timeout is exceeded, an instance of `venom.http.client.ConnectionException` will be raised.

You may specify the maximum number of seconds to wait while trying to connect to a server using the `connectTimeout` method:

```python
response = Http.connectTimeout(3).timeout(10).get(...)
```

> [!NOTE]
> `connectTimeout` is honored when httpx is installed. On the built-in `urllib` transport, the single `timeout` value covers the connection as well.

<a name="retries"></a>
### Retries

If you would like the HTTP client to automatically retry the request if a client or server error occurs, you may use the `retry` method. The `retry` method accepts the maximum number of times the request should be attempted and the number of milliseconds that Venom should wait in between attempts:

```python
response = Http.retry(3, 100).post(...)
```

```python async
response = await Http.retry(3, 100).post(...)
```

A request is retried when the server answers with a status of 400 or above, and when the server cannot be reached (a `ConnectionException`).

If you would like to manually calculate the number of milliseconds to sleep between attempts, you may pass a function as the second argument to the `retry` method. It receives the attempt number and the exception:

```python
response = Http.retry(3, lambda attempt, exception: attempt * 100).post(...)
```

For convenience, you may also provide a list as the first argument to the `retry` method. This list will be used to determine how many milliseconds to sleep between subsequent attempts:

```python
response = Http.retry([100, 200]).post(...)
```

The request above is attempted three times: once, then again after 100 milliseconds, then again after 200.

If needed, you may pass a third argument to the `retry` method. The third argument should be a callable that determines if the retries should actually be attempted. It receives the exception and the pending request. For example, you may wish to only retry the request if the initial request encounters a `ConnectionException`:

```python
from venom.http.client import ConnectionException

response = Http.retry(3, 100, lambda exception, request: isinstance(exception, ConnectionException)).post(...)
```

The exception is a `ConnectionException` when the server could not be reached, and a `RequestException` when it answered with an error. A `RequestException` carries the response:

```python
from venom.http.client import RequestException

response = Http.retry(3, 100, lambda exception, request: (
    isinstance(exception, RequestException) and exception.response.status() == 503
)).get(...)
```

If all of the requests fail, a `venom.http.client.RequestException` will be raised. If you would like to disable this behavior, you may provide a `throw` argument with a value of `False`. When disabled, the last response received by the client will be returned after all retries have been attempted:

```python
response = Http.retry(3, 100, throw=False).post(...)
```

> [!WARNING]
> If all of the requests fail because of a connection issue, a `venom.http.client.ConnectionException` will still be raised even when the `throw` argument is set to `False`.

<a name="error-handling"></a>
### Error Handling

Unlike some HTTP libraries, Venom's HTTP client does not raise exceptions on client or server errors (`400` and `500` level responses from servers). You may determine if one of these errors was returned using the `successful`, `clientError` or `serverError` methods:

```python
# Determine if the status code is >= 200 and < 300...
response.successful()

# Determine if the status code is >= 400...
response.failed()

# Determine if the response has a 400 level status code...
response.clientError()

# Determine if the response has a 500 level status code...
response.serverError()

# Immediately execute the given callback if there was a client or server error...
response.onError(lambda response: report(response.status()))
```

<a name="throwing-exceptions"></a>
#### Throwing Exceptions

If you have a response instance and would like to raise an instance of `venom.http.client.RequestException` if the response status code indicates a client or server error, you may use the `throw` or `throwIf` methods:

```python
response = Http.post(...)

# Raise an exception if a client or server error occurred...
response.throw()

# Raise an exception if an error occurred and the given condition is true...
response.throwIf(condition)

# Raise an exception if an error occurred and the given function returns True...
response.throwIf(lambda response: True)

# Raise an exception if an error occurred and the given condition is false...
response.throwUnless(condition)

# Raise an exception if an error occurred and the given function returns False...
response.throwUnless(lambda response: False)

# Raise an exception if the response has a specific status code...
response.throwIfStatus(403)

# Raise an exception unless the response has a specific status code...
response.throwUnlessStatus(200)

# Raise an exception if the response has a 400 level status code...
response.throwIfClientError()

# Raise an exception if the response has a 500 level status code...
response.throwIfServerError()

return response['user']['id']
```

`throwIfStatus` and `throwUnlessStatus` also accept a function that receives the status code, such as `lambda status: status >= 500`.

The `venom.http.client.RequestException` instance has a public `response` attribute which will allow you to inspect the returned response. `response.toException()` gives the same exception without raising it, or `None` when the request succeeded.

The `throw` method returns the response instance if no error occurred, allowing you to chain other operations onto the `throw` method:

```python
return Http.post(...).throw().json()
```

```python async
return (await Http.post(...)).throw().json()
```

If you would like to perform some additional logic before the exception is raised, you may pass a function to the `throw` method. The exception will be raised automatically after the function is invoked, so you do not need to re-raise the exception from within it:

```python
return Http.post(...).throw(lambda response, exception: report(exception)).json()
```

To raise before the response is even returned, call `throw_` on the pending request. `throwIf` and `throwUnless` on the pending request do the same when a condition holds:

```python
response = Http.throw_().get('http://example.com/users')

response = Http.throwIf(config('app.debug')).get('http://example.com/users')
```

> [!NOTE]
> The pending request's method is `throw_`, with a trailing underscore, because `throw` is already the response's method and the two would be easy to confuse. It accepts the same optional callback as the response's `throw`.

<a name="connection-exceptions"></a>
#### Connection Exceptions

When the server cannot be reached at all (the host does not resolve, the connection is refused, or the request times out), there is no response to inspect, so the client raises a `venom.http.client.ConnectionException` instead:

```python
from venom.http.client import ConnectionException

try:
    response = Http.timeout(5).get('https://api.example.com/rates')
except ConnectionException:
    response = None
```

```python async
from venom.http.client import ConnectionException

try:
    response = await Http.timeout(5).get('https://api.example.com/rates')
except ConnectionException:
    response = None
```

<a name="request-and-response-middleware"></a>
### Request and Response Middleware

You may manipulate the outgoing request or inspect the incoming response with middleware. To inspect or change the outgoing request, register a function via the `withRequestMiddleware` method. It receives the `venom.http.client.Request` about to be sent and returns it:

```python
def signRequest(request):
    request.headersMap['X-Signature'] = sign(request.body())
    return request

response = Http.withRequestMiddleware(signRequest).get('http://example.com')
```

Likewise, you can inspect the incoming HTTP response by registering a function via the `withResponseMiddleware` method:

```python
def logStatus(response):
    Log.info('Answered ' + str(response.status()))
    return response

response = Http.withResponseMiddleware(logStatus).get('http://example.com')
```

A middleware that returns `None` leaves the request or response as it was. For full control, `withMiddleware` takes a function that receives the request and the next handler, and returns a response:

```python
import time


def timed(request, next):
    started = time.monotonic()
    response = next(request)
    Log.info(f'{request.url()} took {time.monotonic() - started:.2f}s')
    return response

response = Http.withMiddleware(timed).get('http://example.com')
```

The `beforeSending` method registers a function that runs just before each request is sent. It receives the request and the dict of options given to `withOptions`:

```python
Http.beforeSending(lambda request, options: Log.info('Sending ' + request.url())).get(...)
```

<a name="global-middleware"></a>
#### Global Middleware

Sometimes, you may want to register a middleware that applies to every outgoing request and incoming response. To accomplish this, you may use the `globalRequestMiddleware`, `globalResponseMiddleware` and `globalMiddleware` methods. Typically, these methods should be invoked in the `boot` method of your application's `AppServiceProvider`:

```python
from venom import Http, ServiceProvider, public


def addUserAgent(request):
    request.headersMap['User-Agent'] = 'Example Application/1.0'
    return request


def logStatus(response):
    Log.info('Answered ' + str(response.status()))
    return response


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Http.globalRequestMiddleware(addUserAgent)

        Http.globalResponseMiddleware(logStatus)
```

<a name="client-options"></a>
### Client Options

You may specify additional request options using the `withOptions` method. It accepts a dict of options. Venom understands `verify` (`False`, or the path of a CA bundle), `timeout` (seconds), `allow_redirects` (a boolean) and `proxy` (a proxy URL):

```python
response = Http.withOptions({
    'proxy': 'http://proxy.example.com:8080',
    'verify': 'certs/company-ca.pem',
}).get('http://example.com/test')
```

The common options also have methods of their own:

```python
Http.withoutVerifying().get(...)     # skip TLS certificate checks
Http.withoutRedirecting().get(...)   # return 3xx responses instead of following them
```

To save the body of a response to a file as well, give the path to `sinkTo`:

```python
Http.sinkTo('storage/app/report.pdf').get('https://example.com/report.pdf')
```

<a name="global-options"></a>
#### Global Options

To configure default options for every outgoing request, you may utilize the `globalOptions` method. Typically, this method should be invoked from the `boot` method of your application's `AppServiceProvider`. It accepts a dict of options, or a function that receives each new pending request and configures it:

```python
from venom import Http, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Http.globalOptions({
            'allow_redirects': False,
        })

        Http.globalOptions(lambda request: request.timeout(10).acceptJson())
```

<a name="conditional-options"></a>
### Conditional Options

The `when` and `unless` methods apply options only when a condition holds. The function receives the pending request, and an optional third argument runs when the condition does not hold:

```python
from venom import Http, config

response = Http.when(
    config('services.github.token'),
    lambda request: request.withToken(config('services.github.token')),
).get('https://api.github.com/user')
```

<a name="concurrent-requests"></a>
## Concurrent Requests

Sometimes, you may wish to make multiple HTTP requests concurrently. In other words, you want several requests to be dispatched at the same time instead of issuing the requests sequentially. This can lead to substantial performance improvements when interacting with slow HTTP APIs.

Thankfully, you may accomplish this using the `pool` method. The `pool` method accepts a function which receives a `venom.http.client.Pool` instance, allowing you to easily add requests to the request pool for dispatching:

```python
from venom import Http

responses = Http.pool(lambda pool: [
    pool.get('http://localhost/first'),
    pool.get('http://localhost/second'),
    pool.get('http://localhost/third'),
])

return responses[0].ok() and responses[1].ok() and responses[2].ok()
```

```python async
from venom import Http

responses = await Http.pool(lambda pool: [
    pool.get('http://localhost/first'),
    pool.get('http://localhost/second'),
    pool.get('http://localhost/third'),
])

return responses[0].ok() and responses[1].ok() and responses[2].ok()
```

As you can see, each response instance can be accessed based on the order it was added to the pool. If you wish, you can name the requests using the `as_` method, which allows you to access the corresponding responses by name:

```python
responses = Http.pool(lambda pool: [
    pool.as_('first').get('http://localhost/first'),
    pool.as_('second').get('http://localhost/second'),
    pool.as_('third').get('http://localhost/third'),
])

return responses['first'].ok()
```

Every option method is available inside the pool, so each request may be configured on its own. Call the options before the verb:

```python
responses = Http.pool(lambda pool: [
    pool.as_('github').withToken(githubToken).get('https://api.github.com/user'),
    pool.as_('weather').timeout(3).get('https://weather.example.com/today'),
])
```

The requests run on separate threads, and `pool` returns once all of them have finished. A request that raises does not stop the others: its exception (a `ConnectionException`, or a `RequestException` from `throw_`) is placed in the results instead of a response, so check before you use it:

```python
from venom.http.client import Response

for name, result in responses.items():
    if not isinstance(result, Response):
        report(result)
```

> [!NOTE]
> Laravel's method is `as`. Python reserves the word `as`, so Venom's is `as_`.

<a name="macros"></a>
## Macros

The Venom HTTP client allows you to define "macros", which can serve as a fluent, expressive mechanism to configure common request paths and headers when interacting with services throughout your application. To get started, you may define the macro within the `boot` method of your application's `AppServiceProvider`. The function receives the pending request, followed by any arguments the macro is called with:

```python
from venom import Http, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Http.macro('github', lambda request: request.withHeaders({
            'X-Example': 'example',
        }).baseUrl('https://api.github.com'))
```

Once your macro has been configured, you may invoke it on any pending request to create a request with the specified configuration:

```python
response = Http.createPendingRequest().github().get('/')

response = Http.acceptJson().github().get('/users/ada')
```

If the macro's function returns nothing, the pending request itself is returned, so the chain carries on.

> [!NOTE]
> In Laravel, `Http::github()` works on the facade itself. In Venom, a macro is called on a pending request, so start the chain with `Http.createPendingRequest()` or with any option method.

<a name="testing"></a>
## Testing

Many Venom services provide functionality to help you easily and expressively write tests, and Venom's HTTP client is no exception. The `Http` facade's `fake` method allows you to instruct the HTTP client to return stubbed or dummy responses when requests are made.

<a name="faking-responses"></a>
### Faking Responses

For example, to instruct the HTTP client to return empty, `200` status code responses for every request, you may call the `fake` method with no arguments:

```python
from venom import Http

Http.fake()

response = Http.post(...)
```

<a name="faking-specific-urls"></a>
#### Faking Specific URLs

Alternatively, you may pass a dict to the `fake` method. The dict's keys should represent URL patterns that you wish to fake and their associated responses. The `*` character may be used as a wildcard character. You may use the `Http` facade's `response` method to construct stub responses for these endpoints. It takes a body, a status and a dict of headers:

```python
Http.fake({
    # Stub a JSON response for GitHub endpoints...
    'github.com/*': Http.response({'foo': 'bar'}, 200, {'Headers': 'Value'}),

    # Stub a string response for Google endpoints...
    'google.com/*': Http.response('Hello World', 200, {'Headers': 'Value'}),
})
```

A dict or a list body is encoded as JSON and given the `application/json` content type. A pattern may be written with or without the scheme, and it is matched with or without the query string. A pattern with no wildcard, such as `'github.com'`, matches that address and every path below it.

If you would like to specify a fallback URL pattern that will stub all unmatched URLs, you may use a single `*` character:

```python
Http.fake({
    # Stub a JSON response for GitHub endpoints...
    'github.com/*': Http.response({'foo': 'bar'}, 200, {'Headers': 'Value'}),

    # Stub a string response for all other endpoints...
    '*': Http.response('Hello World', 200, {'Headers': 'Value'}),
})
```

For convenience, simple string, dict and list responses may be generated by providing them as the response value:

```python
Http.fake({
    'google.com/*': 'Hello World',
    'github.com/*': {'foo': 'bar'},
})
```

Patterns are checked in the order they were registered, and the first one that matches answers. This also holds across several calls to `fake`: a pattern registered earlier wins over one registered later.

Requests to URLs that match no pattern are sent over the network as usual. To stop that, [prevent stray requests](#preventing-stray-requests).

<a name="faking-response-sequences"></a>
### Faking Response Sequences

Sometimes you may need to specify that a single URL should return a series of fake responses in a specific order. You may accomplish this using the `Http.sequence` method to build the responses:

```python
Http.fake({
    # Stub a series of responses for GitHub endpoints...
    'github.com/*': Http.sequence()
        .push('Hello World', 200)
        .push({'foo': 'bar'}, 200)
        .pushStatus(404),
})
```

`push` takes a body, a status and headers. `pushStatus` pushes an empty body with the given status, `pushFile` pushes the contents of a file, and `pushResponse` pushes a response made with `Http.response`:

```python
Http.sequence().pushFile('tests/fixtures/user.json').pushResponse(Http.response('', 204))
```

When all the responses in a response sequence have been consumed, any further requests will cause the response sequence to raise a `venom.http.client.HttpClientException`. If you would like to specify a default response that should be returned when a sequence is empty, you may use the `whenEmpty` method:

```python
Http.fake({
    # Stub a series of responses for GitHub endpoints...
    'github.com/*': Http.sequence()
        .push('Hello World', 200)
        .push({'foo': 'bar'}, 200)
        .whenEmpty(Http.response()),
})
```

`dontFailWhenEmpty` does the same with an empty `200` response, and `isEmpty` tells you whether every response has been used.

If you would like to fake a sequence of responses but do not need to specify a specific URL pattern that should be faked, you may use the `Http.fakeSequence` method:

```python
(Http.fakeSequence()
    .push('Hello World', 200)
    .whenEmpty(Http.response()))
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

`fakeSequence` also accepts a URL pattern, such as `Http.fakeSequence('github.com/*')`.

<a name="fake-callback"></a>
### Fake Callback

If you require more complicated logic to determine what responses to return for certain endpoints, you may pass a function to the `fake` method. This function will receive an instance of `venom.http.client.Request` and should return a response instance. Within your function, you may perform whatever logic is necessary to determine what type of response to return:

```python
Http.fake(lambda request: Http.response('Hello World', 200))
```

A function that returns `None` declines the request, and the next fake (or the network) handles it:

```python
Http.fake(lambda request: Http.response({'echo': request.url()}) if 'echo' in request.url() else None)
```

A function may also be the value of a URL pattern, which is handy for an endpoint that should answer differently from one call to the next:

```python
attempts = {'count': 0}


def flaky(request):
    attempts['count'] += 1
    return Http.response('busy', 503) if attempts['count'] < 3 else Http.response({'ok': True})


Http.fake({'payments.example.com/*': flaky})
```

To fake the response of a single request rather than every request, give the function to the pending request's `stub` method:

```python
response = Http.stub(lambda request: Http.response('stubbed')).get('https://example.com/')
```

<a name="faking-connection-exceptions"></a>
### Faking Connection Exceptions

Sometimes you may need to test your application's behavior if the HTTP client encounters a `venom.http.client.ConnectionException` when attempting to make a request. You can instruct the HTTP client to raise a connection exception using the `failedConnection` method:

```python
Http.fake({
    'github.com/*': Http.failedConnection(),
})
```

`failedConnection` accepts an optional message for the exception. A failed connection may also be pushed into a sequence with `pushResponse(Http.failedConnection())`.

<a name="preventing-stray-requests"></a>
### Preventing Stray Requests

If you would like to ensure that all requests sent via the HTTP client have been faked throughout your individual test or complete test suite, you can call the `preventStrayRequests` method. After calling this method, any requests that do not have a corresponding fake response will raise a `venom.http.client.StrayRequestException` rather than making the actual HTTP request:

```python
from venom import Http

Http.preventStrayRequests()

Http.fake({
    'github.com/*': Http.response('ok'),
})

# An "ok" response is returned...
Http.get('https://github.com/venom/framework')

# A StrayRequestException is raised...
Http.get('https://venom.example.com/')
```

`Http.allowStrayRequests()` lets unmatched requests reach the network again.

<a name="inspecting-requests"></a>
### Inspecting Requests

When faking responses, you may occasionally wish to inspect the requests the client receives in order to make sure your application is sending the correct data or headers. You may accomplish this by calling the `Http.assertSent` method after calling `Http.fake`.

The `assertSent` method accepts a function which will receive a `venom.http.client.Request` instance and should return a boolean value indicating if the request matches your expectations. In order for the test to pass, at least one request must have been issued matching the given expectations:

```python
from venom import Http

Http.fake()

Http.withHeaders({
    'X-First': 'foo',
}).post('http://example.com/users', {
    'name': 'Taylor',
    'role': 'Developer',
})

Http.assertSent(lambda request: (
    request.hasHeader('X-First', 'foo')
    and request.url() == 'http://example.com/users'
    and request['name'] == 'Taylor'
    and request['role'] == 'Developer'
))
```

The request offers these methods:

```python
request.url()                  # the full URL, query string included
request.method()               # 'POST'
request.headers()
request.header('Content-Type')
request.hasHeader('X-First')
request.hasHeader('X-First', 'foo')
request.hasHeaders({'X-First': 'foo', 'Accept': 'application/json'})
request.hasHeaders(['X-First', 'Accept'])
request.body()                 # the raw body as a string
request.data()                 # the data that was sent (JSON or form)
request['name']                # one value of the data
'name' in request
request.isJson()
request.isForm()
request.isMultipart()
request.hasFile('avatar')
request.hasFile('avatar', b'...contents...', 'avatar.png')
```

The function may take a second argument, the response the fake returned:

```python
Http.assertSent(lambda request, response: response.status() == 500)
```

If needed, you may assert that a specific request was not sent using the `assertNotSent` method:

```python
Http.fake()

Http.post('http://example.com/users', {
    'name': 'Taylor',
    'role': 'Developer',
})

Http.assertNotSent(lambda request: request.url() == 'http://example.com/posts')
```

You may use the `assertSentCount` method to assert how many requests were "sent" during the test:

```python
Http.fake()

Http.assertSentCount(5)
```

Or, you may use the `assertNothingSent` method to assert that no requests were sent during the test:

```python
Http.fake()

Http.assertNothingSent()
```

The `assertSentInOrder` method asserts that exactly the given requests were sent, in that order, and no others. Each entry is either a full URL or a function:

```python
Http.assertSentInOrder([
    'https://api.example.com/token',
    lambda request: request.method() == 'POST' and request.url().endswith('/charges'),
])
```

<a name="recording-requests-and-responses"></a>
### Recording Requests and Responses

You may use the `recorded` method to gather all requests and their corresponding responses. The `recorded` method returns a list of tuples, each holding a `venom.http.client.Request` and a `venom.http.client.Response`:

```python
Http.fake({
    'https://venom.example.com/*': Http.response(status=500),
    'https://nova.example.com/*': Http.response(),
})

Http.get('https://venom.example.com/docs')
Http.get('https://nova.example.com/docs')

recorded = Http.recorded()

request, response = recorded[0]
```

Additionally, the `recorded` method accepts a function which will receive the request and the response, and may be used to filter request and response pairs based on your expectations:

```python
recorded = Http.recorded(lambda request, response: (
    'venom' not in request.url() and response.successful()
))
```

The response is `None` for a request that raised, such as a stray request or a failed connection.

Calling `fake` starts recording. To record requests that really go over the network, without faking them, call `Http.record()`.

<a name="resetting-the-client-between-tests"></a>
### Resetting the Client Between Tests

Fakes live on the `Http` facade, so they last until you remove them, from one test to the next. Call `Http.restore()` in your test's `tearDown` method to remove every fake, forget the recorded requests, and allow stray requests again:

```python
from venom import Http
from venom.testing import TestCase


class GithubTest(TestCase):
    def tearDown(this):
        Http.restore()
        super().tearDown()

    def test_the_profile_page_shows_the_github_bio(this):
        Http.fake({
            'api.github.com/*': Http.response({'bio': 'Building Venom'}, 200),
        })

        this.get('/profile/ada').assertOk().assertSee('Building Venom')

        Http.assertSent(lambda request: request.url().startswith('https://api.github.com'))
```

`restore` keeps macros and global middleware. `Http.newFactory()` replaces the client with a brand new one, which forgets those too.

Tests of code that retries should not wait for the delays. `Http.disableSleep()` skips the pause between attempts while still making every attempt:

```python
Http.disableSleep()

Http.fake({'payments.example.com/*': Http.sequence().pushStatus(503).push({'ok': True})})

assert Http.retry(3, 1000).get('https://payments.example.com/charge')['ok'] is True
```

<a name="async"></a>
## Async

In an `async def` controller, await the same calls with `Async` on the verb. The request is sent on `httpx.AsyncClient`, so the event loop keeps serving other requests while it waits. Options are chained as usual; only the last call is awaited:

```python
from venom import Http

response = await Http.withToken(token).timeout(5).get('https://api.example.com/users', {'page': 2})
created = await Http.acceptJson().post('https://api.example.com/users', {'name': 'Ada'})
```

`get`, `head`, `post`, `put`, `patch`, `delete`, `options` and `send` return the same `Response` as their sync forms. Retries wait with `asyncio.sleep`, and `Http.fake()`, `assertSent` and the other assertions see async requests too.

Awaited, `Http.pool` sends every request in the pool at the same time and returns the same dict as it does in sync code:

```python
responses = await Http.pool(lambda pool: [
    pool.as_('first').get('https://api.example.com/a'),
    pool.as_('second').get('https://api.example.com/b'),
])
```

Middleware works for async requests. An `async def` middleware receives a `next` that it awaits; a sync middleware runs on a worker thread, as it would for a sync request:

```python
from venom import Http, Log


async def timed(request, next):
    response = await next(request)
    Log.info(f'{request.url()} answered {response.status()}')
    return response

await Http.withMiddleware(timed).get(url)
```

> [!NOTE]
> httpx is installed with Venom, so the async client needs nothing extra. See [Async](/docs/{{version}}/async) for running Venom with async controllers.
