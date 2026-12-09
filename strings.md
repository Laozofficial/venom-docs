# Strings

- [Introduction](#introduction)
- [Available Methods](#available-methods)
    - [Strings](#strings-method-list)
    - [Fluent Strings](#fluent-strings-method-list)
- [Strings](#strings)
- [Fluent Strings](#fluent-strings)
- [Testing Helpers](#testing-helpers)

<a name="introduction"></a>
## Introduction

Venom includes a variety of functions for manipulating string values. Many of these functions are used by the framework itself; however, you are free to use them in your own applications if you find them convenient.

The functions are static methods on the `Str` class:

```python
from venom import Str

Str.slug('Laravel 5 Framework')

# 'laravel-5-framework'
```

`Str.of` wraps a string in a `Stringable`, which offers the same methods in a fluent, chainable form; see [fluent strings](#fluent-strings).

For formatting numbers (thousands separators, currencies, file sizes, ordinals), see the [numbers](/docs/{{version}}/numbers) page.

> [!NOTE]
> Laravel's regular expressions are PHP patterns with delimiters, such as `'/foo (.*)/'`. Venom's `match`, `matchAll`, `isMatch`, `replaceMatches`, `test` and `scan` take Python `re` patterns without delimiters: `r'foo (.*)'`.

<a name="available-methods"></a>
## Available Methods

<a name="strings-method-list"></a>
### Strings

<div class="collection-method-list" markdown="1">

[Str.after](#method-str-after)
[Str.afterLast](#method-str-after-last)
[Str.apa](#method-str-apa)
[Str.ascii](#method-str-ascii)
[Str.before](#method-str-before)
[Str.beforeLast](#method-str-before-last)
[Str.between](#method-str-between)
[Str.betweenFirst](#method-str-between-first)
[Str.camel](#method-camel-case)
[Str.charAt](#method-char-at)
[Str.chopEnd](#method-str-chop-end)
[Str.chopStart](#method-str-chop-start)
[Str.contains](#method-str-contains)
[Str.containsAll](#method-str-contains-all)
[Str.deduplicate](#method-deduplicate)
[Str.doesntContain](#method-str-doesnt-contain)
[Str.doesntEndWith](#method-str-doesnt-end-with)
[Str.doesntStartWith](#method-str-doesnt-start-with)
[Str.endsWith](#method-ends-with)
[Str.excerpt](#method-excerpt)
[Str.finish](#method-str-finish)
[Str.fromBase64](#method-str-from-base64)
[Str.headline](#method-str-headline)
[Str.inlineMarkdown](#method-str-inline-markdown)
[Str.is_](#method-str-is)
[Str.isAscii](#method-str-is-ascii)
[Str.isJson](#method-str-is-json)
[Str.isMatch](#method-str-is-match)
[Str.isUlid](#method-str-is-ulid)
[Str.isUrl](#method-str-is-url)
[Str.isUuid](#method-str-is-uuid)
[Str.kebab](#method-kebab-case)
[Str.lcfirst](#method-str-lcfirst)
[Str.length](#method-str-length)
[Str.limit](#method-str-limit)
[Str.lower](#method-str-lower)
[Str.ltrim](#method-str-ltrim)
[Str.markdown](#method-str-markdown)
[Str.mask](#method-str-mask)
[Str.match](#method-str-match)
[Str.matchAll](#method-str-match-all)
[Str.numbers](#method-str-numbers)
[Str.of](#method-str)
[Str.orderedUuid](#method-str-ordered-uuid)
[Str.padBoth](#method-str-padboth)
[Str.padLeft](#method-str-padleft)
[Str.padRight](#method-str-padright)
[Str.pascal](#method-str-pascal)
[Str.password](#method-str-password)
[Str.plural](#method-str-plural)
[Str.pluralStudly](#method-str-plural-studly)
[Str.position](#method-str-position)
[Str.random](#method-str-random)
[Str.remove](#method-str-remove)
[Str.repeat](#method-str-repeat)
[Str.replace](#method-str-replace)
[Str.replaceArray](#method-str-replace-array)
[Str.replaceEnd](#method-str-replace-end)
[Str.replaceFirst](#method-str-replace-first)
[Str.replaceLast](#method-str-replace-last)
[Str.replaceMatches](#method-str-replace-matches)
[Str.replaceStart](#method-str-replace-start)
[Str.reverse](#method-str-reverse)
[Str.rtrim](#method-str-rtrim)
[Str.singular](#method-str-singular)
[Str.slug](#method-str-slug)
[Str.snake](#method-snake-case)
[Str.squish](#method-str-squish)
[Str.start](#method-str-start)
[Str.startsWith](#method-starts-with)
[Str.studly](#method-studly-case)
[Str.substr](#method-str-substr)
[Str.substrCount](#method-str-substrcount)
[Str.substrReplace](#method-str-substrreplace)
[Str.swap](#method-str-swap)
[Str.take](#method-take)
[Str.title](#method-title-case)
[Str.toBase64](#method-str-to-base64)
[Str.toHtmlString](#method-str-to-html-string)
[Str.transliterate](#method-str-transliterate)
[Str.trim](#method-str-trim)
[Str.ucfirst](#method-str-ucfirst)
[Str.ucsplit](#method-str-ucsplit)
[Str.ucwords](#method-str-ucwords)
[Str.ulid](#method-str-ulid)
[Str.unwrap](#method-str-unwrap)
[Str.upper](#method-str-upper)
[Str.uuid](#method-str-uuid)
[Str.uuid7](#method-str-uuid7)
[Str.wordCount](#method-str-word-count)
[Str.wordWrap](#method-str-word-wrap)
[Str.words](#method-str-words)
[Str.wrap](#method-str-wrap)

</div>

<a name="fluent-strings-method-list"></a>
### Fluent Strings

<div class="collection-method-list" markdown="1">

[append](#method-fluent-str-append)
[basename](#method-fluent-str-basename)
[classBasename](#method-fluent-str-class-basename)
[dirname](#method-fluent-str-dirname)
[dump](#method-fluent-str-dump)
[exactly](#method-fluent-str-exactly)
[explode](#method-fluent-str-explode)
[isEmpty](#method-fluent-str-is-empty)
[isNotEmpty](#method-fluent-str-is-not-empty)
[newLine](#method-fluent-str-new-line)
[pipe](#method-fluent-str-pipe)
[prepend](#method-fluent-str-prepend)
[scan](#method-fluent-str-scan)
[split](#method-fluent-str-split)
[tap](#method-fluent-str-tap)
[test](#method-fluent-str-test)
[toBoolean](#method-fluent-str-to-boolean)
[toDate](#method-fluent-str-to-date)
[toFloat](#method-fluent-str-to-float)
[toInteger](#method-fluent-str-to-integer)
[toString](#method-fluent-str-to-string)
[unless](#method-fluent-str-unless)
[when](#method-fluent-str-when)
[whenContains](#method-fluent-str-when-contains)
[whenEmpty](#method-fluent-str-when-empty)
[whenEndsWith](#method-fluent-str-when-ends-with)
[whenExactly](#method-fluent-str-when-exactly)
[whenIs](#method-fluent-str-when-is)
[whenIsAscii](#method-fluent-str-when-is-ascii)
[whenNotEmpty](#method-fluent-str-when-not-empty)
[whenNotExactly](#method-fluent-str-when-not-exactly)
[whenStartsWith](#method-fluent-str-when-starts-with)

</div>

<a name="strings"></a>
## Strings

<a name="method-str-after"></a>
#### `Str.after()`

The `Str.after` method returns everything after the given value in a string. The entire string will be returned if the value does not exist within the string:

```python
Str.after('This is my name', 'This is')

# ' my name'
```

<a name="method-str-after-last"></a>
#### `Str.afterLast()`

The `Str.afterLast` method returns everything after the last occurrence of the given value in a string. The entire string will be returned if the value does not exist within the string:

```python
Str.afterLast('App\\Http\\Controllers\\Controller', '\\')

# 'Controller'
```

<a name="method-str-apa"></a>
#### `Str.apa()`

The `Str.apa` method converts the given string to title case following the [APA guidelines](https://apastyle.apa.org/style-grammar-guidelines/capitalization/title-case):

```python
Str.apa('Creating A Project')

# 'Creating a Project'
```

<a name="method-str-ascii"></a>
#### `Str.ascii()`

The `Str.ascii` method will attempt to transliterate the string into an ASCII value:

```python
Str.ascii('û')

# 'u'
```

<a name="method-str-before"></a>
#### `Str.before()`

The `Str.before` method returns everything before the given value in a string:

```python
Str.before('This is my name', 'my name')

# 'This is '
```

<a name="method-str-before-last"></a>
#### `Str.beforeLast()`

The `Str.beforeLast` method returns everything before the last occurrence of the given value in a string:

```python
Str.beforeLast('This is my name', 'is')

# 'This '
```

<a name="method-str-between"></a>
#### `Str.between()`

The `Str.between` method returns the portion of a string between two values:

```python
Str.between('This is my name', 'This', 'name')

# ' is my '
```

<a name="method-str-between-first"></a>
#### `Str.betweenFirst()`

The `Str.betweenFirst` method returns the smallest possible portion of a string between two values:

```python
Str.betweenFirst('[a] bc [d]', '[', ']')

# 'a'
```

<a name="method-camel-case"></a>
#### `Str.camel()`

The `Str.camel` method converts the given string to `camelCase`:

```python
Str.camel('foo_bar')

# 'fooBar'
```

<a name="method-char-at"></a>
#### `Str.charAt()`

The `Str.charAt` method returns the character at the specified index. If the index is out of bounds, `None` is returned:

```python
Str.charAt('This is my name.', 6)

# 's'
```

<a name="method-str-chop-end"></a>
#### `Str.chopEnd()`

The `Str.chopEnd` method removes the last occurrence of the given value only if the value appears at the end of the string:

```python
Str.chopEnd('app/Models/Photograph.php', '.php')

# 'app/Models/Photograph'
```

You may also pass a list as the second argument. If the string ends with any of the values in the list then that value will be removed from string.

<a name="method-str-chop-start"></a>
#### `Str.chopStart()`

The `Str.chopStart` method removes the first occurrence of the given value only if the value appears at the start of the string:

```python
Str.chopStart('https://laravel.com', 'https://')

# 'laravel.com'
```

You may also pass a list as the second argument:

```python
Str.chopStart('http://laravel.com', ['https://', 'http://'])

# 'laravel.com'
```

<a name="method-str-contains"></a>
#### `Str.contains()`

The `Str.contains` method determines if the given string contains the given value. By default this method is case sensitive:

```python
Str.contains('This is my name', 'my')

# True
```

You may also pass a list of values to determine if the given string contains any of the values in the list:

```python
Str.contains('This is my name', ['my', 'foo'])

# True
```

You may disable case sensitivity by setting the `ignoreCase` argument to `True`:

```python
Str.contains('This is my name', 'MY', ignoreCase=True)

# True
```

<a name="method-str-contains-all"></a>
#### `Str.containsAll()`

The `Str.containsAll` method determines if the given string contains all of the values in a given list. It accepts `ignoreCase` too:

```python
Str.containsAll('This is my name', ['my', 'name'])

# True
```

<a name="method-deduplicate"></a>
#### `Str.deduplicate()`

The `Str.deduplicate` method replaces consecutive instances of a character with a single instance of that character in the given string. By default, the method deduplicates spaces:

```python
Str.deduplicate('The   Laravel   Framework')

# 'The Laravel Framework'
```

You may specify a different character to deduplicate by passing it in as the second argument:

```python
Str.deduplicate('The---Laravel---Framework', '-')

# 'The-Laravel-Framework'
```

<a name="method-str-doesnt-contain"></a>
#### `Str.doesntContain()`

The `Str.doesntContain` method determines if the given string doesn't contain the given value, or any of a list of values. It accepts `ignoreCase` too:

```python
Str.doesntContain('This is name', 'my')

# True
```

<a name="method-str-doesnt-end-with"></a>
#### `Str.doesntEndWith()`

The `Str.doesntEndWith` method determines if the given string doesn't end with the given value:

```python
Str.doesntEndWith('This is my name', 'dog')

# True
```

You may also pass a list of values to determine if the given string doesn't end with any of the values in the list:

```python
Str.doesntEndWith('This is my name', ['this', 'foo'])

# True

Str.doesntEndWith('This is my name', ['name', 'foo'])

# False
```

<a name="method-str-doesnt-start-with"></a>
#### `Str.doesntStartWith()`

The `Str.doesntStartWith` method determines if the given string doesn't begin with the given value:

```python
Str.doesntStartWith('This is my name', 'That')

# True
```

If a list of possible values is passed, the `doesntStartWith` method will return `True` if the string doesn't begin with any of the given values:

```python
Str.doesntStartWith('This is my name', ['What', 'That', 'There'])

# True
```

<a name="method-ends-with"></a>
#### `Str.endsWith()`

The `Str.endsWith` method determines if the given string ends with the given value. You may also pass a list of values; it returns `True` if the string ends with any of them:

```python
Str.endsWith('This is my name', 'name')

# True

Str.endsWith('This is my name', ['name', 'foo'])

# True
```

<a name="method-excerpt"></a>
#### `Str.excerpt()`

The `Str.excerpt` method extracts an excerpt from a given string that matches the first instance of a phrase within that string:

```python
Str.excerpt('This is my name', 'my', {'radius': 3})

# '...is my na...'
```

The `radius` option, which defaults to `100`, allows you to define the number of characters that should appear on each side of the truncated string.

In addition, you may use the `omission` option to define the string that will be prepended and appended to the truncated string:

```python
Str.excerpt('This is my name', 'name', {'radius': 3, 'omission': '(...) '})

# '(...) my name'
```

If the phrase is not found, `None` is returned.

<a name="method-str-finish"></a>
#### `Str.finish()`

The `Str.finish` method adds a single instance of the given value to a string if it does not already end with that value:

```python
Str.finish('this/string', '/')

# 'this/string/'

Str.finish('this/string/', '/')

# 'this/string/'
```

> [!WARNING]
> `Str.finish` and `Str.start` treat their second argument as a set of characters, not a whole suffix or prefix: any of those characters at the end (or start) are removed before the value is added. With a single character, as above, this is the same as Laravel; with several, `Str.start('bad', 'ab')` returns `'abd'`.

<a name="method-str-from-base64"></a>
#### `Str.fromBase64()`

The `Str.fromBase64` method converts the given Base64 string:

```python
Str.fromBase64('TGFyYXZlbA==')

# 'Laravel'
```

<a name="method-str-headline"></a>
#### `Str.headline()`

The `Str.headline` method will convert strings delimited by casing, hyphens, or underscores into a space delimited string with each word's first letter capitalized:

```python
Str.headline('steve_jobs')

# 'Steve Jobs'

Str.headline('EmailNotificationSent')

# 'Email Notification Sent'
```

<a name="method-str-inline-markdown"></a>
#### `Str.inlineMarkdown()`

The `Str.inlineMarkdown` method converts Markdown into HTML, like [Str.markdown](#method-str-markdown), but without the `<p>` element that wraps a single paragraph. This makes it suitable for a short line of text:

```python
Str.inlineMarkdown('**Venom**')

# '<strong>Venom</strong>'
```

Text with more than one paragraph keeps its `<p>` elements.

> [!NOTE]
> `Str.markdown` and `Str.inlineMarkdown` use the `markdown` package, which Venom does not install for you. Install it with `pip install markdown`. Without it, both methods raise an `ImportError` that says so.

<a name="method-str-is"></a>
#### `Str.is_()`

The `Str.is_` method determines if a given string matches a given pattern. Asterisks may be used as wildcard values. The name has a trailing underscore because `is` is a reserved word in Python:

```python
Str.is_('foo*', 'foobar')

# True

Str.is_('baz*', 'foobar')

# False
```

You may disable case sensitivity by setting the `ignoreCase` argument to `True`:

```python
Str.is_('*.jpg', 'photo.JPG', ignoreCase=True)

# True
```

<a name="method-str-is-ascii"></a>
#### `Str.isAscii()`

The `Str.isAscii` method determines if a given string is 7 bit ASCII:

```python
Str.isAscii('Taylor')

# True

Str.isAscii('ü')

# False
```

<a name="method-str-is-json"></a>
#### `Str.isJson()`

The `Str.isJson` method determines if the given string is valid JSON:

```python
Str.isJson('[1,2,3]')

# True

Str.isJson('{"first": "John", "last": "Doe"}')

# True

Str.isJson('{first: "John", last: "Doe"}')

# False
```

<a name="method-str-is-match"></a>
#### `Str.isMatch()`

The `Str.isMatch` method returns `True` if the string matches a given regular expression, or any of a list of them:

```python
Str.isMatch(r'foo (.*)', 'foo bar')

# True

Str.isMatch(r'\d+', 'laravel')

# False
```

<a name="method-str-is-ulid"></a>
#### `Str.isUlid()`

The `Str.isUlid` method determines if the given string is a valid ULID:

```python
Str.isUlid('01gd6r360bp37zj17nxb55yv40')

# True

Str.isUlid('laravel')

# False
```

<a name="method-str-is-url"></a>
#### `Str.isUrl()`

The `Str.isUrl` method determines if the given string is a valid URL:

```python
Str.isUrl('http://example.com')

# True

Str.isUrl('laravel')

# False
```

The `isUrl` method considers a wide range of protocols as valid. However, you may specify the protocols that should be considered valid by providing them to the `isUrl` method:

```python
Str.isUrl('http://example.com', ['http', 'https'])
```

<a name="method-str-is-uuid"></a>
#### `Str.isUuid()`

The `Str.isUuid` method determines if the given string is a valid UUID:

```python
Str.isUuid('a0a2a2d2-0b87-4a18-83f2-2529882be2de')

# True

Str.isUuid('laravel')

# False
```

<a name="method-kebab-case"></a>
#### `Str.kebab()`

The `Str.kebab` method converts the given string to `kebab-case`:

```python
Str.kebab('fooBar')

# 'foo-bar'
```

<a name="method-str-lcfirst"></a>
#### `Str.lcfirst()`

The `Str.lcfirst` method returns the given string with the first character lowercased:

```python
Str.lcfirst('Foo Bar')

# 'foo Bar'
```

<a name="method-str-length"></a>
#### `Str.length()`

The `Str.length` method returns the length of the given string:

```python
Str.length('Laravel')

# 7
```

<a name="method-str-limit"></a>
#### `Str.limit()`

The `Str.limit` method truncates the given string to the specified length:

```python
Str.limit('The quick brown fox jumps over the lazy dog', 20)

# 'The quick brown fox...'
```

You may pass a third argument to the method to change the string that will be appended to the end of the truncated string:

```python
Str.limit('The quick brown fox jumps over the lazy dog', 20, ' (...)')

# 'The quick brown fox (...)'
```

If you would like to preserve complete words when truncating the string, you may utilize the `preserveWords` argument. When this argument is `True`, the string will be truncated to the nearest complete word boundary:

```python
Str.limit('The quick brown fox', 12, preserveWords=True)

# 'The quick...'
```

<a name="method-str-lower"></a>
#### `Str.lower()`

The `Str.lower` method converts the given string to lowercase:

```python
Str.lower('LARAVEL')

# 'laravel'
```

<a name="method-str-ltrim"></a>
#### `Str.ltrim()`

The `Str.ltrim` method trims the left side of the string. Like Python's `lstrip`, an optional second argument is the set of characters to remove:

```python
Str.ltrim('  foo bar  ')

# 'foo bar  '
```

<a name="method-str-markdown"></a>
#### `Str.markdown()`

The `Str.markdown` method converts Markdown into HTML. Fenced code blocks and tables are supported:

```python
Str.markdown('# Venom')

# '<h1>Venom</h1>'

Str.markdown('**Venom**')

# '<p><strong>Venom</strong></p>'
```

> [!NOTE]
> `Str.markdown` and `Str.inlineMarkdown` use the `markdown` package, which Venom does not install for you. Install it with `pip install markdown`. Without it, both methods raise an `ImportError` that says so.

The method accepts a second `options` argument, as Laravel's does, but Venom ignores it: the conversion is always the same.

> [!WARNING]
> HTML inside the Markdown is passed through as it is, not escaped. Do not render Markdown supplied by your users without sanitizing the result first.

<a name="method-str-mask"></a>
#### `Str.mask()`

The `Str.mask` method masks a portion of a string with a repeated character, and may be used to obfuscate segments of strings such as email addresses and phone numbers:

```python
Str.mask('taylor@example.com', '*', 3)

# 'tay***************'
```

If needed, you provide a negative number as the third argument to the `mask` method, which will instruct the method to begin masking at the given distance from the end of the string. The fourth argument is the length to mask:

```python
Str.mask('taylor@example.com', '*', -15, 3)

# 'tay***@example.com'
```

<a name="method-str-match"></a>
#### `Str.match()`

The `Str.match` method will return the portion of a string that matches a given regular expression pattern. When the pattern has a group, the first group is returned. An empty string is returned when nothing matches:

```python
Str.match('bar', 'foo bar')

# 'bar'

Str.match(r'foo (.*)', 'foo bar')

# 'bar'
```

<a name="method-str-match-all"></a>
#### `Str.matchAll()`

The `Str.matchAll` method will return a list containing the portions of a string that match a given regular expression pattern:

```python
Str.matchAll('bar', 'bar foo bar')

# ['bar', 'bar']
```

If you specify a matching group within the expression, Venom will return a list of the first matching group's matches:

```python
Str.matchAll(r'f(\w*)', 'bar fun bar fly')

# ['un', 'ly']
```

<a name="method-str-numbers"></a>
#### `Str.numbers()`

The `Str.numbers` method removes all non-numeric characters from a string:

```python
Str.numbers('(555) 123-4567')

# '5551234567'

Str.numbers('L4r4v3l!')

# '443'
```

<a name="method-str-ordered-uuid"></a>
#### `Str.orderedUuid()`

The `Str.orderedUuid` method generates a "timestamp first" UUID that may be efficiently stored in an indexed database column. Each UUID that is generated using this method will be sorted after UUIDs previously generated using the method:

```python
str(Str.orderedUuid())
```

<a name="method-str-padboth"></a>
#### `Str.padBoth()`

The `Str.padBoth` method pads both sides of a string with another string until the final string reaches a desired length:

```python
Str.padBoth('James', 10, '_')

# '__James___'

Str.padBoth('James', 10)

# '  James   '
```

<a name="method-str-padleft"></a>
#### `Str.padLeft()`

The `Str.padLeft` method pads the left side of a string with another string until the final string reaches a desired length:

```python
Str.padLeft('James', 10, '-=')

# '-=-=-James'

Str.padLeft('James', 10)

# '     James'
```

<a name="method-str-padright"></a>
#### `Str.padRight()`

The `Str.padRight` method pads the right side of a string with another string until the final string reaches a desired length:

```python
Str.padRight('James', 10, '-')

# 'James-----'

Str.padRight('James', 10)

# 'James     '
```

<a name="method-str-pascal"></a>
#### `Str.pascal()`

The `Str.pascal` method converts the given string to `PascalCase`:

```python
Str.pascal('foo_bar')

# 'FooBar'
```

<a name="method-str-password"></a>
#### `Str.password()`

The `Str.password` method may be used to generate a secure, random password of a given length. The password will consist of a combination of letters, numbers, and symbols. By default, passwords are 32 characters long:

```python
password = Str.password()

# 'EbJo2vE-AS:U,$%_gkrV4n,q~1xy/-_4'

password = Str.password(12)

# 'qwuar>#V|i]N'
```

The `letters`, `numbers`, `symbols` and `spaces` arguments switch each kind of character on or off:

```python
Str.password(8, symbols=False)
```

<a name="method-str-plural"></a>
#### `Str.plural()`

The `Str.plural` method converts a singular word string to its plural form:

```python
Str.plural('car')

# 'cars'

Str.plural('child')

# 'children'
```

You may provide an integer as the second argument to the function to retrieve the singular or plural form of the string. A list or other sized value is counted:

```python
Str.plural('child', 2)

# 'children'

Str.plural('child', 1)

# 'child'
```

<a name="method-str-plural-studly"></a>
#### `Str.pluralStudly()`

The `Str.pluralStudly` method converts a singular word string formatted in studly caps case to its plural form:

```python
Str.pluralStudly('VerifiedHuman')

# 'VerifiedHumans'
```

You may provide an integer as the second argument to the function to retrieve the singular or plural form of the string:

```python
Str.pluralStudly('VerifiedHuman', 1)

# 'VerifiedHuman'
```

<a name="method-str-position"></a>
#### `Str.position()`

The `Str.position` method returns the position of the first occurrence of a substring in a string. If the substring does not exist in the given string, `None` is returned. An optional third argument is the offset to start searching from:

```python
Str.position('Hello, World!', 'Hello')

# 0

Str.position('Hello, World!', 'W')

# 7
```

<a name="method-str-random"></a>
#### `Str.random()`

The `Str.random` method generates a random string of the specified length (16 by default), using Python's `secrets` module:

```python
random = Str.random(40)
```

During testing, it might be useful to "fake" the value that is returned by the `Str.random` method; see [testing helpers](#testing-helpers).

<a name="method-str-remove"></a>
#### `Str.remove()`

The `Str.remove` method removes the given value or list of values from the string:

```python
Str.remove('e', 'Peter Piper picked a peck of pickled peppers.')

# 'Ptr Pipr pickd a pck of pickld ppprs.'
```

You may also pass `caseSensitive=False` to ignore case when removing strings.

<a name="method-str-repeat"></a>
#### `Str.repeat()`

The `Str.repeat` method repeats the given string:

```python
Str.repeat('a', 5)

# 'aaaaa'
```

<a name="method-str-replace"></a>
#### `Str.replace()`

The `Str.replace` method replaces a given string within the string:

```python
Str.replace('9.x', '10.x', 'Laravel 9.x')

# 'Laravel 10.x'
```

The `replace` method also accepts a `caseSensitive` argument. By default, the `replace` method is case sensitive:

```python
Str.replace('framework', 'Laravel', 'Framework 10.x', caseSensitive=False)

# 'Laravel 10.x'
```

Lists of searches and replacements are paired up:

```python
Str.replace(['a', 'b'], ['1', '2'], 'abc')

# '12c'
```

<a name="method-str-replace-array"></a>
#### `Str.replaceArray()`

The `Str.replaceArray` method replaces a given value in the string sequentially using a list:

```python
Str.replaceArray('?', ['8:30', '9:00'], 'The event will take place between ? and ?')

# 'The event will take place between 8:30 and 9:00'
```

<a name="method-str-replace-end"></a>
#### `Str.replaceEnd()`

The `Str.replaceEnd` method replaces the last occurrence of the given value only if the value appears at the end of the string:

```python
Str.replaceEnd('World', 'Laravel', 'Hello World')

# 'Hello Laravel'

Str.replaceEnd('Hello', 'Laravel', 'Hello World')

# 'Hello World'
```

<a name="method-str-replace-first"></a>
#### `Str.replaceFirst()`

The `Str.replaceFirst` method replaces the first occurrence of a given value in a string:

```python
Str.replaceFirst('the', 'a', 'the quick brown fox jumps over the lazy dog')

# 'a quick brown fox jumps over the lazy dog'
```

<a name="method-str-replace-last"></a>
#### `Str.replaceLast()`

The `Str.replaceLast` method replaces the last occurrence of a given value in a string:

```python
Str.replaceLast('the', 'a', 'the quick brown fox jumps over the lazy dog')

# 'the quick brown fox jumps over a lazy dog'
```

<a name="method-str-replace-matches"></a>
#### `Str.replaceMatches()`

The `Str.replaceMatches` method replaces all portions of a string matching a pattern with the given replacement string:

```python
Str.replaceMatches(r'[^A-Za-z0-9]+', '', '(+1) 501-555-1000')

# '15015551000'
```

The replacement may also be a function, which receives each `re.Match` and returns its replacement:

```python
Str.replaceMatches(r'\d', lambda match: '[' + match.group(0) + ']', '123')

# '[1][2][3]'
```

A fourth argument limits the number of replacements:

```python
Str.replaceMatches(r'\d', 'x', '123', 2)

# 'xx3'
```

<a name="method-str-replace-start"></a>
#### `Str.replaceStart()`

The `Str.replaceStart` method replaces the first occurrence of the given value only if the value appears at the start of the string:

```python
Str.replaceStart('Hello', 'Laravel', 'Hello World')

# 'Laravel World'

Str.replaceStart('World', 'Laravel', 'Hello World')

# 'Hello World'
```

<a name="method-str-reverse"></a>
#### `Str.reverse()`

The `Str.reverse` method reverses the given string:

```python
Str.reverse('Hello World')

# 'dlroW olleH'
```

<a name="method-str-rtrim"></a>
#### `Str.rtrim()`

The `Str.rtrim` method trims the right side of the given string. An optional second argument is the set of characters to remove:

```python
Str.rtrim('  foo bar  ')

# '  foo bar'
```

<a name="method-str-singular"></a>
#### `Str.singular()`

The `Str.singular` method converts a string to its singular form:

```python
Str.singular('cars')

# 'car'

Str.singular('children')

# 'child'
```

<a name="method-str-slug"></a>
#### `Str.slug()`

The `Str.slug` method generates a URL friendly "slug" from the given string:

```python
Str.slug('Laravel 5 Framework', '-')

# 'laravel-5-framework'
```

The separator defaults to `-`. A third argument is a dict of words to replace before the slug is made:

```python
Str.slug('Ada @ Home', '-', {'@': 'at'})

# 'ada-at-home'
```

<a name="method-snake-case"></a>
#### `Str.snake()`

The `Str.snake` method converts the given string to `snake_case`:

```python
Str.snake('fooBar')

# 'foo_bar'

Str.snake('fooBar', '-')

# 'foo-bar'
```

<a name="method-str-squish"></a>
#### `Str.squish()`

The `Str.squish` method removes all extraneous white space from a string, including extraneous white space between words:

```python
Str.squish('    laravel    framework    ')

# 'laravel framework'
```

<a name="method-str-start"></a>
#### `Str.start()`

The `Str.start` method adds a single instance of the given value to a string if it does not already start with that value. See the warning under [Str.finish](#method-str-finish):

```python
Str.start('this/string', '/')

# '/this/string'

Str.start('/this/string', '/')

# '/this/string'
```

<a name="method-starts-with"></a>
#### `Str.startsWith()`

The `Str.startsWith` method determines if the given string begins with the given value. If a list of possible values is passed, it returns `True` if the string begins with any of them:

```python
Str.startsWith('This is my name', 'This')

# True

Str.startsWith('This is my name', ['This', 'That', 'There'])

# True
```

<a name="method-studly-case"></a>
#### `Str.studly()`

The `Str.studly` method converts the given string to `StudlyCase`:

```python
Str.studly('foo_bar')

# 'FooBar'
```

<a name="method-str-substr"></a>
#### `Str.substr()`

The `Str.substr` method returns the portion of string specified by the start and length parameters:

```python
Str.substr('The Laravel Framework', 4, 7)

# 'Laravel'

Str.substr('The Laravel Framework', -9)

# 'Framework'
```

<a name="method-str-substrcount"></a>
#### `Str.substrCount()`

The `Str.substrCount` method returns the number of occurrences of a given value in the given string:

```python
Str.substrCount('If you like ice cream, you will like snow cones.', 'like')

# 2
```

<a name="method-str-substrreplace"></a>
#### `Str.substrReplace()`

The `Str.substrReplace` method replaces text within a portion of a string, starting at the position specified by the third argument and replacing the number of characters specified by the fourth argument. Passing `0` as the fourth argument inserts the string without replacing any characters; leaving it out replaces everything to the end:

```python
Str.substrReplace('1300', ':', 2)

# '13:'

Str.substrReplace('1300', ':', 2, 0)

# '13:00'
```

<a name="method-str-swap"></a>
#### `Str.swap()`

The `Str.swap` method replaces multiple values in the given string:

```python
Str.swap({
    'Tacos': 'Burritos',
    'great': 'fantastic',
}, 'Tacos are great!')

# 'Burritos are fantastic!'
```

<a name="method-take"></a>
#### `Str.take()`

The `Str.take` method returns a specified number of characters from the beginning of a string:

```python
Str.take('Build something amazing!', 5)

# 'Build'
```

<a name="method-title-case"></a>
#### `Str.title()`

The `Str.title` method converts the given string to `Title Case`:

```python
Str.title('a nice title uses the correct case')

# 'A Nice Title Uses The Correct Case'
```

<a name="method-str-to-base64"></a>
#### `Str.toBase64()`

The `Str.toBase64` method converts the given string to Base64:

```python
Str.toBase64('Laravel')

# 'TGFyYXZlbA=='
```

<a name="method-str-to-html-string"></a>
#### `Str.toHtmlString()`

The `Str.toHtmlString` method converts the string to an `HtmlString` from `fang`, which may be displayed in Fang templates without being escaped:

```python
html = Str.toHtmlString('<span class="badge">New</span>')
```

See [HTML entity encoding](/docs/{{version}}/fang#html-entity-encoding) for how Fang prints values that are already HTML.

<a name="method-str-transliterate"></a>
#### `Str.transliterate()`

The `Str.transliterate` method will attempt to convert a given string into its closest ASCII representation:

```python
Str.transliterate('ⓣⓔⓢⓣ@ⓛⓐⓡⓐⓥⓔⓛ.ⓒⓞⓜ')

# 'test@laravel.com'

Str.transliterate('Crème Brûlée')

# 'Creme Brulee'
```

Characters that have no ASCII form are replaced with `?`, or with the value of the `unknown` argument:

```python
Str.transliterate('Привет', unknown='*')

# '******'
```

The full signature is `Str.transliterate(value, unknown='?', strict=False)`. By default, a loose accent mark (a combining character that follows its letter) is dropped. With `strict=True`, it is replaced with the `unknown` value too:

```python
Str.transliterate('e\u0301', strict=True)

# 'e?'
```

<a name="method-str-trim"></a>
#### `Str.trim()`

The `Str.trim` method strips whitespace (or other characters) from the beginning and end of the given string:

```python
Str.trim('  foo bar  ')

# 'foo bar'

Str.trim('--foo--', '-')

# 'foo'
```

<a name="method-str-ucfirst"></a>
#### `Str.ucfirst()`

The `Str.ucfirst` method returns the given string with the first character capitalized:

```python
Str.ucfirst('foo bar')

# 'Foo bar'
```

<a name="method-str-ucsplit"></a>
#### `Str.ucsplit()`

The `Str.ucsplit` method splits the given string into a list by uppercase characters:

```python
Str.ucsplit('FooBar')

# ['Foo', 'Bar']
```

<a name="method-str-ucwords"></a>
#### `Str.ucwords()`

The `Str.ucwords` method converts the first character of each word in the given string to uppercase:

```python
Str.ucwords('hello world')

# 'Hello World'
```

<a name="method-str-ulid"></a>
#### `Str.ulid()`

The `Str.ulid` method generates a ULID, which is a compact, time-ordered unique identifier:

```python
Str.ulid()

# '01gd6r360bp37zj17nxb55yv40'
```

<a name="method-str-unwrap"></a>
#### `Str.unwrap()`

The `Str.unwrap` method removes the specified strings from the beginning and end of a given string:

```python
Str.unwrap('-Laravel-', '-')

# 'Laravel'

Str.unwrap('{framework: "Laravel"}', '{', '}')

# 'framework: "Laravel"'
```

<a name="method-str-upper"></a>
#### `Str.upper()`

The `Str.upper` method converts the given string to uppercase:

```python
Str.upper('laravel')

# 'LARAVEL'
```

<a name="method-str-uuid"></a>
#### `Str.uuid()`

The `Str.uuid` method generates a UUID (version 4), as a string:

```python
Str.uuid()
```

During testing, it might be useful to "fake" the value that is returned by the `Str.uuid` method; see [testing helpers](#testing-helpers).

<a name="method-str-uuid7"></a>
#### `Str.uuid7()`

The `Str.uuid7` method generates a UUID (version 7), whose leading part is a timestamp, so later values sort after earlier ones:

```python
Str.uuid7()
```

<a name="method-str-word-count"></a>
#### `Str.wordCount()`

The `Str.wordCount` method returns the number of words that a string contains:

```python
Str.wordCount('Hello, world!')

# 2
```

<a name="method-str-word-wrap"></a>
#### `Str.wordWrap()`

The `Str.wordWrap` method wraps a string to a given number of characters:

```python
Str.wordWrap('The quick brown fox jumped over the lazy dog.', 20, "<br />\n")

# 'The quick brown fox<br />\njumped over the lazy<br />\ndog.'
```

Pass `cutLongWords=True` to break words longer than the width.

<a name="method-str-words"></a>
#### `Str.words()`

The `Str.words` method limits the number of words in a string. An additional string may be passed to this method via its third argument to specify which string should be appended to the end of the truncated string:

```python
Str.words('Perfectly balanced, as all things should be.', 3, ' >>>')

# 'Perfectly balanced, as >>>'
```

<a name="method-str-wrap"></a>
#### `Str.wrap()`

The `Str.wrap` method wraps the given string with an additional string or a pair of strings:

```python
Str.wrap('Laravel', '"')

# '"Laravel"'

Str.wrap('is', 'This ', ' Laravel!')

# 'This is Laravel!'
```

<a name="method-str"></a>
#### `Str.of()`

The `Str.of` method returns a new `Stringable` instance of the given string. See [fluent strings](#fluent-strings).

```python
string = Str.of('Taylor').append(' Otwell')

# 'Taylor Otwell'
```

<a name="fluent-strings"></a>
## Fluent Strings

Fluent strings provide a more fluent, object-oriented interface for working with string values, allowing you to chain multiple string operations together using a more readable syntax compared to traditional string operations.

Every `Str` method above is also a method of `Stringable`, called without the string argument. Methods that produce a string return a new `Stringable`, so calls chain; methods that answer a question return a plain value:

```python
from venom import Str

Str.of('  Laravel  ').trim().replace('Laravel', 'Venom').upper()

# Stringable('VENOM')

Str.of('This is my name').contains('my')

# True
```

A `Stringable` compares equal to the plain string it holds, supports `len()` and `+`, and is falsy when empty. Call `str(value)` or `toString()` to get a plain `str` back, for example before storing it.

> [!NOTE]
> `numbers`, `repeat`, `transliterate`, `markdown` and `inlineMarkdown` return a plain `str` when called on a `Stringable`, so the fluent methods are not available on their result. Wrap it in `Str.of(...)` to keep chaining.

> [!NOTE]
> Laravel's global `str()` helper is not exported from `venom`. Use `Str.of(...)`.

<a name="method-fluent-str-append"></a>
#### `append`

The `append` method appends the given values to the string:

```python
Str.of('Taylor').append(' Otwell')

# 'Taylor Otwell'
```

<a name="method-fluent-str-basename"></a>
#### `basename`

The `basename` method will return the trailing name component of the given string. If needed, you may provide an "extension" that will be removed from the trailing component:

```python
Str.of('/foo/bar/baz').basename()

# 'baz'

Str.of('/foo/bar/baz.jpg').basename('.jpg')

# 'baz'
```

<a name="method-fluent-str-class-basename"></a>
#### `classBasename`

The `classBasename` method returns the class name of the given dotted path, with the module path removed:

```python
Str.of('venom.support.str.Stringable').classBasename()

# 'Stringable'
```

> [!NOTE]
> Laravel splits a class name on its namespace backslashes. Venom splits on dots, the separator of a Python module path.

<a name="method-fluent-str-dirname"></a>
#### `dirname`

The `dirname` method returns the parent directory portion of the given string. If necessary, you may specify how many directory levels you wish to trim from the string:

```python
Str.of('/foo/bar/baz').dirname()

# '/foo/bar'

Str.of('/foo/bar/baz').dirname(2)

# '/foo'
```

<a name="method-fluent-str-dump"></a>
#### `dump`

The `dump` method prints the current value and returns the string, so it can sit in the middle of a chain while you debug:

```python
Str.of('Laravel').upper().dump().append('!')
```

<a name="method-fluent-str-exactly"></a>
#### `exactly`

The `exactly` method determines if the given string is an exact match with another string:

```python
Str.of('Laravel').exactly('Laravel')

# True
```

<a name="method-fluent-str-explode"></a>
#### `explode`

The `explode` method splits the string by the given delimiter and returns a list containing each section of the split string. An optional second argument limits the number of pieces:

```python
Str.of('foo bar baz').explode(' ')

# ['foo', 'bar', 'baz']
```

<a name="method-fluent-str-is-empty"></a>
#### `isEmpty`

The `isEmpty` method determines if the given string is empty:

```python
Str.of('  ').trim().isEmpty()

# True
```

<a name="method-fluent-str-is-not-empty"></a>
#### `isNotEmpty`

The `isNotEmpty` method determines if the given string is not empty:

```python
Str.of('Laravel').isNotEmpty()

# True
```

<a name="method-fluent-str-new-line"></a>
#### `newLine`

The `newLine` method appends an "end of line" character to a string. You may pass how many to add:

```python
Str.of('Laravel').newLine().append('Framework')

# 'Laravel\nFramework'
```

<a name="method-fluent-str-pipe"></a>
#### `pipe`

The `pipe` method allows you to transform the string by passing its current value to the given function:

```python
Str.of('Laravel').pipe(lambda value: 'Checksum: ' + value.upper())

# 'Checksum: LARAVEL'
```

<a name="method-fluent-str-prepend"></a>
#### `prepend`

The `prepend` method prepends the given values onto the string:

```python
Str.of('Framework').prepend('Laravel ')

# 'Laravel Framework'
```

<a name="method-fluent-str-scan"></a>
#### `scan`

The `scan` method returns every match of a regular expression, like [Str.matchAll](#method-str-match-all):

```python
Str.of('a1 b2').scan(r'\d')

# ['1', '2']
```

<a name="method-fluent-str-split"></a>
#### `split`

The `split` method splits a string into a list using a regular expression, dropping empty pieces:

```python
Str.of('one, two, three').split(r'[\s,]+')

# ['one', 'two', 'three']
```

Given an integer, it splits the string into chunks of that length:

```python
Str.of('foobarbaz').split(3)

# ['foo', 'bar', 'baz']
```

<a name="method-fluent-str-tap"></a>
#### `tap`

The `tap` method passes the string to the given function, allowing you to examine and interact with the string while not affecting the string itself. The original string is returned by the `tap` method regardless of what is returned by the function:

```python
Str.of('Laravel').append(' Framework').tap(lambda string: print('String after append: ' + str(string))).upper()

# 'LARAVEL FRAMEWORK'
```

<a name="method-fluent-str-test"></a>
#### `test`

The `test` method determines if a string matches the given regular expression pattern:

```python
Str.of('Laravel Framework').test(r'Laravel')

# True
```

<a name="method-fluent-str-to-boolean"></a>
#### `toBoolean`

The `toBoolean` method returns `True` for `"1"`, `"true"`, `"on"` and `"yes"` (in any case), and `False` for everything else:

```python
Str.of('yes').toBoolean()

# True
```

<a name="method-fluent-str-to-date"></a>
#### `toDate`

The `toDate` method converts the string to a `Carbon` instance. See [dates](/docs/{{version}}/dates) for what you can do with it:

```python
Str.of('2026-12-09 14:30').toDate().format('Y-m-d H:i')

# '2026-12-09 14:30'
```

The full signature is `toDate(phpFormat=None, tz=None)`. Without a format, the string is parsed with `Carbon.parse`. Pass a format, written with the [format characters Laravel uses](/docs/{{version}}/dates#format-characters), to read the string with `Carbon.createFromFormat` instead, and a timezone as the second argument if needed:

```python
Str.of('09/12/2026').toDate('d/m/Y').format('Y-m-d')

# '2026-12-09'

Str.of('09/12/2026 14:30').toDate('d/m/Y H:i', 'Africa/Lagos')
```

<a name="method-fluent-str-to-float"></a>
#### `toFloat`

The `toFloat` method converts the string to a float, or `0.0` when it is not a number:

```python
Str.of('1.5').toFloat()

# 1.5
```

<a name="method-fluent-str-to-integer"></a>
#### `toInteger`

The `toInteger` method converts the string to an integer, or `0` when it is not a whole number:

```python
Str.of('5').toInteger()

# 5
```

<a name="method-fluent-str-to-string"></a>
#### `toString`

The `toString` method returns the plain `str`, the same as `str(value)`:

```python
Str.of('Laravel').upper().toString()

# 'LARAVEL'
```

<a name="method-fluent-str-unless"></a>
#### `unless`

The `unless` method invokes the given function if the condition is false. The function receives the fluent string instance. A third argument is a function that runs when the condition is true:

```python
Str.of('Taylor').unless(False, lambda string: string.append(' Otwell'))

# 'Taylor Otwell'
```

<a name="method-fluent-str-when"></a>
#### `when`

The `when` method invokes the given function if a given condition is true. The function will receive the fluent string instance:

```python
Str.of('Taylor').when(True, lambda string: string.append(' Otwell'))

# 'Taylor Otwell'
```

If necessary, you may pass another function as the third parameter to the `when` method. This function will execute if the condition parameter evaluates to false.

<a name="method-fluent-str-when-contains"></a>
#### `whenContains`

The `whenContains` method invokes the given function if the string contains the given value, or any of a list of values:

```python
Str.of('tony stark').whenContains('tony', lambda string: string.title())

# 'Tony Stark'
```

<a name="method-fluent-str-when-empty"></a>
#### `whenEmpty`

The `whenEmpty` method invokes the given function if the string is empty:

```python
Str.of('  ').trim().whenEmpty(lambda string: string.prepend('Laravel'))

# 'Laravel'
```

<a name="method-fluent-str-when-ends-with"></a>
#### `whenEndsWith`

The `whenEndsWith` method invokes the given function if the string ends with the given value:

```python
Str.of('disney world').whenEndsWith('world', lambda string: string.title())

# 'Disney World'
```

<a name="method-fluent-str-when-exactly"></a>
#### `whenExactly`

The `whenExactly` method invokes the given function if the string exactly matches the given string. The function will receive the fluent string instance:

```python
Str.of('laravel').whenExactly('laravel', lambda string: string.title())

# 'Laravel'
```

The comparison is case sensitive, so `Str.of('laravel').whenExactly('Laravel', ...)` leaves the string as it is.

<a name="method-fluent-str-when-is"></a>
#### `whenIs`

The `whenIs` method invokes the given function if the string matches a given pattern. Asterisks may be used as wildcard values, and you may pass a list of patterns. The function will receive the fluent string instance:

```python
Str.of('foo/bar').whenIs('foo/*', lambda string: string.append('/baz'))

# 'foo/bar/baz'
```

The patterns work as they do for [Str.is_](#method-str-is).

<a name="method-fluent-str-when-is-ascii"></a>
#### `whenIsAscii`

The `whenIsAscii` method invokes the given function if the string is 7 bit ASCII. The function will receive the fluent string instance:

```python
Str.of('laravel').whenIsAscii(lambda string: string.title())

# 'Laravel'
```

<a name="method-fluent-str-when-not-empty"></a>
#### `whenNotEmpty`

The `whenNotEmpty` method invokes the given function if the string is not empty:

```python
Str.of('Framework').whenNotEmpty(lambda string: string.prepend('Laravel '))

# 'Laravel Framework'
```

<a name="method-fluent-str-when-not-exactly"></a>
#### `whenNotExactly`

The `whenNotExactly` method invokes the given function if the string does not exactly match the given string. The function will receive the fluent string instance:

```python
Str.of('framework').whenNotExactly('laravel', lambda string: string.title())

# 'Framework'
```

<a name="method-fluent-str-when-starts-with"></a>
#### `whenStartsWith`

The `whenStartsWith` method invokes the given function if the string starts with the given value:

```python
Str.of('disney world').whenStartsWith('disney', lambda string: string.title())

# 'Disney World'
```

<a name="testing-helpers"></a>
## Testing Helpers

`Str.uuid` and `Str.random` can be told what to return, so tests can assert on exact values.

`Str.createUuidsUsing` takes a function that returns the next UUID, and `Str.createUuidsUsingSequence` takes a list that is handed out in order (with an optional function for when it runs out):

```python
from venom import Str

Str.createUuidsUsing(lambda: 'eadbfeac-5258-45c2-bab7-ccb9b5ef74f9')

Str.createUuidsUsingSequence(['first-uuid', 'second-uuid'])
```

`Str.freezeUuids` makes every later call return the same UUID, and returns it. Given a function, it freezes only while the function runs:

```python
uuid = Str.freezeUuids()

Str.freezeUuids(lambda uuid: assertEqual(Str.uuid(), uuid))
```

`Str.createUuidsNormally()` restores real UUIDs.

Random strings work the same way, with `Str.createRandomStringsUsing` (the function receives the requested length), `Str.createRandomStringsUsingSequence` and `Str.createRandomStringsNormally`:

```python
Str.createRandomStringsUsing(lambda length: 'x' * length)

Str.random(3)

# 'xxx'

Str.createRandomStringsUsingSequence(['first', 'second'])

Str.createRandomStringsNormally()
```
