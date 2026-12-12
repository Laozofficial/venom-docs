# Installation

- [Meet Venom](#meet-venom)
    - [Why Venom?](#why-venom)
- [Creating a Venom Application](#creating-a-venom-application)
    - [Server Requirements](#server-requirements)
    - [Installing the Venom Installer](#installing-the-venom-installer)
    - [Creating an Application](#creating-an-application)
    - [What venom new Does](#what-venom-new-does)
    - [Installer Options](#installer-options)
- [Running Your Application](#running-your-application)
    - [The Project's Virtual Environment](#the-projects-virtual-environment)
    - [The Development Server](#the-development-server)
- [Initial Configuration](#initial-configuration)
    - [Environment Based Configuration](#environment-based-configuration)
    - [The Application Key](#the-application-key)
    - [Databases and Migrations](#databases-and-migrations)
- [Installing Without the Installer](#installing-without-the-installer)
    - [Installing From GitHub](#installing-from-github)
- [Editor Support](#editor-support)
- [Next Steps](#next-steps)

<a name="meet-venom"></a>
## Meet Venom

Venom is a web application framework for Python whose entire surface is modelled on Laravel: the
same method names, the same validation rule strings, the same `make:` commands, the same Fang
templates and the same resource controllers. If you know Laravel, you can read a Venom project on day
one. If you know neither, Venom is designed to be the first Python you ever write.

```python
from venom import Controller, ctx
from app.Models import Post


class PostController(Controller):
    def update(this, request: ctx.Request, post: Post):
        post.update(request.validate({
            'title': 'sometimes|string|max:255',
            'body': 'sometimes|string',
        }))
        return post
```

A Laravel developer relearns exactly one rule: `public function name()` becomes `def name(this):`.

<a name="why-venom"></a>
### Why Venom?

**One obvious way.** A new project comes with everything chosen for you: VenomORM for the database,
Fang for templates, one command line tool. There is nothing to pick before you can build.

**Generators write the first version of everything.** `venom make:model Post --all` writes a model,
migration, controller, form requests, resource and policy that already work together.

**The framework behind one word.** Type-hint `ctx.Request`, `ctx.Auth` or `ctx.Session` in a
controller action and it is handed to you. Autocomplete on `ctx.` is the tour of the framework. See
[ctx](/docs/{{version}}/ctx).

**The Python that scares people is hidden.** Virtual environments, pip, ASGI servers and async are
handled by the command line or made optional. Actions are ordinary synchronous functions.

**Errors teach.** With debug mode on, an unhandled exception explains itself in plain English and
suggests the fix.

<a name="creating-a-venom-application"></a>
## Creating a Venom Application

<a name="server-requirements"></a>
### Server Requirements

Venom needs very little:

- Python 3.11 or newer (3.11, 3.12 and 3.13 are tested)
- pip, which comes with Python
- git, if you want `venom new` to initialise a repository for you (optional)
- a MySQL, MariaDB, PostgreSQL or SQL Server server, only if you choose one of them (SQLite ships with
  Python and needs nothing)

You can check your Python version from a terminal:

```shell
python --version
```

<a name="installing-the-venom-installer"></a>
### Installing the Venom Installer

The `venom` command comes from the `venom-console` package. It has no dependencies of its own and
works before any framework is installed, the way the `laravel` installer does:

```shell
pip install venom-console
```

<a name="creating-an-application"></a>
### Creating an Application

Create a new application with `venom new`, giving it a folder name:

```shell
venom new example-app
```

The installer asks which database your application will use:

```
Which database will your application use?
  [0] SQLite
  [1] MySQL
  [2] MariaDB
  [3] PostgreSQL
  [4] SQL Server
Choose [0]:
```

Type the number of your choice and press Enter. Pressing Enter alone takes the default, SQLite.

Pick SQLite if you are not sure. It keeps the whole database in one file inside your project and needs
no server. You can change your mind later in the `.env` file.

When the installer finishes, it prints the next steps:

```
Done. Next steps:
  cd example-app
  venom serve
```

The project name must start with a letter and contain only letters, numbers, `-` and `_`. A name such
as `2048-game` or `my app` is refused with a message that explains why.

<a name="what-venom-new-does"></a>
### What venom new Does

`venom new` does everything you would otherwise do by hand:

1. Creates the folder `example-app` and writes the application skeleton into it: Laravel's folder
   layout, file for file, with `.py` where Laravel has `.php`. See the
   [directory structure](/docs/{{version}}/structure).
2. Writes `.env` and `.env.example` for the database you picked, with a freshly generated `APP_KEY`.
3. Writes `pyproject.toml`, listing the framework and its ORM as the app's dependencies, pinned to the
   current release line:

    ```toml
    dependencies = ["venom-framework>=0.0.4,<0.1", "venom-orm>=0.0.2,<0.1"]
    ```

    For MySQL, MariaDB, PostgreSQL and SQL Server the ORM is listed with its driver extra:
    `venom-orm[mysql]`, `venom-orm[mariadb]`, `venom-orm[pgsql]` or `venom-orm[sqlsrv]`.
4. Creates a virtual environment in `example-app/.venv` and installs those packages into it. If they
   cannot be installed from PyPI, it installs the same packages from their GitHub repositories, from
   the `0.x` branch of the current line. If that fails too, it prints the exact `pip install` command
   to run later.
5. Runs `git init` with a `main` branch, when git is installed and the folder is not a repository yet.

<a name="installer-options"></a>
### Installer Options

`venom new` accepts these options:

| Option | What it does |
|---|---|
| `--database=` | The database to use: `sqlite`, `mysql`, `mariadb`, `pgsql` or `sqlsrv`. Skips the question. |
| `--path=` | Create the project inside this folder instead of the current one. |
| `--no-interaction` | Never ask questions. The database defaults to SQLite. |
| `--no-install` | Skip creating the virtual environment and installing the packages. |
| `--no-git` | Skip `git init`. |
| `--force` | Create the project even if the folder already exists and is not empty. |

For example, a PostgreSQL application created in another folder, with no git repository:

```shell
venom new shop --database=pgsql --path=/home/ada/code --no-git
```

When the terminal cannot answer questions (a script or a CI job), the installer behaves as if
`--no-interaction` were passed and picks SQLite, unless `--database` names another database. An unknown
database name stops the installer and lists the five it knows.

Run `venom help new` to see the options from the command line.

<a name="running-your-application"></a>
## Running Your Application

<a name="the-projects-virtual-environment"></a>
### The Project's Virtual Environment

`venom new` comes from the installer. Every other command (`serve`, `make:model`, `migrate`,
`tinker` and the rest) comes from the framework, which was installed into your project's `.venv`. Make
that environment active in your terminal so the `venom` command finds them:

```shell
cd example-app

# macOS and Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Running `venom` with no arguments lists every command that is available, grouped by namespace as
Artisan's list is. If you only see `new`, the project's environment is not active.

> [!NOTE]
> You can also install the framework into the Python you used for the installer, with
> `pip install venom-framework`. The framework depends on `venom-console` and `venom-orm`, so this one
> command installs the installer and VenomORM too, and every `venom` command then works without activating anything.

<a name="the-development-server"></a>
### The Development Server

Start the development server:

```shell
venom serve
```

Your application is now running at `http://127.0.0.1:8000`. Open it in a browser and you will see the
welcome page. Press `Ctrl+C` to stop the server.

The server restarts itself whenever you change a file in the project, so you never restart it by hand
while you work. It accepts these options:

| Option | Default | What it does |
|---|---|---|
| `--host=` | `127.0.0.1` | The address to listen on. Use `0.0.0.0` to reach the app from other devices on your network. |
| `--port=` | `8000` | The port to listen on. |
| `--no-reload` | | Do not restart when files change. |

```shell
venom serve --host=0.0.0.0 --port=8080
```

`venom serve` works from any folder inside the project: it walks up from the current folder until it
finds one with `app` and `routes` folders. Outside a project it tells you to run `venom new` first.

<a name="initial-configuration"></a>
## Initial Configuration

All of Venom's configuration lives in the `config` folder, one Python file per area, each defining a
dict named `config`. Every option is listed in the file, often with a comment explaining it, so look
through them once to see what you can change. See the [configuration](/docs/{{version}}/configuration)
documentation for the details.

Venom needs almost no configuration out of the box. You are free to start building right away.

<a name="environment-based-configuration"></a>
### Environment Based Configuration

Values that change between the computer you develop on and the server you deploy to, such as the
database password or whether debug mode is on, live in the `.env` file in the project root. A new
SQLite application's `.env` looks like this:

```ini
APP_NAME=example-app
APP_ENV=local
APP_KEY=base64:...
APP_DEBUG=true
APP_URL=http://localhost:8000

LOG_CHANNEL=stack

DB_CONNECTION=sqlite
# DB_DATABASE=database/database.sqlite

SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync

MAIL_MAILER=log
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=hello@example.com
MAIL_FROM_NAME=example-app
```

The `.env` file is listed in `.gitignore`, so it never reaches your repository. `.env.example` is the
copy you commit, so the next developer knows which values to fill in.

> [!WARNING]
> `venom new` writes the same content to `.env` and `.env.example`, including the generated
> `APP_KEY`. Clear the `APP_KEY` value in `.env.example` before you commit it, and run
> `venom key:generate` on every new copy of the project.

<a name="the-application-key"></a>
### The Application Key

`APP_KEY` signs your application's cookies, including the session cookie. `venom new` generates one
for you. To generate a new key, use `key:generate`:

```shell
venom key:generate
```

The command writes the key into `.env`. If a key is already set, it refuses and asks for `--force`;
`--show` prints a new key without changing any file:

```shell
venom key:generate --force
venom key:generate --show
```

<a name="databases-and-migrations"></a>
### Databases and Migrations

With SQLite, the database is the file `database/database.sqlite`, created the first time the
application connects to it. Create your tables by running the migrations; a new application already has
one, for the `users`, `password_reset_tokens` and `sessions` tables:

```shell
venom migrate
```

For MySQL, MariaDB, PostgreSQL or SQL Server, `venom new` filled in the connection details with the
usual local defaults. A MySQL application's `.env` has:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example-app
DB_USERNAME=root
DB_PASSWORD=
```

PostgreSQL uses port `5432` and the user `postgres`. SQL Server (`--database=sqlsrv`) uses port `1433`
and the user `sa`. Create the database on your server, adjust these values to match it, then run
`venom migrate`.

To switch an existing SQLite application to another database later, change `DB_CONNECTION` and the
other `DB_` values in `.env`, and install the driver for it:

```shell
pip install "venom-orm[mysql]"      # or venom-orm[mariadb], venom-orm[pgsql], venom-orm[sqlsrv]
```

Seed the database with the test user the starter seeder creates:

```shell
venom db:seed
```

<a name="installing-without-the-installer"></a>
## Installing Without the Installer

The installer is the recommended way, but nothing stops you from installing the framework first. The
framework depends on the installer and on VenomORM, as Laravel ships with Eloquent, so this installs
all three:

```shell
pip install venom-framework
venom new example-app
```

SQLite needs nothing more. For another database, an extra adds its driver:

| Extra | Installs |
|---|---|
| `venom-framework[mysql]` | the MySQL driver |
| `venom-framework[mariadb]` | the MariaDB driver |
| `venom-framework[pgsql]` | the PostgreSQL driver (`[postgres]` is the same) |
| `venom-framework[sqlsrv]` | the SQL Server driver |
| `venom-framework[all]` | every driver |

The `venomorm` extra from earlier releases still works and changes nothing. Every project `venom new`
creates lists both `venom-framework` and `venom-orm` in its `pyproject.toml`.

VenomORM is still a package of its own. To use another ORM, leave it out of package discovery with
`dontDiscover = ['venomorm']` in `bootstrap/providers.py`; see
[Using Another ORM](/docs/{{version}}/database#using-another-orm). Routes, controllers, middleware,
sessions, cache, queues, mail and raw SQL through `DB` all work without it.

<a name="installing-from-github"></a>
### Installing From GitHub

Until a release is on PyPI, install the packages from their repositories:

```shell
pip install "git+https://github.com/Laozofficial/venom-console" \
    "git+https://github.com/Laozofficial/venom-orm" \
    "git+https://github.com/Laozofficial/venom-fang" \
    "git+https://github.com/Laozofficial/venom-auth" \
    "git+https://github.com/Laozofficial/venom-validator" \
    "git+https://github.com/Laozofficial/venom"
```

`venom new` falls back to this on its own when PyPI does not have the packages.

<a name="editor-support"></a>
## Editor Support

Every Venom file is an ordinary Python file, so every Python editor, debugger, linter and formatter
works with it. A new project includes `.vscode/settings.json`, which points Visual Studio Code at the
project's own virtual environment, so autocomplete knows about Venom from the first time you open the
folder:

```json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
}
```

On Windows the path is `.venv/Scripts/python.exe`.

<a name="next-steps"></a>
## Next Steps

Now that your application is running, you may be wondering what to learn next. These pages build the
foundation:

- [Configuration](/docs/{{version}}/configuration)
- [Directory Structure](/docs/{{version}}/structure)
- [Request Lifecycle](/docs/{{version}}/lifecycle)
- [ctx](/docs/{{version}}/ctx)
- [Deployment](/docs/{{version}}/deployment)

Then look at the features you will use every day: [routing](/docs/{{version}}/routing),
[controllers](/docs/{{version}}/controllers), [Fang templates](/docs/{{version}}/fang) and the
[database](/docs/{{version}}/database).
