# Database: Pagination

- [Introduction](#introduction)
- [Basic Usage](#basic-usage)
    - [Paginating Query Builder Results](#paginating-query-builder-results)
    - [Paginating VenomORM Results](#paginating-venomorm-results)
    - [Cursor Pagination](#cursor-pagination)
    - [Manually Creating a Paginator](#manually-creating-a-paginator)
    - [Customizing Pagination URLs](#customizing-pagination-urls)
- [Displaying Pagination Results](#displaying-pagination-results)
    - [Building Page Links in Fang](#building-page-links-in-blade)
    - [Adjusting the Pagination Link Window](#adjusting-the-pagination-link-window)
    - [Converting Results to JSON](#converting-results-to-json)
- [Paginator Instance Methods](#paginator-instance-methods)
- [Simple Paginator Instance Methods](#simple-paginator-instance-methods)
- [Cursor Paginator Instance Methods](#cursor-paginator-instance-methods)

<a name="introduction"></a>
## Introduction

Pagination in other frameworks can be painful. Venom's is not: it is built into the [query builder](/docs/{{version}}/queries) and [VenomORM](/docs/{{version}}/venomorm), and it works with no configuration. The paginator reads the current page from the `page` query string value of the request, builds the URLs of the other pages from the request's path, and serializes to exactly the JSON shape Laravel's paginator does, so a frontend written against a Laravel API reads a Venom one unchanged.

<a name="basic-usage"></a>
## Basic Usage

<a name="paginating-query-builder-results"></a>
### Paginating Query Builder Results

There are several ways to paginate. The simplest is the `paginate` method on the query builder or on a model query. `paginate` sets the query's limit and offset from the page the user is viewing. The page comes from the `page` query string value of the current HTTP request, which Venom reads for you, and it is written into every link the paginator generates.

In this example, the only argument passed to `paginate` is the number of items you want per page:

```python
from venom import Controller, DB, view


class UserController(Controller):
    def index(this):
        """Show all application users."""
        return view('user.index', {
            'users': DB.table('users').paginate(15),
        })
```

```python async
from venom import Controller, DB, view


class UserController(Controller):
    async def index(this):
        """Show all application users."""
        return view('user.index', {
            'users': await DB.table('users').paginateAsync(15),
        })
```

`paginate` runs two queries: one counting every matching row, and one fetching the rows of the current page. When the count is zero, the second query is skipped.

#### Simple Pagination

`paginate` counts every matching row so it knows how many pages there are. If you only need "Previous" and "Next" links, you can skip that count with `simplePaginate`, which runs a single query:

```python
users = DB.table('users').simplePaginate(15)
```

```python async
users = await DB.table('users').simplePaginateAsync(15)
```

`simplePaginate` fetches one row more than the page size. If that extra row exists, there is a next page; the extra row is not part of the results.

#### Choosing the Page Yourself

Outside a request, in a command or a test, there is no query string to read. Pass the page as the `page` argument:

```python
users = DB.table('users').orderBy('id').paginate(15, page=2)
```

When neither a request nor the argument gives a page, or the page is not a positive number, the paginator shows page 1.

#### Multiple Paginators per Page

Sometimes you render two separate paginators on a single screen. If both used the `page` query string value, they would interfere with each other. Give each one its own query string name with the `pageName` argument:

```python
users = User.where('votes', '>', 100).paginate(15, pageName='users')

posts = Post.latest().paginate(10, pageName='posts')
```

The first paginator then reads and writes `?users=2`, and the second `?posts=3`.

#### Selecting Columns

`paginate` and `simplePaginate` take the columns to select as their second argument, `columns`. As in Laravel, it applies only when the query does not select anything yet, so a `select` or a `withCount` before `paginate` is kept:

```python
users = DB.table('users').paginate(15, ['id', 'name', 'email'])
```

<a name="paginating-venomorm-results"></a>
### Paginating VenomORM Results

You may also paginate [VenomORM](/docs/{{version}}/venomorm) queries. In this example, you paginate the `User` model, 15 records per page. The syntax is nearly identical to paginating the query builder:

```python
from app.Models import User

users = User.paginate(15)
```

```python async
from app.Models import User

users = await User.paginateAsync(15)
```

You can chain other constraints, such as `where` clauses, eager loads and counts, before you call `paginate`:

```python
users = User.where('votes', '>', 100) \
    .with_('posts') \
    .withCount('posts') \
    .orderBy('name') \
    .paginate(15)
```

```python async
users = await User.where('votes', '>', 100) \
    .with_('posts') \
    .withCount('posts') \
    .orderBy('name') \
    .paginateAsync(15)
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

The items of a model paginator are model instances, and soft deleted rows stay hidden as in any other model query.

When you call `paginate` on a model query with no page size, the model's `perPage` is used. It is 15 unless you change it:

```python
from venomorm import Model


class Flight(Model):
    perPage = 25

flights = Flight.paginate()   # 25 per page
```

`simplePaginate` works on model queries too:

```python
users = User.where('votes', '>', 100).simplePaginate(15)
```

<a name="cursor-pagination"></a>
### Cursor Pagination

`paginate` and `simplePaginate` skip rows with an `offset`. Cursor pagination instead remembers where the last page ended and asks for "the rows after this one" with `where` clauses on the ordered columns. Deep pages stay as fast as the first, because the database never reads and throws away the rows before them, and rows inserted or deleted while someone pages through a list never shift a page. That makes it well suited to large tables and "load more" or infinite scrolling interfaces.

`cursorPaginate` works on the query builder and on model queries. It returns a `CursorPaginator`:

```python
users = DB.table('users').orderBy('id').cursorPaginate(15)
```

```python async
users = await DB.table('users').orderBy('id').cursorPaginateAsync(15)
```

The query must be ordered, because the cursor is made of the values of the ordered columns. On the query builder, `cursorPaginate` raises a `QueryException` when there is no `orderBy`. A model query with no ordering is ordered by its primary key for you, and uses the model's `perPage` when you give no page size:

```python
from app.Models import User

users = User.where('active', True).cursorPaginate(15)   # ordered by users.id
```

You may order by several columns, in either direction. The cursor then holds a value for each:

```python
posts = Post.orderBy('published_at', 'desc').orderBy('id', 'desc').cursorPaginate(20)
```

Ordering by an alias from the select clause, such as `total` in `sum(amount) as total`, works too: the condition is written on the expression behind the alias.

> [!WARNING]
> The ordered columns, taken together, should be unique and never `NULL`, or rows that share a value can be skipped or repeated between pages. Add the primary key as the last ordering, as above, when the first column is not unique.

The cursor itself travels in the query string, as in `?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0`. Inside a Venom application it is read from the request for you, and the paginator writes it into its next and previous links. The string is encoded exactly as Laravel encodes it, so a cursor from a Laravel API works with a Venom one and the other way around. A cursor that cannot be decoded is treated as no cursor, so a tampered link shows the first page instead of failing.

Like `paginate`, `cursorPaginate` takes the columns to select as its second argument and the query string name as its third, `cursorName`:

```python
users = DB.table('users').orderBy('id').cursorPaginate(15, ['id', 'name'], cursorName='users_cursor')
```

Outside a request, pass the cursor yourself, either as a `Cursor` or as its encoded string:

```python
firstPage = DB.table('users').orderBy('id').cursorPaginate(15)

secondPage = DB.table('users').orderBy('id').cursorPaginate(15, cursor=firstPage.nextCursor())

thirdPage = DB.table('users').orderBy('id').cursorPaginate(15, cursor=secondPage.nextCursor().encode())
```

```python async
firstPage = await DB.table('users').orderBy('id').cursorPaginateAsync(15)

secondPage = await DB.table('users').orderBy('id').cursorPaginateAsync(15, cursor=firstPage.nextCursor())

thirdPage = await DB.table('users').orderBy('id').cursorPaginateAsync(15, cursor=secondPage.nextCursor().encode())
```

#### Cursor vs. Offset Pagination

To see the difference, compare the SQL of the second page of a users list ordered by `id`, 15 per page:

```sql
-- Offset pagination
select * from users order by id asc limit 15 offset 15;

-- Cursor pagination
select * from users where (id > 15) order by id asc limit 16;
```

The limit is one more than the page size: the extra row tells the paginator whether there is a next page, and it is not part of the results.

Cursor pagination has limits too. It cannot jump to page 7 or show how many pages there are, only "next" and "previous". The cursor values must be plain values (strings, numbers, booleans, dates, decimals or enums); anything else raises a `ValueError` when the cursor is built.

#### Converting Cursor Paginators to JSON

A cursor paginator becomes JSON as the other paginators do. Return it from a route and Venom sends it; `toDict()` gives you the same structure in Python. The keys are Laravel's:

```json
{
    "data": [
        {"id": 1},
        {"id": 2}
    ],
    "path": "http://localhost/users",
    "per_page": 15,
    "next_cursor": "eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0",
    "next_page_url": "http://localhost/users?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0",
    "prev_cursor": null,
    "prev_page_url": null
}
```

<a name="manually-creating-a-paginator"></a>
### Manually Creating a Paginator

Sometimes you want to paginate items you already have in memory. Create a `LengthAwarePaginator` or a `Paginator` yourself:

```python
from venomorm import Collection, LengthAwarePaginator, Paginator
```

A `LengthAwarePaginator` takes the items of the current page, the total number of items, the page size, the current page, the query string name and the path:

```python
items = Collection(allItems[(page - 1) * 10:page * 10])

paginator = LengthAwarePaginator(items, len(allItems), 10, page, 'page', '/reports')
```

A `Paginator` corresponds to `simplePaginate`. It does not know the total. Instead, hand it the items of the page and one more item when a next page exists; it keeps only `perPage` of them and remembers that there is more:

```python
items = Collection(allItems[(page - 1) * 10:page * 10 + 1])

paginator = Paginator(items, 10, page, 'page', '/reports')
```

A `CursorPaginator` takes the items, the page size, the current `Cursor` (or `None` on the first page), the query string name, the names of the ordered columns its cursors are built from, and the path. As with `Paginator`, pass one item more than the page size when a next page exists:

```python
from venomorm import Cursor, CursorPaginator

paginator = CursorPaginator(items, 10, Cursor({'id': 30}), 'cursor', ['id'], '/reports')
```

A `Cursor` holds the values of one row's ordered columns and whether it points at the rows after it or before it. `Cursor.fromEncoded(string)` decodes one from the query string, returning `None` for anything that is not a valid cursor, and `encode()` turns it back into a string:

```python
cursor = Cursor({'id': 15}, pointsToNextItems=True)

cursor.encode()                 # 'eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0'
cursor.parameter('id')          # 15
cursor.parameterNames()         # ['id']
cursor.pointsToNextItems()      # True
cursor.pointsToPreviousItems()  # False
```

> [!NOTE]
> When you build a paginator yourself, slice the items yourself, as above. The paginator does not slice the list you pass in. When you leave out the path, the paginator uses the current request's path, or `/` outside a request.

<a name="customizing-pagination-urls"></a>
### Customizing Pagination URLs

By default, the links the paginator generates point at the current request's URL. The `withPath` method changes the path used for every link:

```python
users = User.paginate(15)

users.withPath('/admin/users')
```

#### Appending Query String Values

`appends` adds values to the query string of every page link. To append `sort=votes` to each link:

```python
users = User.paginate(15).appends('sort', 'votes')
```

Pass a `dict` to append several values at once:

```python
users = User.paginate(15).appends({'sort': 'votes', 'direction': 'desc'})
```

To keep every query string value of the current request on the page links, call `withQueryString`. The page value itself is left out, so it never appears twice:

```python
users = User.paginate(15).withQueryString()
```

A request for `/users?sort=age&page=2` then links to `/users?sort=age&page=1`, `/users?sort=age&page=3` and so on.

<a name="displaying-pagination-results"></a>
## Displaying Pagination Results

A paginator is iterable and has a length, so you can loop over its items like a list. Each item is a row (a `dict`) for a query builder paginator, and a model for a VenomORM paginator:

```fang
<div class="container">
    @foreach ($users as $user)
        {{ $user->name }}
    @endforeach
</div>
```

`items` and `getCollection()` hand you the page's items as a collection, and `through` transforms each item in place:

```python
users = User.paginate(15).through(lambda user: {'id': user.id, 'name': user.name})
```

<a name="building-page-links-in-blade"></a>
### Building Page Links in Fang

A length-aware paginator's `links` method returns Laravel's list of links: a "Previous" link, a window of page numbers with `...` gaps, and a "Next" link. Each link is a `dict` with a `url` (or `None` when it leads nowhere), a `label` and whether it is `active`. Render them with Fang:

```fang
@if ($users->hasPages())
    <nav class="pagination">
        @foreach ($users->links() as $link)
            @if ($link['url'])
                <a href="{{ $link['url'] }}" class="{{ $link['active'] ? 'active' : '' }}">{!! $link['label'] !!}</a>
            @else
                <span>{!! $link['label'] !!}</span>
            @endif
        @endforeach
    </nav>
@endif
```

The labels of the first and last links are `&laquo; Previous` and `Next &raquo;`, HTML entities, so print them with `{!! !!}`.

> [!NOTE]
> Laravel's `$users->links()` renders a ready-made Tailwind or Bootstrap view. Venom has no pagination views: `links()` returns the same data Laravel puts in its JSON, and you render it as you like.

A simple paginator has no `links` method. Build its two links from `previousPageUrl` and `nextPageUrl`:

```fang
<nav class="pagination">
    @if ($posts->previousPageUrl())
        <a href="{{ $posts->previousPageUrl() }}">Previous</a>
    @endif

    @if ($posts->hasMorePages())
        <a href="{{ $posts->nextPageUrl() }}">Next</a>
    @endif
</nav>
```

<a name="adjusting-the-pagination-link-window"></a>
### Adjusting the Pagination Link Window

`links` shows three pages on each side of the current one by default, along with the first and last pages. Pass another number to widen or narrow the window:

```fang
@foreach ($users->links(1) as $link)
    ...
@endforeach
```

On page 5 of 20, `links(1)` gives you Previous, 1, ..., 4, 5, 6, ..., 20 and Next.

<a name="converting-results-to-json"></a>
### Converting Results to JSON

Paginators know how to become JSON, which makes them ideal for an API. Return one from a route or controller and Venom sends it as JSON:

```python
from venom import Route
from app.Models import User

Route.get('/users', lambda: User.paginate())
```

The JSON has the same keys as Laravel's, with the records under `data`:

```json
{
   "current_page": 1,
   "data": [
        {
            "id": 1
        },
        {
            "id": 2
        }
   ],
   "first_page_url": "http://localhost/users?page=1",
   "from": 1,
   "last_page": 4,
   "last_page_url": "http://localhost/users?page=4",
   "links": [
       {"url": null, "label": "&laquo; Previous", "active": false},
       {"url": "http://localhost/users?page=1", "label": "1", "active": true},
       {"url": "http://localhost/users?page=2", "label": "2", "active": false},
       {"url": "http://localhost/users?page=3", "label": "3", "active": false},
       {"url": "http://localhost/users?page=4", "label": "4", "active": false},
       {"url": "http://localhost/users?page=2", "label": "Next &raquo;", "active": false}
   ],
   "next_page_url": "http://localhost/users?page=2",
   "path": "http://localhost/users",
   "per_page": 15,
   "prev_page_url": null,
   "to": 15,
   "total": 50
}
```

A simple paginator's JSON has `current_page`, `data`, `first_page_url`, `from`, `next_page_url`, `path`, `per_page`, `prev_page_url` and `to`, without the totals and the links.

In Python, `toDict()` (or its alias `toArray()`) gives you the same structure as a `dict`. Each model in `data` is serialized with its [`hidden`, `visible` and `appends` settings](/docs/{{version}}/venomorm-serialization).

To wrap each item in an API resource and move the pagination details into `links` and `meta`, pass the paginator to a [resource collection](/docs/{{version}}/venomorm-resources#pagination):

```python
return UserResource.collection(User.paginate(15))
```

<a name="paginator-instance-methods"></a>
## Paginator Instance Methods

A `LengthAwarePaginator`, which `paginate` returns, gives you these methods:

| Method | Description |
| --- | --- |
| `paginator.count()` | The number of items on the current page. `len(paginator)` is the same. |
| `paginator.currentPage()` | The current page number. |
| `paginator.firstItem()` | The position of the first item on the page, or `None` when the page is empty. |
| `paginator.getCollection()` | The items on the current page, as a collection. |
| `paginator.getUrlRange(start, end)` | A `dict` of page numbers to URLs, for a range of pages. |
| `paginator.hasPages()` | Whether there are enough items to split into several pages. |
| `paginator.hasMorePages()` | Whether there are more items after the current page. |
| `paginator.isEmpty()` | Whether the current page has no items. |
| `paginator.isNotEmpty()` | Whether the current page has items. |
| `paginator.lastItem()` | The position of the last item on the page, or `None` when the page is empty. |
| `paginator.lastPage()` | The number of the last page. |
| `paginator.lastPageUrl()` | The URL of the last page. |
| `paginator.links(onEachSide=3)` | The list of page links, as described above. |
| `paginator.nextPageUrl()` | The URL of the next page, or `None` on the last page. |
| `paginator.onFirstPage()` | Whether the paginator is on the first page. |
| `paginator.perPage` | The number of items shown per page. |
| `paginator.previousPageUrl()` | The URL of the previous page, or `None` on the first page. |
| `paginator.total()` | The total number of matching items. |
| `paginator.url(page)` | The URL of a given page. |
| `paginator.pageName` | The query string name that holds the page. |
| `paginator.path` | The path the page links are built on. |
| `paginator.appends(key, value)` | Adds a value to the query string of every link. |
| `paginator.withPath(path)` | Changes the path of every link. |
| `paginator.withQueryString()` | Keeps the current request's query string on every link. |
| `paginator.through(callback)` | Transforms each item on the page. |
| `paginator.toDict()` | The JSON structure, as a `dict`. |

> [!NOTE]
> `perPage`, `pageName` and `path` are attributes, not methods: write `paginator.perPage`, not `paginator.perPage()`.

<a name="simple-paginator-instance-methods"></a>
## Simple Paginator Instance Methods

A `Paginator`, which `simplePaginate` returns, gives you the same methods except `total`, `lastPage`, `lastPageUrl`, `getUrlRange` and `links`, because it never counts the rows:

| Method | Description |
| --- | --- |
| `paginator.count()` | The number of items on the current page. |
| `paginator.currentPage()` | The current page number. |
| `paginator.firstItem()` | The position of the first item on the page. |
| `paginator.getCollection()` | The items on the current page. |
| `paginator.hasPages()` | Whether there is more than one page. |
| `paginator.hasMorePages()` | Whether there are more items after the current page. |
| `paginator.isEmpty()` / `isNotEmpty()` | Whether the current page has items. |
| `paginator.lastItem()` | The position of the last item on the page. |
| `paginator.nextPageUrl()` | The URL of the next page. |
| `paginator.onFirstPage()` | Whether the paginator is on the first page. |
| `paginator.previousPageUrl()` | The URL of the previous page. |
| `paginator.url(page)` | The URL of a given page. |
| `paginator.appends(...)`, `withPath(...)`, `withQueryString()`, `through(...)` | As above. |
| `paginator.toDict()` | The JSON structure, as a `dict`. |

<a name="cursor-paginator-instance-methods"></a>
## Cursor Paginator Instance Methods

A `CursorPaginator`, which `cursorPaginate` returns, gives you these methods:

| Method | Description |
| --- | --- |
| `paginator.count()` | The number of items on the current page. `len(paginator)` is the same. |
| `paginator.cursor()` | The cursor of the current page, or `None` on the first page. |
| `paginator.getCursorName()` | The query string name that holds the cursor. |
| `paginator.getCollection()` | The items on the current page, as a collection. |
| `paginator.hasPages()` | Whether there are enough items to split into several pages. |
| `paginator.hasMorePages()` | Whether the data store has more items. |
| `paginator.isEmpty()` | Whether the current page has no items. |
| `paginator.isNotEmpty()` | Whether the current page has items. |
| `paginator.nextCursor()` | The `Cursor` of the next page, or `None` on the last page. |
| `paginator.nextPageUrl()` | The URL of the next page, or `None` on the last page. |
| `paginator.onFirstPage()` | Whether the paginator is on the first page. |
| `paginator.onLastPage()` | Whether the paginator is on the last page. |
| `paginator.perPage` | The number of items shown per page. |
| `paginator.previousCursor()` | The `Cursor` of the previous page, or `None` on the first page. |
| `paginator.previousPageUrl()` | The URL of the previous page, or `None` on the first page. |
| `paginator.url(cursor)` | The URL of a given cursor. |
| `paginator.appends(key, value)` | Adds a value to the query string of every link. The cursor name itself is never added. |
| `paginator.withPath(path)` | Changes the path of every link. `setPath` is an alias. |
| `paginator.withQueryString()` | Keeps the current request's query string on every link. |
| `paginator.withFragment(fragment)` | Adds a `#fragment` to every link. |
| `paginator.through(callback)` | Transforms each item on the page. |
| `paginator.toDict()` | The JSON structure, as a `dict`. `toArray()` is an alias, and `toJson()` returns it as a JSON string. |

#### Using Paginators Outside Venom

Inside a Venom application, VenomORM's service provider tells the paginators how to read the current request. If you use VenomORM on its own, give it the page, path and query string yourself with the three resolvers:

```python
from venomorm import Paginator

Paginator.currentPageResolver(lambda pageName: request.args.get(pageName))
Paginator.currentPathResolver(lambda: request.path)
Paginator.queryStringResolver(lambda: dict(request.args))
```

Pass `None` to any of them to go back to the defaults: page 1, path `/` and no query string.

`cursorPaginate` asks the page resolver for the cursor, by its query string name, so the resolver above serves `?cursor=` too. To read the cursor some other way, give the cursor paginator its own resolver. It receives the cursor name and returns the encoded string, a `Cursor`, or `None`:

```python
from venomorm import CursorPaginator

CursorPaginator.currentCursorResolver(lambda cursorName: request.headers.get('X-Cursor'))
```
