# Database: Migrations

- [Introduction](#introduction)
- [Generating Migrations](#generating-migrations)
- [Migration Structure](#migration-structure)
    - [Migrations With up and down](#migrations-with-up-and-down)
    - [Declarative Migrations](#declarative-migrations)
    - [Setting the Migration Connection](#setting-the-migration-connection)
    - [Migrations and Transactions](#migrations-and-transactions)
- [Running Migrations](#running-migrations)
    - [Rolling Back Migrations](#rolling-back-migrations)
    - [Refreshing and Dropping All Tables](#refreshing-and-dropping-all-tables)
- [Tables](#tables)
    - [Creating Tables](#creating-tables)
    - [Updating Tables](#updating-tables)
    - [Renaming and Dropping Tables](#renaming-and-dropping-tables)
- [Columns](#columns)
    - [Creating Columns](#creating-columns)
    - [Available Column Types](#available-column-types)
    - [Column Modifiers](#column-modifiers)
    - [Modifying Columns](#modifying-columns)
    - [Renaming Columns](#renaming-columns)
    - [Dropping Columns](#dropping-columns)
- [Indexes](#indexes)
    - [Creating Indexes](#creating-indexes)
    - [Dropping Indexes](#dropping-indexes)
    - [Foreign Key Constraints](#foreign-key-constraints)
- [Running Migrations Outside Venom](#running-migrations-outside-venom)

<a name="introduction"></a>
## Introduction

Migrations are like version control for your database. They let your team define the application's database schema and share it. If you have ever had to tell a teammate to add a column to their local database by hand after pulling your changes, migrations solve that problem.

Migrations come from [VenomORM](/docs/{{version}}/venomorm), Venom's default ORM, together with the `Schema` facade, which creates and changes tables in the same way on every database Venom supports.

> [!NOTE]
> Your models pick up the columns a migration creates. A model that sets neither `fillable` nor `guarded` may be mass assigned every column of its table except the primary key and the timestamps, and its boolean, date, datetime and JSON columns are cast for you. A column a migration adds is seen at once. See [columns from the migration](/docs/{{version}}/venomorm#columns-from-the-migration).

<a name="generating-migrations"></a>
## Generating Migrations

Use the `make:migration` command to generate a migration. The new file is placed in your `database/migrations` folder. Each file name starts with a timestamp, which decides the order the migrations run in:

```shell
venom make:migration create_flights_table
```

This writes `database/migrations/2026_12_09_143000_create_flights_table.py`.

Venom reads the name of the migration to guess the table and whether the migration creates it. A name such as `create_flights_table` (or `create_flights`) gives you a migration that creates the `flights` table. A name that ends in `_to_`, `_from_`, `_in_` or `_on_` a table, such as `add_votes_to_users_table`, gives you a migration that changes the `users` table. When Venom cannot guess, you get an empty migration.

To say the table yourself, use the `--create` or `--table` option:

```shell
venom make:migration create_flight_logs --create=flight_logs

venom make:migration add_gate_to_flights --table=flights
```

Migration names are written in snake_case. Two migrations may not share a name: `make:migration` stops if one with the same name already exists.

> [!NOTE]
> `venom make:model Flight -m` creates the model and a `create_flights_table` migration together.

<a name="migration-structure"></a>
## Migration Structure

A migration is a class that extends `venomorm.Migration`, one per file, with an `up` method and a `down` method as in Laravel.

<a name="migrations-with-up-and-down"></a>
### Migrations With up and down

A migration is written exactly as Laravel writes one, with an `up` method that applies the change and a `down` method that reverses it. Inside them you use the `Schema` facade. This is the migration `make:migration create_flights_table` writes, with two columns added:

```python
from venomorm import Migration, Schema


class CreateFlightsTable(Migration):
    def up(this):
        """Run the migrations."""
        with Schema.create('flights') as table:
            table.id()
            table.string('name')
            table.string('airline')
            table.timestamps()

    def down(this):
        """Reverse the migrations."""
        Schema.dropIfExists('flights')
```

> [!NOTE]
> Laravel passes a closure to `Schema::create('flights', function (Blueprint $table) { ... })`. In Venom, `with Schema.create('flights') as table:` gives you the `Blueprint`, and the table is created when the block ends. A callable works too, for code ported straight from Laravel: `Schema.create('flights', lambda table: (table.id(), table.string('name')))`.

The same form changes existing tables, or touches several tables at once. `make:migration add_gate_to_flights --table=flights` writes one with `Schema.table` in both methods:

```python
from venomorm import Migration, Schema


class AddCountryAndAuthorColumns(Migration):
    def up(this):
        with Schema.table('users') as table:
            table.foreignId('country_id').nullable().index()

        with Schema.table('posts') as table:
            table.foreignId('user_id').nullable().index()

    def down(this):
        with Schema.table('posts') as table:
            table.dropColumn('user_id')

        with Schema.table('users') as table:
            table.dropColumn('country_id')
```

<a name="declarative-migrations"></a>
### Declarative Migrations

Venom also runs a shorter form that describes the table as data, with no `up` or `down`. Set `create` to the name of the table and `columns` to its columns:

```python
from venomorm import Migration
from venomorm.schema import id, string, timestamps


class CreateFlightsTable(Migration):
    create = 'flights'
    columns = [
        id(),
        string('name'),
        string('airline'),
        timestamps(),
    ]
```

A declarative migration knows how to reverse itself: rolling it back drops the table it created. Earlier releases generated this form, and those migrations keep working. New migrations are generated with `up` and `down`, as in Laravel, and you can mix both forms in one project.

`columns` may also be a `dict`. The key is the column name, so the helpers need no name of their own. For helpers that add several columns, such as `timestamps()` and `morphs()`, the key is a label (for `morphs`, the morph name):

```python
from venomorm import Migration
from venomorm.schema import boolean, foreignId, id, morphs, softDeletes, string, text, timestamps


class CreatePostsTable(Migration):
    create = 'posts'
    columns = {
        'id':          id(),
        'user_id':     foreignId().constrained().cascadeOnDelete(),
        'title':       string(),
        'body':        text().nullable(),
        'published':   boolean().default(False),
        'commentable': morphs(),
        'timestamps':  timestamps(),
        'deleted_at':  softDeletes(),
    }
```

Every [column modifier](#column-modifiers) and [foreign key](#foreign-key-constraints) method chains onto a helper exactly as it does onto a `Blueprint` column, and is replayed when the migration runs.

To add columns to an existing table instead, set `table` rather than `create`. Rolling back drops the columns you listed:

```python
from venomorm import Migration
from venomorm.schema import string


class AddSlugToPosts(Migration):
    table = 'posts'
    columns = {'slug': string(100).nullable()}
```

The helpers you can import from `venomorm.schema` are `id`, `uuid`, `string`, `char`, `text`, `mediumText`, `longText`, `integer`, `smallInteger`, `bigInteger`, `unsignedInteger`, `unsignedBigInteger`, `foreignId`, `float_`, `double`, `decimal`, `boolean`, `enum`, `json`, `date`, `dateTime`, `time`, `timestamp`, `timestamps`, `softDeletes`, `rememberToken`, `morphs` and `nullableMorphs`. Each takes the same arguments as the [Blueprint method](#available-column-types) of the same name, after the column name.

In the list form, an item may also be a callable that receives the `Blueprint`, for column types that have no helper:

```python
columns = [
    id(),
    lambda table: table.ipAddress('visitor'),
    lambda table: table.year('model_year'),
    timestamps(),
]
```

<a name="setting-the-migration-connection"></a>
### Setting the Migration Connection

If a migration works on a connection other than your default one, set its `connection` attribute:

```python
class CreateReportsTable(Migration):
    connection = 'pgsql'

    def up(this):
        with this.schema().create('reports') as table:
            table.id()
            table.string('title')

    def down(this):
        this.schema().dropIfExists('reports')
```

In `up` and `down`, `this.schema()` is the `Schema` facade for the migration's connection. A declarative migration uses the connection on its own.

<a name="migrations-and-transactions"></a>
### Migrations and Transactions

Each migration runs inside a database transaction, so a migration that fails halfway leaves nothing behind on databases that can roll back schema changes, such as PostgreSQL and SQLite. MySQL commits schema changes on its own, so on MySQL the migration runs without a transaction. To run a migration outside a transaction on any database, set `withinTransaction` to `False`:

```python
class AddFullTextIndex(Migration):
    withinTransaction = False
```

<a name="running-migrations"></a>
## Running Migrations

To run every outstanding migration, use the `migrate` command:

```shell
venom migrate
```

Venom records each migration it runs in a `migrations` table, which it creates the first time. Each run of `migrate` is a batch: the migrations it ran share a batch number, so they roll back together.

To see which migrations have run so far, use `migrate:status`:

```shell
venom migrate:status
```

It lists every migration with its batch, or `Pending` when it has not run yet.

#### Previewing the Migration SQL

To see the SQL a migration would run, without running it, use the `--pretend` option:

```shell
venom migrate --pretend
```

#### Running Each Migration in Its Own Batch

The `--step` option puts each migration in a batch of its own, so you can roll them back one at a time:

```shell
venom migrate --step
```

#### Seeding After Migrating

The `--seed` option runs your `DatabaseSeeder` once the migrations finish. Add `--seeder` to run another seeder:

```shell
venom migrate --seed

venom migrate --seed --seeder=UserSeeder
```

#### Choosing the Connection

Every migration command takes a `--database` option naming the connection to migrate:

```shell
venom migrate --database=pgsql
```

<a name="rolling-back-migrations"></a>
### Rolling Back Migrations

To roll back the last batch of migrations, use the `migrate:rollback` command. It may undo several migration files, all from the last batch:

```shell
venom migrate:rollback
```

The `--step` option rolls back a number of migrations, newest first, whatever their batch:

```shell
venom migrate:rollback --step=5
```

`--pretend` shows the SQL the rollback would run, without running it:

```shell
venom migrate:rollback --pretend
```

`migrate:reset` rolls back every migration your application has run:

```shell
venom migrate:reset
```

<a name="refreshing-and-dropping-all-tables"></a>
### Refreshing and Dropping All Tables

#### Roll Back and Migrate Using a Single Command

`migrate:refresh` rolls back all of your migrations and then runs them again. It rebuilds your whole database:

```shell
venom migrate:refresh

# Refresh the database and run all database seeds...
venom migrate:refresh --seed
```

#### Drop All Tables and Migrate

`migrate:fresh` drops every table in the database and then runs every migration. Unlike `refresh`, it does not run any `down` method, so it works even when a migration cannot be reversed:

```shell
venom migrate:fresh

venom migrate:fresh --seed
```

> [!WARNING]
> `migrate:fresh` drops every table in the database, whether or not a migration created it. Be careful on a database you share with other applications.

<a name="tables"></a>
## Tables

<a name="creating-tables"></a>
### Creating Tables

To create a new table, use `Schema.create`. The `with` block gives you a `Blueprint` to define the table's columns on, and the table is created when the block ends:

```python
from venomorm import Schema

with Schema.create('users') as table:
    table.id()
    table.string('name')
    table.string('email')
    table.timestamps()
```

You may use any of the schema builder's [column methods](#creating-columns) to define the table's columns.

#### Determining Table and Column Existence

`hasTable`, `hasColumn` and `hasColumns` check what exists already:

```python
if Schema.hasTable('users'):
    # The "users" table exists...
    ...

if Schema.hasColumn('users', 'email'):
    # The "users" table exists and has an "email" column...
    ...

if Schema.hasColumns('users', ['name', 'email']):
    ...
```

`Schema.getTables()` lists every table, and `Schema.getColumnListing('users')` lists a table's columns in order.

#### Database Connection and Table Options

To work on a connection other than the default, start from `Schema.connection`:

```python
with Schema.connection('sqlite').create('users') as table:
    table.id()
```

On MySQL and MariaDB, a few table options are available on the `Blueprint`:

```python
with Schema.create('users') as table:
    table.engine('InnoDB')
    table.charset('utf8mb4')
    table.collation('utf8mb4_unicode_ci')
    table.comment('Business calculations')

    # ...
```

`table.temporary()` makes the table temporary, visible only to the current connection, on every database.

<a name="updating-tables"></a>
### Updating Tables

`Schema.table` changes an existing table. It works like `Schema.create`, and the columns you add are added to the table:

```python
with Schema.table('users') as table:
    table.integer('votes')
```

<a name="renaming-and-dropping-tables"></a>
### Renaming and Dropping Tables

To rename a table, use `rename`:

```python
Schema.rename('posts', 'articles')
```

To drop a table, use `drop` or `dropIfExists`:

```python
Schema.drop('users')

Schema.dropIfExists('users')
```

<a name="columns"></a>
## Columns

<a name="creating-columns"></a>
### Creating Columns

Inside `Schema.create` or `Schema.table`, call the column methods on the `Blueprint`:

```python
with Schema.table('users') as table:
    table.integer('votes')
    table.string('nickname', 50).nullable()
```

<a name="available-column-types"></a>
### Available Column Types

The schema builder has a method for each type of column you will want to add. Every one takes the column name first.

#### Boolean Types

`boolean(name)` creates a boolean column. It is `tinyint(1)` on SQLite and MySQL, and `boolean` on PostgreSQL:

```python
table.boolean('confirmed')
```

#### String and Text Types

`char(name, length=255)` creates a fixed-length string column:

```python
table.char('name', 100)
```

`string(name, length=255)` creates a `varchar` column:

```python
table.string('name', 100)
```

`text(name)`, `mediumText(name)` and `longText(name)` create text columns. MySQL has separate `mediumtext` and `longtext` types; elsewhere all three are `text`:

```python
table.text('description')
table.mediumText('description')
table.longText('description')
```

#### Numeric Types

`increments(name)` creates an auto-incrementing `integer` primary key, and `bigIncrements(name)` an auto-incrementing big integer primary key:

```python
table.increments('id')
table.bigIncrements('id')
```

`id(name='id')` is an alias of `bigIncrements`:

```python
table.id()
```

`integer`, `tinyInteger`, `smallInteger`, `mediumInteger` and `bigInteger` create integer columns of each size, and `unsignedInteger`, `unsignedTinyInteger`, `unsignedSmallInteger` and `unsignedBigInteger` their unsigned forms. Unsigned columns are unsigned on MySQL; SQLite and PostgreSQL have no unsigned integers, so the column is a plain integer there:

```python
table.integer('votes')
table.tinyInteger('votes')
table.smallInteger('votes')
table.mediumInteger('votes')
table.bigInteger('votes')
table.unsignedBigInteger('votes')
```

`decimal(name, total=8, places=2)` creates a decimal column with a precision (total digits) and a scale (decimal digits), and `unsignedDecimal` an unsigned one:

```python
table.decimal('amount', 8, 2)
```

`double(name)` creates a double precision column, and `float_(name, precision=53)` a float column:

```python
table.double('amount')
table.float_('amount')
```

> [!NOTE]
> Laravel's `float` is spelled `float_` in Venom, with a trailing underscore, so that importing the declarative helper from `venomorm.schema` never hides Python's built-in `float`.

#### Date and Time Types

`date(name)`, `time(name)` and `year(name)` create date, time and year columns:

```python
table.date('created_at')
table.time('sunrise')
table.year('birth_year')
```

`dateTime(name, precision=0)` and `timestamp(name, precision=0)` create date and time columns, with an optional precision for fractional seconds on MySQL:

```python
table.dateTime('created_at', precision=0)
table.timestamp('added_at', precision=0)
```

`timestamps(precision=0)` creates the nullable `created_at` and `updated_at` columns VenomORM fills in for you. `nullableTimestamps` is an alias:

```python
table.timestamps()
```

`softDeletes(column='deleted_at', precision=0)` adds the nullable `deleted_at` column that [soft deletes](/docs/{{version}}/venomorm#soft-deleting) need:

```python
table.softDeletes()
```

#### Binary Types

`binary(name)` creates a `blob` column (`bytea` on PostgreSQL):

```python
table.binary('photo')
```

#### Object and JSON Types

`json(name)` creates a JSON column, and `jsonb(name)` a JSONB column on PostgreSQL. SQLite stores both as `text`:

```python
table.json('options')
table.jsonb('options')
```

#### UUID and ULID Types

`uuid(name='uuid')` creates a UUID column (`uuid` on PostgreSQL, `char(36)` on MySQL), and `ulid(name='ulid')` a 26 character ULID column:

```python
table.uuid('id')
table.ulid('id')
```

#### Network Types

`ipAddress(name='ip_address')` creates a string column long enough for an IPv6 address, and `macAddress(name='mac_address')` one for a MAC address:

```python
table.ipAddress('visitor')
table.macAddress('device')
```

#### Enum Type

`enum(name, allowed)` creates a column that only accepts the listed values. MySQL has a real `enum` type; on SQLite and PostgreSQL the column is a `varchar` with a check constraint:

```python
table.enum('difficulty', ['easy', 'hard'])
```

#### Relationship Types

`foreignId(name)` creates an unsigned big integer column for a foreign key, ready for [`constrained`](#foreign-key-constraints):

```python
table.foreignId('user_id')
```

`foreignIdFor(model, column=None)` creates the foreign key column for a model class, named after it:

```python
from app.Models import User

table.foreignIdFor(User)   # user_id
```

`foreignUuid(name)` creates a UUID column for a foreign key:

```python
table.foreignUuid('user_id')
```

`morphs(name)` adds the `{name}_type` string column and the `{name}_id` unsigned big integer column a [polymorphic relationship](/docs/{{version}}/venomorm-relationships#polymorphic-relationships) needs, with an index over both. `nullableMorphs(name)` makes both columns nullable:

```python
table.morphs('taggable')
table.nullableMorphs('taggable')
```

`rememberToken()` adds a nullable `remember_token` string column of 100 characters, for "remember me" logins:

```python
table.rememberToken()
```

<a name="column-modifiers"></a>
### Column Modifiers

Besides the column types, there are modifiers you can chain onto a column. For example, to make a column nullable:

```python
with Schema.table('users') as table:
    table.string('email').nullable()
```

| Modifier | Description |
| --- | --- |
| `.after('column')` | Place the column after another column (MySQL). |
| `.autoIncrement()` | Make an integer column auto-incrementing (primary key). |
| `.comment('my comment')` | Add a comment to a column (MySQL). |
| `.default(value)` | Give the column a default value. |
| `.first()` | Place the column first in the table (MySQL). |
| `.nullable(value=True)` | Allow `NULL` values. Columns are `not null` unless you call it. |
| `.unsigned()` | Make an integer column unsigned (MySQL). |
| `.useCurrent()` | Make a timestamp column default to `CURRENT_TIMESTAMP`. |
| `.useCurrentOnUpdate()` | Set a timestamp column to `CURRENT_TIMESTAMP` whenever the row is updated (MySQL). |
| `.index(name=None)` | Add an index on the column. |
| `.unique(name=None)` | Add a unique index on the column. |

#### Default Expressions

`default` takes a plain value, which is written into the column definition as a literal: a string, a number, `True` or `False` (written as `1` and `0`, or `true` and `false` on PostgreSQL), or `None`:

```python
with Schema.create('flights') as table:
    table.id()
    table.string('status').default('scheduled')
    table.integer('delay_minutes').default(0)
    table.boolean('cancelled').default(False)
    table.timestamp('departs_at').useCurrent()
```

<a name="modifying-columns"></a>
### Modifying Columns

The `change` method modifies the type and attributes of an existing column. For example, to make a `string` column longer:

```python
with Schema.table('users') as table:
    table.string('name', 50).change()
```

When you change a column, write its whole definition again, with every modifier you want it to have. A column you change without `nullable` becomes `not null`:

```python
with Schema.table('users') as table:
    table.integer('votes').nullable().default(0).change()
```

> [!WARNING]
> SQLite cannot change a column in place, so `change` raises an error there. On SQLite, add a new column, copy the data across, and drop the old column.

<a name="renaming-columns"></a>
### Renaming Columns

To rename a column, use `renameColumn`:

```python
with Schema.table('users') as table:
    table.renameColumn('from', 'to')
```

<a name="dropping-columns"></a>
### Dropping Columns

To drop a column, use `dropColumn`. Pass several names, or a list, to drop several at once:

```python
with Schema.table('users') as table:
    table.dropColumn('votes')

with Schema.table('users') as table:
    table.dropColumn('votes', 'avatar', 'location')
```

#### Available Command Aliases

| Command | Description |
| --- | --- |
| `table.dropMorphs('morphable')` | Drop the `morphable_id` and `morphable_type` columns and their index. |
| `table.dropRememberToken()` | Drop the `remember_token` column. |
| `table.dropSoftDeletes()` | Drop the `deleted_at` column. |
| `table.dropTimestamps()` | Drop the `created_at` and `updated_at` columns. |

<a name="indexes"></a>
## Indexes

<a name="creating-indexes"></a>
### Creating Indexes

The schema builder supports several kinds of index. This example creates a new `email` column and makes its values unique, by chaining `unique` onto the column definition:

```python
with Schema.table('users') as table:
    table.string('email').unique()
```

You may also create the index after defining the column, by calling `unique` on the `Blueprint` with the column's name:

```python
table.unique('email')
```

Pass a list of columns for a compound (composite) index:

```python
table.index(['account_id', 'created_at'])
```

Venom names each index after the table, the columns and the index type, such as `users_email_unique`. Pass a second argument to name it yourself:

```python
table.unique('email', 'unique_email')
```

#### Available Index Types

| Command | Description |
| --- | --- |
| `table.primary('id')` | Add a primary key. |
| `table.primary(['id', 'parent_id'])` | Add a composite primary key. |
| `table.unique('email')` | Add a unique index. |
| `table.index('state')` | Add an index. |

`primaryKey` is an alias of `primary`. A composite primary key is the usual key of a pivot table:

```python
with Schema.create('category_post') as table:
    table.foreignId('category_id').constrained().cascadeOnDelete()
    table.foreignId('post_id').constrained().cascadeOnDelete()
    table.boolean('featured').default(False)
    table.timestamps()
    table.primary(['category_id', 'post_id'])
```

To make a single non-incrementing column the primary key, such as a string code, use `table.primary('code')` after defining the column.

<a name="dropping-indexes"></a>
### Dropping Indexes

To drop an index, pass its name. Or pass a list of columns, and the conventional name is worked out for you:

| Command | Description |
| --- | --- |
| `table.dropPrimary('users_id_primary')` | Drop a primary key (MySQL and PostgreSQL). |
| `table.dropUnique('users_email_unique')` | Drop a unique index. |
| `table.dropIndex('geo_state_index')` | Drop a basic index. |

```python
with Schema.table('geo') as table:
    table.dropIndex(['state'])   # Drops index 'geo_state_index'
```

<a name="foreign-key-constraints"></a>
### Foreign Key Constraints

The schema builder can create foreign key constraints, which keep the data in your tables consistent. For example, a `user_id` column on the `posts` table that references the `id` column on the `users` table:

```python
with Schema.table('posts') as table:
    table.unsignedBigInteger('user_id')

    table.foreign('user_id').references('id').on('users')
```

That syntax is verbose, so there are shorter methods that rely on conventions. `foreignId` creates the column and `constrained` adds the constraint:

```python
with Schema.table('posts') as table:
    table.foreignId('user_id').constrained()
```

`constrained` guesses the table from the column name: `user_id` references `users.id`. If your table does not follow the convention, pass its name, and the referenced column if it is not `id`:

```python
with Schema.table('posts') as table:
    table.foreignId('user_id').constrained('users', 'id')
```

You may also say what should happen when the referenced row is deleted or updated:

```python
table.foreignId('user_id') \
    .constrained() \
    .onUpdate('cascade') \
    .onDelete('cascade')
```

The same actions have expressive names:

| Method | Description |
| --- | --- |
| `.cascadeOnUpdate()` | Updates cascade. |
| `.restrictOnUpdate()` | Updates are restricted. |
| `.cascadeOnDelete()` | Deletes cascade. |
| `.restrictOnDelete()` | Deletes are restricted. |
| `.nullOnDelete()` | Deletes set the foreign key to null. |
| `.noActionOnDelete()` | Deletes do nothing. |

A foreign key column that may be empty takes `nullable`, which you may chain after `constrained`:

```python
table.foreignId('user_id').constrained().nullOnDelete().nullable()
```

> [!WARNING]
> SQLite can only create a foreign key together with its table. A foreign key added later in `Schema.table` is skipped on SQLite, as in Laravel, and dropping one is a no-op there.

#### Dropping Foreign Keys

To drop a foreign key, pass the constraint's name to `dropForeign`. Constraints are named after the table, the column and `_foreign`. You may also pass a list with the column name, and the conventional name is used:

```python
table.dropForeign('posts_user_id_foreign')

table.dropForeign(['user_id'])
```

`dropConstrainedForeignId` drops the constraint and then the column:

```python
table.dropConstrainedForeignId('user_id')
```

#### Toggling Foreign Key Constraints

You can turn foreign key constraints off and on, for example while you load data in an order the constraints would reject:

```python
Schema.disableForeignKeyConstraints()

# Constraints are not checked here...

Schema.enableForeignKeyConstraints()
```

<a name="running-migrations-outside-venom"></a>
## Running Migrations Outside Venom

The `migrate` commands are built on VenomORM's `Migrator`. If you use VenomORM on its own, run migrations with it directly:

```python
from venomorm import Migrator

migrator = Migrator('database/migrations', output=print)

migrator.run()                 # venom migrate
migrator.run(pretend=True)     # venom migrate --pretend
migrator.run(step=True)        # venom migrate --step
migrator.rollback()            # venom migrate:rollback
migrator.rollback(steps=2)     # venom migrate:rollback --step=2
migrator.reset()               # venom migrate:reset
migrator.refresh()             # venom migrate:refresh
migrator.fresh()               # venom migrate:fresh
migrator.status()              # venom migrate:status
```

`Migrator` takes the folder (or a list of folders) holding the migration files, the name of the connection to use, an `output` callable that receives each progress line, and the name of the migrations table, `migrations` by default. `run`, `rollback`, `reset`, `refresh` and `fresh` return the names of the migrations they ran, and `status` returns a list of dicts with each migration's name, whether it `ran`, and its `batch`.

Migration files are run in the order of their names. A file whose name starts with `_` is skipped, and each file must define exactly one `Migration` class.
