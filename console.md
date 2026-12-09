# Artisan Console

- [Introduction](#introduction)
    - [Listing Commands](#listing-commands)
    - [Getting Help](#getting-help)
    - [Tinker (REPL)](#tinker)
    - [Running Code Without the Prompt](#tinker-execute)
- [Writing Commands](#writing-commands)
    - [Generating Commands](#generating-commands)
    - [Command Structure](#command-structure)
    - [Exit Codes](#exit-codes)
- [Closure Commands](#closure-commands)
- [Defining Input Expectations](#defining-input-expectations)
    - [Arguments](#arguments)
    - [Options](#options)
    - [Options With Values](#options-with-values)
    - [Option Shortcuts](#option-shortcuts)
    - [Input Arrays](#input-arrays)
    - [Option Arrays](#option-arrays)
    - [Input Descriptions](#input-descriptions)
- [Command I/O](#command-io)
    - [Retrieving Input](#retrieving-input)
    - [Prompting for Input](#prompting-for-input)
    - [Writing Output](#writing-output)
    - [Tables](#tables)
    - [Failing a Command](#failing-a-command)
- [Registering Commands](#registering-commands)
    - [Commands in Your Application](#commands-in-your-application)
    - [Commands in Packages](#commands-in-packages)
    - [Hidden Commands](#hidden-commands)
- [Programmatically Executing Commands](#programmatically-executing-commands)
    - [Calling Commands From Other Commands](#calling-commands-from-other-commands)
    - [Calling Commands From Your Code](#calling-commands-from-your-code)
- [Testing Commands](#testing-commands)

<a name="introduction"></a>
## Introduction

`venom` is the command line interface included with Venom. It is Venom's `php artisan`: it creates projects, generates code, runs migrations, works the queue and runs the scheduler. You type it the same way you would type `php artisan`, without the `php`:

```shell
venom migrate
venom make:model Post --all
venom queue:work
```

The executable itself comes from the `venom-console` package, which also holds the command framework described on this page. The framework, VenomORM and any other installed package add their own commands to it, and so does your project.

> [!NOTE]
> Laravel's console is a class named `Artisan` and an executable named `artisan`. In Venom the executable is `venom` and the `Artisan` name is kept for the facade you use in `routes/console.py`, so `Artisan.command(...)` reads exactly as `Artisan::command(...)` does.

<a name="listing-commands"></a>
### Listing Commands

To see every command that is available, run `venom` with no arguments, or `venom list`:

```shell
venom list
```

Commands are grouped by the namespace in front of the colon, as Artisan groups them: every `make:` command sits under `make`, every `queue:` command under `queue`. Commands without a namespace, such as `serve`, `tinker` and `about`, come first.

The version of the console is printed with `--version` (or `-V`):

```shell
venom --version
```

The `about` command shows the versions of Venom, venom-console and Python, and the Python executable the project runs on:

```shell
venom about
```

<a name="getting-help"></a>
### Getting Help

Every command has a help screen that shows its description, usage line, arguments and options. Put `help` in front of the command name, or pass `--help` (or `-h`) after it:

```shell
venom help migrate
venom make:controller --help
```

If you mistype a command name, Venom tells you which commands look closest:

```shell
venom migrat

 Command "migrat" is not defined.

Did you mean one of these?
    migrate
```

<a name="tinker"></a>
### Tinker (REPL)

`venom tinker` opens a Python prompt inside your booted application, as `php artisan tinker` does. Configuration is loaded, the database is connected and the routes are registered, so you can try your models and services interactively:

```shell
venom tinker
```

The prompt starts with a lot already imported for you:

- every class in `app/Models`, by its own name (`User`, `Post`, ...)
- every name `from venom import ...` offers: `Str`, `Carbon`, `Http`, `Cache`, `Mail`, `Storage`, `Event` and the rest
- `app`, the booted application, and `config`, the config helper
- whatever your service providers offer through a `tinkerNames()` method. VenomORM's provider adds `DB`, `Schema`, `Model` and the other VenomORM names, so `DB.table('users').count()` works straight away

```python
>>> User.query().count()
3
>>> Post.factory().count(3).create()
>>> Str.slug('Hello World')
'hello-world'
>>> config('app.name')
'Blog'
```

When IPython is installed, tinker uses it. Pass `--plain` to get the standard Python prompt even when IPython is there:

```shell
venom tinker --plain
```

Leave the prompt with `exit()`, or press Ctrl+D (Ctrl+Z then Enter on Windows).

<a name="tinker-execute"></a>
### Running Code Without the Prompt

The `--execute` option runs a piece of code against the booted application and exits. When the code is an expression, its value is printed:

```shell
venom tinker --execute="User.query().count()"
venom tinker --execute="print(config('app.env'))"
```

If the code raises an exception, tinker prints it, and when Venom recognises the mistake it prints the suggested fix too. The exit code is `1` in that case, so `--execute` is safe to use in scripts.

<a name="writing-commands"></a>
## Writing Commands

In addition to the commands Venom provides, you can build your own. Commands live in the `app/Console/Commands` directory. Every command class in that folder is found automatically when you run `venom` inside the project, so there is nothing to register.

<a name="generating-commands"></a>
### Generating Commands

To create a new command, use the `make:command` command. It writes the class into `app/Console/Commands` and adds an import line to the folder's `__init__.py`:

```shell
venom make:command SendEmails
```

The class name gets a `Command` suffix when you leave it off, so the command above writes `app/Console/Commands/SendEmailsCommand.py`. Its signature defaults to `app:` followed by the class name in kebab case (`app:send-emails`). Pass `--command` to choose the terminal name yourself:

```shell
venom make:command SendEmails --command=mail:send
```

The generated file is a complete, working command:

```python
from venom import Command, public


class SendEmailsCommand(Command):
    signature = 'mail:send'
    description = 'Command description'

    @public
    def handle(this):
        this.info('mail:send ran.')
```

`make:command` refuses to overwrite a file that already exists. Pass `--force` to replace it.

<a name="command-structure"></a>
### Command Structure

A command is a class that extends `Command`. It sets two class attributes, `signature` and `description`, and implements a `handle` method. The `signature` is the command's name followed by the arguments and options it accepts, in Laravel's signature syntax. The `description` is what `venom list` shows next to the name.

The `handle` method runs when the command is called. Put your logic there:

```python
from venom import Command, public
from app.Models import User
from app.Mail import Newsletter
from venom import Mail


class SendEmailsCommand(Command):
    signature = 'mail:send {user : The ID of the user} {--queue : Queue the email instead of sending it}'
    description = 'Send the newsletter to a user'

    @public
    def handle(this):
        user = User.findOrFail(this.argument('user'))

        if this.option('queue'):
            Mail.to(user).queue(Newsletter(user))
            this.info(f'Newsletter queued for {user.email}.')
        else:
            Mail.to(user).send(Newsletter(user))
            this.info(f'Newsletter sent to {user.email}.')
```

Here is a real command from the Venom demo application. It removes draft posts nobody has touched for a while, and only counts them when `--dry-run` is passed:

```python
from venom import Carbon, Command, public
from app.Models import Post


class PruneDraftsCommand(Command):
    signature = 'posts:prune-drafts {--days=30 : Delete drafts older than this many days} {--dry-run : Only count them}'
    description = 'Delete draft posts nobody has touched for a while'

    @public
    def handle(this):
        cutoff = Carbon.now().subDays(int(this.option('days')))
        drafts = Post.where('published', False).where('updated_at', '<', cutoff)
        count = drafts.count()
        if this.option('dry-run'):
            this.info(f'{count} drafts would be deleted.')
            return 0
        drafts.delete()
        this.info(f'Deleted {count} drafts.')
        return 0
```

```shell
venom posts:prune-drafts --days=60 --dry-run
```

> [!NOTE]
> A command that needs the database, the cache or mail can use them right away when it runs inside a project: the console finds the project and the commands that touch application services boot it. Venom's own commands call `bootApplication()` from `venom.support.project` at the start of `handle`, and you can do the same in a command of your own when you need the application object itself:
>
> ```python
> from venom.support.project import bootApplication
>
> def handle(this):
>     app = bootApplication()
>     this.line(str(app.storagePath('logs')))
> ```

<a name="exit-codes"></a>
### Exit Codes

Whatever `handle` returns becomes the command's exit code. Returning nothing (`None`) means success, which is exit code `0`. Return any other integer to report failure to the shell or to a script that runs your command:

```python
@public
def handle(this):
    if not this.confirm('Really wipe the cache?'):
        return 1

    Cache.flush()
    this.info('Cache cleared.')
```

<a name="closure-commands"></a>
## Closure Commands

Not every command needs a class. A closure command is a function registered in `routes/console.py` with `Artisan.command`. Think of the file as the console's equivalent of `routes/web.py`: it defines entry points into your application, only for the terminal.

`Artisan.command` takes the signature and the function. Used as a decorator it takes only the signature:

```python
from venom import Artisan


@Artisan.command('inspire')
def inspire(command):
    command.comment('Simplicity is the ultimate sophistication.')
```

Or pass the function as the second argument, which is handy for a one liner:

```python
Artisan.command('inspire', lambda command: command.comment('Simplicity is the ultimate sophistication.'))
```

The function receives one argument, the running command. Everything a class based command does through `this` you do through that argument: `command.argument(...)`, `command.option(...)`, `command.info(...)`, `command.ask(...)`. Arguments and options come from the signature exactly as they do for a class:

```python
from venom import Artisan
from app.Models import Post


@Artisan.command('posts:count {--drafts : Count only the drafts}')
def countPosts(command):
    query = Post.where('published', False) if command.option('drafts') else Post.query()
    command.info(f'{query.count()} posts')
```

```shell
venom posts:count --drafts
```

What the function returns is the exit code, as with `handle`.

> [!NOTE]
> In Laravel, arguments named in the signature are also handed to the closure as parameters (`function (string $user)`). In Venom the closure receives only the command; read each argument with `command.argument('user')`.

> [!WARNING]
> Closure commands have no description yet, so `venom list` shows them with an empty description column. Use a class in `app/Console/Commands` when the description matters.

`routes/console.py` is also where the task schedule is defined; see the [scheduling documentation](/docs/{{version}}/scheduling).

<a name="defining-input-expectations"></a>
## Defining Input Expectations

When you write a command, you gather input from the user through arguments and options. The `signature` attribute declares them all in one expressive, route-like string, the same syntax Laravel uses.

<a name="arguments"></a>
### Arguments

Arguments are wrapped in curly braces after the command name. This command requires one argument, `user`:

```python
signature = 'mail:send {user}'
```

Make an argument optional with a question mark, or give it a default value, which also makes it optional:

```python
# Optional argument...
signature = 'mail:send {user?}'

# Optional argument with a default value...
signature = 'mail:send {user=foo}'
```

An optional argument that is not given reads as `None`, or as its default. A default value is always a string, the same way it would be if the user typed it.

A required argument that is missing stops the command before `handle` runs, with a friendly message:

```shell
venom mail:send

 Not enough arguments (missing: "user").
```

Passing more arguments than the signature declares stops it too: `Too many arguments, expected arguments: "user".`

<a name="options"></a>
### Options

Options are prefixed by two hyphens (`--`) when given on the command line, and in the signature. There are two kinds: options that receive a value and options that do not. An option without a value is a boolean switch:

```python
signature = 'mail:send {user} {--queue}'
```

Here `--queue` may be passed. When it is, `this.option('queue')` is `True`, otherwise `False`:

```shell
venom mail:send 1 --queue
```

<a name="options-with-values"></a>
### Options With Values

An option that expects a value has an equals sign after its name:

```python
signature = 'mail:send {user} {--queue=}'
```

The user passes the value after an equals sign or as the next word; both forms are accepted:

```shell
venom mail:send 1 --queue=default
venom mail:send 1 --queue default
```

When the option is not passed at all, its value is `None`. To give it a default, write the default after the equals sign:

```python
signature = 'mail:send {user} {--queue=default}'
```

An option with a default may also be passed with no value (`--queue` on its own), in which case the default is used. An option without a default that is passed with no value stops the command with `The "--queue" option requires a value.`

<a name="option-shortcuts"></a>
### Option Shortcuts

Give an option a one letter shortcut by writing it before the option name, separated by a `|`:

```python
signature = 'mail:send {user} {--Q|queue=}'
```

On the command line the shortcut takes a single hyphen. The value may follow directly, after an equals sign, or as the next word:

```shell
venom mail:send 1 -Qdefault
venom mail:send 1 -Q=default
venom mail:send 1 -Q default
```

Boolean shortcuts can be grouped: with `{--f|force} {--v|verbose}` in the signature, `-fv` sets both.

An option the signature does not know about stops the command, and Venom suggests the closest match:

```shell
venom greet Ada --shuot

 The "--shuot" option does not exist. Did you mean "--shout"?
```

A literal `--` ends option parsing: everything after it is an argument, even words that start with a hyphen.

<a name="input-arrays"></a>
### Input Arrays

To accept several values for one argument, add a `*` after its name:

```python
signature = 'mail:send {user*}'
```

All the remaining words become a list:

```shell
venom mail:send 1 2 3
```

```python
this.argument('user')   # ['1', '2', '3']
```

Combine `*` with `?` for an optional array argument, which reads as an empty list when nothing is given:

```python
signature = 'mail:send {user?*}'
```

An array argument collects every remaining argument, so it must be the last argument in the signature.

<a name="option-arrays"></a>
### Option Arrays

An option that may be given several times is written `=*`:

```python
signature = 'mail:send {--id=*}'
```

Each occurrence adds a value to the list:

```shell
venom mail:send --id=1 --id=2
```

```python
this.option('id')   # ['1', '2']
```

An array option that is never passed is an empty list.

<a name="input-descriptions"></a>
### Input Descriptions

Describe an argument or option by putting a colon and the text after its name, inside the braces. The descriptions appear on the command's help screen. Long signatures read better split over several lines, which Python's implicit string concatenation makes easy:

```python
class SendEmailsCommand(Command):
    signature = (
        'mail:send'
        ' {user : The ID of the user}'
        ' {--Q|queue= : Whether the job should be queued}'
        ' {--tag=* : Tags to attach to the message}'
    )
    description = 'Send a marketing email to a user'
```

```shell
venom mail:send --help

Description:
  Send a marketing email to a user

Usage:
  mail:send [options] <user>

Arguments:
  user  The ID of the user

Options:
  -Q, --queue=QUEUE  Whether the job should be queued
  --tag[=TAG]        Tags to attach to the message
```

> [!NOTE]
> The description starts at the first colon inside the braces, so a default value cannot contain a colon: in `{--connection=redis:cache}` everything after `redis` would become the description.

<a name="command-io"></a>
## Command I/O

<a name="retrieving-input"></a>
### Retrieving Input

While your command runs, read its arguments with `argument` and its options with `option`. A name the signature does not declare reads as `None`:

```python
@public
def handle(this):
    userId = this.argument('user')
    queueName = this.option('queue')
```

Call either method with no name to get every value as a dict:

```python
arguments = this.argument()   # {'user': '1'}
options = this.option()       # {'queue': 'default', 'tag': []}
```

Options keep the name written in the signature, hyphens included: `{--dry-run}` is read as `this.option('dry-run')`.

`hasOption` tells you whether an option was given a real value. It is `False` for an option that is missing, `None`, `False` or an empty list:

```python
if this.hasOption('force'):
    ...
```

Values arrive as strings, exactly as typed. Convert them where you need a number:

```python
days = int(this.option('days'))
```

<a name="prompting-for-input"></a>
### Prompting for Input

Besides arguments and options, a command can ask the user questions while it runs.

`ask` prints the question and returns the answer. The second argument is a default, shown in square brackets and returned when the user just presses Enter:

```python
@public
def handle(this):
    name = this.ask('What is your name?')
    language = this.ask('Which language do you prefer?', 'Python')
```

`confirm` asks a yes or no question. It returns `True` for `y` or `yes` and `False` for anything else. An empty answer returns the default, which is `False` unless you pass `True`:

```python
if this.confirm('Do you wish to continue?'):
    ...

if this.confirm('Send the emails now?', True):
    ...
```

`choice` offers a numbered list. The user answers with the number, and you get back the chosen string. The third argument is the index of the default choice, used for an empty or invalid answer:

```python
database = this.choice('Which database?', ['sqlite', 'mysql', 'pgsql'], 0)
```

```shell
Which database?
  [0] sqlite
  [1] mysql
  [2] pgsql
Choose [0]:
```

> [!NOTE]
> Laravel's `secret`, `anticipate` and the Laravel Prompts package have no Venom equivalent yet. `ask`, `confirm` and `choice` are the prompts available today.

<a name="writing-output"></a>
### Writing Output

Send output to the console with `line`, `info`, `comment`, `warn` and `error`. Each one uses a colour suited to its purpose: `info` is green, `comment` and `warn` are yellow, and `error` is white on red:

```python
@public
def handle(this):
    this.info('The command was successful!')
    this.comment('Three users were skipped.')
    this.warn('The mail driver is "log", so nothing left this machine.')
    this.error('Something went wrong!')
    this.line('Display this on the screen')
```

`error` writes to standard error; the other methods write to standard output. `newLine` prints blank lines:

```python
this.newLine()      # one blank line
this.newLine(3)     # three blank lines
```

Colours are only used when the output is a terminal. Set the `NO_COLOR` environment variable to turn them off everywhere, or `FORCE_COLOR` to keep them when the output is piped.

<a name="tables"></a>
### Tables

`table` prints rows under headers, with every column sized to its widest cell. Pass the headers and a list of rows; each row is a list of cells, and cells are turned into strings for you:

```python
from app.Models import User

@public
def handle(this):
    this.table(
        ['Name', 'Email'],
        [[user.name, user.email] for user in User.all()],
    )
```

```shell
+-------+-------------------+
| Name  | Email             |
+-------+-------------------+
| Ada   | ada@example.com   |
| Grace | grace@example.com |
+-------+-------------------+
```

<a name="failing-a-command"></a>
### Failing a Command

`fail` stops the command at once. The message is printed as an error, without a traceback, and the exit code is `1`:

```python
@public
def handle(this):
    user = User.find(this.argument('user'))
    if user is None:
        this.fail(f"No user has the ID {this.argument('user')}.")

    ...
```

Raising `CommandError` from `venom_console.command` does the same from deeper inside your code. Any other exception propagates with its traceback, as it would in a plain Python script.

<a name="registering-commands"></a>
## Registering Commands

<a name="commands-in-your-application"></a>
### Commands in Your Application

A project's own commands register themselves. Whenever `venom` runs inside a project, it collects:

- every closure command from `routes/console.py`
- every `Command` subclass with a `signature` defined in a module of `app/Console/Commands` (files whose name starts with `_` are skipped)

So creating a file with `make:command`, or writing one by hand, is all it takes. A class is picked up from the module that defines it, so a command imported into another command's module is not counted twice.

The console finds the project by walking up from the current directory to the first folder that has both `app/` and `routes/`. Set the `VENOM_BASE_PATH` environment variable to point it at a project from anywhere:

```shell
VENOM_BASE_PATH=/var/www/blog venom schedule:run
```

<a name="commands-in-packages"></a>
### Commands in Packages

An installed package adds commands through the `venom.commands` entry point group in its `pyproject.toml`. Each entry points at a `Command` subclass:

```toml
[project.entry-points."venom.commands"]
greet = "mypackage.commands:Greet"
"courier:send" = "mypackage.commands:CourierSendCommand"
```

The command's name comes from the class's `signature`; the entry point's own name only labels the entry. This is how every command you see in `venom list` arrives: Venom declares its own (`serve`, `make:model`, `queue:work`, ...), VenomORM declares `migrate` and `db:seed`, and venom-console declares `new`. A package whose command fails to import is skipped with a warning, so one broken package never takes the whole console down.

See the [package development documentation](/docs/{{version}}/packages#commands) for the full story, including command providers.

<a name="hidden-commands"></a>
### Hidden Commands

Set `hidden = True` on a command to keep it out of `venom list`. It still runs when called by name:

```python
class RepairIndexesCommand(Command):
    signature = 'internal:repair-indexes'
    description = 'Rebuild search indexes after a restore'
    hidden = True
```

<a name="programmatically-executing-commands"></a>
## Programmatically Executing Commands

<a name="calling-commands-from-other-commands"></a>
### Calling Commands From Other Commands

Inside a command, `call` runs another command by name. Pass the arguments and options as a list of strings, exactly as they would be typed. The called command writes to the same output as the caller, and `call` returns its exit code:

```python
@public
def handle(this):
    this.call('migrate', ['--force'])
    this.call('db:seed', ['--class=LookupSeeder'])
    return this.call('cache:clear')
```

<a name="calling-commands-from-your-code"></a>
### Calling Commands From Your Code

Outside a command, for example in a controller or a job, create the console application and call the command on it. The application discovers every command the same way the `venom` executable does, your project's included:

```python
from venom.console import Application

exitCode = Application().call('mail:send', ['1', '--queue=default'])
```

> [!NOTE]
> Import the console application from `venom.console`. The `Application` exported by `from venom import Application` is the web application from `bootstrap/app.py`, a different class.

To capture what the command prints instead of letting it reach the terminal, give `call` an `Output` of your own:

```python
import io

from venom.console import Application
from venom_console.output import Output

buffer = io.StringIO()
Application().call('schedule:list', [], Output(buffer, buffer, color=False))
report = buffer.getvalue()
```

Laravel's `Artisan::call` and `Artisan::queue` facade methods do not exist in Venom; the `Artisan` facade only registers closure commands.

<a name="testing-commands"></a>
## Testing Commands

Because a command writes through an `Output` object, testing one means running it with an output that writes into a string. Build an `Application`, add the command class, run it with `run`, and read what it printed. `run` takes the words of the command line, command name first, and returns the exit code:

```python
import io

from venom_console import Application
from venom_console.output import Output

from app.Console.Commands import PruneDraftsCommand


def test_prune_drafts_dry_run():
    stdout, stderr = io.StringIO(), io.StringIO()
    console = Application('Test', '1.0', Output(stdout, stderr, color=False))
    console.add(PruneDraftsCommand)

    code = console.run(['posts:prune-drafts', '--dry-run'])

    assert code == 0
    assert 'drafts would be deleted' in stdout.getvalue()
```

Errors go to the second stream. A missing argument, an unknown option or a call to `fail` gives exit code `1` and a message there:

```python
def test_a_missing_argument_is_reported():
    stdout, stderr = io.StringIO(), io.StringIO()
    console = Application('Test', '1.0', Output(stdout, stderr, color=False))
    console.add(SendEmailsCommand)

    assert console.run(['mail:send']) == 1
    assert 'missing: "user"' in stderr.getvalue()
```

An `Application` built like this still discovers installed commands the first time it looks one up, so `this.call('migrate')` from the command under test works as it does in the terminal.
