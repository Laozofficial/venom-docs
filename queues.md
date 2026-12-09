# Queues

- [Introduction](#introduction)
    - [Connections vs. Queues](#connections-vs-queues)
    - [Driver Notes and Prerequisites](#driver-prerequisites)
- [Creating Jobs](#creating-jobs)
    - [Generating Job Classes](#generating-job-classes)
    - [Class Structure](#class-structure)
    - [Unique Jobs](#unique-jobs)
- [Job Middleware](#job-middleware)
- [Dispatching Jobs](#dispatching-jobs)
    - [Delayed Dispatching](#delayed-dispatching)
    - [Synchronous Dispatching](#synchronous-dispatching)
    - [Dispatching After the Response](#dispatching-after-the-response)
    - [Job Chaining](#job-chaining)
    - [Customizing the Queue and Connection](#customizing-the-queue-and-connection)
    - [Max Job Attempts and Timeout](#max-job-attempts-and-timeout)
    - [Error Handling](#error-handling)
- [Queueing Closures](#queueing-closures)
- [Running the Queue Worker](#running-the-queue-worker)
    - [The `queue:work` Command](#the-queue-work-command)
    - [Queue Priorities](#queue-priorities)
    - [Queue Workers and Deployment](#queue-workers-and-deployment)
    - [Job Expiration](#job-expiration)
- [Supervisor Configuration](#supervisor-configuration)
- [Dealing With Failed Jobs](#dealing-with-failed-jobs)
    - [Cleaning Up After Failed Jobs](#cleaning-up-after-failed-jobs)
    - [Retrying Failed Jobs](#retrying-failed-jobs)
    - [Storing Failed Jobs](#storing-failed-jobs)
- [Clearing Jobs From Queues](#clearing-jobs-from-queues)
- [Job Events](#job-events)
- [Testing](#testing)
    - [Faking a Subset of Jobs](#faking-a-subset-of-jobs)
    - [Testing Job Chains](#testing-job-chains)
    - [Faking the Queue](#faking-the-queue)
- [Custom Queue Drivers](#custom-queue-drivers)

<a name="introduction"></a>
## Introduction

While building your web application, some tasks take too long to run during a web request: parsing an uploaded CSV, resizing images, calling a slow API. Venom lets you move them into queued jobs that run in the background, so your application answers quickly.

Venom's queues share one API across several backends: a database table, Redis, or no queue at all. The configuration lives in `config/queue.py`:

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

When the job is queued, Venom pickles it, so everything you store on it must be something Python can pickle. Models, dates, strings and lists are fine; open files, database connections and lambdas are not.

> [!WARNING]
> The worker imports your job class by its module path when it runs the job. Keep job classes at the top level of a module, such as in `app/Jobs`, never inside a function.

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

> [!NOTE]
> Laravel ships ready-made job middleware such as `RateLimited` and `WithoutOverlapping`. Venom has none yet; write your own as above.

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

To dispatch only when a condition holds, use `dispatchIf` or `dispatchUnless`:

```python
ProcessPodcast.dispatchIf(accountActive, podcast)

ProcessPodcast.dispatchUnless(accountSuspended, podcast)
```

The `dispatch` function and the `Bus` facade dispatch a job you built yourself:

```python
from venom import Bus, dispatch

dispatch(ProcessPodcast(podcast))

Bus.dispatch(ProcessPodcast(podcast))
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

`withoutDelay` clears a delay set earlier.

<a name="synchronous-dispatching"></a>
### Synchronous Dispatching

`dispatchSync` runs the job immediately in the current process, skipping the queue:

```python
ProcessPodcast.dispatchSync(podcast)
```

Pass `--sync` to `make:job` to generate a class that extends `Queueable` instead of `Job`, for work you mean to run synchronously with the `dispatchSync` function:

```python
from venom import dispatchSync

dispatchSync(ProcessPodcast(podcast))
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

Or start from a job class with `withChain`. The arguments to `dispatch` build the first job:

```python
ProcessPodcast.withChain([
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

Set the longest a job may run with the worker's `--timeout` option or the job's `timeout` attribute:

```python
class ProcessPodcast(Job):
    timeout = 120
```

> [!WARNING]
> Venom records the timeout on each job, but the worker does not enforce it yet: a job that runs too long is not stopped. Keep long-running work bounded inside `handle` until it does.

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

<a name="queueing-closures"></a>
## Queueing Closures

Instead of a class, you can queue a function. Pass it to `dispatch`:

```python
from venom import dispatch

def publishPodcast():
    ...

dispatch(publishPodcast)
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

<a name="clearing-jobs-from-queues"></a>
## Clearing Jobs From Queues

`queue:clear` deletes every job waiting on the default queue of the default connection. Name a connection and a queue to clear another:

```shell
venom queue:clear

venom queue:clear redis --queue=emails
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
from app.Queue import SqsQueue


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Queue.extend('sqs', lambda config, name: SqsQueue(config, name))
```

```python
'connections': {
    'sqs': {'driver': 'sqs', 'queue': 'default', 'url': env('SQS_QUEUE_URL')},
},
```
