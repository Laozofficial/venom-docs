# Socialite

- [Introduction](#introduction)
- [Installation](#installation)
- [Configuration](#configuration)
    - [Provider Options](#provider-options)
- [Authentication](#authentication)
    - [Routing](#routing)
    - [Authentication and Storage](#authentication-and-storage)
    - [Access Scopes](#access-scopes)
    - [Optional Parameters](#optional-parameters)
    - [Stateless Authentication](#stateless-authentication)
    - [PKCE](#pkce)
- [Retrieving User Details](#retrieving-user-details)
    - [Retrieving User Details From a Token](#retrieving-user-details-from-a-token)
    - [Refreshing Access Tokens](#refreshing-access-tokens)
- [Handling Errors](#handling-errors)
- [Provider Notes](#provider-notes)
    - [GitHub](#github)
    - [Microsoft](#microsoft)
    - [GitLab](#gitlab)
    - [X (Twitter)](#x-twitter)
    - [Sign in With Apple](#sign-in-with-apple)
    - [Any OpenID Connect Provider](#any-openid-connect-provider)
- [Adding Providers](#adding-providers)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Besides the usual email and password login, Venom lets users log in with an OAuth provider
through Socialite, with Laravel Socialite's API: `Socialite.driver('github').redirect()` to send
the user away, `Socialite.driver('github').user()` when they come back.

These providers are built in, under these driver names:

| Driver | Provider | Default scopes |
| --- | --- | --- |
| `github` | GitHub | `user:email` |
| `google` | Google | `openid`, `profile`, `email` |
| `facebook` | Facebook | `email` |
| `gitlab` | GitLab (gitlab.com or your own host) | `read_user` |
| `discord` | Discord | `identify`, `email` |
| `microsoft` (or `azure`) | Microsoft accounts and Entra ID | `openid`, `profile`, `email`, `User.Read` |
| `linkedin` | LinkedIn (OpenID Connect) | `openid`, `profile`, `email` |
| `x` (or `twitter`) | X, with OAuth 2.0 and PKCE | `users.read`, `tweet.read` |
| `bitbucket` | Bitbucket | `account`, `email` |
| `slack` | Slack (OpenID Connect) | `openid`, `profile`, `email` |
| `apple` | Sign in with Apple | `name`, `email` |
| `oidc` (or `openid`) | Any OpenID Connect issuer | `openid`, `profile`, `email` |

> [!NOTE]
> In Laravel most of these live in the separate Socialite Providers project. In Venom they all
> ship together, and the `oidc` driver covers Okta, Keycloak, Auth0, Authentik and any other
> issuer with a discovery document.

<a name="installation"></a>
## Installation

Socialite is part of Venom's authentication package, so there is nothing to install. The one
exception is Sign in with Apple, whose client secret is signed with an elliptic curve key and needs
the `cryptography` package:

```shell
pip install "venom-auth[rsa]"
```

<a name="configuration"></a>
## Configuration

Each provider needs credentials, which you get by registering an OAuth application with the
provider. Put them in `config/services.py`, under the driver's name, with the keys `client_id`,
`client_secret` and `redirect`:

```python
from venom import env

config = {
    'github': {
        'client_id': env('GITHUB_CLIENT_ID'),
        'client_secret': env('GITHUB_CLIENT_SECRET'),
        'redirect': env('GITHUB_REDIRECT_URI', '/auth/github/callback'),
    },
    'google': {
        'client_id': env('GOOGLE_CLIENT_ID'),
        'client_secret': env('GOOGLE_CLIENT_SECRET'),
        'redirect': env('GOOGLE_REDIRECT_URI', '/auth/google/callback'),
    },
}
```

```ini
GITHUB_CLIENT_ID=Iv1.8a61f9b3a7aba766
GITHUB_CLIENT_SECRET=...
```

A relative `redirect` is made absolute with your `APP_URL`, so `/auth/github/callback` becomes
`https://example.com/auth/github/callback`. Register that same URL as the callback URL with the
provider.

A provider without a `client_id` raises a `ValueError` naming the driver the first time you call
`Socialite.driver()` for it.

<a name="provider-options"></a>
### Provider Options

Besides the credentials, a provider's block may hold:

| Key | Meaning |
| --- | --- |
| `scopes` | A list that replaces the default scopes |
| `parameters` | Extra query parameters for the authorization URL |
| `stateless` | `True` to skip the session state check (see [stateless authentication](#stateless-authentication)) |
| `pkce` | `True` to use PKCE |
| `driver` | The built-in driver to use, when the block's name is your own |

`driver` lets you configure one provider twice, or give it a name of your choosing:

```python
'github-enterprise': {
    'driver': 'github',
    'client_id': env('GHE_CLIENT_ID'),
    'client_secret': env('GHE_CLIENT_SECRET'),
    'redirect': '/auth/github-enterprise/callback',
},
'okta': {
    'driver': 'oidc',
    'issuer': 'https://acme.okta.com/oauth2/default',
    'client_id': env('OKTA_CLIENT_ID'),
    'client_secret': env('OKTA_CLIENT_SECRET'),
    'redirect': '/auth/okta/callback',
},
```

Some drivers take more keys, described under [provider notes](#provider-notes).

<a name="authentication"></a>
## Authentication

<a name="routing"></a>
### Routing

Logging a user in takes two routes: one sends them to the provider, and one receives them when the
provider sends them back. Put both in `routes/web.py`, since Socialite keeps its state in the
session:

```python
from venom import Route, Socialite, redirect


@Route.get('/auth/github')
def redirectToGitHub():
    return redirect(Socialite.driver('github').redirect())


@Route.get('/auth/github/callback')
def handleGitHubCallback():
    githubUser = Socialite.driver('github').user()

    # githubUser.token
```

> [!NOTE]
> In Laravel, `redirect()` returns a redirect response. In Venom it returns the provider's
> authorization URL as a string, so wrap it in `redirect()` yourself. That also makes the URL easy
> to hand to a mobile app or log.

`redirect()` stores a random `state` in the session and puts it in the URL. `user()` checks that
the provider sent the same `state` back, exchanges the `code` for an access token, and fetches the
user's profile.

<a name="authentication-and-storage"></a>
### Authentication and Storage

Once you have the user from the provider, find or create the matching user in your database and
log them in:

```python
from venom import Auth, Route, Socialite, redirect
from app.Models import User


@Route.get('/auth/github/callback')
def handleGitHubCallback():
    githubUser = Socialite.driver('github').user()

    user = User.updateOrCreate({'github_id': githubUser.id}, {
        'name': githubUser.name or githubUser.nickname,
        'email': githubUser.email,
        'github_token': githubUser.token,
        'github_refresh_token': githubUser.refreshToken,
    })

    Auth.login(user)

    return redirect('/dashboard')
```

Add the columns to your users table, and make `password` nullable, since these users never set
one:

```python
from venomorm import Migration, Schema


class AddGithubColumnsToUsersTable(Migration):
    def up(this):
        with Schema.table('users') as table:
            table.string('github_id').nullable().unique()
            table.text('github_token').nullable()
            table.text('github_refresh_token').nullable()
```

Remember to add the new columns to the model's `fillable`.

<a name="access-scopes"></a>
### Access Scopes

Each provider asks for its default scopes. `addScopes` asks for more, keeping the defaults:

```python
return redirect(Socialite.driver('github').addScopes('read:user', 'public_repo').redirect())
```

`setScopes` replaces them entirely:

```python
return redirect(Socialite.driver('github').setScopes(['read:user', 'public_repo']).redirect())
```

> [!NOTE]
> Laravel's merging method is called `scopes()`. In Venom the provider's list of scopes is an
> attribute called `scopes`, so the method is `addScopes()`. `getScopes()` returns the list.

After the callback, `githubUser.approvedScopes` lists the scopes the provider actually granted,
which a user can narrow on some providers.

<a name="optional-parameters"></a>
### Optional Parameters

Many providers accept extra parameters on the authorization URL. Pass them with `with_`:

```python
return redirect(Socialite.driver('google').with_({'hd': 'example.com', 'prompt': 'select_account'}).redirect())
```

> [!WARNING]
> Do not pass reserved names such as `state` or `response_type` to `with_`: they would replace
> the values Socialite sets.

To send the user back to a different callback than the configured one, call `redirectUrl` on
both the redirect and the callback route:

```python
Socialite.driver('github').redirectUrl('https://example.com/auth/github/link-account').redirect()
```

<a name="stateless-authentication"></a>
### Stateless Authentication

`stateless()` turns off the session `state` check. Use it for an API with no session, such as a
mobile app that does the redirect itself and posts the `code` to your server:

```python
@Route.post('/api/auth/github')
def githubFromMobile():
    githubUser = Socialite.driver('github').stateless().user()
    # ...
```

> [!WARNING]
> The state check protects your users against cross-site request forgery during login. Only turn
> it off where there is no browser session to protect.

Without a session and without `stateless()`, `redirect()` raises a `SocialiteException` saying a
session is needed.

<a name="pkce"></a>
### PKCE

PKCE adds a one-time secret to the flow, so a stolen code cannot be exchanged by anyone else.
Turn it on with `enablePKCE()`, or with `'pkce': True` in the provider's config:

```python
return redirect(Socialite.driver('google').enablePKCE().redirect())
```

Socialite keeps the code verifier in the session and sends it when it exchanges the code. The `x`
driver always uses PKCE, because X requires it.

<a name="retrieving-user-details"></a>
## Retrieving User Details

`user()` returns a `SocialiteUser`. Every provider fills the same attributes:

```python
user = Socialite.driver('github').user()

# OAuth 2.0 details...
token = user.token
refreshToken = user.refreshToken
expiresIn = user.expiresIn
approvedScopes = user.approvedScopes

# Details from the provider...
user.id
user.nickname
user.name
user.email
user.avatar
```

Laravel's getters are there too: `getId()`, `getNickname()`, `getName()`, `getEmail()`,
`getAvatar()` and `getRaw()`. `user.raw` is the provider's whole profile response, for fields
Socialite does not map, and `user.toDict()` returns the five mapped fields.

Any of the profile fields may be `None`. GitHub hides email addresses by default (Socialite then
asks for the primary verified address), X never shares one, and Apple only shares a name on the
first login.

For OpenID Connect providers (`oidc` and `apple`), the user also carries `idToken`, the raw ID
token, and `claims`, its verified claims.

<a name="retrieving-user-details-from-a-token"></a>
### Retrieving User Details From a Token

If you already have a valid access token, for example one a mobile app got through the provider's
own SDK, fetch the profile with `userFromToken`:

```python
user = Socialite.driver('github').userFromToken(token)
```

<a name="refreshing-access-tokens"></a>
### Refreshing Access Tokens

Access tokens expire. When the provider issued a refresh token, swap it for a new access token
with `refreshToken`, which returns the provider's token response as a dict:

```python
fresh = Socialite.driver('google').refreshToken(user.google_refresh_token)

user.update({'google_token': fresh['access_token']})
```

<a name="handling-errors"></a>
## Handling Errors

The callback can fail for reasons outside your control: the user pressed "Cancel", the state
expired, or the code was used twice. Socialite raises:

| Exception | When |
| --- | --- |
| `InvalidStateException` | The `state` is missing or does not match the session's |
| `SocialiteException` | The provider sent an `error`, no `code` came back, no access token came back, or an ID token's `nonce` did not match |
| `TokenException` | An OpenID Connect ID token failed verification (signature, issuer, audience or expiry) |

`InvalidStateException` is a `SocialiteException`, so one `except` covers both, and adding
`TokenException` covers the OpenID Connect providers too:

```python
from venom import Route, Socialite, redirect
from venom_auth import SocialiteException, TokenException


@Route.get('/auth/github/callback')
def handleGitHubCallback():
    try:
        githubUser = Socialite.driver('github').user()
    except (SocialiteException, TokenException) as failure:
        return redirect('/login').with_('status', str(failure))

    # ...
```

<a name="provider-notes"></a>
## Provider Notes

<a name="github"></a>
### GitHub

With the default `user:email` scope, Socialite fetches the user's primary verified email from
GitHub's emails endpoint when the profile hides it.

<a name="microsoft"></a>
### Microsoft

The `microsoft` driver signs in personal and work accounts through the `common` tenant. Restrict
it to one organization with `tenant`:

```python
'microsoft': {
    'client_id': env('MICROSOFT_CLIENT_ID'),
    'client_secret': env('MICROSOFT_CLIENT_SECRET'),
    'redirect': '/auth/microsoft/callback',
    'tenant': env('MICROSOFT_TENANT_ID', 'common'),
},
```

<a name="gitlab"></a>
### GitLab

For a self-managed GitLab, set `host`:

```python
'gitlab': {
    'client_id': env('GITLAB_CLIENT_ID'),
    'client_secret': env('GITLAB_CLIENT_SECRET'),
    'redirect': '/auth/gitlab/callback',
    'host': 'https://gitlab.example.com',
},
```

<a name="x-twitter"></a>
### X (Twitter)

The `x` driver (also available as `twitter`) uses OAuth 2.0 with PKCE and sends the client
credentials as HTTP Basic, as X requires. X does not share email addresses, so `user.email` is
always `None`; identify users by `user.id`.

<a name="sign-in-with-apple"></a>
### Sign in With Apple

Apple's client secret is a short-lived JWT signed with the private key you download from your Apple
developer account. Give Socialite your team id, the key's id and the key itself, and it signs the
secret for each login:

```python
'apple': {
    'client_id': env('APPLE_CLIENT_ID'),          # your Services ID, e.g. com.example.web
    'team_id': env('APPLE_TEAM_ID'),
    'key_id': env('APPLE_KEY_ID'),
    'private_key': env('APPLE_PRIVATE_KEY'),      # the contents of the .p8 file
    'redirect': '/auth/apple/callback',
},
```

Apple sends the user back with a form `POST`, not a `GET`. Register the callback as a `POST`
route and skip the CSRF check, since the post comes from Apple:

```python
@Route.post('/auth/apple/callback').withoutMiddleware('csrf')
def handleAppleCallback():
    appleUser = Socialite.driver('apple').user()

    user = User.firstOrCreate({'apple_id': appleUser.id}, {'email': appleUser.email})
    Auth.login(user)
    return redirect('/dashboard')
```

The user's details come from Apple's verified ID token. Apple shares the email (sometimes a private
relay address) but not the name in the token, so `appleUser.name` is `None`.

> [!NOTE]
> Depending on your session cookie's `same_site` setting, the browser may not send the session
> cookie with Apple's cross-site `POST`, and the state check then fails. If that happens, use
> `Socialite.driver('apple').stateless().user()` in the callback.

<a name="any-openid-connect-provider"></a>
### Any OpenID Connect Provider

The `oidc` driver works with any issuer that publishes an OpenID Connect discovery document at
`{issuer}/.well-known/openid-configuration`. Give it the issuer:

```python
'keycloak': {
    'driver': 'oidc',
    'issuer': 'https://sso.example.com/realms/acme',
    'client_id': env('KEYCLOAK_CLIENT_ID'),
    'client_secret': env('KEYCLOAK_CLIENT_SECRET'),
    'redirect': '/auth/keycloak/callback',
},
```

Socialite reads the authorization, token and userinfo endpoints from the discovery document, adds a
`nonce` to the login, and verifies the returned ID token against the issuer's published keys
(signature, issuer, audience, expiry and nonce) before fetching the userinfo endpoint. The user is
mapped from the standard claims `sub`, `preferred_username`, `name`, `email` and `picture`.

<a name="adding-providers"></a>
## Adding Providers

A provider that is not built in takes a small class. Extend `AbstractProvider` and implement four
methods: the authorization URL, the token URL, how to fetch the profile, and how to map it:

```python
from venom_auth import AbstractProvider, SocialiteUser


class DropboxProvider(AbstractProvider):
    scopes = ['account_info.read']

    def getAuthUrl(this, state):
        return this.buildAuthUrlFromBase('https://www.dropbox.com/oauth2/authorize', state)

    def getTokenUrl(this):
        return 'https://api.dropboxapi.com/oauth2/token'

    def getUserByToken(this, token):
        return this.http.post('https://api.dropboxapi.com/2/users/get_current_account', bearer=token).json()

    def mapUserToObject(this, user):
        return SocialiteUser(user, id=user.get('account_id'), nickname=None,
                             name=(user.get('name') or {}).get('display_name'),
                             email=user.get('email'), avatar=user.get('profile_photo_url'))
```

Register it with `Socialite.extend` in a service provider. The factory receives the provider's
settings from `config/services.py`, the request and the session:

```python
from venom import ServiceProvider, Socialite, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Socialite.extend('dropbox', lambda settings, request, session: DropboxProvider(
            settings['client_id'], settings.get('client_secret'), settings['redirect'], request, session))
```

A provider built by `extend` receives `redirect` as written, so give it a full URL in
`config/services.py` (`'redirect': env('APP_URL') + '/auth/dropbox/callback'`).

Now `Socialite.driver('dropbox')` works like the built-in drivers, with `redirect()`, `user()`,
`addScopes()`, `with_()`, `stateless()` and `enablePKCE()`.

`scopeSeparator` (a space by default) sets how scopes are joined in the URL, and overriding
`getTokenFields(code)` or `tokenHeaders()` changes the token request for providers that need it.

<a name="testing"></a>
## Testing

Socialite talks to providers through venom-auth's small HTTP client. `Http.fake` answers every
outbound request from a table of URL prefixes, so the whole flow runs in a test without the
network. A dict answer is sent as JSON:

```python
from venom_auth import Http, Socialite


def test_github_login(this):
    Http.fake({
        'https://github.com/login/oauth/access_token': {'access_token': 'gho_test', 'scope': 'user:email'},
        'https://api.github.com/user/emails': [{'email': 'octo@example.com', 'primary': True, 'verified': True}],
        'https://api.github.com/user': {'id': 42, 'login': 'octo', 'name': 'Octo Cat', 'email': None},
    })

    githubUser = Socialite.driver('github').stateless().userFromToken('gho_test')

    assert githubUser.email == 'octo@example.com'
    Http.restore()
```

Answers may also be an `HttpResponse(status, body)` or a callable receiving the method, URL,
headers and body. `Http.recorded` lists every request that was made.

> [!NOTE]
> This `Http` comes from `venom_auth` and is separate from Venom's general
> [HTTP client](/docs/{{version}}/http-client), whose fakes do not reach Socialite.
