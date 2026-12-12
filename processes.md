# Processes

- [Introduction](#introduction)
- [Invoking Processes](#invoking-processes)
    - [Process Options](#process-options)
    - [Process Output](#process-output)
    - [Pipelines](#pipelines)
- [Asynchronous Processes](#asynchronous-processes)
    - [Process IDs and Signals](#process-ids-and-signals)
    - [Asynchronous Process Output](#asynchronous-process-output)
- [Concurrent Processes](#concurrent-processes)
    - [Naming Pool Processes](#naming-pool-processes)
- [Testing](#testing)
    - [Faking Processes](#faking-processes)
    - [Available Assertions](#available-assertions)
    - [Preventing Stray Processes](#preventing-stray-processes)

<a name="introduction"></a>
## Introduction

Venom's `Process` object runs other programs from your application: a shell script, `git`, an image converter. It wraps Python's `subprocess` module in the small, readable API Laravel's `Process` facade has, and it can be faked in tests so no real program runs.

<a name="invoking-processes"></a>
## Invoking Processes

The `run` method runs a command, waits for it to finish, and returns its result:

```python
from venom import Process

result = Process.run('ls -la')

return result.output()
```

A command may be a string, which runs through the shell, or a list, which runs the program directly with each argument passed as it is:

```python
result = Process.run(['git', 'log', '--oneline', '-5'])
```

The result tells you how the process went:

```python
result = Process.run('ls -la')

result.command()
result.successful()
result.failed()
result.exitCode()
result.output()
result.errorOutput()
```

<a name="throwing-exceptions"></a>
#### Throwing Exceptions

If a failed process should stop your code, call `throw` on the result. It raises a `ProcessFailedException` when the exit code is not zero, and returns the result otherwise. `throwIf` does the same only when its condition is true:

```python
result = Process.run('ls -la').throw()

result = Process.run('ls -la').throwIf(condition)
```

<a name="process-options"></a>
### Process Options

Set the options before `run`. Each one returns the pending process, so they chain.

The `path` method sets the working directory. Without it, the process runs in the directory your application runs in:

```python
result = Process.path(base_path('scripts')).run('ls -la')
```

The `input` method gives the process text on its standard input:

```python
result = Process.input('Hello World').run('cat')
```

A process that runs for more than 60 seconds is stopped and a `ProcessTimedOutException` is raised. The `timeout` method changes the limit, and `forever` removes it:

```python
result = Process.timeout(120).run('bash import.sh')

result = Process.forever().run('bash import.sh')
```

The `env` method adds environment variables. The process also inherits every variable your application has; set one to `False` to remove it:

```python
result = Process.forever().env({'IMPORT_PATH': base_path('imports')}).run('bash import.sh')

result = Process.env({'LOAD_PATH': False}).run('bash import.sh')
```

<a name="process-output"></a>
### Process Output

`output` and `errorOutput` return what the process wrote to stdout and stderr. To read the output as it arrives, give `run` a function. It receives the stream's name, `'out'` or `'err'`, and the text:

```python
def show(stream, text):
    print(text, end='')

result = Process.run('ls -la', show)
```

`seeInOutput` and `seeInErrorOutput` tell you whether a piece of text appeared:

```python
if Process.run('ls -la').seeInOutput('venom'):
    ...
```

A process that writes a lot of output you do not need can skip collecting it with `quietly`:

```python
result = Process.quietly().run('bash import.sh')
```

<a name="pipelines"></a>
### Pipelines

The `pipe` method feeds the output of each process into the next one and returns the result of the last:

```python
result = Process.pipe(lambda pipe: [
    pipe.command('cat example.txt'),
    pipe.command('grep -i "venom"'),
])

if result.successful():
    ...
```

A list of commands does the same:

```python
result = Process.pipe([
    'cat example.txt',
    'grep -i "venom"',
])
```

<a name="asynchronous-processes"></a>
## Asynchronous Processes

`run` waits. The `start` method returns at once, so your code can carry on while the process runs. Call `wait` when you need the result:

```python
process = Process.timeout(120).start('bash import.sh')

while process.running():
    ...

result = process.wait()
```

<a name="process-ids-and-signals"></a>
### Process IDs and Signals

The `id` method returns the process ID the operating system gave the running process. `signal` sends it a signal, and `stop` asks it to end, then kills it if it has not ended after the given number of seconds:

```python
import signal

process = Process.start('bash import.sh')

process.id()

process.signal(signal.SIGTERM)

process.stop(timeout=5)
```

<a name="asynchronous-process-output"></a>
### Asynchronous Process Output

While a process runs, `output` and `errorOutput` return everything written so far, and `latestOutput` and `latestErrorOutput` return what was written since you last asked:

```python
process = Process.timeout(120).start('bash import.sh')

while process.running():
    print(process.latestOutput(), end='')
    print(process.latestErrorOutput(), end='')

    Sleep.for_(1).second()
```

`start` and `wait` accept the same output function as `run`.

<a name="concurrent-processes"></a>
## Concurrent Processes

A pool runs several processes at the same time. Describe them in a function that receives the pool, start the pool, and wait for the results:

```python
pool = Process.pool(lambda pool: [
    pool.path(base_path('first')).command('bash import-1.sh'),
    pool.path(base_path('second')).command('bash import-2.sh'),
    pool.path(base_path('third')).command('bash import-3.sh'),
]).start()

while pool.running():
    ...

results = pool.wait()

results[0].output()
```

When you only want the results, `concurrently` starts the pool and waits in one call:

```python
first, second, third = Process.concurrently(lambda pool: [
    pool.path(base_path('first')).command('ls -la'),
    pool.path(base_path('second')).command('ls -la'),
    pool.path(base_path('third')).command('ls -la'),
])

first.output()
```

<a name="naming-pool-processes"></a>
### Naming Pool Processes

Results read better by name than by number. `as_` names a process (`as` is a Python keyword, so the method has an underscore), and the name is the result's key:

```python
results = Process.concurrently(lambda pool: [
    pool.as_('first').command('bash import-1.sh'),
    pool.as_('second').command('bash import-2.sh'),
])

results['first'].output()
```

<a name="testing"></a>
## Testing

<a name="faking-processes"></a>
### Faking Processes

Call `Process.fake()` in a test and no real process runs. Every command "succeeds" with no output:

```python
from venom import Process


def test_the_import_runs(client):
    Process.fake()

    client.get('/import').assertOk()

    Process.assertRan('bash import.sh')
```

To choose what each command answers, give `fake` a dictionary of command patterns. `*` matches anything. A value may be a string (the output), an exit code, a result made with `Process.result`, or a function that receives the pending process:

```python
Process.fake({
    'git log*': 'a1b2c3 First commit',
    'bash import.sh': Process.result(output='Imported 20 rows', exitCode=0),
    'bash broken.sh': Process.result(errorOutput='No such file', exitCode=1),
    '*': '',
})
```

<a name="available-assertions"></a>
### Available Assertions

Each assertion takes a command, or a pattern in which `*` matches anything:

```python
Process.assertRan('ls -la')

Process.assertRan('bash import*')

Process.assertRanTimes('ls -la', times=3)

Process.assertDidntRun('rm -rf *')

Process.assertNothingRan()
```

<a name="preventing-stray-processes"></a>
### Preventing Stray Processes

To be sure a test starts no real process at all, call `preventStrayProcesses`. A command with no fake then raises an error instead of running:

```python
Process.preventStrayProcesses()

Process.fake({
    'ls *': 'Test output...',
})

Process.run('ls -la')         # the fake answers

Process.run('bash import.sh') # raises: no fake matches
```
