# Service Providers

- [Introduction](#introduction)
- [Writing Service Providers](#writing-service-providers)
    - [The Register Method](#the-register-method)
    - [The Boot Method](#the-boot-method)
    - [What a Provider Can Reach](#what-a-provider-can-reach)
- [Registering Providers](#registering-providers)
    - [Naming a Provider](#naming-a-provider)
    - [Load Order](#load-order)
- [Package Discovery](#package-discovery)
    - [Offering a Provider From a Package](#offering-a-provider-from-a-package)
    - [Opting Out of Package Discovery](#opting-out-of-package-discovery)
    - [Replacing the ORM's Provider](#replacing-the-orms-provider)
- [Provider Hooks](#provider-hooks)
    - [Adding Names to Tinker](#adding-names-to-tinker)

<a name="introduction"></a>
## Introduction

Service providers are where a Venom application sets itself up. Your own application and the
packages Venom is built from both use them.

"Set up" here means wiring things together when the application starts: defining gates, registering
rate limiters and Fang directives, adding middleware aliases, connecting the ORM to
`config/database.py`. Each provider is a class with two methods, `register` and `boot`, that the
application calls once while it boots.

A new application has one provider of its own, `app/Providers/AppServiceProvider.py`, listed in
`bootstrap/providers.py`. Installed packages bring their own: VenomORM's
`venomorm.venom.DatabaseServiceProvider` is loaded automatically when VenomORM is installed.

> [!NOTE]
> If you would like to learn more about how Venom works internally, read the
> [request lifecycle](/docs/{{version}}/lifecycle) page. It shows exactly where providers run.

<a name="writing-service-providers"></a>
## Writing Service Providers

All service providers extend `venom.ServiceProvider`, which gives them the application as
`this.app` and empty `register` and `boot` methods to override. Here is the provider every new
application starts with, without its comments:

```python
from venom import ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def register(this):
        pass

    @public
    def boot(this):
        pass
```

To add another provider, create a file in `app/Providers` with a class of the same name, re-export it
from `app/Providers/__init__.py`, and list it in `bootstrap/providers.py`:

```python
# app/Providers/BillingServiceProvider.py
from venom import ServiceProvider, public


class BillingServiceProvider(ServiceProvider):
    @public
    def boot(this):
        from venom import Gate

        Gate.define('manage-billing', lambda user: user.is_owner)
```

```python
# app/Providers/__init__.py
from .AppServiceProvider import AppServiceProvider
from .BillingServiceProvider import BillingServiceProvider
```

```python
# bootstrap/providers.py
providers = [
    'app.Providers.AppServiceProvider',
    'app.Providers.BillingServiceProvider',
]
```

<a name="the-register-method"></a>
### The Register Method

The `register` method runs early: after the configuration is loaded and the framework's own services
are configured, but before any route file runs and before any provider has booted. Use it to set up
things other code will rely on, such as connections and resolvers:

```python
from venom import ServiceProvider
from venom.database import Database
from venom.http.exceptions import NotFound


class MyOrmServiceProvider(ServiceProvider):
    def register(this):
        Database.resolveConnectionsUsing(lambda name=None: my_orm.connection(name))
        NotFound.register(my_orm.DoesNotExist)
```

Because other providers may not be registered yet, `register` should not use anything another
provider sets up. Leave that to `boot`.

<a name="the-boot-method"></a>
### The Boot Method

The `boot` method runs after every provider's `register`, after `routes/web.py`, `routes/api.py` and
`routes/console.py` have run, and after the listeners in `app/Listeners` are discovered. Everything in
the application exists by then, so `boot` is where most of your setup goes:

```python
from venom import Fang, Event, Gate, Limit, RateLimiter, ServiceProvider, public
from venomorm import Relation

from app.Listeners import SendWelcomeEmail
from app.Models import Post
from app.Policies import PostPolicy


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        # Authorization
        Gate.define('publish-posts', lambda user: user.is_editor)
        Gate.policy(Post, PostPolicy)

        # Rate limiters, used as .middleware('throttle:uploads')
        RateLimiter.for_('uploads', lambda request: Limit.perMinute(10).by(request.ip()))

        # Polymorphic columns store 'post' instead of the class name
        Relation.morphMap({'post': 'Post', 'user': 'User'})

        # Values every view receives
        Fang.share('supportEmail', 'help@example.com')

        # A listener registered by hand
        Event.listen('user.registered', SendWelcomeEmail)
```

Routes defined in `boot` are added after the route files' routes, outside the `web` and `api` groups,
so give them the middleware they need:

```python
from venom import Route

def boot(this):
    with Route.middleware('web').group():
        Route.get('/health', lambda: {'ok': True})
```

<a name="what-a-provider-can-reach"></a>
### What a Provider Can Reach

`this.app` is the `Application`. Through it a provider can reach the project's folders and the
middleware registry:

```python
def register(this):
    from app.Http.Middleware import EnsureUserIsSubscribed, TrackVisits

    this.app.middleware.alias('subscribed', EnsureUserIsSubscribed)
    this.app.middleware.appendToGroup('web', TrackVisits)

def boot(this):
    reports = this.app.storagePath('app', 'reports')
    reports.mkdir(parents=True, exist_ok=True)
```

The application's folder helpers are `path()`, `appPath()`, `configPath()`, `databasePath()`,
`publicPath()`, `resourcePath()`, `routesPath()` and `storagePath()`. Each accepts more path parts and
returns a `Path`.

<a name="registering-providers"></a>
## Registering Providers

Your application's providers are listed in `bootstrap/providers.py`, in a list named `providers`:

```python
"""Service providers to load, in order."""

providers = [
    'app.Providers.AppServiceProvider',
]
```

<a name="naming-a-provider"></a>
### Naming a Provider

A provider is named the Laravel way, as a dotted path ending in the class name. Venom accepts two
shapes:

- the module that holds the class, when the module has the class's name:
  `'app.Providers.AppServiceProvider'` finds class `AppServiceProvider` in
  `app/Providers/AppServiceProvider.py`;
- a class exported by a package: when there is no module of that name, `'app.Providers.AuditProvider'`
  finds class `AuditProvider` exported from `app/Providers/__init__.py`.

A full path to the class, such as `'app.Providers.BillingServiceProvider.BillingServiceProvider'`, also
works. If the class cannot be found, the application stops with an error that names the string from
`bootstrap/providers.py` and the file and class it expected.

<a name="load-order"></a>
### Load Order

Providers are created in this order:

1. providers discovered from installed packages, sorted by their entry point name;
2. the providers in your `providers` list, in the order you wrote them.

Then `register` is called on each, in that order, and later `boot` on each, in the same order. A
package's provider therefore always registers and boots before yours, so your `boot` can rely on
everything the package set up.

<a name="package-discovery"></a>
## Package Discovery

Installing a package that integrates with Venom is enough to load its provider, the way Laravel
discovers the providers a Composer package lists. Venom finds them through the `venom.providers`
entry point group of every installed package.

VenomORM is discovered this way. Its provider connects `config/database.py`, makes model dates
`Carbon` instances, lets the cache, session and queue database drivers use its connection, turns
`findOrFail` into a 404, sends model events to `Event`, wires paginators to the current request, runs
migrations for `RefreshDatabase` and gives `venom tinker` its names.

<a name="offering-a-provider-from-a-package"></a>
### Offering a Provider From a Package

To make your own package's provider discoverable, declare it in the package's `pyproject.toml`:

```toml
[project.entry-points."venom.providers"]
billing = "acme_billing.venom:BillingServiceProvider"
```

The name on the left (`billing`) is the name applications use to turn it off. The value points at the
provider class, `module:ClassName`. This is VenomORM's own declaration:

```toml
[project.entry-points."venom.providers"]
venomorm = "venomorm.venom:DatabaseServiceProvider"
```

A package's provider does not have to extend `venom.ServiceProvider`. Any class works that takes the
application in its constructor and has `register` and `boot` methods, so a package can offer one
without importing the framework at module level:

```python
class BillingServiceProvider:
    def __init__(this, app):
        this.app = app

    def register(this):
        pass

    def boot(this):
        pass
```

Both methods are called on every provider, so define both even when one does nothing.

<a name="opting-out-of-package-discovery"></a>
### Opting Out of Package Discovery

To stop a discovered provider from loading, name it in `dontDiscover` in `bootstrap/providers.py`:

```python
dontDiscover = ['venomorm']

providers = [
    'app.Providers.AppServiceProvider',
]
```

An entry in `dontDiscover` may be any of:

| Entry | Example |
|---|---|
| the entry point's name | `'venomorm'` |
| the name of the package that offers it | `'venomorm'`, `'acme-billing'` |
| the provider's dotted path | `'venomorm.venom.DatabaseServiceProvider'` |
| `'*'`, every discovered provider | `'*'` |

```python
# Load nothing automatically; list every provider yourself
dontDiscover = ['*']
```

If you list a discovered provider in your own `providers` list, it is loaded once, in your list's
position, instead of first:

```python
providers = [
    'venomorm.venom.DatabaseServiceProvider',
    'app.Providers.AppServiceProvider',
]
```

<a name="replacing-the-orms-provider"></a>
### Replacing the ORM's Provider

VenomORM is Venom's default ORM, not a requirement. To use another ORM, turn VenomORM's provider off
(or uninstall VenomORM) and register a provider that connects the other ORM to the framework's
contracts:

```python
# app/Providers/MyOrmServiceProvider.py
from venom import ServiceProvider
from venom.database import Database
from venom.http.exceptions import NotFound


class MyOrmServiceProvider(ServiceProvider):
    def register(this):
        # The cache, session and queue database drivers and the exists/unique rules use this connection
        Database.resolveConnectionsUsing(lambda name=None: my_orm.connection(name))
        # findOrFail-style errors answer 404
        NotFound.register(my_orm.DoesNotExist)
```

```python
# bootstrap/providers.py
dontDiscover = ['venomorm']

providers = [
    'app.Providers.MyOrmServiceProvider',
    'app.Providers.AppServiceProvider',
]
```

The generators that write VenomORM code (`make:model`, `make:migration`, `make:seeder`,
`make:factory`, `make:auth` and the `*:table` migrations) then refuse to run and say why.
`make:controller`, `make:request` and the other generators keep working. See
[database](/docs/{{version}}/database).

<a name="provider-hooks"></a>
## Provider Hooks

<a name="adding-names-to-tinker"></a>
### Adding Names to Tinker

`venom tinker` opens a Python prompt inside your application with every `venom` export, your
models, `app` and `config` already imported. A provider can add names of its own with a
`tinkerNames` method that returns a dict:

```python
from venom import ServiceProvider


class BillingServiceProvider(ServiceProvider):
    def tinkerNames(this):
        from app.Services.Invoices import Invoices

        return {'Invoices': Invoices}
```

```shell
venom tinker
>>> Invoices.overdue()
```

VenomORM's provider uses this hook to make `DB`, `Schema`, `Model` and the rest of VenomORM
available at the prompt.
