# Queues

- [Introduction](#introduction)
    - [Connections vs. Queues](#connections-vs-queues)
    - [Driver Notes and Prerequisites](#driver-prerequisites)
- [Creating Jobs](#creating-jobs)
    - [Generating Job Classes](#generating-job-classes)
    - [Class Structure](#class-structure)
    - [Unique Jobs](#unique-jobs)
    - [Encrypted Jobs](#encrypted-jobs)
- [Job Middleware](#job-middleware)
    - [Rate Limiting](#rate-limiting)
    - [Preventing Job Overlaps](#preventing-job-overlaps)
    - [Throttling Exceptions](#throttling-exceptions)
    - [Skipping Jobs](#skipping-jobs)
- [Dispatching Jobs](#dispatching-jobs)
    - [Delayed Dispatching](#delayed-dispatching)
    - [Synchronous Dispatching](#synchronous-dispatching)
    - [Dispatching After the Response](#dispatching-after-the-response)
    - [Job Chaining](#job-chaining)
    - [Customizing the Queue and Connection](#customizing-the-queue-and-connection)
    - [Max Job Attempts and Timeout](#max-job-attempts-and-timeout)
    - [Error Handling](#error-handling)
- [Job Batching](#job-batching)
    - [Defining Batchable Jobs](#defining-batchable-jobs)
    - [Dispatching Batches](#dispatching-batches)
    - [Chains and Batches](#chains-and-batches)
    - [Adding Jobs to Batches](#adding-jobs-to-batches)
    - [Inspecting Batches](#inspecting-batches)
    - [Cancelling Batches](#cancelling-batches)
    - [Batch Failures](#batch-failures)
    - [Pruning Batches](#pruning-batches)
- [Queueing Closures](#queueing-closures)
- [Running the Queue Worker](#running-the-queue-worker)
    - [The `queue:work` Command](#the-queue-work-command)
    - [Queue Priorities](#queue-priorities)
    - [Queue Workers and Deployment](#queue-workers-and-deployment)
    - [Job Expiration](#job-expiration)
    - [Workers and Maintenance Mode](#workers-and-maintenance-mode)
- [Supervisor Configuration](#supervisor-configuration)
- [Dealing With Failed Jobs](#dealing-with-failed-jobs)
    - [Cleaning Up After Failed Jobs](#cleaning-up-after-failed-jobs)
    - [Retrying Failed Jobs](#retrying-failed-jobs)
    - [Storing Failed Jobs](#storing-failed-jobs)
    - [Pruning Failed Jobs](#pruning-failed-jobs)
- [Clearing Jobs From Queues](#clearing-jobs-from-queues)
- [Monitoring Your Queues](#monitoring-your-queues)
- [Job Events](#job-events)
- [Testing](#testing)
    - [Faking a Subset of Jobs](#faking-a-subset-of-jobs)
    - [Testing Job Chains](#testing-job-chains)
    - [Testing Job Batches](#testing-job-batches)
    - [Faking the Queue](#faking-the-queue)
- [Custom Queue Drivers](#custom-queue-drivers)
- [Async](#async)

<a name="introduction"></a>
## Introduction

While building your web application, some tasks take too long to run during a web request: parsing an uploaded CSV, resizing images, calling a slow API. Venom lets you move them into queued jobs that run in the background, so your application answers quickly.

Venom's queues share one API across several backends: a database table, Redis, Amazon SQS, or no queue at all. The configuration lives in `config/queue.py`:

```python
from venom import env

config = {
    # sync runs jobs right away; database and redis need `venom queue:work` running.
    'default': env('QUEUE_CONNECTION', 'sync'),
    'connections': {
        'sync': {'driver': 'sync'},
        'database': {'driver': 'database', 'connection': env('DB_QUEUE_CONNECTION'), 'table': 'jobs',
                     'queue': 'default', 'retry_after': 90, 'after_commit': False},
        'redis': {'driver': 'redis', 'connection': 'default', 'queue': 'default', 'retry_after': 90,
                  'block_for': None, 'after_commit': False},
        'sqs': {'driver': 'sqs', 'key': env('AWS_ACCESS_KEY_ID'), 'secret': env('AWS_SECRET_ACCESS_KEY'),
                'prefix': env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
                'queue': env('SQS_QUEUE', 'default'), 'suffix': env('SQS_SUFFIX'),
                'region': env('AWS_DEFAULT_REGION', 'us-east-1')},
        'null': {'driver': 'null'},
    },
    # Where jobs that ran out of tries are kept. `venom queue:failed` lists them.
    'failed': {'driver': 'database', 'database': env('DB_CONNECTION'), 'table': 'failed_jobs'},
}
```

The `sync` driver, the default, runs each job immediately in the process that dispatched it. It is handy during development and in tests. The `null` driver throws jobs away.

<a name="connections-vs-queues"></a>
### Connections vs. Queues

Before getting started, it helps to know the difference between connections and queues. Each entry in `connections` is a connection to a backend, such as Redis. A connection can hold many queues, which you can think of as separate stacks of jobs.

Each connection has a `queue` option, the queue a job goes to when you don't name one. Jobs can be sent to another queue on the same connection:

```python
from app.Jobs import ProcessPodcast

# This job is sent to the default connection's default queue...
ProcessPodcast.dispatch(podcast)

# This job is sent to the default connection's "emails" queue...
ProcessPodcast.dispatch(podcast).onQueue('emails')
```

```python async
from app.Jobs import ProcessPodcast

# This job is sent to the default connection's default queue...
await ProcessPodcast.dispatch(podcast)

# This job is sent to the default connection's "emails" queue...
await ProcessPodcast.dispatch(podcast).onQueue('emails')
```

Applications use several queues to prioritise work. A worker can be told to drain the `high` queue before it touches `default`:

```shell
venom queue:work --queue=high,default
```

<a name="driver-prerequisites"></a>
### Driver Notes and Prerequisites

<a name="database"></a>
### Database

The `database` driver needs a table for the jobs. Create its migration with `queue:table` and migrate:

```shell
venom queue:table

venom migrate
```

`connection` names the database connection to use, `table` the table, and `retry_after` the number of seconds after which a job a worker took, but never finished, is handed out again.

<a name="redis"></a>
### Redis

The `redis` driver talks to a Redis server through Venom's built-in client, so no extra package is needed. Its `connection` option names a Redis connection from the `redis` section of `config/database.py`, or the server described by the `REDIS_HOST`, `REDIS_PORT` and `REDIS_PASSWORD` environment variables.

`block_for` sets how many seconds a worker waits on Redis for a job to arrive before it loops again. `None` means it checks and returns at once.

<a name="amazon-sqs"></a>
### Amazon SQS

The `sqs` driver talks to Amazon SQS through `boto3`. Install it with the `sqs` extra:

```shell
pip install "venom-framework[sqs]"
```

`prefix` is your account's SQS address, `queue` the default queue's name and `suffix` an optional ending added to every queue name, such as `-production`, so `prefix/queue` plus the suffix is the queue's URL. A queue name that is already a full `https://` URL is used as it is. `key`, `secret` and `region` are your AWS credentials; leave `key` and `secret` empty to let `boto3` find credentials itself, from an IAM role for example. A `token` option passes a session token, and `endpoint` points the driver at an SQS compatible service, such as a local emulator.

`boto3` is imported the first time the connection is used, so an application that never touches SQS does not need it.

> [!NOTE]
> SQS allows a delay of at most 15 minutes, so a job delayed longer is delivered after 15 minutes. A job's attempts come from SQS's own receive count.

<a name="creating-jobs"></a>
## Creating Jobs

<a name="generating-job-classes"></a>
### Generating Job Classes

Queued jobs live in `app/Jobs`. Create one with `make:job`:

```shell
venom make:job ProcessPodcast
```

The class extends `Job`, which is already queueable:

```python
from venom import Job


class ProcessPodcast(Job):
    def __init__(this):
        pass

    def handle(this):
        """Execute the job."""
        pass
```

<a name="class-structure"></a>
### Class Structure

A job class is simple: a constructor that takes the data the job needs, and a `handle` method the worker calls. Here is a job that processes an uploaded podcast:

```python
from venom import Job
from app.Services import AudioProcessor


class ProcessPodcast(Job):
    def __init__(this, podcast):
        this.podcast = podcast

    def handle(this):
        AudioProcessor().process(this.podcast)
```

When the job is queued, Venom pickles it, so everything you store on it must be something Python can pickle. Models, dates, strings and lists are fine; open files, database connections and lambdas are not. The payload is signed with your `APP_KEY`, and a worker refuses one it cannot verify, so every server needs the same key.

> [!WARNING]
> The worker imports your job class by its module path when it runs the job. Keep job classes at the top level of a module, such as in `app/Jobs`, never inside a function.

<a name="queued-models"></a>
### Queued Models

A model you pass to a job is not stored with its columns. Only its class and key go into the queue, with the names of the relationships it had loaded, and the worker reads the row again before it runs the job. The payload stays small, and the job works with the row as it is by then. The same holds for a collection of models, which is read with one query.

- Changes you did not save are not there when the job runs. Save first, or pass the values themselves.
- A model that was never saved has no key, so it travels whole.
- A soft deleted row is found too.
- When the row is gone, the job fails at once, without further attempts. To have such a job dropped quietly instead, say so on the class:

```python
class ProcessPodcast(Job):
    deleteWhenMissingModels = True
```

A row missing from a collection is left out of it, and the job runs. The `sync` connection runs the job at once with the very object you passed.

<a name="unique-jobs"></a>
### Unique Jobs

Sometimes only one copy of a job should be on the queue at a time. Inherit `ShouldBeUnique`: while one is queued or running, dispatching another does nothing:

```python
from venom import Job, ShouldBeUnique


class UpdateSearchIndex(Job, ShouldBeUnique):
    def __init__(this, product):
        this.product = product

    def handle(this):
        ...
```

To make a job unique by a key, define `uniqueId`, and set `uniqueFor` to the number of seconds the lock lasts at most (an hour by default):

```python
class UpdateSearchIndex(Job, ShouldBeUnique):
    uniqueFor = 3600

    def __init__(this, product):
        this.product = product

    def uniqueId(this):
        return str(this.product.id)
```

The lock is released when the job finishes. To release it as soon as the job starts running instead, so another copy may be queued while this one runs, inherit `ShouldBeUniqueUntilProcessing` from `venom.contracts`:

```python
from venom import Job
from venom.contracts import ShouldBeUniqueUntilProcessing


class UpdateSearchIndex(Job, ShouldBeUniqueUntilProcessing):
    ...
```

> [!NOTE]
> Unique jobs use [cache locks](/docs/{{version}}/cache#atomic-locks). Use a cache store that all your servers share, such as `redis` or `database`, when you run workers on more than one machine.

<a name="encrypted-jobs"></a>
### Encrypted Jobs

A queued job is stored in a table or a broker until a worker runs it. To keep the data it holds private, inherit `ShouldBeEncrypted`: the job is [encrypted](/docs/{{version}}/encryption) with your `APP_KEY` before it is queued, and decrypted when the worker picks it up:

```python
from venom import Job, ShouldBeEncrypted


class UpdateSearchIndex(Job, ShouldBeEncrypted):
    ...
```

<a name="job-middleware"></a>
## Job Middleware

Job middleware wraps the running of a job, so you can keep logic such as rate limiting out of `handle`. A middleware is any object with a `handle` method that receives the job and a `next` function. Call `next(job)` to run the job:

```python
from venom import Cache


class SkipWhenPaused:
    def handle(this, job, next):
        if Cache.get('podcasts:paused'):
            job.release(60)
            return
        return next(job)
```

Return the middleware from the job's `middleware` method, in the order they should run:

```python
from app.Jobs.Middleware import SkipWhenPaused

class ProcessPodcast(Job):
    def middleware(this):
        return [SkipWhenPaused()]
```

Venom ships the middleware Laravel does, ready to use. They live in `venom.queue.middleware` and are also exported from `venom`.

<a name="rate-limiting"></a>
### Rate Limiting

`RateLimited` runs a job only as often as a named rate limiter allows. Define the limiter with `RateLimiter.for_`, usually in a service provider's `boot` method. The limiter receives the job, so it can limit per user, per customer, or by anything the job holds:

```python
from venom import Limit, RateLimiter, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        RateLimiter.for_('backups', lambda job: Limit.perHour(1).by(job.user.id) if not job.user.vipCustomer() else Limit.none())
```

> [!NOTE]
> The method is `for_` because `for` is a Python keyword. The limiter and its limits are the same ones the [rate limiter](/docs/{{version}}/rate-limiting) uses for routes.

Then attach the limiter to the job:

```python
from venom import Job, RateLimited


class ProcessBackup(Job):
    def middleware(this):
        return [RateLimited('backups')]
```

When the limit is reached, the job is released back onto the queue until the limit resets. Each release uses one of the job's attempts, so you may want to raise its `tries`. To drop a rate limited job instead of releasing it, call `dontRelease`:

```python
return [RateLimited('backups').dontRelease()]
```

<a name="preventing-job-overlaps"></a>
### Preventing Job Overlaps

`WithoutOverlapping` lets only one job with a given key run at a time. Imagine a job that updates a user's credit score: two of them for the same user must not run together:

```python
from venom import Job, WithoutOverlapping


class UpdateCreditScore(Job):
    def middleware(this):
        return [WithoutOverlapping(this.user.id)]
```

An overlapping job is released back onto the queue straight away. To wait before it is tried again, give `releaseAfter` the number of seconds; to delete it instead, call `dontRelease`:

```python
return [WithoutOverlapping(this.order.id).releaseAfter(60)]

return [WithoutOverlapping(this.order.id).dontRelease()]
```

The middleware holds a [cache lock](/docs/{{version}}/cache#atomic-locks) while the job runs. If a worker dies mid-job, the lock could stay behind; `expireAfter` lets it lapse after that many seconds:

```python
return [WithoutOverlapping(this.order.id).expireAfter(180)]
```

The key is scoped to the job's class, so different jobs with the same key may still run together. To share the lock between job classes, call `shared`:

```python
class ProviderIsDown(Job):
    def middleware(this):
        return [WithoutOverlapping(f'status:{this.provider}').shared()]


class ProviderIsUp(Job):
    def middleware(this):
        return [WithoutOverlapping(f'status:{this.provider}').shared()]
```

> [!WARNING]
> The lock lives in the cache. Every worker must share one cache store, such as `redis` or `database`, for it to work across machines.

<a name="throttling-exceptions"></a>
### Throttling Exceptions

`ThrottlesExceptions` is kind to a third-party service that is having trouble. After the job raises a number of exceptions, further attempts are held back until a period has passed. Its arguments are the number of exceptions allowed and the period in seconds, as in Laravel 12:

```python
from venom import Job, ThrottlesExceptions


class SyncInvoices(Job):
    tries = 25

    def middleware(this):
        return [ThrottlesExceptions(10, 5 * 60)]
```

Here, after 10 exceptions within 5 minutes (300 seconds), the job is released until the 5 minutes are over. Before the limit is reached, a job that raised is released to be tried again at once; `backoff` sets the minutes to wait after each exception instead:

```python
return [ThrottlesExceptions(10, 5 * 60).backoff(5)]
```

The exceptions are counted per job class. To share the count between jobs that call the same service, give them the same key with `by`:

```python
return [ThrottlesExceptions(10, 10 * 60).by('key')]
```

Only some exceptions may be worth throttling. `when` receives the exception and says whether to count it; any other exception is raised as usual. `deleteWhen` deletes the job instead, for an exception class or when a function says so:

```python
return [ThrottlesExceptions(10, 10 * 60)
        .when(lambda error: isinstance(error, ConnectionError))
        .deleteWhen(CustomerDeletedException)]
```

<a name="skipping-jobs"></a>
### Skipping Jobs

`Skip` deletes a job without running it. `Skip.when` skips it when the condition is true, and `Skip.unless` when it is false. The condition is a value, or a function called when the job is about to run:

```python
from venom import Job, Skip


class SendReminder(Job):
    def middleware(this):
        return [Skip.when(lambda: this.order.cancelled)]
```

`SkipIfBatchCancelled` skips a job of a [batch](#job-batching) once the batch was cancelled.

<a name="dispatching-jobs"></a>
## Dispatching Jobs

Once you have written a job, dispatch it with its `dispatch` class method. The arguments are passed to the job's constructor:

```python
from venom import Controller, ctx, redirect
from app.Jobs import ProcessPodcast
from app.Models import Podcast


class PodcastController(Controller):
    def store(this, request: ctx.Request):
        podcast = Podcast.create(request.only('title'))

        # ...

        ProcessPodcast.dispatch(podcast)

        return redirect('/podcasts')
```

```python async
from venom import Controller, ctx, redirect
from app.Jobs import ProcessPodcast
from app.Models import Podcast


class PodcastController(Controller):
    async def store(this, request: ctx.Request):
        podcast = await Podcast.create(request.only('title'))

        # ...

        await ProcessPodcast.dispatch(podcast)

        return redirect('/podcasts')
```

To dispatch only when a condition holds, use `dispatchIf` or `dispatchUnless`:

```python
ProcessPodcast.dispatchIf(accountActive, podcast)

ProcessPodcast.dispatchUnless(accountSuspended, podcast)
```

```python async
await ProcessPodcast.dispatchIf(accountActive, podcast)

await ProcessPodcast.dispatchUnless(accountSuspended, podcast)
```

The `dispatch` function and the `Bus` facade dispatch a job you built yourself:

```python
from venom import Bus, dispatch

dispatch(ProcessPodcast(podcast))

Bus.dispatch(ProcessPodcast(podcast))
```

```python async
from venom import Bus
from venom.queue import dispatch

await dispatch(ProcessPodcast(podcast))

await Bus.dispatch(ProcessPodcast(podcast))
```

> [!NOTE]
> `dispatch` returns a pending dispatch that you can keep configuring with `onQueue`, `delay` and the rest. The job is sent when that object goes away, at the end of the statement, so every option in the chain is applied. Call `.dispatch()` at the end of the chain to send it at a precise moment.

<a name="delayed-dispatching"></a>
### Delayed Dispatching

To make a job wait before a worker may run it, chain `delay`. It takes seconds, a `timedelta` or a `datetime`:

```python
from venom import now

ProcessPodcast.dispatch(podcast).delay(now().addMinutes(10))
```

```python async
from venom import now

await ProcessPodcast.dispatch(podcast).delay(now().addMinutes(10))
```

`withoutDelay` clears a delay set earlier.

<a name="synchronous-dispatching"></a>
### Synchronous Dispatching

`dispatchSync` runs the job immediately in the current process, skipping the queue:

```python
ProcessPodcast.dispatchSync(podcast)
```

```python async
await ProcessPodcast.dispatchSync(podcast)
```

Pass `--sync` to `make:job` to generate a class that extends `Queueable` instead of `Job`, for work you mean to run synchronously with the `dispatchSync` function:

```python
from venom import dispatchSync

dispatchSync(ProcessPodcast(podcast))
```

```python async
from venom import dispatchSync

await dispatchSync(ProcessPodcast(podcast))
```

<a name="dispatching-after-the-response"></a>
### Dispatching After the Response

`dispatchAfterResponse` holds the job until the HTTP response has been sent to the browser, and then runs it in the same process. Use it for short tasks, such as sending an email, that the user should not wait for:

```python
from app.Jobs import SendNotification

SendNotification.dispatchAfterResponse(user)
```

`afterResponse()` does the same in a dispatch chain:

```python
dispatch(SendNotification(user)).afterResponse()
```

<a name="job-chaining"></a>
### Job Chaining

A chain is a list of jobs that run one after another. When one fails, the rest are not run. Build a chain with `Bus.chain`:

```python
from venom import Bus
from app.Jobs import OptimizePodcast, ProcessPodcast, ReleasePodcast

Bus.chain([
    ProcessPodcast(podcast),
    OptimizePodcast(podcast),
    ReleasePodcast(podcast),
]).dispatch()
```

```python async
from venom import Bus
from app.Jobs import OptimizePodcast, ProcessPodcast, ReleasePodcast

await Bus.chain([
    ProcessPodcast(podcast),
    OptimizePodcast(podcast),
    ReleasePodcast(podcast),
]).dispatch()
```

Or start from a job class with `withChain`. The arguments to `dispatch` build the first job:

```python
ProcessPodcast.withChain([
    OptimizePodcast(podcast),
    ReleasePodcast(podcast),
]).dispatch(podcast)
```

```python async
await ProcessPodcast.withChain([
    OptimizePodcast(podcast),
    ReleasePodcast(podcast),
]).dispatch(podcast)
```

<a name="chain-connection-queue"></a>
### Chain Connection and Queue

`onConnection` and `onQueue` on a chain apply to every job in it, unless a job names its own:

```python
Bus.chain([
    ProcessPodcast(podcast),
    OptimizePodcast(podcast),
]).onConnection('redis').onQueue('podcasts').dispatch()
```

<a name="chain-failures"></a>
### Chain Failures

`catch` registers a function to run when a job in the chain fails. It receives the exception:

```python
Bus.chain([
    ProcessPodcast(podcast),
    OptimizePodcast(podcast),
]).catch(lambda error: Log.error(f'Podcast chain failed: {error}')).dispatch()
```

The function travels with the queued jobs, so it must be importable by the worker. A module-level function is the safe choice.

<a name="customizing-the-queue-and-connection"></a>
### Customizing the Queue and Connection

<a name="dispatching-to-a-particular-queue"></a>
### Dispatching to a Particular Queue

Send a job to a queue other than the connection's default with `onQueue`:

```python
ProcessPodcast.dispatch(podcast).onQueue('processing')
```

Or set it in the job's constructor:

```python
class ProcessPodcast(Job):
    def __init__(this, podcast):
        this.podcast = podcast
        this.onQueue('processing')
```

<a name="dispatching-to-a-particular-connection"></a>
### Dispatching to a Particular Connection

`onConnection` picks the connection:

```python
ProcessPodcast.dispatch(podcast).onConnection('redis')

ProcessPodcast.dispatch(podcast).onConnection('redis').onQueue('processing')
```

```python async
await ProcessPodcast.dispatch(podcast).onConnection('redis')

await ProcessPodcast.dispatch(podcast).onConnection('redis').onQueue('processing')
```

`allOnConnection` and `allOnQueue` set the connection or queue for the job and every job chained after it.

<a name="max-job-attempts-and-timeout"></a>
### Max Job Attempts and Timeout

<a name="max-attempts"></a>
### Max Attempts

When a job raises an exception, the worker puts it back on the queue to try again. How many times it may be tried is set on the worker with `--tries`:

```shell
venom queue:work --tries=3
```

A job can set its own limit, which wins over the worker's:

```python
class ProcessPodcast(Job):
    tries = 5
```

<a name="max-exceptions"></a>
### Max Exceptions

A job may be released many times without anything going wrong, by a [rate limit](#rate-limiting) for example, but should fail after a few real errors. Set `tries` high and `maxExceptions` to the number of exceptions allowed:

```python
from venom import Job


class ProcessPodcast(Job):
    tries = 25

    maxExceptions = 3

    def handle(this):
        ...
```

The job may be attempted up to 25 times, but fails as soon as it has raised 3 exceptions. The count is kept in the [cache](/docs/{{version}}/cache).

<a name="time-based-attempts"></a>
### Time Based Attempts

Instead of a number of attempts, a job may keep retrying until a moment in time. Define `retryUntil`, returning a `datetime` or a UNIX timestamp:

```python
from venom import now

class ProcessPodcast(Job):
    def retryUntil(this):
        return now().addMinutes(10)
```

<a name="timeout"></a>
### Timeout

Jobs can get stuck: a remote API that never answers, a loop that never ends. The worker stops a job that runs longer than its timeout, 60 seconds unless you set another with the worker's `--timeout` option:

```shell
venom queue:work --timeout=30
```

A job can set its own timeout in seconds, which wins over the worker's:

```python
class ProcessPodcast(Job):
    timeout = 120
```

When the time is up, a `TimeoutExceededException` is raised inside the job. Like any exception, the job is then released to be tried again until it has used its attempts. To fail it straight away instead, set `failOnTimeout`:

```python
class ProcessPodcast(Job):
    timeout = 120

    failOnTimeout = True
```

> [!WARNING]
> Python cannot stop a thread from outside, so the exception is delivered to the job the way a signal would be. Code waiting inside a C call, such as a socket read, only notices when that call returns: give network calls their own timeouts too. Jobs on the `sync` connection run inside the request and have no timeout.

<a name="error-handling"></a>
### Error Handling

If a job raises, the worker releases it back onto the queue to be tried again, until it has used up its attempts. Then it is [marked as failed](#dealing-with-failed-jobs).

<a name="backoff"></a>
### Backoff

`backoff` sets how many seconds the worker waits before retrying a job that raised. It may be one number, a list with a number per attempt (the last one repeats), or a method:

```python
class ProcessPodcast(Job):
    backoff = [1, 5, 10]
```

```python
class ProcessPodcast(Job):
    def backoff(this):
        return [1, 5, 10]
```

The worker's `--backoff` option gives a default for jobs that set none, and takes a comma separated list too:

```shell
venom queue:work --backoff=1,5,10
```

<a name="manually-releasing-a-job"></a>
### Manually Releasing a Job

From inside `handle`, `release` puts the job back on the queue to try later. It takes a delay in seconds. `attempts` tells you how many times the job has run:

```python
def handle(this):
    if this.attempts() > 3:
        ...

    this.release(10)
```

<a name="manually-failing-a-job"></a>
### Manually Failing a Job

`fail` marks the job as failed at once, with an exception or a message:

```python
def handle(this):
    if not this.podcast.audio_path:
        this.fail('The podcast has no audio.')
        return
```

`delete` removes the job from the queue without failing it.

<a name="job-batching"></a>
## Job Batching

Job batching lets you dispatch a set of jobs and run code when they have all finished, or when one of them fails. Batches are kept in the `job_batches` table, which holds their progress. Create its migration with `queue:batches-table`, and migrate:

```shell
venom queue:batches-table

venom migrate
```

The `batching` section of `config/queue.py` can name another `table` or `database` connection. When your application has no database, or `driver` is `array`, batches are kept in memory instead, which suits the `sync` connection and tests:

```python
'batching': {'driver': 'database', 'database': env('DB_CONNECTION'), 'table': 'job_batches'},
```

<a name="defining-batchable-jobs"></a>
### Defining Batchable Jobs

A batchable job is a normal queued job that inherits the `Batchable` mixin. It gives the job `batch()`, which returns the batch it runs in, so the job can check whether the batch was cancelled. Generate one with `--batched`:

```shell
venom make:job ImportCsv --batched
```

```python
from venom import Batchable, Job


class ImportCsv(Job, Batchable):
    def __init__(this, start, end):
        this.start = start
        this.end = end

    def handle(this):
        if this.batch() is not None and this.batch().cancelled():
            # Determine if the batch has been cancelled...
            return

        # Import a portion of the CSV file...
```

<a name="dispatching-batches"></a>
### Dispatching Batches

Dispatch a batch with `Bus.batch`, and attach the callbacks you need:

```python
from venom import Bus, Log
from app.Jobs.ImportCsv import ImportCsv


def importFinished(batch):
    # All jobs completed successfully...
    Log.info(f'Batch {batch.id} imported everything')


def importFailed(batch, error):
    # First batch job failure detected...
    Log.error(f'Batch {batch.id} failed: {error}')


def importDone(batch):
    # The batch has finished executing...
    ...


batch = (Bus.batch([
    ImportCsv(1, 100),
    ImportCsv(101, 200),
    ImportCsv(201, 300),
])
    .progress(lambda batch: ...)  # A single job has completed successfully...
    .then(importFinished)
    .catch(importFailed)
    .finally_(importDone)
    .dispatch())

return batch.id
```

```python async
from venom import Bus, Log
from app.Jobs.ImportCsv import ImportCsv


def importFinished(batch):
    # All jobs completed successfully...
    Log.info(f'Batch {batch.id} imported everything')


def importFailed(batch, error):
    # First batch job failure detected...
    Log.error(f'Batch {batch.id} failed: {error}')


def importDone(batch):
    # The batch has finished executing...
    ...


batch = await (Bus.batch([
    ImportCsv(1, 100),
    ImportCsv(101, 200),
    ImportCsv(201, 300),
])
    .progress(lambda batch: ...)  # A single job has completed successfully...
    .then(importFinished)
    .catch(importFailed)
    .finally_(importDone)
    .dispatch())

return batch.id
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

| Callback | When it runs | Receives |
|---|---|---|
| `progress` | after each job that finished, successfully or not | the batch |
| `then` | when every job succeeded | the batch |
| `catch` | on the first job that failed for good | the batch and the exception |
| `finally_` | when every job has run, whatever the outcome | the batch |

> [!NOTE]
> The method is `finally_` because `finally` is a Python keyword.

The batch's ID, `batch.id`, lets you [look it up](#inspecting-batches) later.

> [!WARNING]
> The callbacks are stored with the batch, so a worker in another process can run them. Use functions defined at the top level of a module: a lambda or a nested function cannot be stored, and only runs in the process that dispatched the batch, which is enough for the `sync` connection and tests but not for a real worker.

<a name="naming-batches"></a>
#### Naming Batches

Give a batch a name with `name`, so it is easy to recognize when you inspect it:

```python
Bus.batch([...]).then(importFinished).name('Import CSV').dispatch()
```

<a name="batch-connection-queue"></a>
#### Batch Connection and Queue

`onConnection` and `onQueue` set the connection and queue for every job of the batch:

```python
Bus.batch([...]).onConnection('redis').onQueue('imports').dispatch()
```

`dispatchIf(condition)` dispatches the batch only when the condition is true.

<a name="chains-and-batches"></a>
### Chains and Batches

A list inside a batch is a [chain](#job-chaining): its jobs run one after another, while the batch's other entries run alongside it. Here two chains run at the same time, and the `then` callback runs when both have finished:

```python
from app.Jobs import ReleasePodcast, SendPodcastReleaseNotification

Bus.batch([
    [ReleasePodcast(1), SendPodcastReleaseNotification(1)],
    [ReleasePodcast(2), SendPodcastReleaseNotification(2)],
]).then(podcastsReleased).dispatch()
```

<a name="adding-jobs-to-batches"></a>
### Adding Jobs to Batches

Sometimes you only know which jobs a batch needs once it is running: a job that loads thousands of records may queue a job per record. Call `add` on the batch, from one of its own jobs:

```python
from venom import Batchable, Job


class LoadImportBatch(Job, Batchable):
    def handle(this):
        if this.batch().cancelled():
            return

        this.batch().add([ImportContacts(this.file, chunk) for chunk in range(1, 1001)])
```

```python async
from venom import Batchable, Bus, Job


class LoadImportBatch(Job, Batchable):
    async def handle(this):
        batch = await Bus.findBatch(this.batchId)

        if batch.cancelled():
            return

        await batch.add([ImportContacts(this.file, chunk) for chunk in range(1, 1001)])
```

<a name="inspecting-batches"></a>
### Inspecting Batches

The batch callbacks receive a `Batch`, and `Bus.findBatch` finds one by its ID, or returns `None`. A batch has these attributes and methods:

```python
# The UUID of the batch...
batch.id

# The name of the batch (if applicable)...
batch.name

# The number of jobs assigned to the batch...
batch.totalJobs

# The number of jobs that have not been processed by the queue...
batch.pendingJobs

# The number of jobs that have failed...
batch.failedJobs

# The number of jobs that have been processed thus far...
batch.processedJobs()

# The completion percentage of the batch (0-100)...
batch.progress()

# Indicates if the batch has finished executing...
batch.finished()

# Indicates if any job of the batch has failed...
batch.hasFailures()

# Cancel the execution of the batch...
batch.cancel()

# Indicates if the batch has been cancelled...
batch.cancelled()
```

`toArray()` returns all of it as a dict, ready to return from a route, so your interface can show the batch's progress:

```python
from venom import Bus, Route


Route.get('/batch/{batchId}', lambda batchId: Bus.findBatch(batchId).toArray())
```

```python async
from venom import Bus, Route


@Route.get('/batch/{batchId}')
async def showBatch(batchId):
    batch = await Bus.findBatch(batchId)

    return batch.toArray()
```

A `Batch` is a snapshot. Call `fresh()` to read it again from storage.

<a name="cancelling-batches"></a>
### Cancelling Batches

Call `cancel` on the batch to stop it:

```python
class ImportCsv(Job, Batchable):
    def handle(this):
        if this.user.exceedsImportLimit():
            this.batch().cancel()
            return

        if this.batch().cancelled():
            return
```

```python async
class ImportCsv(Job, Batchable):
    async def handle(this):
        batch = await Bus.findBatch(this.batchId)

        if this.user.exceedsImportLimit():
            await batch.cancel()
            return

        if batch.cancelled():
            return
```

Cancelling does not remove the jobs already queued: each one still runs, so check `cancelled()` at the start of `handle`, as above, or let the `SkipIfBatchCancelled` [middleware](#skipping-jobs) do it:

```python
from venom import SkipIfBatchCancelled


def middleware(this):
    return [SkipIfBatchCancelled()]
```

<a name="batch-failures"></a>
### Batch Failures

When a job of the batch fails for good, the `catch` callback runs. Only the first failure calls it. A failure also cancels the batch. To let the other jobs carry on, call `allowFailures` when dispatching:

```python
Bus.batch([...]).allowFailures().dispatch()
```

`batch.failedJobIds` lists the IDs of the jobs that failed, which [`queue:retry`](#retrying-failed-jobs) can push back onto the queue.

<a name="pruning-batches"></a>
### Pruning Batches

The `job_batches` table grows with every batch. Prune it with `queue:prune-batches`. By default it deletes finished batches more than 24 hours old; `--hours` chooses another age, and `--unfinished` and `--cancelled` also delete unfinished and cancelled batches older than that many hours:

```shell
venom queue:prune-batches --hours=48

venom queue:prune-batches --hours=48 --unfinished=72 --cancelled=72
```

[Schedule](/docs/{{version}}/scheduling) it to run daily:

```python
from venom import Schedule

Schedule.command('queue:prune-batches', ['--hours=48']).daily()
```

<a name="queueing-closures"></a>
## Queueing Closures

Instead of a class, you can queue a function. Pass it to `dispatch`:

```python
from venom import dispatch

def publishPodcast():
    ...

dispatch(publishPodcast)
```

```python async
from venom.queue import dispatch

def publishPodcast():
    ...

await dispatch(publishPodcast)
```

> [!WARNING]
> The worker imports the function by its module path, so it must be defined at the top level of a module. A lambda or a nested function cannot be queued.

<a name="running-the-queue-worker"></a>
## Running the Queue Worker

<a name="the-queue-work-command"></a>
### The `queue:work` Command

Venom's queue worker processes new jobs as they arrive. Start it with `queue:work`; it keeps running until you stop it with Ctrl+C:

```shell
venom queue:work
```

Each job it runs is printed with its outcome, `DONE`, `RELEASED` or `FAIL`, and how long it took. To keep a worker running in production, use a process monitor such as [Supervisor](#supervisor-configuration).

> [!NOTE]
> A worker is a long-lived process that keeps your application in memory. It does not notice code changes until it restarts. During deployment, run [`queue:restart`](#queue-workers-and-deployment).

<a name="specifying-the-connection-queue"></a>
### Specifying the Connection and Queue

Name the connection to work as the first argument. Without one, the worker uses the default connection:

```shell
venom queue:work redis
```

`--queue` picks the queues:

```shell
venom queue:work redis --queue=emails
```

<a name="processing-a-specified-number-of-jobs"></a>
### Processing a Specified Number of Jobs

These options make the worker stop on its own:

```shell
# Process one job and stop...
venom queue:work --once

# Stop after 1000 jobs...
venom queue:work --max-jobs=1000

# Stop after an hour...
venom queue:work --max-time=3600

# Process everything that is queued, then stop...
venom queue:work --stop-when-empty
```

`--max-jobs` and `--max-time` pair well with a process monitor that restarts the worker, freeing any memory it collected.

<a name="worker-sleep-duration"></a>
### Worker Sleep Duration

When the queue is empty, the worker sleeps before it looks again. `--sleep` sets how long, in seconds, and `--rest` adds a pause between jobs:

```shell
venom queue:work --sleep=3 --rest=0.5
```

`queue:listen` takes the same options and works the same way.

<a name="queue-priorities"></a>
### Queue Priorities

List several queues to `--queue`, separated by commas, to set their priority. The worker takes a job from the first queue that has one:

```shell
venom queue:work --queue=high,low
```

```python
ProcessPodcast.dispatch(podcast).onQueue('high')
```

<a name="queue-workers-and-deployment"></a>
### Queue Workers and Deployment

Since workers keep running, they keep your old code. When you deploy, restart them with `queue:restart`:

```shell
venom queue:restart
```

Each worker finishes the job it is on and then stops, so no job is lost. A process monitor such as Supervisor starts it again with the new code.

> [!NOTE]
> The restart signal is stored in the [cache](/docs/{{version}}/cache). Make sure the cache store is one every worker can see, such as `file`, `database` or `redis`, not `array`.

<a name="job-expiration"></a>
### Job Expiration

On the `database` and `redis` connections, `retry_after` is the number of seconds after which a job a worker took is considered abandoned and is handed to another worker. It protects against a worker that died mid-job. Set it longer than your longest job runs, or that job may be run twice.

<a name="workers-and-maintenance-mode"></a>
### Workers and Maintenance Mode

While your application is in [maintenance mode](/docs/{{version}}/configuration#maintenance-mode), workers handle no jobs: they wait, and the jobs stay on the queue until the application is up again. To keep a worker processing jobs during maintenance, start it with `--force`:

```shell
venom queue:work --force
```

<a name="supervisor-configuration"></a>
## Supervisor Configuration

In production you need a way to keep `queue:work` running: it can stop because of a deployment, `--max-time`, or an error. Supervisor is a common process monitor on Linux that restarts it for you. A configuration file such as `/etc/supervisor/conf.d/blog-worker.conf` might read:

```ini
[program:blog-worker]
process_name=%(program_name)s_%(process_num)02d
command=/var/www/blog/.venv/bin/venom queue:work database --sleep=3 --tries=3 --max-time=3600
directory=/var/www/blog
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/blog/storage/logs/worker.log
stopwaitsecs=3600
```

Then load it:

```shell
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start "blog-worker:*"
```

<a name="dealing-with-failed-jobs"></a>
## Dealing With Failed Jobs

Sometimes jobs fail. Don't worry, things don't always go as planned. When a job has used up its attempts, Venom records it in the `failed_jobs` table. Create the table's migration with `queue:failed-table`:

```shell
venom queue:failed-table

venom migrate
```

<a name="cleaning-up-after-failed-jobs"></a>
### Cleaning Up After Failed Jobs

Define a `failed` method on the job to clean up or alert someone when it has failed for good. It receives the exception that caused the failure:

```python
from venom import Job, Log


class ProcessPodcast(Job):
    def __init__(this, podcast):
        this.podcast = podcast

    def handle(this):
        ...

    def failed(this, exception):
        Log.error(f'Podcast {this.podcast.id} could not be processed', {'error': str(exception)})
```

<a name="retrying-failed-jobs"></a>
### Retrying Failed Jobs

List the failed jobs with `queue:failed`:

```shell
venom queue:failed
```

It shows each job's ID, connection, queue, class and when it failed. Push one back onto its queue with `queue:retry` and the ID, or several IDs at once:

```shell
venom queue:retry 5

venom queue:retry 5 6 7
```

Retry every failed job of one queue with `--queue`, or every failed job with `all`:

```shell
venom queue:retry --queue=emails

venom queue:retry all
```

> [!WARNING]
> `queue:retry` with no ID retries every failed job, the same as `queue:retry all`.

Delete one failed job with `queue:forget`, and all of them with `queue:flush`. `--hours` keeps the recent ones:

```shell
venom queue:forget 5

venom queue:flush

venom queue:flush --hours=48
```

<a name="storing-failed-jobs"></a>
### Storing Failed Jobs

The `failed` section of `config/queue.py` chooses where failed jobs are kept. The `database` driver uses the `table` on the `database` connection. Set the driver to `array` to keep them in memory, or `null` to throw them away:

```python
'failed': {'driver': 'null'},
```

<a name="pruning-failed-jobs"></a>
### Pruning Failed Jobs

`queue:prune-failed` deletes failed jobs older than 24 hours, or older than `--hours`:

```shell
venom queue:prune-failed

venom queue:prune-failed --hours=48
```

<a name="clearing-jobs-from-queues"></a>
## Clearing Jobs From Queues

`queue:clear` deletes every job waiting on the default queue of the default connection. Name a connection and a queue to clear another:

```shell
venom queue:clear

venom queue:clear redis --queue=emails
```

<a name="monitoring-your-queues"></a>
## Monitoring Your Queues

When a queue suddenly fills up, jobs wait longer and longer. `queue:monitor` checks the queues you name and dispatches a `QueueBusy` event for each one holding more jobs than `--max` (1000 by default). Name each queue as `connection:queue`, or just the queue for the default connection:

```shell
venom queue:monitor redis:default,redis:deployments --max=100
```

It prints a table with each queue's size and an `OK` or `ALERT` status. [Schedule](/docs/{{version}}/scheduling) it to run every minute, and listen for `QueueBusy` to tell your team. The event has `connection`, `queue` and `size`:

```python
from venom import Event, Log, QueueBusy, Schedule, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Event.listen(QueueBusy, lambda event: Log.critical(f'Queue [{event.connection}] {event.queue} holds {event.size} jobs'))
```

```python
Schedule.command('queue:monitor', ['redis:default,redis:deployments', '--max=100']).everyMinute()
```

<a name="job-events"></a>
## Job Events

The `Queue` facade lets you run code around every job. `before` runs before a job, `after` after it succeeded, `exceptionOccurred` when it raised, and `failing` when it failed for good. Register them in a service provider's `boot` method:

```python
from venom import Log, Queue, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Queue.before(lambda job: Log.info(f'Starting {job.resolveName()}'))

        Queue.after(lambda job: Log.info(f'Finished {job.resolveName()}'))

        Queue.failing(lambda job, error: Log.error(f'{job.resolveName()} failed: {error}'))
```

The job these functions receive is the queued job: `resolveName()`, `getJobId()`, `getQueue()`, `getConnectionName()` and `attempts()` tell you about it.

The same moments are dispatched as the string events `queue.JobProcessing`, `queue.JobProcessed`, `queue.JobExceptionOccurred` and `queue.JobFailed`; see [events the framework dispatches](/docs/{{version}}/events#events-the-framework-dispatches).

<a name="testing"></a>
## Testing

When testing code that dispatches jobs, you usually want to check that the job was dispatched without running it; the job itself can be tested on its own by calling `handle`. `Bus.fake()` records dispatched jobs instead of running or queueing them:

```python
from venom import Bus
from app.Jobs import AnotherJob, FinalJob, ShipOrder


def test_orders_can_be_shipped():
    Bus.fake()

    # Perform order shipping...

    # Assert that no jobs were dispatched...
    Bus.assertNothingDispatched()

    # Assert that a job was dispatched...
    Bus.assertDispatched(ShipOrder)

    # Assert a job was dispatched twice...
    Bus.assertDispatched(ShipOrder, 2)
    Bus.assertDispatchedTimes(ShipOrder, 2)

    # Assert a job was not dispatched...
    Bus.assertNotDispatched(AnotherJob)

    Bus.restore()
```

Pass a function to check the job's contents. The assertion passes when at least one recorded job makes it return `True`:

```python
Bus.assertDispatched(ShipOrder, lambda job: job.order.id == order.id)
```

Jobs run with `dispatchSync` and `dispatchAfterResponse` have their own assertions:

```python
Bus.assertDispatchedSync(ShipOrder)
Bus.assertNotDispatchedSync(ShipOrder)

Bus.assertDispatchedAfterResponse(ShipOrder)
Bus.assertNotDispatchedAfterResponse(ShipOrder)
```

`Bus.dispatched(ShipOrder)` returns the recorded jobs for checks of your own.

<a name="faking-a-subset-of-jobs"></a>
### Faking a Subset of Jobs

To fake some jobs and let the others run, pass them to `fake`:

```python
Bus.fake([ShipOrder, RecordShipment])
```

<a name="testing-job-chains"></a>
### Testing Job Chains

`assertChained` checks that a chain was dispatched, with its jobs in order. Give it job classes, or job instances to compare their attributes:

```python
Bus.fake()

# ...

Bus.assertChained([
    ShipOrder,
    RecordShipment,
    UpdateInventory,
])
```

`assertDispatchedWithoutChain` checks that a job was dispatched on its own.

<a name="testing-job-batches"></a>
### Testing Job Batches

Under `Bus.fake()`, a dispatched batch is recorded instead of run. `assertBatched` takes a function that receives the pending batch and returns `True` when it is the one you expected. The pending batch has `jobs`, `batchName` and `options`, which holds `queue`, `connection` and `allowFailures`:

```python
from venom import Bus


def test_the_import_is_batched():
    Bus.fake()

    # Start the import...

    Bus.assertBatched(lambda batch: batch.batchName == 'Import CSV' and len(batch.jobs) == 10)

    Bus.assertBatchCount(1)

    Bus.restore()
```

`assertNothingBatched` checks that no batch was dispatched.

> [!NOTE]
> Call the batch assertions on the fake that `Bus.fake()` returns.

<a name="faking-the-queue"></a>
### Faking the Queue

`Queue.fake()` works one level lower: jobs are dispatched as usual but never reach a real queue. Use it to check which queue a job went to:

```python
from venom import Queue


def test_podcasts_are_queued():
    Queue.fake()

    # ...

    Queue.assertPushed(ProcessPodcast)
    Queue.assertPushed(ProcessPodcast, 2)
    Queue.assertPushedTimes(ProcessPodcast, 2)
    Queue.assertPushedOn('podcasts', ProcessPodcast)
    Queue.assertNotPushed(AnotherJob)
    Queue.assertCount(3)

    Queue.restore()
```

When the function given to `assertPushed` takes two parameters, it receives the job and the queue name:

```python
Queue.assertPushed(ProcessPodcast, lambda job, queue: queue == 'podcasts' and job.podcast.id == podcast.id)
```

`assertNothingPushed`, `assertPushedWithChain(job, [chained jobs])` and `assertPushedWithoutChain(job)` complete the set, and `Queue.pushed(ProcessPodcast)` returns the recorded jobs.

<a name="custom-queue-drivers"></a>
## Custom Queue Drivers

To queue jobs on a backend Venom has no driver for, write a connection class and register it with `Queue.extend`. A connection extends `QueueConnection` from `venom.queue` and implements the methods the worker and the dispatcher use: `pushRaw`, `laterRaw`, `pop`, `size`, `clear`, `deleteReserved` and `release`. The constructor receives the configuration and the connection name. Read the built-in `DatabaseQueue` and `RedisQueue` classes in `venom.queue` for complete examples.

The creator receives the connection's configuration and its name:

```python
from venom import Queue, ServiceProvider, public
from app.Queue import BeanstalkdQueue


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Queue.extend('beanstalkd', lambda config, name: BeanstalkdQueue(config, name))
```

```python
'connections': {
    'beanstalkd': {'driver': 'beanstalkd', 'queue': 'default', 'host': env('BEANSTALKD_HOST')},
},
```

<a name="async"></a>
## Async

In `async def` code, dispatch with `dispatch`. The job is pushed without blocking the event loop. Options may be chained before the `await`:

```python
from venom.queue import Bus, Queue, dispatch

await ProcessPodcast.dispatch(podcast)
await ProcessPodcast.dispatch(podcast).onQueue('audio').delay(60)
await ProcessPodcast.dispatch(podcast).onQueue('audio').dispatch()
await dispatch(ProcessPodcast(podcast))

await Bus.dispatch(ProcessPodcast(podcast))
await Queue.push(ProcessPodcast(podcast))
await Queue.later(60, ProcessPodcast(podcast))
```

Every other way of sending a job is awaited too: `dispatchIf` and `dispatchUnless`, `dispatchSync` (an async `handle` is awaited), `Bus.dispatchNow`, chains with `await Bus.chain([...]).dispatch()`, and batches with `await Bus.batch([...]).dispatch()`. A stored batch has `add`, `fresh`, `cancel` and `delete`, `Bus.findBatch` finds one, and `Queue.size` and `Queue.clear` read and empty a queue:

```python
batch = await Bus.findBatch(batchId)
await batch.cancel()

waiting = await Queue.size('emails')
await Queue.clear('emails')
```

The same rules apply as for `dispatch`: unique jobs, `afterCommit`, `Bus.fake()` and `Queue.fake()`. The `redis` connection pushes through `redis.asyncio`. The `database`, `sqs` and `sync` connections, and connections of your own, push on a worker thread; on `sync` the job itself runs there.

A job's `handle` may be `async def`. Workers stay as they are: `venom queue:work` runs an async `handle` to the end like any other job, and so do queued listeners and closures:

```python
from venom import Cache, Http, Job


class RefreshRates(Job):
    async def handle(this):
        rates = await Http.get('https://rates.example.com/latest')
        await Cache.put('rates', rates.json(), 3600)
```

> [!NOTE]
> The Redis connection needs the `redis` package for async pushes, which `venom install:async` installs. See [Async](/docs/{{version}}/async).
