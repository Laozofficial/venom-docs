# Package Releases

- [Introduction](#introduction)
- [venom-orm](#venom-orm)
- [venom-auth](#venom-auth)
- [venom-fang](#venom-fang)
- [venom-console](#venom-console)
- [venom-validator](#venom-validator)
- [venom-ai](#venom-ai)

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
pip install "venom-orm>=0.0.1,<0.1"
```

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
pip install "venom-auth>=0.0.1,<0.1"
```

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
pip install "venom-fang>=0.0.1,<0.1"
```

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
pip install "venom-console>=0.0.1,<0.1"
```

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
pip install "venom-validator>=0.0.1,<0.1"
```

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

AI agents: tools, structured answers, streaming, conversations and test fakes, on Claude or OpenAI. See
[AI agents](/docs/{{version}}/ai). Works inside Venom and in any Python project.

```shell
pip install "venom-ai[anthropic]>=0.0.1,<0.1"
```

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
