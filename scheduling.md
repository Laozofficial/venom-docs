# Task Scheduling

- [Introduction](#introduction)
- [Defining Schedules](#defining-schedules)
    - [Scheduling Commands](#scheduling-artisan-commands)
    - [Scheduling Queued Jobs](#scheduling-queued-jobs)
    - [Scheduling Shell Commands](#scheduling-shell-commands)
    - [Schedule Frequency Options](#schedule-frequency-options)
    - [Day Constraints](#day-constraints)
    - [Between Time Constraints](#between-time-constraints)
    - [Truth Test Constraints](#truth-test-constraints)
    - [Environment Constraints](#environment-constraints)
    - [Timezones](#timezones)
    - [Preventing Task Overlaps](#preventing-task-overlaps)
    - [Running Tasks on One Server](#running-tasks-on-one-server)
    - [Background Tasks](#background-tasks)
    - [Maintenance Mode](#maintenance-mode)
    - [Schedule Groups](#schedule-groups)
- [Running the Scheduler](#running-the-scheduler)
    - [Running the Scheduler Locally](#running-the-scheduler-locally)
    - [Listing and Testing Tasks](#listing-and-testing-tasks)
- [Task Output](#task-output)
- [Task Hooks](#task-hooks)
    - [Pinging URLs](#pinging-urls)
- [Events](#events)

<a name="introduction"></a>
## Introduction

In the past, you may have written a cron entry on your server for every task you needed to schedule. That quickly becomes a pain: the schedule is no longer in source control, and you have to SSH into the server to see or change it.

Venom's command scheduler lets you define the whole schedule in your application. Only one cron entry is needed on the server. Tasks are defined in your project's `routes/console.py`, next to your [closure commands](/docs/{{version}}/console#closure-commands).

<a name="defining-schedules"></a>
## Defining Schedules

Every task is registered on the `Schedule` facade in `routes/console.py`. To start, here is a task that runs a function every day at midnight, clearing out a table:

```python
from venom import Schedule
from venomorm import DB


def clearRecentUsers():
    DB.table('recent_users').delete()


Schedule.call(clearRecentUsers).daily()
```

Any callable works, lambdas included. A dict of keyword arguments may follow the callable:

```python
Schedule.call(lambda: Report.generate()).everyFiveMinutes()

Schedule.call(sendDigest, {'channel': 'email'}).weekly()
```

The Venom demo application schedules two of its own commands:

```python
from venom import Schedule

Schedule.command('posts:prune-drafts', ['--days=30']).daily().at('03:00')
Schedule.command('inspire').hourly()
```

To see your tasks and when each one runs next, use `schedule:list`:

```shell
venom schedule:list
```

<a name="scheduling-artisan-commands"></a>
### Scheduling Commands

Besides functions, you can schedule any `venom` command: your own, the framework's, or a package's. Pass the command name, and its arguments and options as a list of strings:

```python
Schedule.command('emails:send', ['Taylor', '--force']).daily()

Schedule.command('cache:clear').weekly()
```

> [!WARNING]
> The first argument is only the command's name. Unlike Laravel, Venom does not split a string such as `'emails:send Taylor --force'`; write the arguments in the list instead.

A scheduled command runs inside the scheduler's own process, through the same console as the `venom` executable, and its output is captured for the [output options](#task-output).

<a name="scheduling-queued-jobs"></a>
### Scheduling Queued Jobs

`Schedule.job` dispatches a [queued job](/docs/{{version}}/queues) on schedule. Pass an instance, or a class that takes no arguments:

```python
from app.Jobs import Heartbeat

Schedule.job(Heartbeat()).everyFiveMinutes()
```

The optional second and third arguments choose the queue and the connection:

```python
# Dispatch the job to the "heartbeats" queue on the "redis" connection...
Schedule.job(Heartbeat(), 'heartbeats', 'redis').everyFiveMinutes()
```

<a name="scheduling-shell-commands"></a>
### Scheduling Shell Commands

`Schedule.exec` runs a command in the operating system's shell:

```python
Schedule.exec('node /home/forge/script.js').daily()
```

Its output, standard error included, is captured, and its exit code decides whether the task succeeded.

<a name="schedule-frequency-options"></a>
### Schedule Frequency Options

There are many frequencies you can give a task:

| Method | Description |
|---|---|
| `.cron('* * * * *')` | Run the task on a custom cron schedule. |
| `.everyMinute()` | Run the task every minute. |
| `.everyTwoMinutes()` | Run the task every two minutes. |
| `.everyThreeMinutes()` | Run the task every three minutes. |
| `.everyFourMinutes()` | Run the task every four minutes. |
| `.everyFiveMinutes()` | Run the task every five minutes. |
| `.everyTenMinutes()` | Run the task every ten minutes. |
| `.everyFifteenMinutes()` | Run the task every fifteen minutes. |
| `.everyThirtyMinutes()` | Run the task every thirty minutes. |
| `.hourly()` | Run the task every hour. |
| `.hourlyAt(17)` | Run the task every hour at 17 minutes past the hour. |
| `.everyOddHour(minutes)` | Run the task every odd hour. |
| `.everyTwoHours(minutes)` | Run the task every two hours. |
| `.everyThreeHours(minutes)` | Run the task every three hours. |
| `.everyFourHours(minutes)` | Run the task every four hours. |
| `.everySixHours(minutes)` | Run the task every six hours. |
| `.daily()` | Run the task every day at midnight. |
| `.dailyAt('13:00')` | Run the task every day at 13:00. |
| `.at('13:00')` | Set the time of day; the same as `dailyAt`. |
| `.twiceDaily(1, 13)` | Run the task daily at 1:00 and 13:00. |
| `.twiceDailyAt(1, 13, 15)` | Run the task daily at 1:15 and 13:15. |
| `.weekly()` | Run the task every Sunday at 00:00. |
| `.weeklyOn(1, '8:00')` | Run the task every week on Monday at 8:00. |
| `.monthly()` | Run the task on the first day of every month at 00:00. |
| `.monthlyOn(4, '15:00')` | Run the task every month on the 4th at 15:00. |
| `.twiceMonthly(1, 16, '13:00')` | Run the task monthly on the 1st and 16th at 13:00. |
| `.lastDayOfMonth('15:00')` | Run the task on the last day of the month at 15:00. |
| `.quarterly()` | Run the task on the first day of every quarter at 00:00. |
| `.quarterlyOn(4, '14:00')` | Run the task every quarter on the 4th at 14:00. |
| `.yearly()` | Run the task on the first day of every year at 00:00. |
| `.yearlyOn(6, 1, '17:00')` | Run the task every year on June 1st at 17:00. |
| `.timezone('America/New_York')` | Set the timezone for the task. |

`hourlyAt` also takes a list of minutes, `hourlyAt([0, 30])`, and the hour-based methods take the minute past the hour as their argument.

These methods combine with the constraints below to build finely tuned schedules, such as running only on certain days of the week:

```python
# Run once per week on Monday at 13:00...
Schedule.call(sendReport).weekly().mondays().at('13:00')

# Run hourly from 8 AM to 5 PM on weekdays...
Schedule.command('foo').weekdays().hourly().between('8:00', '17:00')
```

<a name="day-constraints"></a>
### Day Constraints

These methods limit the days a task runs on:

| Method | Description |
|---|---|
| `.weekdays()` | Limit the task to weekdays. |
| `.weekends()` | Limit the task to weekends. |
| `.sundays()` | Limit the task to Sunday. |
| `.mondays()` | Limit the task to Monday. |
| `.tuesdays()` | Limit the task to Tuesday. |
| `.wednesdays()` | Limit the task to Wednesday. |
| `.thursdays()` | Limit the task to Thursday. |
| `.fridays()` | Limit the task to Friday. |
| `.saturdays()` | Limit the task to Saturday. |
| `.days(...)` | Limit the task to specific days. |

`days` takes day numbers, where Sunday is `0`, or day names:

```python
Schedule.command('emails:send').hourly().days(0, 3)

Schedule.command('emails:send').hourly().days('monday', 'friday')
```

<a name="between-time-constraints"></a>
### Between Time Constraints

`between` limits a task to a time of day:

```python
Schedule.command('emails:send').hourly().between('7:00', '22:00')
```

`unlessBetween` keeps it out of a period:

```python
Schedule.command('emails:send').hourly().unlessBetween('23:00', '4:00')
```

A range that crosses midnight, such as `'23:00'` to `'4:00'`, works as you would expect.

<a name="truth-test-constraints"></a>
### Truth Test Constraints

`when` limits a task to times when a function returns `True`. A plain boolean works too:

```python
Schedule.command('emails:send').daily().when(lambda: Settings.get('newsletter_enabled'))
```

`skip` is the opposite: the task is skipped when the function returns `True`:

```python
Schedule.command('emails:send').daily().skip(lambda: Holidays.isToday())
```

When you chain several `when` calls, the task only runs if all of them pass.

<a name="environment-constraints"></a>
### Environment Constraints

`environments` limits a task to the environments you name, as set by `APP_ENV`:

```python
Schedule.command('emails:send').daily().environments('staging', 'production')
```

<a name="timezones"></a>
### Timezones

`timezone` sets the timezone a task's times are read in:

```python
Schedule.command('report:generate').timezone('America/New_York').at('2:00')
```

To use one timezone for every task, set `schedule_timezone` in `config/app.py`, or call `Schedule.timezone`:

```python
Schedule.timezone('America/Chicago')
```

> [!WARNING]
> Today the timezone is used by `schedule:list` to work out the next run, but `schedule:run` decides whether a task is due by the server's local time. Until that changes, keep the server clock in the timezone you schedule in, or schedule in server time.

<a name="preventing-task-overlaps"></a>
### Preventing Task Overlaps

By default, a task runs even if its previous run is still going. `withoutOverlapping` prevents that:

```python
Schedule.command('emails:send').withoutOverlapping()
```

Here, `emails:send` runs every minute unless it is still running. This is useful for tasks whose run time varies a lot.

The lock expires after 24 hours, in case a run dies without releasing it. Pass a number of minutes to change that:

```python
Schedule.command('emails:send').withoutOverlapping(10)
```

If a lock was left behind, `schedule:clear-cache` releases the locks of every task that uses `withoutOverlapping`:

```shell
venom schedule:clear-cache
```

> [!NOTE]
> The lock is a [cache lock](/docs/{{version}}/cache#atomic-locks). Its store must survive between scheduler runs, so use `file`, `database` or `redis`, not `array`.

<a name="running-tasks-on-one-server"></a>
### Running Tasks on One Server

> [!WARNING]
> To use this feature, your default cache store must be one that every server shares, such as `database` or `redis`.

When the scheduler runs on several servers, `onOneServer` makes sure a task runs on only one of them each time it is due. The first server to take the task's lock runs it:

```python
Schedule.command('report:generate').fridays().at('17:00').onOneServer()
```

Tasks with the same command and frequency share a lock. Give each one its own lock name with `createMutexNameUsing` to keep them apart:

```python
Schedule.job(CheckUptime('https://example.com')).everyFiveMinutes().onOneServer().createMutexNameUsing('check_uptime:example.com')

Schedule.job(CheckUptime('https://example.org')).everyFiveMinutes().onOneServer().createMutexNameUsing('check_uptime:example.org')
```

> [!NOTE]
> In Laravel, `name()` also sets the lock name. In Venom `name()` only sets the label shown by `schedule:list`; use `createMutexNameUsing` for the lock.

<a name="background-tasks"></a>
### Background Tasks

Tasks due at the same moment run one after another. To keep a slow task from holding up the rest, run it in the background:

```python
Schedule.command('analytics:report').daily().runInBackground()
```

A background task runs in a thread of the scheduler process. `schedule:run` waits for every background task to finish before it exits.

<a name="maintenance-mode"></a>
### Maintenance Mode

Your application's scheduled tasks do not run while the application is in [maintenance mode](/docs/{{version}}/configuration#maintenance-mode), since you don't want them to get in the way of the maintenance you are doing. To force a task to run even in maintenance mode, call `evenInMaintenanceMode` when defining it:

```python
Schedule.command('emails:send').evenInMaintenanceMode()
```

<a name="schedule-groups"></a>
### Schedule Groups

When several tasks share settings, group them. `Schedule.group` takes a function that applies the shared settings to each task, and a function that registers the tasks:

```python
Schedule.group(
    lambda event: event.daily().onOneServer().timezone('America/New_York'),
    lambda: [
        Schedule.command('emails:send', ['--force']),
        Schedule.command('emails:prune'),
    ],
)
```

<a name="running-the-scheduler"></a>
## Running the Scheduler

The `schedule:run` command looks at every task and runs those that are due now. So you only need one cron entry on your server, running `schedule:run` every minute:

```shell
* * * * * cd /path-to-your-project && venom schedule:run >> /dev/null 2>&1
```

If `venom` lives in a virtual environment, use its full path, such as `/path-to-your-project/.venv/bin/venom`.

<a name="running-the-scheduler-locally"></a>
### Running the Scheduler Locally

You don't usually add a cron entry on your development machine. Run `schedule:work` instead. It stays in the foreground and runs `schedule:run` every minute until you stop it:

```shell
venom schedule:work
```

<a name="listing-and-testing-tasks"></a>
### Listing and Testing Tasks

`schedule:list` prints every task with its cron expression, description, next due time and timezone:

```shell
venom schedule:list
```

`schedule:test` runs a task now, whether it is due or not. Pass `--name` with the task's name or command, or pick from the list it shows:

```shell
venom schedule:test --name=posts:prune-drafts
```

Each task is shown by its name, which you set with `name` or its synonym `description`:

```python
Schedule.call(sendDigest).daily().description('Send the daily digest')
```

<a name="task-output"></a>
## Task Output

The scheduler captures what each task prints. `sendOutputTo` writes it to a file, replacing the file each time, and `appendOutputTo` adds it to the end. A relative path is relative to the project:

```python
Schedule.command('emails:send').daily().sendOutputTo('storage/logs/emails.log')

Schedule.command('emails:send').daily().appendOutputTo('storage/logs/emails.log')
```

`emailOutputTo` mails the output to one address or a list. Configure [mail](/docs/{{version}}/mail) first:

```python
Schedule.command('report:generate').daily().sendOutputTo('storage/logs/report.log').emailOutputTo('taylor@example.com')
```

`emailOutputOnFailure` only mails it when the task failed:

```python
Schedule.command('report:generate').daily().emailOutputOnFailure('taylor@example.com')
```

A task fails when it raises an exception or ends with a non-zero exit code. For a function, returning `False` or a non-zero integer counts as failure, and any other value it returns becomes its output.

<a name="task-hooks"></a>
## Task Hooks

`before` and `after` run code before and after the task:

```python
Schedule.command('emails:send').daily().before(lambda: Log.info('Sending emails')).after(lambda: Log.info('Emails sent'))
```

`onSuccess` and `onFailure` run only when the task succeeded or failed:

```python
Schedule.command('emails:send').daily().onSuccess(lambda: ...).onFailure(lambda: ...)
```

A hook that takes a parameter receives the task, which carries the run's `output`, `exitCode` and `exception`:

```python
Schedule.command('emails:send').daily().onFailure(lambda event: Log.error(f'emails:send failed: {event.exception or event.output}'))
```

`then` is a synonym for `after`.

<a name="pinging-urls"></a>
### Pinging URLs

`pingBefore` and `thenPing` request a URL before and after the task, which suits health check services such as Envoyer or Oh Dear:

```python
Schedule.command('emails:send').daily().pingBefore(url).thenPing(url)
```

`pingOnSuccess` and `pingOnFailure` ping only on success or failure, and `pingBeforeIf` and `thenPingIf` only when a condition is true:

```python
Schedule.command('emails:send').daily().pingOnSuccess(successUrl).pingOnFailure(failureUrl)

Schedule.command('emails:send').daily().pingBeforeIf(config('app.env') == 'production', url)
```

A ping that fails never fails the task.

<a name="events"></a>
## Events

The scheduler dispatches string events while it works: `schedule.starting` with the task before it runs, `schedule.finished` with the task and its run time in milliseconds after it succeeded, and `schedule.failed` with the task and the exception after it failed. Listen to them like any other [event](/docs/{{version}}/events):

```python
from venom import Event, Log

Event.listen('schedule.failed', lambda task, error: Log.error(f'{task.getSummaryForDisplay()} failed'))
```
