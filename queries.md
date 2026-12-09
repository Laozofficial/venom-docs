# Database: Query Builder

- [Introduction](#introduction)
- [Running Database Queries](#running-database-queries)
    - [Retrieving All Rows From a Table](#retrieving-all-rows-from-a-table)
    - [Retrieving a Single Row or Column From a Table](#retrieving-a-single-row-or-column-from-a-table)
    - [Retrieving a List of Column Values](#retrieving-a-list-of-column-values)
    - [Chunking Results](#chunking-results)
    - [Aggregates](#aggregates)
- [Select Statements](#select-statements)
- [Raw Expressions](#raw-expressions)
    - [Raw Methods](#raw-methods)
- [Joins](#joins)
- [Unions](#unions)
- [Basic Where Clauses](#basic-where-clauses)
    - [Where Clauses](#where-clauses)
    - [Or Where Clauses](#or-where-clauses)
    - [Where Not Clauses](#where-not-clauses)
    - [Additional Where Clauses](#additional-where-clauses)
    - [Logical Grouping](#logical-grouping)
- [Advanced Where Clauses](#advanced-where-clauses)
    - [Where Exists Clauses](#where-exists-clauses)
    - [Subquery Where Clauses](#subquery-where-clauses)
- [Ordering, Grouping, Limit and Offset](#ordering-grouping-limit-and-offset)
    - [Ordering](#ordering)
    - [Grouping](#grouping)
    - [Limit and Offset](#limit-and-offset)
- [Conditional Clauses](#conditional-clauses)
- [Insert Statements](#insert-statements)
    - [Upserts](#upserts)
- [Update Statements](#update-statements)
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

`get` returns a `venomorm.Collection` holding the results. Each result is a `dict`, so you read a column by its key:

```python
users = DB.table('users').get()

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

When the absence of a row is an error, use `firstOrFail`. On the query builder it raises a `venomorm.QueryException` carrying the query's SQL. On a [VenomORM model query](/docs/{{version}}/venomorm#not-found-exceptions) it raises `ModelNotFound` instead, which Venom answers with a 404:

```python
user = DB.table('users').where('name', 'John').firstOrFail()
```

If you only need one value, `value` returns that column of the first row directly:

```python
email = DB.table('users').where('name', 'John').value('email')
```

To get a single row by its `id` column, use `find`:

```python
user = DB.table('users').find(3)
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

Pass a second argument to choose the column the collection is keyed by. The result is then a keyed collection, and `all()` returns a `dict`:

```python
titles = DB.table('roles').pluck('title', 'name')

titles['admin']    # 'Admin'
titles.all()       # {'admin': 'Admin', 'editor': 'Editor', 'viewer': 'Viewer'}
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

> [!WARNING]
> Chunking pages through the results with `limit` and `offset`. Always give the query an `orderBy`, so each chunk picks up where the last one stopped, and be careful when you update the rows you are chunking: if the update changes which rows match the query, rows can be skipped.

<a name="aggregates"></a>
### Aggregates

The query builder has methods for aggregate values: `count`, `max`, `min`, `avg` (and its alias `average`) and `sum`. Call any of them after building your query:

```python
users = DB.table('users').count()

price = DB.table('orders').max('price')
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

Columns may be qualified with their table, as in `users.name`; the builder quotes each part for your database.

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

<a name="additional-where-clauses"></a>
### Additional Where Clauses

**whereLike**

`whereLike` adds a `like` clause:

```python
users = DB.table('users').whereLike('name', '%john%').get()
```

On PostgreSQL the match is case-insensitive by default (it is written as `ilike`); pass `caseSensitive=True` for a plain `like`. On SQLite and MySQL, `like` keeps the case rules of the database itself.

```python
users = DB.table('users').whereLike('name', '%John%', caseSensitive=True).get()
```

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

**whereBetween / orWhereBetween**

`whereBetween` checks that a column's value is between two values:

```python
users = DB.table('users').whereBetween('votes', [1, 100]).get()
```

**whereNotBetween**

`whereNotBetween` checks that it lies outside them:

```python
users = DB.table('users').whereNotBetween('votes', [1, 100]).get()
```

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

**whereColumn / orWhereColumn**

`whereColumn` checks that two columns are equal, or compares them with an operator:

```python
users = DB.table('users').whereColumn('first_name', 'last_name').get()

users = DB.table('users').whereColumn('updated_at', '>', 'created_at').get()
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

<a name="insert-statements"></a>
## Insert Statements

The `insert` method inserts rows. Pass a `dict` of column names and values:

```python
DB.table('users').insert({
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

On PostgreSQL the builder adds `returning "id"` to the insert for you. If the key column has another name, pass it as the second argument: `insertGetId({...}, 'user_id')`.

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

#### Update or Insert

`updateOrInsert` updates the rows matching its first argument, or inserts one when nothing matches. The second argument is the values to set:

```python
DB.table('users').updateOrInsert(
    {'email': 'john@example.com', 'name': 'John'},
    {'votes': '2'},
)
```

When it inserts, the new row has the columns of both arguments.

<a name="increment-and-decrement"></a>
### Increment and Decrement

`increment` and `decrement` change a numeric column by an amount, one by default. Both return the number of rows affected:

```python
DB.table('users').increment('votes')

DB.table('users').increment('votes', 5)

DB.table('users').decrement('votes')

DB.table('users').decrement('votes', 5)
```

A third argument is a `dict` of other columns to update in the same statement:

```python
DB.table('users').where('id', 1).increment('votes', 1, {'name': 'John'})
```

<a name="delete-statements"></a>
## Delete Statements

The `delete` method deletes rows and returns the number deleted. Constrain it with `where` clauses, or pass an id:

```python
deleted = DB.table('users').delete()

deleted = DB.table('users').where('votes', '>', 100).delete()

DB.table('users').delete(7)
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

MySQL and MariaDB write `for update` and `lock in share mode`; PostgreSQL writes `for update` and `for share`. SQLite has no row locks, so both methods are ignored there.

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

The SQL you see is exactly what runs: VenomORM's grammars for SQLite, MySQL and PostgreSQL are its own, written against the DB-API drivers directly. On MySQL and PostgreSQL the placeholders in `toSql` show as `%s`, the style their drivers use.

To see every query a piece of code runs, use the [query log](/docs/{{version}}/database#the-query-log).
