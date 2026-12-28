# API Stability

- [Introduction](#introduction)
- [What Counts as the Public API](#what-counts-as-the-public-api)
- [Breaking Changes](#breaking-changes)
- [Deprecations](#deprecations)
    - [Seeing Deprecation Warnings](#seeing-deprecation-warnings)
    - [Deprecating Names in Your Own Package](#deprecating-names-in-your-own-package)
- [The Public API](#the-public-api)
    - [Venom](#public-api-venom)
    - [VenomORM](#public-api-venomorm)
    - [Fang](#public-api-fang)
    - [Console](#public-api-console)
    - [Auth](#public-api-auth)
    - [Validation](#public-api-validation)

<a name="introduction"></a>
## Introduction

An app built on a framework needs to know which parts of it it can lean on. This page says which
names in Venom are public, how a public name is allowed to change, and how one is taken away. It is
the contract of Venom 1.x: nothing listed here breaks until 2.0.

<a name="what-counts-as-the-public-api"></a>
## What Counts as the Public API

A name is public when both of these are true:

- it is listed in its package's `__all__`, which is what `from venom import ...` offers, and the
  lists at the end of this page are made from;
- it is shown on a page of these docs.

Methods and attributes of a public class are public when the docs show them. Everything else is
internal, and can change in any release:

- any name that starts with an underscore, such as `_findAsync` or `_compile`;
- modules imported by path but not documented, such as `venom.foundation.kernel`;
- the exact text of error messages, and the HTML of the debug page;
- the files `venom new` generates. A new app gets the newest skeleton; an existing app keeps its own.

> [!NOTE]
> When you need something that is only internal, open an issue and say what you are building. A name
> that apps need is better made public, with docs, than relied on quietly.

<a name="breaking-changes"></a>
## Breaking Changes

Only a new first number may break your app, as the
[versioning scheme](/docs/{{version}}/releases#versioning-scheme) says. A 1.x app can always take the
newest 1.x release safely.

There are two exceptions. A security hole is closed even when an app relied on it, and a bug fix may
change what a call did when it did not do what these docs say. Both are called out in the release notes.

Every breaking change is listed in the [upgrade guide](/docs/{{version}}/upgrade), and where code
can be rewritten mechanically, `venom-upgrade` rewrites it for you:

```shell
pip install venom-upgrade
venom-upgrade
```

<a name="deprecations"></a>
## Deprecations

A public name is never removed without warning first. It is deprecated for at least one minor release
before it goes, and it goes only in a new major version: it keeps working, and every call to it warns with a `VenomDeprecationWarning` that says
what to use instead and the release it will be removed in. A warning reads like this:

```text
Str.slugify() is deprecated since Venom 1.1.0 and will be removed in 2.0.0. Use Str.slug() instead.
```

Each deprecation is listed in the release notes of the release that made it, and `venom-upgrade` gets a
rule that rewrites the old name the same day.

> [!NOTE]
> No Venom name is deprecated in 1.0.

<a name="seeing-deprecation-warnings"></a>
### Seeing Deprecation Warnings

`VenomDeprecationWarning` is a `DeprecationWarning`, so Python keeps it quiet in a running app and
pytest lists it in the warnings summary at the end of a test run. Before you upgrade to a new line, run
your tests with every Venom deprecation turned into an error, so each place that needs a change fails
with its line number:

```shell
python -W error::venom.support.deprecation.VenomDeprecationWarning -m pytest
```

Or keep the setting in `pyproject.toml`, so CI fails on a deprecated call:

```toml
[tool.pytest.ini_options]
filterwarnings = ["error::venom.support.deprecation.VenomDeprecationWarning"]
```

<a name="deprecating-names-in-your-own-package"></a>
### Deprecating Names in Your Own Package

The helpers Venom uses on itself are public, so a package built on Venom can follow the same rule.
`@deprecated` marks a function, a method, a coroutine or a class. The name keeps working, other
decorators such as `@public` keep their marks, and an `async def` stays awaitable:

```python
from venom import Str
from venom.support.deprecation import deprecated


@deprecated(since='2.1.0', removedIn='3.0.0', use='Str.slug()', package='Blog')
def slugify(text):
    return Str.slug(text)
```

For a rename, `deprecatedAlias` keeps the old name as a warning alias of the new one:

```python
from venom.support.deprecation import deprecatedAlias


def publish(post):
    ...


publishPost = deprecatedAlias('publishPost', publish, since='2.1.0', removedIn='3.0.0', package='Blog')
```

For an option or an argument, where a decorator does not fit, call `warnDeprecated` yourself. The
warning points at the line that called your function:

```python
from venom.support.deprecation import warnDeprecated


def connect(seconds=None, timeout=None):
    if timeout is not None:
        warnDeprecated('The timeout option', since='2.1.0', use='seconds', package='Blog')
        seconds = timeout
    ...
```

<a name="the-public-api"></a>
## The Public API

These are the public names of each core package in 1.0. Each one is documented on its own page; use the
search box to find it. A package may export a few more names that no page shows, for its sibling packages
to use: those are internal. venom-ai and venom-upgrade are not listed: venom-ai stays below 1.0 while the
AI provider APIs it wraps keep changing, and venom-upgrade is a tool, not a library.

<a name="public-api-venom"></a>
### Venom

`venom-framework`, imported from `venom`:

**Classes and facades:** `Address`, `Application`, `Arr`, `Artisan`, `Attachment`, `Auth`, `Authenticatable`, `AuthenticationException`, `Authorizable`, `AuthorizationException`, `Batch`, `Batchable`, `Benchmark`, `Broadcast`, `BroadcastException`, `BroadcastsEvents`, `Bus`, `Cache`, `Carbon`, `Channel`, `Collection`, `Command`, `Concurrency`, `Content`, `Context`, `Controller`, `Cookie`, `Crypt`, `DB`, `DecryptException`, `DiagnosingHealth`, `Dispatchable`, `EncryptCookies`, `Encrypter`, `EncryptException`, `Envelope`, `Event`, `Exceptions`, `Fang`, `Fluent`, `FormRequest`, `Gate`, `HandleCors`, `HandlePrecognitiveRequests`, `Hash`, `Headers`, `Http`, `HttpException`, `ImplicitRule`, `InteractsWithSockets`, `InvalidSignatureException`, `Job`, `JsonResource`, `Lang`, `Limit`, `Log`, `Lottery`, `Mail`, `Mailable`, `MailMessage`, `MessageBag`, `Middleware`, `MustVerifyEmail`, `Notifiable`, `Notification`, `Number`, `ParallelTesting`, `Password`, `Policy`, `PresenceChannel`, `PreventRequestsDuringMaintenance`, `PrivateChannel`, `Process`, `ProcessFailedException`, `ProcessTimedOutException`, `Queue`, `QueueBusy`, `RateLimited`, `RateLimiter`, `Redis`, `Request`, `ResourceCollection`, `Response`, `Route`, `Rule`, `Schedule`, `ServiceProvider`, `Session`, `ShouldBeEncrypted`, `ShouldBeUnique`, `ShouldBroadcast`, `ShouldBroadcastNow`, `ShouldQueue`, `Skip`, `SkipIfBatchCancelled`, `SlackMessage`, `Sleep`, `Socialite`, `Storage`, `Str`, `Stringable`, `ThrottlesExceptions`, `TwoFactor`, `TwoFactorAuthenticatable`, `UploadedFile`, `Uri`, `URL`, `ValidateSignature`, `ValidationException`, `ValidationRule`, `Validator`, `View`, `Vite`, `ViteError`, `VonageMessage`, `WithoutOverlapping`

**Functions and helpers:** `__`, `abort`, `abortIf`, `abortUnless`, `app`, `app_path`, `asset`, `auth`, `back`, `base_path`, `bcrypt`, `blank`, `broadcast`, `cache`, `class_basename`, `collect`, `config`, `config_path`, `context`, `cookie`, `csrf_field`, `csrf_token`, `ctx`, `data_fill`, `data_forget`, `data_get`, `data_set`, `database_path`, `dd`, `decrypt`, `dispatch`, `dispatchSync`, `dump`, `e`, `encrypt`, `env`, `event`, `filled`, `fluent`, `head`, `info`, `lang_path`, `last`, `literal`, `logger`, `markPasswordConfirmed`, `method_field`, `now`, `object_get`, `old`, `once`, `optional`, `policy`, `private`, `protected`, `public`, `public_path`, `redirect`, `report`, `report_if`, `report_unless`, `request`, `rescue`, `resource_path`, `response`, `retry`, `route`, `secure_asset`, `secure_url`, `session`, `storage_path`, `tap`, `throw`, `throw_if`, `throw_unless`, `to_route`, `today`, `trans`, `trans_choice`, `transform`, `url`, `validator`, `value`, `view`, `when`, `windows_os`, `with_`

<a name="public-api-venomorm"></a>
### VenomORM

`venom-orm`, imported from `venomorm`:

**Classes and facades:** `ArrayObject`, `AsArrayObject`, `AsCollection`, `AsEnumArrayObject`, `AsEnumCollection`, `AsyncNotInstalled`, `Attribute`, `BelongsTo`, `BelongsToMany`, `Blueprint`, `Builder`, `CastsAttributes`, `CastsInboundAttributes`, `Collection`, `Connection`, `Cursor`, `CursorPaginator`, `DB`, `EloquentBuilder`, `Expression`, `Factory`, `GlobalScope`, `HasFactory`, `HasMany`, `HasManyThrough`, `HasOne`, `HasOneThrough`, `HasUlids`, `HasUuids`, `HasVersion4Uuids`, `LazyCollection`, `LazyLoadingInAsyncCode`, `LazyLoadingViolationException`, `LengthAwarePaginator`, `MassAssignmentException`, `MassPrunable`, `Migration`, `Migrator`, `MissingAttributeException`, `MissingAwait`, `Model`, `ModelNotFound`, `MorphMany`, `MorphOne`, `MorphTo`, `MorphToMany`, `MultipleRecordsFoundException`, `Paginator`, `Pbkdf2Hasher`, `Pivot`, `Prunable`, `QueryException`, `QueryExecuted`, `RecordsNotFoundException`, `RelatedCollection`, `Relation`, `Schema`, `Scope`, `Seeder`, `Sequence`, `SoftDeletes`, `WithoutModelEvents`

**Functions and helpers:** `fake`, `orderedUuid`, `ulid`, `useDateClass`, `useEncrypter`, `useHasher`, `useNow`

<a name="public-api-fang"></a>
### Fang

`venom-fang`, imported from `fang`:

**Classes and facades:** `Fang`, `FangError`, `HtmlString`, `Loop`, `Slot`, `View`

**Functions and helpers:** `translate`

<a name="public-api-console"></a>
### Console

`venom-console`, imported from `venom_console`:

**Classes and facades:** `Application`, `Command`, `Signature`

<a name="public-api-auth"></a>
### Auth

`venom-auth`, imported from `venom_auth`:

**Classes and facades:** `AbstractProvider`, `Auth`, `Auth0`, `Authenticatable`, `AuthenticationException`, `Authorizable`, `AuthorizationException`, `Clerk`, `Cognito`, `Firebase`, `Gate`, `GenericOidc`, `GenericUser`, `Guard`, `HasApiTokens`, `Hash`, `HasPassportTokens`, `Http`, `HttpResponse`, `InvalidStateException`, `Jwks`, `Keycloak`, `MustVerifyEmail`, `NewAccessToken`, `OAuthAccessToken`, `OAuthClient`, `OidcClient`, `Okta`, `Passport`, `Password`, `PersonalAccessToken`, `Policy`, `Response`, `Sanctum`, `Socialite`, `SocialiteException`, `SocialiteUser`, `StatefulGuard`, `Supabase`, `TokenException`, `UserProvider`, `WorkOS`

**Functions and helpers:** `jwt`

<a name="public-api-validation"></a>
### Validation

`venom-validator`, imported from `venom_validator`:

**Classes and facades:** `Exists`, `File`, `Fluent`, `ImplicitRule`, `In`, `MemoryPresenceVerifier`, `MessageBag`, `Password`, `Rule`, `Unique`, `UploadedFile`, `ValidatedInput`, `ValidationException`, `ValidationRule`, `Validator`, `When`

**Functions and helpers:** `validate`
