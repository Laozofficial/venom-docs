# Testing: Getting Started

- [Introduction](#introduction)
- [Environment](#environment)
    - [The Testing Environment Variables](#the-testing-environment-variables)
    - [Choosing Values Per Test Class](#choosing-values-per-test-class)
- [Creating Tests](#creating-tests)
    - [Naming Test Files and Methods](#naming-test-files-and-methods)
    - [Setting Up and Tearing Down](#setting-up-and-tearing-down)
    - [Unit Tests That Do Not Need the Application](#unit-tests-that-do-not-need-the-application)
- [Running Tests](#running-tests)
    - [Running a Single File, Class or Method](#running-a-single-file-class-or-method)
    - [Filtering Tests by Name](#filtering-tests-by-name)
    - [Stopping on the First Failure](#stopping-on-the-first-failure)
    - [Re-running Failed Tests](#re-running-failed-tests)
    - [The venom test Command](#the-venom-test-command)
- [Running Tests in Parallel](#running-tests-in-parallel)
    - [Parallel Testing and Databases](#parallel-testing-and-databases)
    - [Parallel Testing Hooks](#parallel-testing-hooks)
    - [Accessing the Parallel Testing Token](#accessing-the-parallel-testing-token)
- [The TestCase Class](#the-testcase-class)
    - [What setUp Does](#what-setup-does)
    - [Available Properties](#available-properties)
    - [unittest Assertions](#unittest-assertions)
- [The Database in Tests](#the-database-in-tests)
    - [Resetting the Database](#resetting-the-database)
    - [Running Seeders](#running-seeders)
    - [Database Assertions](#database-assertions)
- [Next Steps](#next-steps)

<a name="introduction"></a>
## Introduction

Venom is built with testing in mind. Every new application created with `venom new` comes with
[pytest](https://docs.pytest.org) listed as a development dependency, a `[tool.pytest.ini_options]`
section already configured in `pyproject.toml`, and a `tests` directory with two example tests.

```toml
[project.optional-dependencies]
dev = ["pytest>=8"]

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["*Test.py", "test_*.py"]
```

Out of the box, your application's `tests` directory contains two directories: `Feature` and
`Unit`. Unit tests are tests that focus on a very small, isolated portion of your code; most unit
tests focus on a single method or class. Feature tests may test a larger portion of your code,
including how several objects interact with each other or even a full HTTP request to a route.
Generally, most of your tests should be feature tests, since they give you the most confidence
that your system as a whole is working as intended.

```
tests/
    __init__.py
    Feature/
        __init__.py
        ExampleTest.py
    Unit/
        __init__.py
        ExampleTest.py
```

The `ExampleTest.py` file in `tests/Feature` makes a request to your home page and checks that it
answers with a `200` status:

```python
from venom.testing import TestCase


class ExampleTest(TestCase):
    def test_the_application_returns_a_successful_response(this):
        response = this.get('/')
        response.assertStatus(200)
```

Once your application is installed, run your tests from the project's root directory with the
`pytest` command:

```shell
pytest
```

> [!NOTE]
> Laravel's tests run on PHPUnit (or Pest) and extend `Tests\TestCase`. Venom's run on pytest and
> extend `venom.testing.TestCase`, which is a standard Python `unittest.TestCase`. Test methods
> take `this`, like every other method in a Venom application.

<a name="environment"></a>
## Environment

When running tests, Venom automatically sets the application environment to `testing`. This
is the equivalent of the `<env name="APP_ENV" value="testing"/>` line in Laravel's `phpunit.xml`.

Running in the `testing` environment changes a few things on purpose:

- CSRF protection in the `web` middleware group is skipped, so your tests can `post` to web forms
  without sending a token, as Laravel does under PHPUnit.
- When a test class uses [RefreshDatabase](/docs/{{version}}/database-testing#resetting-the-database-after-each-test),
  the database defaults to an in-memory SQLite database (`DB_CONNECTION=sqlite`,
  `DB_DATABASE=:memory:`), so your tests never touch `database/database.sqlite` or any other real
  database.

Your project's `.env` file is still read when the application boots, so every other value (such
as `APP_KEY` or `APP_NAME`) comes from it. A value that is already set in the environment always
wins over the `.env` file.

<a name="the-testing-environment-variables"></a>
### The Testing Environment Variables

Before every test, Venom sets these variables when they are not already set in the process
environment:

| Variable | Value | When |
| --- | --- | --- |
| `APP_ENV` | `testing` | Every test |
| `DB_CONNECTION` | `sqlite` | Test classes that use `RefreshDatabase` |
| `DB_DATABASE` | `:memory:` | Test classes that use `RefreshDatabase` |

Because values that are already set win, you may run the whole suite against another environment
by setting the variables yourself before calling `pytest`:

```shell
DB_CONNECTION=mysql DB_DATABASE=blog_testing pytest
```

> [!WARNING]
> `RefreshDatabase` drops every table before each test. It refuses to run when `APP_ENV` is
> `production` and raises a `RuntimeError` instead, but it will happily drop the tables of any
> other database you point it at. Never point your test suite at a database whose data you need.

<a name="choosing-values-per-test-class"></a>
### Choosing Values Per Test Class

A test class may give its own environment values through the `environment` attribute. It plays
the same role as the `<env>` lines of Laravel's `phpunit.xml`, but per class. As with the defaults
above, a value that is already set in the process environment wins.

```python
from venom.testing import TestCase


class MailPreviewTest(TestCase):
    environment = {
        'MAIL_MAILER': 'array',
        'QUEUE_CONNECTION': 'sync',
    }

    def test_the_preview_page_renders(this):
        this.get('/mail/preview').assertOk()
```

The values in `environment` are applied before the `RefreshDatabase` defaults, so a class may also
choose the database it refreshes:

```python
from venom.testing import RefreshDatabase, TestCase


class ReportTest(TestCase, RefreshDatabase):
    environment = {
        'DB_CONNECTION': 'sqlite',
        'DB_DATABASE': 'database/testing.sqlite',
    }
```

> [!NOTE]
> Venom sets these values with `os.environ.setdefault`, so they stay in the process environment
> for the rest of the run. If one test class sets `MAIL_MAILER`, later test classes see the same
> value unless they set their own.

<a name="creating-tests"></a>
## Creating Tests

A test is a Python file in `tests/Feature` or `tests/Unit` containing a class that extends
`venom.testing.TestCase`. Each method whose name starts with `test` is one test.

```python
from venom.testing import TestCase


class UserTest(TestCase):
    def test_the_registration_page_can_be_rendered(this):
        this.get('/register').assertOk().assertSee('Create an account')

    def test_guests_are_redirected_from_the_dashboard(this):
        this.get('/dashboard').assertRedirect('/login')
```

To create a test, use the `make:test` command. Tests go in `tests/Feature` by default; pass `--unit`
for `tests/Unit`. The `Test` suffix is added when the name lacks it:

```shell
venom make:test UserTest

venom make:test Money --unit
```

The second command writes `tests/Unit/MoneyTest.py` with a `MoneyTest` class. `make:test` refuses to
overwrite a file that already exists; pass `--force` to replace it.

<a name="naming-test-files-and-methods"></a>
### Naming Test Files and Methods

pytest only collects files whose names match the `python_files` setting in `pyproject.toml`. A new
application collects both Laravel-style names and pytest's own convention:

- `tests/Feature/UserTest.py` (any name ending in `Test.py`)
- `tests/Unit/test_money.py` (any name starting with `test_`)

Inside those files, pytest runs every method whose name starts with `test` on every class that
extends `TestCase`. Laravel's `/** @test */` annotation and `#[Test]` attribute have no Python
equivalent, so the `test` prefix is required. Method names are written in `snake_case` so that
they read as sentences in the test report:

```python
class PostTest(TestCase):
    def test_a_draft_is_hidden_from_guests(this):
        ...

    def test_an_author_can_publish_a_draft(this):
        ...
```

Every directory under `tests` should contain an `__init__.py` file, as the generated `Feature` and
`Unit` directories do, so that two files with the same name (for example `tests/Feature/ExampleTest.py`
and `tests/Unit/ExampleTest.py`) do not clash.

<a name="setting-up-and-tearing-down"></a>
### Setting Up and Tearing Down

If you define your own `setUp` method on a test class, be sure to call `super().setUp()` first. It
is the call that boots a fresh application for the test (Laravel's `parent::setUp()`). Likewise,
call `super().tearDown()` at the end of your own `tearDown` method.

```python
from venom import Storage
from venom.testing import RefreshDatabase, TestCase
from app.Models import User


class AvatarTest(TestCase, RefreshDatabase):
    def setUp(this):
        super().setUp()

        this.user = User.factory().create()
        this.disk = Storage.fake('avatars')

    def tearDown(this):
        Storage.restore()

        super().tearDown()

    def test_an_avatar_can_be_uploaded(this):
        ...
```

Because `setUp` builds a brand-new application, anything that the application configures when it
boots (the database connection, fakes, the mail and queue managers) starts from scratch for every
test.

<a name="unit-tests-that-do-not-need-the-application"></a>
### Unit Tests That Do Not Need the Application

The generated `tests/Unit/ExampleTest.py` extends `venom.testing.TestCase` too, so it boots the
application like a feature test:

```python
from venom.testing import TestCase


class ExampleTest(TestCase):
    def test_that_true_is_true(this):
        this.assertTrue(True)
```

That is what you want when the class under test reads configuration or uses a facade. When a test
truly needs nothing from the framework, you may skip the boot entirely. pytest runs plain
functions and plain `unittest.TestCase` classes too:

```python
from app.Support.Money import Money


def test_money_adds_up():
    assert Money(150).add(Money(50)).amount == 200
```

<a name="running-tests"></a>
## Running Tests

As mentioned previously, once you've written tests, you may run them with `pytest` from your
project's root directory:

```shell
pytest
```

pytest prints a dot for every passing test and a full report, with the failing assertion and its
message, for every failing one. To see the name of each test as it runs, pass `-v`:

```shell
pytest -v
```

> [!WARNING]
> Run `pytest` from the project's root directory. `TestCase` finds the application from the
> current working directory (or the `VENOM_BASE_PATH` environment variable when it is set).

<a name="running-a-single-file-class-or-method"></a>
### Running a Single File, Class or Method

Any arguments you pass to `pytest` narrow down what runs. You may give a directory, a file, a class
within a file, or a single method:

```shell
pytest tests/Feature

pytest tests/Feature/PostTest.py

pytest tests/Feature/PostTest.py::PostApiTest

pytest tests/Feature/PostTest.py::PostApiTest::test_validation_errors_are_json
```

<a name="filtering-tests-by-name"></a>
### Filtering Tests by Name

pytest's `-k` option plays the role of PHPUnit's `--filter`. It runs only the tests whose names
match the expression you give, and expressions may use `and`, `or` and `not`:

```shell
pytest -k validation

pytest -k "post and not api"
```

<a name="stopping-on-the-first-failure"></a>
### Stopping on the First Failure

To stop the run as soon as one test fails (PHPUnit's `--stop-on-failure`), pass `-x`:

```shell
pytest -x
```

<a name="re-running-failed-tests"></a>
### Re-running Failed Tests

pytest remembers which tests failed on the last run. Pass `--lf` (last failed) to run only those,
or `--ff` (failed first) to run them first and then the rest:

```shell
pytest --lf

pytest --ff
```

<a name="the-venom-test-command"></a>
### The venom test Command

You may also run your tests with the `venom test` command, Laravel's `php artisan test`. It runs
pytest for you from the project's root directory, wherever inside the project you call it from:

```shell
venom test
```

Name the files, folders or tests to run as you would for pytest. `--filter` runs only the tests
whose names match (pytest's `-k`), and `--stop-on-failure` stops at the first failing test
(pytest's `-x`):

```shell
venom test tests/Feature/PostTest.py

venom test --filter=validation --stop-on-failure
```

Everything after `--` is handed to pytest as written, so every pytest option is available:

```shell
venom test -- -v --lf
```

The command exits with pytest's exit code: `0` when every test passed.

<a name="running-tests-in-parallel"></a>
## Running Tests in Parallel

By default your tests run one after another in a single process. To spread them over several
processes at once, pass `--parallel` to `venom test`:

```shell
venom test --parallel
```

The processes are [pytest-xdist](https://pytest-xdist.readthedocs.io) workers, so install that
package first. The framework's `parallel` extra brings it:

```shell
pip install pytest-xdist

pip install "venom-framework[parallel]"
```

Without it, `venom test --parallel` stops with a message naming these commands.

Venom starts one process per CPU core. Use `--processes` to choose the number yourself:

```shell
venom test --parallel --processes=4
```

Other options still apply, and pytest's own go after `--` as before:

```shell
venom test --parallel --filter=validation -- -q
```

> [!WARNING]
> Tests run in parallel must not depend on one another, or on the order they run in. Each process
> runs its own share of the tests and boots the application for itself.

<a name="parallel-testing-and-databases"></a>
### Parallel Testing and Databases

Two processes writing to the same tables at the same time would break each other's tests, so in a
parallel run every process gets a test database of its own. `TestCase` adds `_test_` and the
process's token to the name of the default connection's database: with `DB_DATABASE=blog`, the
first process uses `blog_test_1`, the second `blog_test_2`, and so on. A SQLite file is renamed
the same way, `database/database.sqlite_test_1`.

In-memory SQLite, which [RefreshDatabase](#resetting-the-database) uses unless you name another
database, is already private to its process and is left alone.

A test database that does not exist yet is created the first time a process needs it, then
migrated, so tests using `DatabaseTransactions` find their tables. On MySQL, MariaDB and
PostgreSQL it is created through the database you configured, which must exist, by a user that is
allowed to create databases. The test databases stay in place between runs, so later runs start
faster. To drop and create them again, for example after changing a migration, pass
`--recreate-databases`:

```shell
venom test --parallel --recreate-databases
```

> [!NOTE]
> Laravel does the same with `php artisan test --parallel --recreate-databases`. Two things
> differ. Only the default connection gets a database per process. And on SQL Server the name is
> changed but the database is not created for you: create `blog_test_1`, `blog_test_2` and so on
> yourself, one for each process.

<a name="parallel-testing-hooks"></a>
### Parallel Testing Hooks

Sometimes a process, or each test in it, needs something else prepared so that it does not share
it with the other processes: a storage folder, a cache prefix, a search index. The
`ParallelTesting` class lets you run code when a process or a test case is set up or torn down.
Register the hooks in the `boot` method of a service provider:

```python
from venom import Artisan, ServiceProvider, public
from venom.testing import ParallelTesting


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        ParallelTesting.setUpProcess(lambda token: ...)

        ParallelTesting.setUpTestCase(lambda token, testCase: ...)

        # Runs when a test database was just created
        ParallelTesting.setUpTestDatabase(lambda database, token: Artisan.call('db:seed'))

        ParallelTesting.tearDownTestCase(lambda token, testCase: ...)

        ParallelTesting.tearDownProcess(lambda token: ...)
```

| Hook | When it runs | It receives |
| --- | --- | --- |
| `setUpProcess` | Once in each process, before its first test | the token |
| `setUpTestCase` | Before every test | the token and the test case |
| `setUpTestDatabase` | After the process's test database was created and migrated | the database name and the token |
| `tearDownTestCase` | After every test | the token and the test case |
| `tearDownProcess` | Once in each process, when it exits | the token |

The hooks only run in a parallel run. Under plain `pytest` or `venom test` none of them is called.

> [!NOTE]
> Every test boots the application again, and with it your providers. A hook registered again
> from the same line of code replaces the earlier one, so it still runs once.

<a name="accessing-the-parallel-testing-token"></a>
### Accessing the Parallel Testing Token

Each process has a token: `'1'` for the first, `'2'` for the second, and so on. It is how the
test databases get their names, and you may use it to keep any other resource apart:

```python
from venom.testing import ParallelTesting

token = ParallelTesting.token()
```

Outside a parallel run, `token` returns `None`. `ParallelTesting.inParallel()` tells you which of
the two you are in.

<a name="the-testcase-class"></a>
## The TestCase Class

`venom.testing.TestCase` is the base class for your tests. It is a `unittest.TestCase` that boots
your application before each test and gives you Laravel's HTTP testing helpers. The
[HTTP Tests](/docs/{{version}}/http-tests) page documents every request method and assertion.

```python
from venom.testing import TestCase


class StatusTest(TestCase):
    def test_the_status_endpoint_reports_ok(this):
        this.getJson('/status') \
            .assertOk() \
            .assertJson({'ok': True}) \
            .assertJsonPath('framework', 'Venom')
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

<a name="what-setup-does"></a>
### What setUp Does

Before each test, `TestCase.setUp` does the following, in order:

1. Sets the [testing environment variables](#the-testing-environment-variables), along with any
   values in the class's `environment` attribute.
2. Builds a brand-new application from your `bootstrap/app.py`, as Laravel's `createApplication()`
   does, so each test starts with fresh configuration and a fresh database connection.
3. Boots the application, which loads your configuration, providers and routes.
4. Creates the test client that the request methods (`get`, `post`, `getJson` and the rest) use.
5. If the class uses `RefreshDatabase` (or `DatabaseMigrations`), drops every table, runs every
   migration, and runs your `DatabaseSeeder` when the class sets `shouldSeed = True`. If it uses
   `DatabaseTransactions`, begins the transaction the test runs in.

Because the application boots in `setUp`, anything you configure inside a test method (a call to
`Mail.fake()` for example) stays in place for every request that test makes.

<a name="available-properties"></a>
### Available Properties

Inside a test, a few properties are available on `this`:

| Property | What it holds |
| --- | --- |
| `this.app` | The booted Venom `Application` for this test. |
| `this.client` | The underlying Starlette `TestClient` the request methods use. |
| `this.baseUrl` | `http://testserver`, the class attribute that names the test host. |

```python
def test_the_application_uses_the_testing_environment(this):
    from venom import config

    this.assertEqual(config('app.env'), 'testing')
```

<a name="unittest-assertions"></a>
### unittest Assertions

Since `TestCase` extends Python's `unittest.TestCase`, every one of its assertion methods is
available on `this`, next to the HTTP assertions Venom adds. They are already camelCase, so they
sit naturally beside the rest of a Venom test:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostTest(TestCase, RefreshDatabase):
    def test_drafts_are_left_out_of_the_api(this):
        Post.factory().create({'title': 'Live'})
        Post.factory().draft().create({'title': 'Hidden'})

        response = this.getJson('/api/posts').assertOk()
        titles = [post['title'] for post in response.json('data')]

        this.assertEqual(titles, ['Live'])
        this.assertNotIn('Hidden', titles)
        this.assertEqual(len(titles), 1)
```

Some of the methods you will use most often:

| Method | Passes when |
| --- | --- |
| `this.assertEqual(a, b)` | `a == b` |
| `this.assertNotEqual(a, b)` | `a != b` |
| `this.assertTrue(x)` / `this.assertFalse(x)` | `x` is truthy / falsy |
| `this.assertIsNone(x)` / `this.assertIsNotNone(x)` | `x is None` / `x is not None` |
| `this.assertIn(a, b)` / `this.assertNotIn(a, b)` | `a in b` / `a not in b` |
| `this.assertIsInstance(x, Class)` | `x` is an instance of `Class` |
| `this.assertGreater(a, b)` | `a > b` |
| `this.assertRaises(Error)` | the block inside the `with` raises `Error` |

```python
def test_a_negative_amount_is_rejected(this):
    with this.assertRaises(ValueError):
        Money(-1)
```

A plain Python `assert` statement works too, and pytest shows the values on both sides when it
fails.

<a name="the-database-in-tests"></a>
## The Database in Tests

<a name="resetting-the-database"></a>
### Resetting the Database

Three mixins from `venom.testing` decide what happens to the database around each test. List one
after `TestCase` among the test class's bases:

| Mixin | What it does |
| --- | --- |
| `RefreshDatabase` | Drops every table and runs every migration before each test. Unless the environment names another database, the tests use in-memory SQLite. |
| `DatabaseMigrations` | Laravel's other name for the same thing: migrates a fresh database before each test. |
| `DatabaseTransactions` | Runs each test inside a database transaction that is rolled back when the test ends, on a database you migrated yourself. |

```python
from venom.testing import DatabaseTransactions, TestCase


class OrderTest(TestCase, DatabaseTransactions):
    def test_an_order_can_be_placed(this):
        ...
```

`DatabaseTransactions` opens its transaction on the default connection. Set
`connectionsToTransact` on the class to name others (`None` stands for the default):

```python
class ReportTest(TestCase, DatabaseTransactions):
    connectionsToTransact = [None, 'reporting']
```

> [!WARNING]
> Requests made in the test only see the transaction when the database package hands the same
> connection to every thread. In-memory SQLite does not, so use `RefreshDatabase` with it.

The [Database Testing](/docs/{{version}}/database-testing) page covers factories and the
`shouldSeed = True` attribute in more detail.

<a name="running-seeders"></a>
### Running Seeders

To fill the database from a [seeder](/docs/{{version}}/seeding) in the middle of a test, call
`this.seed`. With no argument it runs `DatabaseSeeder`; otherwise pass a seeder's name (looked up
in `database/seeders/<Name>.py`), a dotted path, the class itself, or a list of them:

```python
def test_orders_can_be_created(this):
    # Run the DatabaseSeeder...
    this.seed()

    # Run a specific seeder...
    this.seed('OrderStatusSeeder')
    this.seed(OrderStatusSeeder)

    # Run several seeders...
    this.seed([OrderStatusSeeder, TransactionStatusSeeder])
```

`seed` returns the test case, so it can be chained with the assertions below.

<a name="database-assertions"></a>
### Database Assertions

`TestCase` has Laravel's database assertions. Each one takes a table name, or a model class whose
table it reads, and returns the test case so they chain:

```python
def test_a_post_can_be_published(this):
    this.assertDatabaseEmpty('posts')

    this.seed('PostSeeder')

    this.assertDatabaseHas('posts', {'title': 'seeded'})         .assertDatabaseCount('posts', 1)         .assertDatabaseMissing('posts', {'title': 'draft'})
```

| Assertion | Passes when |
| --- | --- |
| `assertDatabaseHas(table, data)` | a row matches every column and value in `data` |
| `assertDatabaseMissing(table, data)` | no row matches `data` |
| `assertDatabaseCount(table, count)` | the table holds exactly `count` rows |
| `assertDatabaseEmpty(table)` | the table holds no rows |
| `assertModelExists(model)` | the model's row is in the database, found by its primary key |
| `assertModelMissing(model)` | the model's row is not in the database |
| `assertSoftDeleted(table, data)` | a matching row exists and its `deleted_at` is set |
| `assertNotSoftDeleted(table, data)` | a matching row exists with `deleted_at` empty |

A value of `None` in `data` matches a `NULL` column. Every assertion except the model ones takes a
`connection` argument to check a connection other than the default.

`assertSoftDeleted` and `assertNotSoftDeleted` may also be given a model instance on its own, and
take a `deletedAtColumn` argument when the column has another name:

```python
user.delete()

this.assertSoftDeleted(user)
this.assertModelExists(post)
this.assertNotSoftDeleted('posts', {'id': post.id})
```

<a name="next-steps"></a>
## Next Steps

Now that you know how to create and run tests, read on:

- [HTTP Tests](/docs/{{version}}/http-tests): making requests and asserting on the responses.
- [Database Testing](/docs/{{version}}/database-testing): a fresh database for every test,
  factories and seeders.
- [Console Tests](/docs/{{version}}/console-tests): running your commands and checking their
  output.
- [Mocking](/docs/{{version}}/mocking): faking mail, queues, events, notifications, storage and
  logs.
