# Database: Migrations

- [Introduction](#introduction)
- [Generating Migrations](#generating-migrations)
    - [Squashing Migrations](#squashing-migrations)
- [Migration Structure](#migration-structure)
    - [Migrations With up and down](#migrations-with-up-and-down)
    - [Declarative Migrations](#declarative-migrations)
    - [Setting the Migration Connection](#setting-the-migration-connection)
    - [Migrations and Transactions](#migrations-and-transactions)
- [Running Migrations](#running-migrations)
    - [Rolling Back Migrations](#rolling-back-migrations)
    - [Refreshing and Dropping All Tables](#refreshing-and-dropping-all-tables)
    - [Running Migrations in Production](#running-migrations-in-production)
- [Tables](#tables)
    - [Creating Tables](#creating-tables)
    - [Updating Tables](#updating-tables)
    - [Renaming and Dropping Tables](#renaming-and-dropping-tables)
    - [Inspecting Tables](#inspecting-tables)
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
    - [Renaming Indexes](#renaming-indexes)
    - [Foreign Key Constraints](#foreign-key-constraints)
- [Changing Tables on SQLite](#changing-tables-on-sqlite)
- [Database Commands](#database-commands)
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

> [!NOTE]
> To keep migrations in another folder, set `migrations` in [`[tool.venom.paths]`](/docs/{{version}}/structure#moving-folders). `make:migration` writes there and `venom migrate` runs from there.

Venom reads the name of the migration to guess the table and whether the migration creates it. A name such as `create_flights_table` (or `create_flights`) gives you a migration that creates the `flights` table. A name that ends in `_to_`, `_from_`, `_in_` or `_on_` a table, such as `add_votes_to_users_table`, gives you a migration that changes the `users` table. When Venom cannot guess, you get an empty migration.

To say the table yourself, use the `--create` or `--table` option:

```shell
venom make:migration create_flight_logs --create=flight_logs

venom make:migration add_gate_to_flights --table=flights
```

Migration names are written in snake_case. Two migrations may not share a name: `make:migration` stops if one with the same name already exists.

> [!NOTE]
> `venom make:model Flight -m` creates the model and a `create_flights_table` migration together.

> [!NOTE]
> Outside a Venom app, the `venomorm` command that comes with VenomORM has the same generators: `venomorm make:migration create_flights_table`, with the same `--create` and `--table` options and a `--path`. See [Generating Migrations](/docs/{{version}}/venomorm-standalone#generating-migrations).

<a name="squashing-migrations"></a>
### Squashing Migrations

As your application grows, your migrations folder fills up with hundreds of files. You may squash them into a single SQL file with the `schema:dump` command:

```shell
venom schema:dump

# Dump the current database schema and delete all existing migrations...
venom schema:dump --prune
```

The dump is written to `database/schema/{connection}-schema.sql`, such as `database/schema/sqlite-schema.sql`, and it ends with the rows of your `migrations` table, so a database loaded from it knows which migrations already ran. The `--path` option writes the dump somewhere else, and `--database` dumps another connection:

```shell
venom schema:dump --database=pgsql --path=backups/schema.sql
```

When you run `migrate` and the `migrations` table does not exist yet, Venom loads the dump for the connection first, and then runs only the migrations that are not in it. `migrate:fresh` does the same after it drops every table. `migrate` and `migrate:fresh` take a `--schema-path` option to load another dump file.

Commit the dump to source control, so new developers on your team can create the database quickly.

SQLite is dumped from `sqlite_master` and MySQL and MariaDB with `SHOW CREATE TABLE`, with nothing to install. PostgreSQL is dumped with `pg_dump`, which must be on your `PATH`: it comes with the PostgreSQL client tools.

> [!NOTE]
> `migrate:status` lists only the migration files it can find. After `--prune`, the migrations inside the dump are no longer listed.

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

The helpers you can import from `venomorm.schema` are `id`, `uuid`, `string`, `char`, `text`, `mediumText`, `longText`, `integer`, `smallInteger`, `bigInteger`, `unsignedInteger`, `unsignedBigInteger`, `foreignId`, `float_`, `double`, `decimal`, `boolean`, `enum`, `json`, `date`, `dateTime`, `time`, `timestamp`, `timestamps`, `softDeletes`, `rememberToken`, `morphs` and `nullableMorphs`, together with `ulid`, `foreignUuid`, `foreignUlid`, `uuidMorphs`, `nullableUuidMorphs`, `ulidMorphs`, `nullableUlidMorphs`, `timestampTz`, `timestampsTz`, `nullableTimestampsTz`, `softDeletesTz`, `dateTimeTz`, `timeTz`, `geometry` and `geography`. Each takes the same arguments as the [Blueprint method](#available-column-types) of the same name, after the column name.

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

It lists every migration with its batch, or `Pending` when it has not run yet. The `--pending` option lists only the migrations that have not run, and the command then exits with status `1` when there are any, which is handy as a check in a deploy script:

```shell
venom migrate:status --pending
```

`migrate` creates the `migrations` table on its first run. To create it on its own, use `migrate:install`:

```shell
venom migrate:install
```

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

#### Choosing the Migrations Folder

`migrate`, `migrate:rollback`, `migrate:reset`, `migrate:refresh`, `migrate:fresh` and `migrate:status` take a `--path` option to read migrations from another folder instead of `database/migrations`. Repeat it to read several folders:

```shell
venom migrate --path=database/migrations/reports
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

The `--batch` option rolls back one batch by its number, as `migrate:status` shows it:

```shell
venom migrate:rollback --batch=3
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

By default, `migrate:fresh` drops tables only. Add `--drop-views` to drop every view as well:

```shell
venom migrate:fresh --drop-views
```

> [!WARNING]
> `migrate:fresh` drops every table in the database, whether or not a migration created it. Be careful on a database you share with other applications.

<a name="running-migrations-in-production"></a>
### Running Migrations in Production

Some migration operations are destructive, so they could lose you data. When `APP_ENV` is `production`, `migrate`, `migrate:rollback`, `migrate:reset`, `migrate:refresh`, `migrate:fresh`, `db:seed` and `db:wipe` ask you to confirm before they run, and they stop when there is no one at the terminal to answer. To run them without the question, for example from a deploy script, use the `--force` option:

```shell
venom migrate --force
```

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

<a name="inspecting-tables"></a>
### Inspecting Tables

The `Schema` facade can describe the tables, views, columns, indexes and foreign keys of your database. `getTables` returns every table with its details. Each item is the table's name as a string, so `'users' in Schema.getTables()` works, and its details are read by key:

```python
for table in Schema.getTables():
    print(table['name'], table['schema'], table['size'], table['engine'])
```

`size` is in bytes, or `None` when the database cannot tell (SQLite reports it only when it was built with the `dbstat` table). `getTableListing` returns just the names, sorted.

```python
Schema.getTableListing()            # ['migrations', 'posts', 'users']

Schema.getViews()                   # [{'name': 'active_users', 'schema': 'main', 'definition': 'select ...'}]
Schema.hasView('active_users')

Schema.getColumns('users')          # [{'name': 'id', 'type': 'integer', 'nullable': False, 'auto_increment': True, ...}]
Schema.getColumnTypes('users')      # {'id': 'integer', 'name': 'varchar', ...}

Schema.getIndexes('posts')          # [{'name': 'posts_user_id_index', 'columns': ['user_id'], 'unique': False, 'primary': False, ...}]
Schema.getIndexListing('posts')

Schema.getForeignKeys('posts')      # [{'name': 'posts_user_id_foreign', 'columns': ['user_id'], 'foreign_table': 'users', ...}]
```

Each column from `getColumns` has its `name`, `type`, `type_name`, `nullable`, `default`, `auto_increment`, `comment`, `collation` and `generation`. Each foreign key has its `name`, `columns`, `foreign_schema`, `foreign_table`, `foreign_columns`, `on_update` and `on_delete`.

`hasIndex` checks for an index by name, or by its columns, and optionally its type: `primary`, `unique`, or the index method such as `btree`:

```python
Schema.hasIndex('users', 'users_email_unique')

Schema.hasIndex('users', ['email'], 'unique')
```

#### Changing a Table Only When a Column Exists

`whenTableHasColumn` and `whenTableDoesntHaveColumn` change a table only when it has, or does not have, a column. They make a migration safe to run on databases that are at different versions:

```python
Schema.whenTableDoesntHaveColumn('users', 'nickname', lambda table: table.string('nickname').nullable())

Schema.whenTableHasColumn('users', 'legacy_code', lambda table: table.dropColumn('legacy_code'))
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

`timestampTz(name, precision=0)`, `dateTimeTz(name, precision=0)` and `timeTz(name, precision=0)` create columns with a time zone. `timestampsTz(precision=0)` (and its alias `nullableTimestampsTz`) adds nullable `created_at` and `updated_at` columns of that type, and `softDeletesTz(column='deleted_at', precision=0)` a nullable `deleted_at` one:

```python
table.timestampTz('seen_at')
table.timestampsTz()
table.softDeletesTz()
```

Only PostgreSQL stores the time zone: there the columns are `timestamp with time zone` and `time with time zone`. MySQL, MariaDB and SQLite have no such type, so the column is the plain `timestamp`, `datetime` or `time` column.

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

`uuid(name='uuid')` creates a UUID column (`uuid` on PostgreSQL, `char(36)` on MySQL), and `ulid(name='ulid', length=26)` a 26 character ULID column:

```python
table.uuid('id')
table.ulid('id')
```

Use them with the [`HasUuids` and `HasUlids`](/docs/{{version}}/venomorm#string-and-uuid-keys) model traits.

#### Network Types

`ipAddress(name='ip_address')` creates a string column long enough for an IPv6 address, and `macAddress(name='mac_address')` one for a MAC address:

```python
table.ipAddress('visitor')
table.macAddress('device')
```

#### Spatial Types

`geometry(name, subtype=None, srid=0)` and `geography(name, subtype=None, srid=4326)` create spatial columns. The subtype names the shape, such as `point`, `linestring` or `polygon`:

```python
table.geometry('area')
table.geometry('location', subtype='point', srid=4326)
table.geography('location', subtype='point')
```

On PostgreSQL they are PostGIS columns, such as `geometry(point,4326)`, so the PostGIS extension must be installed. MySQL and MariaDB have one spatial family: the subtype is the column type, and the SRID a column attribute. SQLite has no spatial types, so the column is stored as `text` there.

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

`foreignUlid(name, length=26)` creates a ULID column for a foreign key:

```python
table.foreignUlid('user_id')
```

`morphs(name)` adds the `{name}_type` string column and the `{name}_id` unsigned big integer column a [polymorphic relationship](/docs/{{version}}/venomorm-relationships#polymorphic-relationships) needs, with an index over both. `nullableMorphs(name)` makes both columns nullable:

```python
table.morphs('taggable')
table.nullableMorphs('taggable')
```

When the related models use UUID or ULID keys, use `uuidMorphs` or `ulidMorphs` instead, so the `{name}_id` column has the matching type. `nullableUuidMorphs` and `nullableUlidMorphs` are their nullable forms. Every morphs method takes an optional index name as its second argument:

```python
table.uuidMorphs('taggable')
table.ulidMorphs('taggable')
table.nullableUlidMorphs('taggable', 'taggable_lookup')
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
| `.charset('utf8mb4')` | Set the character set of the column (MySQL and MariaDB). |
| `.collation('utf8mb4_unicode_ci')` | Set the collation of the column. |
| `.comment('my comment')` | Add a comment to a column (MySQL and PostgreSQL). |
| `.default(value)` | Give the column a default value. |
| `.first()` | Place the column first in the table (MySQL). |
| `.from_(integer)` | Alias of `startingValue`. Laravel's `from()`, spelled `from_` because `from` is a Python keyword. |
| `.invisible()` | Leave the column out of `select *` queries (MySQL; other databases ignore it). |
| `.nullable(value=True)` | Allow `NULL` values. Columns are `not null` unless you call it. |
| `.startingValue(integer)` | Set the first value of an auto-incrementing column. |
| `.storedAs(expression)` | Create a stored generated column. |
| `.unsigned()` | Make an integer column unsigned (MySQL). |
| `.useCurrent()` | Make a timestamp column default to `CURRENT_TIMESTAMP`. |
| `.useCurrentOnUpdate()` | Set a timestamp column to `CURRENT_TIMESTAMP` whenever the row is updated (MySQL). |
| `.virtualAs(expression)` | Create a virtual generated column (SQLite and MySQL). |
| `.index(name=None)` | Add an index on the column. |
| `.unique(name=None)` | Add a unique index on the column. |
| `.fulltext(name=None, language=None)` | Add a [full text index](#creating-indexes) on the column. |
| `.spatialIndex(name=None)` | Add a [spatial index](#creating-indexes) on the column. |

#### Generated Columns

A generated column is computed by the database from other columns of the row. `storedAs` computes the value when the row is written and stores it, and `virtualAs` computes it each time the row is read:

```python
with Schema.create('people') as table:
    table.id()
    table.string('first_name')
    table.string('last_name')
    table.string('full_name').storedAs("first_name || ' ' || last_name")
    table.string('upper_last_name').virtualAs('upper(last_name)')
```

The expression is SQL, written in your database's dialect (`||` joins strings on SQLite and PostgreSQL; MySQL uses `concat(...)`). PostgreSQL has stored generated columns only, so `virtualAs` raises an error there. A generated column never has a default, so `default` is ignored on one.

#### Starting Values

`startingValue` sets the first value an auto-incrementing column hands out, on every database:

```python
with Schema.create('invoices') as table:
    table.id().startingValue(1000)
    table.string('customer')
```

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

> [!NOTE]
> SQLite cannot change a column in place, so on SQLite `change` rebuilds the table for you, keeping its rows, indexes and triggers. See [changing tables on SQLite](#changing-tables-on-sqlite).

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
| `table.fullText('body')` | Add a full text index (MySQL and PostgreSQL). |
| `table.fullText('body', 'body_search', 'german')` | Add a full text index with a PostgreSQL language. |
| `table.spatialIndex('location')` | Add a spatial index (MySQL and PostgreSQL). |

A full text index is a `FULLTEXT` index on MySQL and MariaDB, and a `gin` index over `to_tsvector(...)` on PostgreSQL, in `english` unless you pass another language. It is what [`whereFullText`](/docs/{{version}}/queries#full-text-where-clauses) searches with. SQLite has no full text index on an ordinary table, so `fullText` adds nothing there. A spatial index is `SPATIAL` on MySQL and a `gist` index on PostgreSQL, and it is skipped on SQLite too.

`primaryKey` is an alias of `primary`. A composite primary key is the usual key of a pivot table:

```python
with Schema.create('category_post') as table:
    table.foreignId('category_id').constrained().cascadeOnDelete()
    table.foreignId('post_id').constrained().cascadeOnDelete()
    table.boolean('featured').default(False)
    table.timestamps()
    table.primary(['category_id', 'post_id'])
```

To make a single non-incrementing column the primary key, such as a string code, chain `primary` onto it, `table.string('code').primary()`, or use `table.primary('code')` after defining the column. Before venom-orm 0.0.14 only the second form worked.

<a name="dropping-indexes"></a>
### Dropping Indexes

To drop an index, pass its name. Or pass a list of columns, and the conventional name is worked out for you:

| Command | Description |
| --- | --- |
| `table.dropPrimary()` | Drop the primary key. On PostgreSQL, pass the constraint's name when it is not `{table}_pkey`. |
| `table.dropUnique('users_email_unique')` | Drop a unique index. |
| `table.dropIndex('geo_state_index')` | Drop a basic index. |
| `table.dropFullText('posts_body_fulltext')` | Drop a full text index. |
| `table.dropSpatialIndex('geo_location_spatialindex')` | Drop a spatial index. |

```python
with Schema.table('geo') as table:
    table.dropIndex(['state'])   # Drops index 'geo_state_index'
```

<a name="renaming-indexes"></a>
### Renaming Indexes

To rename an index, use `renameIndex` with the current name and the new one:

```python
with Schema.table('users') as table:
    table.renameIndex('from', 'to')
```

SQLite cannot rename an index, so there the index is dropped and created again under the new name.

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

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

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

> [!NOTE]
> SQLite can only create a foreign key together with its table. A foreign key added or dropped later in `Schema.table` therefore [rebuilds the table](#changing-tables-on-sqlite) on SQLite, so the constraint is really there (or really gone) afterwards. Dropping a foreign key that does not exist does nothing.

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

`withoutForeignKeyConstraints` runs a callable with the constraints off, and turns them back on afterwards even when it raises. It returns what the callable returns:

```python
Schema.withoutForeignKeyConstraints(lambda: DB.table('posts').insert(rows))
```

> [!NOTE]
> On PostgreSQL, turning constraints off defers them to the end of the transaction, and only constraints declared `DEFERRABLE` can be deferred, as in Laravel.

<a name="changing-tables-on-sqlite"></a>
## Changing Tables on SQLite

SQLite's `ALTER TABLE` can only add, rename and drop plain columns. For everything else, Venom rebuilds the table, following the procedure in the SQLite documentation (and Laravel 11): it creates a new table with the changed definition, copies the rows across, drops the old table, renames the new one into place, and creates its indexes and triggers again. Views that read the table keep working, and an auto-incrementing key carries on from where it was.

The rebuild happens on its own when a migration on SQLite:

<div class="content-list" markdown="1">

- changes a column with `change`,
- adds a foreign key to an existing table, such as `foreignId('user_id').constrained()`, or drops one with `dropForeign`,
- adds a primary key with `primary`, or drops one with `dropPrimary`,
- adds an auto-incrementing column, or a `storedAs` generated column,
- drops a column that is part of an index or a foreign key.

</div>

Dropping a plain column still uses `ALTER TABLE ... DROP COLUMN`. Every column the migration does not touch keeps its exact definition, including its collation, checks and generated expression.

```python
with Schema.table('users') as table:
    table.string('name', 100).change()
    table.foreignId('team_id').nullable().constrained().nullOnDelete()
```

Foreign key checks must be off during a rebuild, so dropping the old table never cascades into the tables that point at it, and SQLite can only turn them off outside a transaction. When a rebuild inside a migration's transaction would touch a table that other tables reference, Venom rolls the migration back and runs it again with foreign keys paused. Before it commits, it runs `pragma foreign_key_check`, and if the migration left rows pointing at missing parents, it rolls back and tells you which table. A rebuild you run yourself inside `DB.transaction` on such a table raises `ForeignKeysMustBeOff` instead.

`migrate --pretend` shows the statements of a rebuild without running them.

<a name="database-commands"></a>
## Database Commands

A few more commands work with the database as a whole.

`db:wipe` drops every table, and every view too with `--drop-views`, without running any migration:

```shell
venom db:wipe

venom db:wipe --drop-views --database=pgsql
```

`db:show` gives an overview of the database: the platform and its version, the connection details, and each table with its size. `--counts` adds the number of rows of each table, `--views` lists the views, and `--json` prints the same information as JSON:

```shell
venom db:show

venom db:show --counts --views
```

`db:table` describes one table: its columns with their types, its indexes and its foreign keys. It also takes `--json`:

```shell
venom db:table users
```

`model:show` describes a model: its class, connection and table, each attribute with its type, whether it is fillable, hidden or cast, its relationships and the observers listening to it:

```shell
venom model:show Flight

venom model:show app.Models.Flight --json
```

Every one of these commands takes `--database` (except `model:show`) to work on another connection. See [inspecting your databases](/docs/{{version}}/database#inspecting-your-databases) for more.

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
migrator.install()             # venom migrate:install
migrator.rollback(batch=3)     # venom migrate:rollback --batch=3
migrator.fresh(dropViews=True) # venom migrate:fresh --drop-views
```

`Migrator` takes the folder (or a list of folders) holding the migration files, the name of the connection to use, an `output` callable that receives each progress line, the name of the migrations table, `migrations` by default, and a `schemaPath`: the [schema dump](#squashing-migrations) to load into an empty database, or a folder holding one `{connection}-schema.sql` file per connection. `run`, `rollback`, `reset`, `refresh` and `fresh` return the names of the migrations they ran, and `status` returns a list of dicts with each migration's name, whether it `ran`, and its `batch`.

Migration files are run in the order of their names. A file whose name starts with `_` is skipped, and each file must define exactly one `Migration` class.

VenomORM also ships its own console command, `venomorm`, with the same commands and options as on this page: `venomorm migrate`, `venomorm migrate:status --pending`, `venomorm schema:dump --prune`, `venomorm db:show` and the rest. See [VenomORM outside Venom](/docs/{{version}}/venomorm-standalone#migrations-and-the-venomorm-command).
