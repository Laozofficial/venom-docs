# VenomORM: Serialization

- [Introduction](#introduction)
- [Serializing Models and Collections](#serializing-models-and-collections)
    - [Serializing to Dictionaries](#serializing-to-dictionaries)
    - [Serializing to JSON](#serializing-to-json)
    - [Returning Models From Routes](#returning-models-from-routes)
- [Hiding Attributes From JSON](#hiding-attributes-from-json)
    - [Temporarily Changing Attribute Visibility](#temporarily-changing-attribute-visibility)
- [Appending Values to JSON](#appending-values-to-json)
- [Date Serialization](#date-serialization)

<a name="introduction"></a>
## Introduction

When you build APIs with Venom, you often need to turn your models and their relationships into dictionaries or JSON. VenomORM has methods for these conversions, and lets you control which attributes are included.

> [!NOTE]
> For even more control over the JSON your API returns, see [API resources](/docs/{{version}}/venomorm-resources).

<a name="serializing-models-and-collections"></a>
## Serializing Models and Collections

<a name="serializing-to-dictionaries"></a>
### Serializing to Dictionaries

To turn a model and its loaded [relationships](/docs/{{version}}/venomorm-relationships) into a `dict`, use `toDict`. It is recursive, so every attribute and every loaded relationship, with their own relationships, becomes plain Python data:

```python
from app.Models import User

user = User.with_('roles').first()

return user.toDict()
```

`toArray` is an alias of `toDict`, for those who know the Laravel name.

Attributes go through their [casts](/docs/{{version}}/venomorm-mutators#attribute-casting), so a `boolean` column is a `bool` and an `array` column a `dict` or `list`. An [enum cast](/docs/{{version}}/venomorm-mutators#enum-casting) gives the enum member and a [custom cast](/docs/{{version}}/venomorm-mutators#custom-casts) its object, as they are. Models read through a many-to-many relationship include their `pivot` row.

To turn a model's attributes into a `dict` without its relationships, use `getAttributes`:

```python
user = User.first()

return user.getAttributes()
```

To pick a few attributes, use `only`:

```python
user.only('id', 'name')

# {'id': 1, 'name': 'Ada'}
```

You may also turn a whole [collection](/docs/{{version}}/venomorm-collections) of models into a `list` of dicts, with the collection's `toDict`:

```python
users = User.all()

return users.toDict()
```

<a name="serializing-to-json"></a>
### Serializing to JSON

To turn a model into JSON, use `toJson`. Like `toDict`, it is recursive. Keyword arguments are passed to Python's `json.dumps`:

```python
from app.Models import User

user = User.find(1)

return user.toJson()

return user.toJson(indent=2)
```

Collections have `toJson` too:

```python
User.all().toJson(indent=2)
```

<a name="returning-models-from-routes"></a>
### Returning Models From Routes

A model or a collection returned from a route or controller is sent as JSON for you, so you rarely need `toJson` yourself:

```python
from venom import Route
from app.Models import User

Route.get('/users', lambda: User.all())

Route.get('/users/{id}', lambda id: User.findOrFail(int(id)))
```

A model that was just created by the request is sent with a `201` status, and any other with `200`. A [paginator](/docs/{{version}}/pagination#converting-results-to-json) is sent with its links and page details.

#### Relationships

When a model is serialized, its loaded relationships are included under the names of their relationship attributes. A relationship that is loaded but empty is `None` for a singular relationship, and an empty list for the others:

```python
user = User.with_('posts', 'profile').first()

user.toDict()

# {'id': 1, 'name': 'Ada', ..., 'posts': [{...}, {...}], 'profile': None}
```

Relationships that are not loaded are not included. [Eager load](/docs/{{version}}/venomorm-relationships#eager-loading) the ones your response needs.

<a name="hiding-attributes-from-json"></a>
## Hiding Attributes From JSON

Sometimes you want to keep attributes, such as passwords, out of a model's dictionary and JSON forms. List them in the model's `hidden` attribute:

```python
from venomorm import Model


class User(Model):
    hidden = ['password', 'remember_token']
```

`hidden` may also list relationships, which then stay out of the output even when they are loaded:

```python
class User(Model):
    hidden = ['password', 'posts']
```

Alternatively, you may list the attributes that should be included with `visible`. Every other column of the model is then left out:

```python
class User(Model):
    visible = ['first_name', 'last_name']
```

> [!NOTE]
> `visible` applies to the model's columns only. [Appended values](#appending-values-to-json) and loaded relationships are still included; use `hidden` to leave a relationship out.

<a name="temporarily-changing-attribute-visibility"></a>
### Temporarily Changing Attribute Visibility

To include attributes that are usually hidden on one model instance, use `makeVisible`. It changes only that instance and returns it:

```python
return user.makeVisible('remember_token').toDict()
```

Likewise, to hide attributes that are usually visible, use `makeHidden`:

```python
return user.makeHidden('email', 'phone').toDict()
```

Collections of models have both methods too, and apply them to every model in the collection:

```python
return User.all().makeHidden('email').toDict()
```

> [!NOTE]
> `makeVisible` removes names from `hidden`. It does not add them to a model's `visible` list, so it cannot bring back a column that `visible` leaves out.

<a name="appending-values-to-json"></a>
## Appending Values to JSON

Sometimes you want to add a value that has no column to the model's dictionary and JSON forms. First, define an [accessor](/docs/{{version}}/venomorm-mutators#computed-attributes) for the value:

```python
from venomorm import Attribute, Model


class User(Model):
    isAdmin = Attribute(get=lambda value, attributes: attributes['role'] == 'admin')
```

Then add the accessor's name to `appends`:

```python
class User(Model):
    appends = ['isAdmin']

    isAdmin = Attribute(get=lambda value, attributes: attributes['role'] == 'admin')
```

Once the name is in `appends`, the value is included in the model's dictionary and JSON, under that same name:

```python
user.toDict()

# {'id': 1, 'name': 'Ada', 'role': 'admin', ..., 'isAdmin': True}
```

> [!NOTE]
> In Laravel, `$appends = ['is_admin']` uses the snake case name. VenomORM's `appends` uses the name the accessor is declared with, and the key in the output is that name too.

#### Appending at Run Time

To append values to one model instance, use its `append` method. It adds to the model's `appends` and returns the model. `setAppends` replaces the whole list for that instance, and `getAppends` returns it:

```python
return user.append('isAdmin').toDict()

return user.setAppends(['isAdmin']).toDict()

user.getAppends()   # ['isAdmin']
```

`append` also takes a list: `user.append(['isAdmin', 'fullName'])`.

To append values to every model in a [collection](/docs/{{version}}/venomorm-collections#method-appendattributes), use the collection's `appendAttributes` method:

```python
return User.all().appendAttributes('isAdmin').toDict()
```

> [!NOTE]
> Laravel's collection method is `append`. A VenomORM collection is a Python `list`, whose `append` adds an item, so the collection method is named `appendAttributes` instead.

<a name="date-serialization"></a>
## Date Serialization

Date and time attributes are serialized as UTC in ISO 8601, `'2026-05-01T12:00:00.000000Z'`, so every client reads the same moment whatever its timezone. `date` attributes are serialized as `'2026-05-01'`. That applies to the timestamps and to every column with a [date cast](/docs/{{version}}/venomorm-mutators#date-casting).

To send them in another form, override `serializeDate` on the model, or on a base class of your own to change every model. It receives the date and returns what goes into the JSON:

```python
class Post(Model):
    fillable = ['title']

    def serializeDate(this, date):
        return date.strftime('%Y-%m-%d')
```

It does not change how dates are stored. A date without a timezone is stored and read in your app's timezone, and one with a timezone is converted to it when it is stored.

> [!NOTE]
> Laravel also takes a format in the cast, such as `'datetime:Y-m-d'`. VenomORM does not. To send one date in another form, append an accessor that formats it, or shape the response with an [API resource](/docs/{{version}}/venomorm-resources).
