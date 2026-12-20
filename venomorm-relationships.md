# VenomORM: Relationships

- [Introduction](#introduction)
- [Defining Relationships](#defining-relationships)
    - [Relationship Results and Relationship Objects](#relationship-attributes-and-relationship-objects)
    - [Relationships as Class Attributes](#relationships-as-class-attributes)
    - [One to One / Has One](#one-to-one)
    - [One to Many / Has Many](#one-to-many)
    - [One to Many (Inverse) / Belongs To](#one-to-many-inverse)
    - [Has One of Many](#has-one-of-many)
    - [Has One Through](#has-one-through)
    - [Has Many Through](#has-many-through)
- [Many to Many Relationships](#many-to-many)
    - [Retrieving Intermediate Table Columns](#retrieving-intermediate-table-columns)
    - [Filtering Queries via Intermediate Table Columns](#filtering-queries-via-intermediate-table-columns)
    - [Ordering Queries via Intermediate Table Columns](#ordering-queries-via-intermediate-table-columns)
    - [Defining Custom Intermediate Table Models](#defining-custom-intermediate-table-models)
    - [Customizing the pivot Attribute Name](#customizing-the-pivot-attribute-name)
- [Polymorphic Relationships](#polymorphic-relationships)
    - [One to One](#one-to-one-polymorphic-relations)
    - [One to Many](#one-to-many-polymorphic-relations)
    - [One of Many](#one-of-many-polymorphic-relations)
    - [Many to Many](#many-to-many-polymorphic-relations)
    - [Custom Polymorphic Types](#custom-polymorphic-types)
- [Querying Relations](#querying-relations)
    - [Relationship Methods vs. Dynamic Properties](#relationship-methods-vs-dynamic-properties)
    - [Querying Relationship Existence](#querying-relationship-existence)
    - [Querying Relationship Absence](#querying-relationship-absence)
    - [Querying Belongs To and Many to Many Relationships](#querying-belongs-to-relationships)
    - [Querying Morph To Relationships](#querying-morph-to-relationships)
- [Counting Related Models](#counting-related-models)
    - [Other Aggregate Functions](#other-aggregate-functions)
    - [Aggregating Models Already Retrieved](#aggregating-models-already-retrieved)
- [Eager Loading](#eager-loading)
    - [Constraining Eager Loads](#constraining-eager-loads)
    - [Constraining Eager Loads With Relationship Existence](#constraining-eager-loads-with-relationship-existence)
    - [Lazy Eager Loading](#lazy-eager-loading)
- [Inserting and Updating Related Models](#inserting-and-updating-related-models)
    - [The save Method](#the-save-method)
    - [The create Method](#the-create-method)
    - [Belongs To Relationships](#updating-belongs-to-relationships)
    - [Many to Many Relationships](#updating-many-to-many-relationships)
- [Working With Loaded Relationships](#working-with-loaded-relationships)

<a name="introduction"></a>
## Introduction

Database tables are often related to one another. A blog post may have many comments, or an order may belong to the user who placed it. VenomORM makes managing and working with these relationships easy, and supports every common relationship Laravel's Eloquent does:

<div class="content-list" markdown="1">

- [One to One](#one-to-one)
- [One to Many](#one-to-many)
- [Many to Many](#many-to-many)
- [Has One Through](#has-one-through)
- [Has Many Through](#has-many-through)
- [One to One (Polymorphic)](#one-to-one-polymorphic-relations)
- [One to Many (Polymorphic)](#one-to-many-polymorphic-relations)
- [Many to Many (Polymorphic)](#many-to-many-polymorphic-relations)

</div>

<a name="defining-relationships"></a>
## Defining Relationships

A relationship is a method on a model, as in Laravel. The method returns `this.hasMany(...)`, `this.belongsTo(...)` or one of the other relationship builders, and VenomORM works out the keys from its conventions:

```python
from venomorm import Model


class Post(Model):
    def author(this):
        return this.belongsTo('User', foreignKey='user_id')

    def comments(this):
        return this.hasMany('Comment')
```

> [!NOTE]
> Laravel writes `public function comments(): HasMany { return $this->hasMany(Comment::class); }`. VenomORM writes the same method in Python, with the same builder names and the same parameter names: `foreignKey`, `localKey`, `ownerKey` and the rest. The related model may be named by a string, so model files never need to import each other in a circle. The class is found when the relationship is first used.

A related model may be named by its class name, `'Comment'`, by a dotted path, `'app.Models.Comment'`, or by the class itself.

<a name="relationship-attributes-and-relationship-objects"></a>
### Relationship Results and Relationship Objects

A relationship can be used in two ways, and the difference matters:

- `post.comments` reads the relationship's **results**. The first read runs the query and caches the collection on the model, so the next read runs nothing.
- `post.comments()` gives you the **relationship object**, which is a query builder for the related models, with extra methods such as `create`, `attach` and `sync`. It also forgets the cached results, so the next `post.comments` is read fresh.

```python
post.comments                                   # the loaded collection
post.comments().where('approved', True).get()   # a query on the relationship
post.comments().create({'body': 'Nice one'})    # create through the relationship
```

```python async
await post.loadAsync('comments')
post.comments                                                   # the loaded collection
await post.comments().where('approved', True).getAsync()        # a query on the relationship
await post.comments().createAsync({'body': 'Nice one'})         # create through the relationship
```

`post.comments()` never loads the results first: it hands back the relationship straight away, so `post.comments().count()` runs one `count` query. It works for a singular relationship that is still empty too, so `user.profile().create({...})` creates the first profile.

`post.relation('comments')` is another spelling of the relationship object, handy when the name is in a variable:

```python
post.relation('comments').where('approved', True).count()
```

Constraints written inside the method belong to the relationship. They apply when you read it, eager load it, count it or filter by it:

```python
class Post(Model):
    def approvedComments(this):
        return this.hasMany('Comment').where('approved', True).latest()


post.approvedComments                       # only approved comments, newest first
Post.with_('approvedComments').get()        # the same constraint, eager loaded
Post.withCount('approvedComments').get()    # approved_comments_count
Post.has('approvedComments').get()          # posts with at least one approved comment
```

A method is a relationship when it takes only `this` and returns one of the builders. A method that ends the query, such as `return this.hasMany('Comment').count()`, is an ordinary method, and so is any method that takes arguments.

<a name="relationships-as-class-attributes"></a>
### Relationships as Class Attributes

VenomORM also accepts a relationship written as a class attribute, which earlier releases used. It behaves exactly like the method form, and the two can be mixed on one model:

```python
from venomorm import BelongsTo, HasMany, Model


class Post(Model):
    author = BelongsTo('User', foreignKey='user_id')
    comments = HasMany('Comment')
```

Each builder has a class of the same name: `this.hasMany(...)` is `HasMany(...)`, `this.belongsToMany(...)` is `BelongsToMany(...)`, and so on. New code should prefer methods, which is what `venom make:model` shows.

A declaration takes constraints too. Any query or relationship method you chain onto it is remembered and applied every time the relationship is read, eager loaded, counted or used in `has`:

```python
from venomorm import BelongsToMany, HasMany, Model


class Club(Model):
    posts = HasMany('ClubPost').orderBy('id', 'desc')
    approvedPosts = HasMany('ClubPost').where('approved', True)
    admins = BelongsToMany('Member').wherePivot('role', 'admin')


Club.has('approvedPosts').get()   # clubs with at least one approved post
```

<a name="one-to-one"></a>
### One to One / Has One

A one-to-one relationship is a very basic relationship. For example, a `User` model might have one `Phone`. Return `this.hasOne`:

```python
from venomorm import Model


class User(Model):
    def phone(this):
        return this.hasOne('Phone')
```

Once the relationship is defined, read the related record as an attribute:

```python
phone = User.find(1).phone
```

VenomORM determines the foreign key from the parent model's name. Here, the `Phone` model is assumed to have a `user_id` column. To use another column, pass `foreignKey`:

```python
def phone(this):
    return this.hasOne('Phone', foreignKey='foreign_key')
```

VenomORM also assumes the foreign key holds the parent's primary key, `id`. If the relationship should use another column of the parent, pass `localKey`:

```python
def phone(this):
    return this.hasOne('Phone', foreignKey='foreign_key', localKey='local_key')
```

A `HasOne` with no matching row reads as `None`.

#### Defining the Inverse of the Relationship

To reach the `User` from the `Phone`, define a `belongsTo` relationship on the `Phone` model:

```python
from venomorm import Model


class Phone(Model):
    def user(this):
        return this.belongsTo('User')
```

When you read `phone.user`, VenomORM finds the `User` whose `id` matches the phone's `user_id` column. The foreign key is the name of the relationship method followed by `_id`: a method named `user` reads `user_id`. If the column has another name, pass `foreignKey`:

```python
def user(this):
    return this.belongsTo('User', foreignKey='foreign_key')
```

If the parent model does not use `id` as its key, or you want to match another column, pass `ownerKey`:

```python
def user(this):
    return this.belongsTo('User', foreignKey='foreign_key', ownerKey='owner_key')
```

<a name="one-to-many"></a>
### One to Many / Has Many

A one-to-many relationship defines a parent with one or more children. For example, a blog post may have any number of comments:

```python
from venomorm import Model


class Post(Model):
    def comments(this):
        return this.hasMany('Comment')
```

As with `HasOne`, the foreign key is the parent's snake case name followed by `_id`: here, `post_id` on the `comments` table.

Reading `post.comments` gives you a [collection](/docs/{{version}}/venomorm-collections) of the comments:

```python
from app.Models import Post

comments = Post.find(1).comments

for comment in comments:
    ...
```

```python async
from app.Models import Post

post = await Post.findAsync(1)
comments = await post.comments().getAsync()

for comment in comments:
    ...
```

Since every relationship is also a query builder, you may add constraints by calling the relationship and chaining onto it:

```python
comment = Post.find(1).comments() \
    .where('title', 'foo') \
    .first()
```

```python async
post = await Post.findAsync(1)

comment = await post.comments() \
    .where('title', 'foo') \
    .firstAsync()
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

`HasMany` takes `foreignKey` and `localKey` as `HasOne` does:

```python
def comments(this):
    return this.hasMany('Comment', foreignKey='foreign_key', localKey='local_key')
```

<a name="one-to-many-inverse"></a>
### One to Many (Inverse) / Belongs To

Now that you can reach a post's comments, let's let a comment reach its post. The inverse of a `HasMany` is a `BelongsTo` on the child model:

```python
from venomorm import Model


class Comment(Model):
    def post(this):
        return this.belongsTo('Post')
```

```python
comment = Comment.find(1)

return comment.post.title
```

The relationship method may have a name of its own, as long as you name the column. A post's author is a `User`, kept in `posts.user_id`:

```python
class Post(Model):
    def author(this):
        return this.belongsTo('User', foreignKey='user_id')
```

#### Default Models

`BelongsTo`, `HasOne`, `HasOneThrough` and `MorphOne` read as `None` when there is no related model. `withDefault` gives you a model to use instead, which spares you `None` checks in your code. Here, a post with no author reads as an empty `User`:

```python
class Post(Model):
    def author(this):
        return this.belongsTo('User', foreignKey='user_id').withDefault()
```

To fill the default model with attributes, pass a `dict`, or a callable that returns one. The callable receives the parent model when the relationship is read lazily, and `None` when it is eager loaded, so do not rely on its argument:

```python
class Post(Model):
    def author(this):
        return this.belongsTo('User', foreignKey='user_id').withDefault({'name': 'Guest Author'})

    def editor(this):
        return this.belongsTo('User', foreignKey='editor_id').withDefault(lambda post: {'name': 'Guest Editor'})
```

The default attributes are mass assigned, so they must be [fillable](/docs/{{version}}/venomorm#mass-assignment) on the related model. The default model is never saved. `withDefault` on `HasOneThrough` is not supported.

<a name="has-one-of-many"></a>
### Has One of Many

Sometimes a model has many related models, and you want to retrieve the "latest" or "oldest" of them. A user may have many posts, but you want the newest one. Use `HasOne` with `latestOfMany`:

```python
class User(Model):
    def latestPost(this):
        return this.hasOne('Post').latestOfMany()
```

`oldestOfMany` retrieves the oldest:

```python
class User(Model):
    def firstPost(this):
        return this.hasOne('Post').oldestOfMany()
```

By default, both pick by the related model's key, which grows with every new row. Pass a column to pick by another one:

```python
def latestOrder(this):
    return this.hasOne('Order').latestOfMany('created_at')
```

`ofMany` picks the row with the largest (`'max'`) or smallest (`'min'`) value of any column. For example, a user's largest order:

```python
def largestOrder(this):
    return this.hasOne('Order').ofMany('price', 'max')
```

The row is chosen in SQL, for lazy and eager loading alike, and soft deleted rows are not considered.

<a name="has-one-through"></a>
### Has One Through

A has-one-through relationship defines a one-to-one relationship with another model, reached through a third model in between. For example, in a vehicle repair shop each `Mechanic` is associated with one `Car`, and each `Car` with one `Owner`. The mechanic and the owner have no direct relationship in the database, but the mechanic can reach the owner through the car. Here are the tables:

```text
mechanics
    id - integer
    name - string

cars
    id - integer
    model - string
    mechanic_id - integer

owners
    id - integer
    name - string
    car_id - integer
```

Define the relationship on the `Mechanic` model with `hasOneThrough`. The first argument is the final model you want to reach, and the second is the model in between:

```python
from venomorm import Model


class Mechanic(Model):
    def carOwner(this):
        return this.hasOneThrough('Owner', 'Car')
```

```python
owner = Mechanic.find(1).carOwner
```

#### Key Conventions

The usual foreign key conventions are used. To set the keys yourself, pass them by name:

| Option | Meaning | Default in the example |
| --- | --- | --- |
| `firstKey` | The column on the in-between table that points at the parent. | `cars.mechanic_id` |
| `secondKey` | The column on the final table that points at the in-between model. | `owners.car_id` |
| `localKey` | The parent's own column that `firstKey` holds. | `mechanics.id` |
| `secondLocalKey` | The in-between model's own column that `secondKey` holds. | `cars.id` |

```python
class Mechanic(Model):
    def carOwner(this):
        return this.hasOneThrough(
            'Owner',
            'Car',
            firstKey='mechanic_id',      # Foreign key on the cars table...
            secondKey='car_id',          # Foreign key on the owners table...
            localKey='id',               # Local key on the mechanics table...
            secondLocalKey='id',         # Local key on the cars table...
        )
```

The keys also let a through relationship run the other way along a chain. A post's author profile goes from `posts.user_id` to `users.id` to `profiles.user_id`:

```python
class Post(Model):
    def authorProfile(this):
        return this.hasOneThrough('Profile', 'User', firstKey='id', localKey='user_id')
```

<a name="has-many-through"></a>
### Has Many Through

A has-many-through relationship reaches distant relations through one in between. For example, a `Country` model might reach many `Post` models through `User` models. With it, you can collect every blog post written in a country:

```text
countries
    id - integer
    name - string

users
    id - integer
    country_id - integer
    name - string

posts
    id - integer
    user_id - integer
    title - string
```

```python
from venomorm import Model


class Country(Model):
    def users(this):
        return this.hasMany('User')

    # countries -> users.country_id -> posts.user_id, in one query
    def posts(this):
        return this.hasManyThrough('Post', 'User')
```

Even though the `posts` table has no `country_id` column, `country.posts` reads them all, joining through `users`:

```python
posts = Country.find(1).posts
```

`HasManyThrough` takes the same `firstKey`, `secondKey`, `localKey` and `secondLocalKey` options as `HasOneThrough`. Soft deleted in-between models are left out, and the relationship can be queried, counted and eager loaded like any other:

```python
country.posts().where('views', '>', 100).get()

Country.withCount('posts').get()
```

<a name="many-to-many"></a>
## Many to Many Relationships

Many-to-many relationships are a little more involved than `HasOne` and `HasMany`. An example is a user with many roles, where the roles are shared by other users: many users may have the role "Admin".

#### Table Structure

You need three tables: `users`, `roles` and `role_user`. The name of the `role_user` table comes from the singular names of the two models, in alphabetical order, joined by an underscore. It holds the `user_id` and `role_id` columns:

```text
users
    id - integer
    name - string

roles
    id - integer
    name - string

role_user
    user_id - integer
    role_id - integer
```

#### Model Structure

Define the relationship with `belongsToMany`:

```python
from venomorm import Model


class User(Model):
    def roles(this):
        return this.belongsToMany('Role')
```

```python
from app.Models import User

user = User.find(1)

for role in user.roles:
    ...
```

```python async
from app.Models import User

user = await User.with_('roles').findAsync(1)

for role in user.roles:
    ...
```

Since every relationship is a query builder, you may constrain the query:

```python
roles = User.find(1).roles().orderBy('name').get()
```

To use another name for the intermediate table, pass `table`. You may also name the keys: `foreignPivotKey` is the pivot column that points at the model you define the relationship on, and `relatedPivotKey` the one that points at the related model. `parentKey` and `relatedKey` name the columns those keys hold, when they are not the primary keys:

```python
def roles(this):
    return this.belongsToMany('Role', table='role_user', foreignPivotKey='user_id', relatedPivotKey='role_id')
```

#### Defining the Inverse of the Relationship

The inverse is another `BelongsToMany`, on the related model:

```python
class Role(Model):
    def users(this):
        return this.belongsToMany('User')
```

<a name="retrieving-intermediate-table-columns"></a>
### Retrieving Intermediate Table Columns

Working with many-to-many relationships means working with the intermediate table. Each model you read through a `BelongsToMany` has a `pivot` attribute, holding its row of the intermediate table:

```python
user = User.find(1)

for role in user.roles:
    print(role.pivot.user_id)
```

By default, `pivot` holds only the two keys. If the intermediate table has more columns, list them with `withPivot`:

```python
def roles(this):
    return this.belongsToMany('Role').withPivot('active', 'created_by')
```

If you want VenomORM to maintain `created_at` and `updated_at` timestamps on the intermediate table, call `withTimestamps`. They are set when a row is attached, and read back into `pivot`:

```python
class Post(Model):
    def categories(this):
        return this.belongsToMany('Category').withPivot('featured').withTimestamps()
```

```python
for category in post.categories:
    category.pivot.featured
    category.pivot.created_at
```

`pivot.toDict()` returns the whole row as a `dict`, and a model's `toDict()` includes its pivot under the `pivot` key.

<a name="filtering-queries-via-intermediate-table-columns"></a>
### Filtering Queries via Intermediate Table Columns

The intermediate table is joined into the relationship query, so you may filter and order by its columns by naming them with the table:

```python
featured = post.categories().where('category_post.featured', True).get()

recent = user.roles().orderBy('role_user.created_at', 'desc').get()
```

The `wherePivot` family names the intermediate table for you. These methods work on the relationship object, and inside the relationship's definition, where they apply every time the relationship is used:

```python
def admins(this):
    return this.belongsToMany('Member', table='club_member').wherePivot('role', 'admin')
```

```python
club.members().wherePivot('active', True).get()

club.members().wherePivotIn('role', ['admin', 'owner']).get()

club.members().wherePivotNotIn('role', ['guest']).get()

club.members().wherePivotBetween('joined', [2018, 2020]).get()

club.members().wherePivotNotBetween('joined', [2018, 2020]).get()

club.members().wherePivotNull('expired_at').get()

club.members().wherePivotNotNull('expired_at').get()
```

Each has an `or` form, joined with `or`: `orWherePivot`, `orWherePivotIn`, `orWherePivotNotIn`, `orWherePivotBetween`, `orWherePivotNotBetween`, `orWherePivotNull` and `orWherePivotNotNull`.

`withPivotValue` filters by a pivot column, and also writes that value into every row you `attach` through the relationship:

```python
class Club(Model):
    def founders(this):
        return this.belongsToMany('Member').withPivot('role').withPivotValue('role', 'founder')


club.founders().attach(memberId)   # the new row has role = 'founder'
```

You may pass a `dict` to give several columns at once: `withPivotValue({'role': 'founder', 'active': True})`.

<a name="ordering-queries-via-intermediate-table-columns"></a>
### Ordering Queries via Intermediate Table Columns

`orderByPivot` orders the results by a column of the intermediate table. The direction defaults to `asc`:

```python
def badges(this):
    return this.belongsToMany('Badge').withPivot('awarded_at').orderByPivot('awarded_at', 'desc')
```

<a name="defining-custom-intermediate-table-models"></a>
### Defining Custom Intermediate Table Models

By default, each row of the intermediate table is a `Pivot` object, which only holds the columns. To give the rows behaviour of their own, name a class with `using`. The class may be a subclass of `Pivot`, which is built with the row's `dict`, or a subclass of `Model`:

```python
from venomorm import Model


class Membership(Model):
    casts = {'active': 'bool'}

    def isAdmin(this):
        return this.role == 'admin'


class Club(Model):
    def members(this):
        return this.belongsToMany('Member').withPivot('role', 'active').using(Membership)
```

```python
for member in club.members:
    member.pivot.isAdmin()
    member.pivot.active      # True or False, from the cast
```

A `Model` subclass gets its casts, accessors and methods on the pivot row. When you `attach` through the relationship, each row is built as that model, so its `saving`, `creating`, `created` and `saved` [events](/docs/{{version}}/venomorm#events) run, and a `saving` or `creating` listener that returns `False` skips the row:

```python
Membership.creating(lambda pivot: print(pivot.role))

club.members().attach(memberId, {'role': 'coach'})
```

> [!NOTE]
> Only `attach` (and `sync`, `toggle`, `create` and `save`, which attach new rows) builds the pivot model. `detach`, `updateExistingPivot` and the updates `sync` makes to existing rows write to the table directly, without events.

<a name="customizing-the-pivot-attribute-name"></a>
### Customizing the pivot Attribute Name

The intermediate row is read from the `pivot` attribute. A name that says what the row means reads better, so `as_` renames it:

```python
class User(Model):
    def podcasts(this):
        return this.belongsToMany('Podcast').as_('subscription').withTimestamps()
```

```python
for podcast in user.podcasts:
    podcast.subscription.created_at
```

`podcast.pivot` still works and is the same object.

> [!NOTE]
> Laravel's `as()` is spelled `as_()`, because `as` is a Python keyword.

<a name="polymorphic-relationships"></a>
## Polymorphic Relationships

A polymorphic relationship lets the child model belong to more than one type of model through a single association. For example, users of your application may comment on both posts and videos. With polymorphic relationships, one `comments` table holds the comments of both.

<a name="one-to-one-polymorphic-relations"></a>
### One to One (Polymorphic)

#### Table Structure

A one-to-one polymorphic relation is like a one-to-one relation, except the child can belong to more than one type of model. A blog `Post` and a `User` may each have one `Image`:

```text
posts
    id - integer
    name - string

users
    id - integer
    name - string

images
    id - integer
    url - string
    imageable_id - integer
    imageable_type - string
```

`imageable_id` holds the id of the post or user, and `imageable_type` holds which kind of model it is. The schema builder's `morphs('imageable')` adds both columns.

#### Model Structure

```python
from venomorm import Model


class Image(Model):
    def imageable(this):
        return this.morphTo()


class Post(Model):
    def cover(this):
        return this.morphOne('Image', 'imageable')


class User(Model):
    def avatar(this):
        return this.morphOne('Image', 'imageable')
```

`MorphOne` takes the related model and the morph name of its columns. `morphTo` uses the name of its method as the morph name, so `def imageable(this): return this.morphTo()` reads `imageable_id` and `imageable_type`.

#### Retrieving the Relationship

Read the relationships as attributes:

```python
image = Post.find(1).cover

imageable = Image.find(1).imageable   # a Post or a User
```

`imageable` returns whichever model `imageable_type` names.

#### Key Conventions

To name the columns yourself, pass `type` and `id`, and `name` for `MorphTo`'s morph name when the method is called something else:

```python
class Image(Model):
    def owner(this):
        return this.morphTo(name='imageable')

    # or, with columns that do not follow the convention
    def subject(this):
        return this.morphTo(type='subject_kind', id='subject_key')
```

<a name="one-to-many-polymorphic-relations"></a>
### One to Many (Polymorphic)

#### Table Structure

A one-to-many polymorphic relation is like a one-to-many relation, except the child can belong to more than one type of model. Users may comment on posts and on videos, and a single `comments` table holds them all:

```text
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_id - integer
    commentable_type - string
```

#### Model Structure

```python
from venomorm import Model


class Comment(Model):
    def commentable(this):
        return this.morphTo()


class Post(Model):
    def comments(this):
        return this.morphMany('Comment', 'commentable')


class Video(Model):
    def comments(this):
        return this.morphMany('Comment', 'commentable')
```

#### Retrieving the Relationship

```python
for comment in Post.find(1).comments:
    ...

commentable = Comment.find(1).commentable   # a Post or a Video
```

A post and a video with the same id never see each other's comments, because the query also matches `commentable_type`.

<a name="one-of-many-polymorphic-relations"></a>
### One of Many (Polymorphic)

`MorphOne` takes `latestOfMany`, `oldestOfMany` and `ofMany` too:

```python
class Post(Model):
    def latestComment(this):
        return this.morphOne('Comment', 'commentable').latestOfMany()

    def oldestComment(this):
        return this.morphOne('Comment', 'commentable').oldestOfMany()
```

<a name="many-to-many-polymorphic-relations"></a>
### Many to Many (Polymorphic)

#### Table Structure

Many-to-many polymorphic relations are a little more complicated. A `Post` and a `Video` may share the same tags. A many-to-many polymorphic relation uses one table of unique tags, and one intermediate table for posts and videos alike:

```text
posts
    id - integer
    name - string

videos
    id - integer
    name - string

tags
    id - integer
    name - string

taggables
    tag_id - integer
    taggable_id - integer
    taggable_type - string
```

#### Model Structure

Each model that can be tagged defines a `morphToMany` relationship. Its arguments are the related model and the morph name, and the intermediate table is the plural of the morph name, `taggables`:

```python
from venomorm import Model


class Post(Model):
    def tags(this):
        return this.morphToMany('Tag', 'taggable')


class Video(Model):
    def tags(this):
        return this.morphToMany('Tag', 'taggable')
```

#### Defining the Inverse of the Relationship

On the `Tag` model, define a `morphedByMany` relationship for each kind of parent:

```python
from venomorm import Model


class Tag(Model):
    def posts(this):
        return this.morphedByMany('Post', 'taggable')

    def videos(this):
        return this.morphedByMany('Video', 'taggable')
```

#### Retrieving the Relationship

```python
for tag in Post.find(1).tags:
    ...

tag = Tag.find(1)

for post in tag.posts:
    ...

for video in tag.videos:
    ...
```

Both sides take `table`, `foreignPivotKey` and `relatedPivotKey` when your intermediate table does not follow the conventions, and `withPivot` and `withTimestamps` as `BelongsToMany` does. `attach`, `detach`, `sync` and `toggle` work as they do on a [many-to-many relationship](#updating-many-to-many-relationships), and write the `taggable_type` column for you.

<a name="custom-polymorphic-types"></a>
### Custom Polymorphic Types

By default, VenomORM stores the class name of the related model in the `*_type` column: `Post` or `Video`. You may prefer short names that are not tied to your class names, so renaming a class never breaks the rows that point at it. Register a morph map with `Relation.morphMap`, in the `boot` method of your `AppServiceProvider`:

```python
from venom import ServiceProvider, public
from venomorm import Relation


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Relation.morphMap({
            'post': 'Post',
            'user': 'User',
            'video': 'Video',
        })
```

The values may be model classes or their names. Calling `morphMap` again merges the new names in; pass `merge=False` to replace the map. With no arguments it returns the current map.

`Post.getMorphClass()` returns the value stored for a model, and `Relation.getMorphedModel('post')` returns the model class a stored value names.

> [!WARNING]
> Adding a morph map to an application that already has rows changes the value new rows store. Update the existing `*_type` values in your tables to the new names at the same time.

<a name="querying-relations"></a>
## Querying Relations

Since every relationship is a query builder, you may keep adding constraints to it before you run the query. For example, a user's active posts:

```python
user = User.find(1)

user.posts().where('active', 1).get()
```

```python async
user = await User.findAsync(1)

await user.posts().where('active', 1).getAsync()
```

Model [scopes](/docs/{{version}}/venomorm#query-scopes) of the related model work on relationship queries too:

```python
user.posts().published().latest().get()
```

#### Chaining `orWhere` Clauses After Relationships

Be careful when you chain `orWhere` onto a relationship. The relationship's own constraint is a plain `where`, so an `orWhere` escapes it:

```python
user.posts() \
    .where('active', 1) \
    .orWhere('votes', '>=', 100) \
    .get()
```

```sql
select * from "posts" where "posts"."user_id" = ? and "posts"."user_id" is not null and "active" = ? or "votes" >= ?
```

That query returns any post with 100 votes, whoever wrote it. Group the conditions in a [logical group](/docs/{{version}}/queries#logical-grouping) instead:

```python
user.posts() \
    .where(lambda query: query.where('active', 1).orWhere('votes', '>=', 100)) \
    .get()
```

<a name="relationship-methods-vs-dynamic-properties"></a>
### Relationship Methods vs. Dynamic Properties

If you do not need to add constraints, read the relationship as an attribute:

```python
for post in User.find(1).posts:
    ...
```

Attribute reads are lazy: the data is only loaded when you first read it. That is convenient, but it runs one query per model when you read a relationship inside a loop. [Eager loading](#eager-loading) loads it up front for every model at once.

<a name="querying-relationship-existence"></a>
### Querying Relationship Existence

When you retrieve models, you may want to limit the results to models that have a relationship. For example, every blog post that has at least one comment:

```python
from app.Models import Post

# Retrieve all posts that have at least one comment...
posts = Post.has('comments').get()
```

```python async
from app.Models import Post

# Retrieve all posts that have at least one comment...
posts = await Post.has('comments').getAsync()
```

You may also give an operator and a count:

```python
# Retrieve all posts that have three or more comments...
posts = Post.has('comments', '>=', 3).get()
```

`whereHas` adds constraints to the relationship query, such as the content of the comments. The callback receives the related model's query, so its scopes are available:

```python
# Retrieve posts with at least one comment containing words like code%...
posts = Post.whereHas('comments', lambda query: query.where('content', 'like', 'code%')).get()

# Retrieve posts with at least ten comments containing words like code%...
posts = Post.whereHas('comments', lambda query: query.where('content', 'like', 'code%'), '>=', 10).get()
```

```python async
# Retrieve posts with at least one comment containing words like code%...
posts = await Post.whereHas('comments', lambda query: query.where('content', 'like', 'code%')).getAsync()

# Retrieve posts with at least ten comments containing words like code%...
posts = await Post.whereHas('comments', lambda query: query.where('content', 'like', 'code%'), '>=', 10).getAsync()
```

Nested relationships may be named with dot notation. This retrieves every post that has at least one comment that has at least one image:

```python
posts = Post.has('comments.images').get()
```

With a dotted name, the operator, the count and the `whereHas` callback apply to the last relationship in the chain:

```python
# Users with a post that has three or more comments...
users = User.has('posts.comments', '>=', 3).get()

# Users with a post that has an approved comment...
users = User.whereHas('posts.comments', lambda query: query.where('approved', True)).get()
```

`orHas` and `orWhereHas` join the condition with `or`:

```python
posts = Post.where('pinned', True).orWhereHas('comments', lambda query: query.where('votes', '>=', 10)).get()
```

#### Inline Relationship Existence Queries

For a single `where` on the relationship, `whereRelation` is shorter:

```python
posts = Post.whereRelation('comments', 'is_approved', False).get()

popular = Post.whereRelation('comments', 'votes', '>=', 10).get()
```

`orWhereRelation` joins the condition with `or`, and `whereRelation` takes dotted names as `whereHas` does:

```python
posts = Post.where('title', 'Quiet').orWhereRelation('comments', 'body', 'hello').get()

users = User.whereRelation('posts.comments', 'approved', True).get()
```

> [!NOTE]
> A `MorphTo` cannot be used with `has`, `whereHas` or `withCount`, because its rows may point at any table, and VenomORM raises a `NotImplementedError` if you try. Use [`whereHasMorph`](#querying-morph-to-relationships) instead.

<a name="querying-relationship-absence"></a>
### Querying Relationship Absence

To retrieve models that do not have a relationship, use `doesntHave`. For example, every post without comments:

```python
posts = Post.doesntHave('comments').get()
```

`whereDoesntHave` adds constraints to the relationship query:

```python
posts = Post.whereDoesntHave('comments', lambda query: query.where('content', 'like', 'code%')).get()
```

Dot notation works here too. This retrieves every post that has no comment written by a banned user, and posts with no comments at all:

```python
posts = Post.whereDoesntHave('comments.author', lambda query: query.where('banned', True)).get()
```

`orDoesntHave` and `orWhereDoesntHave` join the condition with `or`. For a single `where`, `whereDoesntHaveRelation` is shorter:

```python
posts = Post.whereDoesntHaveRelation('comments', 'is_approved', False).get()
```

<a name="querying-belongs-to-relationships"></a>
### Querying Belongs To and Many to Many Relationships

To find the models that belong to a model you have, you could write the foreign key condition yourself:

```python
posts = Post.where('user_id', user.id).get()
```

`whereBelongsTo` writes it for you. It finds the `BelongsTo` relationship that points at the model's class, and reads the foreign key and owner key from it:

```python
posts = Post.whereBelongsTo(user).get()
```

You may also pass a list or collection of models. They give a `where in`:

```python
users = User.where('vip', True).get()

posts = Post.whereBelongsTo(users).get()
```

When a model has more than one `BelongsTo` to the same class, name the relationship as the second argument. `orWhereBelongsTo` joins the condition with `or`:

```python
posts = Post.whereBelongsTo(user, 'author').get()
```

`whereAttachedTo` does the same for a many-to-many relationship: it retrieves the models attached to the given model, or to any of a list of them, through the intermediate table. Name the relationship as the second argument when there is more than one to that class:

```python
posts = Post.whereAttachedTo(tag).get()

posts = Post.whereAttachedTo(Tag.where('featured', True).get(), 'tags').get()
```

<a name="querying-morph-to-relationships"></a>
### Querying Morph To Relationships

To query the existence of a `MorphTo` relationship, use `whereHasMorph` and `whereDoesntHaveMorph`. They take the relationship name, the related models to look in, and an optional callback that receives each related model's query:

```python
from app.Models import Comment, Post, Video

# Retrieve comments on posts or videos with a title like code%...
comments = Comment.whereHasMorph(
    'commentable',
    [Post, Video],
    lambda query: query.where('title', 'like', 'code%'),
).get()

# Retrieve comments that are not on a post titled like code%...
comments = Comment.whereDoesntHaveMorph(
    'commentable',
    Post,
    lambda query: query.where('title', 'like', 'code%'),
).get()
```

The types may be model classes, a single class, or the values stored in the `*_type` column, such as the names of your [morph map](#custom-polymorphic-types).

To build the constraint per type, give the callback a second parameter. It receives the model class being queried:

```python
comments = Comment.whereHasMorph(
    'commentable',
    [Post, Video],
    lambda query, type: query.where('title', 'like', 'code%') if type is Post else query.where('name', 'like', 'code%'),
).get()
```

Pass `'*'` instead of a list to query every type that appears in the `*_type` column. VenomORM reads the distinct types with an extra query first:

```python
comments = Comment.whereHasMorph('commentable', '*', lambda query: query.where('title', 'like', 'foo%')).get()
```

`whereHasMorph` also takes an operator and a count after the callback, as `whereHas` does. `hasMorph` and `doesntHaveMorph` take no callback, and `orWhereHasMorph` and `orWhereDoesntHaveMorph` join the condition with `or`.

For a single `where`, use `whereMorphRelation`, or `orWhereMorphRelation`:

```python
comments = Comment.whereMorphRelation('commentable', [Post, Video], 'title', 'like', 'code%').get()
```

To match comments on one particular model, use `whereMorphedTo`. It compares both the `*_type` and the `*_id` column. Given a class instead of a model, it compares the type only. `whereNotMorphedTo` is the opposite, and both have `or` forms:

```python
comments = Comment.whereMorphedTo('commentable', post).get()

videoComments = Comment.whereMorphedTo('commentable', Video).get()

others = Comment.whereNotMorphedTo('commentable', post).get()
```

`whereMorphedTo` with `None` matches the rows whose `*_type` is null.

<a name="counting-related-models"></a>
## Counting Related Models

Sometimes you want to count the related models of a relationship without loading them. `withCount` adds a `{relation}_count` attribute to each model, with the relationship name in snake_case as in Laravel (`approvedComments` gives `approved_comments_count`):

```python
from app.Models import Post

posts = Post.withCount('comments').get()

for post in posts:
    print(post.comments_count)
```

```python async
from app.Models import Post

posts = await Post.withCount('comments').getAsync()

for post in posts:
    print(post.comments_count)
```

You may count several relationships, and add constraints with a `dict` of relationship names and callables. The callable receives the counting query:

```python
posts = Post.withCount('votes', {'comments': lambda query: query.where('content', 'like', 'code%')}).get()

print(posts[0].votes_count)
print(posts[0].comments_count)
```

You may also alias the count, to count the same relationship more than once. The alias is the attribute's full name:

```python
posts = Post.withCount(
    'comments',
    {'comments as pending_comments': lambda query: query.where('approved', False)},
).get()

print(posts[0].comments_count)
print(posts[0].pending_comments)
```

> [!NOTE]
> The callable of `withCount` receives the plain query builder of the count, so `where` clauses work but the related model's scopes do not. Scopes do work in `whereHas`.

`withCount` keeps working with `select` and [`paginate`](/docs/{{version}}/pagination):

```python
posts = Post.withCount('comments').orderBy('id').paginate(15)
```

#### Deferred Counting

If you already have a model, `loadCount` adds the counts afterwards:

```python
book = Book.first()

book.loadCount('genres')

book.genres_count
```

```python async
book = await Book.firstAsync()

await book.loadCountAsync('genres')

book.genres_count
```

See [Aggregating Models Already Retrieved](#aggregating-models-already-retrieved) for the other aggregates, and for loading counts onto a whole collection.

<a name="other-aggregate-functions"></a>
### Other Aggregate Functions

Besides `withCount`, VenomORM has `withMin`, `withMax`, `withAvg`, `withSum` and `withExists`. Each adds a `{relation}_{function}_{column}` attribute to the results:

```python
posts = Post.withSum('comments', 'votes').get()

for post in posts:
    print(post.comments_sum_votes)
```

```python
users = User.withSum('posts', 'views')     .withAvg('posts', 'views')     .withMin('posts', 'views')     .withMax('posts', 'views')     .get()

users[0].posts_avg_views
users[0].posts_max_views
```

A model with no related rows gets `None` for these attributes, as the database's `sum` and `max` return. To use another name, alias the relationship, and to add constraints, pass a `dict` as `withCount` takes:

```python
users = User.withSum({'posts as popular_views': lambda query: query.where('views', '>', 15)}, 'views').get()

users[0].popular_views
```

`withExists` adds a `{relation}_exists` attribute that is `True` or `False`:

```python
users = User.withExists('posts').get()

users[0].posts_exists   # True
```

All of these are built on `withAggregate`, which takes the relationship, the column and the aggregate function:

```python
users = User.withAggregate('posts', 'views', 'sum').get()   # posts_sum_views
```

Like `withCount`, these methods keep the model's own columns when you call `select` first, and constraints written in the relationship's definition apply to them.

<a name="aggregating-models-already-retrieved"></a>
### Aggregating Models Already Retrieved

When you already have a model, the `load` forms add an aggregate afterwards: `loadCount`, `loadSum`, `loadAvg`, `loadMin`, `loadMax`, `loadExists` and `loadAggregate`. They take the same arguments as the `with` forms:

```python
user = User.find(1)

user.loadSum('posts', 'views').loadCount('posts').loadExists('posts')

user.posts_sum_views
user.posts_count
```

```python async
user = await User.findAsync(1)

await user.loadSumAsync('posts', 'views')
await user.loadCountAsync('posts')
await user.loadExistsAsync('posts')

user.posts_sum_views
user.posts_count
```

The same methods work on a [collection of models](/docs/{{version}}/venomorm-collections). They run one query for the whole collection, however many models it holds:

```python
posts = Post.orderBy('id').get().loadCount('comments')

posts.pluck('comments_count')
```

<a name="eager-loading"></a>
## Eager Loading

When you read a relationship as an attribute, it is "lazy loaded": the data is not loaded until you first read it. VenomORM can "eager load" relationships when you query the parent model instead. Eager loading solves the "N + 1" query problem. Take a `Book` that belongs to an `Author`:

```python
class Book(Model):
    def author(this):
        return this.belongsTo('Author')
```

Now retrieve all books and their authors:

```python
from app.Models import Book

books = Book.all()

for book in books:
    print(book.author.name)
```

This loop runs one query for the books, then one more query per book for its author. With 25 books, that is 26 queries.

Eager loading cuts it down to two. Name the relationships to eager load with `with_`:

```python
books = Book.with_('author').get()

for book in books:
    print(book.author.name)
```

```python async
books = await Book.with_('author').getAsync()

for book in books:
    print(book.author.name)
```

```sql
select * from "books"

select * from "authors" where "authors"."id" in (?, ?, ?, ?, ?)
```

> [!NOTE]
> Laravel's `with()` is spelled `with_()`, because `with` is a Python keyword. `load()` is an alias you may use on queries too.

#### Eager Loading Multiple Relationships

Pass several names to load several relationships:

```python
books = Book.with_('author', 'publisher').get()
```

#### Nested Eager Loading

To eager load a relationship's relationships, use dot syntax. For example, every book's author and every author's personal contacts:

```python
books = Book.with_('author.contacts').get()
```

Each level runs one query, whatever the number of models.

#### Nested Eager Loading `MorphTo` Relationships

A `MorphTo` is eager loaded with one query per type of related model. If an `ActivityFeed` model's `parentable` points at photos, posts and videos, `ActivityFeed.with_('parentable').get()` runs one query for the feed and one for each of the three types.

#### Eager Loading by Default

To always load some relationships with a model, list them in its `alwaysLoad` attribute. It is Laravel's `$with` property:

```python
class Book(Model):
    alwaysLoad = ['author']

    def author(this):
        return this.belongsTo('Author')

    def genre(this):
        return this.belongsTo('Genre')
```

To leave one of them out for a single query, use `without`:

```python
books = Book.without('author').get()
```

<a name="constraining-eager-loads"></a>
### Constraining Eager Loads

Sometimes you want to eager load a relationship and add constraints to its query. Pass a `dict` of relationship names and callables to `with_`:

```python
from app.Models import User

users = User.with_({'posts': lambda query: query.where('title', 'like', '%code%')}).get()
```

```python async
from app.Models import User

users = await User.with_({'posts': lambda query: query.where('title', 'like', '%code%')}).getAsync()
```

Here, only the posts whose title contains `code` are loaded. You may call other query builder methods too:

```python
users = User.with_({'posts': lambda query: query.orderBy('created_at', 'desc')}).get()
```

The constraint applies to the relationship it names. A constraint on a nested name, such as `{'posts.comments': ...}`, applies to the comments.

#### Limiting Eager Loaded Results

A `limit` or `offset` inside an eager load constraint counts per parent model, as in Laravel. This gives every user their three latest posts, not three posts in all:

```python
users = User.with_({'posts': lambda query: query.latest().limit(3)}).get()
```

```python
# The second and third comment of every post...
posts = Post.with_({'comments': lambda query: query.orderBy('id').offset(1).limit(2)}).get()
```

It works for `HasMany`, `MorphMany`, `BelongsToMany`, `MorphToMany`, `HasManyThrough` and `HasOneThrough`. VenomORM numbers each parent's rows with a `row_number()` window function and keeps the slice you asked for, so the database must support window functions: SQLite 3.25 or later, MySQL 8.0 or later, or PostgreSQL.

<a name="constraining-eager-loads-with-relationship-existence"></a>
### Constraining Eager Loads With Relationship Existence

Sometimes you want to filter by a relationship and also load it with the same conditions. For example, the users who have a featured post, with only their featured posts loaded. `withWhereHas` does both in one call:

```python
users = User.withWhereHas('posts', lambda query: query.where('featured', True)).get()
```

It is `whereHas` followed by `with_`, with the callback used for both. It takes an operator and a count after the callback, as `whereHas` does.

<a name="lazy-eager-loading"></a>
### Lazy Eager Loading

Sometimes you need to eager load a relationship after the parent model has been retrieved, for example when you decide on it later:

```python
book = Book.first()

if someCondition:
    book.load('author', 'publisher')
```

```python async
book = await Book.firstAsync()

if someCondition:
    await book.loadAsync('author', 'publisher')
```

`load` takes constraints as `with_` does:

```python
author.load({'books': lambda query: query.orderBy('published_date', 'asc')})
```

To load a relationship only when it is not loaded yet, use `loadMissing`:

```python
book.loadMissing('author')
```

A collection of models has `load` and `loadMissing` too, and loads the relationship for every model in one query:

```python
books = Book.where('year', 2026).get()

books.load('author')
```

```python async
books = await Book.where('year', 2026).getAsync()

await books.loadAsync('author')
```

#### Nested Lazy Eager Loading and `MorphTo`

The models a `MorphTo` points at are of several classes, and each class may need different relationships. `loadMorph` on a collection takes the `MorphTo` name and a `dict` of classes (or class names) and the relationships to load for that class:

```python
activities = ActivityFeed.with_('parentable').get()

activities.loadMorph('parentable', {
    Event: ['calendar'],
    Photo: ['tags'],
    Post: ['author'],
})
```

```python async
activities = await ActivityFeed.with_('parentable').getAsync()

await activities.loadMorphAsync('parentable', {
    Event: ['calendar'],
    Photo: ['tags'],
    Post: ['author'],
})
```

Eager load the `MorphTo` itself first, as above. `loadMorph` reads it from each model, so a relationship that is not loaded yet is lazy loaded one model at a time.

To eager load a relationship onto a collection of models you already have, you may also hand the collection to a query's `eagerLoadRelations`:

```python
books = Book.where('year', 2026).get()

Book.with_('author').eagerLoadRelations(books)
```

<a name="inserting-and-updating-related-models"></a>
## Inserting and Updating Related Models

<a name="the-save-method"></a>
### The save Method

VenomORM has convenient methods for adding new models to relationships. You may need to add a new comment to a post. Instead of setting the `post_id` attribute yourself, `save` on the relationship sets it for you:

```python
from app.Models import Comment, Post

comment = Comment({'message': 'A new comment.'})

post = Post.find(1)

post.comments().save(comment)
```

```python async
from app.Models import Comment, Post

comment = Comment({'message': 'A new comment.'})

post = await Post.findAsync(1)

await post.comments().saveAsync(comment)
```

To save several related models, use `saveMany`:

```python
post = Post.find(1)

post.comments().saveMany([
    Comment({'message': 'A new comment.'}),
    Comment({'message': 'Another new comment.'}),
])
```

The relationship forgets its cached results when you call it, so the next `post.comments` includes the new comments.

<a name="the-create-method"></a>
### The create Method

`create` takes a `dict` of attributes, creates the model, sets the foreign key, and inserts it. It returns the new model. `createMany` creates several:

```python
post = Post.find(1)

comment = post.comments().create({
    'message': 'A new comment.',
})

post.comments().createMany([
    {'message': 'A new comment.'},
    {'message': 'Another new comment.'},
])
```

```python async
post = await Post.findAsync(1)

comment = await post.comments().createAsync({
    'message': 'A new comment.',
})

await post.comments().createManyAsync([
    {'message': 'A new comment.'},
    {'message': 'Another new comment.'},
])
```

`make` builds the related model with its foreign key set, without saving it. `firstOrCreate` and `updateOrCreate` look for a related model first:

```python
draft = post.comments().make({'message': 'Not yet'})

comment = post.comments().firstOrCreate({'message': 'Welcome!'})

comment = post.comments().updateOrCreate({'kind': 'pinned'}, {'message': 'Read the rules'})
```

These methods work on `HasOne`, `HasMany`, `MorphOne` and `MorphMany`. For the polymorphic ones, the `*_type` column is filled in too.

> [!NOTE]
> Before you use `create`, read the [mass assignment](/docs/{{version}}/venomorm#mass-assignment) documentation: the attributes you pass must be fillable.

<a name="updating-belongs-to-relationships"></a>
### Belongs To Relationships

To assign a child model to a new parent, use `associate` on the `BelongsTo`. It sets the foreign key on the child, and the parent becomes the loaded relationship. Save the child afterwards:

```python
from app.Models import Account

account = Account.find(10)

user.relation('account').associate(account)

user.save()
```

```python async
from app.Models import Account

account = await Account.findAsync(10)

user.relation('account').associate(account)

await user.saveAsync()
```

To remove the parent, use `dissociate`. It sets the foreign key to `None`:

```python
user.relation('account').dissociate()

user.save()
```

A `MorphTo` has `associate` and `dissociate` too, and they set both the `*_id` and the `*_type` columns:

```python
note.relation('noteable').associate(video)

note.save()
```

<a name="updating-many-to-many-relationships"></a>
### Many to Many Relationships

#### Attaching / Detaching

VenomORM also makes many-to-many relationships easy to change. Say a user can have many roles and a role many users. To give a user a role, `attach` inserts a row into the intermediate table:

```python
from app.Models import User

user = User.find(1)

user.roles().attach(roleId)
```

```python async
from app.Models import User

user = await User.findAsync(1)

await user.roles().attachAsync(roleId)
```

You may pass a model, a list of ids or models, and a `dict` of extra columns for the intermediate table:

```python
user.roles().attach(role)

user.roles().attach([1, 2, 3])

user.roles().attach(roleId, {'expires': expires})
```

To give each row its own extra columns, pass a `dict` of ids and their columns:

```python
user.roles().attach({
    1: {'expires': expires},
    2: {'expires': expires},
})
```

To remove a role, `detach` deletes the matching rows of the intermediate table. The models themselves stay in the database. With no argument, it detaches every related model. It returns the number of rows removed:

```python
# Detach a single role from the user...
user.roles().detach(roleId)

# Detach all roles from the user...
user.roles().detach()
```

```python async
# Detach a single role from the user...
await user.roles().detachAsync(roleId)

# Detach all roles from the user...
await user.roles().detachAsync()
```

#### Syncing Associations

`sync` builds the associations from a list of ids. Any id not in the list is detached, so afterwards only the listed ids are attached:

```python
user.roles().sync([1, 2, 3])
```

```python async
await user.roles().syncAsync([1, 2, 3])
```

You may pass extra intermediate columns with the ids. Ids that are attached already have their row updated with the columns:

```python
user.roles().sync({1: {'expires': True}, 2: {}, 3: {}})
```

`sync` returns what it changed, as a `dict` with `attached`, `detached` and `updated` lists of ids:

```python
changes = user.roles().sync([1, 2, 3])

changes['attached']   # [3]
changes['detached']   # [4]
```

If you do not want to detach the ids that are missing from the list, use `syncWithoutDetaching`:

```python
user.roles().syncWithoutDetaching([1, 2, 3])
```

To give every id the same intermediate columns, use `syncWithPivotValues`. Pass `detaching=False` to keep the ids missing from the list:

```python
user.roles().syncWithPivotValues([1, 2, 3], {'active': True})
```

```python async
await user.roles().syncWithPivotValuesAsync([1, 2, 3], {'active': True})
```

#### Toggling Associations

`toggle` flips the attachment of each id: attached ids are detached, and the others are attached. It returns the `attached` and `detached` lists:

```python
user.roles().toggle([1, 2, 3])
```

#### Updating a Record on the Intermediate Table

To update an existing row of the intermediate table, use `updateExistingPivot`. It takes the related id and the columns to change:

```python
user = User.find(1)

user.roles().updateExistingPivot(roleId, {
    'active': False,
})
```

```python async
user = await User.findAsync(1)

await user.roles().updateExistingPivotAsync(roleId, {
    'active': False,
})
```

#### Creating and Saving Through a Many to Many

`create` on a many-to-many relationship creates the related model and attaches it, and `save` saves a model and attaches it. Both take extra intermediate columns as their second argument:

```python
role = user.roles().create({'name': 'Editor'}, {'expires': expires})

user.roles().save(role, {'expires': expires})
```

```python async
role = await user.roles().createAsync({'name': 'Editor'}, {'expires': expires})

await user.roles().saveAsync(role, {'expires': expires})
```

<a name="working-with-loaded-relationships"></a>
## Working With Loaded Relationships

A model keeps the relationships it has loaded. A few methods let you look at them:

```python
post.relationLoaded('comments')   # True once post.comments was read or eager loaded

post.getRelations()               # {'comments': Collection([...])}

post.unsetRelation('comments')    # forget it, so the next read queries again

post.setRelation('comments', Collection([...]))
```

Loaded relationships are included when the model is [serialized](/docs/{{version}}/venomorm-serialization).
