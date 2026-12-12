# Concurrency

- [Introduction](#introduction)
- [Running Concurrent Tasks](#running-concurrent-tasks)
- [Deferring Concurrent Tasks](#deferring-concurrent-tasks)
- [Drivers](#drivers)
    - [Adding a Driver](#adding-a-driver)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Sometimes several slow tasks do not depend on each other: three HTTP calls, two report queries, a batch of files to read. Run one after another, they take the sum of their times. Venom's `Concurrency` object runs them at the same time and gives you their results in order, as Laravel's `Concurrency` facade does.

<a name="running-concurrent-tasks"></a>
## Running Concurrent Tasks

Give `run` a list of functions. It returns their results in the same order, once they have all finished:

```python
from venom import Concurrency
from venomorm import DB

userCount, orderCount = Concurrency.run([
    lambda: DB.table('users').count(),
    lambda: DB.table('orders').count(),
])
```

A dictionary of functions gives a dictionary of results, which reads better with more than two or three tasks:

```python
totals = Concurrency.run({
    'users': lambda: DB.table('users').count(),
    'orders': lambda: DB.table('orders').count(),
})

totals['users']
```

If a task raises an exception, `run` raises it once the other tasks have finished.

<a name="deferring-concurrent-tasks"></a>
## Deferring Concurrent Tasks

When you do not need the results, `defer` starts the tasks and returns at once. Use it for work the response does not depend on:

```python
from venom import Concurrency

Concurrency.defer([
    lambda: Metrics.report('users'),
    lambda: Metrics.report('orders'),
])
```

`defer` returns an object you can ignore, or ask: `join()` waits for the tasks, `done()` tells you whether they have finished, and `errors` lists what any of them raised.

<a name="drivers"></a>
## Drivers

`Concurrency` has three drivers:

| Driver | How tasks run | Use it for |
|---|---|---|
| `thread` | on threads of the current process | waiting on the network, the database or the disk. This is the default. |
| `process` | in separate Python processes | work that keeps the CPU busy: image resizing, parsing, maths |
| `sync` | one after another, in the caller | tests, and anywhere you want no concurrency at all |

Python runs one thread's Python code at a time, so threads speed up waiting, not computing. That is the right fit for most web work, and why `thread` is the default. Tasks on the `thread` driver see the current request, the authenticated user and everything else in the context of the code that started them.

Choose a driver for one call with `driver`:

```python
results = Concurrency.driver('process').run([
    partial(resize, 'a.jpg'),
    partial(resize, 'b.jpg'),
])
```

> [!NOTE]
> A task for the `process` driver crosses into another process, so Python must be able to pickle it: use a function defined at the top of a module, or `functools.partial` around one. A lambda cannot cross, and Venom tells you so before anything runs.

To change the default, set it in `config/concurrency.py`:

```python
config = {
    'default': 'thread',

    # The most tasks that run at once. None lets Python choose.
    'workers': None,
}
```

<a name="adding-a-driver"></a>
### Adding a Driver

Register your own driver with `extend`. The function receives the configuration and returns an object with a `runTasks(tasks)` method that returns the results in order:

```python
from venom import Concurrency
from venom.support.concurrency import ConcurrencyDriver


class GeventDriver(ConcurrencyDriver):
    def runTasks(this, tasks):
        ...


Concurrency.extend('gevent', lambda config: GeventDriver())
```

<a name="testing"></a>
## Testing

In a test, `Concurrency.fake()` switches to the `sync` driver, so tasks run in order in the test's own thread, where database transactions and mocks apply:

```python
from venom import Concurrency


def test_the_dashboard_counts(client):
    Concurrency.fake()

    client.get('/dashboard').assertOk()
```
