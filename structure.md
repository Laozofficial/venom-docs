# Directory Structure

- [Introduction](#introduction)
- [The Root Directory](#the-root-directory)
    - [The App Directory](#the-root-app-directory)
    - [The Bootstrap Directory](#the-bootstrap-directory)
    - [The Config Directory](#the-config-directory)
    - [The Database Directory](#the-database-directory)
    - [The Lang Directory](#the-lang-directory)
    - [The Public Directory](#the-public-directory)
    - [The Resources Directory](#the-resources-directory)
    - [The Routes Directory](#the-routes-directory)
    - [The Storage Directory](#the-storage-directory)
    - [The Tests Directory](#the-tests-directory)
    - [The .venv Directory](#the-venv-directory)
    - [The Root Files](#the-root-files)
- [The App Directory](#the-app-directory)
    - [Importing Your Own Classes](#importing-your-own-classes)
    - [The Console Directory](#the-console-directory)
    - [The Http Directory](#the-http-directory)
    - [The Models Directory](#the-models-directory)
    - [The Policies Directory](#the-policies-directory)
    - [The Providers Directory](#the-providers-directory)
    - [Directories the Generators Create](#directories-the-generators-create)
- [Moving Folders](#moving-folders)
    - [Every Kind and Its Default](#every-kind-and-its-default)
    - [What Follows a Moved Folder](#what-follows-a-moved-folder)
    - [Rules for a Folder](#rules-for-a-folder)
    - [Finding a Folder in Your Own Code](#finding-a-folder-in-your-own-code)

<a name="introduction"></a>
## Introduction

The default Venom application structure gives large and small applications a good starting point,
and it is Laravel's structure, folder for folder, with `.py` files where Laravel has `.php` files. If
you know where something lives in a Laravel project, you know where it lives in a Venom project.

A new application created with `venom new` looks like this:

```
example-app/
├── app/
│   ├── Console/Commands/
│   ├── Http/
│   │   ├── Controllers/Controller.py
│   │   ├── Middleware/
│   │   ├── Requests/
│   │   └── Resources/
│   ├── Models/User.py
│   ├── Policies/
│   └── Providers/AppServiceProvider.py
├── bootstrap/
│   ├── app.py
│   ├── cache/
│   └── providers.py
├── config/
│   ├── app.py  auth.py  cache.py  database.py  filesystems.py  hashing.py
│   └── logging.py  mail.py  queue.py  services.py  session.py
├── database/
│   ├── factories/UserFactory.py
│   ├── migrations/0001_01_01_000000_create_users_table.py
│   └── seeders/DatabaseSeeder.py
├── lang/en/messages.py
├── public/
│   ├── favicon.ico
│   ├── index.py
│   └── robots.txt
├── resources/
│   ├── css/app.css
│   ├── js/app.js
│   └── views/welcome.fang.html
├── routes/
│   ├── api.py
│   ├── console.py
│   └── web.py
├── storage/
│   ├── app/public/
│   ├── framework/{cache,sessions,views}/
│   └── logs/
├── tests/
│   ├── Feature/ExampleTest.py
│   └── Unit/ExampleTest.py
├── .venv/
├── .env
├── .env.example
├── .gitignore
├── passenger_wsgi.py
├── pyproject.toml
└── README.md
```

Most folders also hold an `__init__.py` with a one-line docstring that says what the folder is for, and
the command that creates something in it.

> [!NOTE]
> Laravel loads classes by namespace through Composer's autoloader. In Python, every folder that holds
> code is a package with an `__init__.py` file, and the project root is on the import path. That is why
> `app/Models/User.py` is imported as `from app.Models import User`, exactly as Laravel's
> `App\Models\User`.

<a name="the-root-directory"></a>
## The Root Directory

<a name="the-root-app-directory"></a>
### The App Directory

The `app` directory holds the core code of your application: models, controllers, middleware,
policies, commands and providers. Almost every class you write lives here. It is described in detail
[below](#the-app-directory).

<a name="the-bootstrap-directory"></a>
### The Bootstrap Directory

The `bootstrap` directory starts the application. It holds two files:

`bootstrap/app.py` builds the `Application` object. Both `venom serve` and `public/index.py` start
here, so every way of running your application shares this one object. It is also where you
register middleware, the way Laravel 11's `bootstrap/app.php` does:

```python
"""Build the application. `venom serve` and public/index.py both start here."""

from pathlib import Path

from venom import Application

app = Application(Path(__file__).resolve().parent.parent)

from app.Http.Middleware import EnsureUserIsSubscribed  # noqa: E402

app.middleware.alias('subscribed', EnsureUserIsSubscribed)
```

Laravel 11's chained form, `Application.configure(...).withRouting(...).withMiddleware(...).withExceptions(...).create()`,
builds the same object; see [configuring the application](/docs/{{version}}/lifecycle#configuring-the-application).

`bootstrap/providers.py` lists your application's service providers, in the order they load, and
can turn off providers that installed packages bring:

```python
providers = [
    'app.Providers.AppServiceProvider',
]
```

See [service providers](/docs/{{version}}/providers). The `bootstrap/cache` folder is kept out of git
and reserved for files the framework generates: `config.json`, `routes.json` and `events.json`, written
by `venom optimize` and its single commands. See [optimization](/docs/{{version}}/deployment#optimization).

<a name="the-config-directory"></a>
### The Config Directory

The `config` directory contains all of your application's configuration files, one per area of the
framework, each defining a dict named `config`. Read a value anywhere with `config('app.name')`. See
[configuration](/docs/{{version}}/configuration).

<a name="the-database-directory"></a>
### The Database Directory

The `database` directory contains your migrations, model factories and seeders:

| Folder | Holds | Create one with |
|---|---|---|
| `database/migrations` | The tables and columns of your database, one change per file. | `venom make:migration create_posts_table` |
| `database/factories` | Fake records for seeders and tests. `User.factory()` finds `UserFactory` here. | `venom make:factory PostFactory` |
| `database/seeders` | Classes that fill the database with data. `DatabaseSeeder` runs first. | `venom make:seeder PostSeeder` |

If you use SQLite, the database file itself, `database/database.sqlite`, lives here too. It is kept out
of git by `database/.gitignore`.

<a name="the-lang-directory"></a>
### The Lang Directory

The `lang` directory holds your application's translations. `lang/en/messages.py` defines a dict
named `translations`, read with `__('messages.welcome', {'name': 'Ada'})`:

```python
# Translations for the `messages` group: __('messages.welcome', {'name': 'Ada'})
translations = {
    'welcome': 'Welcome, :name!',
    'posts': '{0} No posts yet|{1} One post|[2,*] :count posts',
}
```

Add a folder per locale (`lang/fr/messages.py`), or one JSON file per locale (`lang/fr.json`) for
translations keyed by their English text. See [localization](/docs/{{version}}/localization).

<a name="the-public-directory"></a>
### The Public Directory

The `public` directory is the web root. Its `index.py` is the entry point for every request, like
Laravel's `public/index.php`. It builds the application from `bootstrap/app.py` and hands it out in two
shapes, for the two kinds of Python web server:

```python
"""The HTTP entry point, like Laravel's public/index.php.

    app          ASGI, for uvicorn: uvicorn public.index:app
    application  WSGI, for Apache mod_wsgi, Passenger and gunicorn
"""

from bootstrap.app import app as venomApp

app = venomApp.asgi()
application = venomApp.wsgi()
```

Every other file in `public`, such as `favicon.ico`, `robots.txt`, images, compiled CSS and
JavaScript, is served as it is. On plain Apache hosting, `venom install:apache` adds
`public/index.cgi` and `public/.htaccess` here. See [deployment](/docs/{{version}}/deployment).

<a name="the-resources-directory"></a>
### The Resources Directory

The `resources` directory contains your Fang [views](/docs/{{version}}/views) and your raw, not yet
compiled assets:

| Folder | Holds |
|---|---|
| `resources/views` | Fang templates, named `*.fang.html`. `view('posts.index')` renders `resources/views/posts/index.fang.html`. |
| `resources/views/components` | Fang components, used as `<x-alert>`. `venom make:component alert` creates one. |
| `resources/css` | Your stylesheets, starting with an empty `app.css`. |
| `resources/js` | Your JavaScript, starting with an empty `app.js`. |

<a name="the-routes-directory"></a>
### The Routes Directory

The `routes` directory contains your route definitions. A new application has three files:

`routes/web.py` holds the routes for pages a browser visits. Every route in it runs the `web`
middleware group, which provides sessions and CSRF protection:

```python
from venom import Route, view


@Route.get('/')
def welcome():
    return view('welcome')
```

`routes/api.py` holds routes for an API. Every route in it is prefixed with `/api` and runs the `api`
middleware group, which has no session. The starter route answers `GET /api/ping`:

```python
from venom import Route


@Route.get('/ping')
def ping():
    return {'pong': True}
```

`routes/console.py` holds closure commands and the task schedule:

```python
from venom import Artisan


@Artisan.command('inspire')
def inspire(command):
    command.comment('Simplicity is the ultimate sophistication.')
```

Run it with `venom inspire`. See [routing](/docs/{{version}}/routing) and
[console commands](/docs/{{version}}/console).

<a name="the-storage-directory"></a>
### The Storage Directory

The `storage` directory holds files your application and the framework write while they run:

| Folder | Holds |
|---|---|
| `storage/app` | Files on the `local` disk; `storage/app/private` is the default disk's root. |
| `storage/app/public` | Files on the `public` disk, meant to be reachable from the web. |
| `storage/framework/cache` | The `file` cache store. |
| `storage/framework/sessions` | The `file` session driver. |
| `storage/framework/views` | Compiled Fang templates, as readable Python. `venom view:clear` empties it. |
| `storage/framework/down` | Present only while the application is in [maintenance mode](/docs/{{version}}/configuration#maintenance-mode). `venom down` writes it and `venom up` removes it. |
| `storage/logs` | Log files, starting with `storage/logs/venom.log`. |

Everything in `storage` is kept out of git by the `.gitignore` file in each folder. The application
serves the `public` disk itself at `/storage`, so files stored there are reachable while you develop.
When a web server serves `public` directly in front of the app, run `venom storage:link` to link
`public/storage` to `storage/app/public`.

<a name="the-tests-directory"></a>
### The Tests Directory

The `tests` directory holds your automated tests. `tests/Feature` is for tests that make requests to
your application and check the responses; `tests/Unit` is for tests of one class or function alone. A
new application comes with an example of each:

```python
from venom.testing import TestCase


class ExampleTest(TestCase):
    def test_the_application_returns_a_successful_response(this):
        response = this.get('/')
        response.assertStatus(200)
```

Run them with `pytest`. Test files are named `*Test.py` or `test_*.py`, as `pyproject.toml` tells
pytest. See [testing](/docs/{{version}}/testing).

<a name="the-venv-directory"></a>
### The .venv Directory

`.venv` is the project's virtual environment: its own Python, with Venom and the packages your
application uses installed into it. `venom new` creates it. It is kept out of git; every machine
that runs the project creates its own.

<a name="the-root-files"></a>
### The Root Files

| File | Purpose |
|---|---|
| `.env` | This machine's environment variables: database credentials, debug mode, the application key. Never committed. |
| `.env.example` | A copy of `.env` for the repository, so others know which variables to set. |
| `.gitignore` | Keeps `.venv`, `.env`, caches, compiled views, logs and SQLite files out of git. |
| `pyproject.toml` | The project's name and its dependencies, `venom` and `venomorm` on the current release line, plus pytest settings. Venom's `composer.json`. |
| `passenger_wsgi.py` | The entry point for Passenger: cPanel's "Setup Python App", Plesk and Apache with Passenger. |
| `README.md` | A short readme for your project. |
| `.vscode/settings.json` | Points Visual Studio Code at the project's virtual environment. |

<a name="the-app-directory"></a>
## The App Directory

The majority of your application lives in the `app` directory. A new application has `Console`,
`Http`, `Models`, `Policies` and `Providers`. Many more folders appear as you use the `make:`
commands, each one created the first time it is needed.

<a name="importing-your-own-classes"></a>
### Importing Your Own Classes

Every class a generator writes is re-exported from its folder's `__init__.py`. After
`venom make:model Post`, `app/Models/__init__.py` reads:

```python
"""Eloquent-style models. Create one with `venom make:model Post -mf` (with a migration and factory).

Each model is imported here, so `from app.Models import User` works.
"""

from .User import User
from .Post import Post
```

So one line imports any of them:

```python
from app.Models import Post, User
from app.Http.Controllers import PostController
```

If you create a class file by hand, add the same `from .Name import Name` line yourself.

<a name="the-console-directory"></a>
### The Console Directory

`app/Console/Commands` holds your class-based console commands. Every `Command` class with a
`signature` in this folder is found automatically when you run `venom`; there is nothing to
register. Create one with:

```shell
venom make:command SendEmails
```

<a name="the-http-directory"></a>
### The Http Directory

The `Http` directory holds everything that handles a web request:

| Folder | Holds | Create one with |
|---|---|---|
| `app/Http/Controllers` | Controllers, which group the actions of one resource. `Controller.py` is the base class every controller in your app extends; shared helpers go there. | `venom make:controller PostController` |
| `app/Http/Middleware` | Middleware, which runs before and after an action. | `venom make:middleware EnsureTokenIsValid` |
| `app/Http/Requests` | Form requests, which validate input before the action runs. | `venom make:request StorePostRequest` |
| `app/Http/Resources` | API resources, which shape a model into JSON. | `venom make:resource PostResource` |

<a name="the-models-directory"></a>
### The Models Directory

`app/Models` holds your VenomORM models. A new application starts with `User`, ready for
authentication:

```python
from venom import Authenticatable, HasApiTokens, MustVerifyEmail
from venomorm import HasFactory, Model


class User(HasFactory, Model, Authenticatable, HasApiTokens, MustVerifyEmail):
    fillable = ['name', 'email', 'password']
    hidden = ['password', 'remember_token']
    casts = {'email_verified_at': 'datetime'}
```

Create a model with its migration and factory:

```shell
venom make:model Post -mf
```

<a name="the-policies-directory"></a>
### The Policies Directory

`app/Policies` holds your authorization policies, which decide whether a user may perform an action
on a model:

```shell
venom make:policy PostPolicy --model=Post
```

<a name="the-providers-directory"></a>
### The Providers Directory

`app/Providers` holds your service providers, which wire the application up when it starts. A new
application has one, `AppServiceProvider`; gates, observers, macros and morph maps usually go in its
`boot` method. See [service providers](/docs/{{version}}/providers).

<a name="directories-the-generators-create"></a>
### Directories the Generators Create

These folders do not exist in a new application. The matching `make:` command creates them, with
their `__init__.py`, the first time you run it:

| Folder | Holds | Created by |
|---|---|---|
| `app/Events` | Event classes. | `venom make:event OrderShipped` |
| `app/Listeners` | Listeners, discovered from the event type hint on their `handle` method. | `venom make:listener SendShipmentNotification` |
| `app/Jobs` | Queued jobs. | `venom make:job ProcessPodcast` |
| `app/Mail` | Mailables. | `venom make:mail OrderShipped` |
| `app/Notifications` | Notifications sent by mail, database or broadcast. | `venom make:notification InvoicePaid` |
| `app/Observers` | Model observers. | `venom make:observer UserObserver` |
| `app/Rules` | Validation rule objects. | `venom make:rule Uppercase` |
| `app/Broadcasting` | Broadcast channel classes. | `venom make:channel OrderChannel` |
| `app/Exceptions` | Your exception classes. | `venom make:exception InvalidOrderException` |
| `app/Enums` | Enums. | `venom make:enum Status` |
| `app/Contracts` | Interfaces. | `venom make:interface Payable` |
| `app/Concerns` | Mixins, Laravel's traits. | `venom make:trait HasSlug` |
| `app/Casts` | Custom attribute casts. | `venom make:cast Json` |
| `app/Models/Scopes` | Global query scopes. | `venom make:scope AncientScope` |
| `app/Http/Controllers/Auth` | Login, registration and password reset controllers. | `venom make:auth` |

<a name="moving-folders"></a>
## Moving Folders

The layout above is a default, not a requirement. If your team keeps models in `src/domain/models`
or migrations in `db/migrations`, say so in the `[tool.venom.paths]` table of your `pyproject.toml`.
Every kind you leave out keeps its default folder, so you only write the lines you change:

```toml
[tool.venom.paths]
models = "src/domain/models"
controllers = "src/web/controllers"
policies = "src/auth/policies"
migrations = "db/migrations"
seeders = "db/seeders"
factories = "db/factories"
views = "templates"
```

From then on, `venom make:model Post` writes `src/domain/models/Post.py`, `venom make:migration
create_posts_table` writes into `db/migrations`, and Venom looks for those classes in the same
folders. Nothing else needs to change. A project made with `venom new` already has the table in its
`pyproject.toml`, with every line commented out.

> [!NOTE]
> Moving a folder does not move the files already in it. Move them yourself (with `git mv`, so the
> history follows), then change the line in `pyproject.toml`.

<a name="every-kind-and-its-default"></a>
### Every Kind and Its Default

| Kind | Default folder | Written by |
|---|---|---|
| `models` | `app/Models` | `make:model` |
| `controllers` | `app/Http/Controllers` | `make:controller` |
| `middleware` | `app/Http/Middleware` | `make:middleware` |
| `requests` | `app/Http/Requests` | `make:request` |
| `resources` | `app/Http/Resources` | `make:resource` |
| `policies` | `app/Policies` | `make:policy` |
| `providers` | `app/Providers` | `make:provider` |
| `observers` | `app/Observers` | `make:observer` |
| `rules` | `app/Rules` | `make:rule` |
| `casts` | `app/Casts` | `make:cast` |
| `scopes` | `app/Models/Scopes`, or `Scopes` inside a moved models folder | `make:scope` |
| `events` | `app/Events` | `make:event` |
| `listeners` | `app/Listeners` | `make:listener` |
| `jobs` | `app/Jobs` | `make:job` |
| `mail` | `app/Mail` | `make:mail` |
| `notifications` | `app/Notifications` | `make:notification` |
| `commands` | `app/Console/Commands` | `make:command` |
| `channels` | `app/Broadcasting` | `make:channel` |
| `exceptions` | `app/Exceptions` | `make:exception` |
| `enums` | `app/Enums` | `make:enum` |
| `interfaces` | `app/Contracts` | `make:interface` |
| `traits` | `app/Concerns` | `make:trait` |
| `classes` | `app` | `make:class` |
| `migrations` | `database/migrations` | `make:migration` and the `*:table` commands |
| `seeders` | `database/seeders` | `make:seeder` |
| `factories` | `database/factories` | `make:factory` |
| `schema` | `database/schema` | `schema:dump` |
| `views` | `resources/views` | `make:view`, `make:component`, `make:mail --markdown` |
| `tests` | `tests` | `make:test` (into `Feature` or `Unit` inside it) |

<a name="what-follows-a-moved-folder"></a>
### What Follows a Moved Folder

Venom reads the same table everywhere a folder matters, so a moved folder keeps working:

- **The generators** write into it, and the code they write imports from it. A policy made with
  `make:policy PostPolicy --model=Post` imports `from src.domain.models import User, Post`.
  `make:controller` writes your base `Controller` into a new controllers folder the first time.
- **Your own published stubs** can do the same: every stub gets a `{{ modelsModule }}`,
  `{{ controllersModule }}` and one `{{ <kind>Module }}` placeholder per kind.
- **Authorization** guesses a model's policy from the policies folder, and the default `User`
  model comes from the models folder. `Auth.routes()` uses the `Auth` controllers inside the
  controllers folder.
- **Events** discover listeners in the listeners folder, and `venom event:cache` caches them from
  there.
- **The console** finds your commands in the commands folder, and `venom tinker` imports your
  models from the models folder.
- **Views** are rendered from the views folder.
- **VenomORM** runs `migrate` and `schema:dump` in the migrations and schema folders, `db:seed` and
  `this.seed()` from the seeders folder, and `Model.factory()` looks in the factories folder. See
  [Factory Discovery](/docs/{{version}}/venomorm-factories#model-and-factory-discovery-conventions).

<a name="rules-for-a-folder"></a>
### Rules for a Folder

- A folder is relative to the project root, and it has to be inside the project.
- Venom imports most kinds as Python modules, so every part of their folder must be a valid
  Python identifier: `src/domain_models` works, `src/domain-models` does not. Migrations, the schema
  dump, views and tests are read as files, so their folders can have any name.
- Only the kinds in the table above are accepted, so a typo is caught instead of being ignored.

If the table breaks one of these rules, every `venom` command stops with a message that names the
line to fix.

<a name="finding-a-folder-in-your-own-code"></a>
### Finding a Folder in Your Own Code

When your own code needs one of these folders, ask the application instead of writing the path.
`pathFor` gives the folder, or a file inside it, and `moduleFor` gives the dotted module to import:

```python
from venom import app

app().pathFor('views', 'emails')            # Path('/srv/shop/templates/emails')
app().moduleFor('policies', 'PostPolicy')   # 'src.auth.policies.PostPolicy'
```

Code that runs before there is an application, such as a script or a package's setup, can use the
same functions from `venom.support.paths`:

```python
from venom.support.paths import moduleFor, pathFor

pathFor('migrations')       # the project is found from the current folder
moduleFor('models', 'User')
```
