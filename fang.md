# Fang Templates

- [Introduction](#introduction)
    - [How Fang Expressions Differ in Venom](#how-blade-expressions-differ-in-venom)
- [Displaying Data](#displaying-data)
    - [HTML Entity Encoding](#html-entity-encoding)
    - [Displaying Unescaped Data](#displaying-unescaped-data)
    - [Writing Expressions](#writing-expressions)
    - [Fang and JavaScript Frameworks](#blade-and-javascript-frameworks)
    - [Rendering JSON](#rendering-json)
- [Fang Directives](#blade-directives)
    - [If Statements](#if-statements)
    - [Switch Statements](#switch-statements)
    - [Loops](#loops)
    - [The Loop Variable](#the-loop-variable)
    - [Conditional Classes and Styles](#conditional-classes)
    - [Additional Attributes](#additional-attributes)
    - [Including Subviews](#including-subviews)
    - [The @once Directive](#the-once-directive)
    - [Raw Python](#raw-python)
    - [Comments](#comments)
    - [Debugging](#debugging)
- [Components](#components)
    - [Creating Components](#creating-components)
    - [Rendering Components](#rendering-components)
    - [Index Components](#index-components)
    - [Dynamic Components](#dynamic-components)
    - [Passing Data to Components](#passing-data-to-components)
    - [Data Properties and Attributes](#data-properties-attributes)
    - [Component Attributes](#component-attributes)
    - [Slots](#slots)
    - [Accessing Parent Data](#accessing-parent-data)
    - [The @component Directive](#the-component-directive)
- [Building Layouts](#building-layouts)
    - [Layouts Using Components](#layouts-using-components)
    - [Layouts Using Template Inheritance](#layouts-using-template-inheritance)
- [Forms](#forms)
    - [CSRF Field](#csrf-field)
    - [Method Field](#method-field)
    - [Validation Errors](#validation-errors)
- [Stacks](#stacks)
- [Extending Fang](#extending-blade)
    - [Custom Directives](#custom-directives)
    - [Custom If Statements](#custom-if-statements)
- [Rendering Inline Fang Templates](#rendering-inline-blade-templates)
- [Template Errors](#template-errors)
- [Using Fang Outside Venom](#using-blade-outside-venom)

<a name="introduction"></a>
## Introduction

Fang is the templating engine included with Venom. It is Laravel's Blade, compiled to Python by the `venom-fang` package, and it is Venom's only template engine, by design. Fang does not restrict you from using plain Python in your templates: each template is compiled into Python code and cached until it is modified, so Fang adds no overhead to your application.

Fang template files use the `.fang.html` file extension and are stored in the `resources/views` directory. You return them from routes or controllers with the global `view` helper, passing the data the template displays as the second argument:

```python
from venom import Route, view

Route.get('/', lambda: view('greeting', {'name': 'Finn'}))
```

Fang templates use the `.fang.html` extension, and a plain `.html` file is found too. A Blade file copied from a Laravel project needs renaming from `.blade.php` (or `.fang.php`) to `.fang.html`: since venom-fang 0.0.3, `.fang.php` files are no longer found. See the [views documentation](/docs/{{version}}/views) for how views are found and rendered.

<a name="how-blade-expressions-differ-in-venom"></a>
### How Fang Expressions Differ in Venom

In Laravel, the code inside `{{ }}` and inside a directive's parentheses is PHP. In Venom it is Python, with Laravel's spelling translated where the two differ. Variables keep their `$`, so templates and tutorials written for Laravel paste in unchanged:

| You write | It means |
| --- | --- |
| `$post->title` or `$post.title` | The `title` attribute of `post`, or its `title` key when `post` is a dict. |
| `$post->author->name` | A chain of attributes or keys. |
| `$user['name']`, `$items[0]` | Indexing, as in Python. |
| `$post->excerpt()` | A method call. |
| `&&`, `\|\|`, `!` | `and`, `or`, `not` (Python's words work too). |
| `true`, `false`, `null` | `True`, `False`, `None`. |
| `$name ?? 'Guest'` | The first value that exists and is not `None`. |
| `$a ? 'yes' : 'no'`, `$a ?: 'fallback'` | PHP's ternary and short ternary. |
| `'Edit ' . $post->title` | PHP's string concatenation. |
| `['key' => $value]` | A dict. `[1, 2, 3]` stays a list. |
| `count($items)`, `strlen($name)` | `len(...)`. |
| `isset($x)`, `empty($x)` | Whether a value is not `None`, whether it is falsy. |

> [!NOTE]
> Anything else is ordinary Python: `len($items)`, `$name.upper()`, `1 in $ids`, `range(5)`, and `lambda` all work. PHP's nullsafe operator `?->` and PHP closures (`fn($x) => ...`) do not; use `??` and `lambda` instead.

A variable whose name is a Python keyword, such as `$class`, is renamed `class_` on both sides, so you can still pass `{'class': ...}` from your controller and print `{{ $class }}` in the template.

<a name="displaying-data"></a>
## Displaying Data

You display data passed to your Fang views by wrapping the variable in curly braces. Given this route:

```python
Route.view('/', 'welcome', {'name': 'Samantha'})
```

You display the contents of the `name` variable like so:

```fang
Hello, {{ $name }}.
```

You are not limited to displaying the contents of the variables passed to the view. You may echo the result of any expression, including function calls and the helpers Venom shares with every view:

```fang
There are {{ count($posts) }} posts by {{ auth()->user()->name }}.

Today is {{ $today->strftime('%A') }}.
```

A value of `None` prints nothing, and `True` and `False` print `true` and `false`.

<a name="html-entity-encoding"></a>
### HTML Entity Encoding

Fang's `{{ }}` echo statements are escaped automatically to prevent XSS attacks: `<`, `>`, `&`, `"` and `'` become HTML entities.

```fang
{{-- With $comment = '<script>alert(1)</script>' --}}

{{ $comment }}  {{-- &lt;script&gt;alert(1)&lt;/script&gt; --}}
```

Values that are already HTML are not escaped twice. Anything with an `__html__` method is printed as it is: the `$slot` of a component, a component's `$attributes`, a rendered `View`, and `HtmlString` from `fang`:

```python
from fang import HtmlString

return view('page', {'badge': HtmlString('<span class="badge">New</span>')})
```

<a name="displaying-unescaped-data"></a>
### Displaying Unescaped Data

If you need to print a value without escaping it, use the `{!! !!}` syntax:

```fang
Hello, {!! $name !!}.
```

> [!WARNING]
> Be very careful when echoing content supplied by the users of your application. Use the escaped double curly brace syntax for user data.

<a name="writing-expressions"></a>
### Writing Expressions

Everything from the table in the [introduction](#how-blade-expressions-differ-in-venom) works inside echoes and directives. A few examples:

```fang
{{-- Attributes and keys, the Laravel way or the short way --}}
{{ $post->author->name }}
{{ $post.author.name }}

{{-- Defaults --}}
{{ $user->nickname ?? $user->name ?? 'Anonymous' }}

{{-- Ternaries --}}
{{ $post->published ? 'Live' : 'Draft' }}
{{ $user->bio ?: 'No bio yet.' }}

{{-- String concatenation --}}
{{ 'Page ' . $page . ' of ' . $pages }}

{{-- Python methods --}}
{{ $post->created_at->strftime('%d %b %Y') }}
{{ $name.upper() }}
```

`??` swallows what would otherwise be an error: a variable that was never passed, a missing attribute or key, or a chain that hits `None`. So `{{ $user->name ?? 'Guest' }}` prints `Guest` when `$user` is `None` or was not passed at all.

A dot glued to names on both sides reads an attribute (`$post.title`). A dot with a space on either side, or followed by a variable or a string, joins strings (`$first . ' ' . $last`, `$first.' '.$last`). Numbers such as `1.5` are left alone.

<a name="blade-and-javascript-frameworks"></a>
### Fang and JavaScript Frameworks

Many JavaScript frameworks also use curly braces to mark an expression in the browser. Put an `@` in front of the braces to tell Fang to leave them untouched:

```fang
<h1>Laravel</h1>

Hello, @{{ name }}.
```

Fang removes the `@` and leaves `{{ name }}` for your JavaScript framework.

<a name="the-at-verbatim-directive"></a>
#### The @verbatim Directive

If you are displaying JavaScript variables in a large part of your template, wrap the HTML in the `@verbatim` directive so you do not have to prefix each echo statement with `@`. Nothing between `@verbatim` and `@endverbatim` is compiled, including directives:

```fang
@verbatim
    <div class="container">
        Hello, {{ name }}.
    </div>
@endverbatim
```

> [!NOTE]
> An `@` followed by a word that is not a Fang directive is left as it is, so email addresses (`ada@example.com`) and CSS rules (`@media`) need no escaping. Laravel's `@@if` escape for printing a directive literally is not supported; wrap such text in `@verbatim`.

<a name="rendering-json"></a>
### Rendering JSON

Sometimes you pass a value to your view intending to render it as JSON for a JavaScript variable. Use the `@json` directive:

```fang
<script>
    var app = @json($data);
</script>
```

Objects with a `toDict()` method, such as models and collections, are converted first, and values JSON cannot represent (dates, for instance) are printed as strings. The characters `<`, `>`, `&` and `'` are written as unicode escapes, so a value that contains `</script>` cannot end the tag. Keyword arguments go to Python's `json.dumps`:

```fang
<script>
    var config = @json($config, indent=2);
</script>
```

> [!NOTE]
> `@json` is for `<script>` tags. Its double quotes would end an HTML attribute, so use [`@js`](#the-js-directive) there.

<a name="the-js-directive"></a>
#### The @js Directive

`@js` writes a value as a JavaScript expression that is safe wherever you put it, inside a `<script>` tag or inside an HTML attribute:

```fang
<script>
    const user = @js($user);
    const greeting = @js($greeting);
</script>

<div x-data="{ open: @js($isOpen) }">
```

Text becomes a quoted string, numbers and booleans their JavaScript literals, `None` becomes `null`, and dicts, lists and objects with `toDict()` become `JSON.parse('...')`. The characters that could close the tag or the attribute (`<`, `>`, `&` and both quotes) are written as unicode escapes.

<a name="blade-directives"></a>
## Fang Directives

In addition to echoing data, Fang provides convenient shortcuts for common Python control structures, such as conditional statements and loops. They read the same as their Laravel counterparts.

<a name="if-statements"></a>
### If Statements

You construct `if` statements with the `@if`, `@elseif`, `@else`, and `@endif` directives:

```fang
@if (count($records) == 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

> [!NOTE]
> PHP's `===` and `!==` are not translated. Write `==` and `!=`, as in Python. `@elif` is accepted as another name for `@elseif`.

For convenience, Fang also provides an `@unless` directive:

```fang
@unless ($user->isAdmin)
    You are not an administrator.
@endunless
```

In addition to the conditional directives already discussed, the `@isset` and `@empty` directives are convenient shortcuts. A variable that was never passed to the view counts as not set, instead of raising an error:

```fang
@isset($records)
    {{-- $records is defined and is not None... --}}
@endisset

@empty($records)
    {{-- $records is "empty"... --}}
@endempty
```

`@isset` accepts several values and is true only when all of them are set:

```fang
@isset($user, $team)
    {{ $user->name }} is on {{ $team->name }}.
@endisset
```

`@empty` is true for anything Python considers falsy: `None`, `''`, `0`, `[]`, `{}`, and a missing variable.

<a name="authentication-directives"></a>
#### Authentication Directives

The `@auth` and `@guest` directives quickly determine whether the current user is [authenticated](/docs/{{version}}/authentication) or is a guest:

```fang
@auth
    {{-- The user is authenticated... --}}
@endauth

@guest
    {{-- The user is not authenticated... --}}
@endguest
```

Both may be followed by `@else`:

```fang
@auth
    <a href="{{ route('dashboard') }}">Dashboard</a>
@else
    <a href="{{ route('login') }}">Log in</a>
@endauth
```

> [!NOTE]
> Laravel's `@auth('admin')` checks a specific guard. Venom accepts the argument, but the check always looks at the user of the request's default guard.

<a name="session-directives"></a>
#### Session Directives

The `@session` directive checks whether a [session](/docs/{{version}}/session) value exists. If it does, the content between `@session` and `@endsession` is shown, and the value is there as `$value`:

```fang
@session('status')
    <div class="alert alert-success">
        {{ $value }}
    </div>
@endsession
```

It is the short way to show a message flashed by `redirect().with_('status', 'Profile saved.')`.

<a name="environment-directives"></a>
#### Environment Directives

You may check if the application is running in the production environment with the `@production` directive:

```fang
@production
    {{-- Production specific content... --}}
@endproduction
```

Or, you may determine if the application is running in a specific environment with the `@env` directive. The environment is the value of `config('app.env')`:

```fang
@env('staging')
    {{-- The application is running in "staging"... --}}
@endenv

@env(['staging', 'production'])
    {{-- The application is running in "staging" or "production"... --}}
@endenv
```

`@env` also takes several names directly: `@env('local', 'testing')`.

<a name="section-directives"></a>
#### Section Directives

You may determine if a template inheritance section has content using the `@hasSection` directive. Unlike Laravel, it is closed with `@endif`:

```fang
@hasSection('navigation')
    <div class="pull-right">
        @yield('navigation')
    </div>

    <div class="clearfix"></div>
@endif
```

You may use the `@sectionMissing` directive to determine if a section does not have content:

```fang
@sectionMissing('navigation')
    <div class="pull-right">
        @include('default-navigation')
    </div>
@endif
```

<a name="switch-statements"></a>
### Switch Statements

Switch statements can be constructed using the `@switch`, `@case`, `@break`, `@default` and `@endswitch` directives:

```fang
@switch($i)
    @case(1)
        First case...
        @break

    @case(2)
        Second case...
        @break

    @default
        Default case...
@endswitch
```

Each `@case` compares the value with `==`. Cases never fall through to the next one, so `@break` inside a switch is optional; it is accepted so Laravel templates paste in unchanged.

<a name="loops"></a>
### Loops

In addition to conditional statements, Fang provides simple directives for working with loops:

```fang
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor

@foreach ($users as $user)
    <p>This is user {{ $user->id }}</p>
@endforeach

@forelse ($users as $user)
    <li>{{ $user->name }}</li>
@empty
    <p>No users</p>
@endforelse

@while ($attempts < 3)
    <p>Attempt {{ $attempts }}</p>
    @php($attempts += 1)
@endwhile
```

The PHP-style `@for` understands `$i++`, `$i--`, `$i += 2` and the other compound assignments. It also accepts Python's own form:

```fang
@for ($i in range(1, 11))
    {{ $i }}
@endfor
```

`@foreach` takes `$key => $value` too. For a dict the key is the dict key; for a list it is the position:

```fang
@foreach ($prices as $product => $price)
    <li>{{ $product }}: {{ $price }}</li>
@endforeach
```

Looping over `None` runs no iterations, so `@forelse` shows its `@empty` branch for `None` as well as for an empty list.

When using loops you may skip the current iteration or end the loop using the `@continue` and `@break` directives:

```fang
@foreach ($users as $user)
    @if ($user->type == 1)
        @continue
    @endif

    <li>{{ $user->name }}</li>

    @if ($user->number == 5)
        @break
    @endif
@endforeach
```

You may also include the continuation or break condition within the directive declaration:

```fang
@foreach ($users as $user)
    @continue($user->type == 1)

    <li>{{ $user->name }}</li>

    @break($user->number == 5)
@endforeach
```

<a name="the-loop-variable"></a>
### The Loop Variable

While iterating through a `@foreach` or `@forelse` loop, a `$loop` variable is available inside your loop. It gives you access to useful bits of information such as the current loop index and whether this is the first or last iteration:

```fang
@foreach ($users as $user)
    @if ($loop->first)
        This is the first iteration.
    @endif

    @if ($loop->last)
        This is the last iteration.
    @endif

    <p>This is user {{ $user->id }}</p>
@endforeach
```

If you are in a nested loop, you may access the parent loop's `$loop` variable via the `parent` property:

```fang
@foreach ($users as $user)
    @foreach ($user->posts as $post)
        @if ($loop->parent->first)
            This is the first iteration of the parent loop.
        @endif
    @endforeach
@endforeach
```

The `$loop` variable contains a variety of other useful properties:

| Property | Description |
| --- | --- |
| `$loop->index` | The index of the current loop iteration (starts at 0). |
| `$loop->iteration` | The current loop iteration (starts at 1). |
| `$loop->remaining` | The iterations remaining in the loop. |
| `$loop->count` | The total number of items in the array being iterated. |
| `$loop->first` | Whether this is the first iteration through the loop. |
| `$loop->last` | Whether this is the last iteration through the loop. |
| `$loop->even` | Whether this is an even iteration through the loop. |
| `$loop->odd` | Whether this is an odd iteration through the loop. |
| `$loop->depth` | The nesting level of the current loop. |
| `$loop->parent` | When in a nested loop, the parent's loop variable. |

```fang
<ul>
    @foreach ($tasks as $task)
        <li class="{{ $loop->odd ? 'bg-gray' : '' }}">
            {{ $loop->iteration }} of {{ $loop->count }}: {{ $task->title }}
        </li>
    @endforeach
</ul>
```

`$loop` is only defined inside `@foreach` and `@forelse`. The `@for` and `@while` loops do not have one.

<a name="conditional-classes"></a>
### Conditional Classes and Styles

The `@class` directive conditionally compiles a CSS class string. The directive accepts an array of classes where the array key contains the class or classes you wish to add, while the value is a boolean expression. If an entry has no key, it is always included:

```fang
@php($isActive = False)
@php($hasError = True)

<span @class([
    'p-4',
    'font-bold' => $isActive,
    'text-gray-500' => ! $isActive,
    'bg-red' => $hasError,
])></span>

<span class="p-4 text-gray-500 bg-red"></span>
```

Likewise, the `@style` directive conditionally adds inline CSS styles to an HTML element:

```fang
@php($isActive = True)

<span @style([
    'background-color: red',
    'font-weight: bold' => $isActive,
])></span>

<span style="background-color: red; font-weight: bold;"></span>
```

Both directives also accept a Python dict of `name: condition` pairs, and `@class` accepts a plain string.

<a name="additional-attributes"></a>
### Additional Attributes

For convenience, you may use the `@checked` directive to easily indicate if a given HTML checkbox input is "checked". This directive prints `checked` if the provided condition is true:

```fang
<input
    type="checkbox"
    name="active"
    value="active"
    @checked(old('active', $user->active))
/>
```

Likewise, the `@selected` directive may be used to indicate if a given select option should be "selected":

```fang
<select name="version">
    @foreach ($product->versions as $version)
        <option value="{{ $version }}" @selected(old('version') == $version)>
            {{ $version }}
        </option>
    @endforeach
</select>
```

Additionally, the `@disabled` directive may be used to indicate if a given element should be "disabled":

```fang
<button type="submit" @disabled($errors->isNotEmpty())>Submit</button>
```

Moreover, the `@readonly` directive may be used to indicate if a given element should be "readonly":

```fang
<input
    type="email"
    name="email"
    value="email@laravel.com"
    @readonly($user->isNotAdmin)
/>
```

In addition, the `@required` directive may be used to indicate if a given element should be "required":

```fang
<input
    type="text"
    name="title"
    value="title"
    @required($user->isAdmin)
/>
```

<a name="including-subviews"></a>
### Including Subviews

Fang's `@include` directive allows you to include a Fang view from within another view. All variables that are available to the parent view are made available to the included view:

```fang
<div>
    @include('shared.errors')

    <form>
        <!-- Form Contents -->
    </form>
</div>
```

Even though the included view inherits all data available in the parent view, you may also pass an array of additional data that should be made available to the included view:

```fang
@include('view.name', ['status' => 'complete'])
```

A Python dict works just as well: `@include('view.name', {'status': 'complete'})`.

If you attempt to `@include` a view which does not exist, Venom raises an error. If you would like to include a view that may or may not be present, use the `@includeIf` directive:

```fang
@includeIf('view.name', ['status' => 'complete'])
```

If you would like to `@include` a view if a given boolean expression is true or false, you may use the `@includeWhen` and `@includeUnless` directives:

```fang
@includeWhen($boolean, 'view.name', ['status' => 'complete'])

@includeUnless($boolean, 'view.name', ['status' => 'complete'])
```

To include the first view that exists from a given list of views, you may use the `includeFirst` directive. When none of them exists, it raises an error naming them all:

```fang
@includeFirst(['custom.admin', 'admin'], ['status' => 'complete'])
```

The demo application's create and edit pages share one form this way:

```fang
{{-- resources/views/posts/create.fang.html --}}
<form method="post" action="{{ route('posts.store') }}">
    @include('posts._form')
    <button>Publish</button>
</form>
```

<a name="rendering-views-for-collections"></a>
#### Rendering Views for Collections

You may combine loops and includes into one line with Fang's `@each` directive:

```fang
@each('view.name', $jobs, 'job')
```

The `@each` directive's first argument is the view to render for each element in the array or collection. The second argument is the array or collection you wish to iterate over, while the third argument is the variable name that will be assigned to the current iteration within the view. So, for example, if you are iterating over an array of `jobs`, typically you will want to access each job as a `job` variable within the view. The key for the current iteration is available as the `key` variable within the view: the dict key, or the position in a list.

You may also pass a fourth argument to the `@each` directive. This argument determines the view that will be rendered if the given array is empty:

```fang
@each('view.name', $jobs, 'job', 'view.empty')
```

To print a fixed piece of HTML instead of rendering a view when the list is empty, start the fourth argument with `raw|`:

```fang
<ul>
    @each('jobs.item', $jobs, 'job', 'raw|<li>No jobs yet.</li>')
</ul>
```

> [!NOTE]
> Unlike Laravel's `@each`, views rendered by Venom's `@each` do receive the parent view's variables, the same as `@include`.

<a name="the-once-directive"></a>
### The @once Directive

The `@once` directive allows you to define a portion of the template that will only be evaluated once per rendering cycle. This may be useful for pushing a given piece of JavaScript into the page's header using [stacks](#stacks). For example, if you are rendering a given [component](#components) within a loop, you may wish to only push the JavaScript to the header the first time the component is rendered:

```fang
@once
    @push('scripts')
        <script>
            // Your custom JavaScript...
        </script>
    @endpush
@endonce
```

Since the `@once` directive is often used in conjunction with the `@push` or `@prepend` directives, the `@pushOnce` directive is available for your convenience:

```fang
@pushOnce('scripts')
    <script>
        // Your custom JavaScript...
    </script>
@endPushOnce
```

`@once` blocks are told apart by where they sit in the template. To make two different blocks count as one, give them the same key: `@once('date-picker-js')` or `@pushOnce('scripts', 'date-picker-js')`.

<a name="raw-python"></a>
### Raw Python

In some situations, it is useful to embed Python code into your views. You may use the `@python` directive to execute a block of plain Python within your template. Laravel's `@php` is accepted as another name for it:

```fang
@php
    total = sum(item.price for item in cart)
    shipping = 0 if total > 50 else 5
@endphp

<p>Total: {{ $total + $shipping }}</p>
```

The body of the block is ordinary Python, indented however you like, and every name it assigns becomes a template variable. Because it is Python, write `total`, not `$total`, and leave out PHP's semicolons.

For a single statement, pass it in parentheses. This form understands the `$` spelling:

```fang
@php($counter = 0)

@while ($counter < 3)
    {{ $counter }}
    @php($counter += 1)
@endwhile
```

> [!NOTE]
> `@php($i++)` is not supported. Write `@php($i += 1)`.

<a name="comments"></a>
### Comments

Fang also allows you to define comments in your views. However, unlike HTML comments, Fang comments are not included in the HTML returned by your application:

```fang
{{-- This comment will not be present in the rendered HTML --}}
```

A comment may span several lines, and directives inside it are ignored.

<a name="debugging"></a>
### Debugging

The `@dump` directive prints a readable representation of its values, each in an escaped `<pre>` block, and carries on rendering:

```fang
@dump($user, $permissions)
```

The `@dd` directive stops rendering instead, raising an error that shows the values:

```fang
@dd($user)
```

<a name="components"></a>
## Components

Components and slots provide similar benefits to sections, layouts, and includes; however, some may find the mental model of components and slots easier to understand. A Venom component is a Fang file in the `resources/views/components` directory, which Laravel calls an anonymous component.

> [!NOTE]
> Laravel also has class-based components, a PHP class paired with a view. Venom has template components only: everything a class component does in its constructor, a Venom component does with `@props`, `@aware`, or a `@php` block.

<a name="creating-components"></a>
### Creating Components

To create a component, you may use the `make:component` command. It places the component in the `resources/views/components` directory:

```shell
venom make:component alert
```

The command above creates `resources/views/components/alert.fang.html` with a starting template:

```fang
{{-- resources/views/components/alert.fang.html: use it as <x-alert> --}}
@props(['title' => null])

<div {{ $attributes.merge({'class': 'alert'}) }}>
    @isset($title)
        <h3>{{ $title }}</h3>
    @endisset
    {{ $slot }}
</div>
```

You may also create components within subdirectories, using dots or slashes:

```shell
venom make:component forms.input
```

The command above creates `resources/views/components/forms/input.fang.html`. Pass `--force` to overwrite an existing component.

<a name="rendering-components"></a>
### Rendering Components

To display a component, you may use a Fang component tag within one of your Fang templates. Fang component tags start with the string `x-` followed by the kebab case name of the component:

```fang
<x-alert/>

<x-user-profile/>
```

`<x-user-profile/>` renders `resources/views/components/user-profile.fang.html`. If the component is nested deeper within the `components` directory, you may use the `.` character to indicate directory nesting. For example, `resources/views/components/inputs/button.fang.html` is rendered like so:

```fang
<x-inputs.button/>
```

A component tag is either self-closing (`<x-alert/>`) or has a closing tag (`<x-alert>...</x-alert>`); anything between the two becomes the component's [slot](#slots).

If a component does not exist, the error names the file to create and the `make:component` command that creates it.

<a name="index-components"></a>
### Index Components

Sometimes, when a component is made up of many Fang templates, you may wish to group the given component's templates within a single directory. For example, imagine an "accordion" component with the following directory structure:

```
resources/views/components/accordion/index.fang.html
resources/views/components/accordion/item.fang.html
```

When a component directory contains an `index.fang.html` file, it is rendered by the directory's own name. So you can write:

```fang
<x-accordion>
    <x-accordion.item>
        ...
    </x-accordion.item>
</x-accordion>
```

Venom first looks for `components/accordion.fang.html`, then for `components/accordion/index.fang.html`.

<a name="dynamic-components"></a>
### Dynamic Components

Sometimes you only know which component to render while the page is being built. The built-in `dynamic-component` renders the component whose name you give it:

```fang
{{-- $componentName = 'alert' --}}

<x-dynamic-component :component="$componentName" type="error" class="mt-4">
    {{ $message }}
</x-dynamic-component>
```

Every other attribute, and the slot, go to the chosen component. Names use the same dots as tags: `forms.input` renders `components/forms/input.fang.html`.

<a name="passing-data-to-components"></a>
### Passing Data to Components

You may pass data to Fang components using HTML attributes. Hard-coded, primitive values may be passed to the component using simple HTML attribute strings. Python expressions and variables should be passed to the component via attributes that use the `:` character as a prefix:

```fang
<x-alert type="error" :message="$message"/>
```

An attribute string may contain echoes, which are filled in before the component receives it:

```fang
<x-forms.input name="email" placeholder="you@{{ $domain }}"/>
```

An attribute with no value, such as `required`, arrives as `True`. A bound attribute holds any expression: `:count="count($items)"`, `:active="$tab == 'billing'"`, or `:url="'https://example.com'"` for a quoted string.

<a name="escaping-attribute-rendering"></a>
#### Escaping Attribute Rendering

Since some JavaScript frameworks such as Alpine.js also use colon-prefixed attributes, you may use a double colon (`::`) prefix to inform Fang that the attribute is not a Python expression. For example, given the following component:

```fang
<x-button ::class="{ danger: isDeleting }">
    Submit
</x-button>
```

The following HTML will be rendered by Fang:

```fang
<button :class="{ danger: isDeleting }">
    Submit
</button>
```

Attributes that start with `@`, such as Alpine's `@click`, pass through unchanged too.

<a name="data-properties-attributes"></a>
### Data Properties and Attributes

Every attribute you pass to a component is available to it twice: as a variable of the same name (when the name is a valid variable name), and inside the `$attributes` bag. To say which attributes are data for the component and which should be rendered on its HTML, declare the data ones with the `@props` directive at the top of the component's template. Declared props become variables and leave the `$attributes` bag; everything else stays in the bag. You may give a prop a default value by using the array's key as the prop name and the value as the default:

```fang
<!-- /resources/views/components/alert.fang.html -->

@props(['type' => 'info', 'message'])

<div {{ $attributes->merge(['class' => 'alert alert-' . $type]) }}>
    {{ $message }}
</div>
```

Given the component definition above, we may render the component like so:

```fang
<x-alert type="error" :message="$message" class="mb-4"/>
```

The rendered `<div>` receives `class="alert alert-error mb-4"`. `type` and `message` were declared, so they are not repeated on the element.

A prop that is declared without a default and not passed is `None`. `@props` also accepts a Python dict of defaults: `@props({'type': 'info', 'message': None})`.

> [!WARNING]
> Declare a prop with the same spelling you use in the tag. A kebab-case prop such as `@props(['alert-type' => 'info'])` matches `<x-alert alert-type="warning">` and becomes the `$alertType` variable. Declaring it as `alertType` does not match the kebab-case attribute.

<a name="component-attributes"></a>
### Component Attributes

The `$attributes` bag holds every attribute that is not a declared prop. Echo it to render them all:

```fang
<div {{ $attributes }}>
    <!-- Component content -->
</div>
```

Attributes with the value `True` render as a bare name (`required`), and attributes with `False` or `None` are left out.

<a name="default-merged-attributes"></a>
#### Default and Merged Attributes

Sometimes you may need to specify default values for attributes or merge additional values into some of the component's attributes. To accomplish this, you may use the attribute bag's `merge` method. This method is particularly useful for defining a set of default CSS classes that should always be applied to a component:

```fang
<div {{ $attributes->merge(['class' => 'alert alert-' . $type]) }}>
    {{ $message }}
</div>
```

For `class`, the default and the passed value are joined, defaults first. For `style`, the two are joined with a semicolon. For any other attribute, the value passed to the component replaces the default:

```fang
<!-- resources/views/components/button.fang.html -->
<button {{ $attributes->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

```fang
<x-button type="submit">
    Submit
</x-button>

<!-- <button type="submit">Submit</button> -->
```

<a name="conditionally-merge-classes"></a>
#### Conditionally Merge Classes

Sometimes you may wish to merge classes if a given condition is `true`. Use the `class_` method, which accepts the same array of classes as the [`@class` directive](#conditional-classes):

```fang
<div {{ $attributes->class_(['p-4', 'bg-red' => $hasError]) }}>
    {{ $message }}
</div>
```

If you need to merge other attributes onto your component, you can chain the `merge` method onto the `class_` method:

```fang
<button {{ $attributes->class_(['p-4'])->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

> [!NOTE]
> Laravel's method is `class`. Python reserves that word, so Venom's is `class_`.

<a name="retrieving-and-filtering-attributes"></a>
#### Retrieving and Filtering Attributes

You may filter attributes using the `filter` method. This method accepts a function which should return `True` if you wish to keep the attribute in the attribute bag. It receives the value, then the name:

```fang
{{ $attributes->filter(lambda value, key: key == 'foo') }}
```

For convenience, you may use the `whereStartsWith` method to retrieve all attributes whose keys begin with a given string, and `whereDoesntStartWith` to exclude them:

```fang
{{ $attributes->whereStartsWith('wire:model') }}

{{ $attributes->whereDoesntStartWith('wire:model') }}
```

The `only` and `exclude` methods keep or drop attributes by name. `exclude` is Venom's name for Laravel's `except`:

```fang
<input {{ $attributes->only(['name', 'value']) }}>

<div {{ $attributes->exclude(['id']) }}></div>
```

If you would like to check if an attribute is present on the component, you may use the `has` method. You may retrieve a specific attribute's value using the `get` method, with an optional default:

```fang
@if ($attributes->has('class'))
    <div>Class attribute is present</div>
@endif

{{ $attributes->get('class', 'none') }}
```

The bag also supports `$attributes['name']`, `'name' in $attributes`, and `toDict()`, which returns the attributes as a dict.

<a name="slots"></a>
### Slots

You will often need to pass additional content to your component via "slots". Component slots are rendered by echoing the `$slot` variable. To explore this concept, imagine that an `alert` component has the following markup:

```fang
<!-- /resources/views/components/alert.fang.html -->

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

We may pass content to the `slot` by injecting content into the component:

```fang
<x-alert>
    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

Sometimes a component may need to render multiple different slots in different locations within the component. Let's modify our alert component to allow for the injection of a "title" slot:

```fang
<!-- /resources/views/components/alert.fang.html -->

<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

You may define the content of the named slot using the `x-slot` tag. Any content not within an explicit `x-slot` tag will be passed to the component in the `$slot` variable:

```fang
<x-alert>
    <x-slot:title>
        Server Error
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

`<x-slot name="title">` is the same as `<x-slot:title>`.

You may invoke a slot's `isEmpty` method to determine if the slot contains content, and `isNotEmpty` for the opposite:

```fang
<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    @if ($slot->isEmpty())
        This is default content if the slot is empty.
    @else
        {{ $slot }}
    @endif
</div>
```

A named slot that the caller did not fill is not defined, so guard optional slots with `@isset`:

```fang
<section class="card">
    @isset($header)
        <header>{{ $header }}</header>
    @endisset

    {{ $slot }}
</section>
```

<a name="slot-attributes"></a>
#### Slot Attributes

Like Fang components, you may assign additional attributes to slots such as CSS class names:

```fang
<x-card class="shadow-sm">
    <x-slot:heading class="font-bold">
        Heading
    </x-slot>

    Content

    <x-slot:footer class="text-sm">
        Footer
    </x-slot>
</x-card>
```

To interact with slot attributes, you may access the `attributes` property of the slot's variable:

```fang
<div {{ $attributes->class_(['border']) }}>
    <h1 {{ $heading->attributes->class_(['text-lg']) }}>
        {{ $heading }}
    </h1>

    {{ $slot }}

    <footer {{ $footer->attributes->class_(['text-gray-700']) }}>
        {{ $footer }}
    </footer>
</div>
```

> [!WARNING]
> Do not list slot names in `@props`. A slot is not an attribute, so `@props(['heading'])` finds no `heading` attribute and sets `$heading` to `None`, hiding the slot.

<a name="accessing-parent-data"></a>
### Accessing Parent Data

Sometimes you may want to access data from a parent component inside a child component. In these cases, you may use the `@aware` directive. For example, imagine we are building a complex menu component consisting of a parent `<x-menu>` and child `<x-menu.item>`:

```fang
<x-menu color="purple">
    <x-menu.item>...</x-menu.item>
    <x-menu.item>...</x-menu.item>
</x-menu>
```

The `<x-menu>` component may have an implementation like the following:

```fang
<!-- /resources/views/components/menu/index.fang.html -->

@props(['color' => 'gray'])

<ul {{ $attributes->merge(['class' => 'bg-' . $color . '-200']) }}>
    {{ $slot }}
</ul>
```

Because the `color` prop was only passed into the parent (`<x-menu>`), it won't be available inside `<x-menu.item>`. However, if we use the `@aware` directive, we can make it available inside `<x-menu.item>` as well:

```fang
<!-- /resources/views/components/menu/item.fang.html -->

@aware(['color' => 'gray'])

<li {{ $attributes->merge(['class' => 'text-' . $color . '-800']) }}>
    {{ $slot }}
</li>
```

> [!WARNING]
> The `@aware` directive can only read data passed to the parent component as HTML attributes. Default `@props` values that are not explicitly passed to the parent component cannot be read; that is what the default in `@aware` is for.

> [!NOTE]
> A Venom component also sees the variables of the view that renders it, as an `@include` does. Values passed as attributes take precedence over them.

<a name="the-component-directive"></a>
### The @component Directive

Component tags compile to the `@component` and `@slot` directives, and you may write those directly. The first argument is the component's view name, the second its data:

```fang
@component('components.alert', ['type' => 'error'])
    @slot('title')
        Server Error
    @endslot

    <strong>Whoops!</strong> Something went wrong!
@endcomponent
```

<a name="building-layouts"></a>
## Building Layouts

<a name="layouts-using-components"></a>
### Layouts Using Components

Most web applications maintain the same general layout across various pages. It would be incredibly cumbersome and hard to maintain our application if we had to repeat the entire layout HTML in every view we create. Thankfully, it's convenient to define this layout as a single Fang component and then use it throughout our application.

<a name="defining-the-layout-component"></a>
#### Defining the Layout Component

For example, imagine we are building a "todo" list application. We might define a `layout` component that looks like the following:

```fang
<!-- resources/views/components/layout.fang.html -->

<html>
    <head>
        <title>{{ $title ?? 'Todo Manager' }}</title>
    </head>
    <body>
        <h1>Todos</h1>
        <hr/>
        {{ $slot }}
    </body>
</html>
```

<a name="applying-the-layout-component"></a>
#### Applying the Layout Component

Once the `layout` component has been defined, we may create a Fang view that utilizes the component. In this example, we will define a simple view that displays our task list:

```fang
<!-- resources/views/tasks.fang.html -->

<x-layout>
    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Remember, content that is injected into a component will be supplied to the default `$slot` variable within our `layout` component. As you may have noticed, our `layout` also respects a `$title` slot if one is provided; otherwise, a default title is shown. We may inject a custom title from our task list view using the standard slot syntax:

```fang
<!-- resources/views/tasks.fang.html -->

<x-layout>
    <x-slot:title>
        Custom Title
    </x-slot>

    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Now that we have defined our layout and task list views, we just need to return the `task` view from a route:

```python
from venom import Route, view
from app.Models import Task

Route.get('/tasks', lambda: view('tasks', {'tasks': Task.all()}))
```

<a name="layouts-using-template-inheritance"></a>
### Layouts Using Template Inheritance

<a name="defining-a-layout"></a>
#### Defining a Layout

Layouts may also be created via "template inheritance". This was the primary way of building applications prior to the introduction of components. To get started, let's take a look at a simple example. First, we will examine a page layout:

```fang
<!-- resources/views/layouts/app.fang.html -->

<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```

As you can see, this file contains typical HTML mark-up. However, take note of the `@section` and `@yield` directives. The `@section` directive, as the name implies, defines a section of content, while the `@yield` directive is used to display the contents of a given section.

<a name="extending-a-layout"></a>
#### Extending a Layout

When defining a child view, use the `@extends` Fang directive to specify which layout the child view should "inherit". Views which extend a Fang layout may inject content into the layout's sections using `@section` directives. Remember, as seen in the example above, the contents of these sections will be displayed in the layout using `@yield`:

```fang
<!-- resources/views/child.fang.html -->

@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection
```

In this example, the `sidebar` section is utilizing the `@parent` directive to append (rather than overwriting) content to the layout's sidebar. The `@parent` directive will be replaced by the content of the layout when the view is rendered.

The layout receives the child's variables, including any it set in a `@php` block, so `{{ $appName }}` or a shared value works in both.

The `@endsection` directive will only define a section, while `@show` will define and immediately yield the section. `@stop` is another name for `@endsection`.

The one-line form, `@section('title', 'Page Title')`, escapes its value like `{{ }}` does, and its value may be any expression:

```fang
@section('title', 'Edit ' . $post->title)
```

The `@yield` directive also accepts a default value as its second parameter. This value will be rendered if the section being yielded is undefined:

```fang
@yield('content', 'Default content')
```

Two more closers exist for a section that is defined more than once in the same render: `@overwrite` replaces whatever the section held so far, and `@append` adds to the end of it:

```fang
@section('scripts')
    <script src="/js/app.js"></script>
@endsection

@section('scripts')
    <script src="/js/chart.js"></script>
@append
```

<a name="forms"></a>
## Forms

<a name="csrf-field"></a>
### CSRF Field

Anytime you define an HTML form in your application, you should include a hidden CSRF token field in the form so that [the CSRF protection](/docs/{{version}}/csrf) middleware can validate the request. You may use the `@csrf` Fang directive to generate the token field:

```fang
<form method="POST" action="/profile">
    @csrf

    ...
</form>
```

It prints `<input type="hidden" name="_token" value="...">` with the session's token.

<a name="method-field"></a>
### Method Field

Since HTML forms can't make `PUT`, `PATCH`, or `DELETE` requests, you will need to add a hidden `_method` field to spoof these HTTP verbs. The `@method` Fang directive can create this field for you:

```fang
<form action="/foo/bar" method="POST">
    @csrf
    @method('PUT')

    ...
</form>
```

The form is sent as a `POST`, and Venom routes it by its `_method` field, so it reaches a `Route.put('/foo/bar', ...)` route, and `request.method` in that route is `'PUT'`. API clients that cannot send the real verb set the `X-HTTP-Method-Override` header instead. The [routing documentation](/docs/{{version}}/routing#form-method-spoofing) covers the details.

The demo application's delete button is a complete example:

```fang
<form method="post" action="{{ route('posts.destroy', ['post' => $post->id]) }}">
    @csrf
    @method('DELETE')
    <button class="danger">Delete</button>
</form>
```

<a name="validation-errors"></a>
### Validation Errors

The `@error` directive may be used to quickly check if [validation error messages](/docs/{{version}}/validation#quick-displaying-the-validation-errors) exist for a given attribute. Within an `@error` directive, you may echo the `$message` variable to display the error message:

```fang
<!-- /resources/views/post/create.fang.html -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

Since the `@error` directive compiles to an "if" statement, you may use the `@else` directive to render content when there is not an error for an attribute:

```fang
<input
    id="email"
    type="email"
    class="@error('email') is-invalid @else is-valid @enderror"
/>
```

`$message` is the first error for the field. Every view also receives the whole `$errors` bag, for listing every error at once:

```fang
@if ($errors->any())
    <ul class="errors">
        @foreach ($errors->all() as $error)
            <li>{{ $error }}</li>
        @endforeach
    </ul>
@endif
```

Pair `@error` with the `old` helper to refill the form after a failed submission. This is the demo application's post form:

```fang
@csrf
<label>Title
  <input name="title" value="{{ old('title', $post->title ?? '') }}">
</label>
@error('title')<p class="error">{{ $message }}</p>@enderror

<label>Body
  <textarea name="body" rows="8">{{ old('body', $post->body ?? '') }}</textarea>
</label>
@error('body')<p class="error">{{ $message }}</p>@enderror

<input type="hidden" name="published" value="0">
<label class="inline">
  <input type="checkbox" name="published" value="1" @checked(old('published', $post->published ?? true))> Published
</label>
```

> [!NOTE]
> Laravel's `@error('email', 'login')` reads a named error bag. Venom's `@error` takes the field name only.

<a name="stacks"></a>
## Stacks

Fang allows you to push to named stacks which can be rendered somewhere else in another view or layout. This can be particularly useful for specifying any JavaScript libraries required by your child views:

```fang
@push('scripts')
    <script src="/example.js"></script>
@endpush
```

You may push to a stack as many times as needed. To render the complete stack contents, pass the name of the stack to the `@stack` directive:

```fang
<head>
    <!-- Head Contents -->

    @stack('scripts')
</head>
```

If you would like to prepend content onto the beginning of a stack, you should use the `@prepend` directive:

```fang
@push('scripts')
    This will be second...
@endpush

// Later...

@prepend('scripts')
    This will be first...
@endprepend
```

A child view, its includes and its components all push into the same stacks, and the layout's `@stack` prints everything they pushed. To push something only once however many times a component renders, use [`@pushOnce`](#the-once-directive).

<a name="extending-blade"></a>
## Extending Fang

<a name="custom-directives"></a>
### Custom Directives

Fang allows you to define your own custom directives using the `directive` method. When the Fang compiler encounters the custom directive, it will call the provided function with the expression that the directive contains, and the function returns the Python code the directive compiles to.

The expression arrives already translated to Python, so `$amount` is `amount` by then. Inside the code you return, `__e(value)` writes a value escaped, `__r(value)` writes it raw, and `__w('text')` writes literal text.

The following example creates a `@datetime(var)` directive which formats a given `var`, which should be a `datetime`:

```python
from venom import Fang, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def register(this):
        pass

    @public
    def boot(this):
        Fang.directive('datetime', lambda expression: f"__e({expression}.strftime('%m/%d/%Y %H:%M'))")
```

As you can see, we call `strftime` on whatever expression is passed into the directive. So, `@datetime($order->shipped_at)` prints something like `01/02/2026 03:04`.

Another example, a money directive:

```python
Fang.directive('money', lambda expression: f"__e(f'NGN {{{expression}:,.2f}}')")
```

```fang
Total: @money($order->total)   {{-- Total: NGN 12,345.50 --}}
```

A directive whose code ends with a colon opens a block. Define a directive named `end` plus the same name to close it:

```python
from venom import Fang, config

Fang.share('featureEnabled', lambda name: name in config('features.enabled', []))
Fang.directive('feature', lambda expression: f"if featureEnabled({expression}):")
Fang.directive('endfeature', lambda expression: '')
```

```fang
@feature('new-checkout')
    <a href="/checkout/v2">Try the new checkout</a>
@endfeature
```

> [!NOTE]
> Registering a directive clears the compiled views held in memory, so templates are compiled again with it. Register your directives once, in a service provider's `boot` method.

<a name="custom-if-statements"></a>
### Custom If Statements

Programming a custom directive is sometimes more complex than necessary when defining simple, custom conditional statements. For that reason, Fang provides an `if_` method which allows you to quickly define custom conditional directives using functions. For example, let's define a custom conditional that checks the configured default "disk" for the application. We may do this in the `boot` method of our `AppServiceProvider`:

```python
from venom import Fang, config

Fang.if_('disk', lambda value: config('filesystems.default') == value)
```

Once the custom conditional has been defined, you can use it within your templates:

```fang
@disk('local')
    <!-- The application is using the local disk... -->
@elsedisk
    <!-- The application is using some other disk... -->
@enddisk
```

The function may take no arguments, too:

```python
from venom import Fang, auth

Fang.if_('admin', lambda: auth().check() and auth().user().isAdmin)
```

```fang
@admin
    <a href="/admin">Admin panel</a>
@endadmin
```

> [!NOTE]
> The method is `if_` because `if` is a reserved word in Python. Laravel's `@unlessdisk` form is not generated.

<a name="rendering-inline-blade-templates"></a>
## Rendering Inline Fang Templates

Sometimes you may need to transform a raw Fang template string into valid HTML. You may accomplish this using the `renderString` method provided by the `Fang` factory. It accepts the Fang template string and an optional dict of data to provide to the template:

```python
from venom import Fang

html = Fang.renderString('Hello, {{ $name }}', {'name': 'Julian Bashir'})
```

Inline templates are compiled once per distinct string and kept in memory. They receive shared data, and they can use every directive, include views, and render components.

To see the Python a template compiles to, use `compileString`:

```python
Fang.compileString('{{ $name }}')   # "__e(name)\n"
```

<a name="template-errors"></a>
## Template Errors

When a template fails while rendering, Venom raises a `FangError` that names the view and the template line. A variable your controller did not pass says so:

```
Undefined variable $nobody. Pass it from the controller: view('pages.broken', {'nobody': ...}),
or guard it with @isset or ??. (view [pages.broken], line 3)
```

Reading an attribute of `None` (`{{ $post->title }}` with `$post` set to `None`) names the attribute and tells you to check the variable before it, and a missing dict key lists the keys the dict does have. Compile mistakes are caught too: a block that is never closed names the directive and the line it opened on, and a closing directive that does not match says which one it expected.

`FangError` has `view` and `line` attributes, and Venom's error page shows its message, so you see the view and the line straight away.

<a name="using-blade-outside-venom"></a>
## Using Fang Outside Venom

Fang is a separate package, `venom-fang`, that works without the rest of the framework. Create a `Fang` factory with the folders that hold your templates, and optionally a folder for compiled templates:

```python
from fang import Fang

blade = Fang(['resources/views'], cachePath='storage/framework/views')

html = blade.render('posts.show', {'post': post})
```

The factory has the methods described on this page (`share`, `directive`, `if_`, `exists`, `renderString`, `compileString`), and a few more:

| Method | What it does |
| --- | --- |
| `render(name, data)` | Renders a view to a string. |
| `make(name, data)` | A `View` you can chain `with_()` on and render later with `render()` or `str()`. |
| `addPath(path, prepend=False)` | Adds a folder to search for templates. |
| `find(name)` | The `Path` of a view's file; raises `FileNotFoundError` when there is none. |
| `flushCache()` | Forgets compiled templates and deletes the files in `cachePath`. |

Outside Venom, the framework hooks have defaults: `@csrf` prints an empty token, `@auth` is false, the environment is `production`, and there are no errors. Assign your own functions to wire them up:

```python
blade.csrfToken = lambda: session['csrf']
blade.authCheck = lambda *guard: currentUser() is not None
blade.environment = lambda: 'local'
blade.errors = lambda: {'email': ['The email field is required.']}
blade.sessionValue = lambda key: session.get(key)                    # @session
blade.translate = lambda key, replace, locale: catalog[key]          # @lang
blade.translateChoice = lambda key, number, replace, locale: catalog[key]  # @choice
blade.vite = lambda entryPoints, buildDirectory: '<script ...></script>'   # @vite
```

Venom sets all four for you, so inside an application you never touch them.
