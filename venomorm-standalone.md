# VenomORM Outside Venom

- [Introduction](#introduction)
- [Installation](#installation)
- [Configuring Connections](#configuring-connections)
    - [SQLite](#sqlite)
    - [MySQL and MariaDB](#mysql-and-mariadb)
    - [PostgreSQL](#postgresql)
    - [Several Connections](#several-connections)
    - [Read From the Environment](#read-from-the-environment)
- [Models in Your Own Project](#models-in-your-own-project)
- [Migrations and the venomorm Command](#migrations-and-the-venomorm-command)
- [Generators](#generators)
    - [Generating Models](#generating-models)
    - [Generating Migrations](#generating-migrations)
    - [Generating Factories](#generating-factories)
    - [Generating Seeders](#generating-seeders)
    - [A Whole Model in One Command](#a-whole-model-in-one-command)
- [Threads, Processes and Connections](#threads-processes-and-connections)
- [Plain Scripts](#plain-scripts)
- [Flask](#flask)
- [FastAPI](#fastapi)
    - [Sync or Async Endpoints](#sync-or-async-endpoints)
    - [Returning Models](#returning-models-from-fastapi)
- [Django](#django)
    - [Sharing Django's Database Settings](#sharing-djangos-database-settings)
    - [Next to the Django ORM](#next-to-the-django-orm)
- [Starlette, Litestar and Other ASGI Apps](#other-asgi-apps)
- [Background Workers](#background-workers)
- [Pagination Outside Venom](#pagination-outside-venom)
- [Dates, Encryption and Hashing](#dates-encryption-and-hashing)
- [Logging Queries](#logging-queries)
- [Testing](#testing)
- [What Venom Adds](#what-venom-adds)

<a name="introduction"></a>
## Introduction

VenomORM is the database layer of Venom, published as its own package, `venom-orm`. It does not import
the framework. Everything on the VenomORM, query builder, migration and seeding pages works the same
in a Flask app, a FastAPI service, a Django project, a Celery worker or a ten-line script.

A standalone application needs three things, all covered on this page:

1. **A connection configuration**, given once at startup with `DB.configure(...)`.
2. **Its tables**, created by migrations run with the `venomorm` command, or by `Schema` calls.
3. **Your models**, plain classes that extend `Model`.

```python
from venomorm import DB, Model, Schema

DB.configure({"default": "sqlite", "connections": {"sqlite": {"driver": "sqlite", "database": "app.sqlite"}}})

with Schema.create("posts") as table:
    table.id()
    table.string("title")
    table.timestamps()

class Post(Model):
    fillable = ["title"]

Post.create({"title": "Hello"})
print(Post.latest().first().title)
```

<a name="installation"></a>
## Installation

```shell
pip install "venom-orm>=0.0.6,<0.1"           # SQLite, which ships with Python
pip install "venom-orm[mysql]>=0.0.6,<0.1"    # MySQL and MariaDB, through PyMySQL
pip install "venom-orm[pgsql]>=0.0.6,<0.1"    # PostgreSQL, through psycopg 3
pip install "venom-orm[all]>=0.0.6,<0.1"      # both drivers
```

VenomORM needs Python 3.11 or newer. Install `faker` as well if your factories should produce
realistic data; without it a small built-in generator answers the same method names.

<a name="configuring-connections"></a>
## Configuring Connections

`DB` is the connection manager. Configure it once, before the first query, with the same shape
Laravel's `config/database.php` has: a default connection name and a dictionary of connections.

```python
from venomorm import DB

DB.configure({
    "default": "pgsql",
    "connections": {
        "pgsql": {
            "driver": "pgsql",
            "host": "127.0.0.1",
            "port": 5432,
            "database": "shop",
            "username": "shop",
            "password": "secret",
        },
    },
})
```

Nothing connects yet: a connection is opened by the first query that needs it. Calling
`DB.configure` again closes every open connection and replaces the whole configuration.

<a name="sqlite"></a>
### SQLite

| Key | Default | Meaning |
|---|---|---|
| `database` | `:memory:` | A file path, `:memory:`, or a `file:` URI. |
| `foreign_key_constraints` | `True` | Turns on `PRAGMA foreign_keys`. |
| `busy_timeout` | `5000` | Milliseconds to wait for a lock held by another connection. |
| `journal_mode` | unset | For example `wal`, which lets readers and a writer work at the same time. Recommended for web apps. |
| `synchronous` | unset | For example `normal`, usually paired with `wal`. |
| `prefix` | `""` | Prepended to every table name. |

```python
{"driver": "sqlite", "database": "storage/app.sqlite", "journal_mode": "wal", "synchronous": "normal"}
```

An in-memory database is one database for the whole process: every thread sees the same tables. A
file database gets one connection per thread.

<a name="mysql-and-mariadb"></a>
### MySQL and MariaDB

`driver` is `mysql` or `mariadb`. Keys: `host` (`127.0.0.1`), `port` (`3306`), `database`,
`username` (`root`), `password`, `charset` (`utf8mb4`), `unix_socket`, `prefix`, and `options`, a
dictionary passed straight to `pymysql.connect` (for TLS: `{"ssl": {"ca": "/path/ca.pem"}}`).

<a name="postgresql"></a>
### PostgreSQL

`driver` is `pgsql`. Keys: `host` (`127.0.0.1`), `port` (`5432`), `database`, `username`
(`postgres`), `password`, `sslmode` (for example `require`), `search_path`, `prefix`, and `options`,
passed straight to `psycopg.connect`.

<a name="several-connections"></a>
### Several Connections

List them all and choose per model or per query:

```python
DB.configure({
    "default": "app",
    "connections": {
        "app": {"driver": "pgsql", "database": "app", "username": "app", "password": "secret"},
        "analytics": {"driver": "mysql", "database": "events", "username": "reader", "password": "secret"},
    },
})

class PageView(Model):
    connection = "analytics"

DB.connection("analytics").table("page_views").count()
```

A connection can also be added later, for example by a plugin: `DB.addConnection("audit", {...})`.

<a name="read-from-the-environment"></a>
### Read From the Environment

VenomORM does not read environment variables itself. Build the dictionary from yours:

```python
import os

DB.configure({
    "default": "main",
    "connections": {"main": {
        "driver": os.environ.get("DB_CONNECTION", "sqlite"),
        "host": os.environ.get("DB_HOST", "127.0.0.1"),
        "port": int(os.environ.get("DB_PORT", "5432")),
        "database": os.environ.get("DB_DATABASE", "app.sqlite"),
        "username": os.environ.get("DB_USERNAME", ""),
        "password": os.environ.get("DB_PASSWORD", ""),
    }},
})
```

<a name="models-in-your-own-project"></a>
## Models in Your Own Project

Put models anywhere. A relationship may name its model as a string (`HasMany("Comment")`); the name
is resolved when the relationship is first used, so the module defining `Comment` must have been
imported by then. The simplest way is one `models` package that imports every model:

```python
# shop/models/__init__.py
from shop.models.user import User
from shop.models.order import Order
from shop.models.order_item import OrderItem
```

A dotted path also works and imports the module on demand: `HasMany("shop.models.order.Order")`.

<a name="migrations-and-the-venomorm-command"></a>
## Migrations and the venomorm Command

Installing `venom-orm` installs a `venomorm` command, the standalone counterpart of `venom migrate`
and friends. It needs your connection configuration, the same dictionary `DB.configure` takes, and
looks for it in this order:

1. `--config module:attribute` on the command line, for example `--config shop.settings:DATABASE`
   (a path to a `.py` file also works: `--config settings.py:DATABASE`);
2. the `VENOMORM_CONFIG` environment variable, in the same form;
3. `config = "module:attribute"` under `[tool.venomorm]` in the nearest `pyproject.toml`;
4. a `database.py` in the current directory or the project root, or a `config/database.py`,
   defining `config`.

The attribute can be the dictionary itself or a function that returns it. The smallest setup is one
file next to your code:

```python
# database.py
import os

config = {
    "default": "main",
    "connections": {"main": {"driver": "sqlite", "database": os.environ.get("DB_DATABASE", "app.sqlite")}},
}
```

Relative SQLite paths are relative to the project root, wherever the command runs from. A project
with a `pyproject.toml` can say where everything lives, every path relative to that file:

```toml
[tool.venomorm]
config = "shop.settings:DATABASE"   # module:attribute
migrations = "db/migrations"        # or a list of folders; default database/migrations
seeders = "db/seeders"              # default database/seeders
factories = "db/factories"          # default database/factories
schema = "db/schema"                # schema dumps; default database/schema
models = "shop.models"              # for make:model, model:show, model:prune, model:types
connection = "main"                 # the connection commands use when --database is not given
```

Without `models`, the command looks in `app/models`, `app/Models`, or a top-level `models` package.

The commands are those of the [migrations](/docs/{{version}}/migrations) and
[seeding](/docs/{{version}}/seeding) pages, without the `venom` prefix. The `make:` commands are
described in [Generators](#generators) below:

```shell
venomorm make:migration create_orders_table --create=orders
venomorm migrate
venomorm migrate --pretend          # print the SQL instead of running it
venomorm migrate:status --pending   # exits 1 while anything is pending, handy in CI
venomorm migrate:rollback --step=1
venomorm migrate:fresh --seed
venomorm db:seed --class=OrderSeeder
venomorm db:show --counts
venomorm db:table orders
venomorm make:model Order -m -f -s
venomorm model:show Order
venomorm model:prune
venomorm model:types
venomorm schema:dump --prune
```

`venomorm list` shows every command and `venomorm help migrate` one command's options. Commands that
destroy data (`migrate:fresh`, `db:wipe`, `migrate:reset`) ask for `--force` when `APP_ENV` or
`VENOMORM_ENV` is `production`.

Your application still calls `DB.configure(...)` itself; the command's configuration is for the
command. Point both at the same dictionary:

```python
from database import config
DB.configure(config)
```

You can also create tables without migrations, for example in a prototype or a test:

```python
from venomorm import Schema

with Schema.create("orders") as table:
    table.id()
    table.foreignId("user_id").constrained().cascadeOnDelete()
    table.decimal("total", 10, 2)
    table.timestamps()
```

<a name="generators"></a>
## Generators

The `venomorm` command writes your models, migrations, factories and seeders, so a Flask, FastAPI or
Django project gets the same files a Venom app gets from `venom make:*`. Every file goes where
[`[tool.venomorm]`](#migrations-and-the-venomorm-command) says, or into the default folders below.

| Command | Writes | Default location |
|---|---|---|
| `venomorm make:model Flight` | the model, and adds it to the package's `__init__.py` | `app/models/Flight.py` |
| `venomorm make:migration create_flights_table` | a migration | `database/migrations/<timestamp>_create_flights_table.py` |
| `venomorm make:factory FlightFactory` | a model factory | `database/factories/FlightFactory.py` |
| `venomorm make:seeder FlightSeeder` | a seeder | `database/seeders/FlightSeeder.py` |

None of them overwrites a file: if the model, factory or seeder exists, or a migration with the same
name does, the command says so and stops.

<a name="generating-models"></a>
### Generating Models

```shell
venomorm make:model Flight
```

The model lands in the `models` package from `[tool.venomorm]`, or in `app/models` (or `app/Models`,
or a top-level `models` package, whichever exists). It is exported from that package's `__init__.py`,
so `from app.models import Flight` works at once. The new model is ready to use and explains its
options in comments:

```python
from venomorm import HasFactory, Model


class Flight(HasFactory, Model):
    # The table name comes from the class (flights). Override it with: table = 'flights'

    # Mass assignment, as in Laravel: the columns a request may fill, the ones it may not, or
    # both. With neither, every column of the table but id and the timestamps can be filled.
    # fillable = ['title', 'body']
    # guarded = ['is_admin']

    # Casts written here win over the ones read from the column types.
    casts = {}

    # Relationships are methods, as in Laravel:
    #
    # def user(this):
    #     return this.belongsTo('User')
```

Options create the files that usually come with a model, in one go:

```shell
venomorm make:model Flight --migration   # or -m: also a create_flights_table migration
venomorm make:model Flight --factory     # or -f: also FlightFactory
venomorm make:model Flight --seeder      # or -s: also FlightSeeder
venomorm make:model Flight --all         # or -a: migration, factory and seeder
venomorm make:model Flight -mfs          # short options combine
```

`venom make:model` in a Venom app has more options (`--controller`, `--policy`, `--requests` and so
on), because those files belong to the web framework. The standalone command makes only what
belongs to the database.

<a name="generating-migrations"></a>
### Generating Migrations

```shell
venomorm make:migration create_flights_table
```

The name says what the migration does, in snake_case. A name like `create_flights_table` writes a
migration that creates the `flights` table:

```python
from venomorm import Migration, Schema


class CreateFlightsTable(Migration):
    def up(this):
        with Schema.create('flights') as table:
            table.id()
            table.timestamps()

    def down(this):
        Schema.dropIfExists('flights')
```

Name the table yourself when the migration name does not say it. `--create` writes a migration that
creates a table, and `--table` one that changes an existing table, with `Schema.table` in `up` and
`down`:

```shell
venomorm make:migration create_flight_logs --create=flight_logs
venomorm make:migration add_gate_to_flights_table --table=flights
```

```python
class AddGateToFlightsTable(Migration):
    def up(this):
        with Schema.table('flights') as table:
            pass

    def down(this):
        with Schema.table('flights') as table:
            pass
```

`--path` writes the migration to another folder, relative to the project root:

```shell
venomorm make:migration create_audits_table --path=db/audits
```

> [!NOTE]
> `venomorm migrate` only runs the folders it is told about. Add a folder used with `--path` to
> `migrations` under `[tool.venomorm]`, which accepts a list:
> `migrations = ["database/migrations", "db/audits"]`.

Everything you can write inside `up` and `down` is on the [migrations](/docs/{{version}}/migrations)
page: column types, modifiers, indexes and foreign keys.

<a name="generating-factories"></a>
### Generating Factories

```shell
venomorm make:factory FlightFactory
venomorm make:factory Pilot                    # the Factory suffix is added: PilotFactory
venomorm make:factory TicketFactory --model=Ticket
```

The factory builds the model its name points to (`FlightFactory` builds `Flight`); `--model` names
another one. It imports the model from your models package:

```python
from venomorm import Factory
from app.models import Flight


class FlightFactory(Factory):
    """Builds Flight records for seeders and tests: Flight.factory().count(5).create()."""

    model = Flight

    def definition(this) -> dict:
        # One value per column, usually fake data: add `from venomorm import fake`, then
        #     'title': fake().sentence(),
        return {}
```

Fill in `definition`, and `Flight.factory().count(5).create()` works, because `make:model` writes
models with `HasFactory`. Factories are described in full on the
[factories](/docs/{{version}}/venomorm-factories) page.

<a name="generating-seeders"></a>
### Generating Seeders

```shell
venomorm make:seeder FlightSeeder
venomorm make:seeder Gate                      # the Seeder suffix is added: GateSeeder
```

```python
from venomorm import Seeder


class FlightSeeder(Seeder):
    def run(this):
        """Run the database seeds."""
        pass
```

Run it with `venomorm db:seed --class=FlightSeeder`. Without `--class`, `venomorm db:seed` runs
`DatabaseSeeder`, which calls the others. A project outside Venom does not have one until you make
it with `venomorm make:seeder DatabaseSeeder`; the [seeding](/docs/{{version}}/seeding) page shows
what goes in it, with `call`, `callWith`, `callOnce` and muting model events.

<a name="a-whole-model-in-one-command"></a>
### A Whole Model in One Command

The usual way to start a table, from an empty project to seeded data:

```shell
venomorm make:model Flight -a         # model, migration, factory and seeder
# fill in the migration's columns, the factory's definition and the seeder's run
venomorm migrate
venomorm db:seed --class=FlightSeeder
venomorm model:show Flight            # check the columns, casts and relationships it found
venomorm model:types                  # optional: type stubs for your editor
```

<a name="threads-processes-and-connections"></a>
## Threads, Processes and Connections

These rules are what make VenomORM safe in any server:

- **One connection per thread.** Each thread that runs a query opens its own connection on the
  first query and keeps it. Threaded servers (Flask's development server, gunicorn with `--threads`,
  Django's `runserver`, FastAPI's thread pool) therefore never share a connection between two
  requests running at the same time. Transactions are per thread too: a transaction one request
  opens is invisible to the others.
- **Lost connections come back.** When the server closes an idle connection (MySQL's
  `wait_timeout`, a PostgreSQL restart, a failover), the next query outside a transaction reconnects
  and runs again once. Inside a transaction the error is raised, because the transaction is gone.
- **Closing is optional.** `DB.disconnect()` closes the calling thread's connection and keeps the
  configuration; the next query reopens it. Call it when a request ends if you would rather hold no
  idle connections, for example against a database with a low connection limit. `DB.purge()` closes
  every thread's connections.
- **After a fork, reconnect.** A connection must not be shared by two processes. If your server
  imports the app and then forks workers (gunicorn `--preload`, Celery's prefork pool), close
  connections in each child before its first query, as the examples below do.

<a name="plain-scripts"></a>
## Plain Scripts

```python
# report.py
from venomorm import DB, Model

DB.configure({"default": "main", "connections": {"main": {"driver": "sqlite", "database": "shop.sqlite"}}})

class Order(Model):
    pass

for order in Order.where("status", "paid").lazyById(500):
    print(order.id, order.total)
```

`lazyById` streams the table in chunks of 500 rows, so a script can walk millions of rows with flat
memory. See [chunking results](/docs/{{version}}/venomorm#chunking-results).

<a name="flask"></a>
## Flask

Configure VenomORM in the application factory, and return models as dictionaries:

```python
# shop/__init__.py
from flask import Flask, abort, request
from venomorm import DB, ModelNotFound, Paginator

def create_app(config=None):
    app = Flask(__name__)
    app.config.from_mapping(DATABASE={
        "default": "main",
        "connections": {"main": {"driver": "sqlite", "database": "shop.sqlite", "journal_mode": "wal"}},
    })
    app.config.update(config or {})
    DB.configure(app.config["DATABASE"])

    # Paginators read ?page= and build their links from the current request
    Paginator.currentPageResolver(lambda pageName: request.args.get(pageName, 1))
    Paginator.currentPathResolver(lambda: request.base_url)
    Paginator.queryStringResolver(lambda: request.args.to_dict())

    @app.errorhandler(ModelNotFound)
    def notFound(error):
        return {"message": "Not found."}, 404

    @app.teardown_appcontext
    def closeConnection(exception=None):
        DB.disconnect()   # optional: keep no idle connection per thread

    from shop.models import Order

    @app.get("/orders")
    def index():
        return Order.latest().paginate(20).toDict()

    @app.get("/orders/<int:orderId>")
    def show(orderId):
        return Order.with_("items").findOrFail(orderId).toDict()

    @app.post("/orders")
    def store():
        order = Order.create(request.get_json())
        return order.toDict(), 201

    return app
```

`findOrFail` raises `ModelNotFound`, which the error handler turns into a 404. Wrap writes that must
succeed or fail together in a transaction:

```python
with DB.transaction():
    order = Order.create({"user_id": userId, "total": total})
    order.items().createMany(items)
```

Flask-Migrate and Flask-SQLAlchemy are not needed. Use the `venomorm` command for migrations, or add
it to Flask's CLI:

```python
import subprocess, click

@app.cli.command("migrate")
def migrate():
    subprocess.run(["venomorm", "migrate"], check=True)
```

Under gunicorn with `--preload`, close the connections the parent opened in each worker:

```python
# gunicorn.conf.py
def post_fork(server, worker):
    from venomorm import DB
    DB.purge()
```

`DB.purge()` closes every connection and keeps the configuration, so the worker's first query opens
a fresh connection of its own.

<a name="fastapi"></a>
## FastAPI

```python
# main.py
from contextlib import asynccontextmanager

from fastapi import FastAPI, HTTPException, Request
from venomorm import DB, ModelNotFound

from shop.models import Order

@asynccontextmanager
async def lifespan(app: FastAPI):
    DB.configure({"default": "main", "connections": {"main": {
        "driver": "pgsql", "database": "shop", "username": "shop", "password": "secret"}}})
    yield
    DB.purge()

app = FastAPI(lifespan=lifespan)

@app.exception_handler(ModelNotFound)
def notFound(request: Request, error: ModelNotFound):
    from fastapi.responses import JSONResponse
    return JSONResponse({"detail": "Not found."}, status_code=404)

@app.get("/orders/{orderId}")
def show(orderId: int):
    return Order.with_("items").findOrFail(orderId).toDict()

@app.get("/orders")
def index(page: int = 1):
    return Order.latest().paginate(20, page=page).toDict()
```

<a name="sync-or-async-endpoints"></a>
### Sync or Async Endpoints

VenomORM is synchronous, like the database drivers it uses. In FastAPI, declare the endpoints that
query the database with `def`, not `async def`. FastAPI runs `def` endpoints in its thread pool, so
each request gets its own thread and therefore its own connection, and a slow query never blocks
the event loop.

Inside an `async def` endpoint, run the database work in the thread pool yourself:

```python
from starlette.concurrency import run_in_threadpool

@app.get("/orders/{orderId}/total")
async def total(orderId: int):
    order = await run_in_threadpool(lambda: Order.findOrFail(orderId))
    return {"total": order.total}
```

Do not query directly from `async def` code: every such request runs on the event loop's single
thread, so they would share one connection, and a transaction in one request would include the
queries of the others.

<a name="returning-models-from-fastapi"></a>
### Returning Models

Return `model.toDict()` (or a collection's or paginator's `toDict()`). It applies `hidden`,
`visible`, `appends` and casts, exactly as the model's JSON does in Venom, and loaded relationships
are included. To validate the shape with Pydantic, build the response model from the dictionary:

```python
from pydantic import BaseModel

class OrderOut(BaseModel):
    id: int
    total: float
    status: str

@app.get("/orders/{orderId}", response_model=OrderOut)
def show(orderId: int):
    return Order.findOrFail(orderId).toDict()
```

`venomorm.Collection` and `toDict()` results are plain Python values, so FastAPI's JSON encoder
needs no help with them; dates come out as ISO 8601 strings.

<a name="django"></a>
## Django

VenomORM can run beside Django's ORM, on the same database or another. Configure it when Django is
ready, in an app's `AppConfig`:

```python
# shop/apps.py
from django.apps import AppConfig

class ShopConfig(AppConfig):
    name = "shop"

    def ready(self):
        from django.conf import settings
        from venomorm import DB
        DB.configure(settings.VENOMORM)
```

```python
# settings.py
VENOMORM = {
    "default": "main",
    "connections": {"main": {"driver": "pgsql", "database": "shop", "username": "shop", "password": "secret"}},
}
```

Views use models as anywhere else:

```python
# shop/views.py
from django.http import Http404, JsonResponse
from venomorm import ModelNotFound

from shop.models_venom import Order

def show(request, orderId):
    try:
        order = Order.with_("items").findOrFail(orderId)
    except ModelNotFound:
        raise Http404
    return JsonResponse(order.toDict())

def index(request):
    page = int(request.GET.get("page", 1))
    return JsonResponse(Order.latest().paginate(20, page=page).toDict())
```

Keep VenomORM models out of the module Django scans for its own models (`shop/models.py`), so
Django's `makemigrations` does not see them: `shop/models_venom.py` above, or a `venom_models`
package.

To close each thread's connection after every request, connect to Django's signal:

```python
from django.core.signals import request_finished
from venomorm import DB

request_finished.connect(lambda sender, **kwargs: DB.disconnect())
```

<a name="sharing-djangos-database-settings"></a>
### Sharing Django's Database Settings

To reuse the connection details in `DATABASES` instead of repeating them:

```python
# settings.py
DRIVERS = {"django.db.backends.postgresql": "pgsql", "django.db.backends.mysql": "mysql",
           "django.db.backends.sqlite3": "sqlite"}

VENOMORM = {
    "default": "default",
    "connections": {
        alias: {
            "driver": DRIVERS[options["ENGINE"]],
            "database": str(options["NAME"]),
            "host": options.get("HOST") or "127.0.0.1",
            **({"port": int(options["PORT"])} if options.get("PORT") else {}),
            "username": options.get("USER", ""),
            "password": options.get("PASSWORD", ""),
        }
        for alias, options in DATABASES.items()
    },
}
```

<a name="next-to-the-django-orm"></a>
### Next to the Django ORM

Both ORMs can read and write the same tables; each opens its own connections, so a transaction in
one does not include the queries of the other. Pick one owner for each table's schema: either Django
migrations or `venomorm migrate`, not both. A VenomORM model over a table Django created only needs
the table name when Django's naming differs:

```python
class Order(Model):
    table = "shop_order"      # Django's app_label + model name
    timestamps = False         # unless the table has created_at and updated_at
```

<a name="other-asgi-apps"></a>
## Starlette, Litestar and Other ASGI Apps

The FastAPI rules apply to every ASGI framework: configure in the startup or lifespan hook, run
queries in sync handlers or through the framework's thread pool helper (`run_in_threadpool` in
Starlette, `sync_to_thread=True` handlers in Litestar), and close connections at shutdown with
`DB.purge()`.

<a name="background-workers"></a>
## Background Workers

Celery, RQ, Dramatiq and plain `multiprocessing` workers configure VenomORM when the worker process
starts, never in the parent before a fork:

```python
# Celery
from celery.signals import worker_process_init
from venomorm import DB

@worker_process_init.connect
def configureDatabase(**kwargs):
    DB.configure(DATABASE)
```

Long-running workers are where dropped connections show up first. VenomORM reconnects on its own
outside transactions, so nothing more is needed.

<a name="pagination-outside-venom"></a>
## Pagination Outside Venom

`paginate()`, `simplePaginate()` and `cursorPaginate()` work anywhere. Pass the page yourself:

```python
Order.latest().paginate(20, page=3)
Order.orderBy("id").cursorPaginate(20, cursor=request.args.get("cursor"))
```

Or, once at startup, tell the paginators how to read the current request, as the Flask example
does. The three resolvers are `Paginator.currentPageResolver(lambda pageName: ...)`,
`Paginator.currentPathResolver(lambda: ...)` and `Paginator.queryStringResolver(lambda: ...)`;
cursor pagination reads its cursor through `CursorPaginator.currentCursorResolver(lambda cursorName: ...)`.

<a name="dates-encryption-and-hashing"></a>
## Dates, Encryption and Hashing

Venom connects these to its own services. Standalone, they have working defaults, and each can be
replaced at startup:

```python
from cryptography.fernet import Fernet
from venomorm import useEncrypter, useHasher
from venomorm.casts import useDateClass, useNow

# encrypted, encrypted:array, encrypted:json ... casts
useEncrypter(Fernet(os.environ["APP_KEY"]))

# the hashed cast
import bcrypt

class BcryptHasher:
    def make(self, value):
        return bcrypt.hashpw(value.encode(), bcrypt.gensalt()).decode()

    def isHashed(self, value):
        return value.startswith("$2")

useHasher(BcryptHasher())

# Every datetime attribute as your own class, and where "now" comes from
import pendulum
useDateClass(pendulum.instance)
useNow(pendulum.now)
```

Without `useEncrypter`, an `encrypted` cast raises a clear error instead of storing plain text.
Without `useHasher`, the `hashed` cast uses `Pbkdf2Hasher`, a salted PBKDF2-SHA256 hash from the
standard library. Check a password against it with `Pbkdf2Hasher().check(plain, user.password)`.

<a name="logging-queries"></a>
## Logging Queries

```python
import logging
from venomorm import DB

log = logging.getLogger("sql")
DB.listen(lambda query: log.debug("%s %s (%.1f ms)", query.sql, query.bindings, query.time))
```

`query` is a `QueryExecuted` with `sql`, `bindings`, `time` in milliseconds, `connectionName` and
`connection`. `DB.enableQueryLog()` and `DB.getQueryLog()` keep them in memory instead, handy in
tests.

<a name="testing"></a>
## Testing

An in-memory SQLite database per test keeps tests fast and independent. With pytest:

```python
# conftest.py
import pytest
from venomorm import DB, Schema

@pytest.fixture(autouse=True)
def database():
    DB.configure({"default": "test", "connections": {"test": {"driver": "sqlite", "database": ":memory:"}}})
    with Schema.create("orders") as table:
        table.id()
        table.string("status")
        table.timestamps()
    yield
    DB.purge()
```

Or run your real migrations into it, then roll every test back:

```python
from venomorm.migrations import Migrator

@pytest.fixture(scope="session", autouse=True)
def schema():
    DB.configure(TEST_DATABASE)
    Migrator("database/migrations").run()   # the path(s) of your migrations

@pytest.fixture(autouse=True)
def rollback():
    DB.beginTransaction()
    yield
    DB.rollBack()
```

[Factories](/docs/{{version}}/venomorm-factories) work standalone too: `Order.factory().count(5).create()`.

<a name="what-venom-adds"></a>
## What Venom Adds

Inside a Venom app, the `venomorm` bridge wires the ORM into the framework, so the following need no
setup there. Outside Venom they are yours to choose:

| In Venom | Standalone |
|---|---|
| Connections from `config/database.py` and `.env` | `DB.configure(...)` |
| `venom migrate`, `venom make:model`, ... | `venomorm migrate`, `venomorm make:model`, ... |
| Dates are Carbon in the app timezone | `datetime`, or `useDateClass(...)` |
| Encrypted casts use `APP_KEY` through `Crypt` | `useEncrypter(...)` |
| The hashed cast uses the app's `Hash` | PBKDF2, or `useHasher(...)` |
| Paginators read the current request | Pass `page=`, or set the resolvers |
| Model events also reach the app's `Event` dispatcher | Model events and observers only |
| Route model binding, `ModelNotFound` as a 404 | Your framework's error handler |
| `venom model:types` type stubs | `venomorm model:types` |
