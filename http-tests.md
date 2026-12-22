# HTTP Tests

- [Introduction](#introduction)
- [Making Requests](#making-requests)
    - [Request Methods](#request-methods)
    - [Sending Form Data](#sending-form-data)
    - [Customizing Request Headers](#customizing-request-headers)
    - [Cookies](#cookies)
    - [Session / Authentication](#session-and-authentication)
    - [The Previous URL](#the-previous-url)
    - [Skipping Middleware](#skipping-middleware)
    - [Debugging Responses](#debugging-responses)
    - [Exception Handling](#exception-handling)
- [Testing JSON APIs](#testing-json-apis)
    - [Asserting Against JSON](#asserting-against-json)
    - [Asserting Exact JSON Matches](#verifying-exact-match)
    - [Asserting JSON Fragments and Counts](#asserting-json-fragments-and-counts)
    - [Asserting Against JSON Structure](#assert-json-structure)
    - [Reading JSON Values](#reading-json-values)
    - [Testing Validation Errors](#testing-validation-errors)
- [Testing File Uploads](#testing-file-uploads)
- [Testing Views](#testing-views)
- [Available Assertions](#available-assertions)
    - [Response Assertions](#response-assertions)
    - [Validation Assertions](#validation-assertions)
    - [Session Assertions](#session-assertions)
    - [Authentication Assertions](#authentication-assertions)

<a name="introduction"></a>
## Introduction

Venom provides a fluent API for making HTTP requests to your application and examining the
responses. For example, take a look at the feature test defined below:

```python
from venom.testing import TestCase


class ExampleTest(TestCase):
    def test_the_application_returns_a_successful_response(this):
        response = this.get('/')

        response.assertStatus(200)
```

The `get` method makes a `GET` request into the application, while the `assertStatus` method
asserts that the returned response has the given HTTP status code. In addition to this simple
assertion, Venom contains a variety of assertions for inspecting the response headers, content,
JSON structure, validation errors and session.

The requests never leave your machine. They are handed straight to your application's ASGI app
through Starlette's test client, run the full middleware stack (sessions, authentication, the
`web` and `api` groups), and come back as a `TestResponse`.

<a name="making-requests"></a>
## Making Requests

To make a request to your application, you may invoke the `get`, `post`, `put`, `patch`, or
`delete` methods within your test. These methods do not actually issue a "real" HTTP request to
your application. Instead, the entire network request is simulated internally.

Instead of returning a raw response, test request methods return an instance of
`venom.testing.TestResponse`, which provides a [variety of helpful assertions](#available-assertions)
that allow you to inspect your application's responses:

```python
from venom.testing import TestCase


class ExampleTest(TestCase):
    def test_a_basic_request(this):
        response = this.get('/')

        response.assertStatus(200)
```

Every assertion returns the response again, so you may chain as many as you like:

```python
def test_the_hello_page(this):
    this.get('/hello') \
        .assertOk() \
        .assertSee('Hello from Venom!') \
        .assertDontSee('Goodbye')
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

A test may make several requests. They share the test client, so cookies (and with them the
session) carry from one request to the next, as they would in a browser.

> [!NOTE]
> For convenience, the CSRF middleware is automatically skipped when running tests, because
> `APP_ENV` is `testing`. You may `post`, `put`, `patch` and `delete` to routes in `routes/web.py`
> without sending a token.

<a name="request-methods"></a>
### Request Methods

These are all of the request methods available on `TestCase`:

| Method | Sends |
| --- | --- |
| `this.get(uri, headers=None)` | A `GET` request. |
| `this.post(uri, data=None, headers=None, files=None)` | A `POST` request with form data and, optionally, files. |
| `this.put(uri, data=None, headers=None)` | A `PUT` request with form data. |
| `this.patch(uri, data=None, headers=None)` | A `PATCH` request with form data. |
| `this.delete(uri, headers=None)` | A `DELETE` request. |
| `this.getJson(uri, headers=None)` | A `GET` request that accepts JSON. |
| `this.postJson(uri, data=None, headers=None)` | A `POST` request with a JSON body. |
| `this.putJson(uri, data=None, headers=None)` | A `PUT` request with a JSON body. |
| `this.patchJson(uri, data=None, headers=None)` | A `PATCH` request with a JSON body. |
| `this.deleteJson(uri, headers=None)` | A `DELETE` request that accepts JSON. |

Query string parameters are written in the URI, as they would be in a browser:

```python
def test_searching(this):
    this.get('/search?q=venom&page=2') \
        .assertOk() \
        .assertJson({'searching_for': 'venom', 'page': 2})
```

Redirects are not followed. A request to a route that redirects answers with the redirect itself,
so you may assert where it points:

```python
def test_the_old_blog_url_redirects(this):
    this.get('/blog').assertRedirect('/posts')
```

<a name="sending-form-data"></a>
### Sending Form Data

The `post`, `put` and `patch` methods send their `data` dictionary as an ordinary HTML form
submission (`application/x-www-form-urlencoded`), exactly as a browser submitting a `<form>` would:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostFormTest(TestCase, RefreshDatabase):
    def test_a_post_can_be_created_from_the_form(this):
        response = this.post('/posts', {
            'title': 'From a test',
            'body': 'A body long enough to pass.',
        })

        post = Post.where('title', 'From a test').first()

        response.assertRedirect(f'/posts/{post.id}').assertSessionHas('status', 'Post created.')

    def test_a_post_can_be_updated(this):
        post = Post.factory().create()

        this.put(f'/posts/{post.id}', {'title': 'A new title', 'body': 'A body long enough to pass.'}) \
            .assertRedirect(f'/posts/{post.id}')

    def test_a_post_can_be_deleted(this):
        post = Post.factory().create()

        this.delete(f'/posts/{post.id}').assertRedirect('/posts')
```

To send a JSON body instead, use the [JSON methods](#testing-json-apis).

<a name="customizing-request-headers"></a>
### Customizing Request Headers

You may use the `withHeaders` method to customize the request's headers before it is sent to the
application. This method allows you to add any custom headers you would like to the request:

```python
def test_interacting_with_headers(this):
    response = this.withHeaders({
        'X-Header': 'Value',
    }).post('/user', {'name': 'Sally'})

    response.assertCreated()
```

Headers given to `withHeaders` are sent with every request the test makes after the call. To add a
header to one request only, pass it as the `headers` argument of the request method:

```python
def test_a_single_request_header(this):
    this.get('/headers', {'X-Custom': 'once'}).assertJsonPath('x', 'once')

    this.postJson('/api/posts', {'title': 'Hi'}, {'X-Request-Id': 'abc-123'})
```

When a header is set both ways, the one passed to the request method wins.

The `withToken` method sends a bearer token in the `Authorization` header:

```python
def test_the_api_accepts_a_token(this):
    response = this.withToken('my-token').getJson('/api/user')
```

That is the same as `this.withHeaders({'Authorization': 'Bearer my-token'})`.

The `withPrecognition` method sends the `Precognition: true` header, which asks a route with the `precognitive` middleware to validate the request without running its action. See the [Precognition documentation](/docs/{{version}}/precognition#testing):

```python
def test_the_form_validates_live(this):
    this.withPrecognition().post('/users', {'name': 'Ada Lovelace'}).assertSuccessfulPrecognition()
```

<a name="cookies"></a>
### Cookies

You may use the `withCookie` or `withCookies` methods to set cookie values before making a
request. The `withCookie` method accepts a cookie name and value as its two arguments, while the
`withCookies` method accepts a dictionary of name and value pairs:

```python
def test_interacting_with_cookies(this):
    response = this.withCookie('color', 'blue').get('/')

    response = this.withCookies({
        'color': 'blue',
        'name': 'Taylor',
    }).get('/')
```

As in Laravel, these cookies are encrypted with your application key the way the
[cookie encryption](/docs/{{version}}/responses#attaching-cookies-to-responses) middleware expects, so
`request.cookie('color')` in your route reads the plain value. A cookie the application does not
encrypt (one listed in the middleware's exceptions, or every cookie when there is no application
key) is sent as is. To send a raw value regardless, use `withUnencryptedCookie` or
`withUnencryptedCookies`:

```python
this.withUnencryptedCookie('consent', 'yes').get('/')
```

Cookies set by a response are kept by the test client and sent with the next request in the same
test, exactly as a browser would. To check the cookies a response set, use
[assertCookie](#assert-cookie) and the other cookie assertions. You may also read them from the
raw response's headers:

```python
def test_the_session_cookie_is_http_only(this):
    response = this.get('/')

    this.assertIn('HttpOnly', response.response.headers['set-cookie'])
```

<a name="session-and-authentication"></a>
### Session / Authentication

Venom provides several helpers for interacting with the session during HTTP testing. First, you
may set the session data to a given dictionary using the `withSession` method. This is useful for
loading the session with data before issuing a request to your application:

```python
def test_interacting_with_the_session(this):
    response = this.withSession({'banned': False}).get('/')
```

Venom's session is typically used to maintain state for the currently authenticated user.
Therefore, the `actingAs` helper method provides a simple way to authenticate a given user as the
current user. For example, we may use a [model factory](/docs/{{version}}/database-testing#model-factories)
to generate and authenticate a user:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import User


class DashboardTest(TestCase, RefreshDatabase):
    def test_an_authenticated_user_can_see_the_dashboard(this):
        user = User.factory().create({'name': 'Ada'})

        this.actingAs(user).get('/dashboard').assertOk().assertSee('Ada')

    def test_a_guest_is_sent_to_the_login_page(this):
        this.get('/dashboard').assertRedirect('/login')
```

You may also specify which guard should be used to authenticate the given user by passing the
guard name as the second argument to the `actingAs` method. Without it, the default guard from
`config/auth.py` is used:

```python
this.actingAs(user, 'web')
```

> [!NOTE]
> With a guard that uses the `session` driver, `actingAs` logs the user in through the session. With
> a guard that keeps no session, such as Sanctum's `api`, each request that follows is given the user
> directly: `this.actingAs(user, 'api')`. No token is checked, so to test the token itself, create a
> real one and send it with `withToken`.

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import User


class ApiUserTest(TestCase, RefreshDatabase):
    def test_the_api_returns_the_token_owner(this):
        user = User.factory().create({'email': 'ada@example.com'})
        token = user.createToken('test').plainTextToken

        this.withToken(token) \
            .getJson('/api/user') \
            .assertOk() \
            .assertJson({'email': 'ada@example.com'})

    def test_the_api_rejects_a_missing_token(this):
        this.getJson('/api/user').assertUnauthorized()
```

<a name="the-previous-url"></a>
### The Previous URL

The `from_` method sets the page a request comes from. It sends the `Referer` header and stores
the URL in the session as the previous URL, so `back()` and the redirect after a failed
validation return to it:

```python
def test_a_failed_form_returns_to_the_form(this):
    this.from_('/posts/create') \
        .post('/posts', {'title': ''}) \
        .assertRedirect('/posts/create')
```

> [!NOTE]
> The method is `from_` with a trailing underscore, because `from` is a reserved word in Python.

<a name="skipping-middleware"></a>
### Skipping Middleware

When testing your application, you may find it convenient to skip middleware for some of your
tests. This lets you test your routes and controllers in isolation from the middleware in front
of them. `withoutMiddleware` with no arguments skips every middleware for the requests that
follow; given a middleware class, an alias, or a list of them, it skips only those:

```python
def test_the_dashboard_without_any_middleware(this):
    this.withoutMiddleware().get('/dashboard').assertOk()

def test_the_dashboard_without_authentication(this):
    this.withoutMiddleware('auth').get('/dashboard').assertOk()
```

<a name="debugging-responses"></a>
### Debugging Responses

After making a test request to your application, you may want to look at what came back. A
`TestResponse` carries the response's status, body and the raw Starlette response:

| Attribute | What it holds |
| --- | --- |
| `response.status` | The status code, such as `200`. |
| `response.text` | The body as text. |
| `response.json()` | The body decoded from JSON. |
| `response.json('key')` | One top-level key of the decoded JSON body. |
| `response.response` | The raw response, with `headers`, `cookies` and the rest. |

pytest captures output by default, so run with `-s` to see what you print:

```python
def test_basic_test(this):
    response = this.get('/')

    print(response.status)
    print(response.response.headers)
    print(response.text)
```

```shell
pytest -s tests/Feature/ExampleTest.py
```

When a status assertion fails, its message already includes the first 500 characters of the body,
which usually shows the error page or validation message that explains the failure.

<a name="exception-handling"></a>
### Exception Handling

An exception that your route does not handle is not raised inside your test. It goes through
Venom's exception handler, exactly as it would in production, and comes back as a response.
That lets you assert on the response the user would actually see:

```python
def test_a_missing_post_is_a_404(this):
    this.get('/posts/999').assertNotFound()

def test_an_unexpected_error_is_a_500(this):
    this.get('/broken').assertStatus(500)
```

Sometimes you want to know that an exception was reported, whether or not the response shows it.
Call `Exceptions.fake()` first. From then on, every exception the application reports, an
unhandled one or one passed to the `report` helper, is recorded, and you may assert on it:

```python
from venom import Exceptions
from venom.testing import TestCase


class ReportingTest(TestCase):
    def test_a_failed_charge_is_reported(this):
        Exceptions.fake()

        this.post('/charge').assertStatus(500)

        Exceptions.assertReported(PaymentFailed)
        Exceptions.assertReported(lambda error: str(error) == 'Card declined.')
        Exceptions.assertNotReported(KeyError)
        Exceptions.assertReportedCount(1)

    def test_nothing_goes_wrong(this):
        Exceptions.fake()

        this.get('/').assertOk()

        Exceptions.assertNothingReported()
```

`assertReported` and `assertNotReported` take an exception class, or a callable that receives
each reported exception and returns whether it is the one you mean. `Exceptions` may be imported
from `venom` or from `venom.testing`; both work. The fake is removed when the test ends, or
earlier with `Exceptions.restore()`.

<a name="testing-json-apis"></a>
## Testing JSON APIs

Venom also provides several helpers for testing JSON APIs and their responses. For example, the
`getJson`, `postJson`, `putJson`, `patchJson` and `deleteJson` methods may be used to issue JSON
requests. The methods that take `data` send it as a JSON body, and all of them send an
`Accept: application/json` header, so validation failures and errors come back as JSON instead of
a redirect or an HTML page:

```python
from venom.testing import RefreshDatabase, TestCase


class PostApiTest(TestCase, RefreshDatabase):
    def test_making_an_api_request(this):
        response = this.postJson('/api/posts', {
            'title': 'API post',
            'body': 'Sent as JSON from a test.',
        })

        response.assertCreated().assertJsonPath('data.title', 'API post')
```

You may pass extra headers as the last argument, and they are merged over the `Accept` header:

```python
this.postJson('/api/posts', {'title': 'Hi'}, {'X-Request-Id': 'abc-123'})
```

<a name="asserting-against-json"></a>
### Asserting Against JSON

The `assertJson` method checks that each key you give appears at the top level of the JSON
response with the value you give. Other keys in the response are ignored, so the test keeps
passing when the response grows a new field:

```python
def test_the_status_endpoint(this):
    response = this.getJson('/status')

    response.assertOk().assertJson({'ok': True})
```

The `assertJsonPath` method reaches into nested data. Use "dot" notation for nested keys, and
numbers for list positions:

```python
def test_asserting_a_json_path_value(this):
    response = this.getJson('/api/user/1')

    response.assertJsonPath('data.team.owner.name', 'Darian')

def test_asserting_a_value_inside_a_list(this):
    response = this.getJson('/list')

    response.assertJsonPath('data.0.name', 'a').assertJsonPath('data.1.name', 'b')
```

<a name="verifying-exact-match"></a>
### Asserting Exact JSON Matches

As previously mentioned, the `assertJson` method may be used to assert that a fragment of JSON
exists within the JSON response. If you would like to verify that a given value exactly matches
the JSON returned by your application, use the `assertExactJson` method:

```python
def test_asserting_an_exact_json_match(this):
    response = this.postJson('/user', {'name': 'Sally'})

    response.assertStatus(201).assertExactJson({'created': True})
```

<a name="asserting-json-fragments-and-counts"></a>
### Asserting JSON Fragments and Counts

`assertJsonFragment` passes when an object anywhere in the response, at any depth, holds every
key and value you give. `assertJsonMissing` asserts the opposite:

```python
response = this.getJson('/api/users')

response.assertJsonFragment({'name': 'Linus'})
response.assertJsonMissing({'name': 'Grace'})
```

`assertJsonCount` asserts the number of items in the response, or in the list at a "dot"
notation key:

```python
this.getJson('/api/users').assertJsonCount(2, 'data')
```

`assertJsonMissingPath` asserts that a path is not present at all, and `assertJsonIsArray` and
`assertJsonIsObject` check the type of the response or of a key:

```python
response.assertJsonMissingPath('meta.page')
response.assertJsonIsArray('data').assertJsonIsObject('meta')
```

The fluent `AssertableJson` closure Laravel accepts in `assertJson` does not exist in Venom.

<a name="assert-json-structure"></a>
### Asserting Against JSON Structure

If you would like to verify that your JSON response has a given structure, without checking the
values, use the `assertJsonStructure` method. List the keys that must be present; a dictionary
describes a nested object, and the key `'*'` checks every item of a list:

```python
def test_the_users_api_shape(this):
    this.getJson('/api/users').assertJsonStructure({
        'data': {
            '*': ['id', 'name', 'tags'],
        },
        'meta': ['total'],
    })
```

Where Laravel writes `['meta' => ['total']]` inside a list, Venom uses a dictionary, since a
Python list cannot hold key and value pairs.

<a name="reading-json-values"></a>
### Reading JSON Values

The response's `json` method returns the decoded body. Given a key, it returns that top-level key
only, which is handy for the `data` wrapper of [API resources](/docs/{{version}}/venomorm-resources):

```python
def test_drafts_are_left_out_of_the_api(this):
    Post.factory().create({'title': 'Live'})
    Post.factory().draft().create({'title': 'Hidden'})

    response = this.getJson('/api/posts').assertOk()
    titles = [post['title'] for post in response.json('data')]

    this.assertEqual(titles, ['Live'])
```

<a name="testing-validation-errors"></a>
### Testing Validation Errors

When validation fails on a JSON request, Venom answers with a `422` status and a body that lists
the errors under `errors`, keyed by field:

```json
{
    "message": "The body field is required.",
    "errors": {
        "body": ["The body field is required."]
    }
}
```

The `assertJsonValidationErrors` method checks that the response has an error for each field you
name:

```python
def test_validation_errors_are_json(this):
    this.postJson('/api/posts', {}) \
        .assertUnprocessable() \
        .assertJsonValidationErrors(['title', 'body'])
```

Pass a dictionary to check the message too. The test passes when one of the field's messages
contains the text you give:

```python
this.postJson('/api/posts', {'title': 'x'}) \
    .assertJsonValidationErrors({'body': 'required'})
```

The `assertJsonMissingValidationErrors` method checks the opposite:

```python
this.postJson('/api/posts', {'title': 'A fine title'}) \
    .assertJsonMissingValidationErrors('title')
```

The `assertInvalid` and `assertValid` methods work for both JSON and form requests. They read the
JSON errors when the response is a `422` and the session's errors otherwise, so the same assertion
works on a web form and on an API. See [Validation Assertions](#validation-assertions).

<a name="testing-file-uploads"></a>
### Testing File Uploads

To upload files, pass the `files` argument to `post`. Each entry is the form field name, mapped to
a tuple of the file name, its contents and, optionally, its content type. Combined with
[`Storage.fake`](/docs/{{version}}/mocking#storage-fake), this makes it easy to test an upload
without writing to your real disks:

```python
from venom import Storage
from venom.testing import RefreshDatabase, TestCase


class AvatarTest(TestCase, RefreshDatabase):
    def test_avatars_can_be_uploaded(this):
        Storage.fake('public')

        response = this.post('/upload', files={
            'avatar': ('avatar.png', b'fake image bytes', 'image/png'),
        })

        response.assertOk()

        Storage.disk('public').assertExists(response.json('path'))
        Storage.disk('public').assertCount('avatars', 1)
```

The route receives the file exactly as it would from a browser, through `request.file('avatar')`.
Ordinary form fields may be sent in `data` next to the files:

```python
this.post('/photos', {'caption': 'At the beach'}, files={
    'photo': ('beach.jpg', open('tests/fixtures/beach.jpg', 'rb').read(), 'image/jpeg'),
})
```

<a name="testing-views"></a>
## Testing Views

To check what a page shows, make a request to the route that renders the view and assert on the
HTML that comes back:

```python
from venom.testing import RefreshDatabase, TestCase
from app.Models import Post


class PostPagesTest(TestCase, RefreshDatabase):
    def test_the_index_lists_posts(this):
        Post.factory().create({'title': 'Hello world'})

        this.get('/posts').assertOk().assertSee('Hello world')

    def test_a_draft_is_not_listed(this):
        Post.factory().draft().create({'title': 'Not yet'})

        this.get('/posts').assertOk().assertDontSee('Not yet')
```

> [!WARNING]
> Unlike Laravel's, `assertSee` and `assertDontSee` compare against the raw HTML and do not escape
> the text you give. Fang's `{{ }}` escapes output, so a title like `Tom & Jerry` appears in the
> HTML as `Tom &amp; Jerry`. Assert on the escaped form in that case.

A response that rendered a view also lets you assert on the view itself. `assertViewIs` checks
the view's name, and `assertViewHas` checks the data handed to it. Use "dot" notation to reach
into nested data, and pass a callable as the value to check it any way you like:

```python
def test_the_home_page_view(this):
    this.get('/home') \
        .assertViewIs('welcome') \
        .assertViewHas('message', 'Hi') \
        .assertViewHas('user.name', 'Ada') \
        .assertViewHas('posts', lambda posts: len(posts) == 3)
```

Leave the value out to only check that the key is there. `assertViewHasAll` checks several keys
at once, from a dictionary of keys and values or a list of keys, and `assertViewMissing` checks
that a key was not given to the view:

```python
response.assertViewHasAll({'message': 'Hi', 'user.name': 'Ada'})

response.assertViewMissing('secret')
```

When a request renders more than one view, these assertions look at the last one.

> [!NOTE]
> Venom does not have Laravel's `this.view()` and `this.blade()` helpers. Test a view through the
> route that renders it.

<a name="available-assertions"></a>
## Available Assertions

<a name="response-assertions"></a>
### Response Assertions

Venom's `TestResponse` class provides a variety of custom assertion methods that you may utilize
when testing your application. These assertions may be accessed on the response that is returned
by the `get`, `post`, `put`, `patch`, `delete`, `getJson`, `postJson`, `putJson`, `patchJson` and
`deleteJson` test methods. Each returns the response, so they chain.

[assertClientError](#assert-client-error)
[assertCookie](#assert-cookie)
[assertCookieExpired](#assert-cookie-expired)
[assertCookieMissing](#assert-cookie-missing)
[assertCreated](#assert-created)
[assertDontSee](#assert-dont-see)
[assertDownload](#assert-download)
[assertExactJson](#assert-exact-json)
[assertForbidden](#assert-forbidden)
[assertHeader](#assert-header)
[assertJson](#assert-json)
[assertJsonCount](#assert-json-count)
[assertJsonFragment](#assert-json-fragment)
[assertJsonIsArray](#assert-json-is-array)
[assertJsonIsObject](#assert-json-is-object)
[assertJsonMissing](#assert-json-missing)
[assertJsonMissingPath](#assert-json-missing-path)
[assertJsonPath](#assert-json-path)
[assertJsonStructure](#assert-json-structure-assertion)
[assertNoContent](#assert-no-content)
[assertNotFound](#assert-not-found)
[assertOk](#assert-ok)
[assertPlainCookie](#assert-plain-cookie)
[assertRedirect](#assert-redirect)
[assertRedirectToRoute](#assert-redirect-to-route)
[assertSee](#assert-see)
[assertServerError](#assert-server-error)
[assertStatus](#assert-status)
[assertSuccessful](#assert-successful)
[assertSuccessfulPrecognition](#assert-successful-precognition)
[assertUnauthorized](#assert-unauthorized)
[assertUnprocessable](#assert-unprocessable)
[assertViewHas](#assert-view-has)
[assertViewHasAll](#assert-view-has-all)
[assertViewIs](#assert-view-is)
[assertViewMissing](#assert-view-missing)

<a name="assert-client-error"></a>
#### assertClientError

Assert that the response has a client error (>= 400, < 500) HTTP status code:

```python
this.get('/posts/999').assertClientError()
```

<a name="assert-cookie"></a>
#### assertCookie

Assert that the response sets the given cookie. Give a value to also check it. As in Laravel, an
encrypted cookie is decrypted before it is compared, so you compare against the plain value:

```python
this.get('/flavour').assertCookie('flavour', 'mint')
```

Pass `encrypted=False`, or use [assertPlainCookie](#assert-plain-cookie), to compare the raw value
instead.

<a name="assert-cookie-expired"></a>
#### assertCookieExpired

Assert that the response sets the given cookie and that it is expired, which is how a cookie is
deleted:

```python
this.post('/logout').assertCookieExpired('remember_me')
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

Assert that the response does not set the given cookie:

```python
this.get('/').assertCookieMissing('tracking')
```

<a name="assert-created"></a>
#### assertCreated

Assert that the response has a 201 HTTP status code:

```python
this.postJson('/api/posts', {'title': 'API post', 'body': 'Sent as JSON from a test.'}).assertCreated()
```

<a name="assert-dont-see"></a>
#### assertDontSee

Assert that the given string is not contained within the response body:

```python
this.get('/posts').assertDontSee('Hidden draft')
```

<a name="assert-download"></a>
#### assertDownload

Assert that the response is a file download, meaning its `Content-Disposition` header is
`attachment`. Give a file name to also check the name the file is offered under:

```python
this.get('/report').assertDownload()

this.get('/report').assertDownload('report.csv')
```

<a name="assert-exact-json"></a>
#### assertExactJson

Assert that the response's JSON is exactly the given value, with nothing more and nothing less:

```python
this.getJson('/status').assertExactJson({'ok': True})
```

<a name="assert-forbidden"></a>
#### assertForbidden

Assert that the response has a forbidden (403) HTTP status code:

```python
this.actingAs(reader).delete(f'/posts/{post.id}').assertForbidden()
```

<a name="assert-header"></a>
#### assertHeader

Assert that the given header and value is present on the response. The name is matched without
regard to case. Leave the value out to only check that the header is present:

```python
this.get('/posts').assertHeader('X-Response-Time')

this.getJson('/status').assertHeader('content-type', 'application/json')
```

<a name="assert-json"></a>
#### assertJson

Assert that the response's top-level JSON contains each of the given keys with the given values.
Keys you do not name are ignored:

```python
this.getJson('/status').assertJson({'ok': True, 'framework': 'Venom'})
```

<a name="assert-json-count"></a>
#### assertJsonCount

Assert that the response's JSON (or the list at the given "dot" notation key) has the expected
number of items:

```python
this.getJson('/api/users').assertJsonCount(2, 'data')
```

<a name="assert-json-fragment"></a>
#### assertJsonFragment

Assert that an object anywhere in the response's JSON holds every key and value of the fragment:

```python
this.getJson('/api/users').assertJsonFragment({'name': 'Linus'})
```

<a name="assert-json-is-array"></a>
#### assertJsonIsArray

Assert that the response's JSON, or the value at the given key, is a list:

```python
this.getJson('/api/users').assertJsonIsArray('data')
```

<a name="assert-json-is-object"></a>
#### assertJsonIsObject

Assert that the response's JSON, or the value at the given key, is an object:

```python
this.getJson('/api/users').assertJsonIsObject('meta')
```

<a name="assert-json-missing"></a>
#### assertJsonMissing

Assert that no object in the response's JSON holds every key and value of the fragment:

```python
this.getJson('/api/users').assertJsonMissing({'name': 'Grace'})
```

<a name="assert-json-missing-path"></a>
#### assertJsonMissingPath

Assert that the response's JSON has nothing at the given "dot" notation path:

```python
this.getJson('/api/users').assertJsonMissingPath('meta.page')
```

<a name="assert-json-path"></a>
#### assertJsonPath

Assert that the response contains the given value at the specified path, written in "dot"
notation. Numbers index into lists:

```python
this.getJson('/api/posts').assertJsonPath('data.0.title', 'Hello world')
```

<a name="assert-json-structure-assertion"></a>
#### assertJsonStructure

Assert that the response's JSON has the given structure. See
[Asserting Against JSON Structure](#assert-json-structure):

```python
this.getJson('/api/users').assertJsonStructure({'data': {'*': ['id', 'name']}, 'meta': ['total']})
```

<a name="assert-no-content"></a>
#### assertNoContent

Assert that the response has a 204 HTTP status code:

```python
this.deleteJson(f'/api/posts/{post.id}').assertNoContent()
```

<a name="assert-not-found"></a>
#### assertNotFound

Assert that the response has a not found (404) HTTP status code:

```python
this.get('/posts/999').assertNotFound()
```

<a name="assert-ok"></a>
#### assertOk

Assert that the response has a 200 HTTP status code:

```python
this.get('/').assertOk()
```

<a name="assert-plain-cookie"></a>
#### assertPlainCookie

Assert that the response sets the given cookie, comparing its raw value without decrypting it:

```python
this.get('/').assertPlainCookie('consent', 'yes')
```

<a name="assert-redirect"></a>
#### assertRedirect

Assert that the response is a redirect (a 301, 302, 303, 307 or 308 status). Give a location to
also check where it points. A location that starts with `/` matches the end of the `Location`
header, so `'/posts'` matches both `/posts` and `http://testserver/posts`:

```python
this.get('/blog').assertRedirect('/posts')

this.get('/admin/dashboard').assertRedirect()
```

<a name="assert-redirect-to-route"></a>
#### assertRedirectToRoute

Assert that the response is a redirect to the given [named route](/docs/{{version}}/routing#named-routes),
with the given parameters when the route takes any:

```python
this.get('/go-home').assertRedirectToRoute('home')

this.post('/posts', data).assertRedirectToRoute('posts.show', {'post': 1})
```

<a name="assert-see"></a>
#### assertSee

Assert that the given string is contained within the response body:

```python
this.get('/').assertSee('Welcome')
```

<a name="assert-server-error"></a>
#### assertServerError

Assert that the response has a server error (>= 500, < 600) HTTP status code:

```python
this.get('/broken').assertServerError()
```

<a name="assert-status"></a>
#### assertStatus

Assert that the response has a given HTTP status code. When it fails, the message shows the first
500 characters of the body:

```python
this.get('/teapot').assertStatus(418)
```

<a name="assert-successful"></a>
#### assertSuccessful

Assert that the response has a successful (>= 200 and < 300) HTTP status code:

```python
this.getJson('/api/users').assertSuccessful()
```

<a name="assert-successful-precognition"></a>
#### assertSuccessfulPrecognition

Assert that a [precognitive request](/docs/{{version}}/precognition) passed validation: the response has a 204 status code and the `Precognition-Success: true` header:

```python
this.withPrecognition().post('/users', {'name': 'Ada Lovelace'}).assertSuccessfulPrecognition()
```

<a name="assert-unauthorized"></a>
#### assertUnauthorized

Assert that the response has an unauthorized (401) HTTP status code:

```python
this.getJson('/api/user').assertUnauthorized()
```

<a name="assert-unprocessable"></a>
#### assertUnprocessable

Assert that the response has an unprocessable entity (422) HTTP status code:

```python
this.postJson('/api/posts', {}).assertUnprocessable()
```

<a name="assert-view-has"></a>
#### assertViewHas

Assert that the view the response rendered was given a piece of data. Give a value, or a callable
that checks the value, to check more than its presence. Keys may use "dot" notation:

```python
this.get('/home').assertViewHas('message', 'Hi')

this.get('/home').assertViewHas('user.name', 'Ada')
```

<a name="assert-view-has-all"></a>
#### assertViewHasAll

Assert that the view was given every key of a list, or every key and value of a dictionary:

```python
this.get('/home').assertViewHasAll({'message': 'Hi'})

this.get('/home').assertViewHasAll(['message', 'user'])
```

<a name="assert-view-is"></a>
#### assertViewIs

Assert that the response rendered the given view:

```python
this.get('/home').assertViewIs('welcome')
```

<a name="assert-view-missing"></a>
#### assertViewMissing

Assert that the view was not given the key:

```python
this.get('/home').assertViewMissing('secret')
```

<a name="validation-assertions"></a>
### Validation Assertions

These assertions check the validation errors a response carries. The JSON ones read the `errors`
key of a `422` response; the session ones read the errors a form request flashed to the session
before redirecting back.

[assertInvalid](#assert-invalid)
[assertJsonMissingValidationErrors](#assert-json-missing-validation-errors)
[assertJsonValidationErrors](#assert-json-validation-errors)
[assertValid](#assert-valid)

<a name="assert-invalid"></a>
#### assertInvalid

Assert that the response has validation errors for the given keys. This method may be used to
assert against responses where the validation errors are returned as a JSON structure (a `422`)
or where the validation errors have been flashed to the session:

```python
this.post('/posts', {'title': ''}).assertInvalid(['title', 'body'])

this.postJson('/api/posts', {}).assertInvalid('title')
```

You may also assert that a given key has a particular validation error message. The test passes
when one of the key's messages contains the given text:

```python
this.post('/posts', {'title': ''}).assertInvalid({'title': 'Give your post a title.'})
```

<a name="assert-json-missing-validation-errors"></a>
#### assertJsonMissingValidationErrors

Assert that the response has no JSON validation errors for the given keys. Without keys, it
asserts that there are none at all:

```python
this.postJson('/api/posts', {'title': 'A fine title'}).assertJsonMissingValidationErrors('title')

this.postJson('/api/posts', {'title': 'A fine title', 'body': 'Long enough.'}).assertJsonMissingValidationErrors()
```

<a name="assert-json-validation-errors"></a>
#### assertJsonValidationErrors

Assert that the response has the given JSON validation errors for the given keys. Pass a string, a
list of keys, or a dictionary of keys and the text their message should contain:

```python
this.postJson('/api/posts', {}).assertJsonValidationErrors(['title', 'body'])

this.postJson('/api/posts', {'title': 'x'}).assertJsonValidationErrors({'body': 'required'})
```

<a name="assert-valid"></a>
#### assertValid

Assert that the response has no validation errors for the given keys. Like `assertInvalid`, it
reads JSON errors from a `422` response and the session's errors otherwise. Without keys, it
asserts that there are none at all:

```python
this.postJson('/api/posts', {'title': 'x'}).assertValid('title')

this.post('/posts', {'title': 'A fine title', 'body': 'A body long enough to pass.'}).assertValid()
```

<a name="session-assertions"></a>
### Session Assertions

These assertions read the session the last response left behind, straight from the session store.

[assertSessionHas](#assert-session-has)
[assertSessionHasErrors](#assert-session-has-errors)
[assertSessionHasNoErrors](#assert-session-has-no-errors)
[assertSessionMissing](#assert-session-missing)

<a name="assert-session-has"></a>
#### assertSessionHas

Assert that the session contains the given piece of data. Give a value to also check it; leave it
out to only check that the key is present:

```python
this.post('/posts', {'title': 'From a test', 'body': 'A body long enough to pass.'}) \
    .assertSessionHas('status', 'Post created.')

this.put(f'/posts/{post.id}', {'title': 'A new title', 'body': 'A body long enough to pass.'}) \
    .assertSessionHas('status')
```

This is how you check [flashed data](/docs/{{version}}/session#flash-data), such as the
`redirect().with_('status', ...)` message a controller leaves for the next page.

<a name="assert-session-has-errors"></a>
#### assertSessionHasErrors

Assert that the session contains an error for the given keys. Pass a string, a list of keys, or a
dictionary of keys and the text their message should contain:

```python
this.post('/posts', {'title': '', 'body': 'short'}).assertSessionHasErrors(['title', 'body'])

this.post('/posts', {'title': ''}).assertSessionHasErrors({'title': 'Give your post a title.'})
```

<a name="assert-session-has-no-errors"></a>
#### assertSessionHasNoErrors

Assert that the session has no validation errors:

```python
this.post('/posts', {'title': 'A fine title', 'body': 'A body long enough to pass.'}) \
    .assertSessionHasNoErrors()
```

<a name="assert-session-missing"></a>
#### assertSessionMissing

Assert that the session does not contain the given key:

```python
this.get('/remember').assertSessionMissing('other')
```

<a name="authentication-assertions"></a>
### Authentication Assertions

Venom also provides a variety of authentication related assertions. Unlike the assertions above,
these are called on the test itself, not on a response. They read the session the test client
carries, so they see a user logged in by `actingAs` or by a login route the test called.

<a name="assert-authenticated"></a>
#### assertAuthenticated

Assert that a user is authenticated:

```python
this.post('/login', {'email': user.email, 'password': 'password'})

this.assertAuthenticated()
```

<a name="assert-guest"></a>
#### assertGuest

Assert that no user is authenticated:

```python
this.assertGuest()
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

Assert that a specific user is authenticated, compared by their identifier:

```python
this.actingAs(user).assertAuthenticatedAs(user)
```

Each of the three takes a guard name as its last argument, to look at that guard only.
