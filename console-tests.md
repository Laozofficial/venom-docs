# Console Tests

- [Introduction](#introduction)
- [Success / Failure Expectations](#success-failure-expectations)
- [Input / Output Expectations](#input-output-expectations)
    - [Confirmation Expectations](#confirmation-expectations)
    - [Reading the Output](#reading-the-output)
- [Running a Command in a Test](#running-a-command-in-a-test)
    - [Capturing Output](#capturing-output)
    - [Exit Codes](#exit-codes)
    - [Passing Arguments and Options](#passing-arguments-and-options)
- [Testing Closure Commands](#testing-closure-commands)
- [Testing a Command Class Directly](#testing-a-command-class-directly)
- [Testing Failures](#testing-failures)
- [Commands and the Database](#commands-and-the-database)

<a name="introduction"></a>
## Introduction

In addition to simplifying HTTP testing, Venom lets you test your application's
[custom console commands](/docs/{{version}}/console): run a command by name, read what it printed,
and check the exit code it returned.

<a name="success-failure-expectations"></a>
## Success / Failure Expectations

To start, let's explore how to make assertions regarding a command's exit code. To accomplish
this, use the `artisan` method of your test case to run the command, then `assertExitCode` to
assert that the command finished with a given exit code:

```python
from venom.testing import TestCase


class InspireCommandTest(TestCase):
    def test_console_command(this):
        this.artisan('inspire').assertExitCode(0)
```

The second argument of `artisan` takes the command's arguments and options, written the same way
as for [`Artisan.call`](/docs/{{version}}/console#calling-commands-from-your-code): a dict, where
keys starting with `-` are options, or a list of strings as typed. The whole command line may also
be given as one string:

```python
this.artisan('mail:send', {'user': 1, '--queue': 'default'}).assertExitCode(0)
this.artisan('mail:send 1 --queue=default').assertExitCode(0)
```

`assertSuccessful` (or `assertOk`) asserts an exit code of `0`, and `assertFailed` asserts any
other code. An unknown command counts as a failure, as it does in the terminal:

```python
this.artisan('inspire').assertSuccessful()

this.artisan('no-such-command').assertFailed()
```

<a name="input-output-expectations"></a>
## Input / Output Expectations

Venom lets you answer a command's questions from the test, with `expectsQuestion`, and check
what it prints, with `expectsOutput`. Given this command:

```python
# routes/console.py
from venom import Artisan


@Artisan.command('question')
def question(command):
    name = command.ask('What is your name?')
    language = command.choice('Which language do you prefer?', ['Python', 'Ruby', 'PHP'])
    command.line(f'Your name is {name} and you prefer {language}.')
```

You may test it like this:

```python
def test_console_command(this):
    this.artisan('question')         .expectsQuestion('What is your name?', 'Taylor Otwell')         .expectsChoice('Which language do you prefer?', 'Python', ['Python', 'Ruby', 'PHP'])         .expectsOutput('Your name is Taylor Otwell and you prefer Python.')         .doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')         .assertExitCode(0)
```

A question is matched by its exact text, and its answer is returned to the command as if the
user had typed it. The test fails when the command asks a question you did not expect, or when a
question you expected is never asked. `expectsQuestion` answers every kind of prompt: `ask`,
`secret`, `anticipate`, `confirm` and `choice`. `expectsChoice` is the same, for readability; its
list of choices is accepted but not checked. For a `choice` with `multiple=True`, answer with a
list.

`expectsOutput` and `doesntExpectOutput` compare whole lines of output. To check for a piece of
a line, use `expectsOutputToContain`:

```python
this.artisan('question')     .expectsQuestion('What is your name?', 'Taylor Otwell')     .expectsQuestion('Which language do you prefer?', 'Python')     .expectsOutputToContain('Taylor Otwell')     .assertExitCode(0)
```

The command runs when you call the first assertion (`assertExitCode`, `assertSuccessful`,
`assertOk` or `assertFailed`). A chain without one still runs, and its expectations are still
checked, when the test ends.

<a name="confirmation-expectations"></a>
### Confirmation Expectations

When the command asks a yes or no question with `confirm`, use `expectsConfirmation`. The answer
is `'yes'` or `'no'` (or `True` or `False`), and it defaults to `'no'`:

```python
this.artisan('module:import')     .expectsConfirmation('Do you really wish to run this command?', 'no')     .assertExitCode(1)
```

<a name="reading-the-output"></a>
### Reading the Output

`output` runs the command, checks its expectations and returns everything it printed, the
questions it asked included, for assertions of your own:

```python
output = this.artisan('greet')     .expectsQuestion('What is your name?', 'Bo')     .expectsQuestion('Shout?', False)     .output()

this.assertIn('Hello Bo', output)
```

> [!NOTE]
> The rest of this page shows the lower-level way to test commands: running them on the console
> application yourself and reading its output streams. It is useful when you want the error stream
> on its own, or a command class run without the application.

<a name="running-a-command-in-a-test"></a>
## Running a Command in a Test

`venom.console.Application` is the console application the `venom` executable runs. Created
inside a test, it discovers the same commands: the framework's, those of installed packages, the
closure commands in `routes/console.py`, and the classes in `app/Console/Commands`.

Give it an `Output` that writes to `io.StringIO` buffers instead of the terminal, and you can read
everything the command printed. A small helper keeps your tests short:

```python
import io

from venom.console import Application
from venom_console.output import Output
from venom.testing import TestCase


def console():
    """A console application whose output goes to strings instead of the terminal."""
    stream, errors = io.StringIO(), io.StringIO()
    application = Application('Venom', output=Output(stream, errors, color=False))
    return application, stream, errors


class InspireCommandTest(TestCase):
    def test_inspire_prints_a_quote(this):
        application, stream, errors = console()

        exitCode = application.run(['inspire'])

        this.assertEqual(exitCode, 0)
        this.assertEqual(stream.getvalue(), 'Simplicity is the ultimate sophistication.\n')
```

Pass `color=False` so the output holds plain text, without terminal colour codes.

<a name="capturing-output"></a>
### Capturing Output

`Output` takes two streams. The first receives `line`, `info`, `comment`, `warn` and `table`; the
second receives `error`. Keeping them apart lets you assert on each:

```python
def test_the_command_reports_on_the_right_stream(this):
    application, stream, errors = console()

    application.run(['posts:count'])

    this.assertIn('posts', stream.getvalue())
    this.assertEqual(errors.getvalue(), '')
```

With the console application, Laravel's `expectsOutput` and `doesntExpectOutput` become
`assertIn` and `assertNotIn` on the captured text:

```python
output = stream.getvalue()

this.assertIn('Deleted', output)
this.assertNotIn('Traceback', output)
```

<a name="exit-codes"></a>
### Exit Codes

Both `run` and `call` return the command's exit code. A `handle` method that returns nothing exits
with `0`; one that returns a number exits with that number. With the console application,
`assertExitCode(0)`, `assertSuccessful()` and `assertFailed()` become a comparison:

```python
this.assertEqual(application.run(['inspire']), 0)  # assertSuccessful

this.assertNotEqual(application.run(['posts:prune-drafts', '--dayz=3']), 0)  # assertFailed
```

<a name="passing-arguments-and-options"></a>
### Passing Arguments and Options

The `run` method takes the whole command line as a list, the command's name first, just as you
would type it after `venom`:

```python
application.run(['posts:prune-drafts', '--days=30', '--dry-run'])
```

The `call` method takes the name and the rest separately:

```python
application.call('posts:prune-drafts', ['--days=30', '--dry-run'])
```

Arguments and options are written exactly as on the command line: arguments by position, options
with `--name=value` or `--name value`, flags as `--name`, and shortcuts as `-t 2`.

<a name="testing-closure-commands"></a>
## Testing Closure Commands

Closure commands defined in `routes/console.py` are discovered like any other. Given this command:

```python
# routes/console.py
from venom import Artisan
from app.Models import Post


@Artisan.command('posts:count {--drafts : Count only the drafts}')
def countPosts(command):
    query = Post.where('published', False) if command.option('drafts') else Post.query()
    command.info(f'{query.count()} posts')
```

You may test it with the database and factories:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class CountPostsCommandTest(TestCase, RefreshDatabase):
    def test_it_counts_every_post(this):
        Post.factory().count(3).create()
        application, stream, errors = console()

        this.assertEqual(application.call('posts:count'), 0)
        this.assertEqual(stream.getvalue(), '3 posts\n')

    def test_it_can_count_only_the_drafts(this):
        Post.factory().count(3).create()
        Post.factory().draft().create()
        application, stream, errors = console()

        this.assertEqual(application.call('posts:count', ['--drafts']), 0)
        this.assertEqual(stream.getvalue(), '1 posts\n')
```

<a name="testing-a-command-class-directly"></a>
## Testing a Command Class Directly

A command class can also be created and run on its own, without the console application. Give it
`None` for the application and your `Output`, then call `run` with the arguments:

```python
# app/Console/Commands/PruneDraftsCommand.py
from venom import Carbon, Command
from app.Models import Post


class PruneDraftsCommand(Command):
    signature = 'posts:prune-drafts {--days=30 : Delete drafts older than this many days} {--dry-run : Only count them}'
    description = 'Delete draft posts nobody has touched for a while'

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

```python
import io

from venom_console.output import Output
from venom.testing import RefreshDatabase, TestCase
from app.Console.Commands.PruneDraftsCommand import PruneDraftsCommand


class PruneDraftsCommandTest(TestCase, RefreshDatabase):
    def test_a_dry_run_only_counts(this):
        stream = io.StringIO()
        command = PruneDraftsCommand(None, Output(stream, io.StringIO(), color=False))

        this.assertEqual(command.run(['--dry-run']), 0)
        this.assertEqual(stream.getvalue(), '0 drafts would be deleted.\n')
```

A command created this way has no application, so it cannot `call` other commands. Use the
console application for a command that does.

<a name="testing-failures"></a>
## Testing Failures

When the console application cannot run a command, `run` prints a friendly message to the error
stream and returns `1`. That covers an unknown command, a missing argument, an unknown option,
and a command that calls `this.fail(message)`:

```python
def test_an_unknown_option_is_explained(this):
    application, stream, errors = console()

    exitCode = application.run(['posts:prune-drafts', '--dayz=3'])

    this.assertEqual(exitCode, 1)
    this.assertIn('The "--dayz" option does not exist. Did you mean "--days"?', errors.getvalue())
```

The `call` method does not catch these errors. It raises `CommandError`, which you may expect with
`assertRaises`:

```python
from venom_console.command import CommandError


def test_calling_an_unknown_command_raises(this):
    application, stream, errors = console()

    with this.assertRaises(CommandError):
        application.call('posts:nope')
```

<a name="commands-and-the-database"></a>
## Commands and the Database

A command run inside a test uses the application the test booted, with the test's configuration
and database connection. In a class that uses
[RefreshDatabase](/docs/{{version}}/database-testing#resetting-the-database-after-each-test), that
is the fresh in-memory database, so the rows your factories create are the rows the command sees,
and anything the command writes can be checked afterwards:

```python
from venom import Carbon
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PruneTest(TestCase, RefreshDatabase):
    def test_old_drafts_are_deleted(this):
        Post.factory().draft().create({'updated_at': Carbon.now().subDays(60)})
        Post.factory().create()
        application, stream, errors = console()

        this.assertEqual(application.call('posts:prune-drafts', ['--days=30']), 0)

        this.assertIn('Deleted 1 drafts.', stream.getvalue())
        this.assertEqual(Post.where('published', False).count(), 0)
```
