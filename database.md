# Database: Getting Started

- [Introduction](#introduction)
    - [Configuration](#configuration)
    - [SQLite Configuration](#sqlite-configuration)
    - [MySQL and MariaDB Configuration](#mysql-and-mariadb-configuration)
    - [PostgreSQL Configuration](#postgresql-configuration)
    - [SQL Server Configuration](#sql-server-configuration)
    - [Read and Write Connections](#read-and-write-connections)
    - [Installing Database Drivers](#installing-database-drivers)
- [Running SQL Queries](#running-queries)
    - [Running a Select Query](#running-a-select-query)
    - [Selecting Scalar Values](#selecting-scalar-values)
    - [Running an Insert Statement](#running-an-insert-statement)
    - [Running an Update Statement](#running-an-update-statement)
    - [Running a Delete Statement](#running-a-delete-statement)
    - [Running a General Statement](#running-a-general-statement)
    - [Running an Unprepared Statement](#running-an-unprepared-statement)
    - [Query Exceptions](#query-exceptions)
- [Using Multiple Database Connections](#using-multiple-database-connections)
- [Database Transactions](#database-transactions)
    - [Manually Using Transactions](#manually-using-transactions)
    - [Nested Transactions](#nested-transactions)
    - [After Commit Callbacks](#after-commit-callbacks)
- [Listening for Query Events](#listening-for-query-events)
- [Connection Lifecycle](#connection-lifecycle)
    - [Connections and Threads](#connections-and-threads)
    - [Lost Connections](#lost-connections)
    - [Disconnecting and Reconnecting](#disconnecting-and-reconnecting)
- [Raw SQL With and Without an ORM](#raw-sql-with-and-without-an-orm)
    - [How DB Uses VenomORM's Connection](#how-db-uses-venomorms-connection)
    - [The Query Log](#the-query-log)
    - [Pretending](#pretending)
- [Configuring Connections Outside Venom](#configuring-connections-outside-venom)
- [Inspecting Your Databases](#inspecting-your-databases)
- [Using Another ORM](#using-another-orm)
- [Connecting to the Database CLI With Tinker](#tinker)

<a name="introduction"></a>
## Introduction

Almost every modern web application talks to a database. Venom makes that simple across the databases it supports, whether you write raw SQL, use the fluent [query builder](/docs/{{version}}/queries), or use [VenomORM](/docs/{{version}}/venomorm), Venom's default ORM. Venom supports four databases:

<div class="content-list" markdown="1">

- SQLite
- MySQL
- MariaDB
- PostgreSQL

</div>

Venom itself has no ORM inside it. The core can run raw SQL on its own, through the `DB` facade, with nothing but the standard library for SQLite. The query builder, models, migrations, seeders and factories come from VenomORM, a separate package that is installed with the framework and that Venom discovers on its own. You can swap VenomORM for another ORM; see [Using Another ORM](#using-another-orm).

<a name="configuration"></a>
### Configuration

The configuration for your database lives in the `config/database.py` file. In this file you define every database connection, and you name the one used by default. Most of the values come from environment variables in your `.env` file:

```python
from venom import env

config = {
    'default': env('DB_CONNECTION', 'sqlite'),
    'connections': {
        'sqlite': {
            'driver': 'sqlite',
            'database': env('DB_DATABASE', 'database/database.sqlite'),
        },
        'mysql': {
            'driver': 'mysql',
            'host': env('DB_HOST', '127.0.0.1'),
            'port': env('DB_PORT', '3306'),
            'database': env('DB_DATABASE', 'venom'),
            'username': env('DB_USERNAME', 'root'),
            'password': env('DB_PASSWORD', ''),
        },
        'mariadb': {
            'driver': 'mariadb',
            'host': env('DB_HOST', '127.0.0.1'),
            'port': env('DB_PORT', '3306'),
            'database': env('DB_DATABASE', 'venom'),
            'username': env('DB_USERNAME', 'root'),
            'password': env('DB_PASSWORD', ''),
        },
        'pgsql': {
            'driver': 'pgsql',
            'host': env('DB_HOST', '127.0.0.1'),
            'port': env('DB_PORT', '5432'),
            'database': env('DB_DATABASE', 'venom'),
            'username': env('DB_USERNAME', 'postgres'),
            'password': env('DB_PASSWORD', ''),
        },
    },
}
```

The `driver` of a connection is one of `sqlite`, `mysql`, `mariadb`, `pgsql` or `sqlsrv`. The names `postgres` and `postgresql` are accepted as aliases for `pgsql`, and `sqlserver` and `mssql` for `sqlsrv`. Any other driver raises an error naming the drivers you can use.

A connection understands these keys:

| Key | Drivers | Default | Meaning |
| --- | --- | --- | --- |
| `driver` | all | `sqlite` | Which database the connection talks to. |
| `database` | all | `:memory:` for SQLite | The database name, or the SQLite file. |
| `host` | MySQL, MariaDB, PostgreSQL | `127.0.0.1` | The server's address. |
| `port` | MySQL, MariaDB, PostgreSQL | `3306` or `5432` | The server's port. |
| `username` | MySQL, MariaDB, PostgreSQL | `root` or `postgres` | The user to sign in as. |
| `password` | MySQL, MariaDB, PostgreSQL | `''` | That user's password. |
| `charset` | MySQL, MariaDB | `utf8mb4` | The connection character set. |
| `foreign_key_constraints` | SQLite | `True` | Turns on `PRAGMA foreign_keys` when the connection opens. |
| `busy_timeout` | SQLite | `5000` | How many milliseconds to wait for a lock held by another connection before giving up. |
| `journal_mode` | SQLite | | Sets `PRAGMA journal_mode`, such as `wal`, when the connection opens. |
| `synchronous` | SQLite | | Sets `PRAGMA synchronous`, such as `normal`, when the connection opens. |
| `unix_socket` | MySQL, MariaDB | | Connect through a Unix socket instead of `host` and `port`. |
| `sslmode` | PostgreSQL | | The SSL mode, such as `require` or `verify-full`. |
| `search_path` | PostgreSQL | | The schemas to search, set with `set search_path to ...` when the connection opens. |
| `options` | MySQL, MariaDB, PostgreSQL | | A `dict` of extra keyword arguments for the driver's `connect` call (PyMySQL or psycopg). |
| `prefix` | all, with VenomORM | `''` | A prefix the query builder adds to every table name. |

Connections open lazily: nothing connects to a database until the first query runs.

If your application has no `config/database.py` file at all, Venom uses a single SQLite connection named `sqlite`, whose file is the `DB_DATABASE` environment variable, or `database/database.sqlite` when that is not set.

<a name="sqlite-configuration"></a>
### SQLite Configuration

SQLite databases live in a single file. A new Venom application already uses one, at `database/database.sqlite`. To point at another file, set `DB_DATABASE` in your `.env` file:

```ini
DB_CONNECTION=sqlite
DB_DATABASE=database/app.sqlite
```

A relative path is relative to your project's root folder, not to the folder you happen to run a command from. An absolute path is used as written. The folder that holds the file is created for you the first time the connection opens, and SQLite creates the file itself.

The special name `:memory:` gives you a database that lives in memory for as long as the connection is open. Venom's `RefreshDatabase` testing trait uses it.

Foreign key constraints are turned on for every SQLite connection. To turn them off, set `foreign_key_constraints` to `False` on the connection:

```python
'sqlite': {
    'driver': 'sqlite',
    'database': env('DB_DATABASE', 'database/database.sqlite'),
    'foreign_key_constraints': False,
},
```

When several threads or processes write to the same SQLite file, as a web server and a queue worker do, SQLite's write-ahead log lets readers carry on while one connection writes. Set `journal_mode` to turn it on, `synchronous` to tune how often SQLite waits for the disk, and `busy_timeout` (in milliseconds, `5000` by default) for how long a connection waits for another one's lock:

```python
'sqlite': {
    'driver': 'sqlite',
    'database': env('DB_DATABASE', 'database/database.sqlite'),
    'busy_timeout': 10000,
    'journal_mode': 'wal',
    'synchronous': 'normal',
},
```

<a name="mysql-and-mariadb-configuration"></a>
### MySQL and MariaDB Configuration

To use MySQL, set `DB_CONNECTION` to `mysql` and fill in the server's details:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=venom
DB_USERNAME=root
DB_PASSWORD=secret
```

MariaDB works the same way with `DB_CONNECTION=mariadb`. Both talk to the server through the PyMySQL driver, with `utf8mb4` as the character set unless you set `charset` on the connection, and with autocommit on, so a statement is saved as soon as it runs unless you are inside a [transaction](#database-transactions).

To connect through a Unix socket, set `unix_socket`. Anything else PyMySQL's `connect` accepts, such as SSL settings or a connect timeout, goes in the `options` dict:

```python
'mysql': {
    'driver': 'mysql',
    'unix_socket': '/var/run/mysqld/mysqld.sock',
    'database': env('DB_DATABASE', 'venom'),
    'username': env('DB_USERNAME', 'root'),
    'password': env('DB_PASSWORD', ''),
    'options': {
        'connect_timeout': 5,
        'ssl': {'ca': '/etc/ssl/certs/ca.pem'},
    },
},
```

> [!NOTE]
> In Laravel, `options` holds PDO attributes. In Venom it holds keyword arguments for the Python driver's `connect` function, so it takes the names PyMySQL (or psycopg, for PostgreSQL) documents.

<a name="postgresql-configuration"></a>
### PostgreSQL Configuration

To use PostgreSQL, set `DB_CONNECTION` to `pgsql`:

```ini
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=venom
DB_USERNAME=postgres
DB_PASSWORD=secret
```

PostgreSQL connections use the psycopg driver (version 3), with autocommit on.

`sslmode` sets the SSL mode, and `search_path` the schemas PostgreSQL looks in for unqualified table names. Other psycopg `connect` arguments go in `options`:

```python
'pgsql': {
    'driver': 'pgsql',
    'host': env('DB_HOST', '127.0.0.1'),
    'port': env('DB_PORT', '5432'),
    'database': env('DB_DATABASE', 'venom'),
    'username': env('DB_USERNAME', 'postgres'),
    'password': env('DB_PASSWORD', ''),
    'sslmode': 'require',
    'search_path': 'tenant_one,public',
    'options': {'connect_timeout': 5, 'application_name': 'venom'},
},
```

<a name="sql-server-configuration"></a>
### SQL Server Configuration

Microsoft SQL Server uses the `sqlsrv` driver:

```python
'sqlsrv': {
    'driver': 'sqlsrv',
    'host': env('DB_HOST', '127.0.0.1'),
    'port': env('DB_PORT', '1433'),
    'database': env('DB_DATABASE', 'venom'),
    'username': env('DB_USERNAME', 'sa'),
    'password': env('DB_PASSWORD', ''),
    'charset': 'UTF-8',
    'prefix': '',
},
```

The query builder, VenomORM, migrations and the schema methods all work on SQL Server 2017 and newer; the test suite runs against SQL Server 2022. A few things are worth knowing, because SQL Server does them its own way:

- A limit is written `select top 10 ...`, and a limit with an offset is `offset ... rows fetch next ... rows only`. The query builder writes both for you.
- `lockForUpdate()` and `sharedLock()` become table hints (`with(rowlock,updlock,holdlock)`).
- `upsert()` runs a `MERGE` statement. There is no `insertOrIgnore()`; use `upsert()` or check with `exists()` first.
- Text columns are `nvarchar`, so they hold any language. JSON lives in `nvarchar(max)` and is read with SQL Server's own JSON functions, so `where('meta->theme', 'dark')` works.
- A column cannot be changed while an index uses it. Drop the index, change the column, and add the index again.
- `explain()` and full text indexes made from a migration are not available.

<a name="read-and-write-connections"></a>
### Read and Write Connections

A busy application often has one database server that takes the writes and one or more copies, called replicas, that answer the reads. Venom makes this easy: say which hosts read and which write, and every query goes to the right place, whether it is raw SQL, the query builder or VenomORM.

Add `read` and `write` to the connection. Each holds only what differs for that side; everything else is shared:

```python
'mysql': {
    'driver': 'mysql',
    'read': {
        'host': ['192.168.1.1', '196.168.1.2'],
    },
    'write': {
        'host': '196.168.1.3',
    },
    'sticky': True,
    'port': env('DB_PORT', '3306'),
    'database': env('DB_DATABASE', 'venom'),
    'username': env('DB_USERNAME', 'root'),
    'password': env('DB_PASSWORD', ''),
},
```

Here `select` statements go to one of the two `read` hosts, and `insert`, `update`, `delete` and every other statement go to the `write` host. The port, database, username and password are the same for all three. To override one of them for a side, put it inside `read` or `write`.

When a side lists several hosts, Venom picks one at random for each new connection, which spreads the load.

Three kinds of reads always use the `write` host, because they must see the newest data: anything inside a [transaction](#database-transactions), a query with `lockForUpdate()` or `sharedLock()`, and a query you send there yourself:

```python
user = User.onWriteConnection().find(1)

total = DB.table('orders').useWritePdo().sum('amount')

rows = DB.connection().selectFromWriteConnection('select * from orders where id = ?', [1])
```

<a name="the-sticky-option"></a>
#### The `sticky` Option

A replica is a moment behind the primary. Without help, a request that saves a record and reads it straight back could get the old copy. With `sticky` on, once a request has written to the database, the rest of that request reads from the `write` host. The next request starts fresh and reads from a replica again.

A long-running process, such as a queue worker, is one "request" as far as `sticky` goes. Call `DB.connection().forgetRecordModificationState()` between jobs to let reads return to the replicas.

<a name="installing-database-drivers"></a>
### Installing Database Drivers

SQLite ships with Python, so it needs nothing installed. MySQL and MariaDB need PyMySQL, PostgreSQL needs psycopg, and SQL Server needs pymssql. VenomORM itself is always installed with the framework. The simplest way to get the right driver is the extra that names your database:

```shell
pip install "venom-framework[mysql]"       # PyMySQL
pip install "venom-framework[mariadb]"     # the same, for MariaDB
pip install "venom-framework[pgsql]"       # psycopg
pip install "venom-framework[sqlsrv]"      # pymssql
pip install "venom-framework[all]"         # every driver
```

If you use VenomORM on its own, outside a Venom application, the extras are on VenomORM itself:

```shell
pip install "venom-orm[mysql]"
pip install "venom-orm[pgsql]"
pip install "venom-orm[sqlsrv]"
pip install "venom-orm[all]"
```

An application that runs only raw SQL, with no ORM, installs the driver directly:

```shell
pip install pymysql
pip install "psycopg[binary]"
```

When a driver is missing, the first query raises an `ImportError` that tells you which command installs it.

<a name="running-queries"></a>
## Running SQL Queries

Once your connection is configured, you run queries through the `DB` facade. It has a method for each kind of query: `select`, `selectOne`, `scalar`, `insert`, `insertGetId`, `update`, `delete`, `statement` and `unprepared`.

```python
from venom import DB
```

`DB` works with no ORM installed. It opens the connections in `config/database.py` itself, over the DB-API driver for each database.

Every method has an awaited version for [async code](/docs/{{version}}/async): `selectAsync`, `insertAsync`, `transactionAsync` and the rest, shown in the **Async** tab of each example below. With VenomORM they run on its async drivers. On the built-in connections the query runs on a worker thread, so the event loop never waits for it. Async transactions and `cursorAsync` need VenomORM, because an async transaction has to stay on one connection.

<a name="running-a-select-query"></a>
### Running a Select Query

To run a basic SELECT query, call the `select` method on the `DB` facade:

```python
from venom import Controller, DB, view


class UserController(Controller):
    def index(this):
        """Show a list of all of the application's users."""
        users = DB.select('select * from users where active = ?', [1])

        return view('user.index', {'users': users})
```

```python async
from venom import Controller, DB, view


class UserController(Controller):
    async def index(this):
        """Show a list of all of the application's users."""
        users = await DB.selectAsync('select * from users where active = ?', [1])

        return view('user.index', {'users': users})
```

The first argument passed to `select` is the SQL query. The second is a list of values to bind to the query. Typically these are the values of the `where` clause constraints. Binding protects your queries against SQL injection, so never format a value into the SQL string yourself.

`select` always returns a list. Each row in the list is a plain `dict` with the selected columns as its keys:

```python
users = DB.select('select * from users')

for user in users:
    print(user['name'])
```

> [!NOTE]
> Laravel returns each row as a `stdClass` object and you read `$user->name`. Venom returns a `dict`, so you read `user['name']`. Models from [VenomORM](/docs/{{version}}/venomorm) are read with attribute access.

`?` is the placeholder on every database. On MySQL, MariaDB and PostgreSQL, whose drivers expect `%s`, Venom rewrites each `?` for you, so the same SQL runs everywhere. A `?` inside a quoted string in your SQL is left alone. Named bindings such as `:id` are not supported; use `?` and a list.

To retrieve a single row, use `selectOne`. It returns the first row as a `dict`, or `None` when the query matched nothing:

```python
from venom import DB, abort

user = DB.selectOne('select * from users where id = ?', [7])

if user is None:
    abort(404)
```

```python async
from venom import DB, abort

user = await DB.selectOneAsync('select * from users where id = ?', [7])

if user is None:
    abort(404)
```

<a name="selecting-scalar-values"></a>
### Selecting Scalar Values

Sometimes a query returns a single value, such as a count. Instead of reading it out of the first row, use `scalar`, which returns the first column of the first row, or `None` when there is no row:

```python
burgers = DB.scalar("select count(case when food = 'burger' then 1 end) as burgers from menu")

total = DB.scalar('select count(*) from users where active = ?', [1])
```

```python async
burgers = await DB.scalarAsync("select count(case when food = 'burger' then 1 end) as burgers from menu")

total = await DB.scalarAsync('select count(*) from users where active = ?', [1])
```

<a name="running-an-insert-statement"></a>
### Running an Insert Statement

To run an `insert` statement, use the `insert` method. Like `select`, it takes the SQL query as its first argument and the bindings as its second. It returns `True`:

```python
DB.insert('insert into users (name, email) values (?, ?)', ['Ada', 'ada@example.com'])
```

```python async
await DB.insertAsync('insert into users (name, email) values (?, ?)', ['Ada', 'ada@example.com'])
```

When you need the auto-incrementing id of the row you inserted, use `insertGetId`:

```python
postId = DB.insertGetId('insert into posts (title) values (?)', ['Hello world'])
```

On SQLite, MySQL and MariaDB the id comes from the driver. PostgreSQL has no such thing, so the insert needs a `returning` clause, as in Laravel:

```python
postId = DB.insertGetId('insert into posts (title) values (?) returning id', ['Hello world'])
```

> [!NOTE]
> With no ORM installed, Venom adds `returning id` for you when the SQL has no `returning` clause, and `insertGetId` takes a third argument naming another key column. When VenomORM is installed, `DB` runs on VenomORM's connection, which expects the clause to be written, so writing `returning id` yourself works in both cases.

<a name="running-an-update-statement"></a>
### Running an Update Statement

The `update` method updates existing rows. It returns the number of rows the statement affected:

```python
affected = DB.update('update users set votes = 100 where name = ?', ['Anita'])
```

```python async
affected = await DB.updateAsync('update users set votes = 100 where name = ?', ['Anita'])
```

<a name="running-a-delete-statement"></a>
### Running a Delete Statement

The `delete` method deletes rows. Like `update`, it returns the number of rows affected:

```python
deleted = DB.delete('delete from sessions where last_activity < ?', [cutoff])
```

```python async
deleted = await DB.deleteAsync('delete from sessions where last_activity < ?', [cutoff])
```

<a name="running-a-general-statement"></a>
### Running a General Statement

Some statements return nothing, such as creating an index or dropping a table. Use `statement` for them. It returns `True`:

```python
DB.statement('drop table users')

DB.statement('create index users_email on users (email)')
```

<a name="running-an-unprepared-statement"></a>
### Running an Unprepared Statement

`unprepared` runs SQL exactly as written, with no bindings at all. On SQLite it may hold several statements separated by semicolons, which is handy for a schema dump:

```python
DB.unprepared('''
    create table notes (id integer primary key autoincrement, body text not null);
    create index notes_body on notes (body);
''')
```

```python async
await DB.unpreparedAsync('''
    create table notes (id integer primary key autoincrement, body text not null);
    create index notes_body on notes (body);
''')
```

> [!WARNING]
> Unprepared statements bind nothing, so never put user input in them. Use `statement` with `?` bindings instead.

<a name="query-exceptions"></a>
### Query Exceptions

When a query fails, Venom raises a `QueryException`. It carries the SQL that failed in its `sql` attribute and the values bound to it in `bindings`, so the error tells you exactly what ran:

```python
from venom.database.raw import QueryException

try:
    DB.select('select * from missing_table where id = ?', [1])
except QueryException as failure:
    print(failure.sql)         # select * from missing_table where id = ?
    print(failure.bindings)    # [1]
```

With VenomORM installed, the exception is VenomORM's own `QueryException`, which has the same `sql` and `bindings` attributes:

```python
from venomorm import QueryException
```

<a name="using-multiple-database-connections"></a>
## Using Multiple Database Connections

If your application defines several connections in `config/database.py`, reach any of them with the `connection` method. It takes the connection's name from the configuration file and returns an object with the same query methods:

```python
users = DB.connection('pgsql').select('select * from users')

DB.connection('mysql').insert('insert into audits (action) values (?)', ['export'])
```

Each named connection is opened once and then reused. Asking for a name that is not in `config/database.py` raises an error that lists the connections that do exist.

<a name="database-transactions"></a>
## Database Transactions

To run a set of statements inside a database transaction, use `DB.transaction` as a `with` block. If anything inside the block raises an exception, the transaction is rolled back and the exception keeps going. If the block finishes, the transaction is committed:

```python
with DB.transaction():
    DB.update('update users set votes = votes + 1 where id = ?', [1])
    DB.delete('delete from posts where user_id = ?', [1])
```

```python async
async with DB.transactionAsync():
    await DB.updateAsync('update users set votes = votes + 1 where id = ?', [1])
    await DB.deleteAsync('delete from posts where user_id = ?', [1])
```

You may also pass a callable, as in Laravel. The callback runs inside the transaction, and `transaction` returns whatever the callback returns:

```python
orderId = DB.transaction(lambda: DB.insertGetId('insert into orders (total) values (?)', [4500]))
```

```python async
orderId = await DB.transactionAsync(
    lambda connection: connection.insertGetIdAsync('insert into orders (total) values (?)', [4500])
)
```

> [!NOTE]
> Laravel's `DB::transaction(function () { ... })` takes a closure. Venom takes a callable too, but the `with DB.transaction():` block is the more natural way to write several statements in Python.

With VenomORM installed, the callable form also takes a second argument, the number of attempts. When the transaction fails because of a deadlock, it is retried up to that many times before the exception is raised:

```python
DB.transaction(lambda: transferFunds(source, target, 5000), 5)
```

<a name="manually-using-transactions"></a>
### Manually Using Transactions

To control the transaction yourself, use `beginTransaction`, `commit` and `rollBack`:

```python
DB.beginTransaction()

try:
    DB.insert('insert into ledger (account_id, amount) values (?, ?)', [1, -5000])
    DB.insert('insert into ledger (account_id, amount) values (?, ?)', [2, 5000])
    DB.commit()
except Exception:
    DB.rollBack()
    raise
```

```python async
await DB.beginTransactionAsync()

try:
    await DB.insertAsync('insert into ledger (account_id, amount) values (?, ?)', [1, -5000])
    await DB.insertAsync('insert into ledger (account_id, amount) values (?, ?)', [2, 5000])
    await DB.commitAsync()
except Exception:
    await DB.rollBackAsync()
    raise
```

`DB.transactionLevel()` returns how many transactions are open on the connection: `0` outside a transaction, `1` inside one.

<a name="nested-transactions"></a>
### Nested Transactions

Transactions nest. Opening a transaction inside another one creates a savepoint. Rolling back the inner transaction undoes only the work since the savepoint, and the outer transaction carries on:

```python
with DB.transaction():
    DB.insert('insert into users (name) values (?)', ['Ada'])

    try:
        with DB.transaction():
            DB.insert('insert into users (name) values (?)', ['Grace'])
            raise ValueError('changed my mind')
    except ValueError:
        pass

# Ada was saved, Grace was not
```

The transaction methods work per connection. To use a transaction on another connection, start it there: `with DB.connection('pgsql').transaction():`.

<a name="after-commit-callbacks"></a>
### After Commit Callbacks

Some work should only happen once the data is really saved: sending an email about an order, or pushing a job that reads the order back. `afterCommit` runs a callable when the current transaction commits. Outside a transaction, it runs the callable straight away:

```python
from venomorm import DB

with DB.transaction():
    order = Order.create({'total': 4500})

    DB.afterCommit(lambda: sendReceipt(order))

# The receipt is sent here, after the commit
```

```python async
from venomorm import DB

async with DB.transactionAsync():
    order = await Order.createAsync({'total': 4500})

    DB.afterCommit(lambda: sendReceipt(order))

# The receipt is sent here, after the commit
```

Inside [nested transactions](#nested-transactions), the callable waits for the outermost transaction to commit. If the transaction it was registered in rolls back, the callable is forgotten and never runs. `afterCommit` acts on the default connection; use `DB.connection('pgsql').afterCommit(...)` for another. [Model observers](/docs/{{version}}/venomorm#observers) can use the same mechanism to handle their events only after the commit.

<a name="listening-for-query-events"></a>
## Listening for Query Events

To be called for every query your application runs, for example to log slow queries, register a listener with `DB.listen`. The listener receives a `QueryExecuted` object, with the query's `sql`, its `bindings`, the `time` it took in milliseconds, its `connection` and its `connectionName`:

```python
from venom import Log
from venomorm import DB


def logSlowQuery(query):
    if query.time > 500:
        Log.warning('Slow query', {'sql': query.sql, 'bindings': query.bindings, 'time': query.time})


DB.listen(logSlowQuery)
```

A good place to register it is the `boot` method of your `AppServiceProvider`. `DB.listen` listens to every connection, including ones opened later. To listen to one connection only, call `listen` on it: `DB.connection('pgsql').listen(logSlowQuery)`.

> [!NOTE]
> `from venom import DB` forwards the raw SQL methods and transactions only. Import `DB` from `venomorm` for `listen`, `afterCommit`, `disconnect` and `reconnect`, or call them on the connection: `DB.connection().listen(...)`.

<a name="connection-lifecycle"></a>
## Connection Lifecycle

<a name="connections-and-threads"></a>
### Connections and Threads

A connection opens the first time a query runs, and then stays open for reuse. Each thread gets its own driver connection and its own transaction state. A web server that answers requests on several threads therefore never mixes two requests in one transaction: a transaction opened in one thread is invisible to the others, and so are the rows it has not committed yet.

The one exception is an in-memory SQLite database (`:memory:`), which exists only inside the connection that created it. It keeps a single connection that every thread shares, with a lock around each query.

<a name="lost-connections"></a>
### Lost Connections

Database servers close connections that sit idle for too long, and a restarted server drops every connection. When a query fails because the connection was lost (MySQL's "server has gone away", or PostgreSQL closing the connection), VenomORM opens a new connection and runs the query once more. It only does so outside a transaction: inside one, the work done so far is gone with the old connection, so the error is raised for you to handle.

<a name="disconnecting-and-reconnecting"></a>
### Disconnecting and Reconnecting

`DB.disconnect()` closes the calling thread's connection to the default database, and `DB.disconnect('pgsql')` to another one. The configuration is kept, so the next query opens a new connection. `DB.reconnect()` closes the connection and opens a new one at once:

```python
from venomorm import DB

DB.disconnect()

DB.reconnect('pgsql')
```

`DB.purge()` closes the connections of every thread and forgets the connection objects, as described in [configuring connections outside Venom](#configuring-connections-outside-venom).

<a name="raw-sql-with-and-without-an-orm"></a>
## Raw SQL With and Without an ORM

`from venom import DB` always works. What it runs on depends on whether an ORM registered itself:

- With no ORM, Venom opens the connections in `config/database.py` itself. You get the raw SQL methods on this page and transactions. There is no query builder, so `DB.table('users')` raises an error explaining that it needs an ORM.
- With VenomORM installed (the default for a new application), `DB` hands every call to VenomORM's own connection. Raw SQL and models share one connection and one transaction, and `DB.table('users')` returns VenomORM's [query builder](/docs/{{version}}/queries).

<a name="how-db-uses-venomorms-connection"></a>
### How DB Uses VenomORM's Connection

VenomORM's service provider, `venomorm.venom.DatabaseServiceProvider`, is discovered when the application boots. It reads `config/database.py`, makes relative SQLite paths relative to your project, and registers VenomORM's connections with Venom. From then on, `DB.connection()` is VenomORM's connection:

```python
import venomorm

from venom import DB

assert DB.connection() is venomorm.DB.connection()
```

That is why a transaction opened with `DB` also covers the models you save inside it:

```python
from venom import DB
from app.Models import Order, Payment

with DB.transaction():
    order = Order.create({'total': 4500})
    Payment.create({'order_id': order.id, 'amount': 4500})
    DB.update('update stock set quantity = quantity - 1 where sku = ?', ['MUG-01'])
```

And it is why the query builder is there too:

```python
users = DB.table('users').where('votes', '>', 100).get()
```

You can also import VenomORM's own `DB` facade, which is the same connection manager with a few more methods, such as the query log and `pretend`:

```python
from venomorm import DB
```

<a name="the-query-log"></a>
### The Query Log

VenomORM can record every query it runs. Turn the log on with `enableQueryLog`, run your code, then read the log with `getQueryLog`. Each entry is a `dict` with the `query`, its `bindings`, and the `time` it took in milliseconds:

```python
from venomorm import DB

DB.enableQueryLog()

posts = Post.with_('author').get()

for entry in DB.getQueryLog():
    print(entry['query'], entry['bindings'], entry['time'])
```

`disableQueryLog` stops recording and `flushQueryLog` empties the log. The log belongs to one connection; `DB.enableQueryLog()` acts on the default connection, and `DB.connection('pgsql').enableQueryLog()` on another one.

> [!NOTE]
> `from venom import DB` forwards the raw SQL methods only. For the query log, call it on the connection, `DB.connection().enableQueryLog()`, or import `DB` from `venomorm`.

<a name="pretending"></a>
### Pretending

VenomORM's `pretend` method runs a callback without touching the database and returns the SQL it would have sent. It is a safe way to see what a piece of code does:

```python
from venomorm import DB

statements = DB.pretend(lambda: DB.table('users').where('id', 1).update({'name': 'Ada'}))

# ['update "users" set "name" = ? where "id" = ?']
```

The `migrate` command's `--pretend` option is built on it.

<a name="configuring-connections-outside-venom"></a>
## Configuring Connections Outside Venom

VenomORM works without Venom, in a script or another framework. There, you configure its `DB` facade yourself with the same shape `config/database.py` uses:

```python
from venomorm import DB

DB.configure({
    'default': 'sqlite',
    'connections': {
        'sqlite': {'driver': 'sqlite', 'database': 'database/database.sqlite'},
        'mysql': {'driver': 'mysql', 'host': '127.0.0.1', 'database': 'app', 'username': 'root', 'password': ''},
        'pgsql': {'driver': 'pgsql', 'host': '127.0.0.1', 'database': 'app', 'username': 'postgres', 'password': ''},
    },
})
```

`addConnection` adds a single connection. Its third argument makes it the default; the first connection you add becomes the default on its own:

```python
DB.addConnection('reporting', {'driver': 'sqlite', 'database': 'reports.sqlite'}, default=False)

DB.getDefaultConnection()          # 'sqlite'
DB.setDefaultConnection('reporting')
```

`DB.purge()` closes every open connection, and `DB.purge('reporting')` closes one. A connection object also has `disconnect()` and `reconnect()` (see [connection lifecycle](#connection-lifecycle)), and `raw()` hands you the calling thread's underlying DB-API connection when you need the driver itself.

Inside a Venom application you never call `DB.configure`: the service provider does it from `config/database.py` when the application boots.

<a name="inspecting-your-databases"></a>
## Inspecting Your Databases

VenomORM's `Schema` facade can tell you about the tables in your database:

```python
from venomorm import Schema

Schema.getTableListing()                     # ['migrations', 'posts', 'users']
Schema.hasTable('users')                     # True
Schema.getColumnListing('users')             # ['id', 'name', 'email', ...]
Schema.hasColumn('users', 'email')           # True
Schema.hasColumns('users', ['name', 'email'])
```

`getTables`, `getViews`, `getColumns`, `getIndexes` and `getForeignKeys` describe each of them in detail. To inspect another connection, start from `Schema.connection('pgsql')`. The rest of the `Schema` facade is covered in the [migrations documentation](/docs/{{version}}/migrations#inspecting-tables).

From the console, `db:show` gives an overview of your database, with its platform, version, connection details, tables and their sizes:

```shell
venom db:show
```

Add `--counts` for the number of rows in each table (it can be slow on a large database), `--views` to list the views, `--database` to inspect another connection, and `--json` for output a script can read:

```shell
venom db:show --database=pgsql --counts --views

venom db:show --json
```

`db:table` describes one table: each column with its type, its indexes and its foreign keys, and the table's size. Run it without a table name to see the tables you can pick from:

```shell
venom db:table users

venom db:table users --json
```

<a name="using-another-orm"></a>
## Using Another ORM

VenomORM is Venom's default ORM, not a requirement. The core never imports it. If you prefer SQLAlchemy or another ORM, you can use it without forking the framework.

The framework needs only a few things from an ORM, and it asks for them through small contracts in `venom.contracts.database`:

<div class="content-list" markdown="1">

- **Connections.** The database cache store, the database session driver, the database queue and its failed jobs table, database notifications, password resets and the `exists` and `unique` validation rules ask `venom.database.Database.connection(name)` for a connection with a `table(name)` method that returns a query builder with `where`, `whereIn`, `whereNull`, `orderBy`, `limit`, `first`, `get`, `count`, `exists`, `insert`, `update`, `delete` and `increment`, and a `transaction` method.
- **Not found.** An ORM registers its "record not found" exception with `NotFound.register(...)`, and Venom answers it with a 404 page or JSON.
- **Route model binding.** `def show(this, post: Post)` binds any class with a `resolveRouteBinding(value, field=None)` class method. Returning `None` becomes a 404.
- **Testing.** `RefreshDatabase` asks the refresher registered with `Database.refreshUsing(...)` to migrate a throwaway database.

</div>

You fill in those seams with a service provider of your own:

```python
from venom.database import Database
from venom.http.exceptions import NotFound


class MyOrmServiceProvider:
    def __init__(this, app):
        this.app = app

    def register(this):
        Database.resolveConnectionsUsing(lambda name=None: my_orm.connection(name))
        NotFound.register(my_orm.DoesNotExist)

    def boot(this):
        pass
```

Then list it in `bootstrap/providers.py` and turn VenomORM's provider off with `dontDiscover`, or uninstall VenomORM:

```python
dontDiscover = ['venomorm']

providers = [
    'app.Providers.AppServiceProvider',
    'app.Providers.MyOrmServiceProvider',
]
```

Raw SQL with `DB` keeps working when VenomORM is off: it runs on the ORM's connection if your provider registered one, and on Venom's own connections otherwise. Without any registered connection, the drivers that store rows in a database (the database cache store, session driver and queue) raise an error explaining which bridge to install, and the file, array and redis drivers keep working.

> [!WARNING]
> The generators that write ORM code, `make:model`, `make:migration`, `make:seeder`, `make:factory`, `make:auth`, `install:api` and the `*:table` migration commands, write VenomORM code. They refuse to run, and say why, when VenomORM is not installed or is turned off with `dontDiscover`. `make:controller`, `make:request`, `make:view` and the other generators work with any ORM.

<a name="tinker"></a>
## Connecting to the Database CLI With Tinker

`venom tinker` opens an interactive Python prompt inside your application. With VenomORM installed, `DB`, `Schema`, `Model` and the rest of VenomORM's names are already imported, so you can try a query straight away:

```shell
venom tinker
```

```python
>>> DB.table('users').count()
3
>>> Schema.getColumnListing('users')
['id', 'name', 'email', 'email_verified_at', 'password', 'remember_token', 'created_at', 'updated_at']
```
