# Package Releases

- [Introduction](#introduction)
- [venom-orm](#venom-orm)
- [venom-auth](#venom-auth)
- [venom-fang](#venom-fang)
- [venom-console](#venom-console)
- [venom-validator](#venom-validator)
- [venom-ai](#venom-ai)
- [venom-upgrade](#venom-upgrade)

<a name="introduction"></a>
## Introduction

The framework's own release notes are on the [release notes](/docs/{{version}}/releases) page. This
page has the same for every first-party package, newest release first. Each package is released on
its own: a package can ship a fix without a framework release, and VenomORM, Fang and the validator
are used outside Venom too.

Every release of every package has an entry here before it reaches PyPI. The publish workflow of each
repository checks this page for the version's entry and its `CHANGELOG.md` for the version's heading,
and stops the release if either is missing. See [every release updates the documentation](/docs/{{version}}/releases#every-release-updates-the-documentation).

<a name="venom-orm"></a>
## venom-orm

The ORM, the query builder, migrations and seeding. Works inside Venom and, on its own, in any Python
application: see [VenomORM outside Venom](/docs/{{version}}/venomorm-standalone).

```shell
pip install "venom-orm>=1.0,<2"
```

<a name="venom-orm-1-0-0"></a>
### venom-orm 1.0.0

Released December 28, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

- **Breaking.** A model that declares neither `fillable` nor `guarded` refuses `create`, `update` and `fill` with
  `MassAssignmentException`. With a `guarded` list, keys that are not columns are left out.
- **Breaking.** Date and time attributes are serialized as UTC, `2026-05-01T12:00:00.000000Z`. Override `serializeDate()`
  for another form.
- **Breaking.** A collection made from a dict keeps its keys through `map`, `filter`, `sortBy`, `take` and the like, and
  `only` picks keys from it. `select()` is new and picks fields from every item.
- **Breaking.** `pluck` applies casts, a `json` cast stores a string as a JSON string, and `firstOrFail()` on a query
  without a model raises `RecordsNotFoundException`.
- Casts are taken from the column types for every model, also one that declares `fillable`.
- A date with a timezone is converted to the app's timezone when it is stored.
- A `union` works on SQLite, and `replicate()` no longer encrypts an `encrypted` value a second time.

<a name="venom-orm-0-0-14"></a>
### venom-orm 0.0.14

Released December 22, 2026. Inside Venom, upgrade to [Venom 0.0.31](/docs/{{version}}/releases#venom-0-0-31) first.

- `.primary()` on a column makes it the primary key: `table.string('id').primary()`. It was ignored on every column
  that does not count up, so the table had no key and accepted two rows with the same id.

Tables created before this release stay without a key until a migration adds it. In a Venom application those are
`sessions`, `notifications`, `job_batches`, `password_reset_tokens` (its key is `email`), the `oauth_` tables of
Passport, the conversations table of venom-ai, and any table of your own that marks a column with `.primary()`. Remove
duplicate rows first, or the database
refuses the key:

```python
with Schema.table('sessions') as table:
    table.primary('id')
```

<a name="venom-orm-0-0-13"></a>
### venom-orm 0.0.13

Released December 22, 2026, with [Venom 0.0.26](/docs/{{version}}/releases#venom-0-0-26).

- **Security.** Operators are checked against the ones the query builder knows before they are written
  into the SQL, in every where and having clause and in joins. An unknown operator raises
  `QueryException` instead of reaching the database as written.

<a name="venom-orm-0-0-12"></a>
### venom-orm 0.0.12

Released December 20, 2026, with Venom 0.0.23.

- **One name for each call.** In async code, await the call you already know:
  `await User.find(1)`, `await Post.where(...).paginate(15)`, `await user.save()`. Everywhere else
  the same call runs sync. The `...Async` names from 0.0.11 are gone: drop the `Async`, keep the
  `await`.
- **`MissingAwait`.** Using a result that was not awaited raises it, naming the call, and so does the
  next await after a call whose result was dropped.
- A model or builder subclass that overrides a sync method only (`def save(this)`) keeps working in
  async code: awaiting it runs the override on a worker thread.
- Async versions of the calls 0.0.11 left out, under their plain names: the quiet writes,
  `loadAggregate` and the aggregate loaders, `resolveRouteBinding`, `Model.withoutTouching`,
  collection `loadMorph` and `fresh`, builder `explain`, `implode`, `chunkByIdDesc`,
  `insertOrIgnoreUsing`, `updateFrom`, `DB.unprepared`, `DB.affectingStatement` (new in sync code
  too) and `syncWithPivotValues`.
- Fixed: saving through a morphOne or morphMany relation in async code sets the `*_type` column.

<a name="venom-orm-0-0-11"></a>
### venom-orm 0.0.11

Released December 20, 2026, with Venom 0.0.21.

- **Async queries.** Every method that runs SQL can be awaited: `get`, `first`, `paginate`,
  `create`, `save`, `delete`, `DB.select`, `DB.transaction` and the rest. Queries are built exactly as
  before; only running them is async. (This release gave the awaited calls names of their own; since
  0.0.12 each call has one name, and `venom upgrade` rewrites code written for 0.0.11.) Drivers: aiosqlite, asyncpg and aiomysql, through the new `async-sqlite`, `async-pgsql` and
  `async-mysql` extras. SQL Server runs its async queries on a worker thread.
- In async code, relationships are eager loaded or loaded with `await model.load(...)`; reading
  one that is not loaded raises a clear error instead of blocking.
- Nothing changes for sync code. See [async queries](/docs/{{version}}/venomorm-async).

<a name="venom-orm-0-0-10"></a>
### venom-orm 0.0.10

Released December 12, 2026, with Venom 0.0.20.

- **Typed query chains.** The builder, relations, paginators and `Collection` are generic in the
  model and the package ships `py.typed`: `User.where(...).first()` is `User | None` and `.get()` is
  `Collection[User]`. Nothing changes at runtime. See [types](/docs/{{version}}/venomorm-types).
- A model boots its mixins (`boot{MixinName}`), as Laravel boots a trait.
- A model with a loaded relationship can be pickled, so it can be handed to a queued job.

<a name="venom-orm-0-0-9"></a>
### venom-orm 0.0.9

Released December 12, 2026, with Venom 0.0.17.

- Reading an attribute of a model is faster. The model's casts are no longer worked out again on every
  read, and a date is parsed once per stored value instead of every time it is read.
- Reading rows is faster. A model without an `onRetrieved` hook no longer pays for looking one up on
  every row.
- Dates stored as `Y-m-d H:i:s` are read without the slower search through other layouts.

<a name="venom-orm-0-0-8"></a>
### venom-orm 0.0.8

Released December 12, 2026, with Venom 0.0.16.

- [Read and write connections](/docs/{{version}}/database#read-and-write-connections). A connection
  with `read` and `write` hosts sends selects to the read side and everything else to the write
  side. Transactions, locking queries, `useWritePdo()` and `Model.onWriteConnection()` read from the
  write side, and `sticky` keeps a request on the write side once it has written.
- [SQL Server](/docs/{{version}}/database#sql-server-configuration). The `sqlsrv` driver (also
  `sqlserver` and `mssql`) covers the query builder, models, migrations and the schema methods.
  Install the driver with `pip install "venom-orm[sqlsrv]"`.
- `Connection.selectFromWriteConnection()`, and `select`, `selectOne`, `scalar` and `cursor` accept
  `useReadPdo=False`.

<a name="venom-orm-0-0-7"></a>
### venom-orm 0.0.7

Released December 11, 2026, with Venom 0.0.14.

- **Factory namespaces**: `Factory.useNamespace()` and `Factory.useModelNamespace()` say where
  factories and models live, and `Factory.guessFactoryNamesUsing()` and
  `Factory.guessModelNamesUsing()` replace the guessing. A missing factory's error names the folder
  that was searched. See [factories](/docs/{{version}}/venomorm-factories#model-and-factory-discovery-conventions).
- **Moved folders in a Venom app**: `migrate`, `schema:dump`, `db:seed`, `RefreshDatabase`,
  `model:types` and `Model.factory()` follow `[tool.venom.paths]`. With a framework older than 0.0.14
  every folder stays at its default. See [Moving Folders](/docs/{{version}}/structure#moving-folders).
- **Outside Venom**, `venomorm db:seed` points factories without a `model` at the project's `models`
  setting.

<a name="venom-orm-0-0-6"></a>
### venom-orm 0.0.6

Released December 10, 2026, with Venom 0.0.11. VenomORM stands on its own: everything below works
in Flask, FastAPI, Django or a script.

- **The `venomorm` command**: migrations, seeding, `schema:dump`, `db:show`, `db:table`,
  `model:show`, `model:prune`, `model:types` and the generators, without Venom. See
  [VenomORM outside Venom](/docs/{{version}}/venomorm-standalone#migrations-and-the-venomorm-command).
- **Connections** are per thread and reconnect after a dropped connection; `DB.listen`,
  `DB.afterCommit`, `DB.disconnect`. See [database](/docs/{{version}}/database).
- **Models**: strict mode, `GlobalScope` classes, `HasUuids`, `HasVersion4Uuids` and `HasUlids`,
  `Prunable` and `MassPrunable`, `withoutEvents` and the quiet methods, `touches`, `append()`. See
  [VenomORM](/docs/{{version}}/venomorm).
- **Casts**: Enum classes, `CastsAttributes` classes, `Castable`, `AsCollection`, `AsArrayObject`,
  `AsEnumCollection`, `encrypted` and `hashed` casts, `withCasts`. See
  [mutators and casts](/docs/{{version}}/venomorm-mutators).
- **Relationships**: `withCount`, `withSum`, `withExists` and the other aggregates,
  `whereRelation`, `withWhereHas`, `whereBelongsTo`, the morph queries, per-parent eager load limits,
  pivot models with `using()`, `as_()`, the `wherePivot` family and `withPivotValue`. See
  [relationships](/docs/{{version}}/venomorm-relationships).
- **Query builder**: JSON paths, full text search, date conditions, `whereAny`/`whereAll`,
  subqueries and lateral joins, `sole`, `explain`, `toRawSql`, streaming with `lazyById` and
  `cursor`, and cursor pagination. See [queries](/docs/{{version}}/queries).
- **Schema**: timezone, ULID and spatial columns, generated columns, full text indexes, schema
  introspection, and on SQLite `change()` and later foreign keys now rebuild the table. See
  [migrations](/docs/{{version}}/migrations).
- **Seeders**: `callWith`, `callOnce` and `WithoutModelEvents`. See [seeding](/docs/{{version}}/seeding).

```shell
pip install --upgrade "venom-orm>=0.0.6,<0.1"
```

<a name="venom-orm-0-0-5"></a>
### venom-orm 0.0.5

Released December 10, 2026, with Venom 0.0.9.

- Under `venom serve`, [model types](/docs/{{version}}/venomorm-types#keeping-them-up-to-date) are
  written again when a file in `app/Models` changes. Only in a project that already ran
  `venom model:types`.

<a name="venom-orm-0-0-4"></a>
### venom-orm 0.0.4

Released December 10, 2026.

- `venom model:types` writes type stubs for the app's models into a hidden `.venom/types` folder, so
  editors know each model's columns, relationships and finder return types.
- `Schema.getColumns(table)` lists each column with its type and whether it takes `NULL`.
- `Collection` is generic (`Collection[Post]`), and `RelatedCollection` is public.

<a name="venom-orm-0-0-2"></a>
### venom-orm 0.0.2

Released December 9, 2026.

- A model with neither `fillable` nor `guarded` takes its fillable columns and its casts from its table.
- `Model.columns()`, `Model.columnTypes()` and `SchemaBuilder.getColumnTypes(table)`.
- Reading a column the instance has not loaded returns `None` instead of raising.

<a name="venom-orm-0-0-1"></a>
### venom-orm 0.0.1

Released December 9, 2026. The first release.

<a name="venom-auth"></a>
## venom-auth

Authentication, hashing, the Gate and policies.

```shell
pip install "venom-auth>=1.0,<2"
```

<a name="venom-auth-1-0-0"></a>
### venom-auth 1.0.0

Released December 28, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

- **Breaking.** A JWT names the kind of user it was issued for in its `prv` claim, and a guard for another model refuses
  it. `sub` is a string. Tokens issued before work until they expire.
- **Fixed.** Sanctum, Passport and password reset tokens end on time when the server and the app are in different
  timezones.
- **Fixed.** Sanctum stores the morph name of a user when `Relation.morphMap()` has one.
- **Fixed.** Two password resets asked for at the same moment no longer fail.

<a name="venom-auth-0-0-7"></a>
### venom-auth 0.0.7

Released December 22, 2026, with [Venom 0.0.27](/docs/{{version}}/releases#venom-0-0-27).

- Ships a `py.typed` marker, so type checkers read its type hints.

<a name="venom-auth-0-0-6"></a>
### venom-auth 0.0.6

Released December 22, 2026, with [Venom 0.0.26](/docs/{{version}}/releases#venom-0-0-26).

- **Security.** Passport exchanges an authorization code issued for a redirect URI only when the token
  request sends that same `redirect_uri` (RFC 6749 section 4.1.3). Leaving it out used to skip the check.

<a name="venom-auth-0-0-5"></a>
### venom-auth 0.0.5

Released December 10, 2026, with Venom 0.0.10.

- `Authorizable`: `user.can()`, `user.cannot()`, `user.cant()` and `user.canAny()` ask the Gate about
  that user. `Authenticatable` includes it. See [authorization](/docs/{{version}}/authorization#via-the-user-model).

<a name="venom-auth-0-0-3"></a>
### venom-auth 0.0.3

Released December 10, 2026.

- `RequestAuth` declares the default guard's methods, so editors autocomplete `auth.user()`,
  `auth.check()` and the rest. A token guard asked for `attempt` or `login` says it keeps no session.
- `venom_auth.__version__` reports the installed version.

<a name="venom-auth-0-0-2"></a>
### venom-auth 0.0.2

Released December 9, 2026. Renamed from `piravel-auth` to `venom-auth`. Nothing else changed.

<a name="venom-auth-0-0-1"></a>
### venom-auth 0.0.1

Released December 9, 2026. The first release.

<a name="venom-fang"></a>
## venom-fang

The Fang template engine.

```shell
pip install "venom-fang>=1.0,<2"
```

<a name="venom-fang-1-0-0"></a>
### venom-fang 1.0.0

Released December 28, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

- `@json` escapes `<`, `>`, `&` and `'`, so a value cannot end the `<script>` tag it is in.

<a name="venom-fang-0-0-7"></a>
### venom-fang 0.0.7

Released December 22, 2026, with [Venom 0.0.27](/docs/{{version}}/releases#venom-0-0-27).

- An edited template is read again even when it was saved twice within one tick of the file system's
  clock, which on Windows kept serving the old version.
- Ships a `py.typed` marker, so type checkers read its type hints.

<a name="venom-fang-0-0-6"></a>
### venom-fang 0.0.6

Released December 12, 2026, with Venom 0.0.17.

- `fang.watchFiles = False` reads each template once and serves it from memory, without asking the disk
  on every render whether the file changed. `flushCache()` makes Fang read them again. Templates are
  still watched by default. In a Venom app, `venom view:cache` turns this on for you.

<a name="venom-fang-0-0-5"></a>
### venom-fang 0.0.5

Released December 11, 2026, with Venom 0.0.15.

- `@session('key') ... @endsession`, `@lang`, `@choice`, `@js`, `@vite` and `@viteReactRefresh`,
  and `<x-dynamic-component :component="$name" />`. See [Fang](/docs/{{version}}/fang) and
  [Asset Bundling](/docs/{{version}}/vite).
- New hooks for use outside Venom: `sessionValue`, `translate`, `translateChoice`, `vite` and
  `viteReactRefresh`.
- `@session`, `@lang`, `@choice`, `@js` and `@vite` are directives only when followed by
  parentheses, so an address such as `hello@js.org` stays text.
- Fixed: a component attribute may hold `<` and `>` inside its quotes, so
  `:value="old('name', $user->name)"` works.

<a name="venom-fang-0-0-4"></a>
### venom-fang 0.0.4

Released December 10, 2026, with Venom 0.0.10.

- `@can`, `@cannot` and `@canany`, with their `@else...` forms, built in. See
  [authorization](/docs/{{version}}/authorization#via-blade-templates).

<a name="venom-fang-0-0-3"></a>
### venom-fang 0.0.3

Released December 9, 2026.

- Templates named `.fang.php` are no longer found. Name them `.fang.html`.
- `fang.__version__` reports the installed version.

<a name="venom-fang-0-0-2"></a>
### venom-fang 0.0.2

Released December 9, 2026. Renamed from `piravel-blade` to `venom-fang`. Nothing else changed.

<a name="venom-fang-0-0-1"></a>
### venom-fang 0.0.1

Released December 9, 2026. The first release.

<a name="venom-console"></a>
## venom-console

The command framework and the `venom` executable.

```shell
pip install "venom-console>=1.0,<2"
```

<a name="venom-console-1-0-0"></a>
### venom-console 1.0.0

Released December 28, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

`venom new` writes an application for the 1.x line: `venom-framework>=1.0,<2` and `venom-orm>=1.0,<2`.

<a name="venom-console-0-0-10"></a>
### venom-console 0.0.10

Released December 22, 2026, with [Venom 0.0.28](/docs/{{version}}/releases#venom-0-0-28).

- `this.fail()` is typed `NoReturn` instead of `None`, so a type checker knows a guard that fails ends
  there. Nothing changes when the command runs.

<a name="venom-console-0-0-9"></a>
### venom-console 0.0.9

Released December 22, 2026, with [Venom 0.0.27](/docs/{{version}}/releases#venom-0-0-27).

- Ships a `py.typed` marker, so type checkers read its type hints.

<a name="venom-console-0-0-8"></a>
### venom-console 0.0.8

Released December 22, 2026, with [Venom 0.0.26](/docs/{{version}}/releases#venom-0-0-26).

- New apps leave the session cookie's `secure` setting unset, so cookies are Secure on HTTPS, and get a
  `trusted_proxies` setting in `config/app.py`.

<a name="venom-console-0-0-7"></a>
### venom-console 0.0.7

Released December 12, 2026, with Venom 0.0.20.

- `venom new --database=sqlsrv` sets a new application up for SQL Server, and SQL Server is offered
  when `venom new` asks which database to use. See [installation](/docs/{{version}}/installation).

<a name="venom-console-0-0-6"></a>
### venom-console 0.0.6

Released December 11, 2026, with Venom 0.0.15.

- `venom new` writes `package.json` and `vite.config.js`, and ignores `node_modules/`,
  `public/build/` and `public/hot`. See [Asset Bundling](/docs/{{version}}/vite).
- `venom new` writes `venom-framework>=0.0.15,<0.1`.

<a name="venom-console-0-0-5"></a>
### venom-console 0.0.5

Released December 11, 2026, with Venom 0.0.14. `venom new` writes `venom-framework>=0.0.14,<0.1` and
`venom-orm>=0.0.7,<0.1`, and a commented `[tool.venom.paths]` table in `pyproject.toml` that lists
the default folders. See [Moving Folders](/docs/{{version}}/structure#moving-folders).

<a name="venom-console-0-0-4"></a>
### venom-console 0.0.4

Released December 10, 2026. `venom new` writes current version floors,
`venom-framework>=0.0.13,<0.1` and `venom-orm>=0.0.6,<0.1`, so a new app always gets a framework and
an ORM that work together. VenomORM is installed in every new project.

<a name="venom-console-0-0-3"></a>
### venom-console 0.0.3

Released December 10, 2026, with Venom 0.0.7. The generators follow Laravel: relationships are
methods, and `make:migration` and `make:model -m` write migrations with `up()` and `down()`.

<a name="venom-console-0-0-2"></a>
### venom-console 0.0.2

Released December 9, 2026. Renamed from `piravel-console` to `venom-console`. Nothing else changed.

<a name="venom-console-0-0-1"></a>
### venom-console 0.0.1

Released December 9, 2026. The first release.

<a name="venom-validator"></a>
## venom-validator

Validation rules and the validator.

```shell
pip install "venom-validator>=1.0,<2"
```

<a name="venom-validator-1-0-0"></a>
### venom-validator 1.0.0

Released December 28, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

- **Breaking.** `validated()` leaves out keys of a nested array that no rule names.
  `Validator.includeUnvalidatedArrayKeys()` returns them as before.

<a name="venom-validator-0-0-5"></a>
### venom-validator 0.0.5

Released December 22, 2026, with [Venom 0.0.27](/docs/{{version}}/releases#venom-0-0-27).

- Installs `tzdata` on Windows, where `zoneinfo` has no time zone database of its own, so the
  `timezone` rule works there.
- Ships a `py.typed` marker, so type checkers read its type hints.

<a name="venom-validator-0-0-4"></a>
### venom-validator 0.0.4

Released December 22, 2026, with [Venom 0.0.26](/docs/{{version}}/releases#venom-0-0-26).

- **Security.** `UploadedFile.storeAs()` refuses a name that would put the file outside the folder it
  was given: `../`, an absolute path, a drive letter or backslashes.

<a name="venom-validator-0-0-3"></a>
### venom-validator 0.0.3

Released December 11, 2026. Adds the [`doesnt_contain`](/docs/{{version}}/validation#rule-doesnt-contain) rule from Laravel 12: a list passes when it holds none of the given values.

<a name="venom-validator-0-0-2"></a>
### venom-validator 0.0.2

Released December 9, 2026. Renamed from `piravel-validation` to `venom-validator`. Nothing else changed.

<a name="venom-validator-0-0-1"></a>
### venom-validator 0.0.1

Released December 9, 2026. The first release.

<a name="venom-ai"></a>
## venom-ai

AI agents: tools, confirmed actions, grounded answers, routers, workflows, networks, guardrails, memory,
documents and search, MCP, tracing, voice, streaming, evals and test fakes, on Claude, OpenAI, Gemini and
any server that speaks OpenAI's API. See [AI agents](/docs/{{version}}/ai) and
[AI agents in a real app](/docs/{{version}}/ai-in-practice). Works inside Venom and in any Python project.

```shell
pip install "venom-ai[anthropic]>=0.0.1,<0.1"
```

<a name="venom-ai-0-0-9"></a>
### venom-ai 0.0.9

Released January 2, 2027.

- Claude: a conversation goes on after a tool was used. With `grounded = True` the next message could fail with
  "Invalid signature in thinking block", because the newest Claude models refuse their own earlier reasoning when
  anything sent before it has changed. Claude is now told to leave such reasoning out. Set
  `'drop_outdated_reasoning': False` on the provider if your gateway does not accept Anthropic's beta features.
- OpenAI: an account without credits is reported as that, and no longer as a rate limit. It is not tried again.

<a name="venom-ai-0-0-8"></a>
### venom-ai 0.0.8

Released January 1, 2027.

- Messages sent to one [conversation](/docs/{{version}}/ai#conversations) at the same moment are all kept. The later
  save used to drop what the other request had added. An action that waits for the user's yes keeps
  waiting when another message is answered in between.
- An action confirmed twice at the same moment, by a double click for example, runs once. Both requests
  could run it before. The second `confirm()` raises the `ValueError` it always raised when nothing is waiting.
- What a confirmed action did is stored as soon as it has run. When the model fails after that, a second
  `confirm()` raises the same `ValueError` instead of running the action again, and the next message carries
  the conversation on.
- Working memory with a schema keeps the fields that two conversations learn at the same moment.
- New: `ConversationStore.update()` changes a stored conversation in one step.

If your application has a conversation store of its own, override `update()` in it to get the same
protection. It works without. There is nothing else to change.

<a name="venom-ai-0-0-7"></a>
### venom-ai 0.0.7

Released January 1, 2027.

- Two requests that save the same new conversation at the same moment no longer fail. With the `database`
  store the second one got a duplicate key error; now the later save is kept, as it already was for a
  conversation that exists. It works inside a transaction of your own too, on Postgres as well.
- The `file` store, and workflow runs kept in files, used one temporary file for every save of the same
  conversation or run, so saves at the same moment could fail or mix. Each save has its own now.

There is nothing to change in your application.

<a name="venom-ai-0-0-6"></a>
### venom-ai 0.0.6

Released December 22, 2026.

- `flow.suspend()` is typed `NoReturn` instead of `None`, so a type checker knows the step ends there.
  Nothing changes when the workflow runs.

<a name="venom-ai-0-0-5"></a>
### venom-ai 0.0.5

Released December 12, 2026.

This release brings what an open source agent framework is expected to have, each with its own page.

- **Workflows and networks.** Steps arranged in sequence, in parallel, in branches and in loops, with
  retries, checked input and output, and runs that suspend and resume in a later request. A network
  hands parts of a task to the agents and workflows it supervises. See
  [AI workflows and networks](/docs/{{version}}/ai-workflows).
- **Guardrails.** Checks on the question and the answer that block, warn or rewrite: personal data,
  prompt injection, length, words and moderation. See [AI guardrails](/docs/{{version}}/ai-guardrails).
- **Memory.** A working note the agent keeps about each user, older messages recalled by meaning, and a
  history kept within a budget. See [AI memory](/docs/{{version}}/ai-memory).
- **Documents and search.** Embeddings, chunking, vector stores in memory, SQLite or pgvector, and a
  search tool for an agent. See [AI documents and search](/docs/{{version}}/ai-rag).
- **MCP.** Use the tools of any MCP server, and offer your own tools and agents as one. See
  [AI and MCP](/docs/{{version}}/ai-mcp).
- **Tracing.** Every run, model call and tool call as spans, to the log, a file or OpenTelemetry. See
  [AI tracing](/docs/{{version}}/ai-observability).
- **Voice.** Speak an answer and listen to a recording. See [AI voice](/docs/{{version}}/ai-voice).
- **More providers and a playground.** Gemini, Groq, Mistral, OpenRouter, Ollama and other servers that
  speak OpenAI's API, picked with names like `groq/llama-3.3-70b-versatile`, and a page to chat with your
  agents while developing. See [AI agents](/docs/{{version}}/ai).

<a name="venom-ai-0-0-4"></a>
### venom-ai 0.0.4

Released December 12, 2026.

- **Uploads as images.** `images=` takes an uploaded file straight from the request, and one picture
  or a list: `prompt(text, images=request.file('receipt'))` and
  `prompt(text, images=request.file('photos', []))`. See [images](/docs/{{version}}/ai#images), which
  now shows the controller, the validation and the form for one image and for several.
- **More streaming.** `agent.streamReject()` joins `streamConfirm()`, a router has both, and
  `streamText()` sends an agent's stream to the browser as plain text. See
  [streaming](/docs/{{version}}/ai#streaming).
- **Tested against the providers' own packages.** The Claude and OpenAI drivers are now run against
  the real SDKs in the test suite, fed each provider's wire format from the test itself: streamed
  text, streamed tool calls, images and the follow-up call. No test calls a real model.

<a name="venom-ai-0-0-3"></a>
### venom-ai 0.0.3

Released December 12, 2026.

This release adds what an agent needs to be put in front of customers. The new page
[AI agents in a real app](/docs/{{version}}/ai-in-practice) shows all of it working together, from the
route to the controller to the agent and its tools.

- **Tools that change something are confirmed by the user.** Mark a tool `@tool(writes=True)` and
  the agent stops and asks before it runs. `response.needsConfirmation` and `response.pending` say
  what is waiting; `agent.confirm()` runs exactly what was shown and `agent.reject()` runs nothing.
  The action waits in the stored conversation, so the yes can come in a later request. `approve()`
  may now return `'confirm'`, `True`, `'escalate'` or a refusal. See [the
  docs](/docs/{{version}}/ai#tools-that-change-something).
- **Context.** `agent.using(user=request.user())` hands the request's user to the agent, and any
  tool with an input named `context` receives it. The model never sees it. See [the
  docs](/docs/{{version}}/ai#who-is-asking).
- **Permissions.** `@tool(permission='refund-orders')` is checked before every call, against the
  context user's `can()` or the agent's `permissions` list. See [the
  docs](/docs/{{version}}/ai#permissions).
- **Grounded answers.** `grounded = True` tells the model to state only what a tool returned in this
  turn, marks older tool results as history, and sends an answer back once when it states a number
  no tool returned. See [the docs](/docs/{{version}}/ai#grounded-answers).
- **Routers.** A `Router` sends each message to one of several agents: by your own `pick()`, then
  keywords, then one short question to the model, then a fallback. Follow-ups stay with the same
  agent. `venom make:router HelpDesk`. See [the docs](/docs/{{version}}/ai#routers).
- **Agents as tools.** List an agent in another agent's `tools` and the first can ask the second a
  question. The agent that is asked can read but not write. See [the
  docs](/docs/{{version}}/ai#agents-as-tools).
- **Images.** `agent.prompt(text, images=[...])` sends pictures to Claude or OpenAI: bytes, a path,
  an address or an upload. See [the docs](/docs/{{version}}/ai#images).
- **Guardrails.** `checkInput()` and `checkOutput()` on an agent, `maxToolCalls`, and
  `answerAtStepLimit = True` to end in an answer at the step limit instead of an error. See [the
  docs](/docs/{{version}}/ai#guardrails).
- **Evals.** `Case(...)` and `venom ai:eval` check the real model's behaviour with stubbed tools and
  plain-code checks: tools called, confirmation asked, text included, and no invented numbers.
  `venom make:eval Support`. See [the docs](/docs/{{version}}/ai#evals).
- **Sandbox mode.** `Ai.sandbox()` makes every `writes=True` tool return its `sample` instead of
  running. See [the docs](/docs/{{version}}/ai#sandbox-mode).
- `needsApproval=True` keeps working as before. Nothing in an existing agent has to change.

<a name="venom-ai-0-0-2"></a>
### venom-ai 0.0.2

Released December 12, 2026.

- `venom make:agent` asks whether the agent runs on Claude or on OpenAI (or takes
  `--provider=claude` / `--provider=openai`) and writes a complete file for that choice: two sample
  tools, approval, every common setting explained in a comment, and examples of calling it. See
  [your first agent](/docs/{{version}}/ai#your-first-agent).
- Tools no longer need type hints. Say an input's type in plain words in the docstring, such as
  `orderNumber (text): ...` or `limit (whole number): ...`, or let it be taken from the default
  value. Type hints still work and win when both are there. See
  [function tools](/docs/{{version}}/ai#function-tools).

<a name="venom-ai-0-0-1"></a>
### venom-ai 0.0.1

Released December 12, 2026.

The first release.

- [Agents](/docs/{{version}}/ai#your-first-agent): instructions, tools and a model, run in a loop with a step limit.
- [Tools](/docs/{{version}}/ai#tools) from functions marked `@tool` or `Tool` classes. Arguments are checked before a
  tool runs, a failing tool is reported to the model, and tools that need approval ask the agent first.
- [Structured answers](/docs/{{version}}/ai#structured-answers) in the shape of a dataclass, a `TypedDict` or a
  JSON Schema, checked before your code gets them.
- [Streaming](/docs/{{version}}/ai#streaming) with `agent.stream()` and `streamResponse()`.
- [Conversations](/docs/{{version}}/ai#conversations) kept in files, a database table or memory.
- [Claude and OpenAI drivers](/docs/{{version}}/ai#providers), retries, and failover to another provider.
- [`Ai.fake()`](/docs/{{version}}/ai#testing) for tests, and `Ai.preventStrayRequests()`.
- `venom ai:install`, `venom make:agent`, `venom make:tool`, and `agent.queue()`.

<a name="venom-upgrade"></a>
## venom-upgrade

Moves an application to a newer Venom release in one run, on your machine or as a pull request.
See [upgrading automatically](/docs/{{version}}/upgrade#upgrading-automatically).

```shell
pip install "venom-upgrade>=1.0,<2"
```

<a name="venom-upgrade-1-0-0"></a>
### venom-upgrade 1.0.0

Released December 30, 2026, with [Venom 1.0.0](/docs/{{version}}/releases#venom-1-0-0). The first stable release:
nothing documented breaks until 2.0. Tested on Python 3.11 to 3.15.

Moves an application from any 0.0.x release to 1.0: the packages it asks for and the files
`venom new` wrote. See [upgrading to 1.0](/docs/{{version}}/upgrade#upgrading-to-1-0).

<a name="venom-upgrade-0-0-4"></a>
### venom-upgrade 0.0.4

Released December 22, 2026.

- Knows [Venom 0.0.26](/docs/{{version}}/releases#venom-0-0-26), the security release, so
  `venom upgrade --offline` raises an application to it.
- Brings the secure-cookie default to `config/session.py` and the `trusted_proxies` setting to
  `config/app.py`, merged into the file when you have edited it. That is the third step of
  [upgrading to 0.0.26](/docs/{{version}}/releases#upgrading-to-0-0-26), done for you.

<a name="venom-upgrade-0-0-3"></a>
### venom-upgrade 0.0.3

Released December 21, 2026.

- Knows [Venom 0.0.25](/docs/{{version}}/releases#venom-0-0-25), so `venom upgrade --offline` raises
  an application to it. Without `--offline` the newest releases come from PyPI, as before.

<a name="venom-upgrade-0-0-2"></a>
### venom-upgrade 0.0.2

Released December 21, 2026.

- Knows [Venom 0.0.24](/docs/{{version}}/releases#venom-0-0-24), so `venom upgrade --offline` raises
  an application to it. Without `--offline` the newest releases come from PyPI, as before.

<a name="venom-upgrade-0-0-1"></a>
### venom-upgrade 0.0.1

Released December 21, 2026.

- **`venom upgrade`.** One command raises the Venom packages a project asks for, rewrites code and
  templates for the changes releases made, and keeps the files `venom new` wrote in step with today's
  skeleton, merging your edits with Venom's. `--dry-run` shows the change without making it.
- **Checks.** After every run: every Python file still compiles, `pyproject.toml` is valid, and no
  merge conflict was left behind. `--test` also runs your tests.
- **Venom 0.0.23 async.** Code written for 0.0.21 and 0.0.22 is moved to one name per method:
  `await User.findAsync(1)` becomes `await User.find(1)`, `dispatchAsync` becomes `dispatch`, and
  `runAsync(Order.countAsync())` becomes `runAsync(lambda: Order.count())`. An `...Async` method your
  application defines itself is listed in the report for you to rename.
- **Pull requests.** `venom-upgrade --repository=owner/name` clones a GitHub repository, upgrades it
  and opens the pull request, with the report as its description.
- **Without installing.** Upload a project as a zip at [venom.twelveai.app/upgrade](https://venom.twelveai.app/upgrade)
  and download it upgraded.
- **Rules.** `Rule` and `PythonSource` for writing the rule that carries applications across a
  breaking change.
