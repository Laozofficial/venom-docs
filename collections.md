# Collections

- [Introduction](#introduction)
    - [Creating Collections](#creating-collections)
    - [Collections Are Lists](#collections-are-lists)
    - [Keyed Collections](#keyed-collections)
- [Available Methods](#available-methods)

<a name="introduction"></a>
## Introduction

The `venom.support.collection.Collection` class provides a fluent, convenient wrapper for working with lists of data. For example, check out the following code. We'll use the `collect` helper to create a new collection instance from the list, run the `upper` function on each element, and then remove all empty elements:

```python
from venom import collect

names = collect(['taylor', 'abigail', None]).map(
    lambda name: name.upper() if name else None
).reject(
    lambda name: name is None
)

# Collection(['TAYLOR', 'ABIGAIL'])
```

> [!NOTE]
> New to `lambda`? It is a small function written in place: `lambda name: name is None` receives
> `name` and returns `name is None`. A named function works wherever a lambda does. See
> [What Is a Lambda?](/docs/{{version}}/routing#what-is-a-lambda)

As you can see, the `Collection` class allows you to chain its methods to perform fluent mapping and reducing of the underlying list. In general, collections are immutable, meaning every `Collection` method returns an entirely new `Collection` instance. The exceptions are `push` and `prepend`, which add to the collection itself.

Items may be dicts or objects. Methods that take a key, such as `pluck('name')` or `where('role', 'admin')`, read a dict key or an object attribute, so rows from the `DB` facade and models from any ORM fit the same way. VenomORM's queries return VenomORM's own collection, which has these methods too.

<a name="creating-collections"></a>
### Creating Collections

As mentioned above, the `collect` helper returns a new `Collection` instance for the given list. So, creating a collection is as simple as:

```python
from venom import collect

collection = collect([1, 2, 3])
```

You may also create a collection using the `make` method, or the class itself:

```python
from venom import Collection

collection = Collection.make([1, 2, 3])

collection = Collection([1, 2, 3])
```

`collect()` with no argument gives an empty collection, and any iterable works, such as a generator or a `range`:

```python
collect(range(1, 6))  # Collection([1, 2, 3, 4, 5])
```

> [!NOTE]
> Laravel collections can be extended with macros. Venom's cannot; subclass `Collection` if you need methods of your own.

<a name="collections-are-lists"></a>
### Collections Are Lists

`Collection` is a subclass of Python's `list`, so everything you know about lists works on a collection: `len(collection)`, `for item in collection`, `collection[0]`, slicing, `item in collection`, and passing it anywhere a list is expected.

A few `list` methods are replaced by Laravel's: `count()` returns the number of items (not the number of times a value appears), and `reverse()` returns a new reversed collection instead of reversing in place.

<a name="keyed-collections"></a>
### Keyed Collections

Laravel collections can hold keys, like a PHP array. A Venom collection created from a dict keeps its keys, and so do the collections returned by `keyBy`, `groupBy`, `mapWithKeys`, and `pluck` with a key:

```python
prices = collect({'apple': 3, 'pear': 2})

prices['apple']        # 3
prices.get('plum', 0)  # 0
'pear' in prices       # True
prices.keys()          # Collection(['apple', 'pear'])
prices.all()           # {'apple': 3, 'pear': 2}
```

Iterating a keyed collection yields its values. Indexing, `get`, `in`, `keys()`, `all()` and `toDict()` use the keys.

Methods that keep, drop, order or change items keep each one under its key:

```python
prices.filter(lambda price: price > 2).all()   # {'apple': 3}
prices.sortBy(lambda price: price).all()       # {'pear': 2, 'apple': 3}
prices.map(lambda price: price * 2).all()      # {'apple': 6, 'pear': 4}
prices.values().all()                          # [3, 2]
```

<a name="available-methods"></a>
## Available Methods

For the majority of the remaining collection documentation, we'll discuss each method available on the `Collection` class. Remember, all of these methods may be chained to fluently manipulate the underlying list.

<div class="collection-method-list" markdown="1">

[all](#method-all)
[average](#method-average)
[avg](#method-avg)
[chunk](#method-chunk)
[collapse](#method-collapse)
[concat](#method-concat)
[contains](#method-contains)
[count](#method-count)
[each](#method-each)
[every](#method-every)
[filter](#method-filter)
[first](#method-first)
[flatMap](#method-flatmap)
[flatten](#method-flatten)
[get](#method-get)
[groupBy](#method-groupby)
[implode](#method-implode)
[isEmpty](#method-isempty)
[isNotEmpty](#method-isnotempty)
[keyBy](#method-keyby)
[keys](#method-keys)
[last](#method-last)
[make](#method-make)
[map](#method-map)
[mapWithKeys](#method-mapwithkeys)
[max](#method-max)
[merge](#method-merge)
[min](#method-min)
[only](#method-only)
[partition](#method-partition)
[pluck](#method-pluck)
[prepend](#method-prepend)
[push](#method-push)
[random](#method-random)
[reduce](#method-reduce)
[reject](#method-reject)
[reverse](#method-reverse)
[select](#method-select)
[skip](#method-skip)
[some](#method-some)
[sortBy](#method-sortby)
[sortByDesc](#method-sortbydesc)
[sum](#method-sum)
[take](#method-take)
[toArray](#method-toarray)
[toDict](#method-todict)
[toJson](#method-tojson)
[unique](#method-unique)
[values](#method-values)
[where](#method-where)
[whereIn](#method-wherein)
[whereNotIn](#method-wherenotin)
[whereNotNull](#method-wherenotnull)
[whereNull](#method-wherenull)

</div>

<a name="method-listing"></a>
## Method Listing

<a name="method-all"></a>
#### `all()`

The `all` method returns the underlying list represented by the collection, or a dict for a [keyed collection](#keyed-collections):

```python
collect([1, 2, 3]).all()

# [1, 2, 3]

collect({'a': 1, 'b': 2}).all()

# {'a': 1, 'b': 2}
```

<a name="method-average"></a>
#### `average()`

Alias for the [avg](#method-avg) method.

<a name="method-avg"></a>
#### `avg()`

The `avg` method returns the average value of the items, or of a given key. It returns `None` for an empty collection:

```python
collect([{'foo': 10}, {'foo': 10}, {'foo': 20}, {'foo': 40}]).avg('foo')

# 20.0

collect([1, 1, 2, 4]).avg()

# 2.0
```

> [!NOTE]
> A missing or `None` value counts as 0 and is still counted in the number of items. To average only the items that have a value, filter first: `orders.whereNotNull('total').avg('total')`.

<a name="method-chunk"></a>
#### `chunk()`

The `chunk` method breaks the collection into multiple, smaller collections of a given size:

```python
chunks = collect([1, 2, 3, 4, 5, 6, 7]).chunk(4)

chunks.all()

# [Collection([1, 2, 3, 4]), Collection([5, 6, 7])]
```

This method is especially useful in [views](/docs/{{version}}/views) when working with a grid system such as [Bootstrap](https://getbootstrap.com/docs/5.3/layout/grid/). For example, imagine you have a collection of products you want to display in a grid:

```fang
@foreach ($products->chunk(3) as $chunk)
    <div class="row">
        @foreach ($chunk as $product)
            <div class="col-xs-4">{{ $product->name }}</div>
        @endforeach
    </div>
@endforeach
```

<a name="method-collapse"></a>
#### `collapse()`

The `collapse` method collapses a collection of lists into a single, flat collection:

```python
collect([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]).collapse()

# Collection([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

Only one level is collapsed. To flatten every level, use [flatten](#method-flatten).

<a name="method-concat"></a>
#### `concat()`

The `concat` method appends the given list or collection's values onto the end of a new collection:

```python
collect(['John Doe']).concat(['Jane Doe']).concat(collect(['Johnny Doe']))

# Collection(['John Doe', 'Jane Doe', 'Johnny Doe'])
```

<a name="method-contains"></a>
#### `contains()`

The `contains` method determines whether the collection contains a given item. You may pass a function to the `contains` method to determine if an element exists in the collection matching a given truth test:

```python
collect([1, 2, 3, 4, 5]).contains(lambda value: value > 5)

# False
```

Alternatively, you may pass a value to the `contains` method to determine whether the collection contains a given item value:

```python
collect(['Desk', 'Chair']).contains('Desk')

# True
```

You may also pass a key / value pair to the `contains` method, which will determine if the given pair exists in the collection:

```python
collect([
    {'product': 'Desk', 'price': 200},
    {'product': 'Chair', 'price': 100},
]).contains('product', 'Bookcase')

# False
```

> [!NOTE]
> On a [keyed collection](#keyed-collections), `contains(value)` checks the keys, like Python's `in`. Use `contains(lambda value: value == x)` to check the values.

<a name="method-count"></a>
#### `count()`

The `count` method returns the total number of items in the collection:

```python
collect([1, 2, 3, 4]).count()

# 4
```

`len(collection)` returns the same.

<a name="method-each"></a>
#### `each()`

The `each` method iterates over the items in the collection and passes each item to a function. It returns the collection, so you may keep chaining:

```python
users.each(lambda user: sendWelcome(user))
```

If you would like to stop iterating through the items, you may return `False` from your function:

```python
def handle(item):
    if item > 3:
        return False

    print(item)


collect([1, 2, 3, 4, 5]).each(handle)  # prints 1, 2, 3
```

<a name="method-every"></a>
#### `every()`

The `every` method may be used to verify that all elements of a collection pass a given truth test:

```python
collect([1, 2, 3, 4]).every(lambda value: value > 2)

# False
```

If the collection is empty, the `every` method will return `True`.

<a name="method-filter"></a>
#### `filter()`

The `filter` method filters the collection using the given function, keeping only those items that pass a given truth test:

```python
collect([1, 2, 3, 4]).filter(lambda value: value > 2)

# Collection([3, 4])
```

If no function is supplied, all entries of the collection that are falsy (`None`, `False`, `0`, `''`, `[]`) will be removed:

```python
collect([1, 2, 3, None, False, '', 0, []]).filter()

# Collection([1, 2, 3])
```

For the inverse of `filter`, see the [reject](#method-reject) method.

<a name="method-first"></a>
#### `first()`

The `first` method returns the first element in the collection that passes a given truth test:

```python
collect([1, 2, 3, 4]).first(lambda value: value > 2)

# 3
```

You may also call the `first` method with no arguments to get the first element in the collection. If the collection is empty, `None` is returned:

```python
collect([1, 2, 3, 4]).first()

# 1
```

A second argument is the default when nothing matches:

```python
collect([1, 2]).first(lambda value: value > 5, 'none')

# 'none'
```

<a name="method-flatmap"></a>
#### `flatMap()`

The `flatMap` method iterates through the collection and passes each value to the given function. The function returns a list for each item, and the lists are joined into one collection:

```python
collect([
    {'name': 'Sally', 'roles': ['admin', 'editor']},
    {'name': 'Abigail', 'roles': ['viewer']},
]).flatMap(lambda user: user['roles'])

# Collection(['admin', 'editor', 'viewer'])
```

<a name="method-flatten"></a>
#### `flatten()`

The `flatten` method flattens a multi-dimensional collection of lists into a single dimension, however deeply they nest:

```python
collect(['taylor', ['php', 'javascript', ['python']]]).flatten()

# Collection(['taylor', 'php', 'javascript', 'python'])
```

Lists and tuples are flattened; dicts are kept as items.

<a name="method-get"></a>
#### `get()`

The `get` method returns the item at a given key or position. If the key does not exist, `None` is returned, or the default you pass:

```python
collect({'name': 'taylor', 'framework': 'laravel'}).get('name')

# 'taylor'

collect({'name': 'taylor'}).get('age', 34)

# 34

collect(['a', 'b']).get(5, 'none')

# 'none'
```

<a name="method-groupby"></a>
#### `groupBy()`

The `groupBy` method groups the collection's items by a given key. The result is a [keyed collection](#keyed-collections) of collections:

```python
grouped = collect([
    {'account_id': 'account-x10', 'product': 'Chair'},
    {'account_id': 'account-x10', 'product': 'Bookcase'},
    {'account_id': 'account-x11', 'product': 'Desk'},
]).groupBy('account_id')

grouped.all()

# {
#     'account-x10': Collection([{'account_id': 'account-x10', 'product': 'Chair'},
#                                {'account_id': 'account-x10', 'product': 'Bookcase'}]),
#     'account-x11': Collection([{'account_id': 'account-x11', 'product': 'Desk'}]),
# }
```

Instead of passing a string key, you may pass a function. The function should return the value you wish to key the group by:

```python
grouped = users.groupBy(lambda user: user.email.split('@')[1])

grouped['example.com'].count()
```

<a name="method-implode"></a>
#### `implode()`

The `implode` method joins items in a collection. If the collection contains dicts or objects, you should pass the key of the attributes you wish to join, and the "glue" string you wish to place between the values:

```python
collect([
    {'account_id': 1, 'product': 'Desk'},
    {'account_id': 2, 'product': 'Chair'},
]).implode('product', ', ')

# 'Desk, Chair'
```

If the collection contains simple strings or numeric values, pass `None` as the key and the glue as the second argument:

```python
collect([1, 2, 3, 4, 5]).implode(None, '-')

# '1-2-3-4-5'
```

> [!WARNING]
> Laravel's one-argument form, `implode('-')`, does not join plain values in Venom: it reads `'-'` as a key. Pass `None` as the key, as above.

<a name="method-isempty"></a>
#### `isEmpty()`

The `isEmpty` method returns `True` if the collection is empty; otherwise, `False` is returned:

```python
collect([]).isEmpty()

# True
```

<a name="method-isnotempty"></a>
#### `isNotEmpty()`

The `isNotEmpty` method returns `True` if the collection is not empty; otherwise, `False` is returned:

```python
collect([]).isNotEmpty()

# False
```

<a name="method-keyby"></a>
#### `keyBy()`

The `keyBy` method keys the collection by the given key. If multiple items have the same key, only the last one will appear in the new collection:

```python
keyed = collect([
    {'product_id': 'prod-100', 'name': 'Desk'},
    {'product_id': 'prod-200', 'name': 'Chair'},
]).keyBy('product_id')

keyed.all()

# {
#     'prod-100': {'product_id': 'prod-100', 'name': 'Desk'},
#     'prod-200': {'product_id': 'prod-200', 'name': 'Chair'},
# }
```

You may also pass a function to the method. The function should return the value to key the collection by:

```python
keyed = products.keyBy(lambda item: item['product_id'].upper())

keyed['PROD-100']['name']  # 'Desk'
```

<a name="method-keys"></a>
#### `keys()`

The `keys` method returns all of the collection's keys. A plain collection's keys are its positions:

```python
collect({'prod-100': 'Desk', 'prod-200': 'Chair'}).keys()

# Collection(['prod-100', 'prod-200'])

collect(['a', 'b']).keys()

# Collection([0, 1])
```

<a name="method-last"></a>
#### `last()`

The `last` method returns the last element in the collection that passes a given truth test:

```python
collect([1, 2, 3, 4]).last(lambda value: value < 3)

# 2
```

You may also call the `last` method with no arguments to get the last element in the collection. If the collection is empty, `None` is returned. A second argument is the default:

```python
collect([1, 2, 3, 4]).last()

# 4
```

<a name="method-make"></a>
#### `make()`

The static `make` method creates a new collection instance. See the [Creating Collections](#creating-collections) section.

```python
from venom import Collection

collection = Collection.make([1, 2, 3])
```

<a name="method-map"></a>
#### `map()`

The `map` method iterates through the collection and passes each value to the given function. The function is free to modify the item and return it, thus forming a new collection of modified items:

```python
collect([1, 2, 3, 4, 5]).map(lambda item: item * 2)

# Collection([2, 4, 6, 8, 10])
```

<a name="method-mapwithkeys"></a>
#### `mapWithKeys()`

The `mapWithKeys` method iterates through the collection and passes each value to the given function. The function should return a dict containing a single key / value pair, and the result is a [keyed collection](#keyed-collections):

```python
keyed = collect([
    {'name': 'John', 'department': 'Sales', 'email': 'john@example.com'},
    {'name': 'Jane', 'department': 'Marketing', 'email': 'jane@example.com'},
]).mapWithKeys(lambda item: {item['email']: item['name']})

keyed.all()

# {'john@example.com': 'John', 'jane@example.com': 'Jane'}
```

<a name="method-max"></a>
#### `max()`

The `max` method returns the maximum value of a given key, or of the items. `None` values are ignored, and an empty collection returns `None`:

```python
collect([{'foo': 10}, {'foo': 20}]).max('foo')

# 20

collect([1, 2, 3, 4, 5]).max()

# 5
```

<a name="method-merge"></a>
#### `merge()`

The `merge` method returns a new collection with the given list or collection's items added to the end:

```python
collect(['Desk', 'Chair']).merge(['Bookcase', 'Door'])

# Collection(['Desk', 'Chair', 'Bookcase', 'Door'])
```

> [!NOTE]
> Laravel's `merge` overwrites matching string keys. Venom's appends the items, the same as [concat](#method-concat).

<a name="method-min"></a>
#### `min()`

The `min` method returns the minimum value of a given key, or of the items. `None` values are ignored, and an empty collection returns `None`:

```python
collect([{'foo': 10}, {'foo': 20}]).min('foo')

# 10

collect([1, 2, 3, 4, 5]).min()

# 1
```

<a name="method-only"></a>
#### `only()`

The `only` method keeps the items of a keyed collection that have one of the given keys:

```python
collect({'product_id': 1, 'name': 'Desk', 'price': 100}).only(['name', 'price']).all()

# {'name': 'Desk', 'price': 100}
```

On a list of rows it reduces every item to those keys, as [`select`](#method-select) does. A key an item does not have reads as `None`:

```python
collect([
    {'product_id': 1, 'name': 'Desk', 'price': 100, 'discount': False},
    {'product_id': 2, 'name': 'Chair', 'price': 50, 'discount': True},
]).only(['name', 'price'])

# Collection([{'name': 'Desk', 'price': 100}, {'name': 'Chair', 'price': 50}])
```

<a name="method-partition"></a>
#### `partition()`

The `partition` method separates the elements that pass a given truth test from those that do not. It returns a tuple of two collections, which you may unpack:

```python
underThree, equalOrAboveThree = collect([1, 2, 3, 4, 5, 6]).partition(lambda i: i < 3)

underThree.all()

# [1, 2]

equalOrAboveThree.all()

# [3, 4, 5, 6]
```

<a name="method-pluck"></a>
#### `pluck()`

The `pluck` method retrieves all of the values for a given key:

```python
collect([
    {'product_id': 'prod-100', 'name': 'Desk'},
    {'product_id': 'prod-200', 'name': 'Chair'},
]).pluck('name')

# Collection(['Desk', 'Chair'])
```

You may also specify how you wish the resulting collection to be keyed:

```python
plucked = products.pluck('name', 'product_id')

plucked.all()

# {'prod-100': 'Desk', 'prod-200': 'Chair'}
```

<a name="method-prepend"></a>
#### `prepend()`

The `prepend` method adds an item to the beginning of the collection. Unlike most methods, it changes the collection and returns it:

```python
collection = collect([1, 2, 3, 4, 5])

collection.prepend(0)

collection.all()

# [0, 1, 2, 3, 4, 5]
```

<a name="method-push"></a>
#### `push()`

The `push` method appends an item to the end of the collection. It changes the collection and returns it, so calls chain:

```python
collection = collect([1, 2, 3, 4])

collection.push(5).push(6)

collection.all()

# [1, 2, 3, 4, 5, 6]
```

<a name="method-random"></a>
#### `random()`

The `random` method returns a random item from the collection, or `None` when it is empty:

```python
collect([1, 2, 3, 4, 5]).random()

# 4 - (retrieved randomly)
```

You may pass an integer to `random` to specify how many items you would like to randomly retrieve. A collection of items is always returned when explicitly passing the number of items you wish to receive, and asking for more items than there are returns all of them in random order:

```python
collect([1, 2, 3, 4, 5]).random(3)

# Collection([2, 4, 5]) - (retrieved randomly)
```

<a name="method-reduce"></a>
#### `reduce()`

The `reduce` method reduces the collection to a single value, passing the result of each iteration into the subsequent iteration:

```python
collect([1, 2, 3]).reduce(lambda carry, item: (carry or 0) + item)

# 6
```

The value for `carry` on the first iteration is `None`; however, you may specify its initial value by passing a second argument to `reduce`:

```python
collect([1, 2, 3]).reduce(lambda carry, item: carry + item, 4)

# 10
```

<a name="method-reject"></a>
#### `reject()`

The `reject` method filters the collection using the given function. The function should return `True` if the item should be removed from the resulting collection:

```python
collect([1, 2, 3, 4]).reject(lambda value: value > 2)

# Collection([1, 2])
```

For the inverse of the `reject` method, see the [filter](#method-filter) method.

<a name="method-reverse"></a>
#### `reverse()`

The `reverse` method returns a new collection with the order of the items reversed, leaving the original as it was:

```python
collect(['a', 'b', 'c', 'd', 'e']).reverse()

# Collection(['e', 'd', 'c', 'b', 'a'])
```

<a name="method-select"></a>
#### `select()`

The `select` method reduces every item to the given keys, as a dict:

```python
collect([
    {'name': 'Ada', 'role': 'Developer', 'status': 'active'},
    {'name': 'Grace', 'role': 'Designer', 'status': 'away'},
]).select(['name', 'role'])

# Collection([{'name': 'Ada', 'role': 'Developer'}, {'name': 'Grace', 'role': 'Designer'}])
```

<a name="method-skip"></a>
#### `skip()`

The `skip` method returns a new collection, with the given number of elements removed from the beginning of the collection:

```python
collect([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]).skip(4)

# Collection([5, 6, 7, 8, 9, 10])
```

<a name="method-some"></a>
#### `some()`

The `some` method returns `True` when at least one item passes the given truth test:

```python
collect([1, 2, 3]).some(lambda value: value > 2)

# True
```

<a name="method-sortby"></a>
#### `sortBy()`

The `sortBy` method sorts the collection by the given key:

```python
sorted = collect([
    {'name': 'Desk', 'price': 200},
    {'name': 'Chair', 'price': 100},
    {'name': 'Bookcase', 'price': 150},
]).sortBy('price')

sorted.all()

# [
#     {'name': 'Chair', 'price': 100},
#     {'name': 'Bookcase', 'price': 150},
#     {'name': 'Desk', 'price': 200},
# ]
```

You may also pass your own function to determine how to sort the collection's values:

```python
products.sortBy(lambda product: len(product['colors']))
```

Pass `descending=True` to sort in the opposite order:

```python
products.sortBy('price', descending=True)
```

> [!NOTE]
> Sorting compares the values with Python's `<`, so every key must be comparable: sorting a key that is sometimes `None` raises a `TypeError`. Use a function such as `lambda product: product['price'] or 0`.

<a name="method-sortbydesc"></a>
#### `sortByDesc()`

This method has the same signature as the [sortBy](#method-sortby) method, but will sort the collection in the opposite order:

```python
products.sortByDesc('price')
```

<a name="method-sum"></a>
#### `sum()`

The `sum` method returns the sum of all items in the collection:

```python
collect([1, 2, 3, 4, 5]).sum()

# 15
```

If the collection contains dicts or objects, you should pass a key that will be used to determine which values to sum. Missing or `None` values count as 0:

```python
collect([
    {'name': 'JavaScript: The Good Parts', 'pages': 176},
    {'name': 'JavaScript: The Definitive Guide', 'pages': 1096},
]).sum('pages')

# 1272
```

In addition, you may pass your own function to determine which values of the collection to sum:

```python
collect([
    {'name': 'Chair', 'colors': ['Black']},
    {'name': 'Desk', 'colors': ['Black', 'Mahogany']},
    {'name': 'Bookcase', 'colors': ['Red', 'Beige', 'Brown']},
]).sum(lambda product: len(product['colors']))

# 6
```

<a name="method-take"></a>
#### `take()`

The `take` method returns a new collection with the specified number of items:

```python
collect([0, 1, 2, 3, 4, 5]).take(3)

# Collection([0, 1, 2])
```

You may also pass a negative integer to take the specified number of items from the end of the collection:

```python
collect([0, 1, 2, 3, 4, 5]).take(-2)

# Collection([4, 5])
```

<a name="method-toarray"></a>
#### `toArray()`

Alias for the [toDict](#method-todict) method, under Laravel's name.

<a name="method-todict"></a>
#### `toDict()`

The `toDict` method converts the collection into plain Python data: a list, or a dict for a [keyed collection](#keyed-collections). Items with a `toDict` method, such as models and nested collections, are converted too:

```python
collect([{'name': 'Desk', 'price': 200}]).toDict()

# [{'name': 'Desk', 'price': 200}]

users.groupBy('role').toDict()

# {'admin': [...], 'member': [...]}
```

<a name="method-tojson"></a>
#### `toJson()`

The `toJson` method converts the collection into a JSON string. Values JSON cannot represent, such as dates, are written as strings, and keyword arguments go to `json.dumps`:

```python
collect([{'name': 'Desk', 'price': 200}]).toJson()

# '[{"name": "Desk", "price": 200}]'

collect([{'name': 'Desk'}]).toJson(indent=2)
```

<a name="method-unique"></a>
#### `unique()`

The `unique` method returns all of the unique items in the collection, keeping the first of each:

```python
collect([1, 1, 2, 2, 3, 4, 2]).unique()

# Collection([1, 2, 3, 4])
```

When dealing with dicts or objects, you may specify the key used to determine uniqueness:

```python
collect([
    {'name': 'iPhone 6', 'brand': 'Apple', 'type': 'phone'},
    {'name': 'iPhone 5', 'brand': 'Apple', 'type': 'phone'},
    {'name': 'Apple Watch', 'brand': 'Apple', 'type': 'watch'},
    {'name': 'Galaxy S6', 'brand': 'Samsung', 'type': 'phone'},
    {'name': 'Galaxy Gear', 'brand': 'Samsung', 'type': 'watch'},
]).unique('brand').pluck('name')

# Collection(['iPhone 6', 'Galaxy S6'])
```

Items that are themselves dicts or lists are compared by their contents.

<a name="method-values"></a>
#### `values()`

The `values` method returns a new plain collection of the items, dropping the keys of a [keyed collection](#keyed-collections):

```python
collect({'a': 'Desk', 'b': 'Chair'}).values()

# Collection(['Desk', 'Chair'])
```

<a name="method-where"></a>
#### `where()`

The `where` method filters the collection by a given key / value pair:

```python
filtered = collect([
    {'product': 'Desk', 'price': 200},
    {'product': 'Chair', 'price': 100},
    {'product': 'Bookcase', 'price': 150},
    {'product': 'Door', 'price': 100},
]).where('price', 100)

filtered.all()

# [
#     {'product': 'Chair', 'price': 100},
#     {'product': 'Door', 'price': 100},
# ]
```

The `where` method uses `==` to compare values, so the string `'100'` does not equal the integer `100`.

Optionally, you may pass a comparison operator as the second parameter. Supported operators are: `=`, `!=`, `<>`, `>`, `>=`, `<`, and `<=`. The ordering operators never match an item whose value is `None`:

```python
filtered = collect([
    {'name': 'Jim', 'age': 34},
    {'name': 'Sally', 'age': None},
    {'name': 'Sue', 'age': 41},
]).where('age', '>', 35)

filtered.all()

# [{'name': 'Sue', 'age': 41}]
```

<a name="method-wherein"></a>
#### `whereIn()`

The `whereIn` method removes elements from the collection that do not have a specified item value that is contained within the given list:

```python
filtered = collect([
    {'product': 'Desk', 'price': 200},
    {'product': 'Chair', 'price': 100},
    {'product': 'Bookcase', 'price': 150},
    {'product': 'Door', 'price': 100},
]).whereIn('price', [150, 200])

filtered.all()

# [
#     {'product': 'Desk', 'price': 200},
#     {'product': 'Bookcase', 'price': 150},
# ]
```

<a name="method-wherenotin"></a>
#### `whereNotIn()`

The `whereNotIn` method removes elements from the collection that have a specified item value that is contained within the given list:

```python
filtered = products.whereNotIn('price', [150, 200])

filtered.all()

# [
#     {'product': 'Chair', 'price': 100},
#     {'product': 'Door', 'price': 100},
# ]
```

<a name="method-wherenotnull"></a>
#### `whereNotNull()`

The `whereNotNull` method returns items from the collection where the given key is not `None`:

```python
filtered = collect([
    {'name': 'Desk'},
    {'name': None},
    {'name': 'Bookcase'},
]).whereNotNull('name')

filtered.all()

# [{'name': 'Desk'}, {'name': 'Bookcase'}]
```

<a name="method-wherenull"></a>
#### `whereNull()`

The `whereNull` method returns items from the collection where the given key is `None` (or missing):

```python
filtered = collect([
    {'name': 'Desk'},
    {'name': None},
    {'name': 'Bookcase'},
]).whereNull('name')

filtered.all()

# [{'name': None}]
```
