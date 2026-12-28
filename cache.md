# Cache

- [Introduction](#introduction)
- [Configuration](#configuration)
    - [Driver Prerequisites](#driver-prerequisites)
- [Cache Usage](#cache-usage)
    - [Obtaining a Cache Instance](#obtaining-a-cache-instance)
    - [Retrieving Items From the Cache](#retrieving-items-from-the-cache)
    - [Storing Items in the Cache](#storing-items-in-the-cache)
    - [Removing Items From the Cache](#removing-items-from-the-cache)
    - [The Cache Helper](#the-cache-helper)
- [Cache Tags](#cache-tags)
- [Atomic Locks](#atomic-locks)
    - [Managing Locks](#managing-locks)
    - [Managing Locks Across Processes](#managing-locks-across-processes)
- [Clearing the Cache From the Console](#clearing-the-cache-from-the-console)
- [Adding Custom Cache Drivers](#adding-custom-cache-drivers)
- [Events](#events)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Some of the work your application does is slow: a heavy query, a call to an outside API. When the result does not change often, keep it in a cache and serve it from there on the next request. Venom's cache gives you one API over several backends: files, a database table, Redis, or memory.

```python
from venom import Cache

value = Cache.remember('users:count', 600, lambda: User.query().count())
```

```python async
from venom import Cache

value = await Cache.remember('users:count', 600, lambda: User.query().count())
```

<a name="configuration"></a>
## Configuration

The cache configuration lives in `config/cache.py`. `default` names the store `Cache` uses when you don't pick one, and each entry under `stores` is a named store with a driver:

```python
from venom import env

config = {
    # The store Cache.get / Cache.put use when none is named: array, database, file, redis,
    # memcached, dynamodb or null.
    'default': env('CACHE_STORE', 'file'),
    'stores': {
        'array': {'driver': 'array', 'serialize': False},
        'database': {'driver': 'database', 'connection': env('DB_CACHE_CONNECTION'), 'table': 'cache',
                     'lock_table': 'cache_locks'},
        'file': {'driver': 'file', 'path': 'storage/framework/cache/data'},
        'redis': {'driver': 'redis', 'connection': 'cache', 'lock_connection': 'default'},
        'null': {'driver': 'null'},
    },
    # Prepended to every key, so two apps can share one Redis or cache table.
    'prefix': env('CACHE_PREFIX', ''),
}
```

The drivers are:

| Driver | Where items live |
|---|---|
| `file` | one file per item under `path`, `storage/framework/cache/data` by default |
| `database` | the `table` on a database connection |
| `redis` | a Redis server |
| `memcached` | one or more Memcached servers |
| `dynamodb` | an Amazon DynamoDB table |
| `array` | memory of the current process; gone when it exits, which suits tests |
| `null` | nowhere; every read misses |

<a name="driver-prerequisites"></a>
### Driver Prerequisites

<a name="database"></a>
### Database

The `database` driver needs a table for the items, and one for [locks](#atomic-locks). Create their migration with `cache:table`, then migrate:

```shell
venom cache:table

venom migrate
```

> [!NOTE]
> `cache:table` writes a VenomORM migration, so it needs VenomORM installed. The driver itself works with any database connection your application has configured.

<a name="redis"></a>
### Redis

The `redis` driver uses Venom's built-in [Redis](/docs/{{version}}/redis) client, so there is nothing extra to install. Its `connection` option names a connection in the `redis` section of `config/database.py`; without one, the `REDIS_HOST`, `REDIS_PORT` and `REDIS_PASSWORD` environment variables describe the server.

<a name="memcached"></a>
### Memcached

The `memcached` driver uses Venom's built-in Memcached client, so there is nothing extra to install. List your servers in the store's configuration:

```python
'memcached': {
    'driver': 'memcached',
    'servers': [
        {'host': env('MEMCACHED_HOST', '127.0.0.1'), 'port': env('MEMCACHED_PORT', 11211), 'weight': 100},
    ],
},
```

With several servers, each key lives on one of them, and a server with a larger `weight` holds a larger share of the keys. A `host` that starts with `/` is the path of a UNIX socket.

Memcached keys are at most 250 bytes long and cannot hold spaces. Venom stores a key that breaks either rule under its hash, so any key your code uses works. `Cache.flush()` empties the whole server, including what other applications keep there.

<a name="dynamodb"></a>
### DynamoDB

The `dynamodb` driver keeps the cache in an [Amazon DynamoDB](https://aws.amazon.com/dynamodb) table. It needs the AWS SDK, which the `dynamodb` extra installs:

```shell
pip install "venom-framework[dynamodb]"
```

```python
'dynamodb': {
    'driver': 'dynamodb',
    'key': env('AWS_ACCESS_KEY_ID'),
    'secret': env('AWS_SECRET_ACCESS_KEY'),
    'region': env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table': env('DYNAMODB_CACHE_TABLE', 'cache'),
    'endpoint': env('DYNAMODB_ENDPOINT'),
},
```

Create the table yourself, with a string partition key named `key`. Then turn on the table's Time to Live on the `expires_at` attribute: DynamoDB removes expired items on its own, and Venom never returns an item whose time has passed even before DynamoDB has removed it.

If your table names its attributes differently, say so with `attributes`:

```python
'attributes': {'key': 'id', 'value': 'data', 'expiration': 'ttl'},
```

Without `key` and `secret`, the AWS SDK finds credentials the way it always does: environment variables, the shared credentials file, or the role of the server it runs on. `endpoint` is for DynamoDB Local in development.

> [!NOTE]
> DynamoDB has no command that empties a table, so `Cache.flush()` raises an error on this driver. Delete and recreate the table, or let the items expire.

<a name="cache-usage"></a>
## Cache Usage

<a name="obtaining-a-cache-instance"></a>
### Obtaining a Cache Instance

Every method on the `Cache` facade works on the default store:

```python
from venom import Cache

Cache.put('key', 'value', 60)
```

`Cache.store` returns another store from the configuration:

```python
value = Cache.store('file').get('foo')

Cache.store('redis').put('bar', 'baz', 600)
```

```python async
value = await Cache.store('file').get('foo')

await Cache.store('redis').put('bar', 'baz', 600)
```

`Cache.build` creates a store from a dict of options, for one that is not in the configuration:

```python
cache = Cache.build({'driver': 'file', 'path': 'storage/framework/cache/reports'})

cache.put('key', 'value', 60)
```

<a name="retrieving-items-from-the-cache"></a>
### Retrieving Items From the Cache

`get` returns an item, or `None` when it is not in the cache. The second argument is a default, which may be a function that is only called on a miss:

```python
value = Cache.get('key')

value = Cache.get('key', 'default')

value = Cache.get('key', lambda: DB.table('settings').value('theme'))
```

```python async
value = await Cache.get('key')

value = await Cache.get('key', 'default')
```

Given a list of keys, `get` (or `many`) returns a dict:

```python
values = Cache.many(['first', 'second'])   # {'first': ..., 'second': None}
```

<a name="determining-item-existence"></a>
### Determining Item Existence

`has` tells you whether an item is in the cache, and `missing` the opposite. An item whose value is `None` counts as missing:

```python
if Cache.has('key'):
    ...
```

<a name="incrementing-decrementing-values"></a>
### Incrementing and Decrementing Values

`increment` and `decrement` change an integer item and return its new value. A missing item starts from `0`:

```python
Cache.increment('key')
Cache.increment('key', amount)
Cache.decrement('key')
Cache.decrement('key', amount)
```

<a name="retrieve-store"></a>
### Retrieve and Store

Often you want to fetch an item, or compute and store it when it is missing. `remember` does both: it returns the cached value, or calls the function, stores what it returns for the given number of seconds, and returns that:

```python
users = Cache.remember('users', 600, lambda: DB.table('users').get())
```

```python async
users = await Cache.remember('users', 600, lambda: DB.table('users').get())
```

`rememberForever` stores the value without an expiry. `sear` is a synonym:

```python
users = Cache.rememberForever('users', lambda: DB.table('users').get())
```

<a name="retrieve-delete"></a>
### Retrieve and Delete

`pull` returns an item and removes it from the cache:

```python
value = Cache.pull('key')

value = Cache.pull('key', 'default')
```

<a name="storing-items-in-the-cache"></a>
### Storing Items in the Cache

`put` stores an item. The third argument is how long to keep it: a number of seconds, a `timedelta`, or a `datetime` when it should expire:

```python
import datetime as dt
from venom import now

Cache.put('key', 'value', 10)

Cache.put('key', 'value', dt.timedelta(minutes=10))

Cache.put('key', 'value', now().addMinutes(10))
```

```python async
import datetime as dt
from venom import now

await Cache.put('key', 'value', 10)

await Cache.put('key', 'value', dt.timedelta(minutes=10))

await Cache.put('key', 'value', now().addMinutes(10))
```

Without a time, or with `None`, the item stays until you remove it:

```python
Cache.put('key', 'value')
```

To give a store another default, set `ttl` in seconds on it in `config/cache.py`: `'file': {'driver': 'file', 'ttl': 3600}`.

Values may be any Python object that can be pickled: strings, numbers, lists, dicts, dates, models. Venom signs them with your `APP_KEY`, and a value it did not write itself reads as missing. When you change the key, list the old one in [`APP_PREVIOUS_KEYS`](/docs/{{version}}/encryption) to keep what is cached.

`put` with a dict stores several items at once, as does `putMany`:

```python
Cache.put({'a': 1, 'b': 2}, 600)

Cache.putMany({'a': 1, 'b': 2}, 600)
```

<a name="store-if-not-present"></a>
### Store if Not Present

`add` stores an item only when it is not in the cache yet. It returns `True` when it stored it:

```python
if Cache.add('key', 'value', 60):
    ...
```

<a name="storing-items-forever"></a>
### Storing Items Forever

`forever` stores an item with no expiry. Remove it with `forget`:

```python
Cache.forever('key', 'value')
```

<a name="removing-items-from-the-cache"></a>
### Removing Items From the Cache

`forget` removes an item. A time of zero or less in `put` removes it too:

```python
Cache.forget('key')

Cache.put('key', 'value', 0)
```

`flush` empties the whole store:

```python
Cache.flush()
```

> [!WARNING]
> `flush` on the `database` and `file` stores removes everything in the table or folder, whatever the `prefix`. On Redis it removes the keys that start with the prefix, or runs `FLUSHDB` when there is no prefix. Either way, items another application keeps there may go too.

The store also answers to the method names of Python's common cache interfaces, `set`, `delete` and `clear`, and to dict syntax:

```python
from venom import Cache

store = Cache.store()

store['theme'] = 'dark'
theme = store['theme']
if 'theme' in store:
    del store['theme']
```

<a name="the-cache-helper"></a>
### The Cache Helper

The `cache` function is a short form of the facade. With a key it reads, with a dict and a time it writes, and with nothing it returns the facade:

```python
from venom import cache

value = cache('key')

value = cache('key', 'default')

cache({'key': 'value'}, 60)

cache().remember('users', 600, lambda: DB.table('users').get())
```

<a name="cache-tags"></a>
## Cache Tags

Tags group related items, so you can clear them together. Pass the tag names to `tags`, and use the result like the cache:

```python
Cache.tags(['people', 'artists']).put('John', john, 600)

Cache.tags(['people', 'authors']).put('Anne', anne, 600)
```

Read an item back with the same tags you stored it with:

```python
john = Cache.tags(['people', 'artists']).get('John')
```

`flush` on a tag removes every item stored with that tag. Here both items go, since both are tagged `people`:

```python
Cache.tags('people').flush()
```

Tagged caches have `get`, `put`, `add`, `forever`, `remember`, `rememberForever`, `has`, `pull`, `increment`, `decrement`, `forget` and `flush`.

> [!NOTE]
> Unlike Laravel, every Venom store supports tags, the `file` and `database` stores included.

<a name="atomic-locks"></a>
## Atomic Locks

Atomic locks let several processes agree that only one of them does something at a time, for example only one worker processing a given upload. Use a store that every process can see, such as `redis`, `database` or `file`, and take the lock with `lock`:

```python
from venom import Cache

lock = Cache.lock('foo', 10)

if lock.get():
    # Lock acquired for 10 seconds...

    lock.release()
```

```python async
from venom import Cache

lock = Cache.lock('foo', 10)

if await lock.get():
    # Lock acquired for 10 seconds...

    await lock.release()
```

The second argument is how many seconds the lock lasts at most, in case the holder dies without releasing it. `0` means it lasts until released.

`get` also takes a function. It is run when the lock was acquired, and the lock is released when it returns:

```python
Cache.lock('foo', 10).get(lambda: processUpload())
```

To wait for a lock, use `block`. It tries until the given number of seconds has passed and raises `LockTimeoutException` if it never got the lock:

```python
from venom.cache import LockTimeoutException

lock = Cache.lock('foo', 10)

try:
    lock.block(5)

    # Lock acquired after waiting a maximum of 5 seconds...
except LockTimeoutException:
    # Unable to acquire lock...
    ...
finally:
    lock.release()
```

```python async
from venom.cache import LockTimeoutException

lock = Cache.lock('foo', 10)

try:
    await lock.block(5)

    # Lock acquired after waiting a maximum of 5 seconds...
except LockTimeoutException:
    # Unable to acquire lock...
    ...
finally:
    await lock.release()
```

`block` takes a function too, run while the lock is held:

```python
Cache.lock('foo', 10).block(5, lambda: processUpload())
```

`betweenBlockedAttemptsSleepFor` sets how many milliseconds `block` waits between tries.

A lock is also a context manager. It is released when the block ends, and raises `LockTimeoutException` if someone else holds it:

```python
with Cache.lock('reports', 60):
    buildReport()
```

```python async
async with Cache.lock('reports', 60):
    buildReport()
```

<a name="managing-locks"></a>
### Managing Locks

`release` only releases a lock you own, and returns whether it did. `forceRelease` releases it whoever owns it. `owner` returns the lock's owner token and `isOwnedByCurrentProcess` tells you whether you hold it.

<a name="managing-locks-across-processes"></a>
### Managing Locks Across Processes

Sometimes a lock is taken in one process and released in another, for example taken during a web request and released by the queued job it dispatches. Pass the lock's owner token to the job, and rebuild the lock there with `restoreLock`:

```python
podcast = Podcast.find(podcastId)

lock = Cache.lock('processing', 120)

if lock.get():
    ProcessPodcast.dispatch(podcast, lock.owner())
```

```python
# Inside ProcessPodcast...

Cache.restoreLock('processing', this.owner).release()
```

<a name="clearing-the-cache-from-the-console"></a>
## Clearing the Cache From the Console

`cache:clear` flushes the default store, or the store you name. `--tags` flushes only the items with the given tags, separated by commas:

```shell
venom cache:clear

venom cache:clear redis

venom cache:clear --tags=people,authors
```

`cache:forget` removes one item:

```shell
venom cache:forget users:count

venom cache:forget users:count redis
```

<a name="adding-custom-cache-drivers"></a>
## Adding Custom Cache Drivers

To cache somewhere Venom has no driver for, write a store. A store extends `Store` from `venom.cache` and implements `get`, `put`, `forget` and `flush`. `put` receives the time in seconds, or `None` for forever. The other operations (`add`, `increment`, `many`, tags, locks) have working defaults built on those four, and you may override them when your backend does better. Override `add` with one step of your backend, such as an insert that fails when the key exists, if more than one process takes [locks](#atomic-locks):

```python
from venom.cache import Store


class MongoStore(Store):
    def __init__(this, collection):
        this.collection = collection

    def get(this, key):
        document = this.collection.find_one({'_id': key})
        return document['value'] if document else None

    def put(this, key, value, seconds):
        this.collection.replace_one({'_id': key}, {'_id': key, 'value': value}, upsert=True)
        return True

    def forget(this, key):
        return this.collection.delete_one({'_id': key}).deleted_count > 0

    def flush(this):
        this.collection.delete_many({})
        return True
```

Register the driver with `Cache.extend` in a service provider's `boot` method. The creator receives the store's configuration:

```python
from venom import Cache, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Cache.extend('mongo', lambda config: MongoStore(MongoClient(config['url']).app.cache))
```

Then add a store that uses it to `config/cache.py`:

```python
'mongo': {'driver': 'mongo', 'url': env('MONGO_URL')},
```

<a name="events"></a>
## Events

`Cache.listen` registers a function that hears every cache hit, miss, write and removal. It receives the kind (`hit`, `miss`, `write` or `forget`), the store name, the key, the value and the time in seconds:

```python
from venom import Cache, Log

Cache.listen(lambda kind, store, key, value, seconds: Log.debug(f'cache {kind}: {key} on {store}'))
```

> [!NOTE]
> Laravel dispatches event classes such as `CacheHit` and `KeyWritten`. Venom calls the listeners you register with `Cache.listen` instead.

<a name="async"></a>
## Async

In `async def` code, every cache method that reads or writes the store is awaited: `get`, `many`, `has`, `missing`, `pull`, `put`, `putMany`, `add`, `forever`, `remember`, `rememberForever`, `increment`, `decrement`, `forget` and `flush`. They take the same arguments, fire the same events and work with tags:

```python
from venom import Cache

count = await Cache.get('users:count', 0)
await Cache.store('redis').put('report', report, 600)
await Cache.tags(['people']).put('ada', ada, 60)
```

The `remember` callback may be a plain function or an `async def` one. A plain function runs on a worker thread, so a query inside it does not hold up the event loop:

```python
async def loadRates():
    return (await Http.get('https://rates.example.com/latest')).json()

rates = await Cache.remember('rates', 3600, loadRates)
count = await Cache.remember('users:count', 600, lambda: User.query().count())
```

Locks have `get`, `block`, `release` and `forceRelease`, and work with `async with`. `block` waits with `asyncio.sleep`:

```python
await Cache.lock('reports', 10).block(5, buildReport)

async with Cache.lock('invoice:7', 10):
    ...
```

The `redis` store talks to Redis through `redis.asyncio`, and the `array` and `null` stores answer in place. The `file`, `database`, `memcached` and `dynamodb` stores, and stores of your own, run the sync method on a worker thread.

> [!NOTE]
> The Redis store needs the `redis` package for async calls, which `venom install:async` installs. Without it, an async call on that store raises `AsyncNotInstalled`, naming the package. See [Async](/docs/{{version}}/async).
