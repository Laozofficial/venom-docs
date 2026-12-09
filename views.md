# Views

- [Introduction](#introduction)
    - [Fang Is the Template Engine](#blade-is-the-template-engine)
- [Creating and Rendering Views](#creating-and-rendering-views)
    - [Nested View Directories](#nested-view-directories)
    - [File Extensions](#file-extensions)
    - [Determining if a View Exists](#determining-if-a-view-exists)
    - [Returning a View With a Status Code](#returning-a-view-with-a-status-code)
    - [View Routes](#view-routes)
- [Passing Data to Views](#passing-data-to-views)
    - [The with_ Method](#the-with-method)
    - [Variables Every View Receives](#variables-every-view-receives)
    - [Sharing Data With All Views](#sharing-data-with-all-views)
    - [Helpers Available in Every View](#helpers-available-in-every-view)
- [Rendering a View to a String](#rendering-a-view-to-a-string)
- [Optimizing Views](#optimizing-views)
    - [Where Compiled Views Live](#where-compiled-views-live)
    - [Caching Every View Ahead of Time](#caching-every-view-ahead-of-time)
    - [Clearing Compiled Views](#clearing-compiled-views)

<a name="introduction"></a>
## Introduction

Returning whole HTML documents from your routes and controllers would be impractical. Views keep your HTML in their own files, separate from your controller and application logic. Views live in the `resources/views` directory. A simple view looks like this:

```fang
<!-- View stored in resources/views/greeting.fang.html -->

<html>
    <body>
        <h1>Hello, {{ $name }}</h1>
    </body>
</html>
```

Since this view is stored at `resources/views/greeting.fang.html`, you return it with the global `view` helper:

```python
from venom import Route, view

Route.get('/', lambda: view('greeting', {'name': 'James'}))
```

> [!NOTE]
> Want to know more about writing templates? Read the full [Fang documentation](/docs/{{version}}/fang) to get started.

<a name="blade-is-the-template-engine"></a>
### Fang Is the Template Engine

Venom views are written in [Fang](/docs/{{version}}/fang), Laravel's template language, compiled to Python by the `venom-fang` package. Fang is Venom's only template engine, by design: it ships with the framework as a hard dependency, and there is no contract for plugging in another engine. A beginner learns one template language, and every Laravel tutorial about templates still applies.

> [!NOTE]
> Laravel apps often pair Fang with a frontend framework through Inertia or Livewire. Venom has neither. Your views are server-rendered Fang, and you can still add any JavaScript you like to them.

<a name="creating-and-rendering-views"></a>
## Creating and Rendering Views

You create a view by placing a file with the `.fang.html` extension in the `resources/views` directory, or by running the `make:view` command:

```shell
venom make:view greeting
```

The command writes `resources/views/greeting.fang.html` with a small starting document. It refuses to overwrite an existing view unless you pass `--force`:

```shell
venom make:view greeting --force
```

Once you have a view, return it from a route or controller with the `view` helper. The first argument is the view's name, the second is a dict of data the view receives:

```python
from venom import Route, view

Route.get('/', lambda: view('greeting', {'name': 'James'}))
```

In a controller, the action returns the view the same way:

```python
from venom import Controller, public, view
from app.Models import Post


class PostController(Controller):
    @public
    def index(this):
        posts = Post.latest().paginate(5)

        return view('posts.index', {'posts': posts})
```

`view()` returns a `View` object. It renders lazily: nothing is compiled or rendered until Venom turns it into a response, or until you call `render()` or `str()` on it.

<a name="nested-view-directories"></a>
### Nested View Directories

Views may be nested in subdirectories of `resources/views`. Use "dot" notation to reference them. If your view lives at `resources/views/admin/profile.fang.html`, you return it like so:

```python
return view('admin.profile', {'user': user})
```

The same dotted name works with `make:view`, which creates the folders it needs:

```shell
venom make:view admin.profile
```

> [!WARNING]
> View directory names should not contain the `.` character, because every dot in a view name is read as a folder separator.

<a name="file-extensions"></a>
### File Extensions

Venom looks for each view name with these extensions, in this order:

<div class="content-list" markdown="1">

- `.fang.html` (the one generators write, and the one editors highlight as HTML)
- `.html`

</div>

The first file that exists wins. Both are compiled as Fang.

> [!NOTE]
> Since venom-fang 0.0.3, `.fang.php` files are no longer found. Rename a template copied from a Laravel project (`welcome.blade.php`) to `welcome.fang.html`.

<a name="determining-if-a-view-exists"></a>
### Determining if a View Exists

To find out whether a view exists, call `exists` on the `Fang` factory. It returns `True` when a file for the name is found:

```python
from venom import Fang

if Fang.exists('admin.profile'):
    # ...
```

The `venom.view` module also offers two small functions: `viewExists(name)` returns the same answer, and `viewPath(name)` returns the `Path` of the file a name resolves to (it raises `FileNotFoundError` when there is none):

```python
from venom.view import viewExists, viewPath

if viewExists('emails.welcome'):
    path = viewPath('emails.welcome')  # .../resources/views/emails/welcome.fang.html
```

When you render a view that does not exist, the error names the file Venom looked for, the folders it searched, and the command that creates it.

<a name="returning-a-view-with-a-status-code"></a>
### Returning a View With a Status Code

A view answers with status 200 by default. To send another status, return the view and the status together as a tuple:

```python
return view('errors.gone'), 410
```

Or ask the `View` for a response with `toResponse`, which also accepts headers:

```python
return view('reports.show', {'report': report}).toResponse(200, {'Cache-Control': 'no-store'})
```

The `response()` factory has a `view` method too, for the same thing written the Laravel way:

```python
from venom import response

return response().view('hello', {'name': 'Ada'}, 200)
```

<a name="view-routes"></a>
### View Routes

If a route only needs to return a view, use `Route.view`. It takes the URI, the view name, and an optional dict of data:

```python
from venom import Route

Route.view('/welcome', 'welcome')

Route.view('/welcome', 'welcome', {'name': 'Taylor'})
```

<a name="passing-data-to-views"></a>
## Passing Data to Views

As you saw above, you pass a dict of data to `view()`, and every key becomes a variable in the template:

```python
return view('greetings', {'name': 'Victoria'})
```

```fang
<p>Hello, {{ $name }}</p>
```

The values can be anything: strings, numbers, lists, dicts, models, collections, or your own objects. In a template, `$user.name` (or the Laravel spelling `$user->name`) reads an attribute from an object or a key from a dict, so a view never cares which one it was given.

> [!NOTE]
> In Laravel you write `['name' => 'Victoria']`; in Venom the data is a Python dict, `{'name': 'Victoria'}`. Inside the template, Fang keeps the `$` so tutorials paste in unchanged.

<a name="the-with-method"></a>
### The with_ Method

Instead of passing the whole dict at once, you may chain `with_` to add data one piece at a time. `with_` returns the view, so calls chain:

```python
return view('greeting').with_('name', 'Victoria').with_('occupation', 'Astronaut')
```

`with_` also accepts a dict:

```python
return view('greeting').with_({'name': 'Victoria', 'occupation': 'Astronaut'})
```

> [!NOTE]
> The method is `with_`, with a trailing underscore, because `with` is a reserved word in Python. Venom uses the same rule everywhere a Laravel name collides with a keyword.

<a name="variables-every-view-receives"></a>
### Variables Every View Receives

The `view` helper adds two variables to every view, before your own data (so your data can replace them):

<div class="content-list" markdown="1">

- `$appName`: the value of `config('app.name')`.
- `$errors`: a `MessageBag` holding the validation errors flashed to the session by the previous request, or an empty bag. See [displaying the validation errors](/docs/{{version}}/validation#quick-displaying-the-validation-errors).

</div>

```fang
<title>@yield('title') | {{ $appName }}</title>

@if ($errors->any())
    <div class="alert">Please fix the errors below.</div>
@endif
```

<a name="sharing-data-with-all-views"></a>
### Sharing Data With All Views

Sometimes you need data in every view your application renders. Call `share` on the `Fang` factory, usually from a service provider's `boot` method:

```python
from venom import Fang, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def register(this):
        pass

    @public
    def boot(this):
        Fang.share('key', 'value')
```

`share` also takes a dict, to share several values at once:

```python
Fang.share({
    'companyName': 'Acme Ltd',
    'supportEmail': 'help@acme.test',
})
```

Shared data is available in every view, include and component. Data passed to `view()` takes precedence over shared data with the same name.

<a name="helpers-available-in-every-view"></a>
### Helpers Available in Every View

Venom shares the helpers templates need most, so you can call them in any view without passing them in:

| Name | What it does |
| --- | --- |
| `route(name, params)` | The URL of a named route. |
| `url(path)` | A full URL for a path under `APP_URL`. |
| `old(key, default)` | The input flashed from the previous request. |
| `session(key, default)` | Reads the session. |
| `auth()` | The request's authentication: `auth().user()`, `auth().check()`. |
| `csrf_token()` | The session's CSRF token. |
| `csrf_field()` | The hidden `_token` input, as a string. |
| `method_field(method)` | The hidden `_method` input, as a string. |
| `config(key, default)` | Reads configuration. |
| `__(key, replace)`, `trans(...)`, `trans_choice(...)` | [Translations](/docs/{{version}}/localization). |
| `class_basename(value)` | A class name without its module. |

```fang
<a href="{{ route('posts.show', ['post' => $post->id]) }}">{{ $post->title }}</a>

<input name="email" value="{{ old('email') }}">

<p>{{ __('messages.welcome', ['name' => auth()->user()->name]) }}</p>
```

> [!WARNING]
> `csrf_field()` and `method_field()` return plain strings, so `{{ csrf_field() }}` escapes them and prints the HTML as text. In a template, use the `@csrf` and `@method` directives instead, or print them raw with `{!! csrf_field() !!}`.

A form that should reach a `PUT`, `PATCH` or `DELETE` route posts with `@method`, which Venom reads to route the request. This is [form method spoofing](/docs/{{version}}/routing#form-method-spoofing):

```fang
<form method="POST" action="{{ route('posts.update', ['post' => $post->id]) }}">
    @csrf
    @method('PUT')
    <button>Save</button>
</form>
```

<a name="rendering-a-view-to-a-string"></a>
## Rendering a View to a String

A `View` renders to a string with `render()`, or with Python's `str()`:

```python
html = view('emails.invoice', {'invoice': invoice}).render()

html = str(view('emails.invoice', {'invoice': invoice}))
```

You may also check whether the rendered output contains some text, which is handy in tests:

```python
assert 'Invoice #1001' in view('emails.invoice', {'invoice': invoice})
```

To render a Fang string that is not stored in a file, use `Fang.renderString`:

```python
from venom import Fang

html = Fang.renderString('Hello, {{ $name }}!', {'name': 'Ada'})
```

See [rendering inline Fang templates](/docs/{{version}}/fang#rendering-inline-blade-templates) for more.

<a name="optimizing-views"></a>
## Optimizing Views

Fang templates are compiled to Python the first time they are rendered. Venom keeps the compiled code in memory and checks the template's modification time on every render, so an edited view is recompiled on the next request, and an unchanged one is not compiled again for as long as the process runs.

<a name="where-compiled-views-live"></a>
### Where Compiled Views Live

When the `storage/framework` folder exists, Venom also writes the compiled Python of each view to `storage/framework/views`, one file per template, with the template's path on the first line. You never edit these files. They are there so you can see exactly what a template compiled to.

<a name="caching-every-view-ahead-of-time"></a>
### Caching Every View Ahead of Time

The `view:cache` command compiles every `.fang.html` file in your view folders and writes each one to `storage/framework/views`:

```shell
venom view:cache
```

Running it in your deployment script is a quick way to find a template that no longer compiles (an unclosed `@if`, a mismatched `@endforeach`) before a visitor does: the command stops with the error, naming the view and the line.

> [!NOTE]
> The running application compiles views in memory and does not read the files in `storage/framework/views` back, so `view:cache` does not make the first request after a deploy faster.

<a name="clearing-compiled-views"></a>
### Clearing Compiled Views

Use the `view:clear` command to delete the compiled files in `storage/framework/views`:

```shell
venom view:clear
```
