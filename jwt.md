# JWT Authentication

- [Introduction](#introduction)
    - [JWT or Sanctum?](#jwt-or-sanctum)
- [Configuration](#configuration)
    - [Generating a Secret](#generating-a-secret)
    - [Guard Options](#guard-options)
- [Issuing Tokens](#issuing-tokens)
    - [Logging In With Credentials](#logging-in-with-credentials)
    - [Tokens for a User](#tokens-for-a-user)
    - [Custom Claims](#custom-claims)
- [Authenticating Requests](#authenticating-requests)
    - [Sending the Token](#sending-the-token)
    - [Protecting Routes](#protecting-routes)
    - [Reading the Token](#reading-the-token)
- [Refreshing Tokens](#refreshing-tokens)
- [Logging Out and Invalidating Tokens](#logging-out-and-invalidating-tokens)
    - [The Blacklist](#the-blacklist)
- [Asymmetric Keys](#asymmetric-keys)
- [Working With JWTs Directly](#working-with-jwts-directly)
    - [Encoding and Decoding](#encoding-and-decoding)
    - [Key Sets](#key-sets)
- [Events](#events)

<a name="introduction"></a>
## Introduction

The `jwt` guard authenticates API requests with JSON Web Tokens that your application issues for
its own users. It plays the part the `tymon/jwt-auth` package plays for Laravel, with the same
method names: `attempt` returns a token, `user` reads it from the request, `refresh` swaps it for a
new one and `logout` invalidates it.

A JWT carries its own claims (who the user is, when it expires) and a signature. The server checks
the signature instead of looking the token up, so tokens are stateless: nothing is stored when one
is issued.

Signing and verifying with HMAC (`HS256`, `HS384`, `HS512`) uses only Python's standard library.
RSA and elliptic curve keys are covered under [asymmetric keys](#asymmetric-keys).

<a name="jwt-or-sanctum"></a>
### JWT or Sanctum?

[Sanctum](/docs/{{version}}/sanctum) tokens are stored in the database, so each one can be listed,
named and revoked on its own. JWTs need no table and suit APIs spread over several services that
share a key, at the price of being harder to revoke one by one. If you are unsure, start with
Sanctum.

<a name="configuration"></a>
## Configuration

Add a guard with the `jwt` driver to `config/auth.py`:

```python
from venom import env

config = {
    'defaults': {'guard': 'web', 'passwords': 'users'},

    'guards': {
        'web': {'driver': 'session', 'provider': 'users'},
        'api': {
            'driver': 'jwt',
            'provider': 'users',
            'secret': env('JWT_SECRET'),
            'ttl': 60,
            'refresh_ttl': 20160,
        },
    },

    'providers': {
        'users': {'driver': 'model', 'model': 'app.Models.User'},
    },
}
```

The guard needs a `secret` (or a `public_key`, see [asymmetric keys](#asymmetric-keys)) and
raises a `ValueError` naming the guard when it has neither.

<a name="generating-a-secret"></a>
### Generating a Secret

The secret should be long and random. `key:generate --show` prints a fresh 32 byte key without
touching your `.env`, which you can paste in:

```shell
venom key:generate --show
```

```ini
JWT_SECRET=base64:9Gq1Yt...
```

> [!WARNING]
> Anyone who knows the secret can mint tokens for any user. Keep it out of version control, and
> do not reuse `APP_KEY` for it.

<a name="guard-options"></a>
### Guard Options

| Key | Meaning | Default |
| --- | --- | --- |
| `provider` | The user provider tokens are resolved against | |
| `secret` | The HMAC secret, or the private key PEM for `RS*` and `ES*` | |
| `algorithm` | `HS256`, `HS384`, `HS512`, `RS256`, `RS384`, `RS512`, `ES256`, `ES384` or `ES512` | `HS256` |
| `public_key` | The public key for `RS*` and `ES*` tokens | the `secret` |
| `ttl` | Minutes a token is valid | `60` |
| `refresh_ttl` | Minutes after issue during which a token may be refreshed | `20160` (two weeks) |
| `issuer` | Written to and required in the `iss` claim | none |
| `audience` | Written to and required in the `aud` claim | none |
| `leeway` | Seconds of clock skew allowed when checking `exp` and `nbf` | `0` |
| `claims` | A callable receiving the user and returning extra claims for every token | none |
| `blacklist_table` | A table for invalidated tokens (see [the blacklist](#the-blacklist)) | none |
| `connection` | The database connection for `blacklist_table` | the default |
| `blacklist` | A blacklist object of your own | an in-memory blacklist |

Only the algorithm named in `algorithm` is accepted when a token is read. A token signed with any
other algorithm, including `none`, is rejected.

<a name="issuing-tokens"></a>
## Issuing Tokens

<a name="logging-in-with-credentials"></a>
### Logging In With Credentials

`attempt` on a `jwt` guard checks the credentials like the session guard does, but instead of
starting a session it returns a token, or `False`:

```python
from venom import Auth, Route, ctx, response


@Route.post('/login')
def login(request: ctx.Request):
    credentials = request.validate({'email': 'required|email', 'password': 'required'})

    token = Auth.guard('api').attempt(credentials)

    if not token:
        return response().json({'error': 'Unauthorized'}, 401)

    return respondWithToken(token)


def respondWithToken(token):
    return {
        'access_token': token,
        'token_type': 'bearer',
        'expires_in': Auth.guard('api').factory()['ttl'] * 60,
    }
```

Put the route in `routes/api.py` and it answers `POST /api/login`. `factory()` returns the guard's
`ttl`, `refresh_ttl` and `algorithm`.

As with the session guard, extra keys in the credentials become conditions, and an outdated
password hash is rehashed after a successful attempt:

```python
token = Auth.guard('api').attempt({'email': email, 'password': password, 'active': True})
```

<a name="tokens-for-a-user"></a>
### Tokens for a User

To issue a token for a user you already have, such as one who has just registered, use
`fromUser`, or `login`, which also makes them the guard's current user:

```python
guard = Auth.guard('api')

token = guard.fromUser(user)

token = guard.login(user)
```

`tokenById` issues a token for a primary key, and returns `False` when there is no such user:

```python
token = Auth.guard('api').tokenById(1)
```

Each token carries `sub` (the user's identifier), `iat`, `nbf`, `exp` and a unique `jti`, plus
`iss` and `aud` when the guard sets them.

`issue` is the lowest level: a token for any subject, with optional claims and a lifetime in
minutes:

```python
token = Auth.guard('api').issue('service:reports', {'role': 'reporter'}, ttl=5)
```

<a name="custom-claims"></a>
### Custom Claims

Add claims to one token with `claims` before issuing it:

```python
token = Auth.guard('api').claims({'role': 'admin', 'tenant': 'acme'}).fromUser(user)
```

Or pass them as the second argument of `fromUser`:

```python
token = Auth.guard('api').fromUser(user, {'role': user.role})
```

To add claims to every token the guard issues, give the guard a `claims` callable in
`config/auth.py`. It receives the user:

```python
'api': {
    'driver': 'jwt',
    'provider': 'users',
    'secret': env('JWT_SECRET'),
    'claims': lambda user: {'email': user.email, 'role': user.role},
},
```

> [!NOTE]
> A JWT is signed, not encrypted: anyone holding the token can read its claims. Never put a
> secret in one.

<a name="authenticating-requests"></a>
## Authenticating Requests

<a name="sending-the-token"></a>
### Sending the Token

Clients send the token in the `Authorization` header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

When there is no header, the guard reads a `token` query string parameter or form field:

```
https://example.com/api/export?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

<a name="protecting-routes"></a>
### Protecting Routes

Protect routes with the `auth` middleware naming the guard:

```python
from venom import Route, ctx

with Route.middleware('auth:api').group():
    Route.get('/me', lambda request: request.user().toDict())
    Route.apiResource('orders', OrderController)
```

A request with a missing, malformed, expired, tampered or invalidated token is a guest, so it gets
`401` and `{"message": "Unauthenticated."}`.

<a name="reading-the-token"></a>
### Reading the Token

Inside a request, the guard gives you the user and the token's claims:

```python
guard = Auth.guard('api')

guard.user()            # the user named by the token's sub claim
guard.id()
guard.check()
guard.payload()         # {'sub': '1', 'iat': ..., 'exp': ..., 'jti': ..., 'prv': ..., 'role': 'admin'}
guard.getToken()        # the raw token string
```

`sub` is the user's key as a string, as the standard asks. `prv` names the kind of user the token was issued for: a guard whose provider uses another model refuses it, even when both share a secret.

To authenticate with a token you got some other way, such as from a WebSocket message, set it:

```python
user = Auth.guard('api').setToken(token).user()
```

`once` checks credentials and sets the user for this request without issuing a token:

```python
if Auth.guard('api').once({'email': email, 'password': password}):
    pass
```

<a name="refreshing-tokens"></a>
## Refreshing Tokens

`refresh` swaps the request's token for a new one with the same subject and custom claims. The old
token is invalidated:

```python
from venom import Auth, Route


@Route.post('/refresh')
def refresh():
    return respondWithToken(Auth.guard('api').refresh())
```

A token can be refreshed even after it has expired, until `refresh_ttl` minutes after it was first
issued. After that, `refresh` raises `TokenException` ("The token can no longer be refreshed.") and
the user has to log in again. Pass `forceForever=True` to ignore the refresh window.

The refresh route must not use `auth:api`: an expired token would be turned away before it could
be refreshed. Catch the exception instead:

```python
from venom import response
from venom_auth import TokenException


@Route.post('/refresh')
def refresh():
    try:
        return respondWithToken(Auth.guard('api').refresh())
    except TokenException as refused:
        return response().json({'error': str(refused)}, 401)
```

> [!NOTE]
> A `TokenException` that reaches Venom's exception handler becomes a `401` response on its own,
> so the `try` is only needed for a custom body.

<a name="logging-out-and-invalidating-tokens"></a>
## Logging Out and Invalidating Tokens

`logout` invalidates the request's token, so it cannot be used again even though it has not
expired:

```python
@Route.post('/logout').middleware('auth:api')
def logout():
    Auth.guard('api').logout()
    return {'message': 'Successfully logged out'}
```

`invalidate` blacklists the current token without forgetting the user for the rest of the request.
It also takes a token's claims, to invalidate a token other than the current one:

```python
guard = Auth.guard('api')
guard.invalidate()
guard.invalidate(guard.decode(otherToken))
```

<a name="the-blacklist"></a>
### The Blacklist

Invalidated tokens are remembered by their `jti` until they would have expired. By default the
list is kept in memory, per guard, in the running process.

> [!WARNING]
> The in-memory blacklist is forgotten when the server restarts and is not shared between worker
> processes. In production, keep it in a table with `blacklist_table`.

Create the table with a migration. It needs a `jti` string and an integer `expires_at`:

```python
from venomorm import Migration, Schema


class CreateJwtBlacklistTable(Migration):
    def up(this):
        with Schema.create('jwt_blacklist') as table:
            table.string('jti').primary()
            table.integer('expires_at')

    def down(this):
        Schema.dropIfExists('jwt_blacklist')
```

Then name it in the guard:

```python
'api': {
    'driver': 'jwt',
    'provider': 'users',
    'secret': env('JWT_SECRET'),
    'blacklist_table': 'jwt_blacklist',
},
```

Expired rows are deleted each time a token is added.

For another store, such as Redis, give the guard an object with `add(jti, expiresAt)` and
`has(jti)` as `blacklist`:

```python
from venom_auth.jwt import Blacklist


class CacheBlacklist(Blacklist):
    def add(this, jti, expiresAt):
        ...

    def has(this, jti):
        ...
```

<a name="asymmetric-keys"></a>
## Asymmetric Keys

With an RSA or elliptic curve key pair, the private key signs tokens and the public key verifies
them, so services that only read tokens never hold the signing key. Set the algorithm, the private
key as `secret` and the public key as `public_key`:

```python
'api': {
    'driver': 'jwt',
    'provider': 'users',
    'algorithm': 'RS256',
    'secret': env('JWT_PRIVATE_KEY'),
    'public_key': env('JWT_PUBLIC_KEY'),
},
```

Keys are PEM strings. Verifying `RS256`, `RS384` and `RS512` uses only the standard library.
Signing with RSA, and signing or verifying `ES256`, `ES384` and `ES512`, needs the `cryptography`
package:

```shell
pip install "venom-auth[rsa]"
```

A service that only verifies tokens can configure the guard with `public_key` alone. It will
authenticate requests but cannot issue tokens.

<a name="working-with-jwts-directly"></a>
## Working With JWTs Directly

<a name="encoding-and-decoding"></a>
### Encoding and Decoding

The `jwt` module under the guard is there when you need the primitives, for example to sign a
short-lived download link:

```python
import time

from venom_auth import TokenException, jwt

token = jwt.encode({'sub': 42, 'file': 'report.pdf', 'exp': time.time() + 300}, 'secret')

try:
    claims = jwt.decode(token, 'secret')
except TokenException as refused:
    print(refused)    # "The token has expired.", "The token signature is invalid.", ...
```

`encode(payload, key, algorithm='HS256', headers=None)` signs a payload; `headers` adds fields
such as `kid` to the header.

`decode` checks the signature, `exp` and `nbf`, and optionally the issuer and audience, raising
`TokenException` for any failure:

```python
claims = jwt.decode(
    token,
    publicKey,
    algorithms=['RS256'],
    audience='https://api.example.com',
    issuer='https://auth.example.com',
    leeway=30,
)
```

`audience` may be a string or a list; the token must name at least one of them. Pass
`options={'verify_iat': True}` to also reject tokens issued in the future, or
`options={'verify_exp': False}` to read an expired token.

Two helpers read a token without verifying it, which is only safe for routing decisions, never
for trust:

```python
jwt.header(token)        # {'alg': 'HS256', 'typ': 'JWT'}
jwt.unverified(token)    # the claims
```

<a name="key-sets"></a>
### Key Sets

`jwt.Jwks` is a JSON Web Key Set, for tokens signed by someone else. Give it a URL and it fetches,
caches (an hour by default) and refreshes the keys when it meets a key id it does not know:

```python
from venom_auth import jwt

keys = jwt.Jwks('https://auth.example.com/.well-known/jwks.json')

claims = jwt.decode(token, jwks=keys, audience='my-api', issuer='https://auth.example.com/')
```

Or give it the keys directly: `jwt.Jwks(keys=[{'kty': 'RSA', 'kid': 'k1', 'n': ..., 'e': ...}])`.
The [hosted authentication](/docs/{{version}}/hosted-auth) guards are built on it.

<a name="events"></a>
## Events

The `jwt` guard fires the same [authentication events](/docs/{{version}}/authentication#events) as
the session guard: `attempting` and `failed` around `attempt`, `login` when a token is issued for
a user, `authenticated` when a request's token is resolved, and `logout`.

```python
Auth.listen('login', lambda user, remember: Log.info(f'Token issued to {user.email}'))
```
