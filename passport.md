# Passport

- [Introduction](#introduction)
    - [Passport or Sanctum?](#passport-or-sanctum)
- [Installation](#installation)
    - [The Signing Key](#the-signing-key)
    - [The Routes](#the-routes)
- [Configuration](#configuration)
    - [Token Lifetimes](#token-lifetimes)
- [Managing Clients](#managing-clients)
    - [The passport:client Command](#the-passport-client-command)
    - [Creating Clients in Code](#creating-clients-in-code)
    - [The Clients JSON API](#the-clients-json-api)
- [Authorization Code Grant](#authorization-code-grant)
    - [Requesting Tokens](#requesting-tokens)
    - [The Approval Page](#the-approval-page)
    - [Converting Authorization Codes to Access Tokens](#converting-authorization-codes-to-access-tokens)
- [Authorization Code Grant With PKCE](#authorization-code-grant-with-pkce)
- [Refreshing Tokens](#refreshing-tokens)
- [Revoking Tokens](#revoking-tokens)
- [Password Grant](#password-grant)
- [Client Credentials Grant](#client-credentials-grant)
- [Personal Access Tokens](#personal-access-tokens)
- [Protecting Routes](#protecting-routes)
- [Token Scopes](#token-scopes)
    - [Defining Scopes](#defining-scopes)
    - [Default Scope](#default-scope)
    - [Assigning Scopes to Tokens](#assigning-scopes-to-tokens)
    - [Checking Scopes](#checking-scopes)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Passport gives your Venom application a full OAuth 2.0 server, so other applications can ask
your users for permission to act on their behalf, the way "Sign in with GitHub" works for GitHub.
It follows Laravel Passport's shape: clients, the `/oauth/authorize` and `/oauth/token`
endpoints, scopes, `HasPassportTokens` (Laravel's `HasApiTokens` for Passport) and the
`scopes` middleware.

These grants are supported:

| Grant | For |
| --- | --- |
| Authorization code | Third-party web applications acting for a user |
| Authorization code with PKCE | Single page and mobile applications that cannot keep a secret |
| Refresh token | Swapping an expired access token for a new one |
| Password | Your own first-party clients (prefer the grants above) |
| Client credentials | Machine to machine access with no user |
| Personal access tokens | Tokens users create for themselves, created from code |

Access tokens are JSON Web Tokens signed with your application key. Each token's id is also
stored in the database, so any token can be revoked before it expires.

<a name="passport-or-sanctum"></a>
### Passport or Sanctum?

Before getting started, decide whether you need OAuth 2.0 at all. If third parties need to access
your users' data, use Passport. If you only need tokens for your own SPA or mobile app, or users
generating API keys for themselves, [Sanctum](/docs/{{version}}/sanctum) is simpler and is the
better choice.

<a name="installation"></a>
## Installation

Passport keeps its clients and tokens through VenomORM models. A Venom application has
VenomORM; using venom-auth on its own, install the `tokens` extra
(`pip install "venom-auth[tokens]"`).

Run `passport:install`. The first run writes the migration for the four OAuth tables and makes the
`api` guard in `config/auth.py` use the `passport` driver:

```shell
venom passport:install
venom migrate
```

Run it a second time, once the tables exist, to create two default clients: a personal access
client and a password grant client. The password client's secret is printed once:

```shell
venom passport:install

# Personal access client created: 1f0c...
# Password grant client created: 7a9e...
# Client secret (shown once): x8Qe...
```

Then replace `HasApiTokens` with `HasPassportTokens` on your user model:

```python
from venom import Authenticatable, HasPassportTokens, Notifiable
from venomorm import Model


class User(Model, Authenticatable, HasPassportTokens, Notifiable):
    fillable = ['name', 'email', 'password']
    hidden = ['password', 'remember_token']
```

> [!NOTE]
> Both mixins define `tokens`, `createToken` and `tokenCan`, so a model uses one or the other:
> `HasApiTokens` for Sanctum, `HasPassportTokens` for Passport.

The guard `passport:install` configures is:

```python
'guards': {
    'web': {'driver': 'session', 'provider': 'users'},
    'api': {'driver': 'passport', 'provider': 'users'},
},
```

To create the tables yourself, `Passport.blueprints()` returns each table's name and the callback
that adds its columns:

```python
from venom import Passport
from venomorm import Migration, Schema


class CreateOauthTables(Migration):
    def up(this):
        for tableName, blueprint in Passport.blueprints().items():
            with Schema.create(tableName) as table:
                blueprint(table)

    def down(this):
        for tableName in reversed(list(Passport.blueprints())):
            Schema.dropIfExists(tableName)
```

The tables are `oauth_clients`, `oauth_auth_codes`, `oauth_access_tokens` and
`oauth_refresh_tokens`.

<a name="the-signing-key"></a>
### The Signing Key

Laravel Passport generates an RSA key pair with `passport:keys`. Venom's Passport signs tokens
with HMAC-SHA256 using your application's `APP_KEY`, which it reads at boot, so there are no key
files to generate or deploy. Make sure the key is set:

```shell
venom key:generate
```

> [!WARNING]
> Changing `APP_KEY` invalidates every access and refresh token Passport has issued.

To sign with a different secret, give the guard a `key`, or call `Passport.useKey()` from a
service provider:

```python
'api': {'driver': 'passport', 'provider': 'users', 'key': env('PASSPORT_KEY')},
```

<a name="the-routes"></a>
### The Routes

Register Passport's HTTP endpoints by calling `Passport.routes()` in `routes/web.py`:

```python
from venom import Passport

Passport.routes()
```

That registers these routes, named with a `passport.` prefix:

| Method | URI | Name | What it does |
| --- | --- | --- | --- |
| POST | `/oauth/token` | `passport.token` | Issues tokens for every grant (no CSRF check) |
| GET | `/oauth/scopes` | `passport.scopes` | Lists the scopes you defined |
| GET | `/oauth/authorize` | `passport.authorizations.authorize` | Shows the approval page |
| POST | `/oauth/authorize` | `passport.authorizations.approve` | Approves the request |
| DELETE | `/oauth/authorize` | `passport.authorizations.deny` | Denies the request |
| GET | `/oauth/tokens` | `passport.tokens.index` | The user's active tokens |
| DELETE | `/oauth/tokens/{tokenId}` | `passport.tokens.destroy` | Revokes one of them |
| GET | `/oauth/clients` | `passport.clients.index` | The user's clients |
| POST | `/oauth/clients` | `passport.clients.store` | Creates a client |
| DELETE | `/oauth/clients/{clientId}` | `passport.clients.destroy` | Revokes a client |
| POST | `/oauth/personal-access-tokens` | `passport.personal.tokens.store` | Creates a personal access token |

Every route except `/oauth/token` and `/oauth/scopes` requires a logged in user. `Passport.routes`
takes the prefix, the middleware group and the authentication middleware as keyword arguments:

```python
Passport.routes(prefix='oauth', middleware='web', authMiddleware='auth')
```

<a name="configuration"></a>
## Configuration

Passport is configured with class methods on `Passport`, called from the `boot` method of your
`AppServiceProvider`, as in Laravel:

```python
from venom import Passport, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Passport.tokensCan({
            'orders:read': 'See your orders',
            'orders:write': 'Place orders for you',
        })
        Passport.setDefaultScope(['orders:read'])
        Passport.tokensExpireInMinutes(60 * 24 * 15)
```

<a name="token-lifetimes"></a>
### Token Lifetimes

By default access tokens and refresh tokens last a year and authorization codes ten minutes. Each
lifetime is set in minutes:

```python
Passport.tokensExpireInMinutes(60 * 24 * 15)            # access tokens: 15 days
Passport.refreshTokensExpireInMinutes(60 * 24 * 30)     # refresh tokens: 30 days
Passport.authorizationCodesExpireInMinutes(5)           # authorization codes: 5 minutes
```

> [!NOTE]
> Laravel takes `DateInterval` objects; Venom takes minutes. Personal access tokens use the
> access token lifetime.

<a name="managing-clients"></a>
## Managing Clients

Every application that wants tokens from yours is a "client", with an id, usually a secret, and
the redirect URIs it is allowed to send users back to.

<a name="the-passport-client-command"></a>
### The passport:client Command

The simplest way to create a client is the `passport:client` command. It asks for the name and
redirect URI, or takes them as options:

```shell
venom passport:client --name="Acme Dashboard" --redirect=https://acme.test/callback
```

It prints the client id and the secret. Only a hash of the secret is stored, so copy it now.

| Option | Meaning |
| --- | --- |
| `--name=` | The client's name, shown on the approval page |
| `--redirect=` | Allowed redirect URIs, comma separated |
| `--user=` | The id of the user who owns the client |
| `--public` | A public client: no secret, PKCE required |
| `--personal` | A personal access client |
| `--password` | A password grant client |

```shell
# A single page application
venom passport:client --public --name="Acme SPA" --redirect=https://spa.acme.test/callback

# Several redirect URIs
venom passport:client --name="Acme" --redirect=https://acme.test/callback,https://staging.acme.test/callback
```

<a name="creating-clients-in-code"></a>
### Creating Clients in Code

`ClientRepository` creates clients from your own code. `create` returns the client and its plain
secret (`None` for a public client):

```python
from venom_auth.passport import ClientRepository

clients = ClientRepository()

client, secret = clients.create(user.id, 'Acme Dashboard', 'https://acme.test/callback')

# Several redirect URIs...
client, secret = clients.create(user.id, 'Acme', ['https://acme.test/callback', 'https://staging.acme.test/callback'])

# A public client for a SPA or mobile app...
client, secret = clients.create(user.id, 'Acme SPA', 'https://spa.acme.test/callback', confidential=False)

# A client limited to certain grants...
client, secret = clients.create(None, 'Nightly Export', 'http://localhost', grantTypes=['client_credentials'])
```

`create` also takes `provider` (the user provider the client's users come from), `personalAccess`
and `password`. `createPersonalAccessClient(userId, name, redirect)` and
`createPasswordGrantClient(userId, name, redirect)` are shortcuts.

A client is an `OAuthClient` model:

```python
client.id                   # a UUID
client.name
client.redirectUris()       # ['https://acme.test/callback']
client.confidential()       # True when it has a secret
client.allows('password')   # whether the client may use a grant
```

Revoke a client, and every access token issued to it, with `revoke`:

```python
ClientRepository().revoke(client.id)
```

A user's own clients are on their model: `user.clients().get()`.

<a name="the-clients-json-api"></a>
### The Clients JSON API

`Passport.routes()` also registers a small JSON API so your users can manage their clients from
a page of your application. Each route acts for the logged in user:

```shell
GET    /oauth/clients               # the user's active clients
POST   /oauth/clients               # name, redirect, and public=1 for a public client
DELETE /oauth/clients/{clientId}    # revoke one
```

`POST /oauth/clients` answers `201` with the client and, once, its `secret`. Like every route in
the `web` group, it needs the CSRF token.

<a name="authorization-code-grant"></a>
## Authorization Code Grant

The authorization code grant is the OAuth 2.0 flow most developers know. The third-party
application (the consumer) sends the user to your application, the user approves, and your
application sends the user back with a code the consumer exchanges for an access token.

<a name="requesting-tokens"></a>
### Requesting Tokens

<a name="redirecting-for-authorization"></a>
#### Redirecting for Authorization

The consumer redirects the user to your `/oauth/authorize` route with its client id, a redirect
URI, the scopes it wants, and a random `state` it keeps to compare later. Here is a consumer
written with Venom:

```python
import secrets
from urllib.parse import urlencode

from venom import Route, ctx, redirect


@Route.get('/redirect')
def redirectToProvider(request: ctx.Request):
    state = secrets.token_urlsafe(40)
    request.session().put('state', state)

    query = urlencode({
        'client_id': 'client-id',
        'redirect_uri': 'https://third-party-app.com/callback',
        'response_type': 'code',
        'scope': 'orders:read',
        'state': state,
    })

    return redirect(f'https://passport-app.test/oauth/authorize?{query}')
```

`redirect_uri` must be one of the client's registered URIs. When it is left out, the first one is
used. `scope` is a space (or comma) separated list; leave it out to get the
[default scope](#default-scope).

<a name="the-approval-page"></a>
### The Approval Page

Your application checks the request and, when the user is logged in (the route has the `auth`
middleware), shows an approval page naming the client and the scopes it asked for. The user
approves (`POST /oauth/authorize`) or denies (`DELETE /oauth/authorize`).

Venom has a plain built-in page. To use your own, create the view
`resources/views/vendor/passport/authorize.fang.html`. It receives:

| Variable | What it is |
| --- | --- |
| `$client` | The `OAuthClient` asking for access |
| `$scopes` | A list of `{'id': ..., 'description': ...}` for the scopes requested |
| `$request` | The request |
| `$authToken` | The CSRF token for the two forms |

```fang
<h1>Authorization request</h1>
<p><strong>{{ $client.name }}</strong> is requesting permission to access your account.</p>

@if ($scopes)
    <p>This application will be able to:</p>
    <ul>
        @foreach ($scopes as $scope)
            <li>{{ $scope['description'] }}</li>
        @endforeach
    </ul>
@endif

<form method="post" action="/oauth/authorize">
    <input type="hidden" name="_token" value="{{ $authToken }}">
    <button type="submit">Authorize</button>
</form>

<form method="post" action="/oauth/authorize">
    <input type="hidden" name="_token" value="{{ $authToken }}">
    <input type="hidden" name="_method" value="DELETE">
    <button type="submit">Cancel</button>
</form>
```

The details of the request are kept in the session between the page and the form post. On
approval the user is sent to the redirect URI with `code` and `state`; on denial with
`error=access_denied` and `state`.

<a name="converting-authorization-codes-to-access-tokens"></a>
### Converting Authorization Codes to Access Tokens

The consumer's callback first checks that `state` matches the value it stored, then posts the
code to your `/oauth/token` endpoint:

```python
from venom import Http, Route, abort, ctx


@Route.get('/callback')
def callback(request: ctx.Request):
    state = request.session().pull('state')

    if not state or state != request.query('state'):
        abort(400, 'Invalid state value.')

    response = Http.asForm().post('https://passport-app.test/oauth/token', {
        'grant_type': 'authorization_code',
        'client_id': 'client-id',
        'client_secret': 'client-secret',
        'redirect_uri': 'https://third-party-app.com/callback',
        'code': request.query('code'),
    })

    return response.json()
```

The answer is JSON with the token type, the lifetime in seconds, the access token and a refresh
token:

```json
{
    "token_type": "Bearer",
    "expires_in": 31536000,
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

A code works once and expires after ten minutes. The client may send its id and secret in the
form, as above, or in an HTTP Basic `Authorization` header. Errors use the OAuth 2.0 format,
for example `{"error": "invalid_grant", "error_description": "The authorization code is invalid."}`
with status `400`, or `401` for `invalid_client`.

<a name="authorization-code-grant-with-pkce"></a>
## Authorization Code Grant With PKCE

A SPA or a mobile app cannot keep a client secret. It uses a public client (created with
`--public`) and PKCE ("Proof Key for Code Exchange") instead: it makes a random "code verifier",
sends a hash of it with the authorization request, and sends the verifier itself when it exchanges
the code. Your application refuses a public client's authorization request without a
`code_challenge`.

```python
import base64
import hashlib
import secrets
from urllib.parse import urlencode

verifier = secrets.token_urlsafe(64)
challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip('=')

query = urlencode({
    'client_id': 'public-client-id',
    'redirect_uri': 'https://spa.acme.test/callback',
    'response_type': 'code',
    'scope': 'orders:read',
    'state': state,
    'code_challenge': challenge,
    'code_challenge_method': 'S256',
})
```

Then exchange the code with the verifier and no secret:

```python
response = Http.asForm().post('https://passport-app.test/oauth/token', {
    'grant_type': 'authorization_code',
    'client_id': 'public-client-id',
    'redirect_uri': 'https://spa.acme.test/callback',
    'code_verifier': verifier,
    'code': code,
})
```

`code_challenge_method` may be `S256` or `plain`. `venom_auth.passport.pkceChallenge(verifier)`
computes the S256 challenge, if your consumer is Python.

<a name="refreshing-tokens"></a>
## Refreshing Tokens

The authorization code and password grants return a refresh token. Swap it for a new access
token at the same endpoint:

```python
response = Http.asForm().post('https://passport-app.test/oauth/token', {
    'grant_type': 'refresh_token',
    'refresh_token': 'the-refresh-token',
    'client_id': 'client-id',
    'client_secret': 'client-secret',
    'scope': '',
})
```

The old access token and refresh token are revoked. The new token has the same scopes, or fewer
when you name them in `scope`; a refreshed token can never gain scopes.

<a name="revoking-tokens"></a>
## Revoking Tokens

Revoke an access token, and its refresh tokens, by id:

```python
from venom import Passport

Passport.server().revokeToken(tokenId)
```

Or call `revoke()` on the token model:

```python
for token in user.tokens().where('client_id', client.id).get():
    token.revoke()
```

Users can see and revoke their own tokens through the JSON routes `GET /oauth/tokens` and
`DELETE /oauth/tokens/{tokenId}`.

<a name="password-grant"></a>
## Password Grant

> [!WARNING]
> The OAuth 2.0 working group advises against the password grant, and Laravel no longer
> recommends it. Prefer the authorization code grant with PKCE.

The password grant lets your own first-party clients, such as a mobile app, exchange a user's
email and password for tokens. It needs a password grant client: `passport:install` creates one,
or run `venom passport:client --password`.

```python
response = Http.asForm().post('https://passport-app.test/oauth/token', {
    'grant_type': 'password',
    'client_id': 'client-id',
    'client_secret': 'client-secret',
    'username': 'ada@example.com',
    'password': 'my-password',
    'scope': 'orders:read',
})
```

The user is looked up by `email`. A client that identifies users by another column sends
`username_field`, such as `'username_field': 'username'`.

<a name="client-credentials-grant"></a>
## Client Credentials Grant

The client credentials grant is for machine to machine access, such as a nightly job calling
your API. Create a confidential client (optionally limited to the grant), then ask for a token
with its id and secret:

```shell
venom passport:client --name="Nightly Export" --redirect=http://localhost
```

```python
response = Http.asForm().post('https://passport-app.test/oauth/token', {
    'grant_type': 'client_credentials',
    'client_id': 'client-id',
    'client_secret': 'client-secret',
    'scope': 'orders:read',
})
```

No refresh token is issued. Because the token belongs to no user, `auth:api` turns it away, as
Laravel's user guards do. Laravel offers a `client` middleware for these routes; Venom does not
yet, so write a small one with the guard's `token()` and `tokenCan()` methods:

```python
from venom import Auth, Middleware
from venom_auth import AuthenticationException, AuthorizationException


class CheckClientCredentials(Middleware):
    def handle(this, request, next, *scopes):
        guard = Auth.guard('api')
        if guard.token() is None:
            raise AuthenticationException()
        for scope in scopes:
            if not guard.tokenCan(scope):
                raise AuthorizationException(f'The token is missing the scope {scope}.')
        return next(request)
```

```python
Route.get('/exports', [ExportController, 'index']).middleware(CheckClientCredentials)
```

`Auth.guard('api').client()` returns the `OAuthClient` the token was issued to.

<a name="personal-access-tokens"></a>
## Personal Access Tokens

Users may want to issue tokens to themselves, for scripts or experiments, without going through
the authorization flow. A `HasPassportTokens` model creates one with `createToken`:

```python
# Creating a token without scopes...
token = user.createToken('Token Name').accessToken

# Creating a token with scopes...
token = user.createToken('My Token', ['orders:write']).accessToken
```

`createToken` returns a result whose `accessToken` is the token string to hand out, and whose
`token` is the stored `OAuthAccessToken`:

```python
result = user.createToken('CLI')

result.accessToken      # the JWT
result.token.id         # the stored row, for revoking later
str(result)             # the same as result.accessToken
```

Personal access tokens are issued by the personal access client, which `passport:install`
creates (and which Venom creates itself the first time it is needed). They have no refresh
token. Without scopes, a personal access token gets `['*']`.

Your users can also create them through `POST /oauth/personal-access-tokens`, with a `name` and
optional `scopes`.

<a name="protecting-routes"></a>
## Protecting Routes

Protect routes with the `auth` middleware naming the Passport guard:

```python
from venom import Route, ctx


@Route.get('/user').middleware('auth:api')
def currentUser(request: ctx.Request):
    return request.user().toDict()
```

Clients send the access token as a bearer token:

```shell
curl https://passport-app.test/api/user -H "Accept: application/json" -H "Authorization: Bearer eyJhbGciOi..."
```

The guard checks the token's signature, that it has not expired and that it has not been revoked,
then loads the user from its `sub` claim.

<a name="token-scopes"></a>
## Token Scopes

Scopes let a client ask for only the permissions it needs. A billing tool might ask to read
orders but not to place them.

<a name="defining-scopes"></a>
### Defining Scopes

Define your scopes with `Passport.tokensCan`, in the `boot` method of your `AppServiceProvider`.
The descriptions are shown on the approval page:

```python
Passport.tokensCan({
    'user:read': 'Retrieve the user info',
    'orders:create': 'Place orders',
    'orders:read:status': 'Check order status',
})
```

A token request naming a scope you did not define fails with `invalid_scope`. `Passport.hasScope('orders:create')`
and `Passport.scopeIds()` read the list back, and `GET /oauth/scopes` serves it as JSON.

<a name="default-scope"></a>
### Default Scope

When a client asks for no scopes, the token gets the default scopes:

```python
Passport.setDefaultScope(['user:read', 'orders:read:status'])
```

<a name="assigning-scopes-to-tokens"></a>
### Assigning Scopes to Tokens

Clients name scopes in the `scope` parameter of the authorization request or the token request,
separated by spaces:

```python
query = urlencode({
    'client_id': 'client-id',
    'redirect_uri': 'https://third-party-app.com/callback',
    'response_type': 'code',
    'scope': 'user:read orders:create',
})
```

Personal access tokens take them as a list: `user.createToken('Token Name', ['orders:create'])`.

<a name="checking-scopes"></a>
### Checking Scopes

Two middleware check scopes. `scopes` requires every scope listed:

```python
Route.get('/orders', [OrderController, 'index']).middleware('auth:api', 'scopes:orders:read:status,orders:create')
```

`scope` requires at least one of them:

```python
Route.get('/orders', [OrderController, 'index']).middleware('auth:api', 'scope:orders:read:status,orders:create')
```

A token without them gets a `403`.

Inside a request, ask the user or the guard:

```python
if request.user().tokenCan('orders:create'):
    # ...
    pass

Auth.guard('api').tokenCan('orders:create')
request.user().token().scopes          # the token's scopes
```

<a name="testing"></a>
## Testing

The surest test goes through the real server: create a personal access token and send it.

```python
from venom import Hash
from venom.testing import RefreshDatabase, TestCase
from app.Models import User


class OrderApiTest(TestCase, RefreshDatabase):
    def test_orders_need_the_scope(this):
        user = User.create({'name': 'Ada', 'email': 'ada@example.com', 'password': Hash.make('secret')})
        token = user.createToken('test', ['orders:read:status']).accessToken

        this.withToken(token).getJson('/api/orders').assertOk()
```

`Passport.actingAs(user, scopes)` gives a user object an in-memory token with those scopes, so
code that calls `tokenCan` can be unit tested without the database:

```python
from venom import Passport

Passport.actingAs(user, ['orders:create'])

user.tokenCan('orders:create')    # True
```

Like `Sanctum.actingAs`, it changes the object you pass, not the user a later HTTP request loads.
