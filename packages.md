# Package Development

- [Introduction](#introduction)
    - [A Note on Facades](#a-note-on-facades)
- [Package Discovery](#package-discovery)
    - [Opting Out of Package Discovery](#opting-out-of-package-discovery)
- [Service Providers](#service-providers)
    - [The Register Method](#the-register-method)
    - [The Boot Method](#the-boot-method)
    - [Registering Your Application's Providers](#registering-providers)
- [Resources](#resources)
    - [Configuration](#configuration)
    - [Routes](#routes)
    - [Views](#views)
    - [Translations](#translations)
    - [Event Listeners](#event-listeners)
    - [Tinker Names](#tinker-names)
- [Commands](#commands)
    - [Command Providers](#command-providers)
- [Integrating a Database Layer](#integrating-a-database-layer)
- [Framework-Independent Packages](#framework-independent-packages)

<a name="introduction"></a>
## Introduction

Packages are the main way to add features to Venom. A package might be a whole ORM, like VenomORM, or a small helper for one service. Some packages are made for Venom, and others are plain Python libraries that work anywhere.

A Venom package is an ordinary Python distribution, installed with `pip`. It plugs into the framework through entry points declared in its `pyproject.toml`:

| Entry point group | What it adds |
|---|---|
| `venom.providers` | a [service provider](#service-providers), loaded into every application that installs the package |
| `venom.commands` | a [console command](#commands) |
| `venom.command_providers` | a function that adds [several commands](#command-providers) at once |

VenomORM, Venom's ORM, is built exactly like this, and makes a good reference package.

> [!NOTE]
> Laravel packages ship a `composer.json` with an `extra.laravel` section. In Venom, Python's own entry points do that job, so there is no extra file and no `package:discover` command: an installed package is found the moment it is installed.

<a name="a-note-on-facades"></a>
### A Note on Facades

Facades in Venom, such as `Cache`, `Mail` and `Storage`, are classes with class methods over one shared manager. Your package can use them freely in its own code. Most of them have a `fake()` method, so the code of an application that uses your package stays easy to test.

<a name="package-discovery"></a>
## Package Discovery

A package registers its service provider under the `venom.providers` entry point group. When an application boots, it loads every provider installed this way before the providers it lists itself. This is VenomORM's `pyproject.toml`:

```toml
[project.entry-points."venom.providers"]
venomorm = "venomorm.venom:DatabaseServiceProvider"
```

The entry point's name, `venomorm` here, is how applications refer to the package when they turn discovery off. Discovered providers load in the alphabetical order of these names.

<a name="opting-out-of-package-discovery"></a>
### Opting Out of Package Discovery

An application can turn a discovered provider off with a `dontDiscover` list in `bootstrap/providers.py`. Name the entry point, the distribution, or the provider's dotted path:

```python
providers = [
    'app.Providers.AppServiceProvider',
]

dontDiscover = ['venomorm']
```

`['*']` turns discovery off for every package:

```python
dontDiscover = ['*']
```

An application may also list a package's provider in `providers` itself, to control where it loads. A provider listed there is not loaded a second time by discovery.

> [!WARNING]
> `dontDiscover` turns off a package's service provider, but not the commands it registers through `venom.commands`. Those stay in `venom list`.

<a name="service-providers"></a>
## Service Providers

Service providers are where an application and its packages wire themselves up. A provider extends `ServiceProvider`, which stores the application on `this.app`, and has two methods, `register` and `boot`:

```python
from venom import ServiceProvider, public


class CourierServiceProvider(ServiceProvider):
    @public
    def register(this):
        ...

    @public
    def boot(this):
        ...
```

When the application boots, it first creates every provider and calls `register` on each, then loads the routes and discovers event listeners, then calls `boot` on each, as Laravel does.

> [!NOTE]
> A provider only needs the constructor and the two methods; VenomORM's provider does not even inherit `ServiceProvider`. Inheriting it is simplest, and gives you `this.app`.

<a name="the-register-method"></a>
### The Register Method

`register` runs before any other provider has booted. Use it for setup that other providers rely on, such as connecting a database layer or installing defaults. Don't use anything another provider sets up here, because it may not have run yet.

> [!NOTE]
> Venom has no service container: there is no `app.bind` or `app.singleton`. A package exposes its services as ordinary Python objects and functions, and configures shared ones in `register`.

<a name="the-boot-method"></a>
### The Boot Method

`boot` runs once every provider has registered, so everything is available. Most work belongs here: Fang directives, cache and mail drivers, event listeners, gates.

```python
from venom import Fang, Mail, ServiceProvider, public
from courier.transport import CourierTransport


class CourierServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Mail.extend('courier', lambda config: CourierTransport(config['key']))

        Fang.directive('courierBadge', lambda expression: f"__e('Sent with Courier')")
```

The application's paths are available through `this.app`: `this.app.path(...)`, `this.app.configPath(...)`, `this.app.storagePath(...)`, `this.app.resourcePath(...)` and the others.

<a name="registering-providers"></a>
### Registering Your Application's Providers

An application's own providers are listed in `bootstrap/providers.py`, by dotted path, in the order they load:

```python
providers = [
    'app.Providers.AppServiceProvider',
    'app.Providers.EventServiceProvider',
]
```

<a name="resources"></a>
## Resources

<a name="configuration"></a>
### Configuration

Applications keep their configuration in `config/*.py`, each file holding a `config` dict that is reachable by the file's name. A package reads its settings with the `config` helper, always with a default, so it works before the application has configured anything:

```python
from venom import config

key = config('courier.key')
timeout = config('courier.timeout', 30)
```

Document the file you expect, for example `config/courier.py`:

```python
from venom import env

config = {
    'key': env('COURIER_KEY'),
    'timeout': 30,
}
```

To install defaults from a provider, set them with `setConfig` from `venom.support.config` when the application has not:

```python
from venom import ServiceProvider, config, public
from venom.support.config import setConfig


class CourierServiceProvider(ServiceProvider):
    @public
    def register(this):
        if config('courier.timeout') is None:
            setConfig('courier.timeout', 30)
```

> [!NOTE]
> Laravel's `mergeConfigFrom`, `publishes` and the `vendor:publish` command do not exist in Venom. Tell your users which file to create, or offer a command of your own that writes it.

<a name="routes"></a>
### Routes

A package can register routes in its provider's `boot` method with the `Route` facade, the same way `routes/web.py` does:

```python
from venom import Route, ServiceProvider, public
from courier.http import WebhookController


class CourierServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Route.post('/courier/webhook', [WebhookController, 'handle'])
```

<a name="views"></a>
### Views

To ship Fang templates, add your package's view folder to Fang's search paths in `boot`. Keep your templates in a subfolder named after the package, so they never clash with the application's:

```python
from pathlib import Path
from venom import Fang, ServiceProvider, public


class CourierServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Fang.addPath(Path(__file__).parent / 'resources' / 'views')
```

With the template at `courier/resources/views/courier/receipt.fang.html`, applications render it as `courier.receipt`, or with Laravel's namespace syntax, `courier::receipt`:

```python
return view('courier::receipt', {'shipment': shipment})
```

Search paths added this way come after the application's own `resources/views`, so an application can override a template by creating `resources/views/courier/receipt.fang.html`. `Fang.addPath(path, prepend=True)` puts yours first instead.

Fang has more hooks for packages: `Fang.directive(name, handler)` adds a directive, `Fang.if_(name, condition)` a custom `@if`-style directive, `Fang.share(key, value)` data for every view, and `Fang.composer(pattern, callback)` a view composer. See the [Fang documentation](/docs/{{version}}/fang).

<a name="translations"></a>
### Translations

If your package has translation files, register their folder under a namespace with `Lang.addNamespace`:

```python
from pathlib import Path
from venom import Lang, ServiceProvider, public


class CourierServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Lang.addNamespace('courier', Path(__file__).parent / 'lang')
```

Lines are then looked up with the namespace in front, `package::file.line`:

```python
from venom import __

__('courier::messages.welcome')
```

`Lang.addJsonPath(path)` adds a folder of JSON translation files.

<a name="event-listeners"></a>
### Event Listeners

A provider may carry `listen` and `subscribe` attributes, and the application registers them when it boots. This is the easy way for a package to react to events:

```python
from venom import ServiceProvider
from courier.listeners import RecordDelivery, CourierSubscriber
from courier.events import ParcelDelivered


class CourierServiceProvider(ServiceProvider):
    listen = {
        ParcelDelivered: [RecordDelivery],
    }

    subscribe = [CourierSubscriber]
```

Or call `Event.listen` in `boot`. See the [events documentation](/docs/{{version}}/events).

<a name="tinker-names"></a>
### Tinker Names

A provider with a `tinkerNames` method offers names to [`venom tinker`](/docs/{{version}}/console#tinker). Return a dict, and its entries are imported into the prompt:

```python
class CourierServiceProvider(ServiceProvider):
    def tinkerNames(this):
        from courier import Courier, Parcel

        return {'Courier': Courier, 'Parcel': Parcel}
```

This is how VenomORM makes `DB`, `Schema` and `Model` available in tinker.

<a name="commands"></a>
## Commands

A package adds console commands through the `venom.commands` entry point group. Each entry points at a `Command` subclass, and the command's name comes from the class's `signature`. These are VenomORM's:

```toml
[project.entry-points."venom.commands"]
migrate = "venomorm.venom.commands:MigrateCommand"
"migrate:rollback" = "venomorm.venom.commands:MigrateRollbackCommand"
"migrate:fresh" = "venomorm.venom.commands:MigrateFreshCommand"
"db:seed" = "venomorm.venom.commands:DbSeedCommand"
```

The command itself is a class like any other; see the [console documentation](/docs/{{version}}/console#writing-commands):

```python
from venom import Command


class CourierStatusCommand(Command):
    signature = 'courier:status {tracking : The tracking number}'
    description = 'Show the status of a parcel'

    def handle(this):
        this.info(Courier.status(this.argument('tracking')))
```

A command that needs the application booted (configuration, the database, mail) calls `bootApplication()` from `venom.support.project` at the start of `handle`, as the framework's own commands do.

A package whose command cannot be imported is skipped with a warning, so it never breaks the console for everyone else.

<a name="command-providers"></a>
### Command Providers

When a package has many commands, or decides at runtime which ones to offer, register a function under `venom.command_providers`. It receives the console application and adds commands with `add`:

```toml
[project.entry-points."venom.command_providers"]
courier = "courier.console:registerCommands"
```

```python
def registerCommands(console):
    from courier.console.commands import CourierStatusCommand, CourierSyncCommand

    console.add(CourierStatusCommand)
    console.add(CourierSyncCommand)
```

Venom uses this itself: the function that loads a project's `routes/console.py` closures and `app/Console/Commands` classes is a command provider.

<a name="integrating-a-database-layer"></a>
## Integrating a Database Layer

Venom's core does not depend on an ORM. A database package connects itself through a few hooks, all called from its provider's `register` method. VenomORM's provider shows the whole set:

```python
from venom.database import Database
from venom.http.exceptions import NotFound
from venom.notifications import useDatabaseNotificationModel


class DatabaseServiceProvider:
    def __init__(this, app):
        this.app = app

    def register(this):
        # What Database.connection() hands to the cache, the queue and the other framework parts
        Database.resolveConnectionsUsing(lambda name=None: DB.connection(name))

        # What RefreshDatabase does between tests
        Database.refreshUsing(VenomormRefresher())

        # Turn the ORM's "not found" exception into a 404 page
        NotFound.register(ModelNotFound)

        # The model behind user.notifications()
        useDatabaseNotificationModel(DatabaseNotification)

    def boot(this):
        pass
```

A model class can also offer `resolveRouteBinding(value, field=None)` as a class method, which route model binding calls to find the record for a URL parameter. With these hooks in place, another ORM can replace VenomORM: the application lists `dontDiscover = ['venomorm']` and adds the other ORM's provider.

> [!NOTE]
> The code generators that write ORM code, such as `make:model` and `make:migration`, write VenomORM code. With VenomORM missing or turned off, they refuse to run and say why.

<a name="framework-independent-packages"></a>
## Framework-Independent Packages

Not every package needs Venom. A library with no entry points and no dependency on `venom` works in any Python project, and a Venom provider can wrap it. `venom-auth` is built this way: the library itself has no dependencies and no Venom imports, and Venom's own auth layer wraps it. VenomORM, too, works without Venom; only its `venomorm.venom` module, the provider and commands, knows about the framework.

Splitting a package like this is worth considering: the core stays useful to everyone, and the Venom integration stays small.
