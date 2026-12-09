# VenomORM: Mutators / Casts

- [Introduction](#introduction)
- [Accessors and Mutators](#accessors-and-mutators)
    - [Defining an Accessor](#defining-an-accessor)
    - [Defining a Mutator](#defining-a-mutator)
    - [Computed Attributes](#computed-attributes)
- [Attribute Casting](#attribute-casting)
    - [Casts From the Migration](#casts-from-the-migration)
    - [Available Cast Types](#available-cast-types)
    - [Array and JSON Casting](#array-and-json-casting)
    - [Date Casting](#date-casting)
    - [Decimal Casting](#decimal-casting)
    - [Boolean Casting](#boolean-casting)
    - [Query Time Casting](#query-time-casting)
- [Choosing the Date Class](#choosing-the-date-class)

<a name="introduction"></a>
## Introduction

Accessors, mutators and attribute casting let you transform attribute values when you read them from a model or set them on one. For example, you may want to store a list of settings as JSON in a single column and read it back as a Python `list`, or tidy up a name every time it is set.

<a name="accessors-and-mutators"></a>
## Accessors and Mutators

<a name="defining-an-accessor"></a>
### Defining an Accessor

An accessor transforms an attribute's value when it is read. Declare one with `venomorm.Attribute`, as a class attribute named after the column in camel case. The `get` callable receives the stored value, after any [cast](#attribute-casting), and the `dict` of all the model's raw attributes:

```python
from venomorm import Attribute, Model


class User(Model):
    firstName = Attribute(get=lambda value, attributes: value.capitalize())
```

The declaration's column is the snake case form of its name, so `firstName` reads and writes the `first_name` column. Read the accessor by its declared name:

```python
from app.Models import User

user = User.find(1)

user.firstName        # 'Taylor', through the accessor
```

> [!WARNING]
> An accessor runs only when you use the name it is declared with. `user.first_name`, `user['first_name']` and `user.toDict()` read the column itself, without the accessor. Laravel's accessors apply to the column name everywhere; in VenomORM, use the declared name, or add it to [`appends`](/docs/{{version}}/venomorm-serialization#appending-values-to-json) to serialize it.

`user['firstName']` and `user.getAttribute('firstName')` also go through the accessor.

> [!NOTE]
> Laravel declares accessors as a `protected function firstName(): Attribute { return Attribute::make(get: fn ($value) => ...); }` method. VenomORM's is the same `Attribute`, written as a class attribute with lambdas.

<a name="defining-a-mutator"></a>
### Defining a Mutator

A mutator transforms a value when it is set. Pass a `set` callable, which receives the new value and returns the value to store:

```python
class User(Model):
    firstName = Attribute(
        get=lambda value, attributes: value.capitalize(),
        set=lambda value: value.lower(),
    )
```

The mutator runs when you assign to the declared name:

```python
user = User.find(1)

user.firstName = 'SALLY'

user.getRawAttribute('first_name')   # 'sally'
```

Mass assignment runs it too, when the key is the declared name and that name is [fillable](/docs/{{version}}/venomorm#mass-assignment):

```python
class User(Model):
    fillable = ['firstName', 'email']

    firstName = Attribute(set=lambda value: value.lower())


user = User.create({'firstName': 'SALLY', 'email': 'sally@example.com'})
```

As with accessors, setting `first_name` itself skips the mutator.

#### Mutating Multiple Attributes

A mutator may set several columns at once, by returning a `dict` of columns and values. For example, an `address` that lives in two columns:

```python
class User(Model):
    address = Attribute(
        get=lambda value, attributes: f"{attributes['address_line_one']}, {attributes['address_line_two']}",
        set=lambda value: {
            'address_line_one': value[0],
            'address_line_two': value[1],
        },
    )
```

```python
user.address = ['221B Baker Street', 'London']
```

Each value in the `dict` goes through the cast of its own column.

<a name="computed-attributes"></a>
### Computed Attributes

An accessor does not need a column of its own. Here, `fullName` is made from two columns. There is no `full_name` column, so `value` is `None`, and the accessor reads the `attributes` it receives:

```python
class User(Model):
    fullName = Attribute(get=lambda value, attributes: f"{attributes['first_name']} {attributes['last_name']}")
```

```python
user.fullName   # 'Taylor Otwell'
```

To include a computed attribute when the model is serialized, list it in `appends` by its declared name. See [Appending Values to JSON](/docs/{{version}}/venomorm-serialization#appending-values-to-json).

> [!NOTE]
> The `attributes` the accessor receives are the raw stored values, without casts. A JSON column arrives as its JSON text, and a boolean as whatever the database returned.

<a name="attribute-casting"></a>
## Attribute Casting

Casting converts attribute values to common types as you read them, without writing an accessor. Declare the casts with the `casts` attribute: a `dict` whose keys are column names and whose values are cast types. Let's cast the `is_admin` column, which the database stores as `0` or `1`, to a boolean:

```python
from venomorm import Model


class User(Model):
    casts = {
        'is_admin': 'boolean',
    }
```

Now `is_admin` is always a `bool` when you read it, even though it is an integer in the database:

```python
user = User.find(1)

if user.is_admin:
    ...
```

Casts also run the other way: a value you set on the model is converted to what the database stores, before it is saved.

> [!WARNING]
> Attributes that are `None` are never cast: they read as `None`.

<a name="casts-from-the-migration"></a>
### Casts From the Migration

A model that sets neither `fillable` nor `guarded` [takes its columns from its table](/docs/{{version}}/venomorm#columns-from-the-migration), and its casts too. VenomORM reads the column types the migration created, so you do not have to repeat them:

| Column type | Inferred cast |
|---|---|
| `boolean` (and `tinyint(1)` on SQLite and MySQL) | `boolean` |
| `date` | `date` |
| `datetime`, `timestamp` | `datetime` |
| `json`, `jsonb` | `array` |

```python
# The migration: table.boolean('published').default(False)
class Post(Model):
    pass


Post.first().published   # True or False, not 1 or 0
```

Casts written in `casts` win over the inferred ones. A model that declares `fillable` or `guarded` gets no inferred casts, only the ones it writes.

<a name="available-cast-types"></a>
### Available Cast Types

| Cast | Reads as | Stores as |
| --- | --- | --- |
| `int`, `integer` | `int` | the value |
| `real`, `float`, `double` | `float` | the value |
| `decimal:<places>` | `decimal.Decimal`, rounded to the places (2 by default) | a string |
| `string` | `str` | the value |
| `bool`, `boolean` | `bool` | `True` or `False` |
| `json`, `array`, `dict`, `list`, `object`, `collection` | the decoded JSON: a `dict` or `list` | JSON text |
| `datetime`, `immutable_datetime`, `custom_datetime` | a `datetime`, or a `Carbon` instance in a Venom application | `'%Y-%m-%d %H:%M:%S'` text |
| `date`, `immutable_date` | a `datetime.date` | `'YYYY-MM-DD'` text |
| `timestamp` | an `int` Unix timestamp | `'%Y-%m-%d %H:%M:%S'` text |

Cast names are not case sensitive. A cast type VenomORM does not know leaves the value as it is.

> [!NOTE]
> Laravel's class-based casts (`AsCollection::class`, enum casts, custom `CastsAttributes` classes) and the `encrypted` casts do not exist in VenomORM. For anything a built-in cast does not cover, write an [accessor and mutator](#accessors-and-mutators).

<a name="array-and-json-casting"></a>
### Array and JSON Casting

The `array` cast, and its synonyms `json`, `dict`, `list`, `object` and `collection`, is useful for columns that hold JSON. If your table has a `text` or `json` column of serialized JSON, the cast decodes it into a Python `dict` or `list` when you read it:

```python
class User(Model):
    casts = {
        'options': 'array',
    }
```

```python
user = User.find(1)

options = user.options

options['key'] = 'value'

user.options = options

user.save()
```

When you set the attribute, the value is encoded as JSON for storage. A string is stored as it is, on the assumption that it is JSON already.

> [!WARNING]
> Reading the attribute gives you the decoded value, and changing that value in place does not change the model. Set the attribute again, as above, so the model sees the change and saves it.

> [!NOTE]
> The `collection` cast returns a plain `list`, not a [collection](/docs/{{version}}/venomorm-collections). Wrap it yourself when you want one: `Collection(user.tags)`.

<a name="date-casting"></a>
### Date Casting

By default, VenomORM casts the `created_at`, `updated_at` and `deleted_at` columns to `datetime` instances, whatever form the database returns them in. Inside a Venom application they are [Carbon](/docs/{{version}}/dates#dates-on-models) instances, as described in [choosing the date class](#choosing-the-date-class). You may cast other columns with the `datetime` or `date` casts:

```python
class User(Model):
    casts = {
        'last_seen_at': 'datetime',
        'birthday': 'date',
    }
```

When you set a date attribute, you may give a `datetime`, a `date`, or a string, and it is stored as text in the `'%Y-%m-%d %H:%M:%S'` form:

```python
import datetime

user.last_seen_at = datetime.datetime(2026, 5, 1, 12, 0)

user.birthday = '1999-01-01'
```

> [!NOTE]
> Laravel lets a date cast carry a format, as in `'datetime:Y-m-d'`, used when the model is serialized. VenomORM accepts the suffix but ignores it: dates always serialize as `'2026-05-01T12:00:00'`, and plain dates as `'2026-05-01'`. To change that, add an accessor that formats the date and [append](/docs/{{version}}/venomorm-serialization#appending-values-to-json) it.

<a name="decimal-casting"></a>
### Decimal Casting

The `decimal` cast reads a column as a `decimal.Decimal`, rounded to the number of places you give it:

```python
class Product(Model):
    casts = {
        'price': 'decimal:2',
    }
```

```python
product.price   # Decimal('3.14')
```

`toJson` writes decimals as strings, such as `"3.14"`, so no precision is lost.

<a name="boolean-casting"></a>
### Boolean Casting

The `boolean` cast reads strings the way PHP and HTML forms mean them: `'1'`, `'true'`, `'yes'`, `'on'` and `'t'` are `True`, and any other string is `False`. So setting a boolean attribute straight from a form works as you expect:

```python
user.is_admin = request.input('is_admin')   # '0' is stored as False
```

> [!NOTE]
> In plain Python, `bool('0')` is `True`. The `boolean` cast exists so that does not happen to your form input.

<a name="query-time-casting"></a>
### Query Time Casting

Columns that come from a query rather than the table, such as `withCount` counts or columns from a `selectRaw`, are not cast unless they are listed in `casts`. Since casts are keyed by name, you may list them too:

```python
class Post(Model):
    casts = {
        'comments_count': 'integer',
        'last_commented_at': 'datetime',
    }
```

```python
posts = Post.select('posts.*') \
    .selectRaw('(select max(created_at) from comments where comments.post_id = posts.id) as last_commented_at') \
    .get()

posts[0].last_commented_at   # a datetime
```

<a name="choosing-the-date-class"></a>
## Choosing the Date Class

Outside Venom, date attributes are plain `datetime.datetime` instances. Inside a Venom application, Venom asks VenomORM to hand them out as [`Carbon`](/docs/{{version}}/dates) instances, so every date attribute has Carbon's methods:

```python
user.created_at.diffForHumans()

user.last_seen_at.addDays(7).toDateString()
```

The setting is `venomorm.useDateClass`. It takes a callable that receives a `datetime` and returns the object to use instead. Pass `None` to go back to plain `datetime` values:

```python
from venomorm import useDateClass

useDateClass(lambda moment: MyDate.fromDatetime(moment))

useDateClass(None)
```

The clock VenomORM uses for timestamps is set the same way, with `venomorm.useNow`. Venom points it at `Carbon.now()`, so timestamps follow your application's timezone and `Carbon.setTestNow()` in tests:

```python
from venomorm import useNow

useNow(lambda: datetime.datetime(2026, 1, 1, 9, 0))
```
