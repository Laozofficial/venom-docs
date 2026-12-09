# Release Notes

- [Versioning Scheme](#versioning-scheme)
    - [Before 1.0](#before-1-0)
    - [After 1.0](#after-1-0)
- [Support Policy](#support-policy)
- [Release Branches and Tags](#release-branches-and-tags)
    - [How a Release Is Published](#how-a-release-is-published)
    - [Installing a Specific Release](#installing-a-specific-release)
- [The Packages Move Together](#the-packages-move-together)
- [Venom 0.0.1](#venom-0-0-1)
    - [The Packages in 0.0.1](#the-packages-in-0-0-1)
    - [What 0.0.1 Contains](#what-0-0-1-contains)
- [Changelogs](#changelogs)
- [Security Vulnerabilities](#security-vulnerabilities)

<a name="versioning-scheme"></a>
## Versioning Scheme

Venom and its packages follow [Semantic Versioning](https://semver.org/). Every release has a version
of three numbers, `MAJOR.MINOR.PATCH`, and every version is tagged in git as `vMAJOR.MINOR.PATCH`, for
example `v0.0.1`.

Venom follows Laravel's release policy. Releases are grouped into **lines**, and each line lives on a
branch of its own: `0.x` today, then `1.x`, `2.x` and so on. You pick a line once, when you create your
application, and every release inside that line is a safe upgrade.

<a name="before-1-0"></a>
### Before 1.0

While Venom is below 1.0, the second number is the one that breaks things:

| Change | Example | May break your app? |
|---|---|---|
| Third number | `0.0.1` to `0.0.2` | Never |
| Second number | `0.0.x` to `0.1.0` | Yes |

So a Venom 0.0.x application can always take the newest 0.0.x release without reading an upgrade
guide, and moving to 0.1 is a deliberate step.

<a name="after-1-0"></a>
### After 1.0

From 1.0 on, only the first number breaks things, exactly as with Laravel: `1.2.0` to `1.3.0` is safe,
`1.x` to `2.0` is an upgrade you plan for.

> [!NOTE]
> Laravel apps ask Composer for a line with a constraint such as `"laravel/framework": "^11.0"`. A
> Venom app does the same in its `pyproject.toml`, with pip's syntax: `"venom>=0.0.1,<0.1"`.

<a name="support-policy"></a>
## Support Policy

Each supported line gets bug fixes and security fixes. The support window for the current line is
measured from the 1.0 release:

| Version | Branch | Python | Bug Fixes Until | Security Fixes Until |
|---|---|---|---|---|
| 0.x | `0.x` | 3.11, 3.12, 3.13 | 1.0 plus 6 months | 1.0 plus 12 months |

Fixes land on the oldest supported branch first and are merged forward, so every supported line
receives them. The `main` branch holds the next line and is never released from directly.

Every package requires Python 3.11 or newer (`requires-python = ">=3.11"`), and the test suite runs on
Python 3.11, 3.12 and 3.13 for every pull request.

<a name="release-branches-and-tags"></a>
## Release Branches and Tags

Each repository has the same layout:

| Ref | Holds |
|---|---|
| `main` | The next line. Never released from. |
| `0.x` | The 0.x line. Every 0.x release is tagged from here. |
| `v0.0.1`, `v0.0.2`, ... | One tag per release, so any version can be installed, read and patched. |

Because each release is a tag, you can always look at exactly the code you are running:

```shell
git clone https://github.com/Laozofficial/venom
cd venom
git checkout v0.0.1
```

<a name="how-a-release-is-published"></a>
### How a Release Is Published

A release is published by pushing a version tag from a release branch:

```shell
git checkout 0.x
git tag v0.0.2
git push origin v0.0.2
```

The tag starts the repository's publish workflow. It first checks that the tag matches the `version`
in `pyproject.toml` (a tag `v0.0.2` on a package that says `version = "0.0.1"` stops the release), then
builds the package, uploads it to PyPI and creates the GitHub release with the built files attached.
The upload uses PyPI's trusted publishing, so no PyPI token is stored in the repository.

<a name="installing-a-specific-release"></a>
### Installing a Specific Release

Any release can be installed by its number:

```shell
pip install "venom==0.0.1"
```

Or the newest release of a line:

```shell
pip install "venom>=0.0.1,<0.1"
```

Before a release reaches PyPI, the same code can be installed from GitHub. Install from the line's
branch, not from `main`:

```shell
pip install "venom @ git+https://github.com/Laozofficial/venom.git@0.x"
```

`venom new` does exactly this on its own when the packages cannot be found on PyPI: it installs
every package from its repository's `0.x` branch instead.

<a name="the-packages-move-together"></a>
## The Packages Move Together

Venom is split into packages the way Laravel is split into `illuminate/*` components, and they are
released together, with the same version numbers. The framework depends on each package within the
current line:

```toml
dependencies = [
    "venom-console>=0.0.1,<0.1",
    "venom-fang>=0.0.1,<0.1",
    "venom-auth>=0.0.1,<0.1",
    "venom-validator>=0.0.1,<0.1",
    "starlette>=0.40",
    "uvicorn[standard]>=0.30",
    "a2wsgi>=1.10",
]
```

A new application lists the framework and its ORM with the same kind of constraint. The
`pyproject.toml` that `venom new` writes for a MySQL app looks like this:

```toml
[project]
name = "blog"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["venom>=0.0.1,<0.1", "venomorm[mysql]>=0.0.1,<0.1"]
```

Upgrading therefore never pulls in a breaking release by surprise: pip may only choose a release of
the line the app was made with.

<a name="venom-0-0-1"></a>
## Venom 0.0.1

Venom 0.0.1 was released on December 9, 2026. It is the first release of the framework and of every
package.

<a name="the-packages-in-0-0-1"></a>
### The Packages in 0.0.1

| Package | Version | What it owns |
|---|---|---|
| `venom` | 0.0.1 | The framework: routing, `ctx`, controllers, middleware, sessions, mail, events, cache, queues, storage, notifications, scheduling, the HTTP client, API resources, localisation and the framework's own commands. |
| `venom-console` | 0.0.1 | The command framework and the `venom` executable, including `venom new`. |
| `venomorm` | 0.0.1 | VenomORM, the default ORM: models, relationships, the query and schema builders, migrations, seeders, factories, the `migrate` and `db:seed` commands, and the provider that connects it to Venom. |
| `venom-fang` | 0.0.1 | The Fang compiler and renderer. |
| `venom-auth` | 0.0.1 | Authentication: sessions, API tokens, JWT, an OAuth2 server, social login and hosted identity providers. |
| `venom-validator` | 0.0.1 | Laravel's validator: the rules, the `Rule` and `Password` builders, `MessageBag` and file rules. |

<a name="what-0-0-1-contains"></a>
### What 0.0.1 Contains

**Getting started.** `venom new` creates a project with Laravel's folder layout, asks which database
the app will use (SQLite, MySQL, MariaDB or PostgreSQL), writes the matching `.env`, creates a virtual
environment, installs the framework into it and initialises git. `venom serve` runs the app with
automatic reloading. `venom tinker` opens a Python prompt inside the booted application.

**Routing and HTTP.** `Route.get`, `post`, `put`, `patch`, `delete`, `options`, `any` and `match`;
`resource` and `apiResource` with `only` and `exclude`; named routes; groups written as
`with Route.prefix('admin').middleware('auth').group():`; route model binding through
`resolveRouteBinding`; a middleware pipeline with groups, aliases and parameters; controllers whose
actions receive their arguments by type hint through [`ctx`](/docs/{{version}}/ctx); form requests
that validate before the action runs; and API resources in Laravel's paginated JSON shape.

**Views.** Fang templates with `@extends`, `@section`, `@include`, `@foreach` and `$loop`,
`<x-component>` tags with slots and `@props`, `@push` and `@stack`, and custom directives.

**Database.** VenomORM models with fillable attributes, casts, scopes, accessors, soft deletes, events,
every Eloquent relationship and eager loading; declarative migrations; seeders and factories; and
`from venom import DB` for raw SQL, even with no ORM installed.

**Security.** Sessions and cookies, CSRF protection in the `web` group, authentication with session,
token (Sanctum), JWT, OAuth2 (Passport) and social login (Socialite) guards, `Gate` and policies,
password hashing and resets, and the `auth`, `guest`, `verified`, `can`, `throttle` and token ability
middleware.

**Validation.** Laravel's rule strings such as `'required|string|max:255'`, nested and wildcard
fields, rule objects, custom rules, and error messages flashed back to forms or returned as 422 JSON.

**Everything else in the core.** Mail with mailables and Markdown mail, events and listeners, cache
stores with locks and rate limiting, queues and jobs, file storage on local and S3 disks, notifications,
the task scheduler, logging channels, localisation, the HTTP client with fakes, and the `Str`, `Arr`,
`Collection` and `Carbon` helpers.

**Errors that teach.** With debug mode on, an unhandled exception renders a page that explains the
mistake in plain English, suggests a fix and shows your own code with the framework's frames folded
away.

**Deployment.** Every application is both an ASGI app (`public/index.py`, `app`) and a WSGI app
(`public/index.py`, `application`), with `passenger_wsgi.py` for cPanel and Plesk and
`venom install:apache` for plain Apache with CGI. See the [deployment](/docs/{{version}}/deployment)
documentation.

<a name="changelogs"></a>
## Changelogs

Every repository keeps a `CHANGELOG.md` in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
format, newest release first, with an `[Unreleased]` section on top for changes that have landed on the
branch but are not tagged yet. Each release entry links to its GitHub release, and the `[Unreleased]`
heading links to a comparison between the last tag and the `0.x` branch.

<a name="security-vulnerabilities"></a>
## Security Vulnerabilities

If you discover a security vulnerability in Venom or one of its packages, please do not open a public
issue. Use GitHub's private vulnerability reporting on the affected repository (**Security**, then
**Report a vulnerability**). You will get an answer within a week. Fixes are released on every
supported line, as described in the [support policy](#support-policy).
