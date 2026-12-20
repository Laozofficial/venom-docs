# Redis

- [Introduction](#introduction)
- [Configuration](#configuration)
- [Interacting With Redis](#interacting-with-redis)
    - [Using Multiple Redis Connections](#using-multiple-redis-connections)
    - [Transactions](#transactions)
    - [Pipelining Commands](#pipelining-commands)
- [Pub / Sub](#pubsub)
    - [Wildcard Subscriptions](#wildcard-subscriptions)
- [Async](#async)

<a name="introduction"></a>
## Introduction

[Redis](https://redis.io) is a fast key-value store that also holds lists, sets, hashes and sorted sets. Venom talks to it through its own small client, which speaks the Redis protocol directly, so there is no extension or package to install. The `Redis` object gives your code every Redis command, as Laravel's `Redis` facade does. The same client is what the `redis` [cache](/docs/{{version}}/cache), [queue](/docs/{{version}}/queues) and [session](/docs/{{version}}/session) drivers use.

<a name="configuration"></a>
## Configuration

Redis connections live in the `redis` section of `config/database.py`. Each has a name; `default` is the one used when you name none:

```python
from venom import env

config = {
    # ...

    'redis': {
        'default': {
            'host': env('REDIS_HOST', '127.0.0.1'),
            'port': env('REDIS_PORT', 6379),
            'username': env('REDIS_USERNAME'),
            'password': env('REDIS_PASSWORD'),
            'database': env('REDIS_DB', 0),
        },
        'cache': {
            'host': env('REDIS_HOST', '127.0.0.1'),
            'port': env('REDIS_PORT', 6379),
            'password': env('REDIS_PASSWORD'),
            'database': env('REDIS_CACHE_DB', 1),
        },
    },
}
```

Without a `redis` section, the `default` connection reads `REDIS_HOST`, `REDIS_PORT` and `REDIS_PASSWORD` from the environment.

<a name="interacting-with-redis"></a>
## Interacting With Redis

Call any [Redis command](https://redis.io/commands) as a method on `Redis`. The method's name is the command and its arguments are the command's arguments:

```python
from venom import Redis, public, view
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    @public
    def show(this, id):
        """Show the given user's profile."""
        return view('user.profile', {
            'user': Redis.get(f'user:profile:{id}'),
        })
```

```python async
from venom import Redis, public, view
from app.Http.Controllers.Controller import Controller


class UserController(Controller):
    @public
    async def show(this, id):
        """Show the given user's profile."""
        return view('user.profile', {
            'user': await Redis.async_().get(f'user:profile:{id}'),
        })
```

Every command works this way, in any letter case:

```python
Redis.set('name', 'Taylor')

names = Redis.lrange('names', 5, 10)

Redis.hset('user:1', 'email', 'taylor@example.com')

Redis.expire('name', 60)
```

```python async
redis = Redis.async_()

await redis.set('name', 'Taylor')

names = await redis.lrange('names', 5, 10)

await redis.hset('user:1', 'email', 'taylor@example.com')

await redis.expire('name', 60)
```

Text comes back as a Python `str`, numbers as `int`, a missing key as `None`, and a list reply as a list.

The `command` method takes the command's name and a list of arguments, for when the name is in a variable:

```python
values = Redis.command('lrange', ['names', 5, 10])
```

> [!NOTE]
> `del` is a Python keyword, so the `DEL` command is `Redis.del_('name')`. `Redis.delete('name')` does the same.

<a name="using-multiple-redis-connections"></a>
### Using Multiple Redis Connections

The `connection` method returns a named connection from `config/database.py`. It has every method `Redis` has:

```python
redis = Redis.connection('cache')

redis.set('report', 'ready')
```

With no name, `connection` returns the default connection.

<a name="transactions"></a>
### Transactions

The `transaction` method wraps Redis's `MULTI` and `EXEC`. Your function receives an object that queues each command; they are sent together and run as one, and `transaction` returns their results in order:

```python
visits, votes = Redis.transaction(lambda redis: [
    redis.incr('user_visits', 1),
    redis.incr('total_visits', 1),
])
```

```python async
visits, votes = await Redis.async_().transaction(lambda redis: [
    redis.incr('user_visits', 1),
    redis.incr('total_visits', 1),
])
```

> [!WARNING]
> Inside the function nothing has run yet, so a queued command has no result to read. Do not read a value from Redis there and decide on it.

<a name="pipelining-commands"></a>
### Pipelining Commands

To run dozens of commands, send them in one trip to the server with `pipeline`. Unlike a transaction, a pipeline does not run them as one unit; it only saves the round trips:

```python
Redis.pipeline(lambda pipe: [
    pipe.set(f'key:{number}', number) for number in range(1000)
])
```

<a name="pubsub"></a>
## Pub / Sub

Redis can carry messages between processes: one side publishes to a channel, the other listens. `subscribe` listens on one or more channels and calls your function with each message and the channel it arrived on. It keeps listening until your function returns `False`, so call it in a long-running [console command](/docs/{{version}}/console), never in a web request:

```python
from venom import Command, Redis, public


class RedisSubscribe(Command):
    signature = 'redis:subscribe'
    description = 'Subscribe to a Redis channel'

    @public
    def handle(this):
        Redis.subscribe(['test-channel'], lambda message, channel: this.line(message))
```

Publish to the channel from anywhere:

```python
import json

from venom import Redis, Route

Route.get('/publish', lambda: Redis.publish('test-channel', json.dumps({'name': 'Adam Wathan'})))
```

<a name="wildcard-subscriptions"></a>
### Wildcard Subscriptions

`psubscribe` listens on every channel that matches a pattern, which is how you catch all messages on all channels:

```python
Redis.psubscribe(['*'], lambda message, channel: print(channel, message))

Redis.psubscribe(['users.*'], lambda message, channel: print(channel, message))
```

<a name="async"></a>
## Async

`Redis.async_()` gives a connection for `async def` code. Every Redis command is a method you await, and the answers are text, as with the sync facade:

```python
from venom import Redis

redis = Redis.async_()
await redis.set('name', 'Ada')
name = await redis.get('name')

visits = await Redis.connection('cache').async_().incr('visits')
replies = await redis.pipeline(lambda pipe: [pipe.set('a', 1), pipe.incr('a')])
```

`command`, `pipeline` and `transaction` work as they do on a sync connection. Subscribing stays on the sync connection, as it blocks while it listens.

> [!NOTE]
> The async connection runs on `redis.asyncio`, from the `redis` package that `venom install:async` installs. The cache, session and queue Redis drivers use it when their calls are awaited. See [Async](/docs/{{version}}/async).
