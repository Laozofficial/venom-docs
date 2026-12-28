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
    - [Enum Casting](#enum-casting)
    - [Encrypted Casting](#encrypted-casting)
    - [Hashed Casting](#hashed-casting)
    - [Query Time Casting](#query-time-casting)
- [Custom Casts](#custom-casts)
    - [Value Object Casting](#value-object-casting)
    - [Inbound Casting](#inbound-casting)
    - [Cast Parameters](#cast-parameters)
    - [Castables](#castables)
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
> Attributes that are `None` are never cast by the built-in casts: they read as `None`. A [custom cast](#custom-casts) receives `None` too.

<a name="casts-from-the-migration"></a>
### Casts From the Migration

A model [takes its casts from its table](/docs/{{version}}/venomorm#columns-from-the-migration). VenomORM reads the column types the migration created, so you do not have to repeat them:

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

SQLite keeps JSON in a text column, so nothing tells VenomORM it is JSON. Write that cast yourself, `casts = {'meta': 'array'}`, and it works the same on every database.

Casts written in `casts` win over the inferred ones.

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
| `encrypted`, `encrypted:<cast>` | the decrypted value, then the inner cast | encrypted text |
| `hashed` | the stored hash | a hash of the value |

Cast names are not case sensitive. A cast type VenomORM does not know leaves the value as it is.

Besides these names, a cast may be a class: a Python `Enum` ([enum casting](#enum-casting)), one of VenomORM's ready-made casts such as `AsCollection` ([array object and collection casting](#array-object-and-collection-casting)), or a cast of your own ([custom casts](#custom-casts)):

```python
from venomorm import AsCollection, Model

from app.Casts import AsAddress
from app.Enums import ServerStatus


class Server(Model):
    casts = {
        'status': ServerStatus,
        'tags': AsCollection,
        'address': AsAddress,
        'api_token': 'encrypted',
    }
```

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
> The `collection` cast returns a [collection](/docs/{{version}}/venomorm-collections) of the decoded items. Like `array`, it hands out a fresh value on every read, so set the attribute again after a change, or use the `AsCollection` cast below, which keeps track of changes for you.

<a name="array-object-and-collection-casting"></a>
#### Array Object and Collection Casting

The `array` cast is enough for most JSON columns, but having to set the attribute again after every change is easy to forget. The `AsArrayObject` cast reads a JSON object as a `dict` (an `ArrayObject`) that the model keeps hold of, so a change made in place is saved:

```python
from venomorm import AsArrayObject, Model


class User(Model):
    casts = {
        'options': AsArrayObject,
    }
```

```python
user = User.find(1)

user.options['theme'] = 'dark'

user.save()
```

`AsCollection` does the same for a JSON list, read as a [collection](/docs/{{version}}/venomorm-collections):

```python
from venomorm import AsCollection, Model


class User(Model):
    casts = {
        'tags': AsCollection,
    }
```

```python
user.tags.push('admin')

user.save()
```

To turn every item of the list into an object of your own, use `AsCollection.of`. Each decoded item is passed to the class, so `Option(item)` is built for each one:

```python
class User(Model):
    casts = {
        'options': AsCollection.of(Option),
    }
```

When the collection is saved, each item is written as its `toDict()` if it has one, an enum as its value, and anything else as its string.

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

<a name="enum-casting"></a>
### Enum Casting

VenomORM can cast an attribute to a Python `Enum`. Put the enum class itself in `casts`:

```python
import enum

from venomorm import Model


class ServerStatus(str, enum.Enum):
    PENDING = 'pending'
    ACTIVE = 'active'


class Server(Model):
    casts = {
        'status': ServerStatus,
    }
```

The column stores the enum's value, and reading the attribute gives you the member:

```python
server = Server.find(1)

if server.status is ServerStatus.ACTIVE:
    server.status = ServerStatus.PENDING

    server.save()
```

You may also set the plain value, such as `'pending'` from a form. It is checked against the enum, so a value the enum does not have raises `ValueError` instead of being stored.

> [!NOTE]
> `toDict` gives the enum member itself. Base the enum on `str` or `int`, as above or with `enum.IntEnum`, so `toJson` writes its value (`"pending"`) rather than the member's name.

#### Casting Arrays of Enums

A JSON column may hold a list of enum values. Cast it with `AsEnumCollection.of`, which reads the list as a [collection](/docs/{{version}}/venomorm-collections) of members, or with `AsEnumArrayObject.of`, which reads it as a plain `list` of members:

```python
from venomorm import AsEnumArrayObject, AsEnumCollection, Model


class User(Model):
    casts = {
        'statuses': AsEnumCollection.of(ServerStatus),
        'roles': AsEnumArrayObject.of(UserRole),
    }
```

```python
user.statuses = [ServerStatus.ACTIVE, 'pending']

user.statuses.all()   # [ServerStatus.ACTIVE, ServerStatus.PENDING]
```

<a name="encrypted-casting"></a>
### Encrypted Casting

The `encrypted` cast encrypts a value before it is stored and decrypts it when you read it. Inside a Venom application, it uses your application's [encrypter](/docs/{{version}}/encryption), keyed by `APP_KEY`:

```python
class User(Model):
    casts = {
        'secret': 'encrypted',
    }
```

To encrypt a value of another type, add the cast to apply after decrypting, after a colon. The value is encoded by that cast first, then encrypted:

```python
class User(Model):
    casts = {
        'recovery_codes': 'encrypted:array',
        'preferences': 'encrypted:collection',
        'settings': 'encrypted:object',
    }
```

`encrypted:object` reads as a `dict`, as `object` does.

Encrypted text is longer than the value it holds and is different every time, so store it in a `text` column, and do not expect to query the column by its value.

> [!NOTE]
> Outside Venom, tell VenomORM what to encrypt with by calling `useEncrypter`. It takes any object with `encryptString` and `decryptString` methods, or with `encrypt` and `decrypt` methods, such as the `cryptography` package's `Fernet`:
>
> ```python
> from cryptography.fernet import Fernet
> from venomorm import useEncrypter
>
> useEncrypter(Fernet(key))
> ```
>
> Using an encrypted cast before one is set raises a `RuntimeError` that says so. See [using VenomORM outside Venom](/docs/{{version}}/venomorm-standalone).

<a name="hashed-casting"></a>
### Hashed Casting

The `hashed` cast hashes a value as it is set, so a plain password never reaches the database:

```python
class User(Model):
    casts = {
        'password': 'hashed',
    }
```

```python
user = User.create({'name': 'Ada', 'password': 'secret-password'})
```

Reading the attribute gives you the hash. A value that is already a hash is stored as it is, so setting a hash you computed yourself does not hash it twice.

Inside a Venom application, the cast uses your application's [`Hash`](/docs/{{version}}/hashing), so check a password with `Hash.check(plain, user.password)`. Outside Venom, the cast uses a salted PBKDF2-SHA256 hasher from Python's standard library, `Pbkdf2Hasher`, unless you set another with `useHasher`. A hasher is any object with a `make(value)` method, and ideally an `isHashed(value)` method:

```python
from venomorm import Pbkdf2Hasher, useHasher

Pbkdf2Hasher().check('secret-password', user.password)   # True

useHasher(MyBcryptHasher())
```

<a name="query-time-casting"></a>
### Query Time Casting

Sometimes you need a cast for one query only, such as a column selected from a subquery. Pass the casts to the query's `withCasts` method. They apply to the models that query returns, on top of the model's own `casts`:

```python
posts = Post.select('posts.*') \
    .selectRaw('(select max(created_at) from comments where comments.post_id = posts.id) as last_commented_at') \
    .withCasts({'last_commented_at': 'datetime'}) \
    .get()

posts[0].last_commented_at   # a datetime
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

To add casts to a single model instance, use `mergeCasts`. `hasCast` tells you whether an attribute has a cast, optionally of one of the given types:

```python
user.mergeCasts({'login_count': 'integer'})

user.hasCast('login_count')                     # True
user.hasCast('login_count', ['int', 'integer'])  # True
```

Columns that come from a query rather than the table, such as `withCount` counts or columns from a `selectRaw`, are not cast unless they are listed in `casts` or `withCasts`. Since casts are keyed by name, you may also list them on the model, so every query gets them:

```python
class Post(Model):
    casts = {
        'comments_count': 'integer',
        'last_commented_at': 'datetime',
    }
```

<a name="custom-casts"></a>
## Custom Casts

When none of the built-in casts fits, write your own. To generate a cast class, use the `make:cast` command. The new class is placed in `app/Casts`:

```shell
venom make:cast AsJson
```

A custom cast extends `CastsAttributes` and has two methods. `get` turns the stored value into the value you read, and `set` turns the value you assign into what is stored. Both receive the model, the attribute's name, the value and the `dict` of the model's raw attributes. For example, here is the built-in `json` cast written again as a custom cast:

```python
import json

from venomorm import CastsAttributes


class AsJson(CastsAttributes):
    def get(this, model, key, value, attributes):
        return None if value is None else json.loads(value)

    def set(this, model, key, value, attributes):
        return None if value is None else json.dumps(value)
```

Then put the class in the model's `casts`:

```python
from venomorm import Model

from app.Casts.AsJson import AsJson


class User(Model):
    casts = {
        'options': AsJson,
    }
```

> [!NOTE]
> Unlike the built-in string casts, a custom cast's `get` and `set` are called for `None` too, so handle it as above.

<a name="value-object-casting"></a>
### Value Object Casting

A cast is not limited to plain values: it may read one or more columns into an object of your own. Here, an `Address` object is made from two columns. When `set` returns a `dict`, each key is a column to store:

```python
from venomorm import CastsAttributes

from app.ValueObjects import Address


class AsAddress(CastsAttributes):
    def get(this, model, key, value, attributes):
        return Address(attributes['address_line_one'], attributes['address_line_two'])

    def set(this, model, key, value, attributes):
        return {
            'address_line_one': value.lineOne,
            'address_line_two': value.lineTwo,
        }
```

```python
class User(Model):
    casts = {
        'address': AsAddress,
    }
```

```python
user = User.find(1)

user.address.lineOne = 'Updated Address Value'

user.save()
```

The model keeps the object it handed out, so a change made to it in place, as above, is written back through `set` and saved. If your object should be built fresh on every read instead, set `withoutObjectCaching = True` on the cast class.

> [!NOTE]
> A cast object is included as it is in the model's `toDict`. Laravel's `serialize` method for casts does not exist in VenomORM; to control how the value appears in JSON, use an [accessor](#accessors-and-mutators) that you [append](/docs/{{version}}/venomorm-serialization#appending-values-to-json), or an [API resource](/docs/{{version}}/venomorm-resources).

<a name="inbound-casting"></a>
### Inbound Casting

Sometimes a cast only needs to change values on their way into the database, such as normalizing an email address. Extend `CastsInboundAttributes` and write only `set`. Reading the attribute gives the stored value as it is:

```python
from venomorm import CastsInboundAttributes


class Lowercase(CastsInboundAttributes):
    def set(this, model, key, value, attributes):
        return value.lower()
```

Pass `--inbound` to `make:cast` to generate one:

```shell
venom make:cast Lowercase --inbound
```

<a name="cast-parameters"></a>
### Cast Parameters

To give a cast parameters, write the cast as a tuple of the class and its arguments. The arguments are passed to the class's constructor:

```python
class Money(CastsAttributes):
    def __init__(this, currency='NGN'):
        this.currency = currency

    def get(this, model, key, value, attributes):
        return None if value is None else Price(value, this.currency)

    def set(this, model, key, value, attributes):
        return value.amount if isinstance(value, Price) else value
```

```python
class Order(Model):
    casts = {
        'total': (Money, 'USD'),
    }
```

> [!NOTE]
> Laravel writes parameters in a string, as `AsMoney::class.':USD'`. In VenomORM, the tuple `(Money, 'USD')` passes the arguments as Python values.

<a name="castables"></a>
### Castables

A value object may name its own cast, so a model can cast to the value object's class directly. Give the class a `castUsing` class method that receives the list of cast parameters and returns the cast to use:

```python
class Address:
    def __init__(this, lineOne, lineTwo):
        this.lineOne = lineOne
        this.lineTwo = lineTwo

    @classmethod
    def castUsing(cls, arguments):
        return AsAddress()
```

```python
class User(Model):
    casts = {
        'address': Address,
    }
```

Parameters work the same way as above, with a tuple: `(Address, 'billing')` calls `Address.castUsing(['billing'])`.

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
