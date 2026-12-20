# Database: Query Builder

- [Introduction](#introduction)
- [Running Database Queries](#running-database-queries)
    - [Retrieving All Rows From a Table](#retrieving-all-rows-from-a-table)
    - [Retrieving a Single Row or Column From a Table](#retrieving-a-single-row-or-column-from-a-table)
    - [Retrieving a List of Column Values](#retrieving-a-list-of-column-values)
    - [Chunking Results](#chunking-results)
    - [Streaming Results Lazily](#streaming-results-lazily)
    - [Aggregates](#aggregates)
- [Select Statements](#select-statements)
    - [Subquery Selects](#subquery-selects)
- [Raw Expressions](#raw-expressions)
    - [Raw Methods](#raw-methods)
- [Joins](#joins)
    - [Subquery Joins](#subquery-joins)
    - [Lateral Joins](#lateral-joins)
- [Unions](#unions)
- [Basic Where Clauses](#basic-where-clauses)
    - [Where Clauses](#where-clauses)
    - [Or Where Clauses](#or-where-clauses)
    - [Where Not Clauses](#where-not-clauses)
    - [Where Any / All / None Clauses](#where-any-all-none-clauses)
    - [JSON Where Clauses](#json-where-clauses)
    - [Additional Where Clauses](#additional-where-clauses)
    - [Logical Grouping](#logical-grouping)
- [Advanced Where Clauses](#advanced-where-clauses)
    - [Where Exists Clauses](#where-exists-clauses)
    - [Subquery Where Clauses](#subquery-where-clauses)
    - [Full Text Where Clauses](#full-text-where-clauses)
- [Ordering, Grouping, Limit and Offset](#ordering-grouping-limit-and-offset)
    - [Ordering](#ordering)
    - [Grouping](#grouping)
    - [Limit and Offset](#limit-and-offset)
- [Conditional Clauses](#conditional-clauses)
- [Before Query Callbacks](#before-query-callbacks)
- [Insert Statements](#insert-statements)
    - [Inserting From a Query](#inserting-from-a-query)
    - [Upserts](#upserts)
- [Update Statements](#update-statements)
    - [Updating JSON Columns](#updating-json-columns)
    - [Update Statements With Joins](#update-statements-with-joins)
    - [Increment and Decrement](#increment-and-decrement)
- [Delete Statements](#delete-statements)
- [Pessimistic Locking](#pessimistic-locking)
- [Bindings](#bindings)
- [Debugging](#debugging)

<a name="introduction"></a>
## Introduction

The query builder gives you a fluent way to create and run database queries. It can do most of what your application needs, and it works the same way on every database Venom supports.

The query builder comes from [VenomORM](/docs/{{version}}/venomorm), Venom's default ORM. It uses `?` placeholders with bound values everywhere, so your application is protected against SQL injection. There is no need to clean or escape the strings you pass to it as values.

> [!WARNING]
> Bindings protect values, not identifiers. Never let user input choose a column or table name, such as the column passed to `orderBy`, without checking it against a list you trust.

<a name="running-database-queries"></a>
## Running Database Queries

<a name="retrieving-all-rows-from-a-table"></a>
### Retrieving All Rows From a Table

Start a query with the `table` method on the `DB` facade. It returns a fluent query builder for that table, which lets you chain more constraints onto the query and finally get its results with `get`:

```python
from venom import Controller, DB, view


class UserController(Controller):
    def index(this):
        """Show a list of all of the application's users."""
        users = DB.table('users').get()

        return view('user.index', {'users': users})
```

```python async
from venom import Controller, DB, view


class UserController(Controller):
    async def index(this):
        """Show a list of all of the application's users."""
        users = await DB.table('users').getAsync()

        return view('user.index', {'users': users})
```

`get` returns a `venomorm.Collection` holding the results. Each result is a `dict`, so you read a column by its key:

```python
users = DB.table('users').get()

for user in users:
    print(user['name'])
```

```python async
users = await DB.table('users').getAsync()

for user in users:
    print(user['name'])
```

> [!NOTE]
> Collections have a long list of methods for mapping and reducing data. See the [collections documentation](/docs/{{version}}/venomorm-collections). Because a collection is a Python `list`, `for`, `len()` and indexing work on it too.

`get` may also take the columns to select, as a shortcut for [`select`](#select-statements):

```python
users = DB.table('users').get('id', 'name')
```

<a name="retrieving-a-single-row-or-column-from-a-table"></a>
### Retrieving a Single Row or Column From a Table

If you need a single row, use `first`. It returns the row as a `dict`, or `None` when nothing matched:

```python
user = DB.table('users').where('name', 'John').first()

return user['email']
```

```python async
user = await DB.table('users').where('name', 'John').firstAsync()

return user['email']
```

When the absence of a row is an error, use `firstOrFail`. On the query builder it raises a `venomorm.QueryException` carrying the query's SQL. On a [VenomORM model query](/docs/{{version}}/venomorm#not-found-exceptions) it raises `ModelNotFound` instead, which Venom answers with a 404:

```python
user = DB.table('users').where('name', 'John').firstOrFail()
```

```python async
user = await DB.table('users').where('name', 'John').firstOrFailAsync()
```

If you only need one value, `value` returns that column of the first row directly:

```python
email = DB.table('users').where('name', 'John').value('email')
```

```python async
email = await DB.table('users').where('name', 'John').valueAsync('email')
```

To get a single row by its `id` column, use `find`:

```python
user = DB.table('users').find(3)
```

```python async
user = await DB.table('users').findAsync(3)
```

When exactly one row should match, use `sole`. It returns that row, and raises a `RecordsNotFoundException` when nothing matched or a `MultipleRecordsFoundException` when more than one row did, so a broken assumption fails loudly instead of quietly picking the first row:

```python
from venomorm import MultipleRecordsFoundException, RecordsNotFoundException

user = DB.table('users').where('email', 'ada@example.com').sole()
```

```python async
from venomorm import MultipleRecordsFoundException, RecordsNotFoundException

user = await DB.table('users').where('email', 'ada@example.com').soleAsync()
```

The exception for several rows carries how many it found, as its `count` attribute. `soleValue` does the same for one column, as `value` does for `first`:

```python
city = DB.table('users').where('email', 'ada@example.com').soleValue('city')
```

<a name="retrieving-a-list-of-column-values"></a>
### Retrieving a List of Column Values

`pluck` returns a collection with the values of a single column. Here, it collects the titles of every role:

```python
titles = DB.table('roles').pluck('title')

for title in titles:
    print(title)

titles.all()   # ['Admin', 'Editor', 'Viewer']
```

```python async
titles = await DB.table('roles').pluckAsync('title')

for title in titles:
    print(title)

titles.all()   # ['Admin', 'Editor', 'Viewer']
```

Pass a second argument to choose the column the collection is keyed by. The result is then a keyed collection, and `all()` returns a `dict`:

```python
titles = DB.table('roles').pluck('title', 'name')

titles['admin']    # 'Admin'
titles.all()       # {'admin': 'Admin', 'editor': 'Editor', 'viewer': 'Viewer'}
```

`implode` joins the values of a column into one string, with the glue you give it:

```python
names = DB.table('users').orderBy('id').implode('name', ', ')

# 'Ada, Grace, Linus'
```

```python async
names = await DB.table('users').orderBy('id').implodeAsync('name', ', ')

# 'Ada, Grace, Linus'
```

<a name="chunking-results"></a>
### Chunking Results

If you work with thousands of rows, use `chunk`. It retrieves a small chunk of results at a time and hands each chunk to a callback, so the whole table never sits in memory at once. The callback receives the chunk and its page number, starting at 1:

```python
def handle(users, page):
    for user in users:
        ...

DB.table('users').orderBy('id').chunk(100, handle)
```

```python async
async def handle(users, page):
    for user in users:
        ...

await DB.table('users').orderBy('id').chunkAsync(100, handle)
```

Return `False` from the callback to stop processing any more chunks:

```python
def handle(users, page):
    # Process the records...
    return False

DB.table('users').orderBy('id').chunk(100, handle)
```

`each` is the same idea, one row at a time. The callback receives the row and its position, and returning `False` stops. The chunk size is the second argument, 1000 by default:

```python
DB.table('users').orderBy('id').each(lambda user, index: print(index, user['name']), 500)
```

The callback may also take only the chunk, when you do not need the page number:

```python
DB.table('users').orderBy('id').chunk(100, lambda users: print(len(users)))
```

> [!WARNING]
> Chunking pages through the results with `limit` and `offset`. Always give the query an `orderBy`, so each chunk picks up where the last one stopped, and be careful when you update the rows you are chunking: if the update changes which rows match the query, rows can be skipped.

If you are updating or deleting rows while chunking through them, use `chunkById` instead. It pages by "rows whose `id` is greater than the last one seen", ordering by `id` for you, so changing rows inside the callback never shifts a page:

```python
def deactivate(users, page):
    DB.table('users') \
        .whereIn('id', [user['id'] for user in users]) \
        .update({'active': False})

DB.table('users').where('active', True).chunkById(100, deactivate)
```

```python async
async def deactivate(users, page):
    await DB.table('users') \
        .whereIn('id', [user['id'] for user in users]) \
        .updateAsync({'active': False})

await DB.table('users').where('active', True).chunkByIdAsync(100, deactivate)
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

`chunkById` takes the key column as its third argument, `id` by default, and the name that column comes back under as the fourth, for when you select it with an alias:

```python
DB.table('users') \
    .select('users.id as user_id', 'name') \
    .chunkById(100, handle, column='users.id', alias='user_id')
```

The key must be in the results, or the method raises a `QueryException`. `chunkByIdDesc` walks the rows from the highest id down, and `eachById` is the one-row-at-a-time form, with the chunk size as its second argument:

```python
DB.table('users').eachById(lambda user, index: print(user['name']), 500)
```

As with `chunk`, returning `False` from the callback stops the walk, and the method then returns `False`.

<a name="streaming-results-lazily"></a>
### Streaming Results Lazily

The `lazy` method works like `chunk`, reading the rows in chunks, but instead of passing each chunk to a callback it returns a `LazyCollection`. You iterate it as one stream of rows, and a new chunk is fetched only when the previous one is used up:

```python
for user in DB.table('users').orderBy('id').lazy():
    ...
```

```python async
async for user in DB.table('users').orderBy('id').lazyAsync():
    ...
```

The chunk size is the first argument, 1000 by default. Nothing runs until you start reading, and you may chain the lazy collection's methods, which only fetch what they need:

```python
names = DB.table('users').orderBy('id').lazy(500).take(10).pluck('name').all()
```

Like `chunk`, `lazy` needs an `orderBy` and raises a `QueryException` without one. If you update the rows while iterating over them, use `lazyById` or `lazyByIdDesc`, which page by id as `chunkById` does and take the same `column` and `alias` arguments:

```python
for user in DB.table('users').where('active', True).lazyById(200, column='id'):
    DB.table('users').where('id', user['id']).update({'active': False})
```

```python async
async for user in DB.table('users').where('active', True).lazyByIdAsync(200, column='id'):
    await DB.table('users').where('id', user['id']).updateAsync({'active': False})
```

`cursor` runs the query once and reads its rows from the database driver one at a time. It also returns a `LazyCollection`:

```python
for user in DB.table('users').cursor():
    ...
```

```python async
async for user in DB.table('users').cursorAsync():
    ...
```

> [!NOTE]
> On SQLite, `cursor` streams the rows from disk. The MySQL and PostgreSQL drivers read the whole result into memory before the first row is handed over, as PHP's PDO does in Laravel, so for a very large table on those databases use `lazyById` instead.

A `LazyCollection` has most of the methods of a regular collection. See the [collections documentation](/docs/{{version}}/venomorm-collections) for the list.

<a name="aggregates"></a>
### Aggregates

The query builder has methods for aggregate values: `count`, `max`, `min`, `avg` (and its alias `average`) and `sum`. Call any of them after building your query:

```python
users = DB.table('users').count()

price = DB.table('orders').max('price')
```

```python async
users = await DB.table('users').countAsync()

price = await DB.table('orders').maxAsync('price')
```

You may combine them with other clauses to fine-tune the aggregate:

```python
price = DB.table('orders').where('finalized', 1).avg('price')
```

`count` returns an `int` and takes a column name, `*` by default. `sum` returns `0` when no row matched; `avg`, `max` and `min` return `None`.

#### Determining if Rows Exist

Instead of `count` to find out whether any row matches, use `exists` and `doesntExist`:

```python
if DB.table('orders').where('finalized', 1).exists():
    ...

if DB.table('orders').where('finalized', 1).doesntExist():
    ...
```

```python async
if await DB.table('orders').where('finalized', 1).existsAsync():
    ...

if await DB.table('orders').where('finalized', 1).doesntExistAsync():
    ...
```

<a name="select-statements"></a>
## Select Statements

#### Specifying a Select Clause

You may not always want every column. The `select` method chooses the columns, with `as` for an alias:

```python
users = DB.table('users').select('name', 'email as user_email').get()
```

`distinct` makes the query return distinct results:

```python
users = DB.table('users').distinct().select('city').get()
```

If you already have a query and want to add a column to its select clause, use `addSelect`:

```python
query = DB.table('users').select('name')

users = query.addSelect('age').get()
```

Columns may be qualified with their table, as in `users.name`; the builder quotes each part for your database. A column may also be a path into a JSON column, such as `meta->tags[0] as first_tag`; see [JSON where clauses](#json-where-clauses).

<a name="subquery-selects"></a>
### Subquery Selects

`selectSub` adds a subquery to the select clause under an alias. The subquery may be a query you built, or a callable that fills one in:

```python
postCount = DB.table('posts') \
    .selectRaw('count(*)') \
    .whereColumn('posts.user_id', 'users.id')

users = DB.table('users') \
    .select('id', 'name') \
    .selectSub(postCount, 'posts_count') \
    .get()
```

You may do the same with `select` or `addSelect` by passing a `dict` of aliases to subqueries. When `addSelect` adds a subquery to a query that selects nothing yet, the table's own columns are kept:

```python
lastLogin = DB.table('logins') \
    .select('at') \
    .whereColumn('logins.user_id', 'users.id') \
    .orderByDesc('at') \
    .limit(1)

users = DB.table('users').addSelect({'last_login': lastLogin}).get()

# select "users".*, (select "at" from "logins" where ... limit 1) as "last_login" from "users"
```

#### From Subqueries

`fromSub` selects from a subquery instead of a table. Give the subquery an alias to refer to its columns. `DB.query()`, on VenomORM's `DB` facade, starts a query with no table yet:

```python
from venomorm import DB

totals = DB.table('orders') \
    .selectRaw('user_id, sum(total) as spent') \
    .groupBy('user_id')

bigSpenders = DB.query() \
    .fromSub(totals, 'totals') \
    .where('spent', '>', 1000) \
    .get()
```

`fromRaw` replaces the `from` clause with raw SQL, with optional bindings:

```python
DB.query().fromRaw('(select ? as n) as "t"', [3]).get()
```

<a name="raw-expressions"></a>
## Raw Expressions

Sometimes you need to put an arbitrary string into a query. Create a raw expression with `DB.raw`:

```python
from venomorm import DB

users = DB.table('users') \
    .select(DB.raw('count(*) as user_count, status')) \
    .where('status', '<>', 1) \
    .groupBy('status') \
    .get()
```

A raw expression goes into the query as written, unquoted and unbound.

> [!NOTE]
> `DB.raw` is a method of VenomORM's `DB` facade, so import `DB` from `venomorm` to use it. `from venom import DB` covers raw SQL statements and `DB.table()`. The class behind it is importable too: `from venomorm import Expression`.

> [!WARNING]
> Raw statements are injected into the query as strings, so be very careful to avoid creating SQL injection holes.

<a name="raw-methods"></a>
### Raw Methods

Instead of `DB.raw`, you may use the raw methods below to put a raw expression into one part of your query. Each takes the SQL and, optionally, a list of bindings.

#### `selectRaw`

`selectRaw` adds a raw expression to the select clause:

```python
orders = DB.table('orders') \
    .selectRaw('price * ? as price_with_tax', [1.0825]) \
    .get()
```

#### `whereRaw / orWhereRaw`

`whereRaw` and `orWhereRaw` add a raw `where` clause:

```python
orders = DB.table('orders') \
    .whereRaw('price > ? and state = ?', [200, 'TX']) \
    .get()
```

#### `havingRaw`

`havingRaw` adds a raw string as the value of the `having` clause:

```python
orders = DB.table('orders') \
    .select('department', DB.raw('SUM(price) as total_sales')) \
    .groupBy('department') \
    .havingRaw('SUM(price) > ?', [2500]) \
    .get()
```

#### `orderByRaw`

`orderByRaw` adds a raw string as the `order by` clause:

```python
orders = DB.table('orders') \
    .orderByRaw('updated_at - created_at DESC') \
    .get()
```

#### `groupByRaw`

`groupByRaw` adds a raw string to the `group by` clause:

```python
orders = DB.table('orders') \
    .select('city', 'state') \
    .groupByRaw('city, state') \
    .get()
```

<a name="joins"></a>
## Joins

#### Inner Join Clause

The `join` method adds an inner join. Its first argument is the table to join; the rest are the column constraints of the join. You may join several tables in one query:

```python
users = DB.table('users') \
    .join('contacts', 'users.id', '=', 'contacts.user_id') \
    .join('orders', 'users.id', '=', 'orders.user_id') \
    .select('users.*', 'contacts.phone', 'orders.price') \
    .get()
```

When the operator is `=`, you may leave it out: `.join('contacts', 'users.id', 'contacts.user_id')`.

Tables may be aliased with `as`, or with the second argument of `DB.table`:

```python
DB.table('users as u').join('posts as p', 'u.id', '=', 'p.user_id').select('u.name', 'p.title').get()

DB.table('users', 'u').where('u.active', 1).get()
```

#### Left Join and Right Join Clause

For a left join or a right join, use `leftJoin` or `rightJoin`. They take the same arguments as `join`:

```python
users = DB.table('users') \
    .leftJoin('posts', 'users.id', '=', 'posts.user_id') \
    .get()

users = DB.table('users') \
    .rightJoin('posts', 'users.id', '=', 'posts.user_id') \
    .get()
```

#### Cross Join Clause

`crossJoin` adds a cross join, the cartesian product of both tables:

```python
sizes = DB.table('sizes') \
    .crossJoin('colors') \
    .get()
```

#### Advanced Join Clauses

For more complex joins, pass a callable as the second argument. It receives a `JoinClause`, whose `on`, `orOn`, `where` and `orWhere` methods build the join's conditions. `on` compares two columns; `where` compares a column to a bound value:

```python
DB.table('users') \
    .join('contacts', lambda join: join.on('users.id', '=', 'contacts.user_id').orOn('users.email', '=', 'contacts.email')) \
    .get()

DB.table('users') \
    .leftJoin('posts', lambda join: join.on('users.id', '=', 'posts.user_id').where('posts.published', True)) \
    .get()
```

The second query produces:

```sql
select * from "users" left join "posts" on "users"."id" = "posts"."user_id" and "posts"."published" = ?
```

<a name="subquery-joins"></a>
### Subquery Joins

`joinSub`, `leftJoinSub` and `rightJoinSub` join a query to a subquery. Each takes the subquery, an alias for it, and the join's columns, as `join` does. Here, every user is joined to the time of their latest published post:

```python
latestPosts = DB.table('posts') \
    .selectRaw('user_id, MAX(created_at) as last_post_created_at') \
    .where('is_published', True) \
    .groupBy('user_id')

users = DB.table('users') \
    .joinSub(latestPosts, 'latest_posts', 'users.id', '=', 'latest_posts.user_id') \
    .get()
```

The fourth argument may be a callable, as with [advanced joins](#joins), to build the `on` conditions yourself.

<a name="lateral-joins"></a>
### Lateral Joins

A lateral join lets a subquery read the columns of the row it is joined to, which makes "the latest three posts of each user" a single query. `joinLateral` and `leftJoinLateral` take the subquery and an alias; the join has no `on` conditions, because the subquery does the matching itself:

```python
latestPosts = DB.table('posts') \
    .select('id as post_id', 'title as post_title', 'created_at as post_created_at') \
    .whereColumn('user_id', 'users.id') \
    .orderBy('created_at', 'desc') \
    .limit(3)

users = DB.table('users') \
    .joinLateral(latestPosts, 'latest_posts') \
    .get()
```

> [!WARNING]
> Lateral joins are supported on PostgreSQL and on MySQL 8.0.14 or later. SQLite has none, so compiling a query with a lateral join there raises a `QueryException`.

<a name="unions"></a>
## Unions

The `union` method combines two queries. `unionAll` keeps duplicate rows:

```python
first = DB.table('users').whereNull('first_name')

users = DB.table('users') \
    .whereNull('last_name') \
    .union(first) \
    .get()
```

An `orderBy`, `limit` or `offset` called after `union` applies to the combined result.

> [!WARNING]
> VenomORM wraps each side of a union in parentheses. MySQL, MariaDB and PostgreSQL accept that; SQLite does not, so unions currently fail on SQLite.

<a name="basic-where-clauses"></a>
## Basic Where Clauses

<a name="where-clauses"></a>
### Where Clauses

The `where` method adds a `where` clause. Its most basic form takes three arguments: the column, an operator, and the value to compare against.

For example, this query retrieves users whose `votes` column equals `100` and whose `age` is greater than `35`:

```python
users = DB.table('users') \
    .where('votes', '=', 100) \
    .where('age', '>', 35) \
    .get()
```

For convenience, when you want to check that a column is equal to a value, pass the value as the second argument and the `=` operator is implied:

```python
users = DB.table('users').where('votes', 100).get()
```

You may use any operator your database supports, such as `>=`, `<>`, `like`, `not like` or `ilike`:

```python
users = DB.table('users').where('votes', '>=', 100).get()

users = DB.table('users').where('votes', '<>', 100).get()

users = DB.table('users').where('name', 'like', 'T%').get()
```

You may also pass several conditions at once, as a list of lists, or as a `dict` of columns and the values they must equal:

```python
users = DB.table('users').where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
]).get()

users = DB.table('users').where({'status': 1, 'role': 'admin'}).get()
```

Comparing to `None` writes `is null`: `where('deleted_at', None)` is the same as `whereNull('deleted_at')`, and `where('deleted_at', '!=', None)` is the same as `whereNotNull('deleted_at')`.

<a name="or-where-clauses"></a>
### Or Where Clauses

Chained `where` calls are joined with `and`. `orWhere` joins a clause with `or` instead, and takes the same arguments:

```python
users = DB.table('users') \
    .where('votes', '>', 100) \
    .orWhere('name', 'John') \
    .get()
```

To group an `or` condition in parentheses, pass a callable as the first argument:

```python
users = DB.table('users') \
    .where('votes', '>', 100) \
    .orWhere(lambda query: query.where('name', 'Abigail').where('votes', '>', 50)) \
    .get()
```

The example above produces this SQL:

```sql
select * from "users" where "votes" > ? or ("name" = ? and "votes" > ?)
```

> [!WARNING]
> Always group `orWhere` calls when other constraints apply to the query, such as a model's soft delete constraint, to avoid unexpected results.

<a name="where-not-clauses"></a>
### Where Not Clauses

`whereNot` negates a condition, or a group of conditions. This query excludes products on clearance and products priced under ten:

```python
products = DB.table('products') \
    .whereNot(lambda query: query.where('clearance', True).orWhere('price', '<', 10)) \
    .get()
```

It takes the same arguments as `where`, so a single condition works too:

```python
users = DB.table('users').whereNot('name', 'Ada').get()

# select * from "users" where not ("name" = ?)
```

`orWhereNot` joins the negated condition with `or`.

<a name="where-any-all-none-clauses"></a>
### Where Any / All / None Clauses

Sometimes you need to apply the same condition to several columns. For example, to find users whose name, email or phone contains a search term, use `whereAny`:

```python
users = DB.table('users') \
    .where('active', True) \
    .whereAny(['name', 'email', 'phone'], 'like', 'Example%') \
    .get()
```

The query above produces this SQL:

```sql
select * from "users" where "active" = ? and ("name" like ? or "email" like ? or "phone" like ?)
```

`whereAll` matches only when every column meets the condition:

```python
posts = DB.table('posts') \
    .where('published', True) \
    .whereAll(['title', 'content'], 'like', '%Venom%') \
    .get()
```

```sql
select * from "posts" where "published" = ? and ("title" like ? and "content" like ?)
```

`whereNone` matches only when no column meets it:

```python
albums = DB.table('albums') \
    .where('published', True) \
    .whereNone(['title', 'lyrics', 'tags'], 'like', '%explicit%') \
    .get()
```

```sql
select * from "albums" where "published" = ? and not ("title" like ? or "lyrics" like ? or "tags" like ?)
```

As with `where`, you may leave out the operator to compare with `=`. `orWhereAny`, `orWhereAll` and `orWhereNone` join the group with `or`.

<a name="json-where-clauses"></a>
### JSON Where Clauses

The query builder can query JSON columns on SQLite, MySQL and PostgreSQL, writing each database's own JSON functions for you. Point into a JSON column with the `->` operator:

```python
users = DB.table('users') \
    .where('preferences->dining->meal', 'salad') \
    .get()
```

A segment ending in `[n]` reads an array element, so `options->languages[0]` is the first language. JSON paths work in `select`, `orderBy`, `groupBy`, `pluck` and `value` too:

```python
row = DB.table('users').select('name', 'meta->tags[1] as second_tag').first()

teams = DB.table('users').orderBy('id').pluck('meta->team')
```

Comparing a path with `True` or `False` compares it with the JSON boolean, so `where('meta->active', True)` finds rows whose `active` is the JSON value `true`.

`whereJsonContains` checks that a JSON array holds a value:

```python
users = DB.table('users') \
    .whereJsonContains('options->languages', 'en') \
    .get()
```

Pass a list to require every value in it:

```python
users = DB.table('users') \
    .whereJsonContains('options->languages', ['en', 'de']) \
    .get()
```

`whereJsonDoesntContain` is the negation. On MySQL and PostgreSQL you may also pass a `dict` to check that a JSON object contains those keys and values.

> [!WARNING]
> SQLite has no `json_contains`, so there the builder checks each wanted value against `json_each` of the array. That handles single values and lists, but passing a `dict` raises a `QueryException` on SQLite.

`whereJsonContainsKey` checks that a key, or an array index, exists in the JSON, and `whereJsonDoesntContainKey` that it does not:

```python
users = DB.table('users') \
    .whereJsonContainsKey('preferences->dietary_requirements') \
    .get()

users = DB.table('users') \
    .whereJsonContainsKey('options->languages[1]') \
    .get()
```

On PostgreSQL the column must be given with a path, such as `options->languages`; a bare column raises a `QueryException`.

`whereJsonLength` compares the length of a JSON array. Leave out the operator for `=`:

```python
users = DB.table('users') \
    .whereJsonLength('options->languages', 0) \
    .get()

users = DB.table('users') \
    .whereJsonLength('options->languages', '>', 1) \
    .get()
```

Each of these has an `or` form: `orWhereJsonContains`, `orWhereJsonDoesntContain`, `orWhereJsonContainsKey`, `orWhereJsonDoesntContainKey` and `orWhereJsonLength`.

<a name="additional-where-clauses"></a>
### Additional Where Clauses

**whereLike / orWhereLike / whereNotLike / orWhereNotLike**

`whereLike` adds a pattern match that ignores case by default:

```python
users = DB.table('users').whereLike('name', '%john%').get()
```

Pass `caseSensitive=True` for a match that respects case:

```python
users = DB.table('users').whereLike('name', '%John%', caseSensitive=True).get()
```

`orWhereLike` joins with `or`, and `whereNotLike` and `orWhereNotLike` exclude the rows that match:

```python
users = DB.table('users').whereNotLike('name', '%john%').get()
```

Each database is asked in its own terms. On PostgreSQL the case-insensitive match is `ilike` and the case-sensitive one `like`. On MySQL it is `like`, which follows the column's collation (case-insensitive for the default collations), and `like binary` when case matters. SQLite's `like` ignores ASCII case, so a case-sensitive match there is written as `glob`, with your `%` and `_` wildcards converted for you.

**whereIn / whereNotIn / orWhereIn / orWhereNotIn**

`whereIn` checks that a column's value is in the given list:

```python
users = DB.table('users').whereIn('id', [1, 2, 3]).get()
```

`whereNotIn` checks that it is not:

```python
users = DB.table('users').whereNotIn('id', [1, 2, 3]).get()
```

An empty list is safe: `whereIn('id', [])` matches nothing and `whereNotIn('id', [])` matches everything.

You may also pass a query as the second argument, or a callable that builds one, to compare against a subquery:

```python
activeUsers = DB.table('users').select('id').where('is_active', 1)

comments = DB.table('comments').whereIn('user_id', activeUsers).get()

comments = DB.table('comments').whereIn('user_id', lambda query: query.from_('users').select('id').where('is_active', 1)).get()
```

> [!NOTE]
> Laravel's builder method `from` is spelled `from_` in Venom, because `from` is a Python keyword. `table` is an alias you may use instead.

**whereIntegerInRaw / whereIntegerNotInRaw**

For a very long list of integer ids, `whereIntegerInRaw` and `whereIntegerNotInRaw` write the integers into the SQL instead of binding each one, which keeps the query under the driver's limit on bindings. Every value goes through `int()` first, so anything that is not an integer raises a `ValueError` instead of reaching the SQL:

```python
users = DB.table('users').whereIntegerInRaw('id', range(1, 10000)).get()
```

`orWhereIntegerInRaw` and `orWhereIntegerNotInRaw` join with `or`.

**whereBetween / orWhereBetween**

`whereBetween` checks that a column's value is between two values:

```python
users = DB.table('users').whereBetween('votes', [1, 100]).get()
```

**whereNotBetween / orWhereNotBetween**

`whereNotBetween` checks that it lies outside them:

```python
users = DB.table('users').whereNotBetween('votes', [1, 100]).get()
```

**whereBetweenColumns / whereNotBetweenColumns / orWhereBetweenColumns / orWhereNotBetweenColumns**

`whereBetweenColumns` checks that a column's value is between the values of two other columns of the same row:

```python
patients = DB.table('patients') \
    .whereBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight']) \
    .get()
```

`whereNotBetweenColumns` checks that it lies outside them.

**whereValueBetween / whereValueNotBetween / orWhereValueBetween / orWhereValueNotBetween**

`whereValueBetween` turns that around: it checks that a value you give is between two columns of the row:

```python
products = DB.table('products') \
    .whereValueBetween(100, ['min_price', 'max_price']) \
    .get()

# select * from "products" where ? between "min_price" and "max_price"
```

`whereValueNotBetween` checks that the value lies outside them.

**whereNull / whereNotNull / orWhereNull / orWhereNotNull**

`whereNull` checks that a column is `NULL`, and `whereNotNull` that it is not. Both accept a list of columns:

```python
users = DB.table('users').whereNull('updated_at').get()

users = DB.table('users').whereNotNull(['email_verified_at', 'phone']).get()
```

**whereDate**

`whereDate` compares a column's value against a date, ignoring the time:

```python
import datetime

users = DB.table('users').whereDate('created_at', '2016-12-31').get()

users = DB.table('users').whereDate('created_at', '>=', datetime.date(2016, 12, 31)).get()
```

A `date` or `datetime` value is reduced to its `YYYY-MM-DD` part.

**whereMonth / whereDay / whereYear / whereTime**

`whereMonth` compares a column's value against a month of the year:

```python
users = DB.table('users').whereMonth('created_at', '12').get()
```

`whereDay` compares against a day of the month:

```python
users = DB.table('users').whereDay('created_at', '31').get()
```

`whereYear` compares against a year:

```python
users = DB.table('users').whereYear('created_at', '2016').get()
```

`whereTime` compares against a time of day:

```python
users = DB.table('users').whereTime('created_at', '=', '11:20:45').get()
```

Each accepts an operator before the value, and each has an `or` form: `orWhereDate`, `orWhereMonth`, `orWhereDay`, `orWhereYear` and `orWhereTime`. Days and months may be given as numbers or as `date` values; the builder pads them as each database returns them, and SQLite compares through `strftime`, PostgreSQL through casts and `extract`.

**wherePast / whereFuture / whereToday / whereBeforeToday / whereAfterToday**

`wherePast` and `whereFuture` check whether a column's value is before or after the current moment:

```python
invoices = DB.table('invoices').wherePast('due_at').get()

invoices = DB.table('invoices').whereFuture('due_at').get()
```

`whereNowOrPast` and `whereNowOrFuture` include the current moment as well:

```python
invoices = DB.table('invoices').whereNowOrPast('due_at').get()

invoices = DB.table('invoices').whereNowOrFuture('due_at').get()
```

`whereToday`, `whereBeforeToday` and `whereAfterToday` compare the date part of a column with today's date:

```python
invoices = DB.table('invoices').whereToday('due_at').get()

invoices = DB.table('invoices').whereBeforeToday('due_at').get()

invoices = DB.table('invoices').whereAfterToday('due_at').get()
```

`whereTodayOrBefore` and `whereTodayOrAfter` include today. Each method accepts a list of columns, which must all match, and has an `or` form, such as `orWherePast` or `orWhereToday`. The current time comes from VenomORM's clock, the same one its timestamps use.

**whereColumn / orWhereColumn**

`whereColumn` checks that two columns are equal, or compares them with an operator:

```python
users = DB.table('users').whereColumn('first_name', 'last_name').get()

users = DB.table('users').whereColumn('updated_at', '>', 'created_at').get()
```

You may also pass a list of comparisons. They are grouped and joined with `and`:

```python
users = DB.table('users').whereColumn([
    ['first_name', '=', 'last_name'],
    ['updated_at', '>', 'created_at'],
]).get()
```

<a name="logical-grouping"></a>
### Logical Grouping

Sometimes you need to group several `where` clauses in parentheses. Pass a callable to `where`, and the clauses it adds are grouped:

```python
users = DB.table('users') \
    .where('name', '=', 'John') \
    .where(lambda query: query.where('votes', '>', 100).orWhere('title', '=', 'Admin')) \
    .get()
```

The callable receives a query builder to add constraints to. The example produces:

```sql
select * from "users" where "name" = ? and ("votes" > ? or "title" = ?)
```

When a group needs more than one line, write a function:

```python
def popularOrAdmin(query):
    query.where('votes', '>', 100)
    query.orWhere('title', '=', 'Admin')

users = DB.table('users').where('name', 'John').where(popularOrAdmin).get()
```

> [!NOTE]
> Laravel passes a closure: `->where(function (Builder $query) { ... })`. A Python `lambda` holds a single expression, which works because the builder's methods return the builder and chain. For anything longer, a small `def` reads better.

<a name="advanced-where-clauses"></a>
## Advanced Where Clauses

<a name="where-exists-clauses"></a>
### Where Exists Clauses

`whereExists` writes a `where exists` clause. It takes a callable that builds the subquery:

```python
users = DB.table('users') \
    .whereExists(lambda query: query.from_('orders').whereColumn('orders.user_id', 'users.id')) \
    .get()
```

You may also pass a query you built already:

```python
orders = DB.table('orders').whereColumn('orders.user_id', 'users.id')

users = DB.table('users').whereExists(orders).get()
```

Both produce:

```sql
select * from "users" where exists (select * from "orders" where "orders"."user_id" = "users"."id")
```

`whereNotExists` writes `where not exists` and takes the same arguments.

<a name="subquery-where-clauses"></a>
### Subquery Where Clauses

Sometimes you need to compare a column to the result of a subquery. Pass the column, the operator, and a callable that builds the subquery:

```python
users = DB.table('users') \
    .where('votes', '>', lambda query: query.from_('posts').selectRaw('count(*)')) \
    .get()
```

```sql
select * from "users" where "votes" > (select count(*) from "posts")
```

<a name="full-text-where-clauses"></a>
### Full Text Where Clauses

`whereFullText` and `orWhereFullText` add full text search clauses. On MySQL, the columns need a [full text index](/docs/{{version}}/migrations#creating-indexes), which you add in a migration with `table.fullText(...)`:

```python
users = DB.table('users') \
    .whereFullText('bio', 'web developer') \
    .get()
```

Pass a list to search several columns at once:

```python
posts = DB.table('posts') \
    .whereFullText(['title', 'body'], 'query builder') \
    .get()
```

Each database writes its own search:

- **MySQL** writes `match (...) against (? in natural language mode)`. Pass `{'mode': 'boolean'}` as the third argument for boolean mode, or `{'expanded': True}` for query expansion.
- **PostgreSQL** writes `to_tsvector(...) @@ plainto_tsquery(...)` with the `english` configuration. Pass `{'language': 'french'}` to choose another, and `{'mode': 'phrase'}` or `{'mode': 'websearch'}` for `phraseto_tsquery` or `websearch_to_tsquery`.
- **SQLite** has no full text index here, so the builder falls back to `like '%...%'` on each column, joined with `or`. It finds rows that contain the whole search text, without ranking or stemming.

```python
posts = DB.table('posts') \
    .whereFullText('body', '+venom -laravel', {'mode': 'boolean'}) \
    .get()
```

<a name="ordering-grouping-limit-and-offset"></a>
## Ordering, Grouping, Limit and Offset

<a name="ordering"></a>
### Ordering

#### The `orderBy` Method

`orderBy` sorts the results by a column. The second argument is the direction, `asc` or `desc`:

```python
users = DB.table('users') \
    .orderBy('name', 'desc') \
    .get()
```

To sort by several columns, call `orderBy` again:

```python
users = DB.table('users') \
    .orderBy('name', 'desc') \
    .orderBy('email', 'asc') \
    .get()
```

Any other direction raises a `QueryException`. `orderByDesc('name')` is shorthand for `orderBy('name', 'desc')`.

#### The `latest` and `oldest` Methods

`latest` and `oldest` order by a date. They use the `created_at` column unless you pass another:

```python
user = DB.table('users').latest().first()

user = DB.table('users').oldest('updated_at').first()
```

#### Random Ordering

`inRandomOrder` sorts the results randomly, for example to fetch a random user:

```python
randomUser = DB.table('users').inRandomOrder().first()
```

On MySQL you may pass a seed, `inRandomOrder(7)`, to get the same order again on later queries. SQLite and PostgreSQL ignore the seed.

#### Ordering by a Subquery

`orderBy` also accepts a query, or a callable that builds one, and orders by the value it selects. Here, users are ordered by their latest login:

```python
users = DB.table('users') \
    .orderBy(
        DB.table('logins').select('at').whereColumn('logins.user_id', 'users.id').orderByDesc('at').limit(1),
        'desc',
    ) \
    .get()
```

#### Removing Existing Orderings

`reorder` removes every ordering from the query:

```python
query = DB.table('users').orderBy('name')

unorderedUsers = query.reorder().get()
```

Pass a column and direction to replace the orderings with a new one:

```python
usersByEmail = query.reorder('email', 'desc').get()
```

<a name="grouping"></a>
### Grouping

#### The `groupBy` and `having` Methods

`groupBy` and `having` group the results. `having` takes a column, an operator and a value, and `orHaving` joins with `or`:

```python
users = DB.table('users') \
    .groupBy('account_id') \
    .having('account_id', '>', 100) \
    .get()
```

You may pass several columns to `groupBy`:

```python
users = DB.table('users') \
    .groupBy('first_name', 'status') \
    .having('account_id', '>', 100) \
    .get()
```

`havingBetween` keeps the groups whose value lies in a range, and `havingNotBetween` the ones outside it. The column may be a raw expression, so you can filter on an aggregate:

```python
from venomorm import DB

report = DB.table('orders') \
    .selectRaw('customer_id, count(*) as number_of_orders') \
    .groupBy('customer_id') \
    .havingBetween(DB.raw('count(*)'), [5, 15]) \
    .get()
```

`havingNull` and `havingNotNull` check a grouped column for `NULL`, and take a list of columns too:

```python
cities = DB.table('users') \
    .select('city') \
    .groupBy('city') \
    .havingNotNull('city') \
    .get()
```

`orHavingBetween`, `orHavingNull` and `orHavingNotNull` join with `or`. To group by a raw expression, see [`groupByRaw`](#raw-methods).

For a `having` clause on an aggregate, use [`havingRaw`](#raw-methods).

<a name="limit-and-offset"></a>
### Limit and Offset

`limit` and `offset` restrict the number of results, or skip some. `take` and `skip` are aliases:

```python
users = DB.table('users') \
    .offset(10) \
    .limit(5) \
    .get()

users = DB.table('users').skip(10).take(5).get()
```

`forPage` computes both from a page number and a page size:

```python
users = DB.table('users').forPage(3, 15).get()   # rows 31 to 45
```

For full pagination, with totals and links, see the [pagination documentation](/docs/{{version}}/pagination).

<a name="conditional-clauses"></a>
## Conditional Clauses

Sometimes a clause should apply only when something is true, for example a filter the request asked for. The `when` method runs its callable only when the first argument is truthy. The callable receives the query and the value:

```python
role = request.input('role')

users = DB.table('users') \
    .when(role, lambda query, role: query.where('role_id', role)) \
    .get()
```

A third argument is a callable that runs when the condition is falsy. Use it for a default:

```python
sortByVotes = request.boolean('sort_by_votes')

users = DB.table('users') \
    .when(sortByVotes,
          lambda query, value: query.orderBy('votes'),
          lambda query, value: query.orderBy('name')) \
    .get()
```

`unless` is the opposite: it runs the callable when the condition is falsy.

```python
users = DB.table('users') \
    .unless(request.boolean('include_banned'), lambda query, value: query.where('banned', 0)) \
    .get()
```

`tap` runs a callable with the query and returns the query, which is handy for applying a reusable function:

```python
def onlyActive(query):
    query.where('active', 1)

users = DB.table('users').tap(onlyActive).get()
```

<a name="before-query-callbacks"></a>
## Before Query Callbacks

`beforeQuery` registers a callable that receives the query just before it is compiled or run. Unlike `tap`, which runs at once, the callback waits until the query reaches a terminal method (`get`, `count`, `pluck`, `exists`, `update`, `delete`, the chunking and lazy methods, `toSql` and the rest), and then runs once:

```python
def onlyAdults(query):
    query.where('age', '>=', 18)

adults = DB.table('people').beforeQuery(onlyAdults).count()

# select count(*) as aggregate from "people" where "age" >= ?
```

A copy made with `clone()` before the query ran keeps its own copy of the callbacks. VenomORM's [global scopes](/docs/{{version}}/venomorm#global-scopes) are applied the same way, so they reach every terminal method of a model query.

<a name="insert-statements"></a>
## Insert Statements

The `insert` method inserts rows. Pass a `dict` of column names and values:

```python
DB.table('users').insert({
    'email': 'kayla@example.com',
    'votes': 0,
})
```

```python async
await DB.table('users').insertAsync({
    'email': 'kayla@example.com',
    'votes': 0,
})
```

You may insert several rows at once by passing a list of dicts. Every row is written with the columns of the first one:

```python
DB.table('users').insert([
    {'email': 'picard@example.com', 'votes': 0},
    {'email': 'janeway@example.com', 'votes': 0},
])
```

`insertOrIgnore` skips rows that would break a unique constraint. It writes `insert or ignore` on SQLite, `insert ignore` on MySQL and `on conflict do nothing` on PostgreSQL:

```python
DB.table('users').insertOrIgnore([
    {'id': 1, 'email': 'sisko@example.com'},
    {'id': 2, 'email': 'archer@example.com'},
])
```

#### Auto-Incrementing IDs

If the table has an auto-incrementing id, `insertGetId` inserts a row and returns its id:

```python
id = DB.table('users').insertGetId({'email': 'john@example.com', 'votes': 0})
```

```python async
id = await DB.table('users').insertGetIdAsync({'email': 'john@example.com', 'votes': 0})
```

On PostgreSQL the builder adds `returning "id"` to the insert for you. If the key column has another name, pass it as the second argument: `insertGetId({...}, 'user_id')`.

<a name="inserting-from-a-query"></a>
### Inserting From a Query

`insertUsing` inserts the rows a query selects, in a single `insert into ... select` statement, so the rows never travel through Python. The first argument lists the columns to fill, in the order the query selects them; it returns the number of rows inserted:

```python
inserted = DB.table('pruned_users').insertUsing(
    ['id', 'name', 'email', 'email_verified_at'],
    DB.table('users')
        .select('id', 'name', 'email', 'email_verified_at')
        .where('updated_at', '<=', '2025-01-01'),
)
```

`insertOrIgnoreUsing` does the same and skips rows that would break a unique constraint, as `insertOrIgnore` does.

<a name="upserts"></a>
### Upserts

`upsert` inserts rows that do not exist yet and updates the ones that do. The first argument is the rows. The second lists the columns that identify a row uniquely. The third lists the columns to update when the row exists already:

```python
DB.table('flights').upsert(
    [
        {'departure': 'Oakland', 'destination': 'San Diego', 'price': 99},
        {'departure': 'Chicago', 'destination': 'New York', 'price': 150},
    ],
    ['departure', 'destination'],
    ['price'],
)
```

```python async
await DB.table('flights').upsertAsync(
    [
        {'departure': 'Oakland', 'destination': 'San Diego', 'price': 99},
        {'departure': 'Chicago', 'destination': 'New York', 'price': 150},
    ],
    ['departure', 'destination'],
    ['price'],
)
```

Leave out the third argument and every column that is not in the second is updated. `upsert` returns the number of rows the statement affected.

> [!WARNING]
> On SQLite and PostgreSQL, the columns in the second argument must have a primary or unique index. MySQL and MariaDB ignore the second argument and use the table's own primary and unique indexes.

<a name="update-statements"></a>
## Update Statements

The `update` method updates existing rows. It takes a `dict` of the columns to change and returns the number of rows affected. Constrain it with `where` clauses:

```python
affected = DB.table('users') \
    .where('id', 1) \
    .update({'votes': 1})
```

```python async
affected = await DB.table('users') \
    .where('id', 1) \
    .updateAsync({'votes': 1})
```

#### Update or Insert

`updateOrInsert` updates the rows matching its first argument, or inserts one when nothing matches. The second argument is the values to set:

```python
DB.table('users').updateOrInsert(
    {'email': 'john@example.com', 'name': 'John'},
    {'votes': '2'},
)
```

```python async
await DB.table('users').updateOrInsertAsync(
    {'email': 'john@example.com', 'name': 'John'},
    {'votes': '2'},
)
```

When it inserts, the new row has the columns of both arguments.

<a name="updating-json-columns"></a>
### Updating JSON Columns

To change one key inside a JSON column, use the `->` syntax in the key of the update. The rest of the JSON is kept:

```python
affected = DB.table('users')     .where('id', 1)     .update({'options->enabled': True})
```

Nested paths work, as does mixing JSON keys with ordinary columns in the same update. A `NULL` column starts as an empty object. Booleans, numbers, strings, lists and dicts are written as their JSON values:

```python
DB.table('users').where('id', 1).update({
    'meta->profile->theme': 'dark',
    'meta->tags': ['admin', 'beta'],
    'name': 'Ada',
})
```

The builder writes `json_set` on SQLite and MySQL, and `jsonb_set` on PostgreSQL.

<a name="update-statements-with-joins"></a>
### Update Statements With Joins

`update` and `delete` honour the query's joins on every database. Use them to change rows chosen through another table:

```python
DB.table('users')     .join('bans', 'bans.user_id', '=', 'users.id')     .where('bans.active', True)     .update({'users.banned': True})
```

MySQL writes the join into the `update` itself. SQLite and PostgreSQL have no such syntax, so the builder updates the rows whose row id (`rowid`, or `ctid` on PostgreSQL) is in a subquery with your joins and conditions. `delete` works the same way.

On PostgreSQL you may instead use `updateFrom`, which writes PostgreSQL's own `update ... from`: the joined tables go into the `from` list and their `on` conditions into the `where`. That also lets the new values read the joined tables:

```python
from venomorm import DB

DB.table('users')     .join('moves', 'moves.user_id', '=', 'users.id')     .updateFrom({'city': DB.raw('"moves"."city"')})
```

```python async
from venomorm import DB

await DB.table('users')     .join('moves', 'moves.user_id', '=', 'users.id')     .updateFromAsync({'city': DB.raw('"moves"."city"')})
```

> [!WARNING]
> `updateFrom` is PostgreSQL only. On SQLite and MySQL it raises a `QueryException`; use `update` with joins there.

<a name="increment-and-decrement"></a>
### Increment and Decrement

`increment` and `decrement` change a numeric column by an amount, one by default. Both return the number of rows affected:

```python
DB.table('users').increment('votes')

DB.table('users').increment('votes', 5)

DB.table('users').decrement('votes')

DB.table('users').decrement('votes', 5)
```

```python async
await DB.table('users').incrementAsync('votes')

await DB.table('users').incrementAsync('votes', 5)

await DB.table('users').decrementAsync('votes')

await DB.table('users').decrementAsync('votes', 5)
```

A third argument is a `dict` of other columns to update in the same statement:

```python
DB.table('users').where('id', 1).increment('votes', 1, {'name': 'John'})
```

`incrementEach` and `decrementEach` change several columns at once, in one statement. Pass a `dict` of columns and amounts, and optionally a second `dict` of other columns to set:

```python
DB.table('users').incrementEach({
    'votes': 5,
    'balance': 100,
})

DB.table('users').where('id', 1).decrementEach({'credits': 2}, {'status': 'spending'})
```

The amounts must be numbers. Anything else raises a `QueryException`, because the amount is written into the SQL rather than bound.

<a name="delete-statements"></a>
## Delete Statements

The `delete` method deletes rows and returns the number deleted. Constrain it with `where` clauses, or pass an id:

```python
deleted = DB.table('users').delete()

deleted = DB.table('users').where('votes', '>', 100).delete()

DB.table('users').delete(7)
```

```python async
deleted = await DB.table('users').deleteAsync()

deleted = await DB.table('users').where('votes', '>', 100).deleteAsync()

await DB.table('users').deleteAsync(7)
```

`truncate` empties the whole table and resets its auto-incrementing id:

```python
DB.table('users').truncate()
```

SQLite has no `truncate` statement, so there the builder deletes every row and clears the table's counter in `sqlite_sequence`. On PostgreSQL it runs `truncate ... restart identity cascade`.

<a name="pessimistic-locking"></a>
## Pessimistic Locking

The query builder can lock the rows a select reads. `sharedLock` takes a shared lock, which keeps the rows from being modified until your transaction commits:

```python
DB.table('users') \
    .where('votes', '>', 100) \
    .sharedLock() \
    .get()
```

`lockForUpdate` takes an exclusive lock, which also keeps other transactions from locking the rows:

```python
DB.table('users') \
    .where('votes', '>', 100) \
    .lockForUpdate() \
    .get()
```

Run locking queries inside a [transaction](/docs/{{version}}/database#database-transactions), so the rows stay locked until the work is done:

```python
with DB.transaction():
    sender = DB.table('users').lockForUpdate().find(1)
    receiver = DB.table('users').lockForUpdate().find(2)

    if sender['balance'] < 100:
        raise RuntimeError('Insufficient funds.')

    DB.table('users').where('id', sender['id']).decrement('balance', 100)
    DB.table('users').where('id', receiver['id']).increment('balance', 100)
```

```python async
async with DB.transactionAsync():
    sender = await DB.table('users').lockForUpdate().findAsync(1)
    receiver = await DB.table('users').lockForUpdate().findAsync(2)

    if sender['balance'] < 100:
        raise RuntimeError('Insufficient funds.')

    await DB.table('users').where('id', sender['id']).decrementAsync('balance', 100)
    await DB.table('users').where('id', receiver['id']).incrementAsync('balance', 100)
```

MySQL and MariaDB write `for update` and `lock in share mode`; PostgreSQL writes `for update` and `for share`. SQLite has no row locks, so both methods are ignored there.

#### Custom Lock Clauses

Laravel's `lock()` method is called `lockWith` in Venom, because `lock` is the attribute where the builder keeps the current lock. Pass `True` for an exclusive lock, `False` for a shared one, or the lock clause itself as a string, for clauses such as `skip locked`:

```python
job = DB.table('jobs')     .where('reserved', False)     .orderBy('id')     .lockWith('for update skip locked')     .first()
```

The string is written into the SQL as it is, so never build it from user input. As with the other locks, SQLite ignores it.

<a name="bindings"></a>
## Bindings

The values you pass to the builder are bound to the query, never formatted into its SQL. Before they reach the driver, a few Python types are converted:

| Value | Bound as |
| --- | --- |
| `True` / `False` | `1` / `0` (PostgreSQL keeps them as booleans) |
| `datetime.datetime` | `'2026-12-09 14:30:00'` |
| `datetime.date` | `'2026-12-09'` |
| `decimal.Decimal` | its text, such as `'19.99'` |
| `dict` or `list` | JSON text |

You can read a query's bindings, in order, with `getBindings`:

```python
query = DB.table('users').where('votes', '>', 100).where('name', 'Ada')

query.getBindings()   # [100, 'Ada']
```

<a name="debugging"></a>
## Debugging

`toSql` returns the SQL of a query, with its placeholders:

```python
DB.table('users').where('votes', '>', 100).toSql()

# select * from "users" where "votes" > ?
```

`toRawSql` returns the SQL with the bindings put in place of the placeholders. It is for reading only; never run the string it returns:

```python
DB.table('users').where('votes', '>', 100).toRawSql()

# select * from "users" where "votes" > 100
```

`dump` prints the SQL and its bindings and returns the query, so you may put it in the middle of a chain:

```python
DB.table('users').where('votes', '>', 100).dump().get()

# select * from "users" where "votes" > ? [100]
```

`dumpRawSql` prints the SQL with its bindings in place, as `toRawSql` returns it, and also returns the query:

```python
DB.table('users').where('votes', '>', 100).dumpRawSql().get()

# select * from "users" where "votes" > 100
```

#### Explaining a Query

`explain` asks the database how it would run the query and returns its plan as a collection, one `dict` per row of the plan. It writes `explain query plan` on SQLite and `explain` on MySQL and PostgreSQL, so the columns of each row are the ones your database returns:

```python
plan = DB.table('users').where('email', 'ada@example.com').explain()

for step in plan:
    print(step)
```

```python async
plan = await DB.table('users').where('email', 'ada@example.com').explainAsync()

for step in plan:
    print(step)
```

The SQL you see is exactly what runs: VenomORM's grammars for SQLite, MySQL and PostgreSQL are its own, written against the DB-API drivers directly. On MySQL and PostgreSQL the placeholders in `toSql` show as `%s`, the style their drivers use.

To see every query a piece of code runs, use the [query log](/docs/{{version}}/database#the-query-log).
