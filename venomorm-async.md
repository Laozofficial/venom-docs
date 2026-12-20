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

VenomORM has one name for each call, as AdonisJS's Lucid does. Inside async code you build the query
exactly as you always do, then `await` the method that runs it. Everywhere else the same call runs
sync and returns its result:

```python
users = await User.where("active", True).orderBy("name").get()   # inside an async def
users = User.where("active", True).orderBy("name").get()         # anywhere else
```

"Inside async code" means an event loop is running in the current thread. Sync code keeps its
behaviour, and an application that never runs an event loop is not affected at all. Code on a worker
thread, such as a sync controller in an async Venom application, keeps getting plain results.

Only the methods that run SQL are awaited. Building a query (`where`, `orderBy`, `with_`, `join`,
scopes) stays as it is, because it does not touch the database. Awaited, a method compiles exactly the
SQL it would send in sync code, and hands it to an async driver instead of a blocking one.

A call you forget to await does not run. Using what it gave back raises `MissingAwait`, naming the
call, and so does the next await after a call whose result was never used:

```python
user = User.find(1)
user.name
# MissingAwait: User.find() was called in async code without await, so this is not its result yet.
```

In a Venom application, `venom check:async` finds these calls before they run. See
[forgetting an await](/docs/{{version}}/async#forgetting-an-await).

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

users = await DB.table("users").where("votes", ">", 100).get()

user = await DB.table("users").where("name", "John").first()
user = await DB.table("users").find(3)
user = await DB.table("users").where("name", "John").firstOrFail()

email = await DB.table("users").where("name", "John").value("email")
titles = await DB.table("posts").pluck("title")
titles = await DB.table("posts").pluck("title", "id")     # keyed by id

if await DB.table("orders").where("finalized", True).exists():
    ...
```

`sole`, `soleValue` and `doesntExist` are there too, with the same rules as their sync
methods.

<a name="aggregates"></a>
### Aggregates

```python
count = await DB.table("users").count()
price = await DB.table("orders").max("price")
price = await DB.table("orders").min("price")
total = await DB.table("orders").where("finalized", True).sum("price")
average = await DB.table("orders").avg("price")
```

<a name="chunking-and-streaming-results"></a>
### Chunking and Streaming Results

`chunk` passes each chunk to your callback, which may be a plain function or an `async def`.
Return `False` from it to stop:

```python
async def charge(orders):
    for order in orders:
        await billing.charge(order)

await DB.table("orders").orderBy("id").chunk(100, charge)
```

`chunkById`, `chunkByIdDesc`, `each` and `eachById` work the same way. To stream rows one at a time
with flat memory, iterate over `lazy`, `lazyById`, `lazyByIdDesc` or `cursor`
with `async for`:

```python
async for user in User.where("active", True).lazyById(500):
    await notify(user)
```

`lazy` loads chunks with offsets and needs an `orderBy`, as it does in sync code. `cursor` runs one
query and reads its rows as you go. If you leave the loop early, the connection goes back to the pool
when the iterator is closed. To close it at once, wrap it in `contextlib.aclosing`.

<a name="inserts-updates-and-deletes"></a>
### Inserts, Updates and Deletes

```python
await DB.table("users").insert({"email": "kayla@example.com", "votes": 0})
userId = await DB.table("users").insertGetId({"email": "john@example.com"})
await DB.table("users").insertOrIgnore([{"id": 1, "email": "taylor@example.com"}])

affected = await DB.table("users").where("id", 1).update({"votes": 1})
await DB.table("users").updateOrInsert({"email": "john@example.com"}, {"votes": 2})
await DB.table("flights").upsert(
    [{"departure": "Oakland", "destination": "San Diego", "price": 99}],
    ["departure", "destination"],
    ["price"],
)

await DB.table("users").where("id", 1).increment("votes")
await DB.table("users").where("id", 1).decrement("votes", 5)
await DB.table("users").incrementEach({"votes": 5, "balance": 100})

deleted = await DB.table("users").where("votes", ">", 100).delete()
await DB.table("users").truncate()
```

`insertUsing`, `insertOrIgnoreUsing`, `updateFrom` and `decrementEach` complete the list. `implode` joins a column's values into one string, and `explain` returns the database's query plan.

<a name="models"></a>
## Models

<a name="retrieving-models"></a>
### Retrieving Models

Everything above works on models, and returns models:

```python
from app.models import Flight

flights = await Flight.where("active", True).orderBy("name").get()
flights = await Flight.all()

flight = await Flight.find(1)
flights = await Flight.find([1, 2, 3])
flight = await Flight.findOrFail(1)
flight = await Flight.where("legs", ">", 3).firstOrFail()
flight = await Flight.firstWhere("number", "FR 900")

count = await Flight.where("active", True).count()
```

`findOrFail` and `firstOrFail` raise `ModelNotFound`, exactly as the sync methods do. Global
scopes, local scopes and soft deletes apply to async queries as they do to sync ones.

<a name="saving-and-deleting-models"></a>
### Saving and Deleting Models

```python
flight = await Flight.create({"name": "London to Paris"})

flight.name = "Paris to London"
await flight.save()
await flight.update({"delayed": True})
await flight.increment("passengers")

flight = await Flight.firstOrCreate({"name": "London to Paris"}, {"delayed": False})
flight = await Flight.updateOrCreate(
    {"departure": "Oakland", "destination": "San Diego"},
    {"price": 99},
)

await flight.refresh()          # reload this instance
fresh = await flight.fresh()    # a new instance

await flight.delete()
await Flight.destroy([1, 2, 3])
await Flight.where("active", False).delete()
```

Mass assignment, casts, timestamps and unique ids behave as they do for `create` and `save`. Soft
deleting models have `delete`, `restore` and `forceDelete`, on an instance or on a
query. `touch`, `saveQuietly` and `deleteQuietly` are there too, with the other quiet methods: `updateQuietly`, `forceDeleteQuietly`, `restoreQuietly`, `touchQuietly`, `incrementQuietly` and `decrementQuietly`. `Model.withoutTouching` and `Model.withoutTouchingOn` await a callable without touching parent timestamps, and `resolveRouteBinding` finds the model a route parameter names.

<a name="events-and-observers"></a>
### Events and Observers

Awaited calls fire the same model events as sync ones, in the same order. A listener, a hook on the
model or an observer method may be written as `async def`, and awaited calls await it:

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
> Sync code cannot await anything. When a model is saved with `save()` outside async code, an
> `async def` listener is called but its coroutine is not awaited. Save with `await model.save()` in
> async code if any of your listeners are async.

To save without firing events, use `saveQuietly`, or run a block of work with
`Model.withoutEvents`:

```python
await Model.withoutEvents(lambda: Order.create({"status": "imported"}))
```

<a name="relationships"></a>
## Relationships

<a name="eager-loading"></a>
### Eager Loading

`with_` works with async queries. The relationships are loaded by awaited queries before
`get` returns, so reading them afterwards runs no SQL:

```python
books = await Book.with_("author", "reviews.user").get()

for book in books:
    print(book.author.name)
```

Constraints, per-parent limits, `withCount` and the other aggregates work as they do in sync code:

```python
users = await User.with_({"posts": lambda query: query.latest().limit(3)}).withCount("posts").get()
```

<a name="lazy-eager-loading"></a>
### Lazy Eager Loading

To load a relationship on a model you already have, await `load`. It accepts everything it accepts
in sync code:

```python
book = await Book.find(1)
await book.load("author", "reviews.user")

books = await Book.where("published", True).get()
await books.load("author")
await books.loadMissing("reviews")
await books.loadCount("reviews")
```

The aggregate loaders are awaited the same way on a model and on a collection: `loadSum`, `loadAvg`, `loadMin`, `loadMax`, `loadExists` and `loadAggregate`. A collection also has `loadMorph`, and `fresh` to read its models again.

<a name="querying-relations"></a>
### Querying Relations

A relationship method returns a query builder, so its methods are awaited as usual:

```python
comments = await post.comments().get()
latest = await post.comments().latest().first()
count = await post.comments().where("approved", True).count()

comment = await post.comments().create({"body": "A new comment."})
await post.comments().save(comment)

await user.roles().attach(roleId)
await user.roles().detach(roleId)
await user.roles().sync([1, 2, 3])
await user.roles().toggle([1, 2])
await user.roles().updateExistingPivot(roleId, {"active": False})
```

`createMany`, `saveMany`, `firstOrCreate`, `updateOrCreate` and
`syncWithoutDetaching` and `syncWithPivotValues` are there too. Pivot attributes are read through `pivot`, as in sync code.

<a name="why-lazy-loading-is-not-available"></a>
### Why Lazy Loading Is Not Available in Async Code

In sync code, reading a relationship that is not loaded (`post.comments`) runs its query on the spot.
That cannot work in async code: the database call would have to be awaited, and an attribute cannot
be awaited. Running the query anyway would block the event loop, and every other request waiting on
it, for as long as the query takes.

VenomORM therefore raises `LazyLoadingInAsyncCode` instead. Its message names the relationship and
the three ways to load it:

```python
post = await Post.find(1)
post.comments          # raises LazyLoadingInAsyncCode

posts = await Post.with_("comments").get()     # eager load it
await post.load("comments")                    # or load it on the model
comments = await post.comments().get()         # or query it directly
```

The error applies only to models retrieved or saved by an awaited call, read while an event loop is
running. A model retrieved in sync code, such as a sync controller on a worker thread, keeps lazy
loading, so an existing sync application keeps working as it did.

<a name="transactions"></a>
## Transactions

`DB.transaction` runs a callback in a transaction. The callback may be an `async def` or a plain
function, and may take the connection as its argument. If it raises, the transaction is rolled back
and the exception is raised again; otherwise the transaction is committed and the callback's value is
returned:

```python
async def placeOrder():
    order = await Order.create({"user_id": userId, "total": total})
    await order.items().createMany(items)
    return order

order = await DB.transaction(placeOrder)
```

Or use it as an `async with` block:

```python
async with DB.transaction():
    await DB.table("users").where("id", 1).update({"votes": 1})
    await DB.table("posts").where("user_id", 1).delete()
```

Pass `attempts` to retry the callback when the database reports a deadlock:
`await DB.transaction(placeOrder, attempts=5)`.

A transaction holds one connection for its whole length. Every async query that runs inside it, in
the same task or in tasks it starts with `asyncio.gather`, uses that connection. Other requests are
not affected: they take connections from the pool and do not see the transaction's uncommitted
writes.

Transactions nest. An inner block or callback uses a savepoint, so its rollback undoes only its own
work:

```python
async with DB.transaction():
    await Order.create({"status": "new"})
    try:
        async with DB.transaction():
            await Payment.create({"status": "failed"})
            raise PaymentDeclined()
    except PaymentDeclined:
        pass          # the order is still there, the payment is not
```

To manage a transaction by hand, use `beginTransaction`, `commit` and `rollBack`.
`DB.transactionLevel()` returns how deep the current async transaction is. `DB.afterCommit`
callbacks registered inside an async transaction run when it commits, and an `async def` callback is
awaited.

> [!NOTE]
> Sync and async transactions are separate. `DB.transaction()` does not include async queries, and
> `DB.transaction()` does not include sync ones.

<a name="pagination"></a>
## Pagination

```python
users = await User.where("active", True).paginate(15, page=2)
users = await User.orderBy("id").simplePaginate(15)
users = await User.orderBy("id").cursorPaginate(15, cursor=cursor)
```

They return the same paginators as `paginate`, `simplePaginate` and `cursorPaginate`, so `toDict()`,
`links()` and the rest work unchanged. As with the sync methods, pass `page` or `cursor` outside
Venom, or set the [paginator resolvers](/docs/{{version}}/venomorm-standalone#pagination-outside-venom).

<a name="raw-queries"></a>
## Raw Queries

In a Venom application, `from venom import DB` has these methods too, and runs them on the same connection.

```python
users = await DB.select("select * from users where active = ?", [1])
user = await DB.selectOne("select * from users where id = ?", [1])
total = await DB.scalar("select count(*) from users")

await DB.insert("insert into users (id, name) values (?, ?)", [1, "Marc"])
affected = await DB.update("update users set votes = 100 where name = ?", ["Anita"])
deleted = await DB.delete("delete from users where votes < ?", [10])
await DB.statement("drop table users")

async for user in DB.cursor("select * from users"):
    ...
```

`DB.affectingStatement` runs a statement and returns the number of rows it changed, and `DB.unprepared` runs SQL without bindings, such as several statements at once.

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

SQL Server has no async driver that VenomORM can rely on. Awaited, its queries run the sync pymssql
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
await DB.disconnect()            # every connection
await DB.disconnect("analytics") # one connection
```

In FastAPI, for example, do it in the lifespan handler:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    DB.configure(DATABASE)
    yield
    await DB.disconnect()
```

A pool belongs to the event loop that opened it. If a later `asyncio.run` uses a new loop, the pool
opens new connections for it.

<a name="testing"></a>
## Testing

Awaited queries are tested like any other async code. With plain pytest, run each test's work with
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
            await Order.create({"status": "new"})
            return await Order.count()
        finally:
            await DB.disconnect()

    assert asyncio.run(work()) == 1
```

A SQLite file database, as above, runs the async queries through aiosqlite. An in-memory database
also works, and runs them on the sync connection. Sync helpers such as `Schema` and factories can
prepare the data, because both kinds of query see the same database.
