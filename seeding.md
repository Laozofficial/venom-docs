# Database: Seeding

- [Introduction](#introduction)
- [Writing Seeders](#writing-seeders)
    - [Using Model Factories](#using-model-factories)
    - [Calling Additional Seeders](#calling-additional-seeders)
    - [Passing Parameters to Seeders](#passing-parameters-to-seeders)
    - [Calling a Seeder Once](#calling-a-seeder-once)
    - [Muting Model Events](#muting-model-events)
    - [Writing Output](#writing-output)
- [Running Seeders](#running-seeders)
    - [Seeding While Migrating](#seeding-while-migrating)
    - [Seeding in Tests](#seeding-in-tests)
- [Seeding Outside Venom](#seeding-outside-venom)

<a name="introduction"></a>
## Introduction

Venom can seed your database with data using seed classes. All seed classes live in the `database/seeders` folder. By default, a `DatabaseSeeder` class is defined for you. From it, you may use the `call` method to run other seed classes, so you control the order they run in.

Seeders come from [VenomORM](/docs/{{version}}/venomorm), together with the `db:seed` command that runs them.

<a name="writing-seeders"></a>
## Writing Seeders

To generate a seeder, run the `make:seeder` command. The new seeder is placed in the `database/seeders` folder, and it is exported from the folder's `__init__.py`:

```shell
venom make:seeder UserSeeder
```

The `Seeder` suffix is added when you leave it out, so `venom make:seeder User` also writes `UserSeeder`.

> [!NOTE]
> To keep seeders in another folder, set `seeders` in [`[tool.venom.paths]`](/docs/{{version}}/structure#moving-folders). `make:seeder` writes there, and `venom db:seed` and `this.seed()` in tests find them there.

> [!NOTE]
> Outside a Venom app, the `venomorm` command that comes with VenomORM has the same generators: `venomorm make:seeder UserSeeder`. See [Generating Seeders](/docs/{{version}}/venomorm-standalone#generating-seeders).

A seeder class has one method by default: `run`. It is called when the `db:seed` command runs. Within `run`, you may insert data into your database however you wish: with the [query builder](/docs/{{version}}/queries), with [VenomORM models](/docs/{{version}}/venomorm), or with [model factories](/docs/{{version}}/venomorm-factories).

As an example, let's modify the `DatabaseSeeder` class and add a database insert statement to its `run` method:

```python
from venom import DB, Hash, Str, public
from venomorm import Seeder


class DatabaseSeeder(Seeder):
    @public
    def run(this):
        """Run the database seeders."""
        DB.table('users').insert({
            'name': Str.random(10),
            'email': Str.random(10) + '@example.com',
            'password': Hash.make('password'),
        })
```

> [!NOTE]
> `@public` is a readable marker from Venom, so the class reads like a Laravel class. Python has no access modifiers, and the decorator changes nothing about how `run` works.

Seeders can create models directly as well. Here is a seeder that fills in a fixed list of lookup rows, which other data points at:

```python
from venom import Str, public
from venomorm import Seeder
from app.Models import Category, Country, Tag


class LookupSeeder(Seeder):
    """The fixed lists everything else points at: countries, categories and tags."""

    @public
    def run(this):
        for name, code in [('Nigeria', 'NG'), ('Ghana', 'GH'), ('Kenya', 'KE')]:
            Country.create({'name': name, 'code': code})

        for name in ['Guides', 'News', 'Releases']:
            Category.create({'name': name, 'slug': Str.slug(name)})

        for name in ['python', 'laravel', 'orm', 'testing']:
            Tag.create({'name': name})
```

<a name="using-model-factories"></a>
### Using Model Factories

Writing every attribute of every seed row by hand is tedious. Instead, use [model factories](/docs/{{version}}/venomorm-factories) to generate large amounts of database records conveniently.

For example, create 50 users that each have one related post:

```python
from venom import public
from venomorm import Seeder
from app.Models import Post, User


class DatabaseSeeder(Seeder):
    @public
    def run(this):
        User.factory() \
            .count(50) \
            .hasPosts(1) \
            .create()
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

Factories can build whole graphs of related records, which keeps a seeder short even when every relationship needs rows:

```python
import random

from venom import public
from venomorm import Seeder
from app.Models import Category, Country, Image, Post, Profile, Tag, User


class BlogSeeder(Seeder):
    @public
    def run(this):
        writers = []
        for country in Country.all():
            # A profile (HasOne) and an avatar (MorphOne) for each writer
            writers += User.factory().count(2) \
                .has(Profile.factory()) \
                .has(Image.factory(), 'avatar') \
                .create({'country_id': country.id})

        categories, tags = Category.all(), Tag.all()

        for writer in writers:
            posts = Post.factory().count(2).for_(writer, 'author').create()
            for post in posts:
                post.categories().attach(random.choice(categories).id, {'featured': random.random() < 0.3})
                post.tags().attach([tag.id for tag in random.sample(list(tags), 2)])
```

<a name="calling-additional-seeders"></a>
### Calling Additional Seeders

Within the `DatabaseSeeder` class, use the `call` method to run other seed classes. It keeps each seeder small and focused. Pass the classes as arguments, or as a list, in the order they should run:

```python
from venom import public
from venomorm import Seeder
from database.seeders.CommentSeeder import CommentSeeder
from database.seeders.PostSeeder import PostSeeder
from database.seeders.UserSeeder import UserSeeder


class DatabaseSeeder(Seeder):
    @public
    def run(this):
        this.call([
            UserSeeder,
            PostSeeder,
            CommentSeeder,
        ])
```

`this.call(UserSeeder, PostSeeder)` works the same way. Each seeder `call` runs is created fresh and receives the running command, so it can [write output](#writing-output) too. When the seeders run from the console, each one is announced as `Seeding: UserSeeder` and then `Seeded:  UserSeeder`.

`callSilent` runs seeders without those lines. The called seeders still receive the command, so anything they write themselves is still shown:

```python
this.callSilent(UserSeeder)
```

<a name="passing-parameters-to-seeders"></a>
### Passing Parameters to Seeders

A seeder's `run` method may take arguments. `callWith` runs one seeder, or a list of them, and passes a dict of keyword arguments to each `run`:

```python
class UserSeeder(Seeder):
    @public
    def run(this, count=10):
        User.factory().count(count).create()


class DatabaseSeeder(Seeder):
    @public
    def run(this):
        this.callWith(UserSeeder, {'count': 50})
```

`call`, `callOnce` and `callSilent` take the same dict as a `parameters` keyword argument:

```python
this.call(UserSeeder, PostSeeder, parameters={'count': 5})

this.callSilent(UserSeeder, parameters={'count': 5})
```

<a name="calling-a-seeder-once"></a>
### Calling a Seeder Once

Several seeders may depend on the same lookup data. `callOnce` runs a seeder only the first time it is asked for, so each of them can ask for it safely:

```python
class PostSeeder(Seeder):
    @public
    def run(this):
        this.callOnce(LookupSeeder)

        Post.factory().count(20).create()
```

`callOnce` accepts one class or a list, and an optional dict of parameters as its second argument. VenomORM remembers which seeders ran through `callOnce` for as long as the Python process lives. A long-running process that seeds more than once, such as a test suite, can clear that memory with `Seeder.forgetCalledOnce()`.

<a name="muting-model-events"></a>
### Muting Model Events

While seeding, you may not want your models to fire their [events](/docs/{{version}}/venomorm#events), for example an observer that sends a welcome email for every user a factory creates. Add the `WithoutModelEvents` mixin to the seeder, as Laravel's trait of the same name, and no model event fires while it runs, including in the seeders it calls:

```python
from venom import public
from venomorm import Seeder, WithoutModelEvents


class DatabaseSeeder(Seeder, WithoutModelEvents):
    @public
    def run(this):
        this.call(UserSeeder, PostSeeder)
```

The events are muted when the seeder is run by `db:seed`, `migrate --seed` or `call`, which all call the seeder object itself. Calling its `run` method directly skips the mixin, so in your own code run the seeder as `DatabaseSeeder()()`.

<a name="writing-output"></a>
### Writing Output

While `db:seed` runs, a seeder's `command` attribute is the running console command, so a seeder may write to the console with the command's output methods:

```python
class UserSeeder(Seeder):
    @public
    def run(this):
        User.factory().count(10).create()

        if this.command is not None:
            this.command.info('Ten users created.')
```

When a seeder runs outside the console, such as from a test, `command` is `None`, so check it before writing.

<a name="running-seeders"></a>
## Running Seeders

Run the `db:seed` command to seed your database. By default, it runs the `DatabaseSeeder` class in `database/seeders/DatabaseSeeder.py`, which may in turn call other seeders. The `--class` option runs one seeder on its own:

```shell
venom db:seed

venom db:seed --class=UserSeeder
```

A plain class name is looked up in `database/seeders`, in a file of the same name. A dotted name is a module path whose last part is both the file and the class, for seeders kept elsewhere:

```shell
venom db:seed --class=database.seeders.demo.DemoSeeder
```

When the seeder cannot be found, the command says which file it expected and how to create it with `make:seeder`.

The `--database` option seeds another connection: the seeders run with it as the default connection. When `APP_ENV` is `production`, the command asks before it runs, and the `--force` option skips the question:

```shell
venom db:seed --database=pgsql

venom db:seed --force
```

<a name="seeding-while-migrating"></a>
### Seeding While Migrating

You may also seed your database with the `migrate`, `migrate:fresh` or `migrate:refresh` command and the `--seed` option. With `migrate:fresh`, every table is dropped and every migration runs again before the seeders, which is useful for rebuilding your database completely:

```shell
venom migrate:fresh --seed
```

To run a seeder other than `DatabaseSeeder`, add the `--seeder` option:

```shell
venom migrate:fresh --seed --seeder=UserSeeder
```

<a name="seeding-in-tests"></a>
### Seeding in Tests

A test class that uses Venom's `RefreshDatabase` gets a freshly migrated database for each test. Set `shouldSeed = True` on it, and `DatabaseSeeder` runs after the migrations too. You may also run a seeder yourself inside a test:

```python
from database.seeders.LookupSeeder import LookupSeeder

LookupSeeder().run()
```

<a name="seeding-outside-venom"></a>
## Seeding Outside Venom

A seeder is a plain class, so you can run one anywhere VenomORM is configured: create it and call it. `call` works the same way without the console; nothing is printed because `command` is `None`:

```python
from venomorm import DB

from database.seeders.DatabaseSeeder import DatabaseSeeder

DB.configure({'default': 'sqlite', 'connections': {'sqlite': {'driver': 'sqlite', 'database': 'app.sqlite'}}})

DatabaseSeeder()()
```

Calling the seeder object runs `run` and honours [`WithoutModelEvents`](#muting-model-events). The standalone `venomorm db:seed` command does the same as `venom db:seed`; see [VenomORM outside Venom](/docs/{{version}}/venomorm-standalone#migrations-and-the-venomorm-command).
