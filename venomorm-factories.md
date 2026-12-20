# VenomORM: Factories

- [Introduction](#introduction)
- [Defining Model Factories](#defining-model-factories)
    - [Generating Factories](#generating-factories)
    - [Factory States](#factory-states)
    - [Factory Callbacks](#factory-callbacks)
- [Creating Models Using Factories](#creating-models-using-factories)
    - [Instantiating Models](#instantiating-models)
    - [Persisting Models](#persisting-models)
    - [Sequences](#sequences)
- [Factory Relationships](#factory-relationships)
    - [Has Many Relationships](#has-many-relationships)
    - [Belongs To Relationships](#belongs-to-relationships)
    - [Many to Many Relationships](#many-to-many-relationships)
    - [Polymorphic Relationships](#polymorphic-relationships)
    - [Defining Relationships Within Factories](#defining-relationships-within-factories)
- [Fake Data](#fake-data)

<a name="introduction"></a>
## Introduction

When testing your application or seeding your database, you may need to insert a few records. Instead of spelling out every column by hand, VenomORM lets you define a set of default attributes for each of your [models](/docs/{{version}}/venomorm) with a model factory.

To see an example, look at the `database/factories/UserFactory.py` file of a new application:

```python
from venom import Hash
from venomorm import Factory, fake


class UserFactory(Factory):
    def definition(this) -> dict:
        """Define the model's default state."""
        return {
            'name': fake().name(),
            'email': fake().unique().safeEmail(),
            'password': Hash.make('password'),
        }

    def unverified(this) -> 'UserFactory':
        """Indicate that the model's email address should be unverified."""
        return this.state({'email_verified_at': None})
```

In their most basic form, factories are classes that extend `venomorm.Factory` and define a `definition` method. It returns the default attribute values to use when a model is created with the factory.

The `fake()` helper gives you a generator of random data, such as names, emails and sentences, for testing and seeding. See [Fake Data](#fake-data).

<a name="defining-model-factories"></a>
## Defining Model Factories

<a name="generating-factories"></a>
### Generating Factories

To create a factory, use the `make:factory` command:

```shell
venom make:factory PostFactory
```

The new factory is written to the `database/factories` folder. Pass `--model` to name the model it builds, or generate the factory together with its model with `venom make:model Post --factory`.

> [!NOTE]
> Outside a Venom app, the `venomorm` command that comes with VenomORM has the same generators: `venomorm make:factory PostFactory --model=Post`. See [Generating Factories](/docs/{{version}}/venomorm-standalone#generating-factories).

<a name="model-and-factory-discovery-conventions"></a>
#### Model and Factory Discovery Conventions

Once you have defined a factory, use the `factory` class method that the `HasFactory` mixin gives your model to get a factory instance for it:

```python
from venomorm import HasFactory, Model


class Post(HasFactory, Model):
    pass
```

`HasFactory` looks for the `PostFactory` class in `database/factories/PostFactory.py`, matching the model's class name. A factory finds its model the other way: `PostFactory` builds the `Post` model from `app.Models`, or the class named by its `model` attribute:

```python
from venomorm import Factory
from app.Models import Post


class PostFactory(Factory):
    model = Post
```

If a model's factory lives elsewhere, override the model's `newFactory` class method and return the factory:

```python
from database.factories.Blog.ArticleFactory import ArticleFactory


class Post(HasFactory, Model):
    @classmethod
    def newFactory(cls):
        return ArticleFactory.new()
```

`PostFactory.new()` creates a factory directly, without going through the model, and `PostFactory.times(3)` creates one with a count.

In a Venom app whose factories or models live elsewhere, set the `factories` and `models` lines of [`[tool.venom.paths]`](/docs/{{version}}/structure#moving-folders) and both lookups follow them. Anywhere else, tell `Factory` where to look, as with Laravel's `Factory::useNamespace()`:

```python
from venomorm import Factory

Factory.useNamespace('db.factories')      # PostFactory is db.factories.PostFactory
Factory.useModelNamespace('src.models')   # PostFactory builds src.models.Post
```

The models namespace can be a package with one module per model, as `app/Models/Post.py`, or a single module that holds them all, as `models.py`. For a naming scheme of your own, replace the guessing with a callback. Each callback returns a class, or the dotted path of one:

```python
Factory.guessFactoryNamesUsing(lambda modelName: f'db.factories.{modelName}Factory.{modelName}Factory')
Factory.guessModelNamesUsing(lambda factory: f'src.models.{type(factory).__name__.removesuffix("Factory")}')
```

<a name="factory-states"></a>
### Factory States

State methods define changes you can apply to your factories in any combination. For example, a `UserFactory` might have a `suspended` state that changes one of its default attributes.

State methods usually call the factory's `state` method. It takes a `dict` of attributes, or a callable that receives the attributes defined so far and returns the ones to change:

```python
from venomorm import Factory


class UserFactory(Factory):
    def suspended(this) -> 'UserFactory':
        """Indicate that the user is suspended."""
        return this.state(lambda attributes: {
            'account_status': 'suspended',
        })
```

Factory methods return a new factory each time, so the original factory is never changed and you may keep a factory around to build from.

#### "Trashed" State

If your model can be [soft deleted](/docs/{{version}}/venomorm#soft-deleting), the built-in `trashed` state makes the created model soft deleted:

```python
user = User.factory().trashed().create()
```

<a name="factory-callbacks"></a>
### Factory Callbacks

Factory callbacks are registered with `afterMaking` and `afterCreating`, and let you run extra code after a model is made or created. Register them in the factory's `configure` method, which VenomORM calls when the factory is created:

```python
from venomorm import Factory


class UserFactory(Factory):
    def configure(this) -> 'UserFactory':
        """Configure the model factory."""
        return this.afterMaking(lambda user: ...).afterCreating(lambda user: ...)
```

You may also register callbacks in state methods, to run extra code that belongs to one state:

```python
def suspended(this) -> 'UserFactory':
    return this.state({'account_status': 'suspended'}) \
        .afterMaking(lambda user: ...) \
        .afterCreating(lambda user: ...)
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

`afterCreating` callbacks run after the model is saved and after its [related models](#factory-relationships) are created.

<a name="creating-models-using-factories"></a>
## Creating Models Using Factories

<a name="instantiating-models"></a>
### Instantiating Models

Once you have defined your factories, use the `factory` class method of your model to get a factory for it. Let's look at a few examples of creating models. First, `make` builds models without saving them to the database:

```python
from app.Models import User

user = User.factory().make()
```

You may build a [collection](/docs/{{version}}/venomorm-collections) of many models with `count`:

```python
users = User.factory().count(3).make()
```

`User.factory(3)` is the short form of a factory with a count, and `User.factory({'name': 'Ada'})` of one with a state. `makeOne` always returns a single model, whatever the count.

#### Applying States

You may apply any of your [states](#factory-states) to the models. To apply several, chain the state methods:

```python
users = User.factory().count(5).suspended().make()
```

#### Overriding Attributes

To override some default values of your models, pass a `dict` to `make`. Only the given attributes are replaced, and the rest keep the values from the factory:

```python
user = User.factory().make({
    'name': 'Abigail Otwell',
})
```

Alternatively, call `state` on the factory, or `set` for a single attribute:

```python
user = User.factory().state({
    'name': 'Abigail Otwell',
}).make()

user = User.factory().set('name', 'Abigail Otwell').make()
```

> [!NOTE]
> [Mass assignment protection](/docs/{{version}}/venomorm#mass-assignment) is skipped when models are created with factories, so a factory may set any column.

#### Raw Attributes

`raw` returns the attributes a factory would use, as a `dict`, without making a model. With a count, it returns a list of dicts:

```python
attributes = User.factory().raw()

rows = User.factory().count(3).raw()
```

<a name="persisting-models"></a>
### Persisting Models

`create` builds models and saves them to the database with the model's `save`:

```python
from app.Models import User

# Create a single User instance...
user = User.factory().create()

# Create three User instances...
users = User.factory().count(3).create()
```

You may override the factory's default attributes by passing a `dict` to `create`:

```python
user = User.factory().create({
    'name': 'Abigail',
})
```

`createOne` always creates a single model, and `createMany` creates one model per `dict` you pass, or the number of models you give:

```python
users = User.factory().createMany([
    {'name': 'Taylor'},
    {'name': 'Abigail'},
])

users = User.factory().createMany(3)
```

`createQuietly` and `createOneQuietly` save the models without firing their [events](/docs/{{version}}/venomorm#events).

`lazy` returns a callable that creates the model only when it is called:

```python
makeUser = User.factory().lazy()

user = makeUser()
```

<a name="sequences"></a>
### Sequences

Sometimes you want to alternate the value of an attribute for each model you create. For example, alternate the `admin` column between `'Y'` and `'N'`:

```python
users = User.factory() \
    .count(10) \
    .sequence({'admin': 'Y'}, {'admin': 'N'}) \
    .create()
```

Five users get an `admin` value of `Y` and five get `N`. The values cycle, so a sequence shorter than the count starts over.

A value in a sequence may be a callable. It receives the sequence, whose `index` is the number of models made so far and whose `count` the number of values in it:

```python
users = User.factory() \
    .count(10) \
    .sequence(lambda sequence: {'name': f'Name {sequence.index}'}) \
    .create()
```

`venomorm.Sequence` is the same thing as a class, for use with `state`:

```python
from venomorm import Sequence

users = User.factory().count(10).state(Sequence(
    {'admin': 'Y'},
    {'admin': 'N'},
)).create()
```

`forEachSequence` makes one model per value, setting the count for you:

```python
users = User.factory().forEachSequence({'name': 'Taylor'}, {'name': 'Abigail'}).create()
```

#### Cross Join Sequences

`crossJoinSequence` makes every combination of the values of several lists. Set a count that covers them:

```python
users = User.factory() \
    .count(4) \
    .crossJoinSequence(
        [{'first_name': 'Thomas'}, {'first_name': 'Agent'}],
        [{'last_name': 'Anderson'}, {'last_name': 'Smith'}],
    ) \
    .make()
```

<a name="factory-relationships"></a>
## Factory Relationships

<a name="has-many-relationships"></a>
### Has Many Relationships

Next, let's build relationships with factories. Say the `User` model has a `posts` relationship, a [`HasMany`](/docs/{{version}}/venomorm-relationships#one-to-many). `has` creates a user with three posts. It takes a factory for the related models:

```python
from app.Models import Post, User

user = User.factory() \
    .has(Post.factory().count(3)) \
    .create()
```

The relationship is guessed from the related model: here, `posts` on the `User` model. To name it yourself, pass it as the second argument:

```python
user = User.factory() \
    .has(Post.factory().count(3), 'posts') \
    .create()
```

The related factory may have states of its own:

```python
user = User.factory() \
    .has(Post.factory().count(3).state({'published': False})) \
    .create()
```

#### Using Magic Methods

For convenience, you may use magic methods named after the relationship. `hasPosts` takes the count, and a state for the related models:

```python
user = User.factory().hasPosts(3).create()

user = User.factory().hasPosts(3, {'published': False}).create()
```

The related factory is found from the relationship's name, so `hasPosts` uses `PostFactory`. You may also pass a factory: `hasPosts(Post.factory().count(3))`.

<a name="belongs-to-relationships"></a>
### Belongs To Relationships

Now let's go the other way. `for_` makes models that belong to a parent. Pass the parent model, or a factory that creates it, and the name of the `BelongsTo` relationship:

```python
from app.Models import Post, User

posts = Post.factory() \
    .count(3) \
    .for_(User.factory().state({'name': 'Jessica Archer'}), 'author') \
    .create()
```

If you already have the parent, pass it:

```python
user = User.factory().create()

posts = Post.factory() \
    .count(3) \
    .for_(user, 'author') \
    .create()
```

The foreign key is read from the relationship declaration. When you leave the relationship name out, it is guessed from the parent's class, so a `User` parent sets `user_id`.

> [!NOTE]
> Laravel's method is `for()`. `for` is a Python keyword, so VenomORM spells it `for_`.

#### Using Magic Methods

A magic method named after the relationship works too. With no argument it creates the parent with its own factory:

```python
posts = Post.factory().count(3).forAuthor(user).create()

posts = Post.factory().count(3).forUser().create()
```

<a name="many-to-many-relationships"></a>
### Many to Many Relationships

Like `HasMany` relationships, many-to-many relationships use `has`, and the related models are attached through the intermediate table:

```python
from app.Models import Role, User

user = User.factory() \
    .has(Role.factory().count(3)) \
    .create()
```

#### Pivot Table Attributes

To set attributes on the intermediate rows, use `hasAttached`. It takes the related factory, a `dict` of pivot columns, and optionally the relationship's name:

```python
user = User.factory() \
    .hasAttached(Role.factory().count(3), {'active': True}) \
    .create()
```

The pivot columns may come from a callable, which receives each related model:

```python
user = User.factory() \
    .hasAttached(Role.factory().count(3), lambda role: {'name': role.name + ' Role'}, 'roles') \
    .create()
```

If you already have the models to attach, pass a list of them instead of a factory, together with the relationship's name:

```python
roles = Role.factory().count(3).create()

users = User.factory() \
    .count(3) \
    .hasAttached(roles, {'active': True}, 'roles') \
    .create()
```

<a name="polymorphic-relationships"></a>
### Polymorphic Relationships

[Polymorphic relationships](/docs/{{version}}/venomorm-relationships#polymorphic-relationships) are created with the same methods. If a `Post` model has a `MorphMany` relationship to `Comment`, both the `*_id` and the `*_type` columns are set:

```python
post = Post.factory().has(Comment.factory().count(3), 'comments').create()
```

`MorphToMany` relationships work with `has` and `hasAttached` as many-to-many relationships do:

```python
videos = Video.factory() \
    .hasAttached(Tag.factory().count(3), {'public': True}, 'tags') \
    .create()
```

<a name="defining-relationships-within-factories"></a>
### Defining Relationships Within Factories

To create a parent model inside your factory's definition, give a factory as the value of the foreign key. The parent is created first, and its key is used:

```python
from venomorm import Factory, fake
from database.factories.UserFactory import UserFactory


class PostFactory(Factory):
    def definition(this) -> dict:
        return {
            'user_id': UserFactory.new(),
            'title': fake().title(),
            'content': fake().paragraph(),
        }
```

A parent given with `for_` replaces it, so no extra user is created.

An attribute may also be a callable. It receives the other attributes, so its value can depend on them:

```python
def definition(this) -> dict:
    return {
        'user_id': UserFactory.new(),
        'user_type': lambda attributes: 'admin',
        'title': fake().title(),
    }
```

A model given as a value is replaced by its key.

<a name="fake-data"></a>
## Fake Data

`venomorm.fake()` returns the fake data generator. When the [Faker](https://faker.readthedocs.io/) package is installed, it is Faker, reached with Laravel's camel case method names as well as Faker's own snake case ones. Without Faker, it is a small built-in generator that answers the same common names:

```shell
pip install "venom-orm[faker]"
```

```python
from venomorm import fake

fake().name()
fake().safeEmail()
fake().numberBetween(1, 100)
fake().sentence(6)
fake().paragraphs(3, asText=True)
fake().randomElement(['draft', 'published'])
```

`fake('fr_FR')` returns a generator for a locale, which needs Faker. `this.faker` inside a factory is the same as `fake()`.

#### Unique and Optional Values

`unique()` returns values never returned before by the same generator, and `optional()` returns `None` (or a default you give) some of the time:

```python
fake().unique().safeEmail()

fake().optional(0.7).word()

fake().optional(0.5, 'n/a').word()
```

Venom starts every generator over for each new application, so unique values do not run out across a long test run. `fake().seed(1234)` makes the values repeatable.

#### Built-In Providers

Without Faker, the built-in generator provides: `firstName`, `lastName`, `name`, `userName`, `email`, `safeEmail`, `freeEmail`, `companyEmail`, `password`, `phoneNumber`, `e164PhoneNumber`, `title`, `word`, `words`, `sentence`, `sentences`, `paragraph`, `paragraphs`, `text`, `realText`, `slug`, `lexify`, `numerify`, `bothify`, `regexify`, `randomDigit`, `randomDigitNotNull`, `randomNumber`, `numberBetween`, `randomInt`, `randomFloat`, `pyfloat`, `boolean`, `randomElement`, `randomElements`, `randomKey`, `shuffle`, `randomLetter`, `randomAscii`, `domainWord`, `domainName`, `tld`, `url`, `ipv4`, `ipv6`, `macAddress`, `userAgent`, `imageUrl`, `uuid`, `uuid4`, `sha1`, `sha256`, `md5`, `hexColor`, `safeColorName`, `colorName`, `mimeType`, `fileExtension`, `emoji`, `city`, `country`, `countryCode`, `streetName`, `streetAddress`, `buildingNumber`, `postcode`, `address`, `latitude`, `longitude`, `timezone`, `locale`, `languageCode`, `currencyCode`, `company`, `jobTitle`, `catchPhrase`, `bs`, `ean13`, `isbn13`, `creditCardNumber`, `iban`, `swiftBicNumber`, `dateTime`, `dateTimeBetween`, `dateTimeThisYear`, `dateTimeThisMonth`, `dateTimeThisDecade`, `year`, `month`, `monthName`, `dayOfMonth`, `dayOfWeek`, `century` and `amPm`.

> [!WARNING]
> Without Faker, `date()`, `time()`, `unixTime()` and `iso8601()` fail outside a Venom application. Install Faker, or use `dateTime()` and format it yourself.
