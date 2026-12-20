# VenomORM: Async Queries

- [Introduction](#introduction)
- [Installation](#installation)
- [Async Queries](#async-queries)
    - [Retrieving Results](#retrieving-results)
    - [Aggregates](#aggregates)
    - [Chunking and Streaming Results](#chunking-and-streaming-results)
    - [Inserts, Updates and Deletes](#inserts-updates-and-deletes)
- [Models](#models)
    - [Retrieving Models](#retrieving-models)
    - [Saving and Deleting Models](#saving-and-deleting-models)
    - [Events and Observers](#events-and-observers)
- [Relationships](#relationships)
    - [Eager Loading](#eager-loading)
    - [Lazy Eager Loading](#lazy-eager-loading)
    - [Querying Relations](#querying-relations)
    - [Why Lazy Loading Is Not Available in Async Code](#why-lazy-loading-is-not-available)
- [Transactions](#transactions)
- [Pagination](#pagination)
- [Raw Queries](#raw-queries)
- [Drivers and Connection Pools](#drivers-and-connection-pools)
    - [SQL Server on Threads](#sql-server-on-threads)
    - [Pool Size](#pool-size)
    - [Closing Connections](#closing-connections)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Every VenomORM method that runs SQL has an async twin: the same name with `Async` on the end. You
build the query exactly as you always do, then `await` the method that runs it:

```python
users = await User.where("active", True).orderBy("name").getAsync()
```

Async support is additive. The sync methods keep their names, arguments and behaviour, and an
application that never calls an `Async` method is not affected by it. Both kinds can live in the same
application, even in the same function.

Only the methods that run SQL have twins. Building a query (`where`, `orderBy`, `with_`, `join`,
scopes) stays synchronous, because it does not touch the database. The async twin compiles exactly
the SQL its sync method would send, and hands it to an async driver instead of a blocking one.

> [!NOTE]
> This page covers the ORM. To use async controllers, middleware and jobs in a Venom application,
> see [async support](/docs/{{version}}/async).

<a name="installation"></a>
## Installation

Async queries need the async driver for your database. In a Venom application, one command installs
the right one for your configured connection:

```shell
venom install:async
```

Outside Venom, install the extra for your database:

```shell
pip install "venom-orm[async-sqlite]"     # SQLite, through aiosqlite
pip install "venom-orm[async-pgsql]"      # PostgreSQL, through asyncpg
pip install "venom-orm[async-mysql]"      # MySQL, through aiomysql
pip install "venom-orm[async-mariadb]"    # MariaDB, through aiomysql
pip install "venom-orm[async]"            # all three drivers
```

The drivers are imported only when the first async query runs, so they are never required by sync
code. If the driver is missing, that first query raises `AsyncNotInstalled`, which names the package
and the command that installs it. `AsyncNotInstalled` is also an `ImportError`.

The connection configuration is the one you already have: async queries use the same `host`,
`database`, `username` and other keys as the sync driver.

<a name="async-queries"></a>
## Async Queries

<a name="retrieving-results"></a>
### Retrieving Results

```python
from venomorm import DB

users = await DB.table("users").where("votes", ">", 100).getAsync()

user = await DB.table("users").where("name", "John").firstAsync()
user = await DB.table("users").findAsync(3)
user = await DB.table("users").where("name", "John").firstOrFailAsync()

email = await DB.table("users").where("name", "John").valueAsync("email")
titles = await DB.table("posts").pluckAsync("title")
titles = await DB.table("posts").pluckAsync("title", "id")     # keyed by id

if await DB.table("orders").where("finalized", True).existsAsync():
    ...
```

`soleAsync`, `soleValueAsync` and `doesntExistAsync` are there too, with the same rules as their sync
methods.

<a name="aggregates"></a>
### Aggregates

```python
count = await DB.table("users").countAsync()
price = await DB.table("orders").maxAsync("price")
price = await DB.table("orders").minAsync("price")
total = await DB.table("orders").where("finalized", True).sumAsync("price")
average = await DB.table("orders").avgAsync("price")
```

<a name="chunking-and-streaming-results"></a>
### Chunking and Streaming Results

`chunkAsync` passes each chunk to your callback, which may be a plain function or an `async def`.
Return `False` from it to stop:

```python
async def charge(orders):
    for order in orders:
        await billing.charge(order)

await DB.table("orders").orderBy("id").chunkAsync(100, charge)
```

`chunkByIdAsync`, `chunkByIdDescAsync`, `eachAsync` and `eachByIdAsync` work the same way. To stream rows one at a time
with flat memory, iterate over `lazyAsync`, `lazyByIdAsync`, `lazyByIdDescAsync` or `cursorAsync`
with `async for`:

```python
async for user in User.where("active", True).lazyByIdAsync(500):
    await notify(user)
```

`lazyAsync` loads chunks with offsets and needs an `orderBy`, as `lazy` does. `cursorAsync` runs one
query and reads its rows as you go. If you leave the loop early, the connection goes back to the pool
when the iterator is closed. To close it at once, wrap it in `contextlib.aclosing`.

<a name="inserts-updates-and-deletes"></a>
### Inserts, Updates and Deletes

```python
await DB.table("users").insertAsync({"email": "kayla@example.com", "votes": 0})
userId = await DB.table("users").insertGetIdAsync({"email": "john@example.com"})
await DB.table("users").insertOrIgnoreAsync([{"id": 1, "email": "taylor@example.com"}])

affected = await DB.table("users").where("id", 1).updateAsync({"votes": 1})
await DB.table("users").updateOrInsertAsync({"email": "john@example.com"}, {"votes": 2})
await DB.table("flights").upsertAsync(
    [{"departure": "Oakland", "destination": "San Diego", "price": 99}],
    ["departure", "destination"],
    ["price"],
)

await DB.table("users").where("id", 1).incrementAsync("votes")
await DB.table("users").where("id", 1).decrementAsync("votes", 5)
await DB.table("users").incrementEachAsync({"votes": 5, "balance": 100})

deleted = await DB.table("users").where("votes", ">", 100).deleteAsync()
await DB.table("users").truncateAsync()
```

`insertUsingAsync`, `insertOrIgnoreUsingAsync`, `updateFromAsync` and `decrementEachAsync` complete the list. `implodeAsync` joins a column's values into one string, and `explainAsync` returns the database's query plan.

<a name="models"></a>
## Models

<a name="retrieving-models"></a>
### Retrieving Models

Everything above works on models, and returns models:

```python
from app.models import Flight

flights = await Flight.where("active", True).orderBy("name").getAsync()
flights = await Flight.allAsync()

flight = await Flight.findAsync(1)
flights = await Flight.findAsync([1, 2, 3])
flight = await Flight.findOrFailAsync(1)
flight = await Flight.where("legs", ">", 3).firstOrFailAsync()
flight = await Flight.firstWhereAsync("number", "FR 900")

count = await Flight.where("active", True).countAsync()
```

`findOrFailAsync` and `firstOrFailAsync` raise `ModelNotFound`, exactly as the sync methods do. Global
scopes, local scopes and soft deletes apply to async queries as they do to sync ones.

<a name="saving-and-deleting-models"></a>
### Saving and Deleting Models

```python
flight = await Flight.createAsync({"name": "London to Paris"})

flight.name = "Paris to London"
await flight.saveAsync()
await flight.updateAsync({"delayed": True})
await flight.incrementAsync("passengers")

flight = await Flight.firstOrCreateAsync({"name": "London to Paris"}, {"delayed": False})
flight = await Flight.updateOrCreateAsync(
    {"departure": "Oakland", "destination": "San Diego"},
    {"price": 99},
)

await flight.refreshAsync()          # reload this instance
fresh = await flight.freshAsync()    # a new instance

await flight.deleteAsync()
await Flight.destroyAsync([1, 2, 3])
await Flight.where("active", False).deleteAsync()
```

Mass assignment, casts, timestamps and unique ids behave as they do for `create` and `save`. Soft
deleting models have `deleteAsync`, `restoreAsync` and `forceDeleteAsync`, on an instance or on a
query. `touchAsync`, `saveQuietlyAsync` and `deleteQuietlyAsync` are there too, with the other quiet methods: `updateQuietlyAsync`, `forceDeleteQuietlyAsync`, `restoreQuietlyAsync`, `touchQuietlyAsync`, `incrementQuietlyAsync` and `decrementQuietlyAsync`. `Model.withoutTouchingAsync` and `Model.withoutTouchingOnAsync` await a callable without touching parent timestamps, and `resolveRouteBindingAsync` finds the model a route parameter names.

<a name="events-and-observers"></a>
### Events and Observers

The async methods fire the same model events as the sync ones, in the same order. A listener, a hook
on the model or an observer method may be written as `async def`, and the async methods await it:

```python
class Order(Model):
    async def onCreated(this):
        await audit.record("created", this.id)

class OrderObserver:
    async def updated(this, order):
        await search.index(order)

    def deleted(this, order):          # sync listeners keep working
        cache.forget(order.id)

Order.observe(OrderObserver)
```

As in sync code, returning `False` from a `saving`, `creating`, `updating` or `deleting` listener
cancels the operation. An observer with `afterCommit = True` waits until an open async transaction
commits, and does not run at all if it rolls back.

> [!WARNING]
> The sync methods cannot await anything. When a model is saved with `save()`, an `async def`
> listener is called but its coroutine is not awaited. Use the async methods if any of your listeners
> are async.

To save without firing events, use `saveQuietlyAsync`, or run a block of work with
`Model.withoutEventsAsync`:

```python
await Model.withoutEventsAsync(lambda: Order.createAsync({"status": "imported"}))
```

<a name="relationships"></a>
## Relationships

<a name="eager-loading"></a>
### Eager Loading

`with_` works with async queries. The relationships are loaded by awaited queries before
`getAsync` returns, so reading them afterwards runs no SQL:

```python
books = await Book.with_("author", "reviews.user").getAsync()

for book in books:
    print(book.author.name)
```

Constraints, per-parent limits, `withCount` and the other aggregates work as they do in sync code:

```python
users = await User.with_({"posts": lambda query: query.latest().limit(3)}).withCount("posts").getAsync()
```

<a name="lazy-eager-loading"></a>
### Lazy Eager Loading

To load a relationship on a model you already have, await `loadAsync`. It accepts everything `load`
does:

```python
book = await Book.findAsync(1)
await book.loadAsync("author", "reviews.user")

books = await Book.where("published", True).getAsync()
await books.loadAsync("author")
await books.loadMissingAsync("reviews")
await books.loadCountAsync("reviews")
```

The aggregate loaders have twins on a model and on a collection: `loadSumAsync`, `loadAvgAsync`, `loadMinAsync`, `loadMaxAsync`, `loadExistsAsync` and `loadAggregateAsync`. A collection also has `loadMorphAsync`, and `freshAsync` to read its models again.

<a name="querying-relations"></a>
### Querying Relations

A relationship method returns a query builder, so its async methods are available as usual:

```python
comments = await post.comments().getAsync()
latest = await post.comments().latest().firstAsync()
count = await post.comments().where("approved", True).countAsync()

comment = await post.comments().createAsync({"body": "A new comment."})
await post.comments().saveAsync(comment)

await user.roles().attachAsync(roleId)
await user.roles().detachAsync(roleId)
await user.roles().syncAsync([1, 2, 3])
await user.roles().toggleAsync([1, 2])
await user.roles().updateExistingPivotAsync(roleId, {"active": False})
```

`createManyAsync`, `saveManyAsync`, `firstOrCreateAsync`, `updateOrCreateAsync` and
`syncWithoutDetachingAsync` and `syncWithPivotValuesAsync` are there too. Pivot attributes are read through `pivot`, as in sync code.

<a name="why-lazy-loading-is-not-available"></a>
### Why Lazy Loading Is Not Available in Async Code

In sync code, reading a relationship that is not loaded (`post.comments`) runs its query on the spot.
That cannot work in async code: the database call would have to be awaited, and an attribute cannot
be awaited. Running the query anyway would block the event loop, and every other request waiting on
it, for as long as the query takes.

VenomORM therefore raises `LazyLoadingInAsyncCode` instead. Its message names the relationship and
the three ways to load it:

```python
post = await Post.findAsync(1)
post.comments          # raises LazyLoadingInAsyncCode

posts = await Post.with_("comments").getAsync()     # eager load it
await post.loadAsync("comments")                    # or load it on the model
comments = await post.comments().getAsync()         # or query it directly
```

The error applies only to models retrieved or saved by async methods, read while an event loop is
running. A model retrieved with a sync method keeps lazy loading, so an existing application that
uses the sync ORM inside an async framework keeps working as it did.

<a name="transactions"></a>
## Transactions

`DB.transactionAsync` runs a callback in a transaction. The callback may be an `async def` or a plain
function, and may take the connection as its argument. If it raises, the transaction is rolled back
and the exception is raised again; otherwise the transaction is committed and the callback's value is
returned:

```python
async def placeOrder():
    order = await Order.createAsync({"user_id": userId, "total": total})
    await order.items().createManyAsync(items)
    return order

order = await DB.transactionAsync(placeOrder)
```

Or use it as an `async with` block:

```python
async with DB.transactionAsync():
    await DB.table("users").where("id", 1).updateAsync({"votes": 1})
    await DB.table("posts").where("user_id", 1).deleteAsync()
```

Pass `attempts` to retry the callback when the database reports a deadlock:
`await DB.transactionAsync(placeOrder, attempts=5)`.

A transaction holds one connection for its whole length. Every async query that runs inside it, in
the same task or in tasks it starts with `asyncio.gather`, uses that connection. Other requests are
not affected: they take connections from the pool and do not see the transaction's uncommitted
writes.

Transactions nest. An inner block or callback uses a savepoint, so its rollback undoes only its own
work:

```python
async with DB.transactionAsync():
    await Order.createAsync({"status": "new"})
    try:
        async with DB.transactionAsync():
            await Payment.createAsync({"status": "failed"})
            raise PaymentDeclined()
    except PaymentDeclined:
        pass          # the order is still there, the payment is not
```

To manage a transaction by hand, use `beginTransactionAsync`, `commitAsync` and `rollBackAsync`.
`DB.transactionLevelAsync()` returns how deep the current async transaction is. `DB.afterCommit`
callbacks registered inside an async transaction run when it commits, and an `async def` callback is
awaited.

> [!NOTE]
> Sync and async transactions are separate. `DB.transaction()` does not include async queries, and
> `DB.transactionAsync()` does not include sync ones.

<a name="pagination"></a>
## Pagination

```python
users = await User.where("active", True).paginateAsync(15, page=2)
users = await User.orderBy("id").simplePaginateAsync(15)
users = await User.orderBy("id").cursorPaginateAsync(15, cursor=cursor)
```

They return the same paginators as `paginate`, `simplePaginate` and `cursorPaginate`, so `toDict()`,
`links()` and the rest work unchanged. As with the sync methods, pass `page` or `cursor` outside
Venom, or set the [paginator resolvers](/docs/{{version}}/venomorm-standalone#pagination-outside-venom).

<a name="raw-queries"></a>
## Raw Queries

In a Venom application, `from venom import DB` has these methods too, and runs them on the same connection.

```python
users = await DB.selectAsync("select * from users where active = ?", [1])
user = await DB.selectOneAsync("select * from users where id = ?", [1])
total = await DB.scalarAsync("select count(*) from users")

await DB.insertAsync("insert into users (id, name) values (?, ?)", [1, "Marc"])
affected = await DB.updateAsync("update users set votes = 100 where name = ?", ["Anita"])
deleted = await DB.deleteAsync("delete from users where votes < ?", [10])
await DB.statementAsync("drop table users")

async for user in DB.cursorAsync("select * from users"):
    ...
```

`DB.affectingStatementAsync` runs a statement and returns the number of rows it changed, and `DB.unpreparedAsync` runs SQL without bindings, such as several statements at once.

Write `?` placeholders for every database. VenomORM converts them for the driver in one place: `$1`,
`$2` for asyncpg, `%s` for aiomysql, and `?` for aiosqlite. Errors are raised as `QueryException`,
with the SQL and bindings, as in sync code. Queries also reach `DB.listen` listeners and the query
log.

<a name="drivers-and-connection-pools"></a>
## Drivers and Connection Pools

| Database | Async driver | Extra |
|---|---|---|
| SQLite | aiosqlite | `async-sqlite` |
| PostgreSQL | asyncpg | `async-pgsql` |
| MySQL | aiomysql | `async-mysql` |
| MariaDB | aiomysql | `async-mariadb` |
| SQL Server | none, see below | |

Each connection gets its own pool of async connections, opened by the first async query and reused
after that. A lost connection outside a transaction is replaced and the query runs again once, as in
sync code.

PostgreSQL statements are prepared once per connection and reused. asyncpg is strict about types, so
VenomORM converts each value to the type the server expects: a date string for a `timestamp` column
becomes a `datetime`, and a dictionary for a `json` column becomes JSON text.

An in-memory SQLite database (`:memory:`) exists only inside the connection that created it. Its
async queries therefore run on the sync connection, on a worker thread, so sync and async code see
the same tables. aiosqlite is not needed for it.

<a name="sql-server-on-threads"></a>
### SQL Server on Threads

SQL Server has no async driver that VenomORM can rely on. Its async methods run the sync pymssql
query on a worker thread instead. The event loop stays free while the query runs, the code you write
is the same, and context variables (a request id, the current tenant) are copied to the thread.

<a name="pool-size"></a>
### Pool Size

A pool opens up to 10 connections and keeps at least 1. In a Venom application, set the size for
every connection in `config/async.py`:

```python
config = {
    "pool": {"min": 1, "max": 10},
}
```

Outside Venom, or to size one connection differently, add `pool` to the connection's configuration.
It wins over the application setting:

```python
DB.configure({"default": "pgsql", "connections": {"pgsql": {
    "driver": "pgsql", "database": "shop", "username": "shop", "password": "secret",
    "pool": {"min": 2, "max": 20},
}}})
```

When every connection is busy, the next query waits for one to come back.

<a name="closing-connections"></a>
### Closing Connections

Close the pools when your application shuts down:

```python
await DB.disconnectAsync()            # every connection
await DB.disconnectAsync("analytics") # one connection
```

In FastAPI, for example, do it in the lifespan handler:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    DB.configure(DATABASE)
    yield
    await DB.disconnectAsync()
```

A pool belongs to the event loop that opened it. If a later `asyncio.run` uses a new loop, the pool
opens new connections for it.

<a name="testing"></a>
## Testing

Async methods are tested like any other async code. With plain pytest, run each test's work with
`asyncio.run`, and close the pools at the end:

```python
import asyncio

import pytest
from venomorm import DB, Schema

@pytest.fixture(autouse=True)
def database(tmp_path):
    DB.configure({"default": "test", "connections": {"test": {
        "driver": "sqlite", "database": str(tmp_path / "test.sqlite")}}})
    with Schema.create("orders") as table:
        table.id()
        table.string("status")
        table.timestamps()
    yield
    DB.purge()

def test_orders_are_created():
    async def work():
        try:
            await Order.createAsync({"status": "new"})
            return await Order.countAsync()
        finally:
            await DB.disconnectAsync()

    assert asyncio.run(work()) == 1
```

A SQLite file database, as above, runs the async queries through aiosqlite. An in-memory database
also works, and runs them on the sync connection. Sync helpers such as `Schema` and factories can
prepare the data, because both kinds of query see the same database.
