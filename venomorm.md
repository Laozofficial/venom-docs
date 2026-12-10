# VenomORM: Getting Started

- [Introduction](#introduction)
- [Generating Model Classes](#generating-model-classes)
- [VenomORM Model Conventions](#venomorm-model-conventions)
    - [Table Names](#table-names)
    - [Primary Keys](#primary-keys)
    - [String and UUID Keys](#string-and-uuid-keys)
    - [Timestamps](#timestamps)
    - [Database Connections](#database-connections)
    - [Default Attribute Values](#default-attribute-values)
- [Retrieving Models](#retrieving-models)
    - [Reading Attributes](#reading-attributes)
    - [Collections](#collections)
    - [Chunking Results](#chunking-results)
    - [Cursors](#cursors)
- [Retrieving Single Models / Aggregates](#retrieving-single-models)
    - [Not Found Exceptions](#not-found-exceptions)
    - [Retrieving or Creating Models](#retrieving-or-creating-models)
    - [Retrieving Aggregates](#retrieving-aggregates)
- [Inserting and Updating Models](#inserting-and-updating-models)
    - [Inserts](#inserts)
    - [Updates](#updates)
    - [Mass Assignment](#mass-assignment)
    - [Columns From the Migration](#columns-from-the-migration)
    - [Upserts](#upserts)
- [Deleting Models](#deleting-models)
    - [Soft Deleting](#soft-deleting)
    - [Querying Soft Deleted Models](#querying-soft-deleted-models)
- [Replicating Models](#replicating-models)
- [Query Scopes](#query-scopes)
    - [Local Scopes](#local-scopes)
    - [Dynamic Scopes](#dynamic-scopes)
- [Comparing Models](#comparing-models)
- [Route Model Binding](#route-model-binding)
- [Events](#events)
    - [Using Callables](#events-using-callables)
    - [Hook Methods](#hook-methods)
    - [Observers](#observers)
    - [Events on Venom's Dispatcher](#events-on-venoms-dispatcher)
    - [Muting Events](#muting-events)

<a name="introduction"></a>
## Introduction

Venom includes VenomORM, an object-relational mapper (ORM) that makes it enjoyable to work with your database. When you use VenomORM, each database table has a corresponding "model" that you use to work with that table. Beyond retrieving rows from the table, models let you insert, update and delete rows too.

VenomORM is Eloquent for Python: the same ideas, the same method names, written as Python. It is a package of its own, installed with every new Venom application and discovered when the application boots. It also works on its own, outside Venom.

> [!NOTE]
> Before getting started, be sure to configure a database connection in your application's `config/database.py` file. For more information, see the [database configuration documentation](/docs/{{version}}/database#configuration).

<a name="generating-model-classes"></a>
## Generating Model Classes

To get started, let's create a VenomORM model. Models typically live in the `app/Models` folder and extend the `venomorm.Model` class. Use the `make:model` command to generate a new model:

```shell
venom make:model Flight
```

The model is written to `app/Models/Flight.py` and exported from `app/Models/__init__.py`, so `from app.Models import Flight` works. If you would like to generate a [database migration](/docs/{{version}}/migrations) when you generate the model, use the `--migration` or `-m` option:

```shell
venom make:model Flight --migration
```

You may generate several other types of classes at the same time, such as factories, seeders, policies, controllers and form requests:

```shell
# Generate a model and a FlightFactory class...
venom make:model Flight --factory
venom make:model Flight -f

# Generate a model and a FlightSeeder class...
venom make:model Flight --seed
venom make:model Flight -s

# Generate a model and a FlightController class...
venom make:model Flight --controller
venom make:model Flight -c

# Generate a model, a FlightController API controller...
venom make:model Flight --api

# Generate a model and a resource controller...
venom make:model Flight --resource
venom make:model Flight -r

# Generate a model and a FlightPolicy class...
venom make:model Flight --policy
venom make:model Flight -p

# Generate a model and StoreFlightRequest and UpdateFlightRequest form requests...
venom make:model Flight --requests
venom make:model Flight -R

# Generate a model, migration, factory, seeder, policy, controller and form requests...
venom make:model Flight --all
venom make:model Flight -a

# Generate a model and a migration and a factory...
venom make:model Flight -mf
```

<a name="venomorm-model-conventions"></a>
## VenomORM Model Conventions

Here is a basic model. Class attributes describe the table and its columns, and [relationships](/docs/{{version}}/venomorm-relationships) are methods, as in Laravel:

```python
from venomorm import HasFactory, Model


class Flight(HasFactory, Model):
    fillable = ['name', 'airline', 'active']
    casts = {'active': 'boolean'}
```

`HasFactory` gives the model its [factory](/docs/{{version}}/venomorm-factories). Let's look at the conventions VenomORM follows, and how to change them.

> [!NOTE]
> Laravel's models are full of `protected $table`, `protected $fillable` and so on. A VenomORM model sets the same names as plain class attributes, and its methods take `this`.

<a name="table-names"></a>
### Table Names

You will notice that we did not tell VenomORM which table the `Flight` model uses. By convention, the table is the "snake case", plural name of the class, unless another name is given. So VenomORM assumes the `Flight` model stores rows in the `flights` table, and an `AirTrafficController` model in an `air_traffic_controllers` table. Common irregular plurals are known, so a `Person` model uses `people`.

If your table does not follow the convention, set the `table` attribute:

```python
class Flight(Model):
    table = 'my_flights'
```

`Flight.getTable()` returns the table a model uses.

<a name="primary-keys"></a>
### Primary Keys

VenomORM assumes each table has a primary key column named `id`. To use another column, set `primaryKey`:

```python
class Flight(Model):
    primaryKey = 'flight_id'
```

VenomORM also assumes the primary key is an incrementing integer, which it reads back from the database after an insert. If yours is not incrementing, set `incrementing` to `False`; you then give each model its key before you save it:

```python
class Flight(Model):
    incrementing = False
```

`model.getKey()` returns a model's key value and `Flight.getKeyName()` the key column.

> [!NOTE]
> VenomORM requires each model to have one column as its primary key. Composite primary keys are not supported on models, although your pivot tables may have them.

<a name="string-and-uuid-keys"></a>
### String and UUID Keys

If your key is a string, such as a UUID, set `incrementing` to `False` and `keyType` to `'string'`, then give each new model its key. A `creating` [hook method](#hook-methods) is a good place to do that:

```python
import uuid

from venomorm import Model


class Order(Model):
    incrementing = False
    keyType = 'string'
    fillable = ['total']

    def onCreating(this):
        if this.getKey() is None:
            this.id = str(uuid.uuid4())
```

The matching migration uses a `uuid` column as the primary key:

```python
with Schema.create('orders') as table:
    table.uuid('id')
    table.integer('total')
    table.timestamps()
    table.primary('id')
```

<a name="timestamps"></a>
### Timestamps

By default, VenomORM expects `created_at` and `updated_at` columns on your model's table. It sets them for you when models are created or updated. If you do not want these columns managed by VenomORM, set `timestamps` to `False`:

```python
class Flight(Model):
    timestamps = False
```

To change the format the timestamps are stored in, set `dateFormat`. It is a Python `strftime` format, `'%Y-%m-%d %H:%M:%S'` by default:

```python
class Flight(Model):
    dateFormat = '%Y-%m-%d %H:%M:%S'
```

If you need other names for the columns, set `CREATED_AT` and `UPDATED_AT`. Set one to `None` and that column is not managed at all:

```python
class Flight(Model):
    CREATED_AT = 'creation_date'
    UPDATED_AT = 'updated_date'


class LogEntry(Model):
    UPDATED_AT = None
```

`touch` sets `updated_at` to the current time and saves the model:

```python
flight.touch()
```

Inside a Venom application, timestamps come from `Carbon.now()` in your application's timezone, so `Carbon.setTestNow()` freezes them in tests too. When you read a timestamp back, it is a `Carbon` instance: `flight.created_at.diffForHumans()` works.

<a name="database-connections"></a>
### Database Connections

By default, every model uses the default connection of your application. To use another connection for one model, set `connection` to the name of a connection in `config/database.py`:

```python
class Flight(Model):
    connection = 'sqlite'
```

To run a single query on another connection, start it with `on`:

```python
flights = Flight.on('reporting').where('active', 1).get()
```

<a name="default-attribute-values"></a>
### Default Attribute Values

A new model starts with no attributes. To give some of them default values, set `attributesDefault`. It is the same as Laravel's `$attributes` property:

```python
class Flight(Model):
    attributesDefault = {
        'options': '[]',
        'delayed': False,
    }
```

The defaults are the raw values, as they are stored in the database.

#### Configuring Pagination

`perPage` sets how many models a page holds when you call [`paginate`](/docs/{{version}}/pagination) with no page size. It is 15 by default:

```python
class Flight(Model):
    perPage = 25
```

<a name="retrieving-models"></a>
## Retrieving Models

Once you have a model and [its table](/docs/{{version}}/migrations), you are ready to retrieve data. Think of each model as a powerful [query builder](/docs/{{version}}/queries) that lets you query its table fluently. The model's `all` method retrieves every row:

```python
from app.Models import Flight

for flight in Flight.all():
    print(flight.name)
```

#### Building Queries

`all` returns every result. Since each model is also a query builder, you may add constraints and then call `get`:

```python
flights = Flight.where('active', 1) \
    .orderBy('name') \
    .take(10) \
    .get()
```

> [!NOTE]
> Every [query builder method](/docs/{{version}}/queries) is available on a model: call it on the class, as in `Flight.where(...)`, and the query starts there. `Flight.query()` starts an empty query when you would rather spell it out.

#### Refreshing Models

If you already have a model retrieved from the database, `fresh` retrieves it again. The existing model is not affected:

```python
flight = Flight.where('number', 'FR 900').first()

freshFlight = flight.fresh()
```

`refresh` re-reads the model in place, replacing its attributes with fresh ones from the database. Its loaded relationships are forgotten too:

```python
flight = Flight.where('number', 'FR 900').first()

flight.number = 'FR 456'

flight.refresh()

flight.number   # "FR 900"
```

<a name="reading-attributes"></a>
### Reading Attributes

A model's columns are attributes: `flight.name`, `flight.active`. They are read through the model's [casts and accessors](/docs/{{version}}/venomorm-mutators). A model also reads like a `dict`, so `flight['name']` works, and `'name' in flight` tells you whether the attribute is set.

> [!NOTE]
> Reading an attribute that is not set raises `AttributeError`, where Laravel would give you `null`. Use `flight.getAttribute('name')`, which returns `None` for a missing attribute, when an attribute may be absent. `getRawAttribute('name')` returns the stored value without any cast.

> [!NOTE]
> Your editor cannot see a model's columns, since they live in the table. Run `venom model:types` to give it [model types](/docs/{{version}}/venomorm-types): completions for every column and relationship, and a warning for a name the model does not have.

<a name="collections"></a>
### Collections

Methods like `all` and `get` retrieve several rows, and they return a `venomorm.Collection` of models. A collection is a Python `list` with Laravel's collection methods on top:

```python
flights = Flight.where('destination', 'Paris').get()

flights = flights.reject(lambda flight: flight.cancelled)
```

Since collections are lists, you can loop over them, index them and take their `len`:

```python
for flight in flights:
    print(flight.name)
```

See the [collections documentation](/docs/{{version}}/venomorm-collections) for every method.

<a name="chunking-results"></a>
### Chunking Results

Loading tens of thousands of models with `all` or `get` can run out of memory. `chunk` retrieves a few models at a time and hands each chunk to a callback, which also receives the page number:

```python
def handle(flights, page):
    for flight in flights:
        ...

Flight.orderBy('id').chunk(200, handle)
```

Return `False` from the callback to stop. `each` hands the callback one model at a time, with its position, and loads them in chunks of 1000 unless you pass a size:

```python
Flight.where('active', 1).orderBy('id').each(lambda flight, index: flight.touch(), 500)
```

> [!WARNING]
> Chunking pages through the table with `limit` and `offset`. Order the query by its key, and avoid changing the column you filter on inside the callback, or rows can be skipped.

<a name="cursors"></a>
### Cursors

`cursor` lets you iterate over the models of a query with a `for` loop:

```python
for flight in Flight.where('destination', 'Zurich').cursor():
    ...
```

> [!NOTE]
> Unlike Laravel's, VenomORM's `cursor` runs the query once and yields the models from memory, so it saves no memory over `get`. For very large tables, use [`chunk`](#chunking-results).

<a name="retrieving-single-models"></a>
## Retrieving Single Models / Aggregates

In addition to retrieving every model matching a query, you may retrieve single models with `find`, `first` or `firstWhere`. They return a single model instance instead of a collection:

```python
from app.Models import Flight

# Retrieve a model by its primary key...
flight = Flight.find(1)

# Retrieve the first model matching the query constraints...
flight = Flight.where('active', 1).first()

# Alternative to retrieving the first model matching the query constraints...
flight = Flight.firstWhere('active', 1)
```

Each returns `None` when nothing matched. `find` also takes a list of keys and then returns a collection; `findMany` does the same:

```python
flights = Flight.find([1, 2, 3])

flights = Flight.findMany([1, 2, 3])
```

Sometimes you want to do something else when no model is found. `findOr` and `firstOr` return the model, or the result of the callable you pass when there is none. A value that is not callable is returned as is:

```python
flight = Flight.findOr(1, lambda: None)

flight = Flight.where('legs', '>', 3).firstOr(lambda: Flight.find(1))
```

<a name="not-found-exceptions"></a>
### Not Found Exceptions

Sometimes you would like to raise an exception if a model is not found. This is particularly useful in routes and controllers. `findOrFail` and `firstOrFail` retrieve the model, and raise `venomorm.ModelNotFound` when there is none:

```python
flight = Flight.findOrFail(1)

flight = Flight.where('legs', '>', 3).firstOrFail()
```

If the exception is not caught, Venom answers it with a 404 response, as HTML or JSON depending on the request:

```python
from venom import Route
from app.Models import Flight

Route.get('/api/flights/{id}', lambda id: Flight.findOrFail(int(id)))
```

`findOrFail` with a list of keys raises when any of them is missing, and the exception's `ids` names the missing ones.

<a name="retrieving-or-creating-models"></a>
### Retrieving or Creating Models

`firstOrCreate` looks for a row matching the given attributes. If it finds none, it inserts one, with the attributes of the first argument merged with the optional second argument:

`firstOrNew`, like `firstOrCreate`, looks for a matching model. If there is none, it returns a new, unsaved model instance; call `save` on it to store it:

```python
from app.Models import Flight

# Retrieve flight by name or create it if it doesn't exist...
flight = Flight.firstOrCreate({'name': 'London to Paris'})

# Retrieve flight by name or create it with the name, delayed, and arrival_time attributes...
flight = Flight.firstOrCreate(
    {'name': 'London to Paris'},
    {'delayed': 1, 'arrival_time': '11:30'},
)

# Retrieve flight by name or instantiate a new Flight instance...
flight = Flight.firstOrNew({'name': 'London to Paris'})

# Retrieve flight by name or instantiate with the name, delayed, and arrival_time attributes...
flight = Flight.firstOrNew(
    {'name': 'Tokyo to Sydney'},
    {'delayed': 1, 'arrival_time': '11:30'},
)
```

<a name="retrieving-aggregates"></a>
### Retrieving Aggregates

You may also use the `count`, `sum`, `max`, `min` and `avg` methods of the [query builder](/docs/{{version}}/queries#aggregates). They return a scalar value instead of a model:

```python
count = Flight.where('active', 1).count()

maximum = Flight.where('active', 1).max('price')
```

`exists` and `doesntExist`, `value` and `pluck` work too, and all of them leave soft deleted models out, as the rest of a model query does.

<a name="inserting-and-updating-models"></a>
## Inserting and Updating Models

<a name="inserts"></a>
### Inserts

To insert a new row, create a model instance, set its attributes, then call `save`:

```python
from venom import Controller, redirect
from app.Models import Flight


class FlightController(Controller):
    def store(this, request):
        """Store a new flight in the database."""
        # Validate the request...

        flight = Flight()
        flight.name = request.input('name')
        flight.save()

        return redirect('/flights')
```

When `save` runs, the row is inserted, and the `created_at` and `updated_at` timestamps are set for you. The new key is read back onto the model:

```python
flight.id   # 1
```

You may also use `create` to save a new model in a single line. It returns the inserted model:

```python
flight = Flight.create({
    'name': 'London to Paris',
})
```

`create` follows the [mass assignment](#mass-assignment) rules. A model that sets neither `fillable` nor `guarded` takes them [from its table](#columns-from-the-migration): every column the migration created may be filled, except the primary key and the timestamps, and keys that are not columns are left out.

After a model is inserted, `flight.exists` is `True` and `flight.wasRecentlyCreated` is `True`. A route that returns a model it has just created answers with status 201.

`make` builds a model from attributes without saving it, and `forceCreate` creates one while ignoring the mass assignment rules:

```python
flight = Flight.make({'name': 'Draft route'})

flight = Flight.forceCreate({'name': 'Charter', 'is_admin_only': True})
```

<a name="updates"></a>
### Updates

`save` also updates models that already exist in the database. To update a model, retrieve it, set the attributes you wish to change, and call `save`. The `updated_at` timestamp is updated for you:

```python
from app.Models import Flight

flight = Flight.find(1)

flight.name = 'Paris to London'

flight.save()
```

Only the attributes that changed are written. If nothing changed, `save` runs no query.

`update` fills the model with an attribute `dict` and saves it in one call. It follows the [mass assignment](#mass-assignment) rules, and it returns `False` for a model that has not been saved yet:

```python
flight.update({'name': 'Paris to London', 'delayed': 0})
```

#### Mass Updates

Updates can also run against every model matching a query. In this example, every active flight to San Diego is marked as delayed:

```python
Flight.where('active', 1) \
    .where('destination', 'San Diego') \
    .update({'delayed': 1})
```

`update` returns the number of rows affected. It sets `updated_at` for you and applies the model's casts to the values.

> [!WARNING]
> A mass update writes straight to the database. The models are never retrieved, so their `saving`, `saved`, `updating` and `updated` events do not fire.

#### Updating or Creating

`updateOrCreate` updates the model matching its first argument with the values of the second, or creates one with both when nothing matches:

```python
flight = Flight.updateOrCreate(
    {'departure': 'Oakland', 'destination': 'San Diego'},
    {'price': 99, 'discounted': 1},
)
```

#### Incrementing and Decrementing

`increment` and `decrement` change a numeric column in a single query, and update the model's attribute to match:

```python
post.increment('views')

post.increment('views', 5)

account.decrement('balance', 100, {'last_debit_reason': 'subscription'})
```

#### Examining Attribute Changes

VenomORM keeps track of how a model's attributes change from the moment you retrieve it.

`isDirty` tells you whether any attribute changed since the model was retrieved, or since it was last saved. Pass attribute names to ask about them only. `isClean` is the opposite:

```python
from app.Models import User

user = User.create({
    'first_name': 'Taylor',
    'last_name': 'Otwell',
    'title': 'Developer',
})

user.title = 'Painter'

user.isDirty()                         # True
user.isDirty('title')                  # True
user.isDirty('first_name')             # False
user.isDirty('first_name', 'title')    # True

user.isClean()                         # False
user.isClean('title')                  # False
user.isClean('first_name')             # True

user.save()

user.isDirty()                         # False
user.isClean()                         # True
```

`wasChanged` tells you whether attributes changed when the model was last saved:

```python
user = User.create({
    'first_name': 'Taylor',
    'last_name': 'Otwell',
    'title': 'Developer',
})

user.title = 'Painter'

user.save()

user.wasChanged()                   # True
user.wasChanged('title')            # True
user.wasChanged('first_name')       # False
```

`getOriginal` returns the attributes as they were when the model was retrieved or last saved, whatever has changed since. Pass a name for one attribute:

```python
user = User.find(1)

user.name    # John
user.email   # john@example.com

user.name = 'Jack'
user.name    # Jack

user.getOriginal('name')   # John
user.getOriginal()         # A dict of original attributes...
```

`getDirty` returns the attributes that changed and have not been saved yet, and `getChanges` the ones that changed when the model was last saved:

```python
user.getDirty()     # {'name': 'Jack'}

user.save()

user.getChanges()   # {'name': 'Jack', 'updated_at': '2026-12-09 14:30:00'}
```

<a name="mass-assignment"></a>
### Mass Assignment

`create` and `update` save several attributes from one `dict`. That is called mass assignment, and every model is protected against it.

A mass assignment vulnerability happens when a user sends an unexpected field in a request, and that field changes a column you never meant them to change. For example, a malicious user might send an `is_admin` field through a request, which your code then passes to `create`, granting themselves administrator rights.

A model that declares nothing is protected by its table: only the table's columns may be filled, as described [below](#columns-from-the-migration). To choose yourself, define which attributes may be mass assigned with the `fillable` attribute. Let's make the `name` attribute of our `Flight` model mass assignable:

```python
class Flight(Model):
    fillable = ['name']
```

Once you have specified which attributes are mass assignable, you may use `create` to insert a new row:

```python
flight = Flight.create({'name': 'London to Paris'})
```

If you already have a model instance, `fill` sets attributes from a `dict` under the same rules:

```python
flight.fill({'name': 'Amsterdam to Frankfurt'})
```

With a `fillable` list, keys that are not in it are quietly left out, as in Laravel:

```python
user = User.create({'name': 'Ada', 'email': 'ada@example.com', 'is_admin': True})

'is_admin' in user   # False
```

#### Allowing Mass Assignment

The opposite of `fillable` is `guarded`: the attributes that may not be mass assigned, while every other attribute may be. To make every attribute mass assignable, set `guarded` to an empty list:

```python
class Flight(Model):
    guarded = []
```

With a `guarded` list, a guarded key is quietly left out, as in Laravel.

#### Using fillable and guarded Together

A model may set both, as a Laravel model may set `$fillable` and `$guarded`. `fillable` decides: a key in it may be filled, and any other key is left out. `guarded` then documents the columns that must never be filled, and takes over if `fillable` is ever emptied:

```python
class Post(Model):
    fillable = ['title', 'body']
    guarded = ['id', 'is_admin']


post = Post({'title': 'Hello', 'is_admin': True, 'views': 3})
post.attributes   # {'title': 'Hello'}
```

#### Turning the Guard Off for a Moment

`Model.unguard()` lets every key through on every model, until `Model.reguard()`. `Model.unguarded` does the same for one callable only, which suits seeders:

```python
from venomorm import Model

Model.unguarded(lambda: User.create({'name': 'Root', 'is_admin': True}))
```

#### Mass Assignment Exceptions

A model with neither `fillable` nor `guarded` whose table does not exist yet (the migration has not run) is totally guarded. Mass assigning any attribute to it raises `venomorm.MassAssignmentException`, whose message tells you to add the attribute to `fillable`:

```python
class Locked(Model):
    pass

Locked({'name': 'nope'})   # MassAssignmentException, while the "lockeds" table does not exist
```

Once the table exists, the same model [takes its columns from it](#columns-from-the-migration).

To be told about every key that is left out, instead of having it dropped in silence, call `Model.preventSilentlyDiscardingAttributes()` once, for example in a service provider while you develop. From then on, a key that is not fillable raises `MassAssignmentException`, as Laravel's method of the same name does.

`forceFill` sets attributes without any of these checks. Use it only with data you trust:

```python
flight.forceFill({'name': 'Charter', 'is_admin_only': True}).save()
```

`flight.isFillable('name')` tells you whether an attribute may be mass assigned.

<a name="columns-from-the-migration"></a>
### Columns From the Migration

You already listed your columns once, in the migration. A model that sets neither `fillable` nor `guarded` (on itself or on a parent class) reads them from its table instead of making you list them again. Take this migration:

```python
with Schema.create('posts') as table:
    table.id()
    table.string('title')
    table.text('body')
    table.boolean('published').default(False)
    table.timestamps()
```

The model needs no body at all, and a form's input may be passed straight to `create`:

```python
from venomorm import Model


class Post(Model):
    pass


Post.create(request.all())
```

The rules are those of a `fillable` list made from the table:

- Every column may be mass assigned except the primary key, `created_at`, `updated_at` and `deleted_at`.
- Keys that are not columns, such as `_token`, `_method` or a typo, are left out silently, the way Laravel leaves out keys that are not in `$fillable`. No exception is raised.
- `Post.columns()` lists the table's columns: `['id', 'title', 'body', 'published', 'created_at', 'updated_at']`.

Such a model also gets [casts](/docs/{{version}}/venomorm-mutators#attribute-casting) from its column types, so values come back as the right Python type:

| Column type | Reads as |
|---|---|
| `boolean` (and `tinyint(1)` on SQLite and MySQL) | `True` or `False` |
| `date` | a date |
| `datetime`, `timestamp` | a datetime |
| `json`, `jsonb` | a `dict` or a `list` |

Casts you write on the model win over the inferred ones. A column the instance has not loaded, for example one left out of a `select`, reads as `None` instead of raising an error.

The columns are read from the database once and remembered. Every `Schema.create`, `Schema.table` and `Schema.drop` forgets them, so a column a migration adds is seen at once, without a restart.

A model that declares `fillable` or `guarded` keeps exactly the rules described above, with no casts inferred from the table. If the table does not exist yet, a model that declares nothing is [totally guarded](#mass-assignment), as before.

> [!NOTE]
> Laravel models must list `$fillable` or `$guarded` before `create` accepts any input. VenomORM reads the migration instead, which is why `venom make:model` writes `casts = {}` with `fillable` and `guarded` commented out. Uncomment them when you want to narrow what a form may set.

<a name="upserts"></a>
### Upserts

`upsert` updates rows that exist and creates the ones that do not, in a single query. The first argument is the rows, the second lists the columns that identify a row uniquely, and the third the columns to update when the row exists:

```python
Flight.upsert(
    [
        {'departure': 'Oakland', 'destination': 'San Diego', 'price': 99},
        {'departure': 'Chicago', 'destination': 'New York', 'price': 150},
    ],
    ['departure', 'destination'],
    ['price'],
)
```

> [!WARNING]
> A model's `upsert` runs the [query builder's](/docs/{{version}}/queries#upserts) directly: unlike Laravel's, it does not fill `created_at` and `updated_at` for you, and it fires no model events. Include the timestamps in the rows when your table needs them. On SQLite and PostgreSQL, the columns of the second argument need a primary or unique index.

<a name="deleting-models"></a>
## Deleting Models

To delete a model, call `delete` on the instance:

```python
from app.Models import Flight

flight = Flight.find(1)

flight.delete()
```

`delete` returns `True` once the model is deleted, `False` when a `deleting` listener cancelled it, and `None` for a model that was never saved.

#### Deleting an Existing Model by Its Primary Key

If you know the key of the model, you can delete it without retrieving it first with `destroy`. It takes a single key or a list of keys, and returns how many models it deleted:

```python
Flight.destroy(1)

Flight.destroy([1, 2, 3])
```

`destroy` loads each model and calls its `delete`, so the `deleting` and `deleted` events fire for every one, and soft deleting models are soft deleted.

#### Deleting Models Using Queries

You can also delete every model matching a query. This example deletes every flight marked inactive:

```python
deleted = Flight.where('active', 0).delete()
```

> [!WARNING]
> A mass delete never retrieves the models, so their `deleting` and `deleted` events do not fire.

To delete every row and reset the table's auto-incrementing id, use `truncate`:

```python
Flight.truncate()
```

<a name="soft-deleting"></a>
### Soft Deleting

Besides actually removing rows from your database, VenomORM can "soft delete" models. A soft deleted model is not removed. Instead, a `deleted_at` column is set to the moment it was deleted, and queries leave the model out from then on. To turn soft deletes on, mix `SoftDeletes` into your model:

```python
from venomorm import Model, SoftDeletes


class Flight(Model, SoftDeletes):
    pass
```

> [!NOTE]
> Laravel adds soft deletes with `use SoftDeletes;` inside the class. In Python it is a mixin in the class's bases.

The table needs the `deleted_at` column. The schema builder has a method for it:

```python
with Schema.table('flights') as table:
    table.softDeletes()

with Schema.table('flights') as table:
    table.dropSoftDeletes()
```

Now `delete` sets `deleted_at` (and `updated_at`) instead of removing the row. A mass delete through a query sets `deleted_at` on every matching row. To use another column, set `DELETED_AT` on the model.

To find out whether a model is soft deleted, use `trashed`:

```python
if flight.trashed():
    ...
```

#### Restoring Soft Deleted Models

`restore` brings a soft deleted model back, by clearing its `deleted_at`:

```python
flight.restore()
```

You may also restore every model matching a query. Trashed models are included in that query on their own:

```python
Flight.withTrashed().where('airline_id', 1).restore()

Flight.onlyTrashed().restore()
```

#### Permanently Deleting Models

Sometimes you need to remove a model for real. `forceDelete` removes a soft deleting model from the table:

```python
flight.forceDelete()

Flight.onlyTrashed().where('deleted_at', '<', cutoff).forceDelete()
```

<a name="querying-soft-deleted-models"></a>
### Querying Soft Deleted Models

#### Including Soft Deleted Models

Soft deleted models are left out of query results. To include them, call `withTrashed`:

```python
flights = Flight.withTrashed().where('account_id', 1).get()
```

#### Retrieving Only Soft Deleted Models

`onlyTrashed` retrieves only the soft deleted models:

```python
flights = Flight.onlyTrashed().where('airline_id', 1).get()
```

`withoutTrashed` undoes a `withTrashed` on the same query.

> [!NOTE]
> Soft deletes are VenomORM's one global scope: a constraint every query of the model gets on its own. `withoutGlobalScope('softDeletes')` is the long name of `withTrashed`. VenomORM has no API for global scopes of your own; use a [local scope](#local-scopes) instead.

<a name="replicating-models"></a>
## Replicating Models

`replicate` creates an unsaved copy of a model. It is useful when models share many of the same attributes. The key, the timestamps and `deleted_at` are left out of the copy:

```python
from app.Models import Address

shipping = Address.create({
    'type': 'shipping',
    'line_1': '123 Example Street',
    'city': 'Victorville',
    'state': 'CA',
    'postcode': '90001',
})

billing = shipping.replicate().fill({
    'type': 'billing',
})

billing.save()
```

To leave more attributes out, pass their names:

```python
flight = Flight.create({
    'destination': 'LAX',
    'origin': 'LHR',
    'last_flown': '2020-03-04 11:00:00',
    'last_pilot_id': 747,
})

flight = flight.replicate(['last_flown', 'last_pilot_id'])
```

<a name="query-scopes"></a>
## Query Scopes

<a name="local-scopes"></a>
### Local Scopes

Local scopes define sets of query constraints you reuse across your application. For example, you may often need the users considered "popular". VenomORM gives you two ways to write one.

The short way is a `Scope` declaration. The callable receives the query and returns it:

```python
from venomorm import Model, Scope


class User(Model):
    popular = Scope(lambda query: query.where('votes', '>', 100))
    active = Scope(lambda query: query.where('active', 1))
```

The long way, for scopes that need more than one line, is a method named with the `scope` prefix, as in Laravel. It receives the class and the query:

```python
class User(Model):
    def scopePopular(cls, query):
        """Scope a query to only include popular users."""
        return query.where('votes', '>', 100)

    def scopeActive(cls, query):
        return query.where('active', 1)
```

#### Utilizing a Local Scope

Once the scope is defined, call it by its name, without the `scope` prefix. Scopes chain with each other and with any other query method:

```python
from app.Models import User

users = User.popular().active().orderBy('created_at').get()
```

Scopes work on relationship queries too:

```python
posts = user.posts().published().get()
```

Combining scopes with `or` needs a [logical group](/docs/{{version}}/queries#logical-grouping), because a scope adds plain `where` clauses:

```python
users = User.where(lambda query: query.where('votes', '>', 100).orWhere('active', 1)).get()
```

<a name="dynamic-scopes"></a>
### Dynamic Scopes

Sometimes a scope needs parameters. Add them after the query, and pass them when you call the scope:

```python
class User(Model):
    ofType = Scope(lambda query, type: query.where('type', type))

    def scopeByAuthor(cls, query, author):
        return query.where('user_id', author.id)
```

```python
users = User.ofType('admin').get()

posts = Post.byAuthor(ada).count()
```

<a name="comparing-models"></a>
## Comparing Models

Sometimes you need to know whether two models are the "same" model. `is_` and `isNot` check that two models have the same key and are of the same class:

```python
if post.is_(anotherPost):
    ...

if post.isNot(anotherPost):
    ...
```

> [!NOTE]
> Laravel's method is `is()`. `is` is a Python keyword, so VenomORM spells it `is_`.

`==` compares models the same way, so `post == anotherPost` works, and models can be put in a `set` or used as `dict` keys.

<a name="route-model-binding"></a>
## Route Model Binding

A controller method whose parameter is type hinted with a model receives the model whose key matches the route parameter of the same name. When no model matches, Venom answers with a 404:

```python
from venom import Controller, view
from app.Models import Post


class PostController(Controller):
    def show(this, post: Post):
        return view('posts.show', {'post': post})
```

To look models up by another column, set `getRouteKeyName` on the model:

```python
class Post(Model):
    @classmethod
    def getRouteKeyName(cls):
        return 'slug'
```

Binding calls the model's `resolveRouteBinding(value, field=None)` class method, which you may also override to change how the model is found.

<a name="events"></a>
## Events

VenomORM models fire several events, so you can hook into these moments of a model's life: `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `restoring`, `restored`, `forceDeleting` and `forceDeleted`.

The `retrieved` event fires when a model is read from the database. When a new model is saved for the first time, `saving`, `creating`, `created` and `saved` fire, in that order. When an existing model is saved, `saving`, `updating`, `updated` and `saved` fire. `deleting` and `deleted` fire around a delete, `restoring` and `restored` around a [restore](#soft-deleting), and `forceDeleting` and `forceDeleted` around a `forceDelete`.

The events whose names end in `-ing` fire before the change is written. Returning `False` from a `saving`, `creating`, `updating`, `deleting` or `restoring` listener cancels the operation, and `save` or `delete` then returns `False`.

<a name="events-using-callables"></a>
### Using Callables

You may register a callable for an event by calling the class method named after it. A good place to register them is the `boot` method of your `AppServiceProvider`:

```python
from venom import ServiceProvider, public
from app.Models import User


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        User.created(lambda user: print(f'Welcome, {user.name}'))

        User.deleting(lambda user: not user.isAdmin())
```

Each callable receives the model.

<a name="hook-methods"></a>
### Hook Methods

A model may also handle its own events, with a method named `on` followed by the event name. Returning `False` from a hook cancels the operation, as from a listener:

```python
from venom import Str
from venomorm import Model


class Post(Model):
    fillable = ['title', 'body']

    def onCreating(this):
        this.slug = Str.slug(this.title)

    def onDeleting(this):
        if this.getAttribute('locked'):
            return False
```

<a name="observers"></a>
### Observers

#### Defining Observers

If you listen for many events on one model, group the listeners into an observer class. Its methods are named after the events they handle, and each receives the model:

```python
class UserObserver:
    def created(this, user):
        """Handle the User "created" event."""
        ...

    def updated(this, user):
        """Handle the User "updated" event."""
        ...

    def deleted(this, user):
        """Handle the User "deleted" event."""
        ...

    def restored(this, user):
        """Handle the User "restored" event."""
        ...

    def forceDeleted(this, user):
        """Handle the User "forceDeleted" event."""
        ...
```

To register an observer, call `observe` on the model, with the class or an instance. Do it in the `boot` method of your `AppServiceProvider`:

```python
from app.Models import User
from app.Observers.UserObserver import UserObserver


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        User.observe(UserObserver)
```

<a name="events-on-venoms-dispatcher"></a>
### Events on Venom's Dispatcher

Inside a Venom application, every model event also reaches Venom's `Event` dispatcher, under a name made of the event and the model's module and class: `eloquent.<event>: <module>.<Class>`. A `Post` class in `app/Models/Post.py` fires `eloquent.created: app.Models.Post.Post`. You may listen for it like any other event, or use a wildcard:

```python
from venom import Event

Event.listen('eloquent.created: app.Models.Post.Post', lambda post: notifySubscribers(post))

Event.listen('eloquent.deleted: *', lambda name, model: print(name))
```

You may also map a model's events to event classes of your own with `dispatchesEvents`. The class is created with the model and dispatched:

```python
from venomorm import Model
from app.Events.UserDeleted import UserDeleted
from app.Events.UserSaved import UserSaved


class User(Model):
    dispatchesEvents = {
        'saved': UserSaved,
        'deleted': UserDeleted,
    }
```

A listener on Venom's dispatcher that returns `False` for a `-ing` event cancels the operation too.

<a name="muting-events"></a>
### Muting Events

`saveQuietly` saves a model without firing any of its events:

```python
user = User.findOrFail(1)

user.name = 'Victoria Faith'

user.saveQuietly()
```

[Factories](/docs/{{version}}/venomorm-factories) have `createQuietly` and `createOneQuietly` for the same purpose.
