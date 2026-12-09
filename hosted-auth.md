# Hosted Authentication

- [Introduction](#introduction)
    - [Two Ways to Use a Service](#two-ways-to-use-a-service)
- [How the Guards Work](#how-the-guards-work)
    - [Finding Your User](#finding-your-user)
    - [Users Without a Table](#users-without-a-table)
    - [Resolving Users Yourself](#resolving-users-yourself)
    - [Signing Keys](#signing-keys)
- [WorkOS](#workos)
    - [The WorkOS Guard](#the-workos-guard)
    - [AuthKit Login](#authkit-login)
    - [Enterprise SSO](#enterprise-sso)
    - [The WorkOS Client](#the-workos-client)
- [Auth0](#auth0)
    - [The Auth0 Guard](#the-auth0-guard)
    - [Universal Login](#universal-login)
    - [The Management API](#the-management-api)
- [Clerk](#clerk)
- [Firebase Authentication](#firebase-authentication)
- [Supabase Auth](#supabase-auth)
- [Okta, Keycloak and Amazon Cognito](#okta-keycloak-and-amazon-cognito)
- [Any OpenID Connect Issuer](#any-openid-connect-issuer)
    - [The OIDC Client](#the-oidc-client)
- [Any JWKS](#any-jwks)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Many applications hand login to a hosted identity service: WorkOS for enterprise SSO, Auth0,
Clerk, Firebase Authentication or Supabase Auth. Venom works with each of them out of the box,
plus Okta, Keycloak, Amazon Cognito, any OpenID Connect issuer and any JSON Web Key Set.

Laravel has no first-party package for this, so there is no Laravel page to compare with. The
pieces follow Venom's usual shape: each service is a guard driver in `config/auth.py`, and a
class you can call for the rest of the vendor's API.

| Driver | Service | Class |
| --- | --- | --- |
| `workos` | WorkOS AuthKit and SSO | `WorkOS` |
| `auth0` | Auth0 | `Auth0` |
| `clerk` | Clerk | `Clerk` |
| `firebase` | Firebase Authentication | `Firebase` |
| `supabase` | Supabase Auth | `Supabase` |
| `okta` | Okta | `Okta` |
| `keycloak` | Keycloak | `Keycloak` |
| `cognito` | Amazon Cognito user pools | `Cognito` |
| `oidc` | Any OpenID Connect issuer | `GenericOidc` |
| `jwks` | Any issuer with a published key set | (none) |

Every class is importable from `venom_auth`:

```python
from venom_auth import Auth0, Clerk, Cognito, Firebase, GenericOidc, Keycloak, Okta, Supabase, WorkOS
```

Verifying tokens needs nothing installed: RS256 signatures are checked with Python's standard
library. Services that sign with elliptic curve keys (ES256) need `pip install "venom-auth[rsa]"`.

<a name="two-ways-to-use-a-service"></a>
### Two Ways to Use a Service

There are two common setups, and Venom supports both.

**Your API receives the service's tokens.** A frontend logs the user in with the vendor's SDK and
calls your Venom API with the token it got. Configure a guard with the service's driver and
protect the routes with `auth:api`. This is most of this page.

**Your Venom app runs the login.** The browser is sent to the vendor's hosted login page and
comes back to your app with a code. You exchange the code with the service class, find or create
the user, and log them into the ordinary `web` session with `Auth.login`. The
[AuthKit](#authkit-login) and [Universal Login](#universal-login) sections show this.

<a name="how-the-guards-work"></a>
## How the Guards Work

Each hosted service guard reads a bearer token from the `Authorization` header (Clerk also reads
its session cookie), verifies its signature against the service's published keys, checks the
issuer, the audience and the expiry, and then turns the token's claims into a user.

```python
'guards': {
    'web': {'driver': 'session', 'provider': 'users'},
    'api': {
        'driver': 'auth0',
        'domain': env('AUTH0_DOMAIN'),
        'client_id': env('AUTH0_CLIENT_ID'),
        'audience': env('AUTH0_AUDIENCE'),
        'provider': 'users',
        'column': 'auth0_id',
    },
},
```

```python
from venom import Route, ctx


@Route.get('/me').middleware('auth:api')
def me(request: ctx.Request):
    return request.user().toDict()
```

A request without a token, or with one that fails any check, is a guest: `auth:api` answers
`401`. Clock skew of up to 60 seconds is allowed when checking expiry.

<a name="finding-your-user"></a>
### Finding Your User

With a `provider`, the guard looks your user up by a column holding the service's user id (the
token's `sub` claim). Add that column to your users table:

```python
with Schema.table('users') as table:
    table.string('auth0_id').nullable().unique()
```

Each driver has a default column, which `column` overrides:

| Driver | Default column |
| --- | --- |
| `workos` | `workos_id` |
| `clerk` | `clerk_id` |
| `firebase` | `firebase_uid` |
| `supabase` | `supabase_id` |
| `cognito` | `cognito_sub` |
| `auth0`, `okta`, `keycloak`, `oidc`, `jwks` | `external_id` |

When the token is valid but no user has that id, the request is a guest. The verified claims are
attached to the user as `tokenClaims`:

```python
request.user().tokenClaims['scope']
```

<a name="users-without-a-table"></a>
### Users Without a Table

Leave `provider` out and the guard builds a `GenericUser` from the claims, so an API can trust a
service without keeping users of its own. The user's `id` is the `sub` claim, and every other
claim is an attribute:

```python
'api': {'driver': 'firebase', 'project_id': 'acme-prod'},
```

```python
user = request.user()

user.id          # 'kXyl3F9...', the Firebase uid
user.email       # from the token's email claim
user['email']    # the same
```

<a name="resolving-users-yourself"></a>
### Resolving Users Yourself

For anything else, such as creating users the first time they call your API, give the guard a
`resolve_user` callable. It receives the verified claims and the guard's user provider (or `None`)
and returns the user:

```python
# app/Auth.py
from app.Models import User


def findOrCreateUser(claims, provider):
    return User.firstOrCreate({'auth0_id': claims['sub']}, {
        'email': claims.get('email'),
        'name': claims.get('name') or claims.get('email'),
    })
```

```python
# config/auth.py
from app.Auth import findOrCreateUser

'api': {
    'driver': 'auth0',
    'domain': env('AUTH0_DOMAIN'),
    'client_id': env('AUTH0_CLIENT_ID'),
    'audience': env('AUTH0_AUDIENCE'),
    'resolve_user': findOrCreateUser,
},
```

> [!NOTE]
> Access tokens often carry only `sub`. Request the claims you need (email, name) from the service,
> or fetch the profile with the service class the first time you create the user.

<a name="signing-keys"></a>
### Signing Keys

Each service publishes the public keys its tokens are signed with as a JSON Web Key Set. The guard
downloads the set when it first needs it, and downloads it again when a token names a key id it
does not know, which is how key rotation keeps working without a deploy. Within one request the
keys are fetched once; a `jwt.Jwks` object (see [JWT](/docs/{{version}}/jwt#key-sets)) keeps them
for an hour.

> [!NOTE]
> The `auth0`, `clerk`, `firebase`, `supabase`, `cognito` and `workos` guards, and a `jwks` guard
> configured with a URL, build a fresh key set for each request, so they fetch the keys on every
> authenticated request. The `oidc`, `okta` and `keycloak` drivers keep theirs between requests,
> and so does a `jwks` guard given a `jwt.Jwks` object (see [Any JWKS](#any-jwks)). For a busy
> API, the last option is the one to reach for.

<a name="workos"></a>
## WorkOS

<a name="the-workos-guard"></a>
### The WorkOS Guard

The `workos` driver verifies WorkOS AuthKit access tokens, signed with your client's keys and issued
by `https://api.workos.com/user_management/{client_id}`:

```python
'api': {
    'driver': 'workos',
    'client_id': env('WORKOS_CLIENT_ID'),
    'api_key': env('WORKOS_API_KEY'),
    'provider': 'users',
    'column': 'workos_id',
},
```

The token's claims include the WorkOS session id as `sid`, and the organization when there is one:

```python
claims = request.user().tokenClaims
claims['sid']
```

<a name="authkit-login"></a>
### AuthKit Login

To log users into your app's own session through AuthKit's hosted login page, send them to the
authorization URL and exchange the code when they come back:

```python
import secrets

from venom import Auth, Route, abort, config, ctx, redirect, url
from venom_auth import WorkOS
from app.Models import User


def workos():
    return WorkOS(config('services.workos.api_key'), config('services.workos.client_id'))


@Route.get('/auth/workos')
def redirectToWorkOS(request: ctx.Request):
    state = secrets.token_urlsafe(32)
    request.session().put('workos_state', state)
    return redirect(workos().userManagement.authorizationUrl(url('/auth/workos/callback'), state=state))


@Route.get('/auth/workos/callback')
def handleWorkOSCallback(request: ctx.Request):
    if request.query('state') != request.session().pull('workos_state'):
        abort(403, 'Invalid state.')

    result = workos().userManagement.authenticateWithCode(request.query('code'))
    profile = result['user']

    user = User.updateOrCreate({'workos_id': profile['id']}, {
        'email': profile['email'],
        'name': ' '.join(filter(None, [profile.get('first_name'), profile.get('last_name')])) or profile['email'],
    })
    request.session().put('workos_session_token', result['access_token'])

    Auth.login(user)
    return redirect('/dashboard')
```

`authenticateWithCode` returns WorkOS's answer as a dict, with `user`, `access_token` and
`refresh_token`. `config/services.py` holds the credentials:

```python
'workos': {
    'client_id': env('WORKOS_CLIENT_ID'),
    'api_key': env('WORKOS_API_KEY'),
    'redirect': env('WORKOS_REDIRECT_URI', '/auth/workos/callback'),
},
```

`authorizationUrl(redirectUri, provider='authkit', state=None, connectionId=None, organizationId=None,
loginHint=None, domainHint=None, screenHint=None, codeChallenge=None)` sends the user to AuthKit by
default; pass `connectionId` or `organizationId` to go straight to a connection, or `screenHint='sign-up'`
to open the sign up screen.

To log the user out of WorkOS as well as your app, read the session id from the access token and
send them to the logout URL:

```python
from venom_auth import jwt

sessionId = jwt.unverified(request.session().get('workos_session_token'))['sid']
Auth.logout()
return redirect(workos().userManagement.logoutUrl(sessionId, returnTo=url('/')))
```

<a name="enterprise-sso"></a>
### Enterprise SSO

WorkOS's SSO API signs users in through their company's identity provider. Name the connection,
the organization, or a provider such as `GoogleOAuth`:

```python
url = workos().sso.authorizationUrl(
    'https://example.com/auth/sso/callback',
    organization='org_01EHZNVPK3SFK441A1RGBFSHRT',
    state=state,
)
```

`authorizationUrl` raises a `ValueError` when none of `connection`, `organization` or `provider` is
given. Back in the callback, exchange the code for the user's profile:

```python
answer = workos().sso.profileAndToken(request.query('code'))
profile = answer['profile']
```

<a name="the-workos-client"></a>
### The WorkOS Client

`WorkOS(apiKey, clientId)` groups the rest of the API by product:

```python
workos = WorkOS(config('services.workos.api_key'), config('services.workos.client_id'))

# User management
workos.userManagement.authenticateWithPassword('ada@example.com', 'secret')
workos.userManagement.authenticateWithRefreshToken(refreshToken, organizationId=None)
workos.userManagement.sendMagicAuthCode('ada@example.com')
workos.userManagement.authenticateWithMagicAuth(code, 'ada@example.com')
workos.userManagement.getUser('user_01E4ZCR3C56J083X43JQXF3JK5')
workos.userManagement.listUsers(email='ada@example.com')
workos.userManagement.createUser('ada@example.com', password='secret', firstName='Ada', lastName='Lovelace')

# SSO
workos.sso.profile(accessToken)
workos.sso.connections(organization_id='org_...')

# Organizations
workos.organizations.get('org_...')
workos.organizations.list(limit=10)

# Tokens
workos.verifyAccessToken(accessToken)     # the verified claims
```

Each call returns the decoded JSON answer, and raises `TokenException` with WorkOS's message when
the request fails.

<a name="auth0"></a>
## Auth0

<a name="the-auth0-guard"></a>
### The Auth0 Guard

The `auth0` driver verifies access tokens issued by `https://{domain}/` for your API's audience:

```python
'api': {
    'driver': 'auth0',
    'domain': env('AUTH0_DOMAIN'),            # acme.us.auth0.com
    'client_id': env('AUTH0_CLIENT_ID'),
    'audience': env('AUTH0_AUDIENCE'),        # the API identifier, e.g. https://api.acme.com
    'provider': 'users',
    'column': 'auth0_id',
},
```

Without `audience`, the guard expects tokens issued for your `client_id`, which is what Auth0's ID
tokens carry.

<a name="universal-login"></a>
### Universal Login

The `Auth0` class carries an [OIDC client](#the-oidc-client) for Auth0's hosted login page:

```python
import secrets

from venom import Auth, Route, abort, config, ctx, redirect, url
from venom_auth import Auth0
from app.Models import User


def auth0():
    return Auth0(config('services.auth0.domain'), config('services.auth0.client_id'),
                 config('services.auth0.client_secret'))


@Route.get('/auth/auth0')
def redirectToAuth0(request: ctx.Request):
    state, nonce = secrets.token_urlsafe(32), secrets.token_urlsafe(16)
    request.session().put('auth0_state', state)
    request.session().put('auth0_nonce', nonce)
    return redirect(auth0().client.authorizationUrl(url('/auth/auth0/callback'), state, nonce=nonce))


@Route.get('/auth/auth0/callback')
def handleAuth0Callback(request: ctx.Request):
    if request.query('state') != request.session().pull('auth0_state'):
        abort(403, 'Invalid state.')

    service = auth0()
    tokens = service.client.exchangeCode(request.query('code'), url('/auth/auth0/callback'))
    claims = service.client.verifyIdToken(tokens['id_token'], nonce=request.session().pull('auth0_nonce'))

    user = User.updateOrCreate({'auth0_id': claims['sub']}, {'email': claims.get('email'), 'name': claims.get('name')})
    Auth.login(user)
    return redirect('/dashboard')


@Route.post('/logout')
def logout():
    Auth.logout()
    return redirect(auth0().logoutUrl(url('/')))
```

Extra keyword arguments to `authorizationUrl` become query parameters, such as
`audience='https://api.acme.com'` to also receive an access token for your API, or
`screen_hint='signup'`. `logoutUrl(returnTo, federated=False)` builds Auth0's logout URL; pass
`federated=True` to also sign the user out of the upstream identity provider.

<a name="the-management-api"></a>
### The Management API

`managementToken()` gets a Management API token with the client credentials grant (your Auth0
application must be allowed to), and `getUser` fetches a user's full profile:

```python
service = auth0()

profile = service.getUser('auth0|64f1c0b2e1d4')

token = service.managementToken()
profile = service.getUser('auth0|64f1c0b2e1d4', token)    # reuse one token for several calls
```

<a name="clerk"></a>
## Clerk

The `clerk` driver verifies Clerk session tokens. It reads the `__session` cookie Clerk sets on
your own domain first, then the bearer token, so it works for same-site pages and for API calls
from other origins:

```python
'api': {
    'driver': 'clerk',
    'secret_key': env('CLERK_SECRET_KEY'),
    'authorized_parties': ['https://acme.com', 'https://app.acme.com'],
    'provider': 'users',
    'column': 'clerk_id',
},
```

`authorized_parties` lists the origins your frontend runs on. A token whose `azp` claim names any
other origin is refused, which stops a token issued to another site from being replayed against
yours. The key set is fetched from Clerk's backend API with your secret key; set `jwks_url` to use
another URL.

The `Clerk` class calls the Backend API:

```python
from venom_auth import Clerk

clerk = Clerk(env('CLERK_SECRET_KEY'))

clerk.verifyToken(sessionToken)           # the verified claims
clerk.getUser('user_2abc...')
clerk.getSession('sess_2abc...')
clerk.revokeSession('sess_2abc...')
clerk.get('/organizations', {'limit': 10})
```

<a name="firebase-authentication"></a>
## Firebase Authentication

The `firebase` driver verifies Firebase ID tokens: signed by Google's `securetoken` keys, issued by
`https://securetoken.google.com/{project_id}` for your project:

```python
'api': {
    'driver': 'firebase',
    'project_id': env('FIREBASE_PROJECT_ID'),
    'provider': 'users',
    'column': 'firebase_uid',
},
```

Your web or mobile app gets the ID token from the Firebase SDK (`await user.getIdToken()`) and
sends it as a bearer token.

The `Firebase` class verifies tokens and calls the Identity Toolkit REST API. The REST calls need
the project's web API key:

```python
from venom_auth import Firebase

firebase = Firebase(config('services.firebase.project_id'), config('services.firebase.api_key'))

firebase.verifyIdToken(idToken)                         # the verified claims
firebase.signInWithPassword('ada@example.com', 'secret')
firebase.signUp('ada@example.com', 'secret')
firebase.lookup(idToken)                                # the account behind a token
firebase.sendPasswordReset('ada@example.com')
```

<a name="supabase-auth"></a>
## Supabase Auth

The `supabase` driver verifies Supabase access tokens issued by `{url}/auth/v1` for the
`authenticated` audience. Projects that sign with the shared JWT secret (HS256) need `jwt_secret`;
projects with asymmetric signing keys are verified against their published keys:

```python
'api': {
    'driver': 'supabase',
    'url': env('SUPABASE_URL'),               # https://xyzcompany.supabase.co
    'anon_key': env('SUPABASE_ANON_KEY'),
    'jwt_secret': env('SUPABASE_JWT_SECRET'),
    'provider': 'users',
    'column': 'supabase_id',
},
```

The `Supabase` class calls Supabase Auth (GoTrue):

```python
from venom_auth import Supabase

supabase = Supabase(env('SUPABASE_URL'), env('SUPABASE_ANON_KEY'), env('SUPABASE_JWT_SECRET'),
                    serviceRoleKey=env('SUPABASE_SERVICE_ROLE_KEY'))

session = supabase.signInWithPassword('ada@example.com', 'secret')    # access_token, refresh_token, user
supabase.signUp('ada@example.com', 'secret', {'name': 'Ada'})
supabase.refreshSession(session['refresh_token'])
supabase.getUser(session['access_token'])
supabase.signOut(session['access_token'])
supabase.verify(session['access_token'])                               # the verified claims
supabase.adminGetUser('6b1f...')                                       # needs the service role key
```

> [!WARNING]
> The service role key bypasses Supabase's row level security. Keep it on the server only.

<a name="okta-keycloak-and-amazon-cognito"></a>
## Okta, Keycloak and Amazon Cognito

These three are OpenID Connect issuers with a known URL shape, so each needs only a few keys.

Okta, with its `default` authorization server unless you name another:

```python
'api': {
    'driver': 'okta',
    'domain': env('OKTA_DOMAIN'),             # acme.okta.com
    'client_id': env('OKTA_CLIENT_ID'),
    'audience': 'api://default',
    'authorization_server': 'default',        # None for the org authorization server
},
```

Keycloak, by server URL and realm. The audience defaults to `account`:

```python
'api': {
    'driver': 'keycloak',
    'server_url': 'https://sso.acme.com',
    'realm': 'acme',
    'client_id': env('KEYCLOAK_CLIENT_ID'),
    'audience': 'acme-api',
},
```

Amazon Cognito, by region and user pool. Cognito access tokens carry the app client in a
`client_id` claim instead of `aud`, and the guard refuses access tokens issued to another app
client:

```python
'api': {
    'driver': 'cognito',
    'region': 'eu-west-1',
    'user_pool_id': env('COGNITO_USER_POOL_ID'),
    'client_id': env('COGNITO_CLIENT_ID'),
    'column': 'cognito_sub',
},
```

The `Okta`, `Keycloak` and `Cognito` classes are [`GenericOidc`](#any-openid-connect-issuer)
services, so each has a `client` for the login flow:

```python
from venom_auth import Keycloak

keycloak = Keycloak('https://sso.acme.com', 'acme', env('KEYCLOAK_CLIENT_ID'), env('KEYCLOAK_CLIENT_SECRET'))
loginUrl = keycloak.client.authorizationUrl(url('/auth/keycloak/callback'), state)
```

<a name="any-openid-connect-issuer"></a>
## Any OpenID Connect Issuer

The `oidc` driver trusts any issuer that publishes a discovery document at
`{issuer}/.well-known/openid-configuration`. Tokens must be issued for `audience`, which defaults to
`client_id`:

```python
'api': {
    'driver': 'oidc',
    'issuer': 'https://id.acme.com',
    'client_id': env('OIDC_CLIENT_ID'),
    'audience': 'https://api.acme.com',
    'provider': 'users',
    'column': 'external_id',
},
```

`GenericOidc(issuer, clientId, clientSecret=None, audience=None)` is the class behind it, with
`verify(token)` and a `client`.

<a name="the-oidc-client"></a>
### The OIDC Client

`OidcClient` speaks OpenID Connect to any issuer. Every service class above that uses OIDC has one
as `client`, and you can make one directly:

```python
from venom_auth import OidcClient

client = OidcClient('https://id.acme.com', env('OIDC_CLIENT_ID'), env('OIDC_CLIENT_SECRET'))

state = OidcClient.state()                                    # a random state value
loginUrl = client.authorizationUrl(redirectUri, state, nonce='n-0S6_WzA2Mj', codeChallenge=challenge)
tokens = client.exchangeCode(code, redirectUri, codeVerifier=verifier)
claims = client.verifyIdToken(tokens['id_token'], nonce='n-0S6_WzA2Mj')
profile = client.userinfo(tokens['access_token'])
tokens = client.refresh(tokens['refresh_token'])
machine = client.clientCredentials(scopes=['reports:read'], audience='https://api.acme.com')
logoutUrl = client.endSessionUrl(redirectUri, idToken=tokens['id_token'])
```

`authorizationUrl(redirectUri, state=None, scopes=None, nonce=None, codeChallenge=None, **extra)`
asks for `openid profile email` unless you pass `scopes`. `codeChallenge` is sent with
`code_challenge_method=S256`. `discovery()` returns the issuer's discovery document, `endpoint(name)`
one of its endpoints, and `verify(token, audience)` checks any token the issuer signed. Failures
raise `TokenException`.

<a name="any-jwks"></a>
## Any JWKS

When an issuer publishes only a key set, the `jwks` driver needs just that:

```python
'api': {
    'driver': 'jwks',
    'jwks': 'https://issuer.example.com/.well-known/jwks.json',
    'issuer': 'https://issuer.example.com/',
    'audience': 'my-api',
    'algorithms': ['RS256'],
    'provider': 'users',
    'column': 'external_id',
},
```

`jwks` may be a URL, a list of keys, a `{'keys': [...]}` dict or a `jwt.Jwks` object. A `jwt.Jwks`
object lives as long as the config, so its cached keys are reused across requests:

```python
from venom_auth import jwt

'api': {
    'driver': 'jwks',
    'jwks': jwt.Jwks('https://acme.us.auth0.com/.well-known/jwks.json'),
    'issuer': 'https://acme.us.auth0.com/',
    'audience': 'https://api.acme.com',
},
```

Leave `jwks` out and give only `issuer` to find the keys through the issuer's discovery document.
The other keys:

| Key | Meaning | Default |
| --- | --- | --- |
| `issuer` | Required `iss` claim | not checked |
| `audience` | Required `aud` claim (a string or a list) | not checked |
| `algorithms` | Accepted signing algorithms | `['RS256']` |
| `column` | The user column holding `sub` | `external_id` |
| `resolve_user` | A callable `(claims, provider)` returning the user | |
| `leeway` | Seconds of clock skew allowed | `60` |

<a name="testing"></a>
## Testing

The services talk to their vendors through venom-auth's own HTTP client. `Http.fake` answers every
outbound request from a table of URL prefixes, so guards and service calls run in tests without the
network or a real account:

```python
from venom_auth import Http, WorkOS


def test_authkit_code_exchange(this):
    Http.fake({
        'https://api.workos.com/user_management/authenticate': {
            'user': {'id': 'user_01', 'email': 'ada@example.com'},
            'access_token': 'at', 'refresh_token': 'rt',
        },
    })

    result = WorkOS('sk_test_123', 'client_01').userManagement.authenticateWithCode('code')

    assert result['user']['email'] == 'ada@example.com'
    assert Http.recorded[0]['url'] == 'https://api.workos.com/user_management/authenticate'
    Http.restore()
```

To test a guard end to end, sign tokens with a key of your own and fake the service's key set URL
with the matching public key. A guard's config also accepts `client` (a service object you built,
for the `workos` driver and the services above) and `http` (an HTTP client) to swap in test doubles.
