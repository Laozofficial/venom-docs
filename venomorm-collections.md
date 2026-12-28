# VenomORM: Collections

- [Introduction](#introduction)
    - [Creating Collections](#creating-collections)
    - [Keyed Collections](#keyed-collections)
- [Available Methods](#available-methods)
- [Collections of Models](#collections-of-models)
    - [Model Collection Methods](#model-collection-methods)
- [Lazy Collections](#lazy-collections)
    - [Creating Lazy Collections](#creating-lazy-collections)
    - [Streaming Query Results](#streaming-query-results)
    - [Lazy Collection Methods](#lazy-collection-methods)
    - [Remembering Items](#remembering-items)

<a name="introduction"></a>
## Introduction

Every VenomORM method that returns more than one result returns a `venomorm.Collection`: the `get` method of a query, a model's `all`, and relationships read as attributes, such as `post.comments`.

A collection is a Python `list` with Laravel's collection methods on top. So everything a list can do, a collection can do, such as `for` loops, `len()`, indexing and slicing:

```python
users = User.where('active', 1).get()

for user in users:
    print(user.name)

len(users)
users[0]
```

And the collection methods let you map and reduce the results fluently. For example, remove the inactive users and gather the first name of each one that is left:

```python
names = User.all() \
    .reject(lambda user: user.active is False) \
    .map(lambda user: user.name)
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

The methods work the same way on collections of models and on collections of plain rows from the [query builder](/docs/{{version}}/queries). Wherever a method takes a key, it reads that attribute of a model, or that key of a `dict`.

> [!NOTE]
> Most collection methods return a new `Collection`, so you can keep chaining. The original collection is left as it was, except by the methods that say they change it, such as `push` and `prepend`.

<a name="creating-collections"></a>
### Creating Collections

You can create a collection from any list, with the class itself or with its `make` method:

```python
from venomorm import Collection

collection = Collection([1, 2, 3])

collection = Collection.make([1, 2, 3])
```

> [!NOTE]
> Venom's `collect()` helper creates Venom's own support collection, which is a separate class. The collections described on this page are the ones VenomORM returns from queries.

<a name="keyed-collections"></a>
### Keyed Collections

A collection created from a `dict` is keyed. `keyBy`, `groupBy`, `mapWithKeys` and `pluck` with a second argument return keyed collections too. A keyed collection is indexed and searched by key, while a `for` loop still runs over its values:

```python
byEmail = User.all().keyBy('email')

byEmail['ada@example.com']          # the User with that email
'ada@example.com' in byEmail        # True

for user in byEmail:                # the users
    ...

byEmail.keys().all()                # ['ada@example.com', ...]
byEmail.all()                       # {'ada@example.com': User(...), ...}
```

Reading a key that is not there raises `KeyError`; `get(key, default)` returns the default instead. Methods that build a new list, such as `filter` or `where`, return a plain collection of the values.

<a name="available-methods"></a>
## Available Methods

For the rest of this page, each method is shown with an example. Every one of them is available on any VenomORM collection.

<div class="collection-method-list" markdown="1">

[all](#method-all)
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

<a name="method-all"></a>
#### `all()`

`all` returns the underlying list, or the underlying `dict` for a keyed collection:

```python
Collection([1, 2, 3]).all()

# [1, 2, 3]

Collection({'a': 1, 'b': 2}).all()

# {'a': 1, 'b': 2}
```

<a name="method-avg"></a>
#### `avg()`

`avg` returns the average of the items, or of a key of each item. `average` is an alias. An empty collection gives `None`:

```python
Collection([{'foo': 10}, {'foo': 10}, {'foo': 20}, {'foo': 40}]).avg('foo')

# 20.0

Collection([1, 1, 2, 4]).avg()

# 2.0
```

<a name="method-chunk"></a>
#### `chunk()`

`chunk` breaks the collection into smaller collections of a given size:

```python
chunks = Collection([1, 2, 3, 4, 5, 6, 7]).chunk(4)

chunks.all()

# [Collection([1, 2, 3, 4]), Collection([5, 6, 7])]
```

It is useful in views, for example to lay products out in rows of three:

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

`collapse` collapses a collection of lists into a single, flat collection:

```python
Collection([[1, 2, 3], [4, 5, 6], [7, 8, 9]]).collapse()

# Collection([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

<a name="method-concat"></a>
#### `concat()`

`concat` appends the items of another list or collection to the end of a new collection. It is the same as [`merge`](#method-merge):

```python
Collection(['John Doe']).concat(['Jane Doe']).concat(['Johnny Doe'])

# Collection(['John Doe', 'Jane Doe', 'Johnny Doe'])
```

<a name="method-contains"></a>
#### `contains()`

`contains` tells you whether the collection holds an item. With a callable, it checks whether any item passes the test:

```python
Collection([1, 2, 3, 4, 5]).contains(lambda value: value > 5)

# False
```

With a value, it checks for that item:

```python
Collection(['Desk', 'Chair']).contains('Desk')

# True
```

With a key and a value, it checks whether any item has that value for the key:

```python
Collection([
    {'product': 'Desk', 'price': 200},
    {'product': 'Chair', 'price': 100},
]).contains('product', 'Bookcase')

# False
```

For a keyed collection, a single value is looked up among the keys.

<a name="method-count"></a>
#### `count()`

`count` returns the number of items. It is the same as `len(collection)`:

```python
Collection([1, 2, 3, 4]).count()

# 4
```

<a name="method-each"></a>
#### `each()`

`each` passes each item to a callable and returns the collection. To stop, return `False` from the callable:

```python
users.each(lambda user: print(user.name))

users.each(lambda user: False if user.banned else sendNewsletter(user))
```

<a name="method-every"></a>
#### `every()`

`every` tells you whether every item passes a test:

```python
Collection([1, 2, 3, 4]).every(lambda value: value > 2)

# False
```

An empty collection gives `True`.

<a name="method-filter"></a>
#### `filter()`

`filter` keeps the items that pass a test:

```python
Collection([1, 2, 3, 4]).filter(lambda value: value > 2)

# Collection([3, 4])
```

With no callable, it keeps the truthy items:

```python
Collection([1, 2, 3, None, False, '', 0, []]).filter()

# Collection([1, 2, 3])
```

For the opposite, see [`reject`](#method-reject).

<a name="method-first"></a>
#### `first()`

`first` returns the first item that passes a test, or the first item when you give no test:

```python
Collection([1, 2, 3, 4]).first(lambda value: value > 2)

# 3

Collection([1, 2, 3, 4]).first()

# 1
```

When nothing passes, it returns `None`, or the `default` you pass:

```python
users.first(lambda user: user.isAdmin(), default=guest)
```

<a name="method-flatmap"></a>
#### `flatMap()`

`flatMap` passes each item to a callable that returns a list, and flattens the lists into one collection:

```python
Collection([{'name': 'Sally'}, {'school': 'Arkansas'}, {'age': 28}]) \
    .flatMap(lambda values: [value.upper() if isinstance(value, str) else value for value in values.values()])

# Collection(['SALLY', 'ARKANSAS', 28])
```

<a name="method-flatten"></a>
#### `flatten()`

`flatten` flattens nested lists into a single level, however deep they go:

```python
Collection([['taylor', ['php', 'javascript']], 'laravel']).flatten()

# Collection(['taylor', 'php', 'javascript', 'laravel'])
```

<a name="method-get"></a>
#### `get()`

`get` returns the item at a key, or a default when it is not there. On a plain collection the key is a position:

```python
Collection({'name': 'taylor', 'framework': 'laravel'}).get('name')

# 'taylor'

Collection({'name': 'taylor'}).get('age', 34)

# 34

Collection(['a', 'b']).get(5, 'none')

# 'none'
```

<a name="method-groupby"></a>
#### `groupBy()`

`groupBy` groups the items by a key, and returns a keyed collection of collections:

```python
grouped = Collection([
    {'account_id': 'account-x10', 'product': 'Chair'},
    {'account_id': 'account-x10', 'product': 'Bookcase'},
    {'account_id': 'account-x11', 'product': 'Desk'},
]).groupBy('account_id')

grouped['account-x10'].pluck('product')

# Collection(['Chair', 'Bookcase'])
```

Pass a callable to group by a value you compute:

```python
grouped = users.groupBy(lambda user: user.email.split('@')[1])
```

<a name="method-implode"></a>
#### `implode()`

`implode` joins a key of each item into a string. The first argument is the key and the second the glue:

```python
Collection([
    {'account_id': 1, 'product': 'Desk'},
    {'account_id': 2, 'product': 'Chair'},
]).implode('product', ', ')

# 'Desk, Chair'
```

For a collection of plain strings or numbers, pass `None` as the key:

```python
Collection(['Desk', 'Chair']).implode(None, ', ')

# 'Desk, Chair'
```

<a name="method-isempty"></a>
#### `isEmpty()`

`isEmpty` returns `True` when the collection has no items:

```python
Collection([]).isEmpty()

# True
```

<a name="method-isnotempty"></a>
#### `isNotEmpty()`

`isNotEmpty` returns `True` when the collection has items:

```python
Collection([]).isNotEmpty()

# False
```

<a name="method-keyby"></a>
#### `keyBy()`

`keyBy` keys the collection by a key of each item. When several items share a key, the last one wins:

```python
keyed = Collection([
    {'product_id': 'prod-100', 'name': 'Desk'},
    {'product_id': 'prod-200', 'name': 'Chair'},
]).keyBy('product_id')

keyed.all()

# {'prod-100': {'product_id': 'prod-100', 'name': 'Desk'}, 'prod-200': {'product_id': 'prod-200', 'name': 'Chair'}}
```

You may pass a callable that returns the key:

```python
keyed = products.keyBy(lambda item: item['product_id'].upper())
```

<a name="method-keys"></a>
#### `keys()`

`keys` returns the keys of a keyed collection, or the positions of a plain one:

```python
Collection({'prod-100': 'Desk', 'prod-200': 'Chair'}).keys()

# Collection(['prod-100', 'prod-200'])
```

<a name="method-last"></a>
#### `last()`

`last` returns the last item that passes a test, or the last item when you give no test. Like `first`, it takes a `default`:

```python
Collection([1, 2, 3, 4]).last(lambda value: value < 3)

# 2

Collection([1, 2, 3, 4]).last()

# 4
```

<a name="method-make"></a>
#### `make()`

The class method `make` creates a new collection. See [Creating Collections](#creating-collections).

<a name="method-map"></a>
#### `map()`

`map` passes each item to a callable and collects what it returns into a new collection:

```python
Collection([1, 2, 3, 4, 5]).map(lambda item: item * 2)

# Collection([2, 4, 6, 8, 10])
```

<a name="method-mapwithkeys"></a>
#### `mapWithKeys()`

`mapWithKeys` passes each item to a callable that returns a `dict` with one key and value, and builds a keyed collection from them:

```python
Collection([
    {'name': 'John', 'department': 'Sales', 'email': 'john@example.com'},
    {'name': 'Jane', 'department': 'Marketing', 'email': 'jane@example.com'},
]).mapWithKeys(lambda item: {item['email']: item['name']}).all()

# {'john@example.com': 'John', 'jane@example.com': 'Jane'}
```

<a name="method-max"></a>
#### `max()`

`max` returns the largest value, of the items or of a key of each. `None` values are skipped:

```python
Collection([{'foo': 10}, {'foo': 20}]).max('foo')

# 20

Collection([1, 2, 3, 4, 5]).max()

# 5
```

<a name="method-merge"></a>
#### `merge()`

`merge` returns a new collection with the items of another list added to the end:

```python
Collection(['Desk', 'Chair']).merge(['Bookcase', 'Door'])

# Collection(['Desk', 'Chair', 'Bookcase', 'Door'])
```

<a name="method-min"></a>
#### `min()`

`min` returns the smallest value, of the items or of a key of each:

```python
Collection([{'foo': 10}, {'foo': 20}]).min('foo')

# 10

Collection([1, 2, 3, 4, 5]).min()

# 1
```

<a name="method-only"></a>
#### `only()`

`only` reduces each row or model to the keys you list, and returns a collection of dicts, as `select` does:

```python
users.only(['id', 'name'])

# Collection([{'id': 1, 'name': 'Ada'}, {'id': 2, 'name': 'Grace'}])
```

> [!NOTE]
> Laravel's Eloquent collection picks models by their primary key here. For that, use `users.whereIn('id', [1, 2])`. On a collection made from a dict, `only` keeps the items with one of the given keys, as in Laravel.

<a name="method-partition"></a>
#### `partition()`

`partition` splits the collection in two: the items that pass a test, and the ones that do not. Unpack them into two names:

```python
underThree, equalOrAboveThree = Collection([1, 2, 3, 4, 5, 6]).partition(lambda item: item < 3)

underThree           # Collection([1, 2])
equalOrAboveThree    # Collection([3, 4, 5, 6])
```

<a name="method-pluck"></a>
#### `pluck()`

`pluck` collects a key of each item:

```python
Collection([
    {'product_id': 'prod-100', 'name': 'Desk'},
    {'product_id': 'prod-200', 'name': 'Chair'},
]).pluck('name')

# Collection(['Desk', 'Chair'])
```

A second argument keys the result:

```python
products.pluck('name', 'product_id').all()

# {'prod-100': 'Desk', 'prod-200': 'Chair'}
```

<a name="method-prepend"></a>
#### `prepend()`

`prepend` adds an item to the start of the collection. It changes the collection and returns it:

```python
collection = Collection([1, 2, 3, 4, 5])

collection.prepend(0)

# Collection([0, 1, 2, 3, 4, 5])
```

<a name="method-push"></a>
#### `push()`

`push` adds an item to the end of the collection. It changes the collection and returns it:

```python
collection = Collection([1, 2, 3, 4])

collection.push(5)

# Collection([1, 2, 3, 4, 5])
```

<a name="method-random"></a>
#### `random()`

`random` returns a random item, or `None` for an empty collection:

```python
Collection([1, 2, 3, 4, 5]).random()

# 4 (retrieved randomly)
```

Pass a number to get a collection of that many different items, or of every item when there are fewer:

```python
Collection([1, 2, 3, 4, 5]).random(3)

# Collection([2, 4, 5]) (retrieved randomly)
```

<a name="method-reduce"></a>
#### `reduce()`

`reduce` reduces the collection to a single value, passing the result of each step into the next. The second argument is the starting value, `None` by default:

```python
Collection([1, 2, 3]).reduce(lambda carry, item: carry + item, 0)

# 6
```

<a name="method-reject"></a>
#### `reject()`

`reject` leaves out the items that pass a test:

```python
Collection([1, 2, 3, 4]).reject(lambda value: value > 2)

# Collection([1, 2])
```

<a name="method-reverse"></a>
#### `reverse()`

`reverse` returns a new collection with the items in reverse order:

```python
Collection(['a', 'b', 'c', 'd', 'e']).reverse()

# Collection(['e', 'd', 'c', 'b', 'a'])
```

> [!NOTE]
> Python's `list.reverse()` reverses in place and returns nothing. A collection's `reverse()` returns a new collection, as Laravel's does.

<a name="method-skip"></a>
#### `skip()`

`skip` returns a new collection without the first items:

```python
Collection([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]).skip(4)

# Collection([5, 6, 7, 8, 9, 10])
```

<a name="method-some"></a>
#### `some()`

`some` tells you whether at least one item passes a test:

```python
Collection([1, 2, 3]).some(lambda value: value > 2)

# True
```

<a name="method-sortby"></a>
#### `sortBy()`

`sortBy` sorts the collection by a key of each item, or by what a callable returns. Pass `descending=True` to reverse it:

```python
Collection([
    {'name': 'Desk', 'price': 200},
    {'name': 'Chair', 'price': 100},
    {'name': 'Bookcase', 'price': 150},
]).sortBy('price').pluck('name')

# Collection(['Chair', 'Bookcase', 'Desk'])

posts.sortBy(lambda post: len(post.comments), descending=True)
```

<a name="method-sortbydesc"></a>
#### `sortByDesc()`

`sortByDesc` sorts like `sortBy`, in the opposite order:

```python
products.sortByDesc('price').pluck('name')

# Collection(['Desk', 'Bookcase', 'Chair'])
```

<a name="method-sum"></a>
#### `sum()`

`sum` returns the sum of the items, of a key of each, or of what a callable returns. Missing values count as zero:

```python
Collection([1, 2, 3, 4, 5]).sum()

# 15

Collection([{'name': 'JavaScript', 'pages': 176}, {'name': 'Python', 'pages': 1096}]).sum('pages')

# 1272

orders.sum(lambda order: order.quantity * order.price)
```

<a name="method-take"></a>
#### `take()`

`take` returns a new collection with the given number of items. A negative number takes them from the end:

```python
Collection([0, 1, 2, 3, 4, 5]).take(3)

# Collection([0, 1, 2])

Collection([0, 1, 2, 3, 4, 5]).take(-2)

# Collection([4, 5])
```

<a name="method-toarray"></a>
#### `toArray()`

`toArray` is an alias of [`toDict`](#method-todict).

<a name="method-todict"></a>
#### `toDict()`

`toDict` turns the collection into plain Python data: a `list`, or a `dict` for a keyed collection. Every model in it is turned into a `dict` with its own `toDict`, and so are nested collections:

```python
User.with_('posts').get().toDict()

# [{'id': 1, 'name': 'Ada', 'posts': [{'id': 1, 'title': 'Hello'}]}, ...]
```

<a name="method-tojson"></a>
#### `toJson()`

`toJson` turns the collection into a JSON string. Keyword arguments go to `json.dumps`:

```python
User.all().toJson(indent=2)
```

<a name="method-unique"></a>
#### `unique()`

`unique` keeps the first of each distinct item:

```python
Collection([1, 1, 2, 2, 3, 4, 2]).unique()

# Collection([1, 2, 3, 4])
```

With a key, items count as duplicates when they share the key's value:

```python
Collection([
    {'name': 'iPhone 6', 'brand': 'Apple'},
    {'name': 'iPhone 5', 'brand': 'Apple'},
    {'name': 'Galaxy S6', 'brand': 'Samsung'},
]).unique('brand').pluck('name')

# Collection(['iPhone 6', 'Galaxy S6'])
```

<a name="method-values"></a>
#### `values()`

`values` returns a plain collection of the items, dropping the keys of a keyed collection:

```python
Collection({'a': 'Desk', 'b': 'Chair'}).values()

# Collection(['Desk', 'Chair'])
```

<a name="method-where"></a>
#### `where()`

`where` keeps the items whose key equals a value:

```python
Collection([
    {'product': 'Desk', 'price': 200},
    {'product': 'Chair', 'price': 100},
    {'product': 'Bookcase', 'price': 150},
    {'product': 'Door', 'price': 100},
]).where('price', 100).pluck('product')

# Collection(['Chair', 'Door'])
```

You may also pass a comparison operator: `=`, `!=`, `<>`, `>`, `>=`, `<` or `<=`. Items whose value is `None` never pass `>`, `>=`, `<` or `<=`:

```python
products.where('price', '>=', 150).pluck('product')

# Collection(['Desk', 'Bookcase'])
```

<a name="method-wherein"></a>
#### `whereIn()`

`whereIn` keeps the items whose key is one of the given values:

```python
products.whereIn('price', [150, 200]).pluck('product')

# Collection(['Desk', 'Bookcase'])
```

<a name="method-wherenotin"></a>
#### `whereNotIn()`

`whereNotIn` leaves out the items whose key is one of the given values:

```python
products.whereNotIn('price', [150, 200]).pluck('product')

# Collection(['Chair', 'Door'])
```

<a name="method-wherenotnull"></a>
#### `whereNotNull()`

`whereNotNull` keeps the items whose key is not `None`:

```python
Collection([{'name': 'Desk'}, {'name': None}, {'name': 'Bookcase'}]).whereNotNull('name')

# Collection([{'name': 'Desk'}, {'name': 'Bookcase'}])
```

<a name="method-wherenull"></a>
#### `whereNull()`

`whereNull` keeps the items whose key is `None`:

```python
Collection([{'name': 'Desk'}, {'name': None}, {'name': 'Bookcase'}]).whereNull('name')

# Collection([{'name': None}])
```

<a name="collections-of-models"></a>
## Collections of Models

A collection of models is an ordinary VenomORM collection, so every method above works on it, reading attributes through the models' casts and accessors:

```python
users = User.all()

admins = users.where('role', 'admin')

names = users.pluck('name')

byCountry = users.groupBy('country_id')
```

Since models compare by class and key, `in` and `contains` find a model in a collection:

```python
if user in team.members:
    ...
```

When you return a collection of models from a route or controller, Venom sends it as JSON, each model serialized with its [`hidden`, `visible` and `appends` settings](/docs/{{version}}/venomorm-serialization):

```python
Route.get('/users', lambda: User.all())
```

A collection read from a relationship also remembers where it came from, so calling it gives you the relationship: `post.comments()`. See [Relationships](/docs/{{version}}/venomorm-relationships#relationship-attributes-and-relationship-objects).

<a name="model-collection-methods"></a>
### Model Collection Methods

A collection of models also has the methods below, which work with the models' keys and relationships. Most of them return the collection itself, so they can be chained.

<div class="collection-method-list" markdown="1">

[appendAttributes](#method-appendattributes)
[diff](#method-diff)
[except_](#method-except)
[find](#method-find)
[fresh](#method-fresh)
[intersect](#method-intersect)
[load](#method-load)
[loadAggregate](#method-loadaggregate)
[loadCount](#method-loadcount)
[loadMissing](#method-loadmissing)
[loadMorph](#method-loadmorph)
[makeHidden](#method-makehidden)
[makeVisible](#method-makevisible)
[modelKeys](#method-modelkeys)
[toQuery](#method-toquery)

</div>

<a name="method-appendattributes"></a>
#### `appendAttributes(attributes)`

`appendAttributes` adds [appended values](/docs/{{version}}/venomorm-serialization#appending-values-to-json) to the serialized form of every model in the collection. It takes names, or a list of names:

```python
users.appendAttributes('isAdmin')

users.appendAttributes(['isAdmin', 'fullName'])
```

> [!NOTE]
> Laravel calls this method `append`. A collection is a Python `list`, and `list.append` adds an item, so VenomORM keeps that meaning and names this method `appendAttributes`.

<a name="method-diff"></a>
#### `diff(items)`

`diff` returns the models that are not in the given list. Models are compared by their primary keys:

```python
users = users.diff(User.whereIn('id', [1, 2, 3]).get())
```

On a collection of plain values, `diff` compares the values themselves.

<a name="method-except"></a>
#### `except_(keys)`

`except_` returns every model except those with the given primary keys. The trailing underscore is there because `except` is a Python keyword:

```python
users = users.except_([1, 2, 3])
```

<a name="method-find"></a>
#### `find(key)`

`find` returns the model whose primary key matches the given key. If `key` is a model, its key is used. If `key` is a list of keys, `find` returns a collection of the models whose keys are in the list:

```python
users = User.all()

user = users.find(1)

some = users.find([1, 2])
```

A key that is not in the collection gives `None`, or the default you pass as the second argument.

<a name="method-fresh"></a>
#### `fresh(*relations)`

`fresh` reads every model in the collection again from the database and returns them in a new collection, in the same order. Models that were deleted in the meantime are left out. The relationships you pass are eager loaded:

```python
users = users.fresh()

users = users.fresh('comments')
```

```python async
users = await users.fresh()

users = await users.fresh('comments')
```

<a name="method-intersect"></a>
#### `intersect(items)`

`intersect` returns the models that are also in the given list, compared by primary key:

```python
users = users.intersect(User.whereIn('id', [1, 2, 3]).get())
```

<a name="method-load"></a>
#### `load(*relations)`

`load` eager loads the given relationships for every model in the collection, with one query per relationship, as [`with_`](/docs/{{version}}/venomorm-relationships#eager-loading) does for a query:

```python
users.load('comments', 'posts')

users.load('comments.author')

users.load({'comments': lambda query: query.orderBy('created_at', 'desc')})
```

<a name="method-loadaggregate"></a>
#### `loadAggregate(relations, column, function)`

`loadAggregate` runs an aggregate over a relationship for every model in the collection, in one query, and sets the result as an attribute on each model. The shortcuts `loadSum`, `loadAvg`, `loadMin` and `loadMax` take the relationship and the column, and `loadExists` takes relationship names:

```python
posts.loadSum('comments', 'votes')

posts[0].comments_sum_votes

posts.loadMax('comments', 'created_at').loadExists('comments')
```

```python async
await posts.loadSum('comments', 'votes')

posts[0].comments_sum_votes

await posts.loadMax('comments', 'created_at')
await posts.loadExists('comments')
```

The attribute names follow the same rules as the query's [`withSum` and friends](/docs/{{version}}/venomorm-relationships#other-aggregate-functions), including `'comments as total_votes'` aliases and `dict` constraints. A single model has the same methods.

<a name="method-loadcount"></a>
#### `loadCount(*relations)`

`loadCount` counts a relationship for every model in the collection, in one query:

```python
posts = posts.loadCount('comments')

posts[0].comments_count

posts.loadCount({'comments': lambda query: query.where('approved', True)})
```

<a name="method-loadmissing"></a>
#### `loadMissing(*relations)`

`loadMissing` eager loads the given relationships only if some model in the collection has not loaded them yet. When every model already has them, no query runs:

```python
users.loadMissing('comments', 'posts')

users.loadMissing('comments.author')
```

<a name="method-loadmorph"></a>
#### `loadMorph(relation, relations)`

`loadMorph` eager loads relationships on the models of a `morphTo` relationship, choosing them per related model. Key the `dict` by the related model class, or by its class name:

```python
activities = ActivityFeed.with_('parentable').get()

activities.loadMorph('parentable', {
    Event: ['calendar'],
    Photo: ['tags'],
    Post: ['author'],
})
```

```python async
activities = await ActivityFeed.with_('parentable').get()

await activities.loadMorph('parentable', {
    Event: ['calendar'],
    Photo: ['tags'],
    Post: ['author'],
})
```

<a name="method-makehidden"></a>
#### `makeHidden(*attributes)`

`makeHidden` [hides](/docs/{{version}}/venomorm-serialization#hiding-attributes-from-json) the given attributes on every model in the collection:

```python
users = users.makeHidden('address', 'phone_number')
```

<a name="method-makevisible"></a>
#### `makeVisible(*attributes)`

`makeVisible` makes attributes that are usually hidden visible on every model in the collection:

```python
users = users.makeVisible('address', 'phone_number')
```

<a name="method-modelkeys"></a>
#### `modelKeys()`

`modelKeys` returns a list of the primary keys of the models in the collection:

```python
users.modelKeys()

# [1, 2, 3, 4, 5]
```

<a name="method-toquery"></a>
#### `toQuery()`

`toQuery` returns a query builder constrained to the models in the collection, by their primary keys:

```python
from app.Models import User

users = User.where('status', 'VIP').get()

users.toQuery().update({
    'status': 'Administrator',
})
```

<a name="lazy-collections"></a>
## Lazy Collections

A `LazyCollection` works on items one at a time, as they are needed, through Python generators. A regular collection holds all of its items in memory; a lazy collection holds only the item it is working on. That lets you go through a very large data set, such as a log file or every row of a big table, with little memory.

For example, imagine reading a multi-gigabyte log file and keeping only the error lines. Nothing is read until the loop asks for an item, and only one line is in memory at a time:

```python
from venomorm import LazyCollection


def lines():
    with open('log.txt') as handle:
        for line in handle:
            yield line


for line in LazyCollection(lines).filter(lambda line: 'ERROR' in line).take(100):
    print(line)
```

Each method in the chain is lazy too. `filter` and `take` above do not run until the `for` loop pulls from them, and once 100 lines have been found, no more of the file is read.

<a name="creating-lazy-collections"></a>
### Creating Lazy Collections

To create a lazy collection, pass a generator function, or any function that returns an iterable, to `LazyCollection`. Each time the collection is iterated, the function is called again, so the collection can be iterated as often as you like:

```python
from venomorm import LazyCollection


def numbers():
    for number in range(1, 1_000_001):
        yield number


collection = LazyCollection(numbers)
```

You may also pass a list, a `dict` (whose values become the items), or another lazy collection. `LazyCollection.make` does the same as the constructor:

```python
LazyCollection([1, 2, 3])

LazyCollection.make({'a': 1, 'b': 2}).all()   # [1, 2]
```

> [!WARNING]
> A generator object, as opposed to a generator function, can only be walked once. `LazyCollection(numbers())` works for a single pass; a second pass sees nothing. Pass the function, `LazyCollection(numbers)`, when you need to iterate more than once.

`times` and `range` create a lazy collection of numbers. `range` includes both ends, as Laravel's does, and counts down when the end is below the start:

```python
LazyCollection.times(3).all()                            # [1, 2, 3]

LazyCollection.times(3, lambda number: number * 10).all()  # [10, 20, 30]

LazyCollection.range(1, 5).all()                          # [1, 2, 3, 4, 5]
```

<a name="streaming-query-results"></a>
### Streaming Query Results

The query builder's `lazy`, `lazyById`, `lazyByIdDesc` and `cursor` methods return lazy collections, so you can walk a large table with the collection methods while only a chunk of rows is in memory. On a model query, `lazy`, `lazyById` and `lazyByIdDesc` give you models:

```python
from app.Models import User

users = User.lazyById(500).filter(lambda user: user.active)

for user in users:
    print(user.id)
```

`lazy` needs an `orderBy` on the query, while `lazyById` orders by the primary key itself. See [streaming results lazily](/docs/{{version}}/queries#streaming-results-lazily) for how each method reads the table.

<a name="lazy-collection-methods"></a>
### Lazy Collection Methods

Lazy collections have most of the methods of a [regular collection](#available-methods). The methods that return a new collection return a lazy one, and do not run until it is iterated:

`chunk`, `chunkWhile`, `filter`, `flatMap`, `keys`, `map`, `pluck`, `reject`, `skip`, `skipUntil`, `skipWhile`, `take`, `takeUntil`, `takeWhile`, `tapEach`, `unique`, `values`, `where`, `whereIn`, `whereNotIn`, `whereNotNull`, `whereNull` and `zip`.

The methods that return a value read the items right away, and stop as soon as they have their answer where they can:

`all`, `avg` (and `average`), `collect`, `contains`, `count`, `each`, `every`, `first`, `implode`, `isEmpty`, `isNotEmpty`, `last`, `max`, `min`, `reduce`, `some`, `sum`, `toArray`, `toDict`, `toJson` and `toList`.

`all` and `toList` return a Python `list` of the items, and `collect` returns them as a regular collection:

```python
LazyCollection.range(1, 3).collect()   # Collection([1, 2, 3])
```

Callbacks may take the item alone, or the item and its position, as Laravel's callbacks take the value and the key:

```python
LazyCollection(['a', 'b']).map(lambda value, key: f'{key}:{value}').all()   # ['0:a', '1:b']
```

A few methods behave differently from their regular collection forms:

- `takeWhile`, `takeUntil`, `skipWhile` and `skipUntil` take a callback or a value to compare each item with: `takeUntil(4)` stops at the first item equal to `4`.
- `take` with a negative number keeps the last items, which means reading the whole source.
- `tapEach` calls its callback on each item as it passes through, without reading anything early. `each` runs right away, and stops early when its callback returns `False`.
- `chunkWhile` starts a new chunk whenever its callback, called with the item, its position and the current chunk, returns `False`.
- `pluck` with a second argument returns a keyed regular collection, since a lazy collection has no keys of its own.
- `implode(', ')` joins the items themselves, and `implode('name', ', ')` joins one key of each item.

```python
letters = LazyCollection(list('AABBCCCD'))

letters.chunkWhile(lambda value, key, chunk: value == chunk.last()).map(lambda chunk: chunk.all()).all()

# [['A', 'A'], ['B', 'B'], ['C', 'C', 'C'], ['D']]
```

<a name="remembering-items"></a>
### Remembering Items

Each time you iterate a lazy collection, its source runs again: for a query, that means another query. The `remember` method returns a lazy collection that keeps the items it has already read, so a second pass replays them from memory and only reads from the source what has not been read yet:

```python
users = User.lazyById().remember()

# The first 5 users are read from the database
users.take(5).all()

# The first 5 come from memory, the rest from the database
users.take(20).all()
```

To read every item right away and keep them, use `eager`. It returns a lazy collection backed by the items in memory:

```python
users = User.lazyById().eager()
```
