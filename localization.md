# Localization

- [Introduction](#introduction)
    - [Publishing the Language Files](#publishing-the-language-files)
    - [Configuring the Locale](#configuring-the-locale)
- [Defining Translation Strings](#defining-translation-strings)
    - [Using Short Keys](#using-short-keys)
    - [Using Translation Strings as Keys](#using-translation-strings-as-keys)
- [Retrieving Translation Strings](#retrieving-translation-strings)
    - [Replacing Parameters in Translation Strings](#replacing-parameters-in-translation-strings)
    - [Pluralization](#pluralization)
    - [Checking if a Translation Exists](#checking-if-a-translation-exists)
- [Translations in Fang](#translations-in-blade)
- [Changing the Locale at Runtime](#changing-the-locale-at-runtime)
- [Adding Translations From Code](#adding-translations-from-code)
    - [Adding Lines](#adding-lines)
    - [Package Translations](#package-translations)
    - [Custom Loaders](#custom-loaders)
    - [Handling Missing Translation Strings](#handling-missing-translation-strings)

<a name="introduction"></a>
## Introduction

Venom's localization features provide a convenient way to retrieve strings in various languages, allowing you to easily support multiple languages within your application.

Venom provides two ways to manage translation strings. First, language strings may be stored in files within the application's `lang` directory. Within this directory, there may be subdirectories for each language supported by the application:

```
/lang
    /en
        messages.py
    /es
        messages.py
```

Or, translation strings may be defined within JSON files that are placed within the `lang` directory. When taking this approach, each language supported by your application would have a corresponding JSON file within this directory. This approach is recommended for applications that have a large number of translatable strings:

```
/lang
    en.json
    es.json
```

We'll discuss each approach to managing translation strings within this documentation.

<a name="publishing-the-language-files"></a>
### Publishing the Language Files

By default, the Venom application skeleton does not include the `lang` directory. The framework carries its own English lines for authentication, pagination, password resets and validation, so `__('auth.failed')` works in a new application. If you would like to customize these lines or translate them, publish them with the `lang:publish` command:

```shell
venom lang:publish
```

The command creates the `lang` directory if it does not exist and writes four files into `lang/en`:

| File | Lines |
| --- | --- |
| `auth.py` | `failed`, `password` and `throttle`. The generated login controller answers a failed login with `failed` |
| `pagination.py` | `previous` and `next`, the labels of pagination links |
| `passwords.py` | `reset`, `sent`, `throttled`, `token` and `user`, the [password reset statuses](/docs/{{version}}/passwords#statuses-and-messages) |
| `validation.py` | One message per validation rule |

A file you have published before is left alone, so your edits are safe when you run the command again. The `--existing` option republishes only the files that are already in your `lang/en` directory, replacing them with the framework's current lines, and `--force` overwrites all four:

```shell
venom lang:publish --existing

venom lang:publish --force
```

A published file takes precedence over the framework's lines, one line at a time. A line you delete from a published file falls back to the framework's line, so a file may hold only the lines you want to change:

```python
# lang/en/auth.py

translations = {
    'failed': 'Wrong email or password.',
}
```

```python
__('auth.failed')    # Wrong email or password.
__('auth.password')  # The provided password is incorrect.
```

To translate the lines, copy a published file into the directory of another language, such as `lang/fr/validation.py`, and translate its values. The validator reads its messages from the `validation` file of the current locale, then the fallback locale, then the framework. It follows the locale when you [change it at runtime](#changing-the-locale-at-runtime).

The controllers that `venom make:auth` and `venom install:starter-kit` write read their messages with `__('auth.failed')` and `__(status)`, so they follow your published `auth` and `passwords` files.

> [!NOTE]
> Laravel's `validation.php` also has `custom` and `attributes` entries. Venom does not read those two keys from `validation.py`: name attributes and write per-field messages on the validator or the form request, as the [validation documentation](/docs/{{version}}/validation#customizing-the-error-messages) describes. The paginator's own link labels are not read from `pagination.py` yet; use `__('pagination.previous')` and `__('pagination.next')` in a pagination view you write yourself.

> [!NOTE]
> Laravel's group files are PHP arrays (`lang/en/messages.php`). Venom's are Python files (`lang/en/messages.py`). A group may also be a JSON file, `lang/en/messages.json`, which Venom reads when there is no `.py` file. An older project that keeps its translations in `resources/lang` still works: Venom uses that folder when `lang` does not exist.

<a name="configuring-the-locale"></a>
### Configuring the Locale

The default language for your application is stored in the `config/app.py` configuration file's `locale` option. The fallback language, used when a string is missing in the current language, is the `fallback_locale` option. Both default to `en`:

```python
from venom import env

config = {
    'name': env('APP_NAME', 'Venom'),
    # ...
    'locale': 'en',
    'fallback_locale': 'en',
}
```

The locale and fallback are read once, when the application boots. To change the language for the rest of the run, see [changing the locale at runtime](#changing-the-locale-at-runtime).

<a name="defining-translation-strings"></a>
## Defining Translation Strings

<a name="using-short-keys"></a>
### Using Short Keys

Typically, translation strings are stored in files within the `lang` directory. Within this directory, there should be a subdirectory for each language supported by your application:

```
/lang
    /en
        messages.py
    /es
        messages.py
```

Each language file defines a dict named `translations` of keyed strings. For example:

```python
# lang/en/messages.py

translations = {
    'welcome': 'Welcome to our application!',
}
```

This is the demo application's file, which also shows a replacement and a plural:

```python
# lang/en/messages.py
# Translations for the `messages` group: __('messages.welcome', {'name': 'Ada'})
translations = {
    'welcome': 'Welcome, :name!',
    'posts': '{0} No posts yet|{1} One post|[2,*] :count posts',
}
```

If the file has no `translations` dict, Venom looks for a dict named `lines`, and failing that, it uses every top-level string or dict the file defines. So a short file may be written as plain assignments:

```python
# lang/fr/messages.py

welcome = 'Bienvenue, :name!'
```

Values may be nested dicts, which you reach with more dots:

```python
# lang/en/billing.py

translations = {
    'invoice': {
        'title': 'Invoice',
        'status': {
            'paid': 'Paid',
            'due': 'Due',
        },
    },
}
```

```python
__('billing.invoice.status.paid')  # Paid
```

> [!WARNING]
> For languages that differ by territory, you should name the language directories according to the ISO 15897. For example, "en_GB" should be used for British English rather than "en-gb".

<a name="using-translation-strings-as-keys"></a>
### Using Translation Strings as Keys

For applications with a large number of translatable strings, defining every string with a "short key" can become confusing when referencing the keys in your views and it is cumbersome to continually invent keys for every translation string supported by your application.

For this reason, Venom also provides support for defining translation strings using the "default" translation of the string as the key. Language files that use translation strings as keys are stored as JSON files in the `lang` directory. For example, if your application has a Spanish translation, you should create a `lang/es.json` file:

```json
{
    "I love programming.": "Me encanta programar."
}
```

JSON lines are looked up before group files, so a JSON key always wins.

<a name="key-file-conflicts"></a>
#### Key / File Conflicts

You should not define translation string keys that conflict with other translation filenames. For example, translating `__('Action')` for the "NL" locale while a `nl/action.py` file exists but a `nl.json` file does not exist will result in the translator returning the entire contents of `nl/action.py`.

<a name="retrieving-translation-strings"></a>
## Retrieving Translation Strings

You may retrieve translation strings from your language files using the `__` helper function. If you are using "short keys" to define your translation strings, you should pass the file that contains the key and the key itself to the `__` function using "dot" syntax. For example, let's retrieve the `welcome` translation string from the `lang/en/messages.py` language file:

```python
from venom import __

print(__('messages.welcome'))
```

If the specified translation string does not exist, the `__` function will return the translation string key. So, using the example above, the `__` function would return `messages.welcome` if the translation string does not exist.

If you are using your [default translation strings as your translation keys](#using-translation-strings-as-keys), you should pass the default translation of your string to the `__` function:

```python
__('I love programming.')
```

`trans` is another name for `__`, and `Lang.get` is the facade's spelling:

```python
from venom import Lang, trans

trans('messages.welcome')
Lang.get('messages.welcome')
```

Called with no key, `trans()` returns the `Lang` facade, while `__()` returns `None`.

To read a string in a language other than the current one, pass the locale as the third argument:

```python
__('messages.welcome', {'name': 'Ada'}, 'fr')
```

When the string is missing in that locale, the fallback locale is tried before the key is returned.

Asking for a group without a key returns the whole group, or a dict for a nested key:

```python
__('billing.invoice.status')  # {'paid': 'Paid', 'due': 'Due'}
```

<a name="replacing-parameters-in-translation-strings"></a>
### Replacing Parameters in Translation Strings

If you wish, you may define placeholders in your translation strings. All placeholders are prefixed with a `:`. For example, you may define a welcome message with a placeholder name:

```python
translations = {
    'welcome': 'Welcome, :name',
}
```

To replace the placeholders when retrieving a translation string, you may pass a dict of replacements as the second argument to the `__` function:

```python
__('messages.welcome', {'name': 'dayle'})
```

If your placeholder contains all capital letters, or only has its first letter capitalized, the translated value will be capitalized accordingly:

```python
translations = {
    'welcome': 'Welcome, :NAME',  # Welcome, DAYLE
    'goodbye': 'Goodbye, :Name',  # Goodbye, Dayle
}
```

Replacement values are turned into strings with `str()`, so numbers, dates and models with a `__str__` work directly. Longer placeholder names are replaced first, so `:name` never eats the start of `:name_short`.

<a name="pluralization"></a>
### Pluralization

Pluralization is a complex problem, as different languages have a variety of complex rules for pluralization; however, Venom can help you translate strings differently based on pluralization rules that you define. Using a `|` character, you may distinguish singular and plural forms of a string:

```python
translations = {
    'apples': 'There is one apple|There are many apples',
}
```

Of course, pluralization is also supported when using [translation strings as keys](#using-translation-strings-as-keys):

```json
{
    "There is one apple|There are many apples": "Hay una manzana|Hay muchas manzanas"
}
```

You may even create more complex pluralization rules which specify translation strings for multiple ranges of values:

```python
translations = {
    'apples': '{0} There are none|[1,19] There are some|[20,*] There are many',
}
```

`{n}` matches one exact number, `[low,high]` matches a range (inclusive), and `*` stands for "no limit". After defining a translation string that has pluralization options, you may use the `trans_choice` function to retrieve the line for a given "count". In this example, since the count is greater than one, the plural form of the translation string is returned:

```python
from venom import trans_choice

trans_choice('messages.apples', 10)
```

The count may also be a list or any other sized collection, in which case its length is used:

```python
trans_choice('messages.posts', posts)  # "3 posts" for a list of three
```

For plain `singular|plural` strings, the first form is used when the count is exactly 1 and the second otherwise. Explicit `{n}` and `[low,high]` forms are checked first.

You may also define placeholder attributes in pluralization strings. These placeholders may be replaced by passing a dict as the third argument to the `trans_choice` function:

```python
translations = {
    'minutes_ago': '{1} :value minute ago|[2,*] :value minutes ago',
}
```

```python
trans_choice('time.minutes_ago', 5, {'value': 5})
```

If you would like to display the integer value that was passed to the `trans_choice` function, you may use the built-in `:count` placeholder:

```python
translations = {
    'apples': '{0} There are none|{1} There is one|[2,*] There are :count',
}
```

A `count` in the replacements dict takes precedence over the number itself, for when you want to format it:

```python
trans_choice('messages.apples', 1500, {'count': '1,500'})  # There are 1,500
```

`Lang.choice(key, number, replace, locale)` is the facade's spelling of `trans_choice`.

<a name="checking-if-a-translation-exists"></a>
### Checking if a Translation Exists

`Lang.has` tells you whether a key has a translation in the current locale or the fallback. `Lang.hasForLocale` checks one locale only, without the fallback:

```python
from venom import Lang

if Lang.has('messages.welcome'):
    # ...

if Lang.hasForLocale('messages.welcome', 'fr'):
    # ...
```

`Lang.has` also takes a locale as its second argument, and `fallback=False` to skip the fallback.

<a name="translations-in-blade"></a>
## Translations in Fang

`__`, `trans` and `trans_choice` are shared with every view, so you call them inside echo statements:

```fang
<h1>{{ __('messages.welcome', ['name' => $user->name]) }}</h1>

<p class="muted">{{ trans_choice('messages.posts', $posts->total()) }}</p>

<button>{{ __('Save changes') }}</button>
```

The replacements may be written as a Fang array (`['name' => $user->name]`) or a Python dict (`{'name': $user->name}`).

The `@lang` and `@choice` directives do the same in fewer characters. They take the arguments of `__` and `trans_choice`:

```fang
<h1>@lang('messages.welcome', ['name' => $user->name])</h1>

<p class="muted">@choice('messages.posts', $posts->total())</p>
```

> [!WARNING]
> As in Laravel, `@lang` and `@choice` print the translation without escaping it, so HTML in a translation line works. Never pass them text a user wrote as a replacement; use `{{ __('...') }}` for that, which escapes.

Translations printed with `{{ __('...') }}` are escaped like any other echo. If a translation contains HTML on purpose, print it with `{!! __('...') !!}` or with `@lang`.

<a name="changing-the-locale-at-runtime"></a>
## Changing the Locale at Runtime

You may modify the default language for the rest of the run using the `setLocale` method on the `Lang` facade, or on the application:

```python
from venom import Application, Lang, Route, abort


def greet(locale):
    if locale not in ('en', 'es', 'fr'):
        abort(400)

    Lang.setLocale(locale)

    # ...


Route.get('/greeting/{locale}', greet)
```

```python
Application.current().setLocale('fr')
```

You may use the `getLocale` and `isLocale` methods to determine the current locale or check if the locale is a given value:

```python
locale = Lang.getLocale()

if Lang.isLocale('en'):
    # ...
```

`Lang.locale()` returns the same as `getLocale()`, and the application has `getLocale`, `currentLocale` and `isLocale` too. The fallback is read and changed with `Lang.getFallback()` and `Lang.setFallback(locale)`.

A locale containing `/` or `\` is refused with a `ValueError`, so a value from the URL can never point the translator at another folder.

> [!WARNING]
> The current locale belongs to the whole process, not to one request. If you set it per request (for example from a URL segment or the user's preference), set it at the start of every request, so the next request does not inherit the previous visitor's language.

<a name="adding-translations-from-code"></a>
## Adding Translations From Code

<a name="adding-lines"></a>
### Adding Lines

`Lang.addLines` adds translation lines for a locale without a file, merging them into the group's existing lines. Keys are `group.key`:

```python
from venom import Lang

Lang.addLines({
    'messages.beta_banner': 'You are using the beta, :name.',
    'messages.cta.title': 'Start your free trial',
}, 'en')
```

<a name="package-translations"></a>
### Package Translations

A package may register its own translation folder under a namespace with `addNamespace`. Its strings are then read as `namespace::group.key`:

```python
Lang.addNamespace('courier', '/path/to/courier/lang')

__('courier::messages.shipped', {'tracking': 'NG123'})
```

An application can override a package's lines by placing a file at `lang/vendor/{namespace}/{locale}/{group}.py`; its lines are merged over the package's own.

To add another folder of JSON translations, use `addJsonPath`:

```python
Lang.addJsonPath('/path/to/extra/lang')
```

<a name="custom-loaders"></a>
### Custom Loaders

To load lines from somewhere other than files, such as a database table, register a loader. It receives the locale and the group, and returns a dict of lines (or `None`). Its lines are merged over the file's:

```python
from venom import DB, Lang


def fromDatabase(locale, group):
    rows = DB.select('select key, value from translations where locale = ? and grp = ?', [locale, group])

    return {row['key']: row['value'] for row in rows}


Lang.addLoader(fromDatabase)
```

Loaded groups are kept in memory. Call `Lang.flush()` to forget them, so the next lookup reads the files and loaders again.

<a name="handling-missing-translation-strings"></a>
### Handling Missing Translation Strings

When a key has no translation in the current or fallback locale, the key itself is returned. To do something else, such as logging the missing key, register a handler with `handleMissingKeysUsing`. It receives the key, the locale and the fallback locale; whatever it returns (other than `None`) is used as the translation:

```python
from venom import Lang, Log


def reportMissing(key, locale, fallback):
    Log.warning(f'Missing translation [{key}] for locale [{locale}].')

    return None


Lang.handleMissingKeysUsing(reportMissing)
```

Pass `None` to remove the handler.
