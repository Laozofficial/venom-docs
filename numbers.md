# Numbers

- [Introduction](#introduction)
    - [Locales](#locales)
- [Available Methods](#available-methods)
- [Method Listing](#method-listing)

<a name="introduction"></a>
## Introduction

Venom includes a set of functions for formatting and reading numbers: thousands separators, percentages, currencies, file sizes, human readable amounts, ordinals and numbers spelled out in words. They are static methods on the `Number` class:

```python
from venom import Number

Number.format(100000)

# '100,000'
```

Every method returns a new value; none of them changes the number you pass in. For working with strings, see [strings](/docs/{{version}}/strings).

<a name="locales"></a>
### Locales

Formatting is English only: a comma separates thousands, a dot comes before decimals, and spelled out numbers are English words.

> [!NOTE]
> Laravel's number helpers take a `locale` argument (and `Number.currency` an `in` argument) and offer `useLocale`, `withLocale`, `defaultLocale` and `withCurrency`. Venom's `Number` has none of these. No method accepts a locale, and passing one raises a `TypeError`.

<a name="available-methods"></a>
## Available Methods

<div class="collection-method-list" markdown="1">

[Number.abbreviate](#method-number-abbreviate)
[Number.clamp](#method-number-clamp)
[Number.currency](#method-number-currency)
[Number.defaultCurrency](#method-number-default-currency)
[Number.fileSize](#method-number-file-size)
[Number.forHumans](#method-number-for-humans)
[Number.format](#method-number-format)
[Number.ordinal](#method-number-ordinal)
[Number.pairs](#method-number-pairs)
[Number.parseFloat](#method-number-parse-float)
[Number.parseInt](#method-number-parse-int)
[Number.percentage](#method-number-percentage)
[Number.spell](#method-number-spell)
[Number.spellOrdinal](#method-number-spell-ordinal)
[Number.trim](#method-number-trim)
[Number.useCurrency](#method-number-use-currency)

</div>

<a name="method-listing"></a>
## Method Listing

<a name="method-number-abbreviate"></a>
#### `Number.abbreviate()`

The `Number.abbreviate` method returns the human readable format of the provided numerical value, with an abbreviation for the units (`K`, `M`, `B`, `T` and `Q`):

```python
from venom import Number

Number.abbreviate(1000)

# '1K'

Number.abbreviate(489939)

# '490K'

Number.abbreviate(1230000, precision=2)

# '1.23M'
```

The full signature is `Number.abbreviate(number, precision=0, maxPrecision=None)`. It is [Number.forHumans](#method-number-for-humans) with `abbreviate=True`.

<a name="method-number-clamp"></a>
#### `Number.clamp()`

The `Number.clamp` method ensures a given number stays within a specified range. If the number is lower than the minimum, the minimum value is returned. If the number is higher than the maximum, the maximum value is returned:

```python
from venom import Number

Number.clamp(105, 0, 100)

# 100

Number.clamp(-5, 0, 100)

# 0

Number.clamp(30, 0, 100)

# 30
```

<a name="method-number-currency"></a>
#### `Number.currency()`

The `Number.currency` method returns the currency representation of the given value as a string, with two decimals:

```python
from venom import Number

Number.currency(1000)

# '$1,000.00'

Number.currency(1000, 'EUR')

# '€1,000.00'

Number.currency(1000, 'NGN')

# '₦1,000.00'

Number.currency(-1234.5)

# '-$1,234.50'
```

The full signature is `Number.currency(amount, currency=None, precision=2)`. Without a currency, the [default currency](#method-number-default-currency) is used. The code is not case sensitive, and you may change the number of decimals with `precision`:

```python
Number.currency(1000, 'eur', precision=0)

# '€1,000'
```

`Number.currency` knows the symbols of these currencies:

| Code | Symbol |
| --- | --- |
| `USD` | `$` |
| `EUR` | `€` |
| `GBP` | `£` |
| `NGN` | `₦` |
| `JPY` | `¥` |
| `INR` | `₹` |
| `GHS` | `GH₵` |
| `KES` | `KSh` |
| `ZAR` | `R` |
| `CAD` | `CA$` |
| `AUD` | `A$` |
| `CNY` | `CN¥` |

Any other code is printed in front of the amount, followed by a space:

```python
Number.currency(1000, 'CHF')

# 'CHF 1,000.00'
```

<a name="method-number-default-currency"></a>
#### `Number.defaultCurrency()`

The `Number.defaultCurrency` method returns the default currency being used by the `Number` class. It is `'USD'` until you change it with [Number.useCurrency](#method-number-use-currency):

```python
from venom import Number

Number.defaultCurrency()

# 'USD'
```

<a name="method-number-file-size"></a>
#### `Number.fileSize()`

The `Number.fileSize` method returns the file size representation of the given byte value as a string. Sizes are counted in steps of 1024, from `B` up to `YB`:

```python
from venom import Number

Number.fileSize(1024)

# '1 KB'

Number.fileSize(1024 * 1024)

# '1 MB'

Number.fileSize(1024, precision=2)

# '1.00 KB'
```

The full signature is `Number.fileSize(bytes, precision=0, maxPrecision=None)`. With the default precision the size is rounded to a whole number, so use `maxPrecision` to show decimals only when there are some:

```python
Number.fileSize(1536)

# '2 KB'

Number.fileSize(1536, maxPrecision=2)

# '1.5 KB'
```

<a name="method-number-for-humans"></a>
#### `Number.forHumans()`

The `Number.forHumans` method returns the human readable format of the provided numerical value, using the words `thousand`, `million`, `billion`, `trillion` and `quadrillion`:

```python
from venom import Number

Number.forHumans(1000)

# '1 thousand'

Number.forHumans(489939)

# '490 thousand'

Number.forHumans(1230000, precision=2)

# '1.23 million'
```

The full signature is `Number.forHumans(number, precision=0, maxPrecision=None, abbreviate=False)`. Numbers below one thousand are formatted as they are, and negative numbers keep their sign:

```python
Number.forHumans(999)

# '999'

Number.forHumans(-1500000, precision=1)

# '-1.5 million'
```

<a name="method-number-format"></a>
#### `Number.format()`

The `Number.format` method formats the given number with a comma between thousands:

```python
from venom import Number

Number.format(100000)

# '100,000'

Number.format(100000, precision=2)

# '100,000.00'

Number.format(100000.123, maxPrecision=2)

# '100,000.12'
```

The full signature is `Number.format(number, precision=None, maxPrecision=None)`. `precision` always prints that many decimals; `maxPrecision` prints at most that many and drops trailing zeros. With neither, a whole number prints without decimals and any other number prints its decimals as they are:

```python
Number.format(1234.5)

# '1,234.5'

Number.format(25.0)

# '25'
```

<a name="method-number-ordinal"></a>
#### `Number.ordinal()`

The `Number.ordinal` method returns a number's ordinal representation:

```python
from venom import Number

Number.ordinal(1)

# '1st'

Number.ordinal(2)

# '2nd'

Number.ordinal(21)

# '21st'

Number.ordinal(11)

# '11th'
```

<a name="method-number-pairs"></a>
#### `Number.pairs()`

The `Number.pairs` method generates a list of number pairs (sub-ranges) based on a specified range and step value. This can be useful for dividing a larger range of numbers into smaller ranges for things like pagination or batching tasks:

```python
from venom import Number

Number.pairs(25, 10)

# [[1, 10], [11, 20], [21, 25]]
```

The full signature is `Number.pairs(to, by, offset=1)`. The `offset` is added to the start of each pair; with an offset of `0`, each pair starts where the last one ended:

```python
Number.pairs(25, 10, offset=0)

# [[0, 10], [10, 20], [20, 25]]
```

<a name="method-number-parse-float"></a>
#### `Number.parseFloat()`

The `Number.parseFloat` method reads a float from a string. Commas between thousands and surrounding spaces are allowed. When the value is not a number, `None` is returned:

```python
from venom import Number

Number.parseFloat('1,234.5')

# 1234.5

Number.parseFloat('abc')

# None
```

<a name="method-number-parse-int"></a>
#### `Number.parseInt()`

The `Number.parseInt` method reads an integer from a string. Commas between thousands and surrounding spaces are allowed. When the value is not a whole number, `None` is returned:

```python
from venom import Number

Number.parseInt('10,000')

# 10000

Number.parseInt('10.5')

# None
```

<a name="method-number-percentage"></a>
#### `Number.percentage()`

The `Number.percentage` method returns the percentage representation of the given value as a string:

```python
from venom import Number

Number.percentage(10)

# '10%'

Number.percentage(10, precision=2)

# '10.00%'

Number.percentage(10.123, maxPrecision=2)

# '10.12%'
```

The full signature is `Number.percentage(number, precision=0, maxPrecision=None)`. The number is already a percentage: `Number.percentage(10)` is `'10%'`, not `'1000%'`.

<a name="method-number-spell"></a>
#### `Number.spell()`

The `Number.spell` method transforms the given number into a string of words:

```python
from venom import Number

Number.spell(102)

# 'one hundred two'

Number.spell(88)

# 'eighty-eight'
```

The full signature is `Number.spell(number, after=None, until=None)`. The `after` argument lets you specify a value after which all numbers should be spelled out. Numbers up to and including it stay digits:

```python
Number.spell(10, after=10)

# '10'

Number.spell(11, after=10)

# 'eleven'
```

The `until` argument lets you specify a value before which all numbers should be spelled out. Numbers from it onwards stay digits:

```python
Number.spell(5, until=10)

# 'five'

Number.spell(10, until=10)

# '10'
```

Numbers that stay digits are formatted like [Number.format](#method-number-format), so `Number.spell(1000, until=1000)` is `'1,000'`. Spelling works on whole numbers: a fraction is dropped, so `Number.spell(1.9)` is `'one'`.

<a name="method-number-spell-ordinal"></a>
#### `Number.spellOrdinal()`

The `Number.spellOrdinal` method returns the number's ordinal representation as a string of words:

```python
from venom import Number

Number.spellOrdinal(1)

# 'first'

Number.spellOrdinal(2)

# 'second'

Number.spellOrdinal(21)

# 'twenty-first'
```

<a name="method-number-trim"></a>
#### `Number.trim()`

The `Number.trim` method removes any trailing zero digits after the decimal point of the given number. A whole number comes back as an `int`, anything else as a `float`:

```python
from venom import Number

Number.trim(12.0)

# 12

Number.trim(12.30)

# 12.3
```

<a name="method-number-use-currency"></a>
#### `Number.useCurrency()`

The `Number.useCurrency` method sets the default currency for [Number.currency](#method-number-currency). The change applies to every later call in the process, so a service provider's [boot method](/docs/{{version}}/providers#the-boot-method) is a good place for it:

```python
from venom import Number

Number.useCurrency('NGN')

Number.currency(1000)

# '₦1,000.00'
```
