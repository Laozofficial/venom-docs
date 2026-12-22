# Sanctum

- [Introduction](#introduction)
    - [How it Works](#how-it-works)
- [Installation](#installation)
    - [Creating the Table Yourself](#creating-the-table-yourself)
- [Configuration](#configuration)
- [API Token Authentication](#api-token-authentication)
    - [Issuing API Tokens](#issuing-api-tokens)
    - [Token Abilities](#token-abilities)
    - [Protecting Routes](#protecting-routes)
    - [Revoking Tokens](#revoking-tokens)
    - [Token Expiration](#token-expiration)
- [SPA Authentication](#spa-authentication)
    - [Routes for Your SPA](#routes-for-your-spa)
    - [CSRF Protection](#csrf-protection)
- [Mobile Application Authentication](#mobile-application-authentication)
    - [Issuing Mobile API Tokens](#issuing-mobile-api-tokens)
    - [Revoking Mobile API Tokens](#revoking-mobile-api-tokens)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Sanctum is a featherweight authentication system for SPAs (single page applications), mobile
applications and simple token based APIs. Each user of your application can create several API
tokens for their account. Each token can be given abilities that say which actions it may
perform. Venom's Sanctum keeps Laravel Sanctum's names: `HasApiTokens`, `createToken`,
`plainTextToken`, `tokenCan`, the `abilities` and `ability` middleware.

<a name="how-it-works"></a>
### How it Works

Sanctum solves two separate problems.

<a name="how-it-works-api-tokens"></a>
#### API Tokens

First, Sanctum issues API tokens to your users without the complication of OAuth. Think of the
"personal access tokens" GitHub and similar services let you create. Venom stores each token as
a SHA-256 hash in a single `personal_access_tokens` table and authenticates incoming requests by
the `Authorization: Bearer` header.

<a name="how-it-works-spa-authentication"></a>
#### SPA Authentication

Second, Sanctum lets a first-party SPA that runs on the same site as your Venom application
call its API without any token. The `sanctum` guard first asks the `web` guard whether the
browser's session belongs to a logged in user, and only reads a bearer token when it does not.
See [SPA authentication](#spa-authentication).

> [!NOTE]
> You may use Sanctum only for API tokens, only for SPA authentication, or both. Using Sanctum
> does not stop you from using the session guard for your Fang pages.

<a name="installation"></a>
## Installation

Sanctum keeps its tokens through a VenomORM model, the way Laravel's keeps them through Eloquent.
A Venom application has VenomORM already. Using venom-auth on its own, install the `tokens`
extra:

```shell
pip install "venom-auth[tokens]"
```

Then run `install:api`. It writes the migration for the `personal_access_tokens` table and adds
an `api` guard using the `sanctum` driver to `config/auth.py`:

```shell
venom install:api
venom migrate
```

Finally, add the `HasApiTokens` mixin to your user model. The model `make:auth` generates
already has it:

```python
from venom import Authenticatable, HasApiTokens, Notifiable
from venomorm import Model


class User(Model, Authenticatable, HasApiTokens, Notifiable):
    fillable = ['name', 'email', 'password']
    hidden = ['password', 'remember_token']
```

> [!NOTE]
> Like `make:auth`, `install:api` writes VenomORM migrations, so it refuses to run in an
> application that has turned VenomORM off.

<a name="creating-the-table-yourself"></a>
### Creating the Table Yourself

The migration `install:api` writes is two lines, because `Sanctum.blueprint` adds every column:

```python
from venom import Sanctum
from venomorm import Migration, Schema


class CreatePersonalAccessTokensTable(Migration):
    def up(this):
        with Schema.create('personal_access_tokens') as table:
            Sanctum.blueprint(table)

    def down(this):
        Schema.dropIfExists('personal_access_tokens')
```

The columns are `id`, `tokenable_type`, `tokenable_id`, `name`, `token` (64 characters, unique),
`abilities`, `last_used_at`, `expires_at` and the timestamps, with an index on
`tokenable_type` and `tokenable_id`.

<a name="configuration"></a>
## Configuration

The `sanctum` driver is a guard like any other in `config/auth.py`. `install:api` adds:

```python
'guards': {
    'web': {'driver': 'session', 'provider': 'users'},
    'api': {'driver': 'sanctum', 'provider': 'users'},
},
```

It accepts two more keys:

| Key | Meaning | Default |
| --- | --- | --- |
| `expiration` | Minutes after its creation that any token stops working; `None` never expires | `None` |
| `fallback` | The session guard to try before reading a token; `None` turns SPA authentication off | `'web'` |

```python
'api': {'driver': 'sanctum', 'provider': 'users', 'expiration': 60 * 24 * 7, 'fallback': 'web'},
```

> [!NOTE]
> Laravel names the guard `sanctum` and protects routes with `auth:sanctum`. Venom's skeleton
> names the guard `api`, so its routes use `auth:api`. You can rename it: the guard's name is
> yours, `'driver': 'sanctum'` is what makes it Sanctum.

<a name="api-token-authentication"></a>
## API Token Authentication

<a name="issuing-api-tokens"></a>
### Issuing API Tokens

Create a token with the `createToken` method of a `HasApiTokens` model. It returns a
`NewAccessToken`. Its `plainTextToken` attribute is the value to give the client:

```python
from venom import Route, ctx


@Route.post('/tokens/create').middleware('auth')
def createToken(request: ctx.Request):
    token = request.user().createToken(request.input('token_name'))

    return {'token': token.plainTextToken}
```

The plain text token looks like `3|k7Hd0Qm...`: the row's id, a bar and 40 random characters.
Only a hash is stored, so show the token to the user straight away. It cannot be read back later.

The `NewAccessToken` also holds the stored row as `accessToken`, and `str(token)` is the plain
text token:

```python
newToken = user.createToken('cli')

newToken.accessToken.id        # the PersonalAccessToken row
newToken.accessToken.name      # 'cli'
str(newToken)                  # the same as newToken.plainTextToken
```

The client sends the token in the `Authorization` header as a bearer token:

```shell
curl https://example.com/api/user -H "Authorization: Bearer 3|k7Hd0Qm..."
```

A model's tokens are a query you can read like any relationship:

```python
for token in user.tokens().get():
    print(token.name, token.last_used_at)
```

<a name="token-abilities"></a>
### Token Abilities

Give a token abilities as the second argument of `createToken`. Abilities work like OAuth
scopes:

```python
token = user.createToken('token-name', ['server:update']).plainTextToken
```

A token created without abilities gets `['*']`, which allows everything.

Inside a request authenticated by a Sanctum token, ask whether the token has an ability with
`tokenCan` (and `tokenCant`):

```python
if request.user().tokenCan('server:update'):
    # ...
    pass
```

`currentAccessToken()` returns the `PersonalAccessToken` that authenticated the request, with
`can` and `cant` methods of its own:

```python
token = request.user().currentAccessToken()

token.can('server:update')
token.cant('server:delete')
token.abilities                # ['server:update']
```

<a name="token-ability-middleware"></a>
#### Token Ability Middleware

Two middleware check abilities before a request reaches the route. `abilities` requires every
ability listed:

```python
Route.get('/orders', [OrderController, 'index']).middleware('auth:api', 'abilities:check-status,place-orders')
```

`ability` requires at least one of them:

```python
Route.get('/orders', [OrderController, 'index']).middleware('auth:api', 'ability:check-status,place-orders')
```

A token without the abilities gets a `403`. Put `auth:api` first: the ability middleware
answers `401` for a guest.

> [!WARNING]
> In Laravel, a request authenticated by the SPA's session passes every ability check. In
> Venom there is no token behind such a request, so `tokenCan` returns `False` and the
> `abilities` and `ability` middleware answer `403` with "This action needs an API token.". Keep
> ability checks on routes that only token clients call, or check abilities in a policy that
> allows session users.

<a name="abilities-and-authorization"></a>
#### Abilities and Authorization

Abilities say what the token may do; they do not replace your
[policies](/docs/{{version}}/authorization#creating-policies). Check both:

```python
from venom import abort, ctx
from app.Models import Server


def update(this, request: ctx.Request, gate: ctx.Gate, server: Server):
    if request.user().tokenCant('server:update'):
        abort(403, 'This token cannot update servers.')

    gate.authorize('update', server)
    # ...
```

<a name="protecting-routes"></a>
### Protecting Routes

Protect a route with the `auth` middleware naming your Sanctum guard. In `routes/api.py`:

```python
from venom import Route, ctx


@Route.get('/user').middleware('auth:api')
def currentUser(request: ctx.Request):
    return request.user().toDict()
```

`routes/api.py` is prefixed with `/api`, so the route answers `GET /api/user`. A request without
a valid token gets `401` and `{"message": "Unauthenticated."}`.

Group several routes:

```python
with Route.middleware('auth:api').group():
    Route.apiResource('orders', OrderController)
    Route.get('/invoices', [InvoiceController, 'index'])
```

<a name="revoking-tokens"></a>
### Revoking Tokens

Revoke tokens by deleting them from the database:

```python
# Revoke all tokens...
user.tokens().delete()

# Revoke the token that was used to authenticate the current request...
request.user().currentAccessToken().delete()

# Revoke a specific token...
user.tokens().where('id', tokenId).delete()
```

`revokeTokens` deletes them in one call, optionally only those with a name, and returns how many
were deleted:

```python
user.revokeTokens()            # every token
user.revokeTokens('phone')     # every token named 'phone'
```

<a name="token-expiration"></a>
### Token Expiration

Give a single token an expiry as the third argument of `createToken`:

```python
from datetime import datetime, timedelta

token = user.createToken('token-name', ['*'], datetime.now() + timedelta(weeks=1)).plainTextToken
```

The `expiration` key of the guard sets a lifetime, in minutes, for every token, counted from the
moment it was created. A token stops working at whichever limit comes first.

Every successful request records the time on the token's `last_used_at` column, so you can show
users when each token was last used, or prune tokens nobody uses.

> [!NOTE]
> Venom has no `sanctum:prune-expired` command yet. Delete expired rows with a scheduled
> closure:
>
> ```python
> from datetime import datetime
>
> from venom import Schedule
> from venom_auth import PersonalAccessToken
>
>
> def pruneExpiredTokens():
>     now = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
>     PersonalAccessToken.query().where('expires_at', '<', now).delete()
>
>
> Schedule.call(pruneExpiredTokens).daily()
> ```

<a name="spa-authentication"></a>
## SPA Authentication

A first-party SPA, served by your Venom application or from the same site, can use the normal
session login instead of tokens. The browser keeps the session cookie, and every request is
authenticated by it. This is safer than keeping a token in the browser's storage.

Log the user in with an ordinary login route, such as the `/login` route `Auth.routes()`
registers, or your own:

```python
from venom import Auth, Route, ctx, response


@Route.post('/login')
def login(request: ctx.Request):
    credentials = request.validate({'email': 'required|email', 'password': 'required'})
    if not Auth.attempt(credentials):
        return response().json({'message': 'The provided credentials are incorrect.'}, 422)
    return {'user': Auth.user().toDict()}
```

From then on, a route guarded by `auth:api` recognizes the user through the session, because the
`sanctum` guard asks its `fallback` guard (`web`) first.

<a name="routes-for-your-spa"></a>
### Routes for Your SPA

The fallback can only find a user when the request has a session. Sessions run in the `web`
middleware group, which every route in `routes/web.py` has. The `api` group that
`routes/api.py` gets is empty, so routes there have no session and only accept tokens.

Register the routes your SPA calls in `routes/web.py`, guarded by your Sanctum guard:

```python
from venom import Route

with Route.prefix('spa').middleware('auth:api').group():
    Route.get('/user', lambda request: request.user().toDict())
    Route.apiResource('orders', OrderController)
```

These routes accept both the SPA's session and bearer tokens.

> [!NOTE]
> Laravel decides which requests are "stateful" from a list of SPA domains
> (`SANCTUM_STATEFUL_DOMAINS`) and its `EnsureFrontendRequestsAreStateful` middleware. Venom has
> neither: a request is stateful when it runs in the `web` group.

<a name="csrf-protection"></a>
### CSRF Protection

Routes in the `web` group are protected against cross-site request forgery. Every response from
that group sets an `XSRF-TOKEN` cookie that JavaScript can read. Send its value back in the
`X-XSRF-TOKEN` header with every `POST`, `PUT`, `PATCH` and `DELETE`:

```javascript
function xsrfToken() {
    return decodeURIComponent(document.cookie.split('; ').find(row => row.startsWith('XSRF-TOKEN=')).split('=')[1]);
}

await fetch('/spa/orders', {
    method: 'POST',
    headers: {'Content-Type': 'application/json', 'Accept': 'application/json', 'X-XSRF-TOKEN': xsrfToken()},
    body: JSON.stringify({product_id: 7}),
});
```

Axios reads the `XSRF-TOKEN` cookie and sends the header on its own. The `X-CSRF-TOKEN` header,
with the value of `csrf_token()`, works too.

Before the first `POST`, make any `GET` request to a `web` route (the page that serves the SPA
does) so the cookie is set. Laravel's `/sanctum/csrf-cookie` route is not needed.

<a name="mobile-application-authentication"></a>
## Mobile Application Authentication

<a name="issuing-mobile-api-tokens"></a>
### Issuing Mobile API Tokens

A mobile application exchanges the user's email and password for a token at a route of your own.
Name each token after the device, so the user can tell their tokens apart:

```python
from venom import Hash, Route, ValidationException, ctx
from app.Models import User


@Route.post('/sanctum/token')
def issueToken(request: ctx.Request):
    request.validate({
        'email': 'required|email',
        'password': 'required',
        'device_name': 'required',
    })

    user = User.query().where('email', request.input('email')).first()

    if user is None or not Hash.check(request.input('password'), user.password):
        raise ValidationException.withMessages({'email': ['The provided credentials are incorrect.']})

    return {'token': user.createToken(request.input('device_name')).plainTextToken}
```

The app stores the token and sends it with every request:

```
Authorization: Bearer 3|k7Hd0Qm...
```

<a name="revoking-mobile-api-tokens"></a>
### Revoking Mobile API Tokens

Let users revoke a device from their account settings, by token id:

```python
@Route.delete('/tokens/{tokenId}').middleware('auth')
def revokeToken(request: ctx.Request, tokenId: str):
    request.user().tokens().where('id', tokenId).delete()
    return {'revoked': True}
```

And let the app log itself out by revoking the token it used:

```python
@Route.post('/logout').middleware('auth:api')
def logout(request: ctx.Request):
    request.user().currentAccessToken().delete()
    return {'message': 'Logged out.'}
```

<a name="testing"></a>
## Testing

The most faithful test creates a real token and sends it, with the test case's `withToken`:

```python
from venom import Hash
from venom.testing import RefreshDatabase, TestCase
from app.Models import User


class OrderApiTest(TestCase, RefreshDatabase):
    def test_a_token_lists_orders(this):
        user = User.create({'name': 'Ada', 'email': 'ada@example.com', 'password': Hash.make('secret')})
        token = user.createToken('test', ['orders:read']).plainTextToken

        this.withToken(token).getJson('/api/orders').assertOk()

    def test_a_token_without_the_ability_is_refused(this):
        user = User.create({'name': 'Ada', 'email': 'ada@example.com', 'password': Hash.make('secret')})
        token = user.createToken('test', ['orders:read']).plainTextToken

        this.withToken(token).postJson('/api/orders', {'product_id': 7}).assertForbidden()
```

`Sanctum.actingAs` gives a user object an in-memory token with the abilities you pass, without
touching the database. It suits unit tests of code that calls `tokenCan`:

```python
from venom import Sanctum

Sanctum.actingAs(user, ['orders:read'])

user.tokenCan('orders:read')     # True
user.tokenCan('orders:write')    # False
```

> [!NOTE]
> `Sanctum.actingAs` changes the user object you pass, not the user a later HTTP request loads.
> For HTTP tests, send a real token with `withToken`, or hand the user to the guard with the test
> case's `actingAs`: `this.actingAs(Sanctum.actingAs(user, ['orders:read']), 'api')`.
