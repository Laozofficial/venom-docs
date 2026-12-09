# VenomORM: API Resources

- [Introduction](#introduction)
- [Generating Resources](#generating-resources)
- [Concept Overview](#concept-overview)
    - [Resource Collections](#resource-collections)
- [Writing Resources](#writing-resources)
    - [Data Wrapping](#data-wrapping)
    - [Pagination](#pagination)
    - [Conditional Attributes](#conditional-attributes)
    - [Conditional Relationships](#conditional-relationships)
    - [Adding Meta Data](#adding-meta-data)
- [Resource Responses](#resource-responses)

<a name="introduction"></a>
## Introduction

When building an API, you may need a transformation layer that sits between your VenomORM models and the JSON responses your application returns to its users. For example, you may want to show some attributes to a subset of users and not to others, or always include some relationships in the JSON of your models. API resources let you shape that JSON expressively, and keep it in one place.

Of course, you may always turn models and collections into JSON with their `toJson` methods, or simply return them from a route; see the [serialization documentation](/docs/{{version}}/venomorm-serialization). API resources give you more control over the shape of the output.

> [!NOTE]
> API resources are part of Venom itself, in `venom.http.resources`, and are imported from `venom`. They work with VenomORM models, and also with plain `dict`s or any object with attributes.

<a name="generating-resources"></a>
## Generating Resources

To generate a resource class, use the `make:resource` command. Resources are placed in the `app/Http/Resources` folder:

```shell
venom make:resource UserResource
```

The `Resource` suffix is added for you when you leave it out, so `venom make:resource User` writes the same class.

#### Resource Collections

Besides resources that transform a single model, you may generate resources that transform collections of models. That lets your JSON include links and other meta information about the whole collection.

To create a resource collection, use the `--collection` option, or `-c`, when creating the resource. A name ending in `Collection` makes a collection too:

```shell
venom make:resource User --collection

venom make:resource UserCollection
```

<a name="concept-overview"></a>
## Concept Overview

> [!NOTE]
> This is a high-level overview of resources and resource collections. Read the whole page to see everything they can do.

Before diving into all the options you have when writing resources, let's look at how they are used. A resource class represents a single model that needs to be turned into JSON. Here is a simple `UserResource` class:

```python
from venom import JsonResource, public


class UserResource(JsonResource):
    @public
    def toArray(this, request):
        """Transform the resource into a dict."""
        return {
            'id': this.id,
            'name': this.name,
            'email': this.email,
            'created_at': this.created_at,
            'updated_at': this.updated_at,
        }
```

Every resource class defines a `toArray` method, which returns the attributes to send as JSON when the resource is returned from a route or controller.

Notice that you can read model attributes straight from `this`. A resource passes attribute reads through to the model it wraps, so `this.email` reads the user's `email`. An attribute the model does not have reads as `None`. The wrapped model itself is `this.resource`.

> [!NOTE]
> `@public` marks the method as part of the class's public surface, as on Venom's generated controllers. It does not change how the method runs.

Once the resource is defined, return it from a route or controller. The resource takes the model it wraps:

```python
from venom import Route
from app.Http.Resources.UserResource import UserResource
from app.Models import User

Route.get('/user/{id}', lambda id: UserResource(User.findOrFail(int(id))))
```

`UserResource.make(user)` creates the same resource.

Dates, decimals, UUIDs and enums in the output are converted to JSON for you: dates as ISO 8601 text, the rest as strings or their values.

<a name="resource-collections"></a>
### Resource Collections

If you are returning a collection of resources or a paginated response, use the `collection` class method of your resource:

```python
Route.get('/users', lambda: UserResource.collection(User.all()))
```

Each model is wrapped in a `UserResource`. If you need to add meta data that belongs to the whole collection, define a resource collection instead:

```shell
venom make:resource User --collection
```

```python
from venom import ResourceCollection, public


class UserCollection(ResourceCollection):
    @public
    def toArray(this, request):
        """Transform the resource collection into a list."""
        return super().toArray(request)

    def with_(this, request):
        return {
            'links': {
                'self': 'link-value',
            },
        }
```

Return it from a route or controller:

```python
from app.Http.Resources.UserCollection import UserCollection

Route.get('/users', lambda: UserCollection(User.all()))
```

#### Customizing the Underlying Resource Class

A resource collection wraps each item in the resource class its name points at: `UserCollection` uses `UserResource` from the same module or the same folder. If there is no such class, the items are serialized as they are. To name the resource class yourself, set `collects`:

```python
from venom import ResourceCollection
from app.Http.Resources.MemberResource import MemberResource


class UserCollection(ResourceCollection):
    collects = MemberResource
```

Inside a resource collection, `this.collection` is the list of wrapped items.

<a name="writing-resources"></a>
## Writing Resources

In essence, resources are simple. They only need to turn a model into a `dict`. Each resource has a `toArray` method that takes the request and returns a `dict` of the attributes for your JSON:

```python
from venom import JsonResource


class UserResource(JsonResource):
    def toArray(this, request):
        return {
            'id': this.id,
            'name': this.name,
            'email': this.email,
            'created_at': this.created_at,
            'updated_at': this.updated_at,
        }
```

The `request` is the current request, so the output may depend on it:

```python
'is_mine': request.user() is not None and request.user().id == this.user_id,
```

A resource with no `toArray` of its own returns the whole model's `toDict()`, or the whole `dict` it wraps.

#### Relationships

To include related resources in your response, add them to the `dict` your `toArray` returns. In this example, the `PostResource` collection method adds the user's blog posts to the response:

```python
from app.Http.Resources.PostResource import PostResource


class UserResource(JsonResource):
    def toArray(this, request):
        return {
            'id': this.id,
            'name': this.name,
            'email': this.email,
            'posts': PostResource.collection(this.posts),
            'created_at': this.created_at,
            'updated_at': this.updated_at,
        }
```

Resources nested in the output are resolved with the same request. If you only want to include relationships that are already loaded, see [conditional relationships](#conditional-relationships).

#### Picking Attributes

To copy a few attributes of the model as they are, spread `attributes` into the `dict`. Attributes the model does not have are left out:

```python
def toArray(this, request):
    return {
        **this.attributes(['id', 'name', 'email']),
        'profile_url': f'/users/{this.id}',
    }
```

<a name="data-wrapping"></a>
### Data Wrapping

By default, the outermost resource is wrapped in a `data` key when it is turned into JSON. A resource collection response looks like this:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ]
}
```

Nested resources are never wrapped, only the outermost one. And if the resource's own output already has a `data` key, and nothing else is added beside it, it is not wrapped a second time.

To use another key for a resource class, set its `wrap` attribute, or call `wrapWith`:

```python
class UserResource(JsonResource):
    wrap = 'user'
```

```python
UserResource.wrapWith('user')
```

#### Disabling Data Wrapping

To turn wrapping off, call `withoutWrapping` on a resource class. Called on `JsonResource` itself, it turns wrapping off for every resource. Call it in the `boot` method of your `AppServiceProvider`:

```python
from venom import JsonResource, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        JsonResource.withoutWrapping()
```

`JsonResource.resetWrapping()` undoes every `withoutWrapping` and `wrapWith` call, which is useful in tests.

> [!WARNING]
> `withoutWrapping` only affects the outermost response. Keys you add with `with_` or `additional` still need an outer object, so a resource with extra keys is wrapped in `data` even when wrapping is off.

<a name="pagination"></a>
### Pagination

You may pass a [paginator](/docs/{{version}}/pagination) to the `collection` method of a resource, or to a resource collection:

```python
Route.get('/users', lambda: UserResource.collection(User.paginate()))
```

Paginated responses always contain `links` and `meta` keys with information about the paginator's state:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ],
    "links": {
        "first": "http://example.com/users?page=1",
        "last": "http://example.com/users?page=1",
        "prev": null,
        "next": null
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "links": [...],
        "path": "http://example.com/users",
        "per_page": 15,
        "to": 2,
        "total": 2
    }
}
```

A [simple paginator](/docs/{{version}}/pagination#paginating-query-builder-results) has no `last` link, and no `last_page` or `total`.

#### Customizing the Pagination Information

To change what goes into the `links` or `meta` keys, define `paginationInformation` on the resource collection. It receives the request, the paginator's `dict` form, and the `links` and `meta` that would be added. Return the keys to add instead:

```python
class UserCollection(ResourceCollection):
    def paginationInformation(this, request, paginated, default):
        default['links']['custom'] = 'https://example.com'

        return default
```

<a name="conditional-attributes"></a>
### Conditional Attributes

Sometimes you only want to include an attribute when a condition is met. For example, a value only for administrators. `when` adds the value when the first argument is true, and leaves the key out of the response altogether when it is false:

```python
def toArray(this, request):
    return {
        'id': this.id,
        'name': this.name,
        'email': this.email,
        'secret': this.when(request.user().isAdmin(), 'secret-value'),
        'created_at': this.created_at,
        'updated_at': this.updated_at,
    }
```

The value may be a callable, which is only called when the condition is true:

```python
'secret': this.when(request.user().isAdmin(), lambda: 'secret-value'),
```

A third argument gives the value to use when the condition is false, instead of leaving the key out:

```python
'secret': this.when(request.user().isAdmin(), 'secret-value', 'hidden'),
```

`unless` is the opposite of `when`. `whenNotNull` includes a value that is not `None`, and `whenNull` one that is:

```python
'name': this.whenNotNull(this.name),
```

`whenHas` includes an attribute only when the model has it, for example when the query selected it:

```python
'name': this.whenHas('name'),
'initial': this.whenHas('name', lambda name: name[0]),
```

#### Merging Conditional Attributes

Sometimes several attributes depend on the same condition. `mergeWhen` returns a `dict` that you spread into the response with `**`. It is empty when the condition is false:

```python
def toArray(this, request):
    return {
        'id': this.id,
        'name': this.name,
        'email': this.email,
        **this.mergeWhen(request.user().isAdmin(), {
            'first-secret': 'value',
            'second-secret': 'value',
        }),
        'created_at': this.created_at,
        'updated_at': this.updated_at,
    }
```

`mergeUnless` is the opposite, and `merge` always merges.

> [!NOTE]
> Laravel's `mergeWhen` is placed in the array as a value. In Python, spread it into the `dict` with `**`.

<a name="conditional-relationships"></a>
### Conditional Relationships

In addition to conditionally loading attributes, you may include relationships only when they are already loaded on the model. That lets your controller decide which relationships are loaded, and your resource include them only then. Ultimately, this makes it easier to avoid "N + 1" query problems.

`whenLoaded` takes the name of the relationship. When the relationship is not loaded, the key is left out:

```python
from app.Http.Resources.PostResource import PostResource


class UserResource(JsonResource):
    def toArray(this, request):
        return {
            'id': this.id,
            'name': this.name,
            'email': this.email,
            'posts': PostResource.collection(this.whenLoaded('posts')),
            'created_at': this.created_at,
            'updated_at': this.updated_at,
        }
```

For a singular relationship, pass a callable that wraps the related model. It is only called when the relationship is loaded and not `None`:

```python
'author': this.whenLoaded('author', lambda author: UserResource(author)),
```

> [!WARNING]
> Do not write `UserResource(this.whenLoaded('author'))`. When the relationship is not loaded, the resource wraps the missing value and fails as soon as it reads an attribute. Use the callable form above, or `.collection()` for relationships that hold many models.

#### Conditional Relationship Counts

You may include relationship counts that were loaded with [`withCount`](/docs/{{version}}/venomorm-relationships#counting-related-models) using `whenCounted`. The key is left out when the count was not loaded:

```python
def toArray(this, request):
    return {
        'id': this.id,
        'name': this.name,
        'email': this.email,
        'posts_count': this.whenCounted('posts'),
        'created_at': this.created_at,
        'updated_at': this.updated_at,
    }
```

`whenAggregated` does the same for an aggregate column named `{relation}_{aggregate}_{column}`, such as `posts_sum_words` from a `selectRaw`:

```python
'words_total': this.whenAggregated('posts', 'words', 'sum'),
```

#### Conditional Pivot Information

To include data from the intermediate table of a [many-to-many relationship](/docs/{{version}}/venomorm-relationships#retrieving-intermediate-table-columns), use `whenPivotLoaded`. Its first argument names the intermediate table and the second gives the value to include when the model has a pivot:

```python
def toArray(this, request):
    return {
        'id': this.id,
        'name': this.name,
        'expires_at': this.whenPivotLoaded('role_user', lambda: this.pivot.expires_at),
    }
```

`whenPivotLoadedAs` takes the name of the pivot attribute first, for pivots read under another name.

> [!NOTE]
> VenomORM's pivot rows do not record their table, so `whenPivotLoaded` includes the value whenever the model has any pivot, whatever table you name.

<a name="adding-meta-data"></a>
### Adding Meta Data

Some JSON API standards want meta data in your resource and resource collection responses, such as `links` to the resource or related resources, or `meta` about the resource itself. If you need meta data about the resource, include it in your `toArray`:

```python
def toArray(this, request):
    return {
        'data': this.collection,
        'links': {
            'self': 'link-value',
        },
    }
```

#### Top Level Meta Data

Sometimes you want meta data only when a resource is the outermost resource of a response. Define a `with_` method that returns it. It is used only for the outermost resource:

```python
class UserCollection(ResourceCollection):
    def with_(this, request):
        return {
            'meta': {
                'key': 'value',
            },
        }
```

> [!NOTE]
> Laravel's method is `with()`. `with` is a Python keyword, so the method is `with_`.

The meta data is merged with the pagination information of a paginated collection, so a `meta` key you return joins the paginator's `meta`.

#### Adding Meta Data When Constructing Resources

You may also add top-level data when you create the resource in a route or controller, with `additional`:

```python
return UserCollection(User.all()).additional({'meta': {
    'key': 'value',
}})
```

<a name="resource-responses"></a>
## Resource Responses

As you have read, resources may be returned straight from routes and controllers:

```python
Route.get('/user/{id}', lambda id: UserResource(User.findOrFail(int(id))))
```

A resource wrapping a model that was just created by the request is sent with status `201`, and any other with `200`.

Sometimes you need to change the HTTP response before it is sent. Call `response` on the resource, then chain the status and headers:

```python
Route.get('/user', lambda: UserResource(User.find(1))
    .response()
    .setStatusCode(202)
    .header('X-Value', 'True'))
```

`status` is an alias of `setStatusCode`, and `withHeaders` takes a `dict` of headers.

Alternatively, define `withResponse` on the resource. It is called with the request and the response when the resource is the outermost one of a response, so you may change the response there:

```python
class UserResource(JsonResource):
    def toArray(this, request):
        return {'id': this.id}

    def withResponse(this, request, response):
        response.headers['X-Value'] = 'True'
```

#### Resources Outside a Response

A resource can be turned into its output without a response, which is handy in tests and queued jobs:

```python
UserResource(user).resolve()      # the dict, without wrapping
UserResource(user).toPayload()    # the full response body, wrapped and with meta data
UserResource(user).toJson()       # the full response body as JSON text
```

Outside a request, `request` in your `toArray` is `None` unless you pass one to these methods.
