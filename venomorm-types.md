# VenomORM: Model Types

- [Introduction](#introduction)
- [Generating Model Types](#generating-model-types)
    - [Where the Types Live](#where-the-types-live)
    - [Keeping Them Up to Date](#keeping-them-up-to-date)
- [What the Types Describe](#what-the-types-describe)
    - [Columns](#columns)
    - [Relationships](#relationships)
    - [Retrieving Models](#retrieving-models)
    - [Query Chains](#query-chains)
    - [Attributes That Appear at Runtime](#attributes-that-appear-at-runtime)
    - [Scopes Named Like Columns](#scopes-named-like-columns)
- [The Logged-In User](#the-logged-in-user)
- [Editor Setup](#editor-setup)
- [Removing Model Types](#removing-model-types)

<a name="introduction"></a>
## Introduction

A model's columns live in its table, not in its class. Your editor reads the class, so it cannot tell that `post.title` is a string, or that `post.author_id` does not exist at all. Without help, every attribute of a model reads as "anything", and a typo only shows up when the code runs.

The `model:types` command closes that gap. It reads your models and your database and writes a type stub (a `.pyi` file) for each model, describing every column with its type and every relationship with the model it returns. Your editor then completes `post.` with the real columns and flags a name that is neither a column nor a relationship:

```python
post = Post.findOrFail(1)

post.title          # str
post.author         # User
post.comments       # a collection of Comment
post.author_id      # flagged: Post has no such column
```

Model types are entirely optional. Nothing is written until you run the command, your models are never changed, and Python never reads a stub, so the types have no effect on how your application runs. If you do not want them, you never need to think about them.

> [!NOTE]
> This is the Venom counterpart of Laravel's `barryvdh/laravel-ide-helper` model helpers, built into VenomORM.

<a name="generating-model-types"></a>
## Generating Model Types

Run the command from your project. Migrate first, since the columns are read from your tables:

```shell
venom migrate
venom model:types
```

```
Model types written for 3 model file(s) to .venom/types.
Pointed editors at the stubs: [tool.pyright] stubPath in pyproject.toml.
Left the generated stubs out of git: /.venom/ in .gitignore.
```

<a name="where-the-types-live"></a>
### Where the Types Live

The stubs go into a hidden `.venom/types` folder at the root of your project, apart from your code. They mirror the layout of `app/Models`:

```
.venom/
    types/
        app/
            __init__.pyi
            Models/
                __init__.pyi
                Post.pyi
                User.pyi
        venom_types.pyi
```

The `venom_types.pyi` file beside them holds the type of [the logged-in user](#the-logged-in-user).

Your `app/Models` folder stays as it was: no `.pyi` file is written next to your models. The first time it runs, the command also makes two small changes so the folder works without any setup:

- It adds a `[tool.pyright]` section to `pyproject.toml` that points pyright and Pylance at the folder. A `stubPath` you have already set is never changed; the command tells you to point it at `.venom/types` instead.
- It adds `/.venom/` to `.gitignore`, because the stubs are generated from your database and every developer writes their own.

```toml
[tool.pyright]
# Model types written by `venom model:types`. To stop using them, delete this section and the .venom folder.
stubPath = ".venom/types"
```

Pass `--no-config` to write the stubs without touching `pyproject.toml` or `.gitignore`:

```shell
venom model:types --no-config
```

<a name="keeping-them-up-to-date"></a>
### Keeping Them Up to Date

Once a project has a `.venom/types` folder, the stubs follow your work on their own:

- **Tables.** `migrate`, `migrate:rollback`, `migrate:reset`, `migrate:refresh` and `migrate:fresh` refresh the stubs after they run. `make:migration` alone changes nothing yet: the table changes when you migrate.
- **Models.** While `venom serve` is running, saving a file in `app/Models` reloads the server, and the reload writes the stubs again, so a new relationship or cast reaches your editor a moment after you save. The server also checks when it starts, which catches models you changed while it was stopped.

The server rewrites the stubs only when a model file actually changed since they were written. Outside `venom serve`, such as with `--no-reload` or in production, it never writes them. To refresh by hand at any time, run the command again:

```shell
venom model:types
```

The folder is rewritten each time, so a model you deleted leaves no stub behind. A project that never ran `model:types` has no such folder, and neither migrations nor the server write anything.

> [!NOTE]
> If a model cannot be imported while the stubs are refreshed, such as halfway through an edit, the migration or the server goes on as usual, prints a warning, and leaves the stubs as they were.

<a name="what-the-types-describe"></a>
## What the Types Describe

A generated stub reads like the model it describes. Here is the stub for a `Post` with an author, comments and a scope:

```python
class Post(HasFactory, Model):
    id: int
    title: str
    body: str
    published: ColumnScope[bool]
    created_at: Carbon | None
    updated_at: Carbon | None
    user_id: int | None

    author: User
    comments: RelatedCollection[Comment]

    def scopePublished(this, query): ...
    def excerpt(this, length: int=120) -> str: ...

    @classmethod
    def findOrFail(cls, key: Any, *columns: Any) -> Post: ...
    ...
```

<a name="columns"></a>
### Columns

Each column is typed from its cast when the model has one, and from the column's type in the database otherwise. A column that accepts `NULL` is typed as `... | None`.

| Cast or column type | Type |
|---|---|
| `integer`, `int`, `timestamp` casts, and integer columns | `int` |
| `float`, `double`, `real` casts and columns | `float` |
| `decimal` cast | `Decimal` |
| `boolean`, `bool` casts | `bool` |
| `string` cast, and `varchar`, `char`, `text` and `uuid` columns | `str` |
| `datetime` casts, and the `created_at`, `updated_at` and `deleted_at` columns | `Carbon` |
| `date` cast | `datetime.date` |
| binary columns | `bytes` |
| `array`, `json`, `object`, `collection`, `encrypted` and `hashed` casts | `Any` |
| [enum casts](/docs/{{version}}/venomorm-mutators#enum-casting), `AsCollection` and the other cast classes, and [custom casts](/docs/{{version}}/venomorm-mutators#custom-casts) | `Any` |

A column whose value depends on the database driver, such as a boolean or decimal column without a cast, is typed as `Any`. A cast makes it exact, which is also what makes its value exact at runtime. See [attribute casting](/docs/{{version}}/venomorm-mutators#attribute-casting).

Every cast works at runtime, whatever its type in the stub. A cast class can return anything, so its column reads as `Any`. To give such a column an exact type, annotate it on the model, as described in [attributes that appear at runtime](#attributes-that-appear-at-runtime). Your annotation is kept in the stub in place of the generated type:

```python
class Server(Model):
    status: ServerStatus

    casts = {
        'status': ServerStatus,
    }
```

<a name="relationships"></a>
### Relationships

A relationship that returns one model is typed as that model: `post.author` is a `User`. A relationship that returns many is typed as a collection of them: `post.comments` is a `RelatedCollection[Comment]`, so a `for` loop over it gives `Comment` objects. Both kinds work whether you declared them as [methods or as class attributes](/docs/{{version}}/venomorm-relationships#defining-relationships). Calling the relationship, `post.comments()`, still returns the relationship to query further.

A polymorphic `morphTo` relationship can return several models, so it is typed as `Any`.

> [!WARNING]
> A to-one relationship is typed as the model, not as `... | None`, so that `post.author.name` reads naturally. When its foreign key may be empty, check for `None` yourself, as the value really is `None` at runtime.

<a name="retrieving-models"></a>
### Retrieving Models

The methods that return the model itself are typed with it, so the result of a lookup has the model's columns too:

| Method | Type |
|---|---|
| `Post.find(1)` | `Post \| None` |
| `Post.find([1, 2])` | `Collection[Post]` |
| `Post.findOrFail(1)`, `Post.firstOrFail()` | `Post` |
| `Post.first()` | `Post \| None` |
| `Post.create({...})`, `Post.make({...})` | `Post` |
| `Post.all()` | `Collection[Post]` |
| `post.fresh()` | `Post \| None` |
| `post.refresh()`, `post.replicate()`, `post.load(...)` | `Post` |

<a name="query-chains"></a>
### Query Chains

A query keeps its model from the first call to the last, however many calls come between. These types are part of VenomORM itself, so they need no stubs and work before you have ever run `model:types`:

```python
User.where('active', True).orderBy('name').first()      # User | None
User.where('active', True).get()                        # Collection[User]
User.with_('posts').whereNull('banned_at').firstOrFail() # User
User.latest().paginate(15)                              # LengthAwarePaginator[User]
User.latest().limit(3).get().first()                    # User | None

for user in User.oldest().get():
    user                                                # User
```

| Call | Type |
|---|---|
| `where`, `orderBy`, `with_`, `latest`, `limit` and every other method that returns the query | `EloquentBuilder[User]` |
| `get()`, `all()`, `find([1, 2])` | `Collection[User]` |
| `first()`, `find(1)` | `User \| None` |
| `firstOrFail()`, `findOrFail(1)`, `sole()` | `User` |
| `create`, `make`, `firstOrCreate`, `firstOrNew`, `updateOrCreate` | `User` |
| `paginate()` | `LengthAwarePaginator[User]` |
| `simplePaginate()` | `Paginator[User]` |
| `cursorPaginate()` | `CursorPaginator[User]` |
| `count()`, `exists()` and the other aggregates | `int`, `bool` and so on |

A collection keeps its model through `filter`, `sortBy`, `take` and the other methods that return the same items, and looping over a collection or a paginator gives the model.

A relationship's query is typed the same way once the type checker knows what the relationship returns. `hasMany(Post)` returns a `HasManyRelation[Post]`, so annotate the relationship method with it:

```python
from venomorm import Model
from venomorm.relations import HasManyRelation

from app.Models.Post import Post


class User(Model):
    def posts(this) -> HasManyRelation[Post]:
        return this.hasMany(Post)


user.posts().where('published', True).latest().first()  # Post | None
user.posts().create({'title': 'First'})                 # Post
```

Each kind of relationship has its own class in `venomorm.relations`: `HasOneRelation`, `HasManyRelation`, `BelongsToRelation`, `BelongsToManyRelation` and so on. A relationship declared with the model's name as a string, `this.hasMany('Post')`, reads as a relationship of `Any`, since a type checker cannot follow a name.

> [!WARNING]
> Some calls cannot be typed, and their results read as `Any`. A dynamic where such as `User.whereEmail(...)` and a [local scope](/docs/{{version}}/venomorm#local-scopes) such as `User.active()` are found by name when the code runs, so the chain after them is untyped. Start the chain with a typed call, or annotate the variable you assign the result to. `lazy()` and `cursor()` are not typed yet either.

<a name="attributes-that-appear-at-runtime"></a>
### Attributes That Appear at Runtime

Some attributes exist only after a query creates them. The stubs allow the ones VenomORM knows about, so they are never flagged:

- the count of every relationship, as `withCount` names it: `posts_count`, `approved_comments_count`;
- every name in the model's `appends`;
- `pivot`, on a model loaded through a many-to-many relationship.

For any other attribute you add at runtime, such as a column from `selectRaw`, annotate it on the model. An annotation you write is kept in the stub as it is, and it has no effect on how the model runs:

```python
class User(Model):
    total_spent: float  # added by the selectRaw in the report query
```

You can also read any attribute without a check with `getAttribute`:

```python
user.getAttribute('total_spent')
```

<a name="scopes-named-like-columns"></a>
### Scopes Named Like Columns

A [local scope](/docs/{{version}}/venomorm#local-scopes) may share its name with a column, as `scopePublished` and the `published` column do. On a model, `post.published` reads the column; on the class, `Post.published()` runs the scope. The stub types such a column as `ColumnScope[bool]`, which gives each use its own type, so neither is flagged.

<a name="the-logged-in-user"></a>
## The Logged-In User

`auth().user()`, `request.user()`, `Auth.user()` and an injected `ctx.Auth` all return the logged-in user, and each is typed as your application's own user model, so its columns and methods complete like any other model's:

```python
user = auth().user()    # User | None

if user is not None:
    user.email          # str
```

Which model that is comes from `config/auth.py`: the `model` of the provider that the default guard uses. `model:types` reads it and writes one small file, `.venom/types/venom_types.pyi`, naming it:

```python
from app.Models.Member import Member

CurrentUser = Member
```

Change the model in `config/auth.py` and the next `venom model:types` or `venom migrate` writes the file again. Like the model stubs, it is read only by type checkers and changes nothing about how your application runs.

A project that has never run `model:types` still gets a typed user: Venom assumes `app.Models.User`, the model a new project starts with. When there is no such model either, the user reads as an object with `getAuthIdentifier()` whose other attributes are `Any`.

> [!NOTE]
> The type is the default guard's model. If another guard uses a different model, `auth('admin').user()` still reads as the default one, so annotate the variable yourself: `admin: Admin | None = auth('admin').user()`.

<a name="editor-setup"></a>
## Editor Setup

The stubs are read by every editor and type checker that follows `pyproject.toml`'s `[tool.pyright]` section: VS Code with Pylance, and pyright on the command line.

By default, Pylance uses the types for completions and hover information, but does not report errors. To have names such as `post.author_id` underlined, turn on basic type checking, in your VS Code settings or in `pyproject.toml`:

```toml
[tool.pyright]
stubPath = ".venom/types"
typeCheckingMode = "basic"
```

To check the whole project from the terminal or in CI, run pyright:

```shell
pyright app routes
```

mypy reads stubs from its `mypy_path` setting. The command does not write this section for you:

```toml
[tool.mypy]
mypy_path = ".venom/types"
```

mypy does not work out the return type of a method that has no annotation, so under mypy a relationship method needs one before its [query chain](#query-chains) is typed.

<a name="removing-model-types"></a>
## Removing Model Types

Delete the `.venom` folder and the `[tool.pyright]` section the command added to `pyproject.toml`. Your models, migrations and application are unaffected, since they never depended on the stubs.
