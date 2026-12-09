# Helpers

- [Introduction](#introduction)
- [Available Methods](#available-methods)
- [Arrays and Objects](#arrays)
- [Strings](#strings)
- [URLs](#urls)
- [Miscellaneous](#miscellaneous)

<a name="introduction"></a>
## Introduction

Venom includes a variety of global "helper" functions. Many of these functions are used by the framework itself; however, you are free to use them in your own applications if you find them convenient.

In Laravel the helpers are global functions. In Python nothing is global, so you import them from `venom`, like anything else:

```python
from venom import abort, collect, config, redirect, route, view
```

The helpers that read the current request (`session`, `auth`, `cookie`, `csrf_token`, `old`, `back`) work inside a request. Several of them are also shared with every Fang view, so templates call them without an import; see [views](/docs/{{version}}/views#sharing-data-with-all-views).

<a name="available-methods"></a>
## Available Methods

<a name="arrays-and-objects-method-list"></a>
#### Arrays and Objects

<div class="collection-method-list" markdown="1">

[Arr.accessible](#method-array-accessible)
[Arr.add](#method-array-add)
[Arr.array](#method-array-array)
[Arr.boolean](#method-array-boolean)
[Arr.collapse](#method-array-collapse)
[Arr.crossJoin](#method-array-crossjoin)
[Arr.divide](#method-array-divide)
[Arr.dot](#method-array-dot)
[Arr.every](#method-array-every)
[Arr.except_](#method-array-except)
[Arr.exists](#method-array-exists)
[Arr.first](#method-array-first)
[Arr.flatten](#method-array-flatten)
[Arr.float](#method-array-float)
[Arr.forget](#method-array-forget)
[Arr.get](#method-array-get)
[Arr.has](#method-array-has)
[Arr.hasAll](#method-array-hasall)
[Arr.hasAny](#method-array-hasany)
[Arr.integer](#method-array-integer)
[Arr.isAssoc](#method-array-isassoc)
[Arr.isList](#method-array-islist)
[Arr.join](#method-array-join)
[Arr.keyBy](#method-array-keyby)
[Arr.last](#method-array-last)
[Arr.map](#method-array-map)
[Arr.mapSpread](#method-array-map-spread)
[Arr.mapWithKeys](#method-array-map-with-keys)
[Arr.only](#method-array-only)
[Arr.partition](#method-array-partition)
[Arr.pluck](#method-array-pluck)
[Arr.prepend](#method-array-prepend)
[Arr.prependKeysWith](#method-array-prependkeyswith)
[Arr.pull](#method-array-pull)
[Arr.query](#method-array-query)
[Arr.random](#method-array-random)
[Arr.reject](#method-array-reject)
[Arr.select](#method-array-select)
[Arr.set](#method-array-set)
[Arr.shuffle](#method-array-shuffle)
[Arr.some](#method-array-some)
[Arr.sort](#method-array-sort)
[Arr.sortDesc](#method-array-sort-desc)
[Arr.sortRecursive](#method-array-sort-recursive)
[Arr.sortRecursiveDesc](#method-array-sort-recursive-desc)
[Arr.string](#method-array-string)
[Arr.take](#method-array-take)
[Arr.toCssClasses](#method-array-to-css-classes)
[Arr.toCssStyles](#method-array-to-css-styles)
[Arr.undot](#method-array-undot)
[Arr.where](#method-array-where)
[Arr.whereNotNull](#method-array-where-not-null)
[Arr.wrap](#method-array-wrap)
[data_fill](#method-data-fill)
[data_forget](#method-data-forget)
[data_get](#method-data-get)
[data_set](#method-data-set)
[head](#method-head)
[last](#method-last)

</div>

<a name="strings-method-list"></a>
#### Strings

<div class="collection-method-list" markdown="1">

[\_\_](#method-__)
[class_basename](#method-class-basename)
[trans](#method-trans)
[trans_choice](#method-trans-choice)
[Str](/docs/{{version}}/strings)

</div>

<a name="urls-method-list"></a>
#### URLs

<div class="collection-method-list" markdown="1">

[route](#method-route)
[url](#method-url)

</div>

<a name="miscellaneous-method-list"></a>
#### Miscellaneous

<div class="collection-method-list" markdown="1">

[abort](#method-abort)
[abortIf](#method-abort-if)
[abortUnless](#method-abort-unless)
[auth](#method-auth)
[back](#method-back)
[bcrypt](#method-bcrypt)
[cache](#method-cache)
[collect](#method-collect)
[config](#method-config)
[context](#method-context)
[cookie](#method-cookie)
[csrf_field](#method-csrf-field)
[csrf_token](#method-csrf-token)
[dispatch](#method-dispatch)
[dispatchSync](#method-dispatch-sync)
[env](#method-env)
[event](#method-event)
[method_field](#method-method-field)
[now](#method-now)
[old](#method-old)
[redirect](#method-redirect)
[response](#method-response)
[session](#method-session)
[throw](#method-throw)
[today](#method-today)
[validator](#method-validator)
[view](#method-view)

</div>

<a name="arrays"></a>
## Arrays and Objects

The `Arr` class works on dicts and lists, Python's two halves of a PHP array. Every method is a static method, and the ones that take a key accept "dot" notation to reach into nested dicts. Callbacks receive the value first and the key (or list index) second.

```python
from venom import Arr
```

<a name="method-array-accessible"></a>
#### `Arr.accessible()`

The `Arr.accessible` method determines if the given value is a dict or a list:

```python
Arr.accessible(['a', 'b'])

# True

Arr.accessible('abc')

# False
```

<a name="method-array-add"></a>
#### `Arr.add()`

The `Arr.add` method adds a given key / value pair to a dict if the given key doesn't already exist in the dict or is set to `None`:

```python
Arr.add({'name': 'Desk'}, 'price', 100)

# {'name': 'Desk', 'price': 100}

Arr.add({'name': 'Desk', 'price': None}, 'price', 100)

# {'name': 'Desk', 'price': 100}
```

<a name="method-array-array"></a>
#### `Arr.array()`

The `Arr.array` method retrieves a value from a deeply nested dict using "dot" notation (just as [Arr.get](#method-array-get) does), but raises a `TypeError` if the requested value is not a dict or list:

```python
Arr.array({'languages': ['PHP', 'Ruby']}, 'languages')

# ['PHP', 'Ruby']
```

<a name="method-array-boolean"></a>
#### `Arr.boolean()`

The `Arr.boolean` method retrieves a value like [Arr.get](#method-array-get), but raises a `TypeError` if the value is not a `bool`:

```python
Arr.boolean({'available': True}, 'available')

# True
```

<a name="method-array-collapse"></a>
#### `Arr.collapse()`

The `Arr.collapse` method collapses a list of lists into a single list:

```python
Arr.collapse([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

# [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

<a name="method-array-crossjoin"></a>
#### `Arr.crossJoin()`

The `Arr.crossJoin` method cross joins the given lists, returning a Cartesian product with all possible permutations:

```python
Arr.crossJoin([1, 2], ['a', 'b'])

# [[1, 'a'], [1, 'b'], [2, 'a'], [2, 'b']]
```

<a name="method-array-divide"></a>
#### `Arr.divide()`

The `Arr.divide` method returns two lists: one containing the keys and the other containing the values of the given dict:

```python
keys, values = Arr.divide({'name': 'Desk'})

# keys: ['name']

# values: ['Desk']
```

<a name="method-array-dot"></a>
#### `Arr.dot()`

The `Arr.dot` method flattens a multi-dimensional dict into a single level dict that uses "dot" notation to indicate depth:

```python
Arr.dot({'products': {'desk': {'price': 100}}})

# {'products.desk.price': 100}
```

<a name="method-array-every"></a>
#### `Arr.every()`

The `Arr.every` method ensures that all values pass a given truth test:

```python
Arr.every([1, 2, 3], lambda value, key: value > 0)

# True
```

<a name="method-array-except"></a>
#### `Arr.except_()`

The `Arr.except_` method removes the given key / value pairs from a dict. It has a trailing underscore because `except` is a reserved word in Python:

```python
Arr.except_({'name': 'Desk', 'price': 100}, ['price'])

# {'name': 'Desk'}
```

<a name="method-array-exists"></a>
#### `Arr.exists()`

The `Arr.exists` method checks that the given key exists in the provided dict, or the given index in a list:

```python
Arr.exists({'name': 'John Doe', 'age': 17}, 'name')

# True

Arr.exists({'name': 'John Doe', 'age': 17}, 'salary')

# False
```

<a name="method-array-first"></a>
#### `Arr.first()`

The `Arr.first` method returns the first element passing a given truth test:

```python
Arr.first([100, 200, 300], lambda value, key: value >= 150)

# 200
```

A default value may also be passed as the third parameter to the method. This value will be returned if no value passes the truth test:

```python
Arr.first([], None, 'default')

# 'default'
```

<a name="method-array-flatten"></a>
#### `Arr.flatten()`

The `Arr.flatten` method flattens a multi-dimensional dict or list into a single level list. The optional second argument limits the depth:

```python
Arr.flatten({'name': 'Joe', 'languages': ['PHP', 'Ruby']})

# ['Joe', 'PHP', 'Ruby']

Arr.flatten([1, [2, [3, [4]]]], 1)

# [1, 2, [3, [4]]]
```

<a name="method-array-float"></a>
#### `Arr.float()`

The `Arr.float` method retrieves a value like [Arr.get](#method-array-get), but raises a `TypeError` if the value is not a number. Integers are returned as floats:

```python
Arr.float({'price': 9}, 'price')

# 9.0
```

<a name="method-array-forget"></a>
#### `Arr.forget()`

The `Arr.forget` method removes a given key / value pair from a deeply nested dict using "dot" notation. It changes the dict in place:

```python
data = {'products': {'desk': {'price': 100}}}

Arr.forget(data, 'products.desk')

# {'products': {}}
```

<a name="method-array-get"></a>
#### `Arr.get()`

The `Arr.get` method retrieves a value from a deeply nested dict using "dot" notation:

```python
Arr.get({'products': {'desk': {'price': 100}}}, 'products.desk.price')

# 100
```

The `Arr.get` method also accepts a default value, which will be returned if the specified key is not present:

```python
Arr.get({'products': {'desk': {'price': 100}}}, 'products.desk.discount', 0)

# 0
```

<a name="method-array-has"></a>
#### `Arr.has()`

The `Arr.has` method checks whether a given item or items exists in a dict using "dot" notation. When a list of keys is given, all of them must exist:

```python
data = {'product': {'name': 'Desk', 'price': 100}}

Arr.has(data, 'product.name')

# True

Arr.has(data, ['product.price', 'product.discount'])

# False
```

<a name="method-array-hasall"></a>
#### `Arr.hasAll()`

The `Arr.hasAll` method determines if all of the specified keys exist in the given dict using "dot" notation:

```python
Arr.hasAll({'name': 'Taylor', 'language': 'PHP'}, ['name', 'language'])

# True
```

<a name="method-array-hasany"></a>
#### `Arr.hasAny()`

The `Arr.hasAny` method checks whether any item in a given set exists in a dict using "dot" notation:

```python
Arr.hasAny({'product': {'name': 'Desk', 'price': 100}}, ['product.price', 'product.discount'])

# True
```

<a name="method-array-integer"></a>
#### `Arr.integer()`

The `Arr.integer` method retrieves a value like [Arr.get](#method-array-get), but raises a `TypeError` if the value is not an `int`:

```python
Arr.integer({'age': 42}, 'age')

# 42
```

<a name="method-array-isassoc"></a>
#### `Arr.isAssoc()`

The `Arr.isAssoc` method returns `True` if the given value is a dict, the Python form of an associative array:

```python
Arr.isAssoc({'product': {'name': 'Desk'}})

# True

Arr.isAssoc([1, 2, 3])

# False
```

<a name="method-array-islist"></a>
#### `Arr.isList()`

The `Arr.isList` method returns `True` if the given value is a list:

```python
Arr.isList(['foo', 'bar', 'baz'])

# True
```

<a name="method-array-join"></a>
#### `Arr.join()`

The `Arr.join` method joins elements with a string. Using this method's third argument, you may also specify the joining string for the final element:

```python
items = ['Tailwind', 'Alpine', 'Laravel', 'Livewire']

Arr.join(items, ', ')

# 'Tailwind, Alpine, Laravel, Livewire'

Arr.join(items, ', ', ' and ')

# 'Tailwind, Alpine, Laravel and Livewire'
```

<a name="method-array-keyby"></a>
#### `Arr.keyBy()`

The `Arr.keyBy` method keys the list by the given key. If multiple items have the same key, only the last one will appear in the new dict:

```python
Arr.keyBy([
    {'product_id': 'prod-100', 'name': 'Desk'},
    {'product_id': 'prod-200', 'name': 'Chair'},
], 'product_id')

# {
#     'prod-100': {'product_id': 'prod-100', 'name': 'Desk'},
#     'prod-200': {'product_id': 'prod-200', 'name': 'Chair'},
# }
```

<a name="method-array-last"></a>
#### `Arr.last()`

The `Arr.last` method returns the last element passing a given truth test. A default value may be passed as the third argument:

```python
Arr.last([100, 200, 300, 110], lambda value, key: value >= 150)

# 300
```

<a name="method-array-map"></a>
#### `Arr.map()`

The `Arr.map` method iterates through the dict or list and passes each value and key to the given function. The value is replaced by the value returned by the function:

```python
Arr.map({'first': 'james', 'last': 'kirk'}, lambda value, key: value.capitalize())

# {'first': 'James', 'last': 'Kirk'}
```

<a name="method-array-map-spread"></a>
#### `Arr.mapSpread()`

The `Arr.mapSpread` method iterates over the list, passing each nested item's values into the given function:

```python
Arr.mapSpread([[0, 1], [2, 3], [4, 5]], lambda even, odd: even + odd)

# [1, 5, 9]
```

<a name="method-array-map-with-keys"></a>
#### `Arr.mapWithKeys()`

The `Arr.mapWithKeys` method iterates through the list and passes each value to the given function. The function should return a dict containing a single key / value pair:

```python
Arr.mapWithKeys([
    {'name': 'John', 'email': 'john@example.com'},
    {'name': 'Jane', 'email': 'jane@example.com'},
], lambda item, key: {item['email']: item['name']})

# {'john@example.com': 'John', 'jane@example.com': 'Jane'}
```

<a name="method-array-only"></a>
#### `Arr.only()`

The `Arr.only` method returns only the specified key / value pairs from the given dict:

```python
Arr.only({'name': 'Desk', 'price': 100, 'orders': 10}, ['name', 'price'])

# {'name': 'Desk', 'price': 100}
```

<a name="method-array-partition"></a>
#### `Arr.partition()`

The `Arr.partition` method returns a tuple of two lists: the values that pass the truth test and the ones that do not:

```python
underThree, equalOrAboveThree = Arr.partition([1, 2, 3, 4, 5, 6], lambda value, key: value < 3)

# underThree: [1, 2]

# equalOrAboveThree: [3, 4, 5, 6]
```

<a name="method-array-pluck"></a>
#### `Arr.pluck()`

The `Arr.pluck` method retrieves all of the values for a given key from a list:

```python
data = [
    {'developer': {'id': 1, 'name': 'Taylor'}},
    {'developer': {'id': 2, 'name': 'Abigail'}},
]

Arr.pluck(data, 'developer.name')

# ['Taylor', 'Abigail']
```

You may also specify how you wish the resulting dict to be keyed:

```python
Arr.pluck(data, 'developer.name', 'developer.id')

# {1: 'Taylor', 2: 'Abigail'}
```

<a name="method-array-prepend"></a>
#### `Arr.prepend()`

The `Arr.prepend` method will push an item onto the beginning of a list, returning a new list:

```python
Arr.prepend(['one', 'two', 'three', 'four'], 'zero')

# ['zero', 'one', 'two', 'three', 'four']
```

If needed, you may specify the key that should be used for the value, which places it first in a dict:

```python
Arr.prepend({'price': 100}, 'Desk', 'name')

# {'name': 'Desk', 'price': 100}
```

<a name="method-array-prependkeyswith"></a>
#### `Arr.prependKeysWith()`

The `Arr.prependKeysWith` method prepends all key names of a dict with the given prefix:

```python
Arr.prependKeysWith({'name': 'Desk', 'price': 100}, 'product.')

# {'product.name': 'Desk', 'product.price': 100}
```

<a name="method-array-pull"></a>
#### `Arr.pull()`

The `Arr.pull` method returns and removes a key / value pair from a dict. A default value may be passed as the third argument, returned if the key doesn't exist:

```python
data = {'name': 'Desk', 'price': 100}

name = Arr.pull(data, 'name')

# name: 'Desk'

# data: {'price': 100}
```

<a name="method-array-query"></a>
#### `Arr.query()`

The `Arr.query` method converts the dict into a query string. Nested keys are written with dots:

```python
Arr.query({
    'name': 'Taylor',
    'order': {
        'column': 'created_at',
        'direction': 'desc',
    },
})

# 'name=Taylor&order.column=created_at&order.direction=desc'
```

> [!NOTE]
> Laravel writes nested keys in brackets (`order[column]=created_at`). Venom writes them with dots.

<a name="method-array-random"></a>
#### `Arr.random()`

The `Arr.random` method returns a random value from a list:

```python
Arr.random([1, 2, 3, 4, 5])

# 4 - (retrieved randomly)
```

You may also specify the number of items to return as an optional second argument. Providing this argument will return a list, even if only one item is desired:

```python
Arr.random([1, 2, 3, 4, 5], 2)

# [2, 5] - (retrieved randomly)
```

<a name="method-array-reject"></a>
#### `Arr.reject()`

The `Arr.reject` method removes items using the given function:

```python
Arr.reject([100, '200', 300, '400', 500], lambda value, key: isinstance(value, str))

# [100, 300, 500]
```

<a name="method-array-select"></a>
#### `Arr.select()`

The `Arr.select` method selects a list of values from each item of a list:

```python
Arr.select([
    {'id': 1, 'name': 'Desk', 'price': 200},
    {'id': 2, 'name': 'Table', 'price': 150},
], ['name', 'price'])

# [{'name': 'Desk', 'price': 200}, {'name': 'Table', 'price': 150}]
```

<a name="method-array-set"></a>
#### `Arr.set()`

The `Arr.set` method sets a value within a deeply nested dict using "dot" notation, and returns the dict:

```python
Arr.set({'products': {'desk': {'price': 100}}}, 'products.desk.price', 200)

# {'products': {'desk': {'price': 200}}}
```

<a name="method-array-shuffle"></a>
#### `Arr.shuffle()`

The `Arr.shuffle` method returns the items of a list in random order. Pass a seed as the second argument for a repeatable order:

```python
Arr.shuffle([1, 2, 3, 4, 5])

# [3, 2, 5, 1, 4] - (generated randomly)
```

<a name="method-array-some"></a>
#### `Arr.some()`

The `Arr.some` method ensures that at least one of the values passes a given truth test:

```python
Arr.some([1, 2, 3], lambda value, key: value > 2)

# True
```

<a name="method-array-sort"></a>
#### `Arr.sort()`

The `Arr.sort` method sorts a list by its values:

```python
Arr.sort(['Desk', 'Table', 'Chair'])

# ['Chair', 'Desk', 'Table']
```

You may also sort the list by a key, or by the results of a given function:

```python
Arr.sort([{'name': 'Desk'}, {'name': 'Table'}, {'name': 'Chair'}], 'name')

# [{'name': 'Chair'}, {'name': 'Desk'}, {'name': 'Table'}]

Arr.sort(products, lambda product: product['price'])
```

<a name="method-array-sort-desc"></a>
#### `Arr.sortDesc()`

The `Arr.sortDesc` method sorts a list in descending order by its values, and accepts the same key or function as `Arr.sort`:

```python
Arr.sortDesc(['Desk', 'Table', 'Chair'])

# ['Table', 'Desk', 'Chair']
```

<a name="method-array-sort-recursive"></a>
#### `Arr.sortRecursive()`

The `Arr.sortRecursive` method recursively sorts a dict by its keys and its lists by their values:

```python
Arr.sortRecursive({'b': [3, 1, 2], 'a': {'y': 1, 'x': 2}})

# {'a': {'x': 2, 'y': 1}, 'b': [1, 2, 3]}
```

<a name="method-array-sort-recursive-desc"></a>
#### `Arr.sortRecursiveDesc()`

The `Arr.sortRecursiveDesc` method is the same as `Arr.sortRecursive`, in descending order.

<a name="method-array-string"></a>
#### `Arr.string()`

The `Arr.string` method retrieves a value like [Arr.get](#method-array-get), but raises a `TypeError` if the value is not a `str`:

```python
Arr.string({'name': 'Joe'}, 'name')

# 'Joe'
```

<a name="method-array-take"></a>
#### `Arr.take()`

The `Arr.take` method returns a new list with the specified number of items. A negative number takes items from the end:

```python
Arr.take([0, 1, 2, 3, 4, 5], 3)

# [0, 1, 2]

Arr.take([0, 1, 2, 3, 4, 5], -2)

# [4, 5]
```

<a name="method-array-to-css-classes"></a>
#### `Arr.toCssClasses()`

The `Arr.toCssClasses` method conditionally compiles a CSS class string. The method accepts a dict of classes where the key contains the class or classes you wish to add, while the value is a boolean expression. A list of class names is also accepted:

```python
isActive = False
hasError = True

Arr.toCssClasses({'p-4': True, 'font-bold': isActive, 'bg-red': hasError})

# 'p-4 bg-red'
```

This is the same logic as Fang's [`@class` directive](/docs/{{version}}/fang#conditional-classes).

<a name="method-array-to-css-styles"></a>
#### `Arr.toCssStyles()`

The `Arr.toCssStyles` method conditionally compiles a CSS style string, in the same way:

```python
Arr.toCssStyles({'background-color: blue': True, 'color: blue': False})

# 'background-color: blue;'
```

<a name="method-array-undot"></a>
#### `Arr.undot()`

The `Arr.undot` method expands a single-dimensional dict that uses "dot" notation into a multi-dimensional dict:

```python
Arr.undot({'user.name': 'Kevin Malone', 'user.occupation': 'Accountant'})

# {'user': {'name': 'Kevin Malone', 'occupation': 'Accountant'}}
```

<a name="method-array-where"></a>
#### `Arr.where()`

The `Arr.where` method filters a dict or list using the given function:

```python
Arr.where([100, '200', 300, '400', 500], lambda value, key: isinstance(value, str))

# ['200', '400']

Arr.where({1: 'a', 2: 'b', 3: 'c'}, lambda value, key: key > 1)

# {2: 'b', 3: 'c'}
```

<a name="method-array-where-not-null"></a>
#### `Arr.whereNotNull()`

The `Arr.whereNotNull` method removes all `None` values from the given list:

```python
Arr.whereNotNull([0, None])

# [0]
```

<a name="method-array-wrap"></a>
#### `Arr.wrap()`

The `Arr.wrap` method wraps the given value in a list. If the given value is already a list it will be returned without modification, and `None` becomes an empty list:

```python
Arr.wrap('Laravel')

# ['Laravel']

Arr.wrap(None)

# []
```

<a name="method-data-fill"></a>
#### `data_fill()`

The `data_fill` function sets a missing value within a nested dict or object using "dot" notation:

```python
from venom import data_fill

data = {'products': {'desk': {'price': 100}}}

data_fill(data, 'products.desk.price', 200)

# {'products': {'desk': {'price': 100}}}

data_fill(data, 'products.desk.discount', 10)

# {'products': {'desk': {'price': 100, 'discount': 10}}}
```

This function also accepts asterisks as wildcards and will fill the target accordingly.

<a name="method-data-forget"></a>
#### `data_forget()`

The `data_forget` function removes a value within a nested dict or object using "dot" notation:

```python
from venom import data_forget

data = {'products': {'desk': {'price': 100}}}

data_forget(data, 'products.desk.price')

# {'products': {'desk': {}}}
```

This function also accepts wildcards using asterisks and will remove values on the target accordingly:

```python
data = {
    'products': [
        {'name': 'Desk 1', 'price': 100},
        {'name': 'Desk 2', 'price': 150},
    ],
}

data_forget(data, 'products.*.price')

# {'products': [{'name': 'Desk 1'}, {'name': 'Desk 2'}]}
```

<a name="method-data-get"></a>
#### `data_get()`

The `data_get` function retrieves a value from a nested dict, list or object using "dot" notation. Objects are read by attribute, so it works on models too:

```python
from venom import data_get

data = {'products': {'desk': {'price': 100}}}

data_get(data, 'products.desk.price')

# 100
```

The `data_get` function also accepts a default value, which will be returned if the specified key is not found:

```python
data_get(data, 'products.desk.discount', 0)

# 0
```

The function also accepts wildcards using asterisks, which may target any key of the dict or list:

```python
data = {
    'product-one': {'name': 'Desk 1', 'price': 100},
    'product-two': {'name': 'Desk 2', 'price': 150},
}

data_get(data, '*.name')

# ['Desk 1', 'Desk 2']
```

The `{first}` and `{last}` placeholders may be used to retrieve the first or last items in a list:

```python
flight = {
    'segments': [
        {'from': 'LHR', 'departure': '9:00', 'to': 'IST', 'arrival': '15:00'},
        {'from': 'IST', 'departure': '16:00', 'to': 'PKX', 'arrival': '20:00'},
    ],
}

data_get(flight, 'segments.{first}.arrival')

# '15:00'
```

<a name="method-data-set"></a>
#### `data_set()`

The `data_set` function sets a value within a nested dict or object using "dot" notation:

```python
from venom import data_set

data = {'products': {'desk': {'price': 100}}}

data_set(data, 'products.desk.price', 200)

# {'products': {'desk': {'price': 200}}}
```

This function also accepts wildcards using asterisks and will set values on the target accordingly:

```python
data = {
    'products': [
        {'name': 'Desk 1', 'price': 100},
        {'name': 'Desk 2', 'price': 150},
    ],
}

data_set(data, 'products.*.price', 200)

# {'products': [{'name': 'Desk 1', 'price': 200}, {'name': 'Desk 2', 'price': 200}]}
```

By default, any existing values are overwritten. If you wish to only set a value if it doesn't exist, you may pass `False` as the fourth argument to the function:

```python
data_set(data, 'products.desk.price', 200, False)
```

<a name="method-head"></a>
#### `head()`

The `head` function returns the first element in the given list, or `None` when it is empty:

```python
from venom import head

head([100, 200, 300])

# 100
```

<a name="method-last"></a>
#### `last()`

The `last` function returns the last element in the given list, or `None` when it is empty:

```python
from venom import last

last([100, 200, 300])

# 300
```

<a name="strings"></a>
## Strings

String manipulation lives on the `Str` class, documented on its own page: [Strings](/docs/{{version}}/strings). The string helpers below are functions.

<a name="method-__"></a>
#### `__()`

The `__` function translates the given translation string or translation key using your [language files](/docs/{{version}}/localization):

```python
from venom import __

__('Welcome to our application')

__('messages.welcome', {'name': 'Ada'})
```

If the specified translation string or key does not exist, the `__` function will return the given value. So, using the example above, the `__` function would return `messages.welcome` if that translation key does not exist.

<a name="method-class-basename"></a>
#### `class_basename()`

The `class_basename` function returns the class name of the given class or object with the class's module removed:

```python
from venom import Collection, class_basename

class_basename(Collection)

# 'Collection'

class_basename(post)

# 'Post'
```

<a name="method-trans"></a>
#### `trans()`

The `trans` function translates the given translation key using your [language files](/docs/{{version}}/localization), the same as `__`:

```python
from venom import trans

trans('messages.welcome')
```

If the specified translation key does not exist, the `trans` function will return the given key. Called with no arguments, it returns the `Lang` facade.

<a name="method-trans-choice"></a>
#### `trans_choice()`

The `trans_choice` function translates the given translation key with inflection:

```python
from venom import trans_choice

trans_choice('messages.notifications', unreadCount)
```

See [pluralization](/docs/{{version}}/localization#pluralization).

<a name="urls"></a>
## URLs

<a name="method-route"></a>
#### `route()`

The `route` function generates a URL for a given [named route](/docs/{{version}}/routing#named-routes):

```python
from venom import route

url = route('route.name')
```

If the route accepts parameters, you may pass them as the second argument to the function:

```python
url = route('route.name', {'id': 1})
```

You may also pass a model (any object with an `id` or a `getRouteKey` method) instead of a dict, to fill the route's first parameter:

```python
url = route('posts.show', post)
```

<a name="method-url"></a>
#### `url()`

The `url` function generates a fully qualified URL to the given path, on the `app.url` configuration value:

```python
from venom import url

url('user/profile')

# 'https://example.com/user/profile'
```

If no path is provided, the application's base URL is returned:

```python
url()

# 'https://example.com'
```

<a name="miscellaneous"></a>
## Miscellaneous

<a name="method-abort"></a>
#### `abort()`

The `abort` function raises an [HTTP exception](/docs/{{version}}/errors#http-exceptions) which will be rendered by the exception handler:

```python
from venom import abort

abort(403)
```

You may also provide the exception's message and custom HTTP response headers that should be sent to the browser:

```python
abort(403, 'Unauthorized.', {'X-Reason': 'suspended'})
```

<a name="method-abort-if"></a>
#### `abortIf()`

The `abortIf` function raises an HTTP exception if a given condition is true:

```python
from venom import abortIf

abortIf(not user.isAdmin, 403)
```

Like the `abort` method, you may also provide the exception's message as the third argument.

<a name="method-abort-unless"></a>
#### `abortUnless()`

The `abortUnless` function raises an HTTP exception if a given condition is false:

```python
from venom import abortUnless

abortUnless(user.isAdmin, 403, 'Admins only.')
```

<a name="method-auth"></a>
#### `auth()`

The `auth` function returns the request's [authenticator](/docs/{{version}}/authentication). You may use it as an alternative to the `Auth` facade:

```python
from venom import auth

user = auth().user()
```

If needed, you may specify which guard instance you would like to access:

```python
user = auth('api').user()
```

<a name="method-back"></a>
#### `back()`

The `back` function generates a [redirect HTTP response](/docs/{{version}}/responses#redirects) to the user's previous location, or to the fallback (`/` by default) when there is none:

```python
from venom import back

return back()

return back('/dashboard', 303)
```

<a name="method-bcrypt"></a>
#### `bcrypt()`

The `bcrypt` function [hashes](/docs/{{version}}/hashing) the given value using the configured hashing driver:

```python
from venom import bcrypt

password = bcrypt('my-secret-password')
```

<a name="method-cache"></a>
#### `cache()`

The `cache` function may be used to get values from the cache. If the given key does not exist in the cache, an optional default value will be returned:

```python
from venom import cache

value = cache('key')

value = cache('key', 'default')
```

You may add items to the cache by passing a dict of key / value pairs to the function. You should also pass the number of seconds the cached value should be considered valid:

```python
cache({'key': 'value'}, 300)
```

Called with no arguments, `cache()` returns the `Cache` facade.

<a name="method-collect"></a>
#### `collect()`

The `collect` function creates a [collection](/docs/{{version}}/collections) instance from the given value:

```python
from venom import collect

collection = collect(['Taylor', 'Abigail'])
```

<a name="method-config"></a>
#### `config()`

The `config` function gets the value of a [configuration](/docs/{{version}}/configuration) variable. The configuration values may be accessed using "dot" syntax, which includes the name of the file and the option you wish to access. You may also provide a default value that is returned if the configuration option does not exist:

```python
from venom import config

value = config('app.timezone')

value = config('app.timezone', 'UTC')
```

Called with no arguments, it returns every configuration value as a dict.

> [!NOTE]
> Laravel sets configuration at runtime with `config(['key' => 'value'])`. Venom's `config` only reads; to set a value, use `setConfig('app.debug', True)` from `venom.support.config`.

<a name="method-context"></a>
#### `context()`

The `context` function returns the current request's context: the per-request store Venom keeps the request, the session and other request state in. Outside a request it returns an empty context:

```python
from venom import context

context().set('tenant', tenant)

tenant = context().get('tenant')

if context().has('tenant'):
    # ...
```

<a name="method-cookie"></a>
#### `cookie()`

The `cookie` function reads a cookie of the current request, or creates a new [cookie](/docs/{{version}}/requests#cookies) instance:

```python
from venom import cookie

theme = cookie('theme')

themeCookie = cookie('theme', 'dark', 60 * 24 * 30)
```

Called with no arguments, it returns the request's cookie jar, which has `get`, `has`, `make`, `forever`, `queue`, `unqueue`, `forget`, and `hasQueued`:

```python
cookie().queue('theme', 'dark', 60)
```

<a name="method-csrf-field"></a>
#### `csrf_field()`

The `csrf_field` function generates an HTML `hidden` input field containing the value of the CSRF token:

```python
from venom import csrf_field

csrf_field()

# '<input type="hidden" name="_token" value="...">'
```

In Fang, prefer the [`@csrf` directive](/docs/{{version}}/fang#csrf-field). The helper returns a plain string, so inside a template it must be printed raw: `{!! csrf_field() !!}`.

<a name="method-csrf-token"></a>
#### `csrf_token()`

The `csrf_token` function retrieves the value of the current CSRF token, or an empty string when the request has no session:

```python
from venom import csrf_token

token = csrf_token()
```

<a name="method-dispatch"></a>
#### `dispatch()`

The `dispatch` function pushes the given [job](/docs/{{version}}/queues#creating-jobs) onto the job queue. It returns a pending dispatch, so you may choose the queue, connection, and delay:

```python
from venom import dispatch

dispatch(ProcessPodcast(podcast))

dispatch(ProcessPodcast(podcast)).onQueue('audio').delay(60)
```

A plain function is accepted too, and is queued as a closure job:

```python
dispatch(lambda: Log.info('Queued closure ran.'))
```

The pending dispatch also has `onConnection`, `allOnQueue`, `allOnConnection`, `withoutDelay`, `afterCommit`, and `beforeCommit`.

<a name="method-dispatch-sync"></a>
#### `dispatchSync()`

The `dispatchSync` function runs the given job immediately, in the current process, and returns its result:

```python
from venom import dispatchSync

dispatchSync(ProcessPodcast(podcast))
```

<a name="method-env"></a>
#### `env()`

The `env` function retrieves the value of an [environment variable](/docs/{{version}}/configuration#environment-configuration) or returns a default value:

```python
from venom import env

env('APP_ENV')

env('APP_ENV', 'production')
```

Some values are converted, ignoring case: `true`, `yes` and `on` become `True`; `false`, `no` and `off` become `False`; and `null` becomes `None`.

> [!WARNING]
> `"1"` and `"0"` are converted too, to `True` and `False`. A variable such as `QUEUE_TRIES=1` therefore comes back as `True`, so read number settings with care, for example `int(os.environ.get('QUEUE_TRIES', 3))`.

<a name="method-event"></a>
#### `event()`

The `event` function dispatches the given [event](/docs/{{version}}/events) to its listeners, and returns their responses:

```python
from venom import event

event(UserRegistered(user))
```

An event may also be a string name with a payload:

```python
event('cart.cleared', {'cartId': cart.id})
```

<a name="method-method-field"></a>
#### `method_field()`

The `method_field` function generates an HTML `hidden` input field containing the spoofed value of the form's HTTP verb. For example, a form that should be sent as `DELETE`:

```python
from venom import method_field

method_field('delete')

# '<input type="hidden" name="_method" value="DELETE">'
```

In Fang, prefer the [`@method` directive](/docs/{{version}}/fang#method-field).

<a name="method-now"></a>
#### `now()`

The `now` function creates a new `Carbon` instance for the current time, optionally in a timezone. `Carbon` is a subclass of Python's `datetime` with Laravel's date methods, such as `addDays`, `subHours`, `startOfDay`, `isPast`, `diffForHumans`, `toDateString`, and `format` with PHP's format letters:

```python
from venom import now

now()

now('Africa/Lagos')

now().subHours(2).diffForHumans()

# '2 hours ago'
```

<a name="method-old"></a>
#### `old()`

The `old` function retrieves an [old input](/docs/{{version}}/requests#old-input) value flashed into the session:

```python
from venom import old

value = old('value')

value = old('value', 'default')
```

Since the "default value" provided as the second argument to the `old` function is often an attribute of a model, you will usually write it in Fang like this:

```fang
<input type="text" name="name" value="{{ old('name', $user->name) }}">
```

<a name="method-redirect"></a>
#### `redirect()`

The `redirect` function returns a [redirect HTTP response](/docs/{{version}}/responses#redirects), or returns the redirector instance if called with no arguments:

```python
from venom import redirect

return redirect('/home')

return redirect('/home', 301)

return redirect().route('route.name')
```

The redirector has `to`, `route`, `back`, `intended`, `home`, `with_` (flash data), `withInput`, `withErrors`, and `withCookie`:

```python
return redirect().back().withErrors({'email': 'Unknown address.'}).withInput()
```

<a name="method-response"></a>
#### `response()`

The `response` function creates a [response](/docs/{{version}}/responses) instance or obtains an instance of the response factory. A dict or list becomes a JSON response; anything else becomes an HTML response:

```python
from venom import response

return response('Hello World', 200, {'X-Header': 'value'})

return response({'status': 'ok'}, 201)
```

Called with no arguments, it returns the factory, which has `make`, `json`, `noContent`, `redirectTo`, and `view`:

```python
return response().json({'foo': 'bar'}, 200, {'X-Header': 'value'})

return response().view('welcome', {'name': 'Ada'}, 404)
```

<a name="method-session"></a>
#### `session()`

The `session` function may be used to get or set [session](/docs/{{version}}/session) values:

```python
from venom import session

value = session('key')

value = session('key', 'default')
```

You may set values by passing a dict of key / value pairs to the function:

```python
session({'chairs': 7, 'instruments': 3})
```

The session store will be returned if no value is passed to the function:

```python
value = session().get('key')

session().put('key', value)
```

A `RuntimeError` is raised when the request has no session, for example on a route outside the `web` middleware group.

<a name="method-throw"></a>
#### `throw()`

The `throw` function raises the given exception. It works inside a lambda, where Python's `raise` statement cannot be written:

```python
from venom import throw

findOrFail = lambda key: store.get(key) or throw(KeyError(key))
```

<a name="method-today"></a>
#### `today()`

The `today` function creates a new `Carbon` instance for the start of the current date, optionally in a timezone:

```python
from venom import today

today()

today('Africa/Lagos').format('Y-m-d')
```

<a name="method-validator"></a>
#### `validator()`

The `validator` function creates a new [validator](/docs/{{version}}/validation) instance with the given arguments. You may use it as an alternative to `Validator`:

```python
from venom import validator

checker = validator(data, {'email': 'required|email'}, messages, attributes)

if checker.fails():
    # ...
```

<a name="method-view"></a>
#### `view()`

The `view` function retrieves a [view](/docs/{{version}}/views) instance:

```python
from venom import view

return view('auth.login')

return view('posts.show', {'post': post})
```
