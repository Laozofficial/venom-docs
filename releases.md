# Release Notes

- [Versioning Scheme](#versioning-scheme)
    - [Below 1.0](#before-1-0)
- [Support Policy](#support-policy)
- [Release Branches and Tags](#release-branches-and-tags)
    - [How a Release Is Published](#how-a-release-is-published)
    - [Installing a Specific Release](#installing-a-specific-release)
    - [Every Release Updates the Documentation](#every-release-updates-the-documentation)
- [The Packages Move Together](#the-packages-move-together)
- [Venom 1.0.0](#venom-1-0-0)
    - [Upgrading to 1.0.0](#upgrading-to-1-0-0)
- [Venom 0.0.31](#venom-0-0-31)
    - [Upgrading to 0.0.31](#upgrading-to-0-0-31)
- [Venom 0.0.30](#venom-0-0-30)
    - [Upgrading to 0.0.30](#upgrading-to-0-0-30)
- [Venom 0.0.29](#venom-0-0-29)
    - [Upgrading to 0.0.29](#upgrading-to-0-0-29)
- [Venom 0.0.28](#venom-0-0-28)
    - [Upgrading to 0.0.28](#upgrading-to-0-0-28)
- [Venom 0.0.27](#venom-0-0-27)
    - [Upgrading to 0.0.27](#upgrading-to-0-0-27)
- [Venom 0.0.26](#venom-0-0-26)
    - [Upgrading to 0.0.26](#upgrading-to-0-0-26)
- [Venom 0.0.25](#venom-0-0-25)
- [Venom 0.0.24](#venom-0-0-24)
- [Venom 0.0.23](#venom-0-0-23)
    - [Upgrading to 0.0.23](#upgrading-to-0-0-23)
- [Venom 0.0.22](#venom-0-0-22)
- [Venom 0.0.21](#venom-0-0-21)
- [Venom 0.0.20](#venom-0-0-20)
- [Venom 0.0.19](#venom-0-0-19)
- [Venom 0.0.18](#venom-0-0-18)
- [Venom 0.0.17](#venom-0-0-17)
- [Venom 0.0.16](#venom-0-0-16)
- [Venom 0.0.15](#venom-0-0-15)
- [Venom 0.0.14](#venom-0-0-14)
- [Venom 0.0.13](#venom-0-0-13)
- [Venom 0.0.12](#venom-0-0-12)
- [Venom 0.0.11](#venom-0-0-11)
    - [Upgrading to 0.0.11](#upgrading-to-0-0-11)
- [Venom 0.0.10](#venom-0-0-10)
- [Venom 0.0.9](#venom-0-0-9)
- [Venom 0.0.8](#venom-0-0-8)
    - [The Packages in 0.0.8](#the-packages-in-0-0-8)
    - [What 0.0.8 Adds](#what-0-0-8-adds)
    - [Upgrading to 0.0.8](#upgrading-to-0-0-8)
- [Venom 0.0.7](#venom-0-0-7)
    - [The Packages in 0.0.7](#the-packages-in-0-0-7)
    - [What 0.0.7 Adds](#what-0-0-7-adds)
    - [Upgrading to 0.0.7](#upgrading-to-0-0-7)
- [Venom 0.0.6](#venom-0-0-6)
    - [The Packages in 0.0.6](#the-packages-in-0-0-6)
    - [What 0.0.6 Adds](#what-0-0-6-adds)
    - [Upgrading to 0.0.6](#upgrading-to-0-0-6)
- [Venom 0.0.5](#venom-0-0-5)
    - [The Packages in 0.0.5](#the-packages-in-0-0-5)
    - [What 0.0.5 Adds](#what-0-0-5-adds)
    - [Upgrading to 0.0.5](#upgrading-to-0-0-5)
- [Venom 0.0.4](#venom-0-0-4)
    - [The Packages in 0.0.4](#the-packages-in-0-0-4)
    - [What 0.0.4 Adds](#what-0-0-4-adds)
    - [Upgrading to 0.0.4](#upgrading-to-0-0-4)
- [Venom 0.0.3](#venom-0-0-3)
- [Venom 0.0.2](#venom-0-0-2)
- [Venom 0.0.1](#venom-0-0-1)
    - [The Packages in 0.0.1](#the-packages-in-0-0-1)
    - [What 0.0.1 Contains](#what-0-0-1-contains)
- [Package Releases](/docs/{{version}}/package-releases)
- [Changelogs](#changelogs)
- [Security Vulnerabilities](#security-vulnerabilities)

<a name="versioning-scheme"></a>
## Versioning Scheme

Venom and its packages follow [Semantic Versioning](https://semver.org/). Every release has a version
of three numbers, `MAJOR.MINOR.PATCH`, and every version is tagged in git as `vMAJOR.MINOR.PATCH`, for
example `v0.0.1`.

Venom follows Laravel's release policy. Releases are grouped into **lines**, and each line lives on a
branch of its own: `0.x`, `1.x`, then `2.x` and so on. You pick a line once, when you create your
application, and every release inside that line is a safe upgrade.

Only the first number breaks things, exactly as with Laravel:

| Change | Example | May break your app? |
|---|---|---|
| Third number | `1.2.0` to `1.2.1` | Never |
| Second number | `1.2.0` to `1.3.0` | Never |
| First number | `1.x` to `2.0` | Yes, with an upgrade guide |

Which names this covers, and how a name is deprecated before it goes, is on the
[API Stability](/docs/{{version}}/stability) page.

> [!NOTE]
> Laravel apps ask Composer for a line with a constraint such as `"laravel/framework": "^11.0"`. A
> Venom app does the same in its `pyproject.toml`, with pip's syntax: `"venom-framework>=1.0,<2"`.

<a name="before-1-0"></a>
### Below 1.0

A package below 1.0, such as venom-ai, may break things when its second number changes (`0.0.x` to
`0.1.0`), never when its third does.

<a name="support-policy"></a>
## Support Policy

Each line gets bug fixes for 6 months and security fixes for 12 months after the next line is released:

| Version | Branch | Python | Bug Fixes Until | Security Fixes Until |
|---|---|---|---|---|
| 1.x | `1.x` | 3.11 to 3.15 | 2.0 plus 6 months | 2.0 plus 12 months |
| 0.x | `0.x` | 3.11 to 3.13 | June 28, 2027 | December 28, 2027 |

Fixes land on the oldest supported branch first and are merged forward, so every supported line
receives them.

Every package requires Python 3.11 or newer (`requires-python = ">=3.11"`), and the test suite runs on
Python 3.11 to 3.15 for every pull request.

<a name="release-branches-and-tags"></a>
## Release Branches and Tags

Each repository has the same layout:

| Ref | Holds |
|---|---|
| `main` | The newest code, where pull requests land. |
| `1.x` | The 1.x line, as of its newest release. |
| `0.x` | The 0.x line, for fixes until its support ends. |
| `v1.0.0`, `v1.0.1`, ... | One tag per release, so any version can be installed, read and patched. |

Because each release is a tag, you can always look at exactly the code you are running:

```shell
git clone https://github.com/Laozofficial/venom
cd venom
git checkout v1.0.0
```

<a name="how-a-release-is-published"></a>
### How a Release Is Published

A release is published by pushing a version tag from a release branch:

```shell
git checkout 1.x
git tag v1.0.1
git push origin v1.0.1
```

The tag starts the repository's publish workflow. It first checks that the tag matches the `version`
in `pyproject.toml` (a tag `v1.0.1` on a package that says `version = "1.0.0"` stops the release), then
builds the package, uploads it to PyPI and creates the GitHub release with the built files attached.
The upload uses PyPI's trusted publishing, so no PyPI token is stored in the repository.

<a name="installing-a-specific-release"></a>
### Installing a Specific Release

Any release can be installed by its number:

```shell
pip install "venom-framework==1.0.0"
```

Or the newest release of a line:

```shell
pip install "venom-framework>=1.0,<2"
```

Before a release reaches PyPI, the same code can be installed from GitHub. Install from the line's
branch, not from `main`:

```shell
pip install "venom-framework @ git+https://github.com/Laozofficial/venom.git@1.x"
```

`venom new` does exactly this on its own when the packages cannot be found on PyPI: it installs
every package from its repository's `1.x` branch instead.

<a name="every-release-updates-the-documentation"></a>
### Every Release Updates the Documentation

A release of any repository, the framework or a first-party package, goes out in this order:

1. **The change and its documentation.** The pull request that changes a package is matched by a
   pull request to [venom-docs](https://github.com/Laozofficial/venom-docs) that documents it. A
   feature nobody can read about is not finished.
2. **The changelog.** The `[Unreleased]` entries in the package's `CHANGELOG.md` move under a new
   `## [x.y.z] - date` heading, and the link references at the bottom gain the new version.
3. **The release notes.** A framework release adds a `Venom x.y.z` section to this page. A package
   release adds a `package x.y.z` section to [package releases](/docs/{{version}}/package-releases),
   under that package. A framework release that ships with new package versions names them, and
   each of those packages has its own entry too.
4. **The documentation is merged to the line's branch**, `1.x`, before any tag is pushed.
5. **The tags**, in dependency order: the packages first, the framework last, since the framework
   asks for the new package versions.
6. **The website is redeployed**, which is when the new pages and notes go live at
   [venom.twelveai.app](https://venom.twelveai.app).

Steps 2 to 4 are checked by machine. The publish workflow of every repository looks for the
version's heading in its `CHANGELOG.md`, and for the version's entry in the documentation on the
line's branch (an anchor such as `venom-orm-1-0-0` on the package releases page, or `venom-1-0-0` on
this page). If either is missing, the workflow stops before anything is uploaded to PyPI:

```text
Release notes for venom-orm 1.0.1 are not in the documentation yet.
Add a "venom-orm 1.0.1" section to package-releases.md in venom-docs and merge it to 1.x.
```

Merge the documentation, then run the failed workflow again from the repository's Actions page; the
tag does not need to be pushed again.

<a name="the-packages-move-together"></a>
## The Packages Move Together

Venom is split into packages the way Laravel is split into `illuminate/*` components. The framework
depends on each package within the current line:

```toml
dependencies = [
    "venom-console>=1.0,<2",
    "venom-fang>=1.0,<2",
    "venom-auth>=1.0,<2",
    "venom-validator>=1.0,<2",
    "venom-orm>=1.0,<2",
    ...
]
```

A package can release a fix on its own, so its third number may be ahead of the framework's.

A new application lists the framework and its ORM with the same kind of constraint. The
`pyproject.toml` that `venom new` writes for a MySQL app looks like this:

```toml
[project]
name = "blog"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["venom-framework>=1.0,<2", "venom-orm[mysql]>=1.0,<2"]
```

Upgrading therefore never pulls in a breaking release by surprise: pip may only choose a release of
the line the app was made with.

<a name="venom-1-0-0"></a>
## Venom 1.0.0

Venom 1.0.0 was released on December 28, 2026. It is the first stable release: every name, option,
command and config key these docs show keeps working in every 1.x release. The
[API Stability](/docs/{{version}}/stability) page is that promise in full.

- **Six packages at 1.0 together.** `venom-framework`, `venom-orm`, `venom-auth`, `venom-console`, `venom-fang`
  and `venom-validator`, with `venom-upgrade` alongside. venom-ai stays below 1.0 while the AI providers it wraps
  keep changing, and works with Venom 1.0.
- **Models say what a request may set.** `create`, `update` and `fill` refuse a model that declares neither `fillable`
  nor `guarded`. See [mass assignment](/docs/{{version}}/venomorm#mass-assignment).
- **The queue and the cache are signed.** A worker runs only what your application queued itself, and a model in a job is
  stored as its key and [read again](/docs/{{version}}/queues#queued-models). Cookie sessions are encrypted.
- **Closer to Laravel.** `route()`, `request.url()` and `request.fullUrl()` return absolute URLs, dates in JSON carry a
  timezone, collections keep their keys, `Cache.put()` without a time keeps the item, and `validated()` leaves out nested
  keys no rule names.
- **Dates mean one thing.** A date without a timezone is in your app's timezone everywhere: in models, the cache, the
  queue, signed URLs and Sanctum.
- **`APP_PREVIOUS_KEYS` works everywhere.** Sessions, signed URLs, the queue and the cache accept the old keys while you
  rotate, as encrypted values already did.
- **Added:** `select()` on collections, `serializeDate()` on models, `deleteWhenMissingModels` on jobs, `ttl` on cache
  stores, and `Http.withDigestAuth()` and `Http.maxRedirects()` that do what they say.
- **Python 3.11 to 3.15.** Every package is tested on all five.
- **Support.** 1.x gets security fixes until 12 months after 2.0. 0.x gets bug fixes until June 28, 2027, and security
  fixes until December 28, 2027.
- **Fixed: database cache values and locks could end early.** Expiry was rounded down to a whole second, so a value
  or a lock could end up to one second before its time, and a second holder could take a lock that was still held. The
  DynamoDB store had the same fault for values.

<a name="upgrading-to-1-0-0"></a>
### Upgrading to 1.0.0

Follow the [upgrade guide](/docs/{{version}}/upgrade#upgrading-to-1-0). It lists every change that can affect your
application, and `venom-upgrade` makes the edits that can be made for you.

<a name="venom-0-0-31"></a>
## Venom 0.0.31

Venom 0.0.31 was released on December 22, 2026. It fixes what went wrong when two requests did the same thing at the
same moment.

- The `file` cache works under simultaneous requests on Windows. They could fail with "Access is denied", which turned
  rate-limited routes into a 500.
- `increment()`, `add()` and locks on the `file`, `array` and `database` caches, and `increment()` on the `redis` cache,
  never lose a count or let two callers win.
- The [rate limiter](/docs/{{version}}/rate-limiting) counts every request that arrives together with others.
- A two-factor code sent twice at the same moment is accepted once.
- A `file` session can be read while it is being saved. The reader could find it empty, which logged the user out.
- Two requests can save the same new `database` session at once.

<a name="upgrading-to-0-0-31"></a>
### Upgrading to 0.0.31

```shell
pip install --upgrade "venom-framework>=0.0.31,<0.1"
```

**If you use the `database` cache**, the tables `cache:table` created before this release have no primary key. They keep
working, but `add()` and `Cache.lock()` can still have two winners until you add it:

```python
from venomorm import DB, Migration, Schema


class AddCachePrimaryKeys(Migration):
    def up(this):
        for name in ('cache', 'cache_locks'):
            DB.table(name).delete()
            with Schema.table(name) as table:
                table.primary('key')

    def down(this):
        for name in ('cache', 'cache_locks'):
            with Schema.table(name) as table:
                table.dropPrimary()
```

This empties the cache. Run it while nothing holds a lock.

**If several servers share one Redis cache**, update them together. Whole numbers are now stored as plain text, which
earlier versions cannot read.

<a name="venom-0-0-30"></a>
## Venom 0.0.30

Venom 0.0.30 was released on December 22, 2026. It fixes two problems in the test helpers.

- **`actingAs` with API guards.** `this.actingAs(user, 'api')` crashed with "'SanctumGuard' object has no
  attribute 'login'", and with a `jwt` guard the requests that followed were refused with a 401. A guard
  that keeps no session is now given the user in each request. See
  [session and authentication](/docs/{{version}}/http-tests#session-and-authentication).
- **`shouldSeed` replaces `seed`** as the attribute that runs `DatabaseSeeder` with `RefreshDatabase`. The
  old name was also the `seed()` method, so type checkers rejected every class that used both `TestCase`
  and `RefreshDatabase`. See
  [seeding before every test](/docs/{{version}}/database-testing#seeding-before-every-test).

<a name="upgrading-to-0-0-30"></a>
### Upgrading to 0.0.30

```shell
pip install --upgrade "venom-framework>=0.0.30,<0.1"
```

Nothing in your app needs to change. `seed = True` on a test class still works, but a type checker
flags it, so rename it to `shouldSeed = True`.

<a name="venom-0-0-29"></a>
## Venom 0.0.29

Venom 0.0.29 was released on December 22, 2026. It tells people who type a two-factor code twice what to do,
instead of calling a right code wrong.

- **Used two-factor codes.** A code works once, so the code that just logged someone in is refused when
  they type it again. The challenge page called it "not valid", which sounds like a wrong secret. It now
  says "You have already used that code. Wait for the next one in your app, then try again." Used codes
  are still refused.
- **`user.twoFactorCodeWasUsed(code)`** tells the two cases apart on your own pages. See
  [logging in](/docs/{{version}}/authentication#the-two-factor-challenge).

<a name="upgrading-to-0-0-29"></a>
### Upgrading to 0.0.29

```shell
pip install --upgrade "venom-framework>=0.0.29,<0.1"
```

Nothing in your app needs to change. If you ran `venom install:two-factor` before, your app has its own
`TwoFactorChallengeController`: to show the new message, replace the end of its `store` method with

```python
if request.filled('recovery_code'):
    return redirect().back().withErrors({'recovery_code': 'That code is not valid.'})
if user.twoFactorCodeWasUsed(request.input('code')):
    return redirect().back().withErrors({
        'code': 'You have already used that code. Wait for the next one in your app, then try again.',
    })
return redirect().back().withErrors({'code': 'That code is not valid.'})
```

and keep the user the method checks first: `user = TwoFactor.challengedUser(request)`.

<a name="venom-0-0-28"></a>
## Venom 0.0.28

Venom 0.0.28 was released on December 22, 2026. It corrects the type hints of the calls that never
return, so Pyright, Pylance and mypy stop reporting errors in correct code. Nothing changes when your
app runs.

- **`abort()`** is typed `NoReturn` instead of `Any`. A type checker now knows that a guard that aborts
  ends there:

```python
loginCode = LoginCode.where('email', email).first()

if loginCode is None:
    abort(422, 'Ask for a code first.')

loginCode.update({'used': True})    # no longer: "update" is not a known attribute of "None"
```

- **`dd()` and `Benchmark.dd()`** are typed `NoReturn` too, and so is `this.fail()` in a command
  (venom-console 0.0.10).
- `abortIf` and `abortUnless` still return `None`, because they raise only when the condition holds.

<a name="upgrading-to-0-0-28"></a>
### Upgrading to 0.0.28

```shell
pip install --upgrade "venom-framework>=0.0.28,<0.1"
```

Nothing in your app needs to change. If you worked around the old hint with `raise abort(...)`, an
`assert` or a `# type: ignore`, you can remove it.

<a name="venom-0-0-27"></a>
## Venom 0.0.27

Venom 0.0.27 was released on December 22, 2026. It gets the framework and its packages ready for 1.0
on every platform: the tests now run on Linux, Windows and macOS, and running them there found two
bugs on Windows, fixed in this release.

- **Templates on Windows** (venom-fang 0.0.7). A template saved twice within one tick of the file
  system's clock kept showing the old version. Fang now looks at the file's size as well as its time.
- **Time zones on Windows.** Carbon, scheduled tasks in a time zone and the `timezone` validation rule
  failed with `ZoneInfoNotFoundError`, because Windows has no time zone database of its own. The
  `tzdata` package is now installed on Windows.
- **Type hints.** venom-fang, venom-console, venom-auth and venom-validator ship a `py.typed` marker, as
  the framework and the ORM already did, so mypy and Pyright read their type hints.
- **Starlette.** Venom asks for `starlette>=0.40,<2`, so a future Starlette 2 cannot break your app
  before Venom has been tested with it. The whole test suite passes on Starlette 0.40.
- **Password confirmation.** The `password.confirm` window no longer ends up to a second early when
  the password was confirmed late in a second.
- **`Password`.** `from venom import Password` is the password reset broker, as before and as the
  [docs](/docs/{{version}}/passwords) say. The `Password` validation rule is
  `from venom_validator import Password`; `venom` no longer imports it only to hide it.

<a name="upgrading-to-0-0-27"></a>
### Upgrading to 0.0.27

```shell
pip install --upgrade "venom-framework>=0.0.27,<0.1"
```

Nothing in your app needs to change.

<a name="venom-0-0-26"></a>
## Venom 0.0.26

Venom 0.0.26 was released on December 22, 2026. It is a security release: the fixes from the
security review on the way to 1.0, across the framework and four of its packages. Every app should
upgrade.

- **Sessions need an `APP_KEY`.** Without one, session cookies were signed with an empty key, and with
  the `cookie` session driver a visitor could write their own session, logged-in user included.
  Sessions now refuse to start without a key; `venom key:generate` writes one.
- **CSRF.** The check was skipped whenever `APP_ENV` was `testing`, so a server started that way had
  no CSRF protection. It is now skipped only while a test runner is running. A request with no
  session fails the check instead of passing it.
- **Trusted proxies.** `X-Forwarded-For`, `-Host` and `-Proto` are believed only from a
  [trusted proxy](/docs/{{version}}/requests#configuring-trusted-proxies). Before, any visitor could
  choose their own `request.ip()`, getting around IP rate limits, or the host in `url().current()`.
  Loopback and private networks are trusted by default, so apps behind nginx, Caddy or Docker keep
  working. New: `request.scheme()` and `request.secure()`.
- **Secure cookies on HTTPS.** Session and XSRF cookies get the Secure flag on HTTPS requests when
  `secure` is not set in `config/session.py`.
- **SQL operators** (venom-orm 0.0.13). An operator passed to `where()`, `having()`, `whereColumn()`,
  the date wheres or a join is checked against the operators the query builder knows. It used to be
  written into the SQL as given, so `where('price', request.input('op'), 5)` could carry SQL.
- **Upload paths** (venom-validator 0.0.4). `storeAs()` refuses a file name that would put the file
  outside its folder, such as `../../app/routes.py` from `getClientOriginalName()`.
- **Passport** (venom-auth 0.0.6). An authorization code issued for a redirect URI is exchanged only
  with that same `redirect_uri`.

<a name="upgrading-to-0-0-26"></a>
### Upgrading to 0.0.26

```shell
pip install --upgrade "venom-framework>=0.0.26,<0.1"
```

venom-framework 0.0.26 requires the fixed packages, so this one command brings them all. Then check
three things:

- **`APP_KEY` is set** in every environment. An app without one now stops at its first session.
- **Your proxy is trusted.** If the proxy in front of your app connects from a public address, list it
  in `TRUSTED_PROXIES`; otherwise `request.ip()` returns the proxy's address.
- **Secure cookies.** Apps made before 0.0.26 have `'secure': env('SESSION_SECURE_COOKIE', False)` in
  `config/session.py`. Change it to `env('SESSION_SECURE_COOKIE')` to get Secure cookies on HTTPS, or let
  [venom-upgrade 0.0.4](/docs/{{version}}/package-releases#venom-upgrade-0-0-4) make the change.

If a query now raises "is not a SQL operator the query builder accepts", the operator was never one
the builder supports: use one of `=`, `<`, `>`, `<=`, `>=`, `<>`, `!=`, `like`, `not like`, `ilike` or
the others the [query builder](/docs/{{version}}/queries) lists.

<a name="venom-0-0-25"></a>
## Venom 0.0.25

Venom 0.0.25 was released on December 21, 2026. It is the first release on the
road to 1.0, and it adds how a public name leaves Venom from now
on: deprecated first, removed later. A name that is going away keeps working for at least one minor
release, and every call to it warns with a `VenomDeprecationWarning` that says what to use instead:

```text
slugify() is deprecated since Blog 2.1.0 and will be removed in 3.0.0. Use Str.slug() instead.
```

- **Deprecation helpers.** `venom.support.deprecation` has `@deprecated` for functions, methods,
  coroutines and classes, `deprecatedAlias` for a renamed name, and `warnDeprecated` for an option or
  argument. Packages built on Venom can use them too.
- **The public API, written down.** The new [API Stability](/docs/{{version}}/stability) page says which
  names are public, lists every one of them, and explains how to make deprecation warnings fail your
  tests before an upgrade.

Nothing changes for your app: 0.0.25 only adds, so upgrading from 0.0.24 is safe.

<a name="venom-0-0-24"></a>
## Venom 0.0.24

Venom 0.0.24 was released on December 21, 2026. A forgotten `await` now shows in your editor while
you type. Installing Venom registers the `check:async` check with [flake8](https://flake8.pycqa.org)
as `VEN001`, so editors that run flake8 (the VS Code Flake8 extension, PyCharm, Neovim) underline the
call on the line where you wrote it:

```
app/Http/Controllers/ReportController.py:14:16: VEN001 User.find() is not awaited
```

- **Nothing to configure.** Install flake8 in your project's virtual environment and the check runs.
  If your flake8 configuration lists its codes with `select`, add `extend-select = VEN`. See
  [missing awaits in your editor](/docs/{{version}}/async#missing-awaits-in-your-editor).
- **The same rules as `venom check:async`.** Names that plain Python objects also have, such as `get`
  or `count`, are only reported on a class, a facade or a query, so `data.get("key")` is left alone.

Ruff does not load plugins; a project that lints only with Ruff keeps `venom check:async` in CI.

Nothing changes in your application, and no other package needs a new release:

```shell
pip install -U "venom-framework>=0.0.24,<0.1"
```

<a name="venom-0-0-23"></a>
## Venom 0.0.23

Venom 0.0.23 and VenomORM 0.0.12 were released on December 20, 2026. Async now works the way AdonisJS
does it: **one name for each call**. Inside async code you await the call you already know, and
everywhere else the same call runs sync, as it always has:

```python
user = await User.find(1)                      # in an async def
user = User.find(1)                            # anywhere else

await Storage.put("report.csv", contents)
await Mail.to(user).send(Welcome(user))
data = await request.validate({"title": "required"})
await ProcessPodcast.dispatch(podcast).onQueue("audio")
```

The second names that 0.0.21 and 0.0.22 gave these calls for async code are gone. `venom upgrade`
rewrites them for you; see [upgrading to 0.0.23](#upgrading-to-0-0-23).

- **Every call that waits on something can be awaited:** queries and models, queues, chains and
  batches, events and broadcasting, mail and notifications, cache, rate limiting and sessions,
  storage and uploads, the HTTP client, validation, auth, gates, hashing, password resets and
  two-factor, and raw SQL. The **Async** tab of the code samples shows each one.
- **A forgotten await is an error, never a silent bug.** Using what came back from a call you did not
  await raises `MissingAwait`, naming the call; a call whose result is dropped raises it at the next
  await, and an async action that leaves one behind fails its request. See
  [forgetting an await](/docs/{{version}}/async#forgetting-an-await).
- **`venom check:async`** reads your `async def` functions and lists every call that does I/O without
  `await`, with its file and line, before the code runs.
- Sync code keeps getting plain results wherever no event loop runs: sync controllers, middleware and
  listeners (they run on worker threads), commands and tests. Templates and error pages are rendered
  as sync code, so `auth().user()` in a template keeps working inside an async action.
- A mail transport, notification channel, cache store, session store or queue connection of your own
  can be written as `async def send(...)`: async code awaits it, sync code runs it to the end.
- New calls: VenomORM's quiet writes (`updateQuietly` and the rest), `loadSum`, `loadExists` and the
  other aggregate loaders, `loadMorph` and `fresh` on collections, `syncWithPivotValues`,
  `implode`, `explain`, `updateFrom`, `chunkByIdDesc`, `DB.unprepared` and `DB.affectingStatement`
  all work awaited. `morphMany().save()` in async code now sets the type column as well as the id.

<a name="upgrading-to-0-0-23"></a>
### Upgrading to 0.0.23

Update both packages together; Venom 0.0.23 needs VenomORM 0.0.12:

```shell
pip install -U "venom-framework[async]>=0.0.23" "venom-orm>=0.0.12"
```

Then let [venom-upgrade](https://github.com/Laozofficial/venom-upgrade) rewrite the async calls
written for 0.0.21 and 0.0.22 to the names they have now, keeping every `await`:

```shell
pip install -U venom-upgrade
venom upgrade --dry-run
venom upgrade
```

Calls handed to `runAsync` or `asyncio.run` become `runAsync(lambda: ...)`, so they still take their
async path. A method with one of the old names that your app defines itself, such as on a cache store
of your own, is left alone and listed in the report, with what to rename it to.

Run `venom check:async` afterwards to find any call in async code that is still missing its `await`.
Sync code needs no change.

<a name="venom-0-0-22"></a>
## Venom 0.0.22

Venom 0.0.22 was released on December 20, 2026. Nothing in your code has to change.

- **[Async raw SQL on `from venom import DB`](/docs/{{version}}/database#running-queries).**
  `select`, `insert`, `insertGetId`, `update`, `delete`, `transaction` and the rest can be awaited on
  the same facade. With VenomORM they use its async drivers; on the built-in connections they run on a
  worker thread.
- **`make:controller --api` validates off the event loop.** In an async app the generated `store`
  and `update` actions await `request.validate(...)`, so rules such as `exists` and `unique` no longer
  query the database on the loop.

The awaited calls had names of their own in this release; since [0.0.23](#venom-0-0-23) they use the
names above.

<a name="venom-0-0-21"></a>
## Venom 0.0.21

Venom 0.0.21 was released on December 20, 2026, with
[venom-orm 0.0.11](/docs/{{version}}/package-releases#venom-orm-0-0-11). It brings async to the whole
framework, and it is opt-in: an app that does not run `venom install:async` works exactly as before,
and sync code keeps working in an app that does.

- **[`venom install:async`](/docs/{{version}}/async#installation).** Adds the async drivers for your
  database, writes `config/async.py` and makes the `make:` commands write async classes. It never
  changes code you wrote.
- **[Async controllers and middleware](/docs/{{version}}/async#async-controllers).** An `async def`
  action or middleware runs on the event loop; sync ones still run on worker threads, and the two mix
  in one route. Async generators stream, and `response().stream()` and `response().eventStream()`
  are new.
- **Async calls across the framework.** The HTTP client, cache, Redis, sessions, mail, storage,
  queues, events and notifications can be awaited, such as `await Http.get(url)` and
  `await Cache.remember(...)`. They are native where an async library exists and run on a worker
  thread where none does. See [async in the rest of Venom](/docs/{{version}}/async#async-in-the-rest-of-venom).
- **[Async queries](/docs/{{version}}/venomorm-async)** in VenomORM: `await User.where(...).get()`,
  `await user.save()`, `await DB.transaction(...)` and the rest, on SQLite, PostgreSQL and MySQL.
- **`await request.validate()`**, async test methods, the blocking warning and the thread pool size.
  See [not blocking the event loop](/docs/{{version}}/async#not-blocking-the-event-loop) and
  [testing async code](/docs/{{version}}/async#testing-async-code).

This release gave the awaited calls names of their own. Since [0.0.23](#venom-0-0-23) each call has one
name, shown above, and `venom upgrade` rewrites code written for 0.0.21.

<a name="venom-0-0-20"></a>
## Venom 0.0.20

Venom 0.0.20 was released on December 12, 2026, with
[venom-orm 0.0.10](/docs/{{version}}/package-releases#venom-orm-0-0-10) and
[venom-console 0.0.7](/docs/{{version}}/package-releases#venom-console-0-0-7). Nothing in your code
has to change.

- **[Precognition](/docs/{{version}}/precognition).** Live validation from the front end: the
  `precognitive` middleware validates a request sent with the `Precognition` header and stops before
  the action. `venom install:precognition` writes a small browser helper.
- **[`venom lang:publish`](/docs/{{version}}/localization#publishing-the-language-files).** The
  framework ships its `auth`, `pagination`, `passwords` and `validation` lines, and the command copies
  them into `lang/en` for you to change. A line in your file wins over the built-in one.
- **[Prompts](/docs/{{version}}/prompts).** `text`, `select`, `multiselect`, `suggest`, `search`,
  `spin` and the rest of Laravel Prompts, in `venom.prompts` and on every command. Tests answer them
  with `expectsQuestion`, `expectsChoice` and the new `expectsSearch`.
- **[`venom test --parallel`](/docs/{{version}}/testing#running-tests-in-parallel).** `venom test`
  runs your tests; `--parallel` runs them in several processes, each with a test database of its own.
- **[Model broadcasting](/docs/{{version}}/broadcasting#model-broadcasting).** A model with the
  `BroadcastsEvents` mixin broadcasts its own created, updated and deleted events.
- **[Typing](/docs/{{version}}/venomorm-types).** `auth().user()` reads as your own User model, and
  query chains keep the model's type: `User.where(...).first()` is `User | None`.
- `make:auth` and the starter kit write routes that only show a view with `Route.view()`.
- `expectsChoice(question, answer, choices)` now checks the choices offered, as Laravel does. A test
  that listed the wrong choices will fail until the list is corrected.

<a name="venom-0-0-19"></a>
## Venom 0.0.19

Venom 0.0.19 was released on December 12, 2026. Nothing in your code changes.

- [The error pages](/docs/{{version}}/errors#the-error-page-that-teaches) are set in the Outfit font:
  the page shown with `APP_DEBUG` on, and the plain status pages visitors see. Source code and file
  paths stay in a monospace font. The font is loaded from Google Fonts; without a connection the pages
  use the system's own font.

<a name="venom-0-0-18"></a>
## Venom 0.0.18

Venom 0.0.18 was released on December 12, 2026. It is about what you see when something goes wrong.
Nothing in your code changes.

- [The error page](/docs/{{version}}/errors#the-error-page-that-teaches) has a new layout, close to
  Laravel's: the exception at the top, the frames of the stack in a list on the left, and the source of
  the chosen frame on the right. Every frame can be opened, the framework's too. It has a light and a
  dark look and a "Copy as Markdown" button.
- Every error has a "Likely problem" box. It now also covers Python's everyday mistakes: a value that
  is `None`, a name that is not defined, a call with the wrong arguments, a missing attribute and
  more. A PHP function in a Fang template, such as `implode()`, is named for what it is, with the
  Python to write in its place.
- An error inside a Fang template shows the template's own lines.
- [Your own error pages](/docs/{{version}}/errors#custom-http-error-pages):
  `resources/views/errors/404.fang.html`, `500.fang.html` and so on are used when they exist, as in
  Laravel.
- In production the 500 page is the same plain "500 | Server Error" page the other HTTP errors had,
  and the log entry of the error carries a `likely_problem` line, so the cause can still be read.
- In tests, `actingAs`, `withSession` and `withCookie` work after a request has been made. Before,
  signing in as a second user in one test failed with `CookieConflict`.

<a name="venom-0-0-17"></a>
## Venom 0.0.17

Venom 0.0.17 was released on December 12, 2026, with
[venom-orm 0.0.9](/docs/{{version}}/package-releases#venom-orm-0-0-9) and
[venom-fang 0.0.6](/docs/{{version}}/package-releases#venom-fang-0-0-6). It makes HTML pages faster, after the
[benchmark against Laravel](https://venom.twelveai.app/benchmarks) showed that rendering a page was the
one place Venom was behind Laravel Octane. Nothing in your code changes.

- Templates are read once in production. After `venom view:cache`, which `venom optimize` runs, a
  template is read once per process and no longer checked for changes on every render, the way cached
  config and routes already work. `venom view:clear` goes back to checking. With `APP_DEBUG` on,
  templates are always checked, so nothing changes while you develop.
  `config('view.check_timestamps')` set to `True` or `False` overrides all of it. Run `venom optimize` on
  each deploy, as the [deployment guide](/docs/{{version}}/deployment) already says: a template changed without
  it is not picked up until the app restarts.
- The clean-up of expired session files no longer slows a busy site down. Only one request sweeps the
  folder at a time, and a request that finds a sweep running skips its turn.
- Printing a date in a template, such as `{{ $user->created_at }}`, is faster.
- With venom-orm 0.0.9, reading models and their attributes is faster too.

Also new this release: [AI agents](/docs/{{version}}/ai), in a package of their own, `venom-ai`.

<a name="venom-0-0-16"></a>
## Venom 0.0.16

Venom 0.0.16 was released on December 12, 2026, with
[venom-orm 0.0.8](/docs/{{version}}/package-releases#venom-orm-0-0-8). It fills in a set of tools
Laravel developers reach for, and takes the database layer to two new places.

- [Two-factor authentication](/docs/{{version}}/authentication#two-factor-authentication):
  `venom install:two-factor` adds authenticator app codes and recovery codes to login, with the
  settings page to turn them on and off.
- [Password confirmation](/docs/{{version}}/authentication#password-confirmation): the
  `password.confirm` middleware asks for the password again before a sensitive page.
- [Processes](/docs/{{version}}/processes): `Process.run('...')` runs other programs, with pools,
  pipes and fakes for tests.
- [Concurrency](/docs/{{version}}/concurrency): `Concurrency.run([...])` runs slow tasks at the
  same time and returns their results in order.
- [`Sleep`](/docs/{{version}}/helpers#sleep), [`Benchmark`](/docs/{{version}}/helpers#benchmarking),
  [`Fluent`](/docs/{{version}}/helpers#fluent) and [`Uri`](/docs/{{version}}/helpers#uri).
- The [`Redis`](/docs/{{version}}/redis) object: every Redis command, pipelines, transactions and
  pub/sub.
- Two more cache stores: [Memcached](/docs/{{version}}/cache#memcached) and
  [DynamoDB](/docs/{{version}}/cache#dynamodb).
- [Read and write connections](/docs/{{version}}/database#read-and-write-connections): reads go to
  your replicas and writes to the primary, with `sticky` so a request reads its own writes.
- [SQL Server](/docs/{{version}}/database#sql-server-configuration): the `sqlsrv` driver, for the
  query builder, VenomORM and migrations.

Nothing changes for an existing app. Read and write connections and SQL Server need
`venom-orm>=0.0.8`.

<a name="venom-0-0-15"></a>
## Venom 0.0.15

Venom 0.0.15 was released on December 11, 2026, with
[venom-fang 0.0.5](/docs/{{version}}/package-releases#venom-fang-0-0-5) and
[venom-console 0.0.6](/docs/{{version}}/package-releases#venom-console-0-0-6). It brings Vite, the
way Laravel has it. Put `@vite(['resources/css/app.css', 'resources/js/app.js'])` in your layout.
While `npm run dev` runs, a saved CSS or JavaScript file shows in the browser at once and a saved
view reloads the page; after `npm run build` the same directive links the versioned files. A new
project has `package.json` and `vite.config.js` ready, and nothing changes for an app that does not
use Vite. See [Asset Bundling](/docs/{{version}}/vite).

- A [starter kit](/docs/{{version}}/starter-kits): `venom install:starter-kit` writes login,
  registration, a dashboard and a profile page, styled with Tailwind.
- The `Vite` object: `Vite.asset()`, a CSP nonce, extra tag attributes, a custom build folder.
- `this.withoutVite()` in a test, so pages render without a build.
- New in Fang: [`@session`](/docs/{{version}}/fang#session-directives),
  [`@js`](/docs/{{version}}/fang#the-js-directive), `@lang` and `@choice`
  ([localization](/docs/{{version}}/localization#translations-in-blade)), and
  [`<x-dynamic-component>`](/docs/{{version}}/fang#dynamic-components).
- The framework now requires `venom-fang>=0.0.5`, and `venom new` writes the new floor.

<a name="venom-0-0-14"></a>
## Venom 0.0.14

Venom 0.0.14 was released on December 11, 2026, with
[venom-orm 0.0.7](/docs/{{version}}/package-releases#venom-orm-0-0-7) and
[venom-console 0.0.5](/docs/{{version}}/package-releases#venom-console-0-0-5). You can now choose
where each kind of class lives. The `[tool.venom.paths]` table in `pyproject.toml` moves models,
controllers, policies, migrations, seeders, factories, views or any other kind to the folder you
name. The generators write there, the code they write imports from there, and Venom finds the
classes there again. Every folder you leave out keeps Laravel's default, so an existing app needs no
change. See [Moving Folders](/docs/{{version}}/structure#moving-folders).

- `app.pathFor(kind)` and `app.moduleFor(kind, *names)` tell your own code where a kind lives.
- `make:controller` writes the base `Controller` into a controllers folder that has none yet.
- The framework now requires `venom-orm>=0.0.7`, and `venom new` writes the new floors.

<a name="venom-0-0-13"></a>
## Venom 0.0.13

Venom 0.0.13 was released on December 10, 2026, with
[venom-console 0.0.4](/docs/{{version}}/package-releases#venom-console-0-0-4). VenomORM is now
installed with the framework, as Eloquent is with Laravel: `pip install venom-framework` is enough,
and every project `venom new` creates requires `venom-framework>=0.0.13` and `venom-orm>=0.0.6`.
The `venomorm` extra still works, and an app that uses another ORM can still leave VenomORM out with
`dontDiscover = ['venomorm']`. Nothing else changed.

<a name="venom-0-0-12"></a>
## Venom 0.0.12

Venom 0.0.12 was released on December 10, 2026. It is a fix release: `venom-framework` now depends
on `httpx`, which Starlette's test client needs. Without it, the tests of a new app failed to start
in a fresh environment with "The starlette.testclient module requires the httpx2 package". Nothing
else changed, so upgrading is only `pip install -U venom-framework`.

<a name="venom-0-0-11"></a>
## Venom 0.0.11

Venom 0.0.11 was released on December 10, 2026, together with
[venom-orm 0.0.6](/docs/{{version}}/package-releases#venom-orm-0-0-6). It closes most of the
remaining distance to Laravel 12 in the framework core, and makes VenomORM a complete ORM that also
stands on its own.

**HTTP and routing**

- Route parameter constraints, custom binding keys (`{post:slug}`), scoped bindings, `Route.bind`,
  `Route.model`, `missing()`, subdomain routing, controller groups, singleton resources and shallow
  resources. See [routing](/docs/{{version}}/routing).
- Signed URLs and the `signed` middleware. See [URL generation](/docs/{{version}}/urls).
- CORS, encrypted cookies, middleware priority and terminable middleware. See
  [middleware](/docs/{{version}}/middleware).
- The `/up` health route, maintenance mode (`venom down` and `venom up`) and the `optimize`,
  `config:cache`, `route:cache` and `event:cache` commands. See [deployment](/docs/{{version}}/deployment).
- Exception settings in `bootstrap/app.py` with `withExceptions`. See [errors](/docs/{{version}}/errors).

**Services**

- Job batches, job middleware, timeouts, encrypted jobs and queue monitoring. See
  [queues](/docs/{{version}}/queues).
- Slack and Vonage notifications, a Slack log channel, a Redis session driver, and SFTP, FTP, scoped
  and read-only disks.
- New generators (`make:cast`, `make:observer`, `make:rule`, `make:provider`, `make:enum` and more),
  `vendor:publish`, `stub:publish` and `Artisan.call`. See [console](/docs/{{version}}/console).
- Testing helpers: database assertions, `this.artisan(...)` expectations, mocks and spies, time
  travel and `Exceptions.fake()`. See [testing](/docs/{{version}}/testing).

**VenomORM 0.0.6**

- Strict mode, global scope classes, unique ids (`HasUuids`, `HasUlids`), prunable models, class
  and enum casts, encrypted and hashed casts, relationship aggregates (`withCount`, `withSum`, ...),
  per-parent eager load limits, pivot models and the full query builder (JSON, full text, date
  conditions, subqueries, lateral joins, streaming with `lazyById` and cursor pagination).
- VenomORM works in Flask, FastAPI, Django or any script, with its own `venomorm` command. See
  [VenomORM outside Venom](/docs/{{version}}/venomorm-standalone).

<a name="upgrading-to-0-0-11"></a>
### Upgrading to 0.0.11

```shell
pip install --upgrade "venom-framework[venomorm]>=0.0.11,<0.1"
```

These changes can be noticed by an existing app:

- **Cookies are encrypted.** `EncryptCookies` now runs first in the `web` group. A cookie the app
  set before the upgrade does not decrypt, so it reads as absent once and is set again. The session
  cookie and `XSRF-TOKEN` stay as they were, so nobody is logged out. To keep a cookie plain text,
  for example one read by JavaScript, exclude it: `app.middleware.encryptCookies(exclude=['theme'])`.
- **`public/` only serves files that exist.** Earlier, every unmatched URL was handed to the static
  files and `Route.fallback` never ran. A fallback route now receives them.
- **Queued jobs time out after 60 seconds**, the default of Laravel's worker, unless the job sets
  `timeout`. Give a job that may run longer its own `timeout`, or `timeout = 0` for no limit.
- **`ThrottlesExceptions` counts its window in seconds**, as Laravel 12 does:
  `ThrottlesExceptions(10, 5 * 60)`.
- **On SQLite, `change()` and foreign keys added later work.** Migrations that skipped these on
  SQLite now rebuild the table. Run your migrations against a copy first if you relied on the skip.

<a name="venom-0-0-10"></a>
## Venom 0.0.10

Venom 0.0.10 was released on December 10, 2026, together with venom-auth 0.0.5 and venom-fang 0.0.4.
It completes Laravel's authorization helpers.

- **`this.authorize()` in controllers.** `this.authorize('update', post)` and
  `this.authorizeForUser(user, 'update', post)` on the base `Controller`. A denied check is a `403`.
  See [via controllers](/docs/{{version}}/authorization#via-controllers).
- **`user.can()` and `user.cannot()`.** Every `Authenticatable` user has `can`, `cannot`, `cant` and
  `canAny`. See [via the user model](/docs/{{version}}/authorization#via-the-user-model).
- **`@can`, `@cannot` and `@canany` in Fang**, with `@elsecan`, `@elsecannot` and `@elsecanany`, built
  in. If you registered your own `@can` with `Fang.if_` as the earlier docs showed, delete those lines:
  the built-in directives replace them. See [via Fang templates](/docs/{{version}}/authorization#via-blade-templates).

```shell
pip install --upgrade "venom-framework[venomorm]>=0.0.10,<0.1"
```

<a name="venom-0-0-9"></a>
## Venom 0.0.9

Venom 0.0.9 was released on December 10, 2026, together with venom-orm 0.0.5.

**Model types follow your models.** While `venom serve` runs, saving a model rewrites its
[model types](/docs/{{version}}/venomorm-types#keeping-them-up-to-date), so the editor knows a new
relationship or cast a moment later. Only in a project that already uses model types, and only under the
reloading development server.

```shell
pip install --upgrade "venom-framework[venomorm]>=0.0.9,<0.1"
```

<a name="venom-0-0-8"></a>
## Venom 0.0.8

Venom 0.0.8 was released on December 10, 2026, together with venom-orm 0.0.4. It teaches your editor
what your models contain.

<a name="the-packages-in-0-0-8"></a>
### The Packages in 0.0.8

| Package | Version | Import name |
|---|---|---|
| `venom-framework` | 0.0.8 | `venom` |
| `venom-orm` | 0.0.4 | `venomorm` |
| `venom-fang` | 0.0.3 | `fang` |
| `venom-console` | 0.0.3 | `venom_console` |
| `venom-auth` | 0.0.4 | `venom_auth` |
| `venom-validator` | 0.0.2 | `venom_validator` |

<a name="what-0-0-8-adds"></a>
### What 0.0.8 Adds

**Model types.** `venom model:types` writes a type stub for each model into a hidden `.venom/types`
folder. Your editor then knows every column with its type, every relationship with the model it returns,
and that `Post.findOrFail(1)` is a `Post`, and it flags a name such as `post.author_id` that the model
does not have. It is opt-in: nothing is written until you run it, and the stubs never affect how your
application runs. Once a project uses them, `venom migrate` keeps them up to date. See
[model types](/docs/{{version}}/venomorm-types).

**Schema columns.** `Schema.getColumns('posts')` lists each column with its type and whether it accepts
`NULL`.

**Typed collections.** `Collection` is generic, so `Collection[Post]` works in a type hint, and
`RelatedCollection`, the collection a to-many relationship returns, can be imported from `venomorm`.

<a name="upgrading-to-0-0-8"></a>
### Upgrading to 0.0.8

```shell
pip install --upgrade "venom-framework[venomorm]>=0.0.8,<0.1"
```

Nothing changes in an application that does not run `venom model:types`.

<a name="venom-0-0-7"></a>
## Venom 0.0.7

Venom 0.0.7 was released on December 10, 2026, together with venom-orm 0.0.3 and venom-console 0.0.3.
It brings models and migrations closer to Laravel.

<a name="the-packages-in-0-0-7"></a>
### The Packages in 0.0.7

| Package | Version | Import name |
|---|---|---|
| `venom-framework` | 0.0.7 | `venom` |
| `venom-orm` | 0.0.3 | `venomorm` |
| `venom-fang` | 0.0.3 | `fang` |
| `venom-console` | 0.0.3 | `venom_console` |
| `venom-auth` | 0.0.4 | `venom_auth` |
| `venom-validator` | 0.0.2 | `venom_validator` |

<a name="what-0-0-7-adds"></a>
### What 0.0.7 Adds

**Relationships as methods.** `def posts(this): return this.hasMany(Post)` works as in Laravel.
`user.posts` reads the rows, and `user.posts()` is the relationship, without loading the rows first.
Constraints written in the method apply to eager loading, `withCount`, `has` and `whereHas` too.
The class-attribute form, `posts = HasMany('Post')`, keeps working. See
[relationships](/docs/{{version}}/venomorm-relationships#defining-relationships).

**Migrations with `up` and `down` by default.** `make:migration create_flights_table` and
`make:model -m` write `up` and `down` with `Schema.create`, the same form as the users migration.
Declarative migrations still run. See [migration structure](/docs/{{version}}/migrations#migration-structure).

**Mass assignment as in Laravel.** A model may set `fillable` and `guarded` together, a key that is
not fillable is left out, `Model.unguard()` and `Model.unguarded(...)` open the guard for a moment, and
`Model.preventSilentlyDiscardingAttributes()` raises for any key left out. See
[mass assignment](/docs/{{version}}/venomorm#mass-assignment).

**Table names.** The generators use the same plural rules as the ORM, so `make:model Shelf -m` creates
`shelves`, not `shelfs`.

<a name="upgrading-to-0-0-7"></a>
### Upgrading to 0.0.7

```shell
pip install --upgrade "venom-framework[venomorm]>=0.0.7,<0.1"
```

Two small behaviour changes:

- A key in `guarded` is now left out of `create` and `fill`, as in Laravel, instead of raising
  `MassAssignmentException`. Call `Model.preventSilentlyDiscardingAttributes()` to keep an exception.
- A `withCount` alias is now in snake_case: `withCount('approvedComments')` gives
  `approved_comments_count`. A one-word relationship such as `comments` is unchanged.

<a name="venom-0-0-6"></a>
## Venom 0.0.6

Venom 0.0.6 was released on December 10, 2026, together with venom-auth 0.0.4. It adds broadcasting.

<a name="the-packages-in-0-0-6"></a>
### The Packages in 0.0.6

| Package | Version | Import name |
|---|---|---|
| `venom-framework` | 0.0.6 | `venom` |
| `venom-orm` | 0.0.2 | `venomorm` |
| `venom-fang` | 0.0.3 | `fang` |
| `venom-console` | 0.0.2 | `venom_console` |
| `venom-auth` | 0.0.4 | `venom_auth` |
| `venom-validator` | 0.0.2 | `venom_validator` |

<a name="what-0-0-6-adds"></a>
### What 0.0.6 Adds

**Broadcasting.** Events marked `ShouldBroadcast` go out to the browser on public, private and
presence channels. Venom has its own websocket server, `venom broadcast:serve`, which speaks the
Pusher protocol, so Laravel Echo and `pusher-js` connect to it unchanged. Pusher Channels, `log` and
`null` are the other drivers. `routes/channels.py` decides who may listen, broadcast notifications
reach the user's private channel, and `Broadcast.fake()` tests it all. `venom install:broadcasting`
sets it up. See [broadcasting](/docs/{{version}}/broadcasting).

**`venom make:test`.** Writes a feature test, or a unit test with `--unit`. See
[creating tests](/docs/{{version}}/testing#creating-tests).

**"1 min ago".** `diffForHumans(abbreviated=True)` and `abbreviatedDiffForHumans()` say "1 min ago" and
"3 hrs ago", and `Carbon.useAbbreviatedDiffForHumans()` makes that the default. See
[dates](/docs/{{version}}/dates).

**`auth()` on the injected auth.** venom-auth 0.0.4 makes `ctx.Auth` callable, so `auth().user()`
works in a controller as `auth.user()` does.

<a name="upgrading-to-0-0-6"></a>
### Upgrading to 0.0.6

```shell
pip install --upgrade "venom-framework>=0.0.6,<0.1"
```

Nothing in an app needs to change. To start broadcasting, run `venom install:broadcasting`.

<a name="venom-0-0-5"></a>
## Venom 0.0.5

Venom 0.0.5 was released on December 10, 2026, together with venom-auth 0.0.3. It adds encryption and
makes `ctx` types known to editors.

<a name="the-packages-in-0-0-5"></a>
### The Packages in 0.0.5

| Package | Version | Import name |
|---|---|---|
| `venom-framework` | 0.0.5 | `venom` |
| `venom-orm` | 0.0.2 | `venomorm` |
| `venom-fang` | 0.0.3 | `fang` |
| `venom-console` | 0.0.2 | `venom_console` |
| `venom-auth` | 0.0.3 | `venom_auth` |
| `venom-validator` | 0.0.2 | `venom_validator` |

<a name="what-0-0-5-adds"></a>
### What 0.0.5 Adds

**Encryption.** `Crypt.encrypt` and `Crypt.decrypt` for any JSON value, `Crypt.encryptString` and
`Crypt.decryptString` for strings, the `encrypt()` and `decrypt()` helpers, `Encrypter` and
`ctx.Crypt`. AES-256-CBC with an HMAC by default, AES-128-CBC and the GCM ciphers through
`config('app.cipher')`, and `APP_PREVIOUS_KEYS` for rotating the key. The payload is Laravel's, so
`encryptString` values move between a Laravel app and a Venom app that share a key. See
[encryption](/docs/{{version}}/encryption).

**Editors know the ctx types.** `auth: ctx.Auth` autocompletes `auth.user()`, `auth.check()` and
`auth.attempt()`, and type checkers no longer report "Attribute user is unknown". The same holds for
every other `ctx` type and for the `DB` facade's methods. See
[editor support](/docs/{{version}}/ctx#editor-support).

**Fixes.** `Carbon.add(1, 'centuries')` and `startOf('centuries')` work, and the fluent `numbers`,
`repeat`, `transliterate`, `markdown` and `inlineMarkdown` return a `Stringable`, so a chain goes on.

<a name="upgrading-to-0-0-5"></a>
### Upgrading to 0.0.5

```shell
pip install --upgrade "venom-framework>=0.0.5,<0.1"
```

Nothing in an app needs to change. The upgrade installs the `cryptography` package.

<a name="venom-0-0-4"></a>
## Venom 0.0.4

Venom 0.0.4 was released on December 9, 2026, together with venom-orm 0.0.2 and venom-fang 0.0.3. It
brings routing, models, dates and helpers closer to Laravel.

<a name="the-packages-in-0-0-4"></a>
### The Packages in 0.0.4

These versions go together. Installing `venom-framework==0.0.4` pulls in the right ones:

| Package | Version | Import name |
|---|---|---|
| `venom-framework` | 0.0.4 | `venom` |
| `venom-orm` | 0.0.2 | `venomorm` |
| `venom-fang` | 0.0.3 | `fang` |
| `venom-console` | 0.0.2 | `venom_console` |
| `venom-auth` | 0.0.2 | `venom_auth` |
| `venom-validator` | 0.0.2 | `venom_validator` |

<a name="what-0-0-4-adds"></a>
### What 0.0.4 Adds

**Optional route parameters.** `Route.get('/users/{name?}', greet)` answers `/users/ada` and `/users`,
and the action receives its default argument (or `None`) when the parameter is left off. Typed
parameters may be optional too: `{page:int?}`. `route()` leaves a missing optional parameter off,
raises a `ValueError` for a missing required one, fills typed parameters such as `{id:int}`, and puts
parameters the route does not have in the query string. See
[optional parameters](/docs/{{version}}/routing#parameters-optional-parameters).

**API routes answer in JSON.** Every route in `routes/api.py` is an API request (`request.isApi()`), so
validation failures, `abort()`, the `auth` middleware (401 instead of a redirect to the login page),
the `verified` middleware, authorization failures, throttling, unknown URLs under `/api` and server
errors all answer JSON, with or without an `Accept` header. Web routes are unchanged. See
[API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

**Models take their columns from the migration** (venom-orm 0.0.2). A model that sets neither
`fillable` nor `guarded` may be mass assigned every column of its table except the primary key and
the timestamps; other keys, such as `_token`, are left out. Boolean, date, datetime and JSON columns
are cast for you, and `Post.columns()` lists the columns. `venom make:model` no longer writes
`fillable = []`. See [columns from the migration](/docs/{{version}}/venomorm#columns-from-the-migration).

**Dates and time.** `Carbon`, Venom's own date class, gained a real method for every unit (`addDays`,
`subWeeks`, `addQuarter`, `addCenturies` and the rest), weekday arithmetic, `nthOfMonth` and its
relatives, rounding, `average`, more comparisons, `diffInWeekdays`, `ago`, `fromNow` and more formats.
It has a page of its own: [dates and time](/docs/{{version}}/dates).

**Numbers.** The new `Number` class formats numbers, percentages, currencies and file sizes, spells
numbers and ordinals, and more. See [numbers](/docs/{{version}}/numbers).

**Strings.** `Str.doesntStartWith`, `doesntEndWith`, `numbers`, `repeat`, `transliterate`, `markdown`,
`inlineMarkdown` and `toHtmlString`, and the fluent `classBasename`, `toDate`, `whenExactly`,
`whenNotExactly`, `whenIs` and `whenIsAscii`. See [strings](/docs/{{version}}/strings).

**Helpers.** `e`, `throw_if`, `throw_unless`, `transform`, `when`, `literal`, `once`, `object_get`,
`secure_url`, `secure_asset`, `windows_os`, `policy`, `dump` and `dd`. See [helpers](/docs/{{version}}/helpers).

**Fang templates are `.fang.html`** (venom-fang 0.0.3). A plain `.html` file is found too, and
`.fang.php` files are no longer found.

<a name="upgrading-to-0-0-4"></a>
### Upgrading to 0.0.4

```shell
pip install -U venom-framework
```

Two changes may need a moment of your time:

- Rename any template that still ends in `.fang.php` to `.fang.html`.
- An API client that relied on a redirect from a route in `routes/api.py`, for example to the login
  page, now receives JSON with a 401, 403, 404, 422 or 500 status instead.

A model that declares `fillable` or `guarded` behaves exactly as before.

<a name="venom-0-0-3"></a>
## Venom 0.0.3

Venom 0.0.3 was released on December 9, 2026.

**Every `ctx` type can be injected.** The types that were reserved now resolve: `ctx.Params` (route
parameters), `ctx.Files` (uploads), `ctx.View`, `ctx.Validator` and `ctx.Url`, and `ctx.Cache`,
`ctx.Db`, `ctx.Events`, `ctx.Log`, `ctx.Mail`, `ctx.Queue` and `ctx.Storage`, which are their facades,
so fakes apply to them too. See [the ctx namespace](/docs/{{version}}/ctx#available-types).

**More of Laravel's helpers.** The path helpers (`base_path`, `app_path`, `config_path`,
`database_path`, `lang_path`, `public_path`, `resource_path`, `storage_path`), `asset` (with
`ASSET_URL`), `to_route`, `request`, `app`, `blank`, `filled`, `value`, `with_`, `optional`, `tap`,
`retry`, `rescue`, `report`, `info` and `logger`. Views also receive `asset`, `blank`, `filled` and
`optional`. See [helpers](/docs/{{version}}/helpers).

<a name="venom-0-0-2"></a>
## Venom 0.0.2

Venom 0.0.2 was released on December 9, 2026.

**Form method spoofing.** A form that posts a hidden `_method` field, as `@method('PUT')` and
`@method('DELETE')` write, reaches the `PUT`, `PATCH` and `DELETE` routes, in urlencoded and multipart
forms alike (on 0.0.1 it answered `405`). API clients may send the `X-HTTP-Method-Override` header
instead, and `request.method` reports the spoofed method. See
[form method spoofing](/docs/{{version}}/routing#form-method-spoofing).

<a name="venom-0-0-1"></a>
## Venom 0.0.1

Venom 0.0.1 was released on December 9, 2026. It is the first release of the framework and of every
package.

<a name="the-packages-in-0-0-1"></a>
### The Packages in 0.0.1

| Package | Version | What it owns |
|---|---|---|
| `venom-framework` | 0.0.1 | The framework: routing, `ctx`, controllers, middleware, sessions, mail, events, cache, queues, storage, notifications, scheduling, the HTTP client, API resources, localisation and the framework's own commands. |
| `venom-console` | 0.0.1 | The command framework and the `venom` executable, including `venom new`. |
| `venom-orm` | 0.0.1 | VenomORM, the default ORM: models, relationships, the query and schema builders, migrations, seeders, factories, the `migrate` and `db:seed` commands, and the provider that connects it to Venom. |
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
heading links to a comparison between the last tag and the `main` branch.

<a name="security-vulnerabilities"></a>
## Security Vulnerabilities

If you discover a security vulnerability in Venom or one of its packages, please do not open a public
issue. Use GitHub's private vulnerability reporting on the affected repository (**Security**, then
**Report a vulnerability**). You will get an answer within a week. Fixes are released on every
supported line, as described in the [support policy](#support-policy).
