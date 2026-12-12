# Prompts

- [Introduction](#introduction)
- [Available Prompts](#available-prompts)
    - [Text](#text)
    - [Textarea](#textarea)
    - [Password](#password)
    - [Confirm](#confirm)
    - [Select](#select)
    - [Multi-select](#multiselect)
    - [Suggest](#suggest)
    - [Search](#search)
    - [Multi-search](#multisearch)
    - [Pause](#pause)
- [Validation](#validation)
    - [Required Values](#required-values)
    - [Transforming the Answer](#transforming-the-answer)
- [Forms](#forms)
- [Informational Messages](#informational-messages)
- [Tables](#tables)
- [Spin](#spin)
- [Progress Bars](#progress-bars)
- [Keys](#keys)
- [Terminals That Cannot Draw Prompts](#fallbacks)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Venom's prompts give your command-line applications friendly forms: a placeholder in a text field, a list you move through with the arrow keys, a search that looks things up as you type, validation that explains what is wrong and asks again.

The prompts are functions of the `venom.prompts` module, which you may call from anywhere: a command, a closure command, a seeder or a plain script.

```python
from venom.prompts import multiselect, text

name = text('What is your name?')
roles = multiselect('Which roles should the user have?', ['admin', 'editor', 'viewer'])
```

Inside a [command](/docs/{{version}}/console), every prompt that asks for input is also a method:

```python
from venom import Command, public


class CreateUser(Command):
    signature = 'user:create'

    @public
    def handle(this):
        name = this.text('What is your name?', required=True)
        role = this.select('Which role should the user have?', ['admin', 'editor', 'viewer'])
        this.info(f'{name} is now a {role}.')
```

The methods are `text`, `textarea`, `password`, `select`, `multiselect`, `suggest`, `search`, `multisearch`, `pause` and `spin`. They take the same arguments as the functions and write to the command's own output.

> [!NOTE]
> Laravel Prompts is a separate package of functions in the `Laravel\Prompts` namespace. In Venom they ship with the framework, in `venom.prompts`. The older command methods `ask`, `secret`, `confirm`, `choice` and `anticipate` are still there and are described in the [console documentation](/docs/{{version}}/console#prompting-for-input).

<a name="available-prompts"></a>
## Available Prompts

<a name="text"></a>
### Text

The `text` function asks a question, accepts one line of input and returns it:

```python
from venom.prompts import text

name = text('What is your name?')
```

You may add a placeholder, a default value and a hint. The placeholder is shown until something is typed. The default is what you get when the user presses Enter straight away. The hint is a line of help under the prompt:

```python
name = text(
    'What is your name?',
    placeholder='E.g. Ada Lovelace',
    default='Ada',
    hint='This will be displayed on your profile.',
)
```

<a name="textarea"></a>
### Textarea

The `textarea` function accepts several lines. Enter starts a new line and Ctrl+D submits:

```python
from venom.prompts import textarea

story = textarea('Tell me a story.', placeholder='This is a story about...', rows=8)
```

It takes `placeholder`, `default`, `required`, `validate`, `hint` and `transform` like `text`, and `rows`, the number of lines kept on screen (5 unless you say otherwise).

<a name="password"></a>
### Password

The `password` function is like `text`, but what is typed is never shown. Each character is drawn as a `*`:

```python
from venom.prompts import password

secret = password('What is your password?', hint='At least eight characters.')
```

<a name="confirm"></a>
### Confirm

The `confirm` function asks a yes or no question and returns `True` or `False`. The arrow keys, or `y` and `n`, switch between the two answers:

```python
from venom.prompts import confirm

confirmed = confirm('Do you accept the terms?')
```

"Yes" is selected to begin with. Pass `default=False` to start on "No", and `yes` and `no` to change the wording:

```python
confirmed = confirm(
    'Do you accept the terms?',
    default=False,
    yes='I accept',
    no='I decline',
    hint='The terms must be accepted to continue.',
)
```

To insist on "Yes", pass `required`. A string is used as the message:

```python
confirmed = confirm('Do you accept the terms?', required='You must accept the terms to continue.')
```

> [!NOTE]
> A command already has a `confirm` method: the plain `y/N` question from venom-console, which answers `False` by default. It is unchanged. For the prompt described here, import the function.

<a name="select"></a>
### Select

The `select` function lets the user pick one option from a list with the arrow keys:

```python
from venom.prompts import select

role = select('What role should the user have?', ['Member', 'Contributor', 'Owner'])
```

It returns the chosen option. Pass a dictionary to show one thing and get another back: the keys are returned, the values are shown.

```python
role = select(
    'What role should the user have?',
    {'member': 'Member', 'contributor': 'Contributor', 'owner': 'Owner'},
    default='owner',
    hint='The role may be changed at any time.',
)
```

`default` is the option (or key) highlighted to begin with; without it the first one is. Five options are shown at a time and the list scrolls as you move. Change that with `scroll`:

```python
role = select('Which category would you like to assign?', categories, scroll=10)
```

<a name="multiselect"></a>
### Multi-select

The `multiselect` function lets the user pick any number of options. The arrow keys move, the space bar selects and Enter confirms:

```python
from venom.prompts import multiselect

permissions = multiselect('What permissions should be assigned?', ['Read', 'Create', 'Update', 'Delete'])
```

It returns a list, in the order of the options. As with `select`, a dictionary returns its keys. `default` is the list of options selected to begin with:

```python
permissions = multiselect(
    'What permissions should be assigned?',
    {'read': 'Read', 'create': 'Create', 'update': 'Update', 'delete': 'Delete'},
    default=['read', 'create'],
    hint='Permissions may be updated at any time.',
    scroll=10,
)
```

The user may select nothing at all, and you get an empty list. Pass `required` to ask for at least one:

```python
categories = multiselect('What categories should be assigned?', categories, required='You must select at least one category.')
```

Ctrl+A selects every option, or clears them when every one is already selected.

<a name="suggest"></a>
### Suggest

The `suggest` function is a text prompt that offers completions. The user may still type anything:

```python
from venom.prompts import suggest

name = suggest('What is your name?', ['Taylor', 'Dayle'])
```

The suggestions that start with what was typed are listed under the prompt. The down and up arrows highlight one, Enter accepts the highlighted suggestion, and Tab copies it into the field so the user can keep typing.

Instead of a list you may pass a callable. It receives what has been typed so far and returns the suggestions:

```python
name = suggest(
    'What is your name?',
    lambda typed: User.where('name', 'like', f'{typed}%').pluck('name').all(),
    placeholder='E.g. Taylor',
)
```

`suggest` also takes `default`, `scroll`, `required`, `validate`, `hint` and `transform`.

<a name="search"></a>
### Search

When there are too many options to list, the `search` function lets the user type to narrow them down, then pick one with the arrow keys:

```python
from venom.prompts import search

userId = search(
    'Search for the user that should receive the mail',
    lambda typed: User.where('name', 'like', f'%{typed}%').pluck('name', 'id').all() if typed else {},
)
```

The callable receives what has been typed and returns the results. A dictionary returns the key of the chosen result and shows its value; a list returns the chosen item itself. The first result is highlighted, so Enter picks it.

`search` takes `placeholder`, `scroll`, `validate`, `hint` and `transform` as well. A result is required: pressing Enter with nothing to pick shows "Required." and waits. With `required=False` the prompt may be left empty, and it returns `None`.

<a name="multisearch"></a>
### Multi-search

The `multisearch` function searches the same way and lets the user select several results, across as many searches as it takes:

```python
from venom.prompts import multisearch

userIds = multisearch(
    'Search for the users that should receive the mail',
    lambda typed: User.where('name', 'like', f'%{typed}%').pluck('name', 'id').all() if typed else {},
)
```

Press the down arrow to move into the results and the space bar to select or unselect the highlighted one. Typing again starts a new search; what was selected stays selected and is listed under the prompt. Enter returns the list, which may be empty unless you pass `required`.

<a name="pause"></a>
### Pause

The `pause` function shows a message and waits for the Enter key:

```python
from venom.prompts import pause

pause('Press ENTER to continue.')
```

It returns `True`. Where nobody can press a key (a script, a CI job, a test), the message is printed and the command goes on.

<a name="validation"></a>
## Validation

Every prompt that takes input accepts `validate`: a callable that receives the answer and returns a message when it is wrong, or `None` when it is fine. The message is shown and the prompt asks again:

```python
name = text(
    'What is your name?',
    validate=lambda value: 'The name must be at least 3 characters.' if len(value) < 3 else None,
)
```

For `select` and `search` the callable receives the chosen value, and for `multiselect` and `multisearch` the list.

Instead of a callable you may give [validation rules](/docs/{{version}}/validation). A dictionary names the field, which is how the message refers to it:

```python
email = text('What is your email address?', validate={'email': 'required|email'})
```

A string or a list of rules works too; the message then calls the field "value".

<a name="required-values"></a>
### Required Values

Pass `required=True` when an answer must be given. An empty answer shows "Required." and asks again. Pass a string to use your own message:

```python
name = text('What is your name?', required='Your name is required.')
```

<a name="transforming-the-answer"></a>
### Transforming the Answer

`transform` takes a callable that changes the answer before it is validated and returned:

```python
name = text('What is your name?', transform=lambda value: value.strip().title())
```

<a name="forms"></a>
## Forms

When several prompts belong together, the `form` function collects them and asks them in order:

```python
from venom.prompts import form

responses = (
    form()
    .text('What is your name?', required=True, name='name')
    .password('What is your password?', validate={'password': 'min:8'}, name='password')
    .confirm('Do you accept the terms?')
    .submit()
)
```

`submit` returns a dictionary of the answers. A prompt given a `name` is found under it, any other under its position:

```python
responses['name']
responses[2]    # the confirm, the third prompt
```

Every prompt function is a method of the form, with the same arguments plus `name`. To use an earlier answer, add a step of your own with `add`. It receives the answers so far, and whatever it returns is its answer:

```python
from venom.prompts import form, text

responses = (
    form()
    .text('What is your name?', required=True, name='name')
    .add(lambda responses: text(f"How old are you, {responses['name']}?"), name='age')
    .submit()
)
```

> [!NOTE]
> Laravel's forms let the user go back to an earlier prompt with Ctrl+U. Venom's forms only go forward.

<a name="informational-messages"></a>
## Informational Messages

The `note`, `info`, `warning`, `error` and `alert` functions write a message, each in its own colour:

```python
from venom.prompts import alert, error, info, note, warning

info('Package installed successfully.')
warning('The cache could not be cleared.')
error('The server refused the connection.')
```

`intro` and `outro` set a line apart with space around it, for the first and last words of a command:

```python
from venom.prompts import intro, outro

intro('Create a user')
outro('The user was created.')
```

<a name="tables"></a>
## Tables

The `table` function prints rows under their headings:

```python
from venom.prompts import table

table(['Name', 'Email'], [[user.name, user.email] for user in User.all()])
```

<a name="spin"></a>
## Spin

The `spin` function shows a spinner and a message while a callable runs, and returns what the callable returned:

```python
from venom.prompts import spin

response = spin(lambda: Http.get('https://example.com'), 'Fetching response...')
```

The spinner is removed when the work is done. When the output is not a terminal, the message is printed once and nothing is animated.

<a name="progress-bars"></a>
## Progress Bars

For work with a known number of steps, the `progress` function draws a bar and advances it after each step. It returns what the callable returned for each item:

```python
from venom.prompts import progress

users = progress('Updating users', User.all(), lambda user: this.performTask(user))
```

The steps may be a list (or anything you can loop over) or a number. A callable that takes a second argument is also handed the bar.

Without a callable, `progress` returns the bar for you to drive:

```python
bar = progress('Updating users', len(users))

bar.start()

for user in users:
    this.performTask(user)
    bar.advance()

bar.finish()
```

It is the same [progress bar](/docs/{{version}}/console#progress-bars) a command's `createProgressBar` returns.

<a name="keys"></a>
## Keys

| Key | What it does |
|---|---|
| Up, Down | Move through the options, results or suggestions. `k` and `j` do the same in `select` and `multiselect`. |
| Home, End | Jump to the first or last option of `select` and `multiselect`. |
| Space | Select or unselect the highlighted option in `multiselect` and `multisearch`. |
| Ctrl+A | Select or clear every option in `multiselect`. |
| Left, Right | Switch between yes and no in `confirm`. So do `y` and `n`. |
| Tab | Copy the highlighted suggestion into the field in `suggest`. |
| Backspace | Delete the last character typed. |
| Enter | Confirm. In `textarea`, start a new line. |
| Ctrl+D | Submit a `textarea`. |
| Ctrl+C | Cancel. The command stops with exit code 130. |

> [!NOTE]
> Text is edited at its end: Backspace removes the last character, and the left and right arrows do not move within the text.

<a name="fallbacks"></a>
## Terminals That Cannot Draw Prompts

A prompt is drawn in place only when both the input and the output are a terminal that can read one key at a time. That is the case in Windows Terminal, PowerShell and the Command Prompt on Windows 10 and newer, and in the terminals of macOS and Linux.

Everywhere else (input from a pipe or a file, a CI job, an older console, `TERM=dumb`) the same prompt asks in plain text and reads a typed line, so your commands keep working in scripts:

```shell
What role should the user have?
  [0] Member
  [1] Contributor
  [2] Owner
Choose [0]:
```

- `text`, `password` and `suggest` read one line. An empty line gives the default.
- `textarea` reads lines until an empty one.
- `confirm` reads `y` or `n`.
- `select` reads the number of an option, or its value or label. `multiselect` reads several, separated by commas.
- `search` and `multisearch` read the search text, list what was found and read the choice.

`required` and `validate` work the same way: the message is printed and the question is asked again. When the input ends before a valid answer was given, the command fails with that message instead of waiting forever.

<a name="testing"></a>
## Testing

In a test, `this.artisan(...)` answers the prompts of the command it runs, whether the command calls the methods or the functions. See [console tests](/docs/{{version}}/console-tests#prompt-expectations):

```python
this.artisan('user:create') \
    .expectsQuestion('What is your name?', 'Ada') \
    .expectsChoice('Which role should the user have?', 'editor', ['admin', 'editor', 'viewer']) \
    .assertExitCode(0)
```

To test the keys themselves, `Prompt.fake` presses them. See [faking the keyboard](/docs/{{version}}/console-tests#faking-the-keyboard).
