# Database Testing

- [Introduction](#introduction)
    - [Resetting the Database After Each Test](#resetting-the-database-after-each-test)
    - [Which Database Your Tests Use](#which-database-your-tests-use)
- [Model Factories](#model-factories)
    - [Creating Models](#creating-models)
    - [Making Models Without Saving Them](#making-models-without-saving-them)
    - [Overriding Attributes](#overriding-attributes)
    - [Factory States](#factory-states)
    - [Sequences](#sequences)
    - [Relationships](#relationships)
- [Running Seeders](#running-seeders)
    - [Seeding Before Every Test](#seeding-before-every-test)
    - [Running a Specific Seeder](#running-a-specific-seeder)
- [Asserting Database State](#asserting-database-state)
    - [Database Assertions](#database-assertions)
    - [Through Your Models](#through-your-models)
    - [Through the Query Builder](#through-the-query-builder)
    - [Through Raw SQL](#through-raw-sql)

<a name="introduction"></a>
## Introduction

Venom provides a variety of helpful tools and assertions to make it easier to test your
database driven applications. In addition, model factories and seeders make it painless to create
test database records using your application's models and relationships. We'll discuss all of
these powerful features in the following documentation.

<a name="resetting-the-database-after-each-test"></a>
### Resetting the Database After Each Test

Before proceeding much further, let's discuss how to reset your database after each of your tests
so that data from a previous test does not interfere with subsequent tests. Venom's included
`RefreshDatabase` mixin will take care of this for you. Simply add it to your test class next to
`TestCase`:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostTest(TestCase, RefreshDatabase):
    def test_the_index_lists_posts(this):
        Post.factory().create({'title': 'Hello world'})

        this.get('/posts').assertOk().assertSee('Hello world')

    def test_a_missing_post_is_a_404(this):
        this.get('/posts/999').assertNotFound()
```

Before every test in the class, `RefreshDatabase` drops every table and runs every migration in
`database/migrations`, so each test starts on an empty, fully migrated database. A row the first
test creates is never seen by the second.

> [!NOTE]
> Laravel's `RefreshDatabase` is a trait you `use` inside the class. In Python it is a mixin: list
> it after `TestCase` in the class's bases, `class PostTest(TestCase, RefreshDatabase)`.

The work of migrating is done by the ORM's bridge. VenomORM, which a new application installs,
registers it through `Database.refreshUsing`, so `RefreshDatabase` works out of the box.

> [!WARNING]
> `RefreshDatabase` refuses to run when `APP_ENV` is `production`. It raises a `RuntimeError`
> rather than drop a live database.

<a name="which-database-your-tests-use"></a>
### Which Database Your Tests Use

Unless the environment names another, a test class that uses `RefreshDatabase` runs on an
in-memory SQLite database (`DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`), the same default as
Laravel's `phpunit.xml`. It is fast, it needs no setup, and it means your tests never touch
`database/database.sqlite` or the database named in your `.env` file.

To run the tests on another database, set the values in the class's `environment` attribute:

```python
from venom.testing import RefreshDatabase, TestCase


class MysqlReportTest(TestCase, RefreshDatabase):
    environment = {
        'DB_CONNECTION': 'mysql',
        'DB_DATABASE': 'blog_testing',
    }
```

Or set them in the shell for the whole run. Values that are already set in the environment win:

```shell
DB_CONNECTION=pgsql DB_DATABASE=blog_testing pytest
```

> [!WARNING]
> A test class without `RefreshDatabase` uses whatever database your `.env` file names, which is
> usually your development database. Add `RefreshDatabase` to every test class that reads or
> writes rows.

<a name="model-factories"></a>
## Model Factories

When testing, you may need to insert a few records into your database before executing your test.
Instead of manually specifying the value of each column when you create this test data, Venom
allows you to define a set of default attributes for each of your models using
[model factories](/docs/{{version}}/venomorm-factories).

A factory lives in `database/factories`, named after its model, and its `definition` method returns
the default attributes:

```python
# database/factories/PostFactory.py
from venomorm import Factory, fake


class PostFactory(Factory):
    def definition(this) -> dict:
        from database.factories.UserFactory import UserFactory

        return {
            'title': fake().sentence(5).rstrip('.'),
            'body': fake().paragraphs(3, asText=True),
            'published': True,
            'user_id': UserFactory.new(),
        }

    def draft(this) -> 'PostFactory':
        return this.state({'published': False})
```

Create one with `venom make:factory PostFactory`. A model that mixes in `HasFactory` finds its
factory by name, so `Post.factory()` uses `PostFactory`.

<a name="creating-models"></a>
### Creating Models

The `create` method builds the model and saves it to the database:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post, User


class PostTest(TestCase, RefreshDatabase):
    def test_a_post_page_shows_its_title(this):
        post = Post.factory().create()

        this.get(f'/posts/{post.id}').assertOk().assertSee(post.title)
```

Use `count` (or pass the count to `factory`) to create several. You get a collection back:

```python
posts = Post.factory().count(3).create()

posts = Post.factory(3).create()

this.assertEqual(len(posts), 3)
```

`createMany` creates one model per dictionary you give:

```python
Post.factory().createMany([
    {'title': 'One'},
    {'title': 'Two'},
])
```

<a name="making-models-without-saving-them"></a>
### Making Models Without Saving Them

The `make` method builds models without saving them, and `raw` returns only the attribute
dictionary. Both are useful for testing code that takes a model or a payload but should not need
the database:

```python
post = Post.factory().make()

posts = Post.factory().count(2).make()

attributes = Post.factory().raw()  # {'title': ..., 'body': ..., 'published': True, 'user_id': ...}
```

<a name="overriding-attributes"></a>
### Overriding Attributes

Pass a dictionary to `create`, `make` or `factory` to override some of the defaults. Everything
you leave out still comes from the definition:

```python
post = Post.factory().create({'title': 'Hello world'})

post = Post.factory({'title': 'Hello world'}).create()

user = User.factory().create({'email': 'ada@example.com'})
```

<a name="factory-states"></a>
### Factory States

A state is a named set of overrides. Call the state methods your factory defines, or `state`
directly with a dictionary:

```python
draft = Post.factory().draft().create()

hidden = Post.factory().state({'published': False}).create()
```

States read well in tests that check one variation:

```python
def test_drafts_are_left_out_of_the_api(this):
    Post.factory().create({'title': 'Live'})
    Post.factory().draft().create({'title': 'Hidden'})

    titles = [post['title'] for post in this.getJson('/api/posts').json('data')]

    this.assertEqual(titles, ['Live'])
```

<a name="sequences"></a>
### Sequences

The `sequence` method cycles through the dictionaries you give, one per model:

```python
Post.factory() \
    .sequence({'published': True}, {'published': False}) \
    .count(4) \
    .create()

this.assertEqual(Post.where('published', False).count(), 2)
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

<a name="relationships"></a>
### Relationships

The `for_` method creates a model that belongs to the given parent. Give the relationship name as
the second argument when it is not the parent model's name:

```python
user = User.factory().create()

posts = Post.factory().count(3).for_(user, 'author').create()
```

The magic `for<Relationship>` form does the same:

```python
post = Post.factory().forAuthor(user).create()
```

The `has` method creates a parent with children. The magic `has<Relationship>` form takes a count:

```python
user = User.factory().has(Post.factory().count(2)).create()

user = User.factory().hasPosts(2).create()

this.assertEqual(user.posts().count(), 2)
```

See the [factories documentation](/docs/{{version}}/venomorm-factories) for the full list, including
`hasAttached`, `recycle`, `afterMaking` and `afterCreating`.

<a name="running-seeders"></a>
## Running Seeders

<a name="seeding-before-every-test"></a>
### Seeding Before Every Test

If you would like to use [database seeders](/docs/{{version}}/seeding) to populate your database
during a feature test, set `shouldSeed = True` on the test class. After migrating, `RefreshDatabase` runs
your `database/seeders/DatabaseSeeder.py` before every test:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post, User


class RelationshipTest(TestCase, RefreshDatabase):
    shouldSeed = True

    def test_every_user_has_a_profile(this):
        user = User.first()

        this.assertIsNotNone(user.profile)

    def test_the_relationship_pages_render(this):
        post = Post.published().first()

        this.get(f'/posts/{post.id}').assertOk().assertSee(post.author.name)
```

> [!NOTE]
> This attribute was called `seed` before. `seed = True` still works, but type checkers reject it,
> because `seed` is also the method that [runs a seeder](#running-a-specific-seeder).

Each test still starts from the freshly seeded state. A row one test adds is gone by the next.

<a name="running-a-specific-seeder"></a>
### Running a Specific Seeder

To run seeders inside a test, use the `seed` method. With no argument it runs `DatabaseSeeder`.
Pass a seeder class, its name, or a list of them to run others:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Country
from database.seeders.LookupSeeder import LookupSeeder


class CountryTest(TestCase, RefreshDatabase):
    def setUp(this):
        super().setUp()

        this.seed(LookupSeeder)

    def test_the_lookups_are_seeded(this):
        this.assertEqual(Country.count(), 3)
        this.assertTrue(Country.where('code', 'NG').exists())
```

A name without dots, such as `this.seed('LookupSeeder')`, is imported from
`database/seeders/LookupSeeder.py`. A dotted name is a module path whose last part is the class.

A seeder that uses the [`WithoutModelEvents`](/docs/{{version}}/seeding#muting-model-events) mixin
runs with model events muted here too, as it does under `venom db:seed`.

<a name="asserting-database-state"></a>
## Asserting Database State

Venom's `TestCase` has Laravel's database assertions. You may also query the database directly
and use the [unittest assertions](/docs/{{version}}/testing#unittest-assertions), as the sections
after this one show.

<a name="database-assertions"></a>
### Database Assertions

Each assertion takes a table name, or a model class or instance whose table is used, and returns
the test case, so assertions chain. The ones that read rows take an optional `connection` name:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostFormTest(TestCase, RefreshDatabase):
    def test_a_post_is_stored(this):
        this.post('/posts', {'title': 'From a test', 'body': 'A body long enough to pass.'})

        this.assertDatabaseHas('posts', {'title': 'From a test'})             .assertDatabaseCount(Post, 1)
```

| Assertion | Passes when |
| --- | --- |
| `assertDatabaseHas(table, data, connection=None)` | A row matches every column in `data`. A `None` value matches `NULL`. |
| `assertDatabaseMissing(table, data, connection=None)` | No row matches `data`. |
| `assertDatabaseCount(table, count, connection=None)` | The table has exactly `count` rows. |
| `assertDatabaseEmpty(table, connection=None)` | The table has no rows. |
| `assertModelExists(model)` | The model's row, found by its primary key, is in the database. |
| `assertModelMissing(model)` | The model's row is not in the database. |
| `assertSoftDeleted(table, data=None, connection=None, deletedAtColumn=None)` | The matching row is there with its `deleted_at` set. Pass a model instance instead of a table to check that model. |
| `assertNotSoftDeleted(table, data=None, connection=None, deletedAtColumn=None)` | The matching row is there and its `deleted_at` is `NULL`. |

```python
def test_a_post_can_be_deleted(this):
    post = Post.factory().create()

    this.delete(f'/posts/{post.id}')

    this.assertModelMissing(post)
```

<a name="through-your-models"></a>
### Through Your Models

Your models answer every question a database assertion would:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostFormTest(TestCase, RefreshDatabase):
    def test_a_post_is_stored(this):
        this.post('/posts', {'title': 'From a test', 'body': 'A body long enough to pass.'})

        # assertDatabaseHas
        this.assertTrue(Post.where('title', 'From a test').exists())

    def test_an_invalid_post_is_not_stored(this):
        this.post('/posts', {'title': ''})

        # assertDatabaseCount
        this.assertEqual(Post.count(), 0)

    def test_a_post_can_be_deleted(this):
        post = Post.factory().create()

        this.delete(f'/posts/{post.id}')

        # assertModelMissing
        this.assertIsNone(Post.find(post.id))
```

`doesntExist` reads as the opposite of `exists`:

```python
this.assertTrue(Post.where('title', 'Never written').doesntExist())
```

<a name="through-the-query-builder"></a>
### Through the Query Builder

To check a table that has no model, or the exact columns of a row, use the query builder:

```python
from venomorm import DB


def test_the_user_is_stored(this):
    this.post('/register', {'name': 'Ada', 'email': 'ada@example.com', 'password': 'secret-password'})

    this.assertTrue(DB.table('users').where('email', 'ada@example.com').exists())
```

<a name="through-raw-sql"></a>
### Through Raw SQL

Venom's `DB` facade runs raw SQL on the same connection your models use, so it sees the same
in-memory database:

```python
from venom import DB
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class RawSqlTest(TestCase, RefreshDatabase):
    shouldSeed = True

    def test_raw_sql_and_models_agree(this):
        this.assertEqual(DB.scalar('select count(*) from posts'), Post.count())

    def test_a_transaction_rolls_back(this):
        before = Post.count()

        try:
            with DB.transaction():
                DB.update('update posts set title = ?', ['changed'])
                raise RuntimeError('undo')
        except RuntimeError:
            pass

        this.assertEqual(Post.count(), before)
        this.assertEqual(DB.scalar('select count(*) from posts where title = ?', ['changed']), 0)
```
