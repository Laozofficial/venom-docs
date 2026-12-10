# Dates and Time

- [Introduction](#introduction)
    - [Carbon and Python's datetime](#carbon-and-datetime)
    - [The now and today Helpers](#the-now-and-today-helpers)
- [Creating Dates](#creating-dates)
    - [Parsing Strings](#parsing-strings)
    - [Creating From Parts](#creating-from-parts)
    - [Creating From a Format](#creating-from-a-format)
    - [Creating From a Timestamp](#creating-from-a-timestamp)
    - [Creating From a datetime](#creating-from-a-datetime)
- [Testing Time](#testing-time)
- [Timezones](#timezones)
- [Setters](#setters)
- [Adding and Subtracting](#adding-and-subtracting)
    - [Month and Year Overflow](#month-and-year-overflow)
    - [Weekdays](#adding-weekdays)
- [Start and End Of](#start-and-end-of)
    - [The Start of the Week](#the-start-of-the-week)
- [Moving to a Day](#moving-to-a-day)
- [Rounding](#rounding)
- [Getters](#getters)
- [Comparisons](#comparisons)
    - [Comparing Two Dates](#comparing-two-dates)
    - [Ranges, Minimum and Maximum](#ranges-minimum-and-maximum)
    - [Checking the Date](#checking-the-date)
    - [Same and Current](#same-and-current)
- [Differences](#differences)
    - [Differences in Units](#differences-in-units)
    - [Counting Days](#counting-days)
    - [Differences for Humans](#differences-for-humans)
- [Formatting](#formatting)
    - [Format Characters](#format-characters)
    - [Python's strftime](#strftime)
    - [ISO Format Tokens](#iso-format-tokens)
    - [Common Formats](#common-formats)
    - [Arrays and Conversions](#arrays-and-conversions)
- [Constants](#constants)
- [Dates on Models](#dates-on-models)

<a name="introduction"></a>
## Introduction

Working with dates means adding days, finding the start of a month, comparing two moments and printing "3 hours ago". Venom gives you one class for all of it: `Carbon`. If you have used Laravel, you already know the API: the names are the ones you use there, such as `addDays`, `startOfMonth`, `isPast`, `diffForHumans` and `format('Y-m-d')`.

Venom's `Carbon` is Venom's own class, written in Python on top of the standard library's `datetime` and `zoneinfo` modules. It needs no outside package.

You may import it from the `venom` package or from its own module:

```python
from venom import Carbon

from venom.support.carbon import Carbon
```

A quick tour:

```python
from venom import Carbon

date = Carbon.parse('2026-12-09 14:30:15')

date.addDays(7).startOfDay().toDateString()

# '2026-12-16'

date.format('l jS F Y')

# 'Wednesday 9th December 2026'
```

The examples on this page assume the application's timezone is `UTC`. Unless an example says otherwise, `date` is Wednesday, 9 December 2026, at 14:30:15, and the clock is [frozen](#testing-time) at the same moment:

```python
Carbon.setTestNow('2026-12-09 14:30:15')

date = Carbon.create(2026, 12, 9, 14, 30, 15)
```

<a name="carbon-and-datetime"></a>
### Carbon and Python's datetime

`Carbon` is a subclass of `datetime.datetime`, so a `Carbon` instance is a `datetime`. You may pass one to any Python code or library that expects a `datetime`, and the attributes and methods you know from `datetime` (`year`, `month`, `hour`, `isoformat()`, `weekday()`, `replace()` and so on) are still there:

```python
import datetime

isinstance(date, datetime.datetime)

# True

date.isoformat()

# '2026-12-09T14:30:15+00:00'
```

Adding a `timedelta` gives you a `Carbon`, and subtracting one date from another gives you a `timedelta`, as it does with `datetime`:

```python
date + datetime.timedelta(hours=2)

# Carbon(2026-12-09 16:30:15 UTC)

date - Carbon.create(2026, 12, 1)

# datetime.timedelta(days=8, seconds=52215)
```

A `Carbon` carries a timezone. When you create one without naming a timezone, Venom uses `config('app.timezone')` from your application's [configuration](/docs/{{version}}/configuration#introduction). Outside a Venom application, the default is UTC.

> [!NOTE]
> Laravel's `Carbon` is mutable: `$date->addDay()` changes `$date`. Venom's `Carbon` is immutable, like Laravel's `CarbonImmutable`: every method that changes a date returns a new instance and leaves the original alone. Write `date = date.addDay()` when you want to keep the result. `copy()` and `clone()` exist for familiarity; since a `Carbon` never changes, they return the same instance.

A few names mean something different on `Carbon` than on `datetime`. Keep these in mind when you hand a `Carbon` to code that was written for `datetime`:

- `timestamp` is a property that returns an `int`, as in Laravel (`date.timestamp`). On `datetime` it is a method, so code that calls `value.timestamp()` fails with a `Carbon`. Use `date.timestampValue()` for the float, or pass `date.toDateTime()` to such code.
- `min()` and `max()` are instance methods that compare two dates. The `datetime.min` and `datetime.max` class constants are not available through `Carbon`; use `datetime.datetime.min` instead.
- `Carbon.now()` and `Carbon.today()` take a timezone and use the application's timezone by default. `Carbon.today()` returns midnight as a `Carbon`.
- `str(date)` returns `'2026-12-09 14:30:15'` (the same as `toDateTimeString()`), not the ISO form `str()` gives for a `datetime`.
- Like a `datetime`, a `Carbon` is not JSON serializable by `json.dumps`; call `toJSON()` or another formatting method first.

<a name="the-now-and-today-helpers"></a>
### The now and today Helpers

The [`now`](/docs/{{version}}/helpers#method-now) and [`today`](/docs/{{version}}/helpers#method-today) helpers are short for `Carbon.now()` and `Carbon.today()`. Both take an optional timezone:

```python
from venom import now, today

now()

# Carbon(2026-12-09 14:30:15 UTC)

now('Africa/Lagos')

# Carbon(2026-12-09 15:30:15 Africa/Lagos)

today()

# Carbon(2026-12-09 00:00:00 UTC)
```

<a name="creating-dates"></a>
## Creating Dates

The simplest dates are relative to the current moment. Each of these methods takes an optional timezone:

```python
Carbon.now()

# Carbon(2026-12-09 14:30:15 UTC)

Carbon.today()

# Carbon(2026-12-09 00:00:00 UTC)

Carbon.tomorrow()

# Carbon(2026-12-10 00:00:00 UTC)

Carbon.yesterday('Africa/Lagos')
```

<a name="parsing-strings"></a>
### Parsing Strings

The `parse` method reads a string and returns a `Carbon`. It takes an optional timezone as its second argument:

```python
Carbon.parse('2026-12-09 14:30')

# Carbon(2026-12-09 14:30:00 UTC)

Carbon.parse('2026-12-09')

# Carbon(2026-12-09 00:00:00 UTC)

Carbon.parse('2026-12-09T14:30:00Z')

# Carbon(2026-12-09 14:30:00 UTC)

Carbon.parse('Dec 25, 2026')

# Carbon(2026-12-25 00:00:00 UTC)

Carbon.parse('2026-12-09 14:30', 'Africa/Lagos')

# Carbon(2026-12-09 14:30:00 Africa/Lagos)
```

`parse` understands ISO 8601 strings and these layouts: `2026-12-09 14:30`, `2026/12/09 14:30:00`, `2026/12/09`, `09-12-2026`, `12/09/2026` (month first, tried before day first), `09/12/2026`, `Wed, 09 Dec 2026 14:30:00 +0000`, `09 Dec 2026`, `December 09, 2026`, `Dec 09, 2026` and `09 December 2026`.

It also understands a handful of relative phrases: `now`, `today`, `tomorrow`, `yesterday`, and an amount of a unit, optionally followed by `ago`:

```python
Carbon.parse('3 days ago')

# Carbon(2026-12-06 14:30:15 UTC)

Carbon.parse('+2 weeks')

# Carbon(2026-12-23 14:30:15 UTC)
```

The units are `second`, `minute`, `hour`, `day`, `week`, `month` and `year`, singular or plural. `parse` also accepts a `datetime`, a `date`, a Unix timestamp as an `int` or `float`, and `None` or an empty string (both mean now).

When a string cannot be read, `parse` raises a `ValueError`. The `make` method parses the same way, but returns `None` instead of raising:

```python
Carbon.make('2026-12-25')

# Carbon(2026-12-25 00:00:00 UTC)

Carbon.make('not a date')

# None
```

> [!NOTE]
> Laravel's `Carbon::parse` hands the string to PHP's date parser, which understands phrases such as `'next monday'` or `'first day of next month'`. Venom's `parse` does not: it reads the layouts and phrases listed above and nothing else. Build such dates with the [methods below](#moving-to-a-day) instead, for example `Carbon.now().next(MONDAY)`.

<a name="creating-from-parts"></a>
### Creating From Parts

The `create` method builds a date from its parts. Every part after the year is optional, and the timezone is a keyword argument:

```python
Carbon.create(2026, 12, 25, 9)

# Carbon(2026-12-25 09:00:00 UTC)

Carbon.create(2026, 12, 25, 9, 30, 0, tz='Africa/Lagos')
```

The full signature is `create(year, month=1, day=1, hour=0, minute=0, second=0, tz=None)`. The other builders are shorter forms of it:

```python
Carbon.createFromDate(2026, 12, 25)

# Carbon(2026-12-25 00:00:00 UTC)

Carbon.createMidnightDate(2026, 12, 25)

# Carbon(2026-12-25 00:00:00 UTC)

Carbon.createFromTime(9, 30)

# Today at 09:30: Carbon(2026-12-09 09:30:00 UTC)
```

`createFromDate(year, month=1, day=1, tz=None)` and `createMidnightDate(year, month=1, day=1, tz=None)` both return midnight on the given day. `createFromTime(hour=0, minute=0, second=0, tz=None)` returns today at the given time.

<a name="creating-from-a-format"></a>
### Creating From a Format

When you know the layout of a string, use `createFromFormat`. It takes the same [format characters](#format-characters) as `format`, then the string, then an optional timezone:

```python
Carbon.createFromFormat('d/m/Y H:i', '25/12/2026 09:30')

# Carbon(2026-12-25 09:30:00 UTC)

Carbon.createFromFormat('j/n/Y g:i A', '5/1/2026 9:05 PM')

# Carbon(2026-01-05 21:05:00 UTC)

Carbon.createFromFormat('Y-m-d H:i', '2026-12-25 09:30', 'Africa/Lagos')

# Carbon(2026-12-25 09:30:00 Africa/Lagos)
```

> [!NOTE]
> `createFromFormat` translates the format into Python's `strptime` directives, so it reads what `strptime` can read. The `S` (day suffix), `t` (days in the month) and `L` (leap year) characters have no `strptime` equivalent and are matched as literal text. A string that does not fit the format raises a `ValueError`.

<a name="creating-from-a-timestamp"></a>
### Creating From a Timestamp

`createFromTimestamp` reads a Unix timestamp in seconds, and `createFromTimestampMs` reads one in milliseconds. Both take an optional timezone:

```python
Carbon.createFromTimestamp(1798194600)

# Carbon(2026-12-25 10:30:00 UTC)

Carbon.createFromTimestamp(1798194600, 'Africa/Lagos')

# Carbon(2026-12-25 11:30:00 Africa/Lagos)

Carbon.createFromTimestampMs(1798194600000)

# Carbon(2026-12-25 10:30:00 UTC)
```

<a name="creating-from-a-datetime"></a>
### Creating From a datetime

To turn a plain `datetime` from another library into a `Carbon`, pass it to `instance`. The timezone of the `datetime` is kept as it is; a `datetime` without one gives a `Carbon` without one, which methods such as `setTimezone` and `timezoneName` treat as being in the application's timezone:

```python
import datetime

Carbon.instance(datetime.datetime(2026, 12, 25, 9, 0))
```

`Carbon.fromDateTime(value)` does the same thing.

<a name="testing-time"></a>
## Testing Time

Code that depends on the current time is hard to test, because the answer changes every time the test runs. `setTestNow` freezes the clock: from then on, `now()`, `today()`, `tomorrow()`, `yesterday()`, relative `parse` phrases and every method that compares against now use the moment you gave. It accepts anything `parse` accepts:

```python
from venom import Carbon, now

Carbon.setTestNow('2026-01-01 09:00')

now()

# Carbon(2026-01-01 09:00:00 UTC)

now().isToday()

# True
```

You may also give a callable that returns a `Carbon`. Venom calls it each time it needs the current moment:

```python
Carbon.setTestNow(lambda: Carbon.create(2030, 1, 1))
```

Call `setTestNow()` with no argument (or `None`) to let the clock run again. `hasTestNow()` tells you whether the clock is frozen, and `getTestNow()` returns the frozen moment, or `None`:

```python
Carbon.hasTestNow()

# True

Carbon.getTestNow()

# Carbon(2026-01-01 09:00:00 UTC)

Carbon.setTestNow()

Carbon.hasTestNow()

# False
```

To freeze the clock only for a piece of code, use `withTestNow`. It runs the callback with the clock frozen, puts back whatever was there before, and returns the callback's result:

```python
Carbon.withTestNow('2027-01-01', lambda: now().toDateString())

# '2027-01-01'
```

Inside a Venom application, model timestamps follow the frozen clock too; see [dates on models](#dates-on-models).

<a name="timezones"></a>
## Timezones

Everywhere a method takes a timezone, you may give an IANA name such as `'Africa/Lagos'`, the string `'UTC'`, or a `tzinfo` object.

`setTimezone` converts a date to another timezone. The moment stays the same and the clock time changes. `tz` and `timezone` are other names for it, and `utc()` converts to UTC:

```python
date.setTimezone('Africa/Lagos')

# Carbon(2026-12-09 15:30:15 Africa/Lagos)

date.tz('America/New_York')

# Carbon(2026-12-09 09:30:15 America/New_York)

date.timezone('Asia/Tokyo')

# Carbon(2026-12-09 23:30:15 Asia/Tokyo)

date.setTimezone('Africa/Lagos').utc()

# Carbon(2026-12-09 14:30:15 UTC)
```

`shiftTimezone` does the opposite: it keeps the clock time and changes the timezone, so the result is a different moment. Use it when a date was read with the wrong timezone attached:

```python
date.shiftTimezone('Africa/Lagos')

# Carbon(2026-12-09 14:30:15 Africa/Lagos)

date.setTimezone('Africa/Lagos') == date

# True

date.shiftTimezone('Africa/Lagos') == date

# False
```

The `timezoneName` property returns the name of a date's timezone:

```python
date.setTimezone('Africa/Lagos').timezoneName

# 'Africa/Lagos'
```

<a name="setters"></a>
## Setters

Each setter returns a new date with one part changed:

```python
date.setYear(2030)

# Carbon(2030-12-09 14:30:15 UTC)

date.setDay(1)

# Carbon(2026-12-01 14:30:15 UTC)

date.setHour(1)

# Carbon(2026-12-09 01:30:15 UTC)

date.setTime(9)

# Carbon(2026-12-09 09:00:00 UTC)

date.setTimeFromTimeString('08:15')

# Carbon(2026-12-09 08:15:00 UTC)

date.setDate(2027, 1, 2)

# Carbon(2027-01-02 14:30:15 UTC)

date.setDateTime(2027, 1, 1, 9)

# Carbon(2027-01-01 09:00:00 UTC)
```

The full list is `setYear(year)`, `setMonth(month)`, `setDay(day)`, `setHour(hour)`, `setMinute(minute)`, `setSecond(second)`, `setTime(hour, minute=0, second=0, microsecond=0)`, `setTimeFromTimeString(timeString)`, `setDate(year, month, day)` and `setDateTime(year, month, day, hour=0, minute=0, second=0, microsecond=0)`.

`setMonth` keeps the day inside the new month, so 31 January moved to February lands on the 28th:

```python
Carbon.create(2026, 1, 31).setMonth(2)

# Carbon(2026-02-28 00:00:00 UTC)
```

<a name="adding-and-subtracting"></a>
## Adding and Subtracting

The `add` and `sub` methods move a date by an amount of a unit:

```python
date.add(3, 'days')

# Carbon(2026-12-12 14:30:15 UTC)

date.sub(2, 'hours')

# Carbon(2026-12-09 12:30:15 UTC)
```

The units are `microsecond`, `millisecond`, `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`, `decade` and `century`. They are case insensitive and may be plural: `'days'`, `'Weeks'` and `'centuries'` all work. Months and larger units take whole numbers (a fraction is dropped); smaller units accept a `float`, so `date.addHours(1.5)` adds ninety minutes.

Every unit also has its own methods. The plural form takes an amount (1 by default), and the singular form moves by one:

| Unit | Add | Subtract |
| --- | --- | --- |
| Microseconds | `addMicroseconds(amount=1)`, `addMicrosecond()` | `subMicroseconds(amount=1)`, `subMicrosecond()` |
| Milliseconds | `addMilliseconds(amount=1)`, `addMillisecond()` | `subMilliseconds(amount=1)`, `subMillisecond()` |
| Seconds | `addSeconds(amount=1)`, `addSecond()` | `subSeconds(amount=1)`, `subSecond()` |
| Minutes | `addMinutes(amount=1)`, `addMinute()` | `subMinutes(amount=1)`, `subMinute()` |
| Hours | `addHours(amount=1)`, `addHour()` | `subHours(amount=1)`, `subHour()` |
| Days | `addDays(amount=1)`, `addDay()` | `subDays(amount=1)`, `subDay()` |
| Weeks | `addWeeks(amount=1)`, `addWeek()` | `subWeeks(amount=1)`, `subWeek()` |
| Months | `addMonths(amount=1)`, `addMonth()` | `subMonths(amount=1)`, `subMonth()` |
| Quarters | `addQuarters(amount=1)`, `addQuarter()` | `subQuarters(amount=1)`, `subQuarter()` |
| Years | `addYears(amount=1)`, `addYear()` | `subYears(amount=1)`, `subYear()` |
| Decades | `addDecades(amount=1)`, `addDecade()` | `subDecades(amount=1)`, `subDecade()` |
| Centuries | `addCenturies(amount=1)`, `addCentury()` | `subCenturies(amount=1)`, `subCentury()` |

```python
date.addDays(7)

# Carbon(2026-12-16 14:30:15 UTC)

date.addQuarter()

# Carbon(2027-03-09 14:30:15 UTC)

date.subYears(2).addDecade()

# Carbon(2034-12-09 14:30:15 UTC)
```

Remember that dates are immutable: `addDays` returns a new date and `date` itself does not change.

```python
date.addDay()

# Carbon(2026-12-10 14:30:15 UTC)

date

# Carbon(2026-12-09 14:30:15 UTC)
```

<a name="month-and-year-overflow"></a>
### Month and Year Overflow

Adding a month to 31 January raises a question: February has no 31st. By default, Venom does what Laravel does and lets the extra days overflow into the next month:

```python
Carbon.create(2026, 1, 31).addMonth()

# Carbon(2026-03-03 00:00:00 UTC)
```

The `NoOverflow` methods stop at the last day of the month instead:

```python
Carbon.create(2026, 1, 31).addMonthsNoOverflow()

# Carbon(2026-02-28 00:00:00 UTC)

Carbon.create(2026, 3, 31).subMonthsNoOverflow()

# Carbon(2026-02-28 00:00:00 UTC)

Carbon.create(2028, 2, 29).addYearsNoOverflow()

# Carbon(2029-02-28 00:00:00 UTC)
```

The methods are `addMonthsNoOverflow(months=1)`, `subMonthsNoOverflow(months=1)`, `addMonthNoOverflow()`, `subMonthNoOverflow()`, `addYearsNoOverflow(years=1)` and `subYearsNoOverflow(years=1)`.

To make the overflow explicit, use `addMonthsWithOverflow(amount=1)`, `subMonthsWithOverflow(amount=1)`, `addYearsWithOverflow(amount=1)` and `subYearsWithOverflow(amount=1)`. They behave like `addMonths`, `subMonths`, `addYears` and `subYears`.

<a name="adding-weekdays"></a>
### Weekdays

`addWeekdays` and `subWeekdays` move by working days, skipping Saturdays and Sundays. `addWeekday()` and `subWeekday()` move by one:

```python
friday = Carbon.create(2026, 12, 11)

friday.addWeekdays(3)

# Wednesday: Carbon(2026-12-16 00:00:00 UTC)

friday.addWeekday().format('l')

# 'Monday'

friday.subWeekdays(5)

# Carbon(2026-12-04 00:00:00 UTC)
```

<a name="start-and-end-of"></a>
## Start and End Of

The `startOf` methods move a date to the first moment of a unit, and the `endOf` methods move it to the last microsecond:

| Unit | Start | End |
| --- | --- | --- |
| Second | `startOfSecond()`: 14:30:15.000000 | `endOfSecond()`: 14:30:15.999999 |
| Minute | `startOfMinute()`: 14:30:00 | `endOfMinute()`: 14:30:59.999999 |
| Hour | `startOfHour()`: 14:00:00 | `endOfHour()`: 14:59:59.999999 |
| Day | `startOfDay()`: 2026-12-09 00:00:00 | `endOfDay()`: 2026-12-09 23:59:59.999999 |
| Week | `startOfWeek()`: Monday 2026-12-07 00:00:00 | `endOfWeek()`: Sunday 2026-12-13 23:59:59.999999 |
| Month | `startOfMonth()`: 2026-12-01 00:00:00 | `endOfMonth()`: 2026-12-31 23:59:59.999999 |
| Quarter | `startOfQuarter()`: 2026-10-01 00:00:00 | `endOfQuarter()`: 2026-12-31 23:59:59.999999 |
| Year | `startOfYear()`: 2026-01-01 00:00:00 | `endOfYear()`: 2026-12-31 23:59:59.999999 |
| Decade | `startOfDecade()`: 2020-01-01 00:00:00 | `endOfDecade()`: 2029-12-31 23:59:59.999999 |
| Century | `startOfCentury()`: 2001-01-01 00:00:00 | `endOfCentury()`: 2100-12-31 23:59:59.999999 |

The values in the table are for `date`, Wednesday 9 December 2026 at 14:30:15. As in Laravel, a century runs from a year ending in 01 to the next year ending in 00.

```python
date.startOfMonth()

# Carbon(2026-12-01 00:00:00 UTC)

date.endOfDay().format('Y-m-d H:i:s.u')

# '2026-12-09 23:59:59.999999'
```

`startOf(unit)` and `endOf(unit)` take the unit as a string, so `date.startOf('month')` is `date.startOfMonth()`:

```python
date.endOf('week')

# Carbon(2026-12-13 23:59:59 UTC)
```

<a name="the-start-of-the-week"></a>
### The Start of the Week

Weeks start on Monday and end on Sunday. `startOfWeek` and `endOfWeek` take an optional day, using the [day constants](#constants):

```python
from venom.support.carbon import SATURDAY, SUNDAY

date.startOfWeek(SUNDAY)

# Carbon(2026-12-06 00:00:00 UTC)

date.endOfWeek(SATURDAY)

# Carbon(2026-12-12 23:59:59 UTC)
```

To change the start of the week everywhere, call `Carbon.setWeekStartsAt`. The end of the week becomes the day before it:

```python
Carbon.setWeekStartsAt(SUNDAY)

date.startOfWeek()

# Carbon(2026-12-06 00:00:00 UTC)

date.endOfWeek()

# Carbon(2026-12-12 23:59:59 UTC)
```

<a name="moving-to-a-day"></a>
## Moving to a Day

`next` and `previous` move to the next or previous given day of the week, at midnight. With no argument, they move a whole week, to the same day:

```python
from venom.support.carbon import FRIDAY, MONDAY

date.next(FRIDAY)

# Carbon(2026-12-11 00:00:00 UTC)

date.previous(MONDAY)

# Carbon(2026-12-07 00:00:00 UTC)

date.next()

# Carbon(2026-12-16 00:00:00 UTC)
```

`firstOfMonth` and `lastOfMonth` move to the first or last day of the month. Give them a day of the week to get the first or last such day instead:

```python
date.firstOfMonth()

# Carbon(2026-12-01 00:00:00 UTC)

date.firstOfMonth(MONDAY)

# Carbon(2026-12-07 00:00:00 UTC)

date.lastOfMonth(FRIDAY)

# Carbon(2026-12-25 00:00:00 UTC)
```

`firstOfQuarter`, `lastOfQuarter`, `firstOfYear` and `lastOfYear` work the same way for the quarter and the year:

```python
date.firstOfQuarter()

# Carbon(2026-10-01 00:00:00 UTC)

date.lastOfQuarter(MONDAY)

# Carbon(2026-12-28 00:00:00 UTC)

date.firstOfYear(MONDAY)

# Carbon(2026-01-05 00:00:00 UTC)
```

`nthOfMonth`, `nthOfQuarter` and `nthOfYear` find the nth given day of the week. They return `None` when there is no such day:

```python
from venom.support.carbon import TUESDAY

date.nthOfMonth(2, TUESDAY)

# Carbon(2026-12-08 00:00:00 UTC)

date.nthOfMonth(5, MONDAY)

# None

date.nthOfQuarter(3, FRIDAY)

# Carbon(2026-10-16 00:00:00 UTC)

date.nthOfYear(10, MONDAY)

# Carbon(2026-03-09 00:00:00 UTC)
```

<a name="rounding"></a>
## Rounding

`floorUnit` moves a date to the start of the unit it is in, `ceilUnit` moves it to the start of the next unit (unless it is already at the start of one), and `roundUnit` picks the nearer of the two, rounding up on a tie. They take the same units as [`startOf`](#start-and-end-of):

```python
moment = Carbon.create(2026, 12, 9, 14, 30, 45)

moment.floorUnit('month')

# Carbon(2026-12-01 00:00:00 UTC)

moment.ceilUnit('month')

# Carbon(2027-01-01 00:00:00 UTC)

moment.roundUnit('week')

# Carbon(2026-12-07 00:00:00 UTC)
```

The day, hour and minute have their own methods: `floorDay()`, `ceilDay()`, `roundDay()`, `floorHour()`, `ceilHour()`, `roundHour()`, `floorMinute()`, `ceilMinute()` and `roundMinute()`:

```python
moment.floorMinute()

# Carbon(2026-12-09 14:30:00 UTC)

moment.roundMinute()

# Carbon(2026-12-09 14:31:00 UTC)

moment.ceilHour()

# Carbon(2026-12-09 15:00:00 UTC)

moment.roundDay()

# Carbon(2026-12-10 00:00:00 UTC)
```

`average` returns the moment halfway between a date and another one, or now when you give none:

```python
Carbon.create(2026, 1, 1).average(Carbon.create(2026, 1, 3))

# Carbon(2026-01-02 00:00:00 UTC)
```

<a name="getters"></a>
## Getters

Besides the `datetime` attributes (`year`, `month`, `day`, `hour`, `minute`, `second`, `microsecond`, `tzinfo`), `Carbon` has these properties. They are properties, so you read them without parentheses:

| Property | Meaning | `date` |
| --- | --- | --- |
| `millisecond` | The milliseconds part of the time. | `0` |
| `dayOfWeek` | The day of the week, 0 for Sunday through 6 for Saturday. | `3` |
| `dayOfWeekIso` | The ISO day of the week, 1 for Monday through 7 for Sunday. | `3` |
| `dayOfYear` | The day of the year, starting at 1. | `343` |
| `weekOfYear` | The ISO 8601 week number. | `50` |
| `weekOfMonth` | The week of the month, starting at 1. | `2` |
| `daysInMonth` | The number of days in the month. | `31` |
| `quarter` | The quarter, 1 to 4. | `4` |
| `age` | Whole years between the date and now. | `0` |
| `timestamp` | The Unix timestamp in whole seconds. | `1796826615` |
| `timezoneName` | The name of the timezone. | `'UTC'` |

```python
date.dayOfWeek

# 3

Carbon.create(1990, 5, 1).age

# 36
```

These are methods, so they take parentheses:

| Method | Returns | `date` |
| --- | --- | --- |
| `getTimestamp()` | The Unix timestamp, as `timestamp`. | `1796826615` |
| `unix()` | The Unix timestamp, as `timestamp`. | `1796826615` |
| `getTimestampMs()` | The Unix timestamp in milliseconds. | `1796826615000` |
| `timestampValue()` | The Unix timestamp as a `float`, with the fraction of a second. | `1796826615.0` |
| `secondsSinceMidnight()` | Seconds since the start of the day. | `52215` |
| `secondsUntilEndOfDay()` | Seconds left until 23:59:59. | `34184` |
| `isLeapYear()` | Whether the year is a leap year. | `False` |

`Carbon.getDays()` returns the names of the days, Sunday first, in the order of the [day constants](#constants):

```python
Carbon.getDays()

# ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
```

<a name="comparisons"></a>
## Comparisons

<a name="comparing-two-dates"></a>
### Comparing Two Dates

Every comparison method takes another `Carbon`, a `datetime`, a `date` or a string that `parse` can read. Python's own `==`, `<` and `>` operators work too, since a `Carbon` is a `datetime`.

```python
date.eq('2026-12-09 14:30:15')

# True

date.gt(Carbon.create(2026, 12, 1))

# True

date.lte('2026-12-25')

# True
```

| Method | Other name | True when the date is |
| --- | --- | --- |
| `eq(other)` | `equalTo(other)` | the same moment as `other` |
| `ne(other)` | `notEqualTo(other)` | a different moment from `other` |
| `gt(other)` | `greaterThan(other)`, `isAfter(other)` | after `other` |
| `gte(other)` | `greaterThanOrEqualTo(other)` | after or at `other` |
| `lt(other)` | `lessThan(other)`, `isBefore(other)` | before `other` |
| `lte(other)` | `lessThanOrEqualTo(other)` | before or at `other` |

<a name="ranges-minimum-and-maximum"></a>
### Ranges, Minimum and Maximum

`between(start, end, equal=True)` checks whether a date lies between two others. The order of the two does not matter. Pass `False` as the third argument to leave the ends out; `betweenIncluded(start, end)` and `betweenExcluded(start, end)` spell the choice out, and `isBetween` is another name for `between`:

```python
first = Carbon.create(2026, 12, 1)
last = Carbon.create(2026, 12, 25)

date.between(first, last)

# True

first.between(first, last, False)

# False

first.betweenIncluded(first, last)

# True

first.betweenExcluded(first, last)

# False
```

`min` and `max` return the earlier or the later of a date and another one (now, when you give none). `closest` and `farthest` return whichever of two dates is nearest to, or furthest from, the date:

```python
date.min(first)

# Carbon(2026-12-01 00:00:00 UTC)

date.max(first)

# Carbon(2026-12-09 14:30:15 UTC)

date.closest(first, last)

# Carbon(2026-12-01 00:00:00 UTC)

date.farthest(first, last)

# Carbon(2026-12-25 00:00:00 UTC)
```

<a name="checking-the-date"></a>
### Checking the Date

These methods answer a question about a date. Those that involve the present compare against now in the date's own timezone:

```python
date.isToday()

# True

date.isWeekend()

# False

Carbon.create(2026, 12, 25).isFuture()

# True
```

| Method | True when |
| --- | --- |
| `isToday()`, `isTomorrow()`, `isYesterday()` | the date falls on today, tomorrow or yesterday |
| `isPast()`, `isFuture()` | the date is before or after now |
| `isWeekday()`, `isWeekend()` | the date is Monday to Friday, or Saturday or Sunday |
| `isMonday()`, `isTuesday()`, `isWednesday()`, `isThursday()`, `isFriday()`, `isSaturday()`, `isSunday()` | the date falls on that day |
| `isDayOfWeek(dayOfWeek)` | the date falls on the given [day constant](#constants) |
| `isLeapYear()` | the year is a leap year |
| `isMidnight()` | the time is exactly 00:00:00.000000 |
| `isNoon()` | the time is exactly 12:00:00.000000 |
| `isStartOfDay()` | the time is 00:00:00, ignoring microseconds |
| `isEndOfDay()` | the time is 23:59:59, ignoring microseconds |
| `isFirstOfMonth()`, `isLastOfMonth()` | the date is the first or last day of its month |
| `isNextYear()`, `isLastYear()` | the year is the year after or before the current one |
| `isBirthday(other=None)` | the month and day match `other`, or today when you give none |

```python
birthday = Carbon.create(1990, 12, 9)

birthday.isBirthday()

# True

birthday.isBirthday('2030-12-09')

# True
```

<a name="same-and-current"></a>
### Same and Current

The `isSame` methods check whether a date falls in the same unit as another date:

```python
date.isSameDay('2026-12-09 08:00')

# True

date.isSameWeek('2026-12-13')

# True

date.isSameMonth('2025-12-01')

# False

date.isSameMonth('2025-12-01', False)

# True
```

The methods are `isSameMinute(other)`, `isSameHour(other)`, `isSameDay(other)`, `isSameWeek(other)`, `isSameMonth(other, ofSameYear=True)`, `isSameQuarter(other, ofSameYear=True)` and `isSameYear(other)`. Pass `False` as `ofSameYear` to compare the month or quarter alone, whatever the year.

The `isCurrent` methods check whether a date falls in the current unit: `isCurrentMinute()`, `isCurrentHour()`, `isCurrentDay()`, `isCurrentWeek()`, `isCurrentMonth()` and `isCurrentYear()`.

```python
date.isCurrentWeek()

# True
```

<a name="differences"></a>
## Differences

<a name="differences-in-units"></a>
### Differences in Units

The `diffIn` methods return the whole number of units between a date and another one. Give no other date to compare with now:

```python
start = Carbon.create(2026, 12, 1)

start.diffInDays(date)

# 8

start.diffInHours(date)

# 206

start.diffInMonths(Carbon.create(2027, 3, 15, 8))

# 3

start.diffInYears('2029-06-01')

# 2
```

The methods are `diffInMilliseconds`, `diffInSeconds`, `diffInMinutes`, `diffInHours`, `diffInDays`, `diffInWeeks`, `diffInMonths` and `diffInYears`. Each takes `(other=None, absolute=True)`. Months and years count calendar months, so 1 December to 15 March is 3 months.

By default the result is never negative. Pass `False` as `absolute` to get a signed answer: positive when `other` is later than the date, negative when it is earlier:

```python
date.diffInDays(start)

# 8

date.diffInDays(start, False)

# -8

start.diffInDays(date, False)

# 8
```

> [!NOTE]
> Venom's `diffIn` methods always return an `int` and are absolute unless you pass `absolute=False`, as in Laravel 10 and earlier. Laravel 11 and later return a signed `float` by default. There is no `diffInQuarters` or `diffInMicroseconds`.

<a name="counting-days"></a>
### Counting Days

`diffInWeekdays` counts the working days between two dates, and `diffInWeekendDays` counts the Saturdays and Sundays. `diffInDaysFiltered` counts the days for which your callback returns `True`. They take `(other=None, absolute=True)`; `diffInDaysFiltered` takes the callback first:

```python
start.diffInWeekdays(date)

# 6

start.diffInWeekendDays(date)

# 2

start.diffInDaysFiltered(lambda day: day.isFriday(), date)

# 1
```

<a name="differences-for-humans"></a>
### Differences for Humans

`diffForHumans` describes the difference in words. Compared with now, it says "ago" or "from now":

```python
now().subHours(3).diffForHumans()

# '3 hours ago'

now().addDays(2).diffForHumans()

# '2 days from now'
```

Compared with another date, it says "before" or "after":

```python
start.diffForHumans(date)

# '1 week before'

date.diffForHumans(start)

# '1 week after'
```

The full signature is `diffForHumans(other=None, syntax=None, short=False, parts=1, abbreviated=None)`:

- `syntax`: pass `'absolute'` (or `True`) to leave out "ago", "from now", "before" and "after".
- `short`: pass `True` for the short units `y`, `mo`, `w`, `d`, `h`, `m` and `s`.
- `parts`: the number of units to show, largest first.

```python
start.diffForHumans(date, 'absolute')

# '1 week'

start.diffForHumans(date, short=True)

# '1w before'

start.diffForHumans(date, parts=3)

# '1 week 1 day 14 hours before'

now().subSeconds(90).diffForHumans(parts=2)

# '1 minute 30 seconds ago'
```

For a compact style that still reads as words, pass `abbreviated=True` or call `abbreviatedDiffForHumans`. Minutes become `min`, hours `hr`, seconds `sec`, weeks `wk`, months `mo` and years `yr`:

```python
now().subMinutes(1).abbreviatedDiffForHumans()

# '1 min ago'

now().subHours(3).diffForHumans(abbreviated=True)

# '3 hrs ago'

now().addMinutes(5).abbreviatedDiffForHumans()

# 'in 5 mins'
```

To use the abbreviated style everywhere, templates included, switch it on once, in a service provider's `boot` method:

```python
from venom import Carbon

Carbon.useAbbreviatedDiffForHumans()
```

Every `diffForHumans()` and `ago()` then says "1 min ago". `short=True` still gives "1m ago", and `Carbon.useAbbreviatedDiffForHumans(False)` switches back.

The other methods are shorter ways to write the same calls:

| Method | Same as |
| --- | --- |
| `ago(parts=1, short=False, abbreviated=None)` | `diffForHumans(None, None, short, parts, abbreviated)` |
| `fromNow(parts=1, short=False, abbreviated=None)` | `diffForHumans(None, None, short, parts, abbreviated)` |
| `abbreviatedDiffForHumans(other=None, parts=1)` | `diffForHumans(other, None, False, parts, abbreviated=True)` |
| `longRelativeDiffForHumans(other=None, parts=1)` | `diffForHumans(other, None, False, parts)` |
| `shortRelativeDiffForHumans(other=None, parts=1)` | `diffForHumans(other, None, True, parts)` |
| `longAbsoluteDiffForHumans(other=None, parts=1)` | `diffForHumans(other, 'absolute', False, parts)` |
| `shortAbsoluteDiffForHumans(other=None, parts=1)` | `diffForHumans(other, 'absolute', True, parts)` |

```python
now().subMinutes(150).ago(2)

# '2 hours 30 minutes ago'

now().addHours(3).fromNow()

# '3 hours from now'

start.shortAbsoluteDiffForHumans(date, 2)

# '1w 1d'
```

> [!NOTE]
> Venom's human differences are in English only; Laravel translates them with the application's locale. A month is counted as 30 days and a year as 365 days. Where Laravel takes constants such as `CarbonInterface::DIFF_ABSOLUTE` for the syntax, Venom takes `'absolute'` or `True`.

<a name="formatting"></a>
## Formatting

The `format` method takes the format characters you use in Laravel:

```python
date.format('Y-m-d H:i')

# '2026-12-09 14:30'

date.format('l jS \\o\\f F Y h:i:s A')

# 'Wednesday 9th of December 2026 02:30:15 PM'
```

Put a backslash before a character to print it as it is. In a normal Python string that means writing two backslashes, as above, or use a raw string: `date.format(r'l jS \o\f F Y')`.

<a name="format-characters"></a>
### Format Characters

| Character | Meaning | `date` |
| --- | --- | --- |
| `d` | Day of the month, two digits | `09` |
| `D` | Short day name | `Wed` |
| `j` | Day of the month, no leading zero | `9` |
| `l` | Full day name | `Wednesday` |
| `N` | ISO day of the week, 1 (Monday) to 7 (Sunday) | `3` |
| `S` | English suffix for the day of the month | `th` |
| `w` | Day of the week, 0 (Sunday) to 6 (Saturday) | `3` |
| `z` | Day of the year, starting at 0 | `342` |
| `W` | ISO 8601 week number | `50` |
| `F` | Full month name | `December` |
| `m` | Month, two digits | `12` |
| `M` | Short month name | `Dec` |
| `n` | Month, no leading zero | `12` |
| `t` | Days in the month | `31` |
| `L` | `1` in a leap year, otherwise `0` | `0` |
| `Y` | Year, four digits | `2026` |
| `y` | Year, two digits | `26` |
| `a` | `am` or `pm` | `pm` |
| `A` | `AM` or `PM` | `PM` |
| `g` | Hour on a 12-hour clock, no leading zero | `2` |
| `G` | Hour on a 24-hour clock, no leading zero | `14` |
| `h` | Hour on a 12-hour clock, two digits | `02` |
| `H` | Hour on a 24-hour clock, two digits | `14` |
| `i` | Minutes, two digits | `30` |
| `s` | Seconds, two digits | `15` |
| `u` | Microseconds, six digits | `000000` |
| `v` | Milliseconds, three digits | `000` |
| `e` | Timezone name | `UTC` |
| `T` | Timezone abbreviation | `UTC` |
| `O` | Offset from UTC | `+0000` |
| `P` | Offset from UTC, with a colon | `+00:00` |
| `U` | Unix timestamp | `1796826615` |
| `c` | ISO 8601 date and time | `2026-12-09T14:30:15+00:00` |
| `r` | RFC 2822 date and time | `Wed, 09 Dec 2026 14:30:15 +0000` |

```python
date.setTimezone('Africa/Lagos').format('e T O P')

# 'Africa/Lagos WAT +0100 +01:00'
```

> [!NOTE]
> Any other character is printed as it is. That includes Laravel format characters the table does not list, such as `o`, `B`, `I`, `Z` and `X`, which Venom does not support. Day and month names are in English.

<a name="strftime"></a>
### Python's strftime

When you would rather use Python's own directives, call `strftime`. It is the `datetime` method, unchanged:

```python
date.strftime('%A %d %B %Y, %H:%M')

# 'Wednesday 09 December 2026, 14:30'
```

<a name="iso-format-tokens"></a>
### ISO Format Tokens

The `isoFormat` method takes the tokens you know from Laravel's `isoFormat` (the moment.js style). Wrap text in square brackets to print it as it is:

```python
date.isoFormat('dddd, Do MMMM YYYY')

# 'Wednesday, 9th December 2026'

date.isoFormat('[Today is] dddd')

# 'Today is Wednesday'

date.isoFormat('h:mm A')

# '2:30 PM'
```

| Token | Meaning | `date` |
| --- | --- | --- |
| `YYYY` | Year, four digits | `2026` |
| `YY` | Year, two digits | `26` |
| `MMMM` | Full month name | `December` |
| `MMM` | Short month name | `Dec` |
| `MM` | Month, two digits | `12` |
| `M` | Month, no leading zero | `12` |
| `DDDD` | Day of the year, three digits | `343` |
| `dddd` | Full day name | `Wednesday` |
| `ddd` | Short day name | `Wed` |
| `DD` | Day of the month, two digits | `09` |
| `Do` | Day of the month with its suffix | `9th` |
| `D` | Day of the month, no leading zero | `9` |
| `HH` | Hour on a 24-hour clock, two digits | `14` |
| `H` | Hour on a 24-hour clock, no leading zero | `14` |
| `hh` | Hour on a 12-hour clock, two digits | `02` |
| `h` | Hour on a 12-hour clock, no leading zero | `2` |
| `mm` | Minutes, two digits | `30` |
| `m` | Minutes, no leading zero | `30` |
| `ss` | Seconds, two digits | `15` |
| `s` | Seconds, no leading zero | `15` |
| `SSS` | Milliseconds, three digits | `000` |
| `A` | `AM` or `PM` | `PM` |
| `a` | `am` or `pm` | `pm` |
| `ZZ` | Offset from UTC | `+0000` |
| `Z` | Offset from UTC, with a colon | `+00:00` |
| `X` | Unix timestamp | `1796826615` |

Any other character is printed as it is.

<a name="common-formats"></a>
### Common Formats

These methods return the formats you need most often:

| Method | `date` |
| --- | --- |
| `toDateString()` | `2026-12-09` |
| `toTimeString()` | `14:30:15` |
| `toDateTimeString()` | `2026-12-09 14:30:15` |
| `toDateTimeLocalString()` | `2026-12-09T14:30:15` |
| `toDayDateTimeString()` | `Wed, Dec 9, 2026 2:30 PM` |
| `toFormattedDateString()` | `Dec 9, 2026` |
| `toFormattedDayDateString()` | `Wed, Dec 9, 2026` |
| `toAtomString()` | `2026-12-09T14:30:15+00:00` |
| `toIso8601String()` | `2026-12-09T14:30:15+00:00` |
| `toIso8601ZuluString()` | `2026-12-09T14:30:15Z` |
| `toRfc3339String()` | `2026-12-09T14:30:15+00:00` |
| `toW3cString()` | `2026-12-09T14:30:15+00:00` |
| `toRfc2822String()` | `Wed, 09 Dec 2026 14:30:15 +0000` |
| `toRssString()` | `Wed, 09 Dec 2026 14:30:15 +0000` |
| `toRfc7231String()` | `Wed, 09 Dec 2026 14:30:15 GMT` |
| `toCookieString()` | `Wednesday, 09-Dec-2026 14:30:15 UTC` |
| `toJSON()` | `2026-12-09T14:30:15.000Z` |

`toJSON()` (and its other name, `toJson()`), `toIso8601ZuluString()` and `toRfc7231String()` convert to UTC first. The others print the date in its own timezone:

```python
lagos = date.setTimezone('Africa/Lagos')

lagos.toIso8601String()

# '2026-12-09T15:30:15+01:00'

lagos.toJSON()

# '2026-12-09T14:30:15.000Z'
```

<a name="arrays-and-conversions"></a>
### Arrays and Conversions

`toArray` returns the parts of a date as a dictionary:

```python
date.toArray()

# {'year': 2026, 'month': 12, 'day': 9, 'dayOfWeek': 3, 'dayOfYear': 343,
#  'hour': 14, 'minute': 30, 'second': 15, 'micro': 0, 'timestamp': 1796826615,
#  'formatted': '2026-12-09 14:30:15', 'timezone': 'UTC'}
```

`toDateTime()` returns a plain `datetime.datetime` with the same moment and timezone, and `toDate()` returns a `datetime.date`. Use them when a library insists on the standard classes:

```python
date.toDateTime()

# datetime.datetime(2026, 12, 9, 14, 30, 15, tzinfo=datetime.timezone.utc)

date.toDate()

# datetime.date(2026, 12, 9)
```

> [!NOTE]
> Laravel's `toObject` has no Venom equivalent; use `toArray()`.

<a name="constants"></a>
## Constants

The days of the week are constants in `venom.support.carbon`. They use Carbon's numbering, which starts at Sunday, and match the `dayOfWeek` property:

```python
from venom.support.carbon import SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY
```

| Constant | Value |
| --- | --- |
| `SUNDAY` | `0` |
| `MONDAY` | `1` |
| `TUESDAY` | `2` |
| `WEDNESDAY` | `3` |
| `THURSDAY` | `4` |
| `FRIDAY` | `5` |
| `SATURDAY` | `6` |

```python
date.dayOfWeek == WEDNESDAY

# True
```

> [!NOTE]
> In Laravel the constants live on the class, as `Carbon::MONDAY`. In Venom they are module constants: import them from `venom.support.carbon`. Python's own `datetime.weekday()` counts differently (0 for Monday), so prefer `dayOfWeek` with these constants.

<a name="dates-on-models"></a>
## Dates on Models

Inside a Venom application, VenomORM hands out dates as `Carbon` instances, so you may call Carbon's methods on them straight away:

```python
post = Post.find(1)

post.created_at.diffForHumans()

# '3 hours ago'

post.published_at.addDays(7).toDateString()
```

This is set up by VenomORM's service provider when it boots in a Venom application. It does two things:

- It calls `venomorm.useDateClass` with a function that turns every `datetime` read from the database into a `Carbon`. A date stored without a timezone (the usual `'Y-m-d H:i:s'` text) is read in your application's timezone (`config('app.timezone')`).
- It calls `venomorm.useNow(Carbon.now)`, so VenomORM's timestamps come from `Carbon.now()`. They follow your application's timezone, and [`Carbon.setTestNow`](#testing-time) freezes them in tests.

Which attributes come back as `Carbon`:

| Attribute | Value |
| --- | --- |
| `created_at`, `updated_at`, `deleted_at` | `Carbon` |
| Columns cast as `datetime`, `immutable_datetime` or `custom_datetime` | `Carbon` |
| Columns cast as `date` or `immutable_date` | a plain `datetime.date`, not `Carbon` |
| Columns cast as `timestamp` | an `int` |

```python
class Event(Model):
    casts = {
        'starts_at': 'datetime',
        'held_on': 'date',
    }


event.starts_at.isFuture()

event.held_on.isoformat()
```

To get a `Carbon` from a `date` column, parse it: `Carbon.parse(event.held_on)`. See [date casting](/docs/{{version}}/venomorm-mutators#date-casting) for the casts themselves, and [choosing the date class](/docs/{{version}}/venomorm-mutators#choosing-the-date-class) for `useDateClass` and `useNow`.

> [!NOTE]
> Outside a Venom application, VenomORM returns plain `datetime` values. In Laravel a `date` cast also returns a Carbon instance (at midnight); in Venom it returns a `datetime.date`.
