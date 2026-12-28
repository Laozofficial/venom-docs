# Contribution Guide

- [The One Rule](#the-one-rule)
- [Bug Reports](#bug-reports)
- [Design Decisions](#design-decisions)
- [Which Repository?](#which-repository)
- [Which Branch?](#which-branch)
- [Development Setup](#development-setup)
    - [Working on Several Packages](#working-on-several-packages)
- [Pull Requests](#pull-requests)
    - [Tests](#tests)
    - [Continuous Integration](#continuous-integration)
- [Security Vulnerabilities](#security-vulnerabilities)
- [Coding Style](#coding-style)
    - [camelCase and this](#camelcase-and-this)
    - [Reserved Words](#reserved-words)
    - [Visibility Markers](#visibility-markers)
    - [Readable Names](#readable-names)
    - [Docstrings](#docstrings)
    - [Errors That Teach](#errors-that-teach)
    - [Linting](#linting)
    - [Punctuation](#punctuation)
- [Package Rules](#package-rules)
- [Commit Messages](#commit-messages)
- [License](#license)

<a name="the-one-rule"></a>
## The One Rule

Venom is Laravel for people who have never written Python. Every contribution is checked against
one rule:

> When a Laravel way and a Pythonic way disagree, Venom does it the Laravel way, unless Python makes
> it impossible.

The target user has never written Python and should never have to notice they are. Ties go to
Laravel, always. If Laravel has a name for something, Venom uses that name. If Artisan has a flag
for something, the Venom command uses the same flag.

<a name="bug-reports"></a>
## Bug Reports

Pull requests are welcome, and a pull request with a failing test is the most useful bug report there
is.

When you do file an issue, open it on the GitHub repository of the package that misbehaves (see
[Which Repository?](#which-repository)) and include a title and a clear description, the versions you
run (`venom about` prints them), and the smallest piece of code that shows the problem.

<a name="design-decisions"></a>
## Design Decisions

Venom's design is written down in `docs/design.md` in the framework repository, its constitution.
Read it before you propose an API: every proposal is checked against it. It covers who Venom is for,
the naming rules, the declarative models and migrations, `ctx`, routing, sync by default, Fang, the
generators, errors that teach, and why the ORM is swappable.

The decisions in it were made deliberately. To reopen one, open an issue that makes the case. Do not
open a pull request that changes a settled decision.

<a name="which-repository"></a>
## Which Repository?

Venom is split into repositories the way Laravel is, one per layer:

| Repository | What belongs there |
|---|---|
| [venom](https://github.com/Laozofficial/venom) | The framework: routing, `ctx`, controllers, middleware, sessions, mail, events, cache, queues, storage, notifications, scheduling, the HTTP client, resources, and the framework's commands and generators. |
| [venom-console](https://github.com/Laozofficial/venom-console) | The `Command` base class, signature parsing, output, the `venom` executable and `venom new`. |
| [venomorm](https://github.com/Laozofficial/venom-orm) | Models, relationships, the query and schema builders, migrations, seeders, factories, the `migrate` and `db:seed` commands, and the Venom bridge. |
| [venom-fang](https://github.com/Laozofficial/venom-fang) | The Fang compiler and renderer. |
| [venom-auth](https://github.com/Laozofficial/venom-auth) | Guards, user providers, hashing, `Gate` and policies, password resets, Sanctum, JWT, Passport, Socialite and hosted identity providers. |
| [venom-validator](https://github.com/Laozofficial/venom-validator) | The validator, its rules, `Rule`, `Password`, `MessageBag` and file rules. |

<a name="which-branch"></a>
## Which Branch?

Each release line lives on its own branch: `1.x` today, `0.x` before it. The `main`
branch is where work lands first; the line's branch follows it.

- **Bug fixes** go to the oldest supported branch that has the bug (today, `0.x` for security fixes and serious bugs, otherwise `1.x`). They are merged
  forward from there, so every supported line receives them.
- **Changes for the next line**, including anything that could break an existing application, go to
  `main`.

A change must never break an application on its line: only a new first number (1.x to 2.0) may break
things, as the [release notes](/docs/{{version}}/releases#versioning-scheme)
explain.

<a name="development-setup"></a>
## Development Setup

Every repository installs the same way. Clone it, install it in editable mode with its `dev` extra,
and run the tests:

```shell
git clone https://github.com/Laozofficial/venom
cd venom
pip install -e ".[dev]"
pytest
```

The `dev` extra brings `pytest` and `ruff`. The framework's `dev` extra also brings `httpx`, for the
HTTP test client, and VenomORM, so the database tests can run.

<a name="working-on-several-packages"></a>
### Working on Several Packages

A change often touches two packages, for example a new validation rule and the framework code that
uses it. Clone both side by side and install each one editable into the same environment:

```shell
git clone https://github.com/Laozofficial/venom
git clone https://github.com/Laozofficial/venom-validator
pip install -e "./venom-validator[dev]"
pip install -e "./venom[dev]"
```

The framework then imports your working copy of `venom-validator`. Open one pull request in each
repository, and say in each that it needs the other.

<a name="pull-requests"></a>
## Pull Requests

Every change lands through a pull request. Before you open one:

- `pytest` passes.
- New public methods have a one-line docstring and an entry in these docs.
- Any new exception a user can see carries a plain-English message and a docs link.

<a name="tests"></a>
### Tests

Tests use pytest and live in each repository's `tests` folder. A few habits keep them reliable:

- VenomORM's tests run on SQLite, with no database server. The MySQL and PostgreSQL grammars are
  covered by `toSql()` assertions.
- venom-fang's tests render real views from `tests/views`; an inline template string is fine for a
  test of one directive.
- venom-auth's tests never touch the network: every outbound HTTP call goes through
  `venom_auth.http.Http`, which tests fake.
- Framework tests build small throwaway projects and boot them, so every feature is tested the way an
  application uses it.

<a name="continuous-integration"></a>
### Continuous Integration

Every pull request, and every push to `main` or a release branch, runs the test suite on Python 3.11
to 3.15. The workflow installs the sibling packages from their repositories at the branch the
pull request targets, so a pull request against `1.x` is tested against the `1.x` branches of every
package.

<a name="security-vulnerabilities"></a>
## Security Vulnerabilities

If you discover a security vulnerability, do not open a public issue or pull request. Use GitHub's
private vulnerability reporting on the affected repository (**Security**, then **Report a
vulnerability**). You will get an answer within a week.

<a name="coding-style"></a>
## Coding Style

Venom code is read by people who learned Laravel first, so it is written the way a Laravel developer
expects to read it.

<a name="camelcase-and-this"></a>
### camelCase and this

The public API is camelCase, with Laravel's names: `findOrFail`, `orderBy`, `apiResource`, `whereHas`,
`createToken`. Methods take `this`, never `self`, in framework code, generated code and docs. Python
does not care what the first parameter is called; Laravel developers do.

```python
from venom import Controller, ctx


class PostController(Controller):
    def index(this, request: ctx.Request):
        return {'page': request.integer('page', 1)}
```

<a name="reserved-words"></a>
### Reserved Words

When a Laravel name collides with a Python keyword, add a trailing underscore and, where it helps,
a readable alias: `with_()` (alias `load()`), `exclude()` for Laravel's `except()`. The `throw()`
helper exists so a beginner never has to meet `raise`:

```python
from venom import throw
from venom.http.exceptions import HttpException

throw(HttpException(403, 'Only editors may publish.'))
```

<a name="visibility-markers"></a>
### Visibility Markers

`@public`, `@protected` and `@private` mark methods so a Venom class reads like a Laravel class.
They are documentation only and nothing enforces them. A leading underscore (`_name`) is the real
"do not call this from outside" signal. Generated code puts `@public` on every method:

```python
from venom import ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        pass
```

<a name="readable-names"></a>
### Readable Names

Use readable variable names everywhere. No single-letter loop variables, and nothing that reads as if
a machine wrote it: `for migration in migrations:`, not `for m in ms:`.

<a name="docstrings"></a>
### Docstrings

Every new public method gets a one-line docstring that says what it does, in plain words, ideally with
the call a user would write:

```python
def user(this, guard: str | None = None) -> Any:
    """The logged-in user, from the default guard or the one named."""
```

<a name="errors-that-teach"></a>
### Errors That Teach

Every exception a user can meet explains itself: what went wrong, in plain English, and what to do
next. Console errors end with the command or change that fixes them. For example, an unknown
middleware name says:

```
Middleware [admin] is not registered. Add `app.middleware.alias('admin', YourMiddleware)`
in bootstrap/app.py or a service provider.
```

<a name="linting"></a>
### Linting

Every repository is linted with [ruff](https://docs.astral.sh/ruff/), with a line length of 100 and the
`E`, `F`, `W` and `I` rule sets. The `pep8-naming` rules are turned off on purpose, because the public
API is camelCase and methods take `this`:

```shell
ruff check .
```

<a name="punctuation"></a>
### Punctuation

Never use an em dash (the long dash) anywhere: code, comments, docs or commit messages. Use a comma,
a colon, parentheses or two sentences instead.

<a name="package-rules"></a>
## Package Rules

Each package adds a few rules of its own:

**venom-console**

- The package never imports the framework. Commands that need the framework live in the framework
  and register through the `venom.commands` entry point.
- Command names and option syntax match Artisan's.
- Every user-facing error message says what to do next.

**venomorm**

- Method names are Eloquent's. If Eloquent has it, spell it the same way.
- SQL is produced by a grammar, never by string concatenation in a model or builder method.
- Every query takes bindings; user values never go into SQL text.

**venom-fang**

- Directive names are Fang's. `@python` is the one addition, with `@php` kept as an alias so pasted
  templates work.
- Templates keep the `$`: `$post.author.name` is preferred, and `->` must keep working.
- The compiler emits plain Python a person can read in `storage/framework/views`. If the generated
  code is hard to follow, the compiler is wrong.
- Every error names the view and the template line.

**venom-auth**

- Names are Laravel's: `Auth.attempt`, `Gate.allows`, `Hash.make`, `Socialite.driver`. Hosted services
  that Laravel has no name for (WorkOS, Auth0, Clerk) use each vendor's own vocabulary.
- Nothing required beyond VenomORM. Hashing and HS256 and RS256 verification run on the standard
  library; bcrypt, argon2 and asymmetric signing are extras whose ImportError names the
  `pip install` to run.
- Secrets never land in the database in plain text: passwords, API tokens, client secrets and reset
  tokens are stored hashed.
- A guard sees the request only through the small interfaces in `guards.py`; the package never imports
  a web framework.

**venom (the framework)**

- The core never imports a package it does not need to start. An app with no ORM installed must boot
  and serve routes.
- Where the framework needs something from a package, it names a small contract and asks for whatever
  was registered for it. Nothing in the core checks `isinstance(x, venomorm.Model)`.

<a name="commit-messages"></a>
## Commit Messages

Describe the change in plain words, one topic per commit. The framework's history uses a short type
prefix (`feat:`, `fix:`, `chore:`) followed by what the change does for the user:

```
feat: raw SQL through DB works without an ORM
```

<a name="license"></a>
## License

Venom and every one of its packages is open-source software licensed under the MIT license, the same
license Laravel uses.
