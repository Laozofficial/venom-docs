# Rate Limiting

- [Introduction](#introduction)
    - [Cache Configuration](#cache-configuration)
- [Basic Usage](#basic-usage)
    - [Manually Incrementing Attempts](#manually-incrementing-attempts)
    - [Determining Limiter Availability](#determining-limiter-availability)
    - [Clearing Attempts](#clearing-attempts)
- [Rate Limiting Routes](#rate-limiting-routes)
    - [The Throttle Middleware](#the-throttle-middleware)
    - [Named Rate Limiters](#named-rate-limiters)
    - [Rate Limit Headers](#rate-limit-headers)

<a name="introduction"></a>
## Introduction

Venom includes a simple to use rate limiting abstraction which, in conjunction with your application's [cache](/docs/{{version}}/cache), provides an easy way to limit any action during a specified window of time.

> [!NOTE]
> If you are interested in rate limiting incoming HTTP requests, the [throttle middleware](#rate-limiting-routes) is built on the same rate limiter, and the [routing documentation](/docs/{{version}}/routing#rate-limiting) shows it in a route file.

<a name="cache-configuration"></a>
### Cache Configuration

The rate limiter keeps its counters in your application's default cache store, the `default` key of your `config/cache.py` file. Because the counters must be shared by every worker process that serves your application, a store that all of them can reach, such as `redis` or `database`, is the right choice in production. The `array` store keeps its data in the memory of one process, which suits tests.

If the rate limiter should use a different store than the rest of your application, give the `RateLimiter` a function that returns that store, typically in the `boot` method of your `AppServiceProvider`:

```python
from venom import Cache, RateLimiter, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        RateLimiter.cacheResolver = lambda: Cache.store('redis')
```

> [!NOTE]
> Laravel chooses the store with a `limiter` key in `config/cache.php`. Venom has no such key; `RateLimiter.cacheResolver` does the same job.

<a name="basic-usage"></a>
## Basic Usage

The `RateLimiter` class, imported from `venom`, may be used to interact with the rate limiter. The simplest method offered by the rate limiter is the `attempt` method, which rate limits a given function for a given number of seconds.

The `attempt` method returns `False` when the function has no remaining attempts available; otherwise, the `attempt` method will return the function's result, or `True` when the function returns nothing. The first argument accepted by the `attempt` method is a rate limiter "key", which may be any string of your choosing that represents the action being rate limited:

```python
from venom import RateLimiter

executed = RateLimiter.attempt(
    'send-message:' + str(user.id),
    5,
    lambda: sendMessage(user),
)

if not executed:
    return 'Too many messages sent!'
```

```python async
from venom import RateLimiter

executed = await RateLimiter.attemptAsync(
    'send-message:' + str(user.id),
    5,
    lambda: sendMessage(user),
)

if not executed:
    return 'Too many messages sent!'
```

The second argument is the number of attempts allowed. If necessary, you may provide a fourth argument to the `attempt` method, which is the "decay rate", or the number of seconds until the available attempts are reset. For example, we can modify the example above to allow five attempts every two minutes:

```python
executed = RateLimiter.attempt(
    'send-message:' + str(user.id),
    5,
    lambda: sendMessage(user),
    120,
)
```

The decay rate defaults to 60 seconds. A key may be any value: it is turned into a string and hashed before it reaches the cache, so long keys and user input are both safe to use.

> [!NOTE]
> Laravel writes the attempt count as a named argument, `$perMinute = 5`. In Venom the arguments are positional: the key, the number of attempts, the function, then the decay in seconds.

<a name="manually-incrementing-attempts"></a>
### Manually Incrementing Attempts

If you would like to manually interact with the rate limiter, a variety of other methods are available. For example, you may invoke the `tooManyAttempts` method to determine if a given rate limiter key has exceeded its maximum number of allowed attempts:

```python
from venom import RateLimiter

if RateLimiter.tooManyAttempts('send-message:' + str(user.id), 5):
    return 'Too many attempts!'

RateLimiter.increment('send-message:' + str(user.id))

# Send message...
```

```python async
from venom import RateLimiter

if await RateLimiter.tooManyAttemptsAsync('send-message:' + str(user.id), 5):
    return 'Too many attempts!'

await RateLimiter.incrementAsync('send-message:' + str(user.id))

# Send message...
```

`increment` accepts the decay in seconds as its second argument (60 by default), and the amount to add as its third:

```python
RateLimiter.increment('send-message:' + str(user.id), 60, 5)
```

`hit` adds a single attempt and returns the new count. Its second argument is the decay in seconds:

```python
hits = RateLimiter.hit('send-message:' + str(user.id), 60)
```

The window starts with the first attempt. When it ends, the count starts again from zero.

Alternatively, you may use the `remaining` method to retrieve the number of attempts remaining for a given key. If a given key has retries remaining, you may invoke the `increment` method to increment the number of total attempts:

```python
from venom import RateLimiter

if RateLimiter.remaining('send-message:' + str(user.id), 5):
    RateLimiter.increment('send-message:' + str(user.id))

    # Send message...
```

`retriesLeft` is another name for `remaining`, and `attempts` returns the number of attempts counted so far:

```python
RateLimiter.attempts('send-message:' + str(user.id))
```

<a name="determining-limiter-availability"></a>
### Determining Limiter Availability

When a key has no more attempts left, the `availableIn` method returns the number of seconds remaining until more attempts will be available:

```python
from venom import RateLimiter

if RateLimiter.tooManyAttempts('send-message:' + str(user.id), 5):
    seconds = RateLimiter.availableIn('send-message:' + str(user.id))

    return f'You may try again in {seconds} seconds.'

RateLimiter.increment('send-message:' + str(user.id))

# Send message...
```

```python async
from venom import RateLimiter

if await RateLimiter.tooManyAttemptsAsync('send-message:' + str(user.id), 5):
    seconds = await RateLimiter.availableInAsync('send-message:' + str(user.id))

    return f'You may try again in {seconds} seconds.'

await RateLimiter.incrementAsync('send-message:' + str(user.id))

# Send message...
```

`availableAt` returns the same moment as a Unix timestamp:

```python
RateLimiter.availableAt('send-message:' + str(user.id))
```

<a name="clearing-attempts"></a>
### Clearing Attempts

You may reset the number of attempts for a given rate limiter key using the `clear` method. For example, you may reset the number of attempts when a given message is read by the receiver:

```python
from venom import RateLimiter


def read(this, message: Message):
    message.markAsRead()

    RateLimiter.clear('send-message:' + str(message.user_id))

    return message
```

```python async
from venom import RateLimiter


async def read(this, message: Message):
    message.markAsRead()

    await RateLimiter.clearAsync('send-message:' + str(message.user_id))

    return message
```

`clear` forgets the attempts and the window together. `resetAttempts` sets the count back to zero but leaves the window as it was.

<a name="rate-limiting-routes"></a>
## Rate Limiting Routes

<a name="the-throttle-middleware"></a>
### The Throttle Middleware

Venom registers the `throttle` [middleware](/docs/{{version}}/middleware) for you. It counts the requests to a route with the rate limiter and answers `429 Too Many Requests` once the limit is reached. The simplest form gives the number of attempts and the number of minutes after a colon:

```python
from venom import Route
from app.Http.Controllers import UserController

with Route.middleware('throttle:60,1').group():
    Route.get('/user', [UserController, 'show'])
```

The route above allows 60 requests per minute. Requests are counted per user when someone is logged in, and per host and IP address for guests. The number of minutes may be a fraction, so `throttle:10,0.5` allows ten requests every thirty seconds.

A third value is a prefix for the counter's key. Routes with the same limits share one counter for each visitor; give them different prefixes to count them apart:

```python
Route.post('/login', [LoginController, 'login']).middleware('throttle:5,1,login')
Route.post('/password/email', [ForgotPasswordController, 'send']).middleware('throttle:5,1,password')
```

When the limit is exceeded, the middleware raises a `venom.cache.limiter.ThrottleRequestsException`, an HTTP exception with the status `429` and the message `Too Many Attempts.`. Venom's [error handler](/docs/{{version}}/errors) turns it into a response like any other HTTP exception.

<a name="named-rate-limiters"></a>
### Named Rate Limiters

For anything richer, define a named rate limiter with `RateLimiter.for_`. It takes a name and a function that receives the incoming request and returns a `Limit`. Rate limiters are typically defined in the `boot` method of your application's `AppServiceProvider`:

```python
from venom import Limit, RateLimiter, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        RateLimiter.for_('api', lambda request: Limit.perMinute(60).by(
            request.user().id if request.user() else request.ip()))
```

Then attach it to routes by name:

```python
with Route.middleware('throttle:api').group():
    Route.get('/orders', [OrderController, 'index'])
```

> [!NOTE]
> Laravel's `RateLimiter::for` is `RateLimiter.for_` because `for` is a reserved word in Python. Venom does not throttle the `api` group by default; add `throttle:api` to the routes that need it.

The `Limit` class builds the limits:

```python
Limit.perSecond(10)          # 10 attempts every second
Limit.perMinute(60)          # 60 attempts every minute
Limit.perMinutes(5, 100)     # 100 attempts every 5 minutes
Limit.perHour(1000)          # 1,000 attempts every hour
Limit.perDay(10000)          # 10,000 attempts every day
Limit.none()                 # no limit at all
```

`perSecond`, `perMinute`, `perHour` and `perDay` each take an optional second argument that widens the window: `Limit.perMinute(5, 10)` allows five attempts every ten minutes, and `Limit.perHour(100, 2)` allows a hundred attempts every two hours. Note that `perMinutes` takes the minutes first.

<a name="segmenting-rate-limits"></a>
#### Segmenting Rate Limits

The `by` method gives each value its own counter. For example, you may allow guests 10 requests per minute per IP address, and logged in users 100 per minute each:

```python
RateLimiter.for_('uploads', lambda request: (
    Limit.perMinute(100).by(request.user().id)
    if request.user()
    else Limit.perMinute(10).by(request.ip())
))
```

Without `by`, a named limit is counted per user, or per host and IP address for guests, just like the quick form. Counters belong to their limiter, so two limiters never share one even when their keys are the same.

If the incoming request should not be limited at all, return `Limit.none()`:

```python
RateLimiter.for_('uploads', lambda request: (
    Limit.none() if request.user() and request.user().isAdmin()
    else Limit.perMinute(100).by(request.ip())
))
```

<a name="multiple-rate-limits"></a>
#### Multiple Rate Limits

A rate limiter may return a list of limits. Each one is checked in order, and the request is refused as soon as one of them is exceeded:

```python
RateLimiter.for_('login', lambda request: [
    Limit.perMinute(500),
    Limit.perMinute(3).by(request.input('email')),
])
```

<a name="custom-responses"></a>
#### Custom Responses

When a limit is exceeded, Venom raises the 429 exception. To answer with something else, give the limit a `response` callback. It receives the request and a dict of the rate limit headers, and whatever it returns is sent as the response:

```python
from venom import Limit, RateLimiter, response

RateLimiter.for_('global', lambda request: Limit.perMinute(1000).response(
    lambda request, headers: response('Custom response...', 429, headers)))
```

<a name="rate-limit-headers"></a>
### Rate Limit Headers

Every successful response from a throttled route carries two headers, so clients can pace themselves:

```ini
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
```

When a limiter returns several limits, the headers describe the last one. A refused request also carries `Retry-After`, the number of seconds until the next attempt is allowed, and `X-RateLimit-Reset`, the same moment as a Unix timestamp.
