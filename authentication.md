# Authentication

- [Introduction](#introduction)
    - [Starter Scaffolding](#starter-scaffolding)
    - [Database Considerations](#database-considerations)
    - [Ecosystem Overview](#ecosystem-overview)
- [Authentication Quickstart](#authentication-quickstart)
    - [Generating the Scaffolding](#generating-the-scaffolding)
    - [The Generated Routes](#the-generated-routes)
    - [Retrieving the Authenticated User](#retrieving-the-authenticated-user)
    - [Protecting Routes](#protecting-routes)
    - [Login Throttling](#login-throttling)
- [Configuration](#configuration)
    - [Guards](#guards)
    - [User Providers](#user-providers)
    - [The Default Configuration](#the-default-configuration)
- [Manually Authenticating Users](#manually-authenticating-users)
    - [Specifying Additional Conditions](#specifying-additional-conditions)
    - [Accessing Specific Guard Instances](#accessing-specific-guard-instances)
    - [Remembering Users](#remembering-users)
    - [Other Authentication Methods](#other-authentication-methods)
- [HTTP Basic Authentication](#http-basic-authentication)
    - [Stateless HTTP Basic Authentication](#stateless-http-basic-authentication)
- [Logging Out](#logging-out)
    - [Invalidating Sessions on Other Devices](#invalidating-sessions-on-other-devices)
- [Requiring a Verified Email Address](#requiring-a-verified-email-address)
- [Password Confirmation](#password-confirmation)
    - [Protecting Routes](#protecting-routes-with-password-confirmation)
    - [Changing the Timeout](#password-confirmation-timeout)
    - [Confirming the Password](#confirming-the-password)
- [Two-Factor Authentication](#two-factor-authentication)
    - [Installation](#installing-two-factor-authentication)
    - [The Routes](#the-two-factor-routes)
    - [How a User Turns It On](#enabling-two-factor-authentication)
    - [Logging In](#the-two-factor-challenge)
    - [Recovery Codes](#recovery-codes)
- [Adding Custom Guards](#adding-custom-guards)
    - [Closure Request Guards](#closure-request-guards)
- [Adding Custom User Providers](#adding-custom-user-providers)
    - [The User Provider Contract](#the-user-provider-contract)
    - [The Authenticatable Contract](#the-authenticatable-contract)
- [Events](#events)

<a name="introduction"></a>
## Introduction

Many web applications let their users log in. Building that by hand is tedious and easy to get
wrong, so Venom ships the pieces you need to do it quickly, securely and in Laravel's shape.

At its core, Venom's authentication is made of "guards" and "providers". A guard decides who
the current user is for each request. The `session` guard, for example, keeps the user's id in the
session and reads it back on the next request. A provider decides how users are fetched from your
persistent storage. Venom ships a `model` provider that reads users through a VenomORM model,
and an `array` provider that holds users in memory.

Your application's authentication configuration lives in `config/auth.py`. It has the same keys
as Laravel's `config/auth.php`: `defaults`, `guards`, `providers` and `passwords`.

> [!NOTE]
> Guards and providers should not be confused with "roles" and "permissions". To decide what a
> logged in user may do, read the [authorization](/docs/{{version}}/authorization) documentation.

<a name="starter-scaffolding"></a>
### Starter Scaffolding

Want to get started fast? Run `venom make:auth` in a fresh Venom application, then
`venom migrate`, then open `/register` in your browser. The command writes the user model,
login, registration and password reset controllers, Fang views, migrations, config files and
routes. It is described in detail in the [quickstart](#authentication-quickstart) below.

> [!NOTE]
> Want a dashboard and a profile page too, styled with Tailwind? Install the
> [starter kit](/docs/{{version}}/starter-kits) instead: `venom install:starter-kit`.

<a name="database-considerations"></a>
### Database Considerations

By default, the `model` provider reads users through the `app.Models.User` model. The migration
that `make:auth` writes creates a `users` table with the columns Venom expects:

```python
from venomorm import Migration, Schema


class CreateUsersTable(Migration):
    def up(this):
        with Schema.create('users') as table:
            table.id()
            table.string('name')
            table.string('email').unique()
            table.timestamp('email_verified_at').nullable()
            table.string('password')
            table.rememberToken()
            table.timestamps()
```

The `password` column holds a hash, never the plain password. A `string` column is long enough
for every hasher Venom ships (see [hashing](/docs/{{version}}/hashing)).

The `remember_token` column, created by `rememberToken()`, stores the token behind the
"remember me" cookie. Keep it nullable. Venom fills it the first time a user logs in with
"remember me" checked and replaces it when they log out.

<a name="ecosystem-overview"></a>
### Ecosystem Overview

Everything on this page comes from Venom's own authentication package, venom-auth, which
is installed with the framework. It also covers the other ways an application logs people in:

| You want | Read |
| --- | --- |
| Browser login with sessions and "remember me" | this page |
| Who may do what | [Authorization](/docs/{{version}}/authorization) |
| API tokens for mobile apps and SPAs | [Sanctum](/docs/{{version}}/sanctum) |
| A full OAuth 2.0 server | [Passport](/docs/{{version}}/passport) |
| Stateless JSON Web Tokens you issue yourself | [JWT](/docs/{{version}}/jwt) |
| "Log in with GitHub, Google, Apple..." | [Socialite](/docs/{{version}}/socialite) |
| WorkOS, Auth0, Clerk, Firebase or Supabase | [Hosted Authentication](/docs/{{version}}/hosted-auth) |

<a name="authentication-quickstart"></a>
## Authentication Quickstart

<a name="generating-the-scaffolding"></a>
### Generating the Scaffolding

The `make:auth` command scaffolds a complete login, registration and password reset flow:

```shell
venom make:auth
venom migrate
```

It writes these files, skipping any that already exist:

| File | What it is |
| --- | --- |
| `app/Models/User.py` | The user model, with `Authenticatable`, `HasApiTokens`, `MustVerifyEmail` and `Notifiable` |
| `app/Http/Controllers/Auth/LoginController.py` | Shows the login form, logs in and logs out |
| `app/Http/Controllers/Auth/RegisterController.py` | Shows the registration form and creates the user |
| `app/Http/Controllers/Auth/ForgotPasswordController.py` | Sends the password reset link |
| `app/Http/Controllers/Auth/ResetPasswordController.py` | Resets the password |
| `database/migrations/..._create_users_table.py` | The `users` and `password_reset_tokens` tables |
| `database/migrations/..._create_sessions_table.py` | The `sessions` table for the database session driver |
| `config/auth.py`, `config/hashing.py`, `config/session.py` | Configuration, when the files do not exist yet |
| `resources/views/layouts/guest.fang.html` | The layout the auth pages extend |
| `resources/views/auth/*.fang.html` | `login`, `register`, `forgot-password` and `reset-password` |
| `resources/views/home.fang.html` | The page users land on after logging in |

It also adds two lines to `routes/web.py`:

```python
Auth.routes()
Route.view('/home', 'home').middleware('auth').name('home')
```

The command takes three options:

```shell
# Only write the views
venom make:auth --views

# Write everything except the views
venom make:auth --no-views

# Overwrite files that already exist
venom make:auth --force
```

> [!NOTE]
> `make:auth` writes VenomORM models and migrations, so it needs VenomORM installed. When the app
> has turned VenomORM off, the command refuses to run and says why.

The generated controllers are ordinary Venom controllers. They are yours to change: rename
the redirect target in `redirectTo`, add fields to the registration form, or send the reset
link with your own mailer.

<a name="the-generated-routes"></a>
### The Generated Routes

`Auth.routes()` registers the routes the generated controllers answer. It lives on the `Auth`
facade, as `Auth::routes()` did in Laravel's `laravel/ui` package:

| Method | URI | Action | Name | Middleware |
| --- | --- | --- | --- | --- |
| GET | `/login` | `LoginController@showLoginForm` | `login` | `guest` |
| POST | `/login` | `LoginController@login` | | `guest` |
| POST | `/logout` | `LoginController@logout` | `logout` | |
| GET | `/register` | `RegisterController@showRegistrationForm` | `register` | `guest` |
| POST | `/register` | `RegisterController@register` | | `guest` |
| GET | `/forgot-password` | `ForgotPasswordController@showLinkRequestForm` | `password.request` | `guest` |
| POST | `/forgot-password` | `ForgotPasswordController@sendResetLinkEmail` | `password.email` | `guest` |
| GET | `/reset-password/{token}` | `ResetPasswordController@showResetForm` | `password.reset` | `guest` |
| POST | `/reset-password` | `ResetPasswordController@reset` | `password.update` | `guest` |

Each group of routes can be turned off with a keyword argument:

```python
from venom import Auth

# No public sign up and no logout route
Auth.routes(register=False, logout=False)

# No password reset routes
Auth.routes(reset=False)
```

<a name="retrieving-the-authenticated-user"></a>
### Retrieving the Authenticated User

After a user logs in, you will often need to know who they are. The `Auth` facade's `user`
method returns the logged in user, or `None` for a guest:

```python
from venom import Auth

# The currently authenticated user...
user = Auth.user()

# The currently authenticated user's id...
userId = Auth.id()
```

```python async
from venom import Auth

# The currently authenticated user...
user = await Auth.user()

# The currently authenticated user's id...
userId = await Auth.id()
```

Inside a controller you can also ask the request. `request.user()` returns the same user:

```python
from venom import ctx, redirect
from app.Http.Controllers.Controller import Controller


class FlightController(Controller):
    def update(this, request: ctx.Request):
        user = request.user()

        # ...

        return redirect('/flights')
```

Or type hint `ctx.Auth` to receive the request's authentication:

```python
from venom import ctx
from app.Http.Controllers.Controller import Controller


class DashboardController(Controller):
    def index(this, auth: ctx.Auth):
        return {'name': auth.user().name, 'id': auth.id()}
```

The `auth()` helper is a third way in. With no argument it returns the request's
authentication; with a guard name it returns that guard:

```python
from venom import auth

auth().user()
auth('api').user()
```

The injected `ctx.Auth` can be called the same way, so code written either way works in a
controller:

```python
def show(this, post: Post, auth: ctx.Auth):
    if not auth().user() or auth.user().id != post.author_id:
        return redirect().route('posts.index')
```

`auth()` returns the same object as `auth`, and `auth('api')` switches to the `api` guard.

To your editor and to a type checker, each of these returns your application's own user model, so `auth().user().email` completes and a misspelled column is flagged. The model is the one `config/auth.py` names for the default guard, written down by `venom model:types`. See [the logged-in user](/docs/{{version}}/venomorm-types#the-logged-in-user).

`auth()` is shared with every Fang template, so views can greet the user directly:

```fang
@auth
    <p>Welcome, {{ auth().user().name }}.</p>
@endauth

@guest
    <a href="/login">Log in</a>
@endguest
```

<a name="determining-if-the-current-user-is-authenticated"></a>
#### Determining if the Current User is Authenticated

`Auth.check()` returns `True` when somebody is logged in, and `Auth.guest()` is its opposite:

```python
from venom import Auth

if Auth.check():
    # The user is logged in...
    pass
```

`Auth.authenticate()` returns the user or raises `AuthenticationException`, which Venom turns
into a redirect to the login page (or a 401 for JSON requests and API routes):

```python
user = Auth.authenticate()
```

> [!NOTE]
> Even though you can check `Auth.check()` yourself, the usual way to keep guests out of a route
> is the `auth` middleware, described next.

<a name="protecting-routes"></a>
### Protecting Routes

Route middleware lets only logged in users reach a route. Venom registers the `auth`
middleware for you, so attach it to a route:

```python
from venom import Route
from app.Http.Controllers import DashboardController

Route.get('/dashboard', [DashboardController, 'index']).middleware('auth')
```

Or to a whole group:

```python
with Route.middleware('auth').group():
    Route.get('/dashboard', [DashboardController, 'index'])
    Route.get('/settings', [SettingsController, 'edit'])
```

> [!NOTE]
> Route groups in Venom are `with` blocks, because a Python lambda cannot hold statements.
> Everything registered inside the block gets the group's middleware.

<a name="redirecting-unauthenticated-users"></a>
#### Redirecting Unauthenticated Users

When the `auth` middleware meets a guest, it raises `AuthenticationException`. For a browser
request Venom remembers the URL the guest wanted (for a `GET`), then redirects to the route
named `login`, or to `/login` when there is no such route. For a request that expects JSON it
answers `401` with:

```json
{"message": "Unauthenticated."}
```

Routes in `routes/api.py` always get the `401`, never the redirect, because every API route
expects JSON even when the client sends no `Accept` header. See
[API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

After a successful login, `redirect().intended()` sends the user back to the page they were
headed for, or to the default you give it:

```python
return redirect().intended('/dashboard')
```

<a name="specifying-a-guard"></a>
#### Specifying a Guard

Name the guard after a colon to authenticate with something other than the default guard:

```python
Route.get('/api/user', lambda request: request.user().toDict()).middleware('auth:api')
```

Name several, separated by commas, and the first guard that finds a user wins. That guard then
becomes the request's default, so `Auth.user()` and `request.user()` read from it:

```python
Route.get('/reports', [ReportController, 'index']).middleware('auth:web,api')
```

<a name="redirecting-authenticated-users"></a>
#### Redirecting Authenticated Users

The `guest` middleware is the reverse of `auth`. It sends logged in users to `/home`, which is
why the generated login and registration pages use it:

```python
Route.get('/login', [LoginController, 'showLoginForm']).name('login').middleware('guest')
```

Like `auth`, it takes guard names: `guest:admin`.

<a name="login-throttling"></a>
### Login Throttling

The routes `Auth.routes()` registers are not rate limited. To slow down password guessing, wrap
them in the `throttle` middleware, which takes the number of attempts and the minutes they are
counted over:

```python
from venom import Auth, Route

with Route.middleware('throttle:6,1').group():
    Auth.routes()
```

A visitor who goes over the limit gets a `429 Too Many Requests` response until the minute is up.

<a name="configuration"></a>
## Configuration

<a name="guards"></a>
### Guards

`config/auth.py` has Laravel's shape:

```python
from venom import env

config = {
    'defaults': {
        'guard': env('AUTH_GUARD', 'web'),
        'passwords': env('AUTH_PASSWORD_BROKER', 'users'),
    },

    'guards': {
        'web': {'driver': 'session', 'provider': 'users'},
        'api': {'driver': 'sanctum', 'provider': 'users'},
    },

    'providers': {
        'users': {'driver': 'model', 'model': env('AUTH_MODEL', 'app.Models.User')},
    },

    'passwords': {
        'users': {
            'provider': 'users',
            'table': env('AUTH_PASSWORD_RESET_TOKEN_TABLE', 'password_reset_tokens'),
            'expire': 60,
            'throttle': 60,
        },
    },
}
```

Each guard names a `driver` and, usually, a `provider`. These guard drivers ship with Venom:

| Driver | Who the user is | Read |
| --- | --- | --- |
| `session` | The user id stored in the session, or the "remember me" cookie | this page |
| `token` | A plain token in an `api_token` column | [below](#the-token-driver) |
| `sanctum` | A Sanctum personal access token, or the web session | [Sanctum](/docs/{{version}}/sanctum) |
| `jwt` | A JSON Web Token you issued | [JWT](/docs/{{version}}/jwt) |
| `passport` | A Passport OAuth 2.0 access token | [Passport](/docs/{{version}}/passport) |
| `jwks`, `oidc` | A token signed by any issuer's published keys | [Hosted Authentication](/docs/{{version}}/hosted-auth) |
| `workos`, `auth0`, `clerk`, `firebase`, `supabase`, `okta`, `keycloak`, `cognito` | That service's tokens | [Hosted Authentication](/docs/{{version}}/hosted-auth) |

`Auth.extend()` and `Auth.viaRequest()` add drivers of your own (see [custom guards](#adding-custom-guards)).

<a name="the-session-driver"></a>
#### The Session Driver

The `session` driver accepts one extra key, `remember`: how many minutes the "remember me"
cookie lasts. It defaults to five years.

```python
'web': {'driver': 'session', 'provider': 'users', 'remember': 60 * 24 * 30},
```

<a name="the-token-driver"></a>
#### The Token Driver

The `token` driver is Laravel's simplest API guard: one random string per user, kept in a column
of the users table. It reads the token from the `api_token` query string or form field, then the
`Authorization: Bearer` header, then the password half of HTTP Basic credentials:

```python
'api': {
    'driver': 'token',
    'provider': 'users',
    'input_key': 'api_token',     # the request field to read
    'storage_key': 'api_token',   # the column to match
    'hash': False,                # True when the column stores a SHA-256 hash of the token
},
```

For real APIs prefer [Sanctum](/docs/{{version}}/sanctum), which gives each user many named
tokens with abilities and expiry.

<a name="user-providers"></a>
### User Providers

Two provider drivers ship with Venom.

The `model` driver reads users through a model. Name the model as a dotted path or pass the
class itself:

```python
'providers': {
    'users': {'driver': 'model', 'model': 'app.Models.User'},
    'admins': {'driver': 'model', 'model': 'app.Models.Admin'},
},
```

The `array` driver keeps users in memory, which is handy for tests, prototypes and the first ten
minutes of a tutorial. Plain text passwords are hashed when the users are loaded, so you can write
them as is:

```python
'providers': {
    'users': {'driver': 'array', 'users': [
        {'id': 1, 'name': 'Ada', 'email': 'ada@example.com', 'password': 'secret'},
    ]},
},
```

Users from the `array` provider are `GenericUser` objects. Read their fields as attributes
(`user.email`) or keys (`user['email']`).

<a name="the-default-configuration"></a>
### The Default Configuration

A project without `config/auth.py`, or one whose file defines no guards, still has
authentication. Venom uses a single `web` session guard. Its provider is the `model` driver over
`app.Models.User` when `app/Models/User.py` exists, and an empty `array` provider otherwise.

<a name="manually-authenticating-users"></a>
## Manually Authenticating Users

You are not required to use the generated controllers. Call `Auth.attempt` from your own:

```python
from venom import Auth, ctx, redirect
from app.Http.Controllers.Controller import Controller


class LoginController(Controller):
    def authenticate(this, request: ctx.Request):
        credentials = request.validate({
            'email': 'required|email',
            'password': 'required',
        })

        if Auth.attempt(credentials):
            return redirect().intended('/dashboard')

        return redirect().back().withInput({'email': request.input('email')}).withErrors({
            'email': 'The provided credentials do not match our records.',
        })
```

```python async
from venom import Auth, ctx, redirect
from app.Http.Controllers.Controller import Controller


class LoginController(Controller):
    async def authenticate(this, request: ctx.Request):
        credentials = await request.validate({
            'email': 'required|email',
            'password': 'required',
        })

        if await Auth.attempt(credentials):
            return redirect().intended('/dashboard')

        return redirect().back().withInput({'email': request.input('email')}).withErrors({
            'email': 'The provided credentials do not match our records.',
        })
```

`attempt` takes a dict of credentials. Every key except the password is used to look the user up
(here, by `email`). When a user is found, the password is checked against the stored hash. If
they match, the user is logged in and `attempt` returns `True`; otherwise it returns `False`.

Logging in regenerates the session id, which protects against session fixation. When the stored
hash was made with older settings, `attempt` also rehashes the password and saves it (see
[rehashing](/docs/{{version}}/hashing#determining-if-a-password-needs-to-be-rehashed)).

<a name="specifying-additional-conditions"></a>
### Specifying Additional Conditions

Add any column to the credentials and the user must match it too:

```python
if Auth.attempt({'email': email, 'password': password, 'active': True}):
    # The user is active, not suspended, and exists...
    pass
```

A list or tuple becomes a `whereIn`:

```python
Auth.attempt({'email': email, 'password': password, 'role': ['admin', 'editor']})
```

For anything more involved, pass a callable. It receives the query and adds to it:

```python
Auth.attempt({
    'email': email,
    'password': password,
    'subscribed': lambda query: query.whereNotNull('subscribed_at'),
})
```

> [!WARNING]
> Do not use `email` as a condition for a different purpose: it is the column the user is found
> by. Keys that contain the word `password` are never used as columns.

When the check needs the user itself, use `attemptWhen`. Its callbacks receive the user that
matched the credentials, and every one must return a truthy value:

```python
if Auth.attemptWhen({'email': email, 'password': password},
                    lambda user: not user.isBanned()):
    # Logged in...
    pass
```

`attemptWhen` also takes a list of callbacks and the `remember` flag:

```python
Auth.attemptWhen(credentials, [lambda user: user.active, lambda user: user.email_verified_at], remember=True)
```

<a name="accessing-specific-guard-instances"></a>
### Accessing Specific Guard Instances

`Auth.guard()` returns the guard named in `config/auth.py`, so one application can log in
completely separate kinds of user, with separate models and tables:

```python
if Auth.guard('admin').attempt({'email': email, 'password': password}):
    # ...
    pass
```

Every method on this page works on a named guard: `Auth.guard('admin').user()`,
`Auth.guard('admin').logout()`, and so on.

<a name="remembering-users"></a>
### Remembering Users

To keep a user logged in until they log out, pass `remember=True` to `attempt`:

```python
if Auth.attempt({'email': email, 'password': password}, remember=True):
    # The user is being remembered...
    pass
```

Venom stores a random token in the user's `remember_token` column and sends a long lived
cookie holding the user id, that token and a fingerprint of the password hash. When the session
has expired, the cookie logs the user back in. Changing the password invalidates every remember
cookie issued before the change.

`Auth.viaRemember()` tells you whether the current user was logged in by the cookie:

```python
if Auth.viaRemember():
    # Ask for the password again before showing billing details...
    pass
```

The generated login form already has a "Remember me" checkbox, read with
`request.boolean('remember')`.

<a name="other-authentication-methods"></a>
### Other Authentication Methods

<a name="authenticate-a-user-instance"></a>
#### Authenticate a User Instance

To log in a user you already have, such as one who has just registered, pass it to `login`:

```python
from venom import Auth

Auth.login(user)

# Log the user in and remember them...
Auth.login(user, remember=True)

# Log the user in on a specific guard...
Auth.guard('admin').login(user)
```

```python async
from venom import Auth

await Auth.login(user)

# Log the user in and remember them...
await Auth.login(user, remember=True)

# Log the user in on a specific guard...
await Auth.guard('admin').login(user)
```

The object must use the `Authenticatable` mixin. The generated `User` model already does:

```python
from venom import Authenticatable, HasApiTokens, MustVerifyEmail, Notifiable
from venomorm import Model


class User(Model, Authenticatable, HasApiTokens, MustVerifyEmail, Notifiable):
    fillable = ['name', 'email', 'password']
    hidden = ['password', 'remember_token']
    casts = {'email_verified_at': 'datetime'}
```

<a name="authenticate-a-user-by-id"></a>
#### Authenticate a User by ID

`loginUsingId` logs in the user with the given primary key. It returns the user, or `False`
when there is none:

```python
Auth.loginUsingId(1)

Auth.loginUsingId(1, remember=True)
```

```python async
await Auth.loginUsingId(1)

await Auth.loginUsingId(1, remember=True)
```

<a name="authenticate-a-user-once"></a>
#### Authenticate a User Once

`once` logs a user in for the current request only. Nothing is written to the session and no
cookie is sent:

```python
if Auth.once(credentials):
    # ...
    pass
```

`onceUsingId(1)` does the same by primary key.

<a name="validating-credentials"></a>
#### Validating Credentials

`validate` checks credentials without logging anybody in:

```python
if Auth.validate({'email': email, 'password': password}):
    # The credentials are correct...
    pass
```

After `attempt` or `validate`, `Auth.getLastAttempted()` returns the user the credentials
matched, if any.

<a name="http-basic-authentication"></a>
## HTTP Basic Authentication

HTTP Basic authentication logs users in without a login page. Attach the `auth.basic`
middleware to a route:

```python
Route.get('/profile', [ProfileController, 'show']).middleware('auth.basic')
```

The middleware reads the `Authorization: Basic` header and calls `attempt` with the username as
the `email` and the password as the `password`. On success the user is logged into the session.
On failure the request ends with a `401` and the message "Invalid credentials.".

The first parameter names the guard and the second the column the username is matched against:

```python
Route.get('/reports', [ReportController, 'index']).middleware('auth.basic:web,username')
```

You can call the same check yourself with `Auth.basic()`, which takes the column name:

```python
Auth.basic('username')
```

> [!NOTE]
> The `401` Venom sends does not carry a `WWW-Authenticate` header, so a browser will not pop
> up its own login dialog. HTTP Basic in Venom is meant for scripts and API clients such as
> `curl -u ada@example.com:secret`.

<a name="stateless-http-basic-authentication"></a>
### Stateless HTTP Basic Authentication

To check HTTP Basic credentials on every request without starting a login session, which suits
an API, call `Auth.onceBasic()` from a middleware of your own:

```python
from venom import Auth, Middleware


class AuthenticateOnceWithBasicAuth(Middleware):
    def handle(this, request, next):
        Auth.onceBasic()
        return next(request)
```

`onceBasic` raises `AuthenticationException` when the credentials are missing or wrong. Attach
the class to a route:

```python
from app.Http.Middleware.AuthenticateOnceWithBasicAuth import AuthenticateOnceWithBasicAuth

Route.get('/api/user', lambda request: request.user().toDict()).middleware(AuthenticateOnceWithBasicAuth)
```

Both `basic` and `onceBasic` accept extra conditions as a second argument:
`Auth.onceBasic('email', {'active': True})`.

<a name="logging-out"></a>
## Logging Out

`Auth.logout()` removes the user from the session and forgets the "remember me" cookie. When the
user has a remember token, it is replaced with a new one, so remember cookies on other browsers
stop working too. You should also
invalidate the session and regenerate its CSRF token:

```python
from venom import Auth, ctx, redirect


def logout(this, request: ctx.Request):
    Auth.logout()

    request.session().invalidate()

    request.session().regenerateToken()

    return redirect('/')
```

```python async
from venom import Auth, ctx, redirect


async def logout(this, request: ctx.Request):
    await Auth.logout()

    await request.session().invalidate()

    request.session().regenerateToken()

    return redirect('/')
```

The generated `LoginController.logout` does exactly this.

`Auth.logoutCurrentDevice()` logs the user out of this browser only. Their remember token is left
alone, so other browsers that were remembered stay logged in.

<a name="invalidating-sessions-on-other-devices"></a>
### Invalidating Sessions on Other Devices

When a user changes their password, or thinks their account was used elsewhere, call
`logoutOtherDevices` with their current password:

```python
from venom import Auth

Auth.logoutOtherDevices(request.input('password'))
```

```python async
from venom import Auth

await Auth.logoutOtherDevices(request.input('password'))
```

Venom re-hashes the password and saves it. Because every "remember me" cookie carries a
fingerprint of the old hash, the cookies other devices hold stop working. If the current browser
was remembered, it gets a fresh cookie. Confirm the password the user typed (with `Hash.check`) before you call it.

> [!WARNING]
> Sessions that are already open on other devices are not ended; only their remember cookies are.
> Venom has no equivalent of Laravel's `AuthenticateSession` middleware yet.

<a name="requiring-a-verified-email-address"></a>
## Requiring a Verified Email Address

A user model that mixes in `MustVerifyEmail` has three methods:

```python
user.hasVerifiedEmail()          # True when email_verified_at is set
user.markEmailAsVerified()       # sets email_verified_at to now and saves
user.getEmailForVerification()   # the user's email
```

The `verified` middleware lets only verified users through. A user without a verified address is
redirected to the route named `verification.notice` (or `/email/verify`); a JSON request, and
any request to a route in `routes/api.py`, gets a `403` with a JSON `message`:

```python
Route.get('/billing', [BillingController, 'index']).middleware('auth', 'verified')
```

Pass a different route name as the parameter: `verified:account.verify`.

> [!NOTE]
> Venom does not yet generate the verification controller, the signed verification link or
> the "verify your email" notification that Laravel ships. `Auth.routes(verify=True)` registers
> the `verification.notice`, `verification.verify` and `verification.send` routes, but you write
> `app/Http/Controllers/Auth/VerificationController.py` (with `show`, `verify` and `resend`)
> yourself.

<a name="password-confirmation"></a>
## Password Confirmation

Some pages deserve one more check that the person at the keyboard is the account's owner: billing settings, deleting the account, turning two-factor authentication off. Venom can ask for the password again before such a page, and remember the answer for a while so it does not ask on every click.

`venom install:two-factor` writes the confirmation page and its controller along with the two-factor pages. It adds two routes, which you can also register on their own:

```python
from venom import Auth

Auth.confirmPasswordRoutes()
```

| Method | URI | Name |
|---|---|---|
| GET | `/confirm-password` | `password.confirm` |
| POST | `/confirm-password` | |

<a name="protecting-routes-with-password-confirmation"></a>
### Protecting Routes

Put the `password.confirm` middleware on any route that needs a recent password. A visitor who has not confirmed lately is sent to the `password.confirm` route, and brought back to the page they wanted once the password checks out:

```python
from venom import Route

Route.get('/settings/billing', [BillingController, 'show']).middleware('auth', 'password.confirm')
```

A request that expects JSON gets a `423` response with the message "Password confirmation required." instead of a redirect.

<a name="password-confirmation-timeout"></a>
### Changing the Timeout

A confirmation lasts three hours. Change it for the whole application with `password_timeout`, in seconds, in `config/auth.py`:

```python
config = {
    # ...
    'password_timeout': 10800,
}
```

One route can ask for a fresher confirmation. The middleware's first parameter is the name of the route to send the visitor to, and the second is the number of seconds:

```python
Route.delete('/account', [AccountController, 'destroy']).middleware('auth', 'password.confirm:password.confirm,300')
```

<a name="confirming-the-password"></a>
### Confirming the Password

The generated controller checks the password and calls `markPasswordConfirmed`, which stores the time in the session. Call it from your own code after any check you trust:

```python
from venom import Hash, ctx, markPasswordConfirmed, public, redirect
from app.Http.Controllers.Controller import Controller


class ConfirmPasswordController(Controller):
    @public
    def store(this, request: ctx.Request):
        if not Hash.check(request.string('password'), request.user().password):
            return redirect().back().withErrors({'password': 'The password is incorrect.'})

        markPasswordConfirmed(request)

        return redirect().intended('/dashboard')
```

```python async
from venom import Hash, ctx, markPasswordConfirmed, public, redirect
from app.Http.Controllers.Controller import Controller


class ConfirmPasswordController(Controller):
    @public
    async def store(this, request: ctx.Request):
        if not await Hash.check(request.string('password'), (await request.user()).password):
            return redirect().back().withErrors({'password': 'The password is incorrect.'})

        markPasswordConfirmed(request)

        return redirect().intended('/dashboard')
```

<a name="two-factor-authentication"></a>
## Two-Factor Authentication

With two-factor authentication, a password is not enough to log in: the user also types a six-digit code from an authenticator app on their phone, such as Google Authenticator, 1Password or Authy. The codes follow the TOTP standard, so any authenticator app works, and Venom needs no outside service to check them.

<a name="installing-two-factor-authentication"></a>
### Installation

After [`make:auth`](#generating-the-scaffolding) or the [starter kit](/docs/{{version}}/starter-kits), run one command, then migrate:

```shell
venom install:two-factor

venom migrate
```

The command:

- writes `TwoFactorChallengeController`, `TwoFactorController` and `ConfirmPasswordController` into `app/Http/Controllers/Auth`;
- writes their three views into `resources/views/auth`, styled to match the starter kit when your app uses it;
- writes a migration that adds `two_factor_secret`, `two_factor_recovery_codes` and `two_factor_confirmed_at` to the `users` table;
- adds the `TwoFactorAuthenticatable` mixin to your `User` model;
- adds the two-factor step to your `LoginController`, and the routes to `routes/web.py`.

It never overwrites a file you have changed unless you pass `--force`.

To show a QR code the user can scan, install the extra that draws it. Without it, the settings page shows the key for the user to type into their app:

```shell
pip install "venom-framework[two-factor]"
```

<a name="the-two-factor-routes"></a>
### The Routes

`Auth.twoFactorRoutes()` registers these routes. The ones that change a security setting ask for a [recent password](#password-confirmation):

| Method | URI | Name | What it does |
|---|---|---|---|
| GET | `/two-factor-challenge` | `two-factor.login` | the code form shown during login |
| POST | `/two-factor-challenge` | | checks the code and logs the user in |
| GET | `/user/two-factor` | `two-factor.settings` | the settings page |
| POST | `/user/two-factor` | `two-factor.enable` | starts setting it up |
| POST | `/user/two-factor/confirm` | `two-factor.confirm` | confirms the first code |
| POST | `/user/two-factor/recovery-codes` | `two-factor.recovery-codes` | makes new recovery codes |
| DELETE | `/user/two-factor` | `two-factor.disable` | turns it off |

<a name="enabling-two-factor-authentication"></a>
### How a User Turns It On

1. On the settings page the user clicks to enable two-factor authentication. Venom makes a secret key, stores it encrypted, and shows it as a QR code.
2. The user scans the code with their authenticator app and types the six digits the app shows.
3. When the code is right, two-factor authentication is on, and the page shows eight recovery codes to keep somewhere safe.

Until step 3 succeeds, nothing changes at login, so a user who abandons the setup is never locked out.

The mixin gives the `User` model the methods behind those steps, for when you build your own pages:

```python
user.enableTwoFactorAuthentication()         # step 1: makes the secret and recovery codes

user.twoFactorQrCodeSvg()                    # the QR code, as SVG markup
user.twoFactorQrCodeUrl()                    # the otpauth:// address inside the QR code

user.confirmTwoFactorAuthentication(code)    # step 2: True when the code is right

user.hasEnabledTwoFactorAuthentication()     # True once confirmed
user.hasPendingTwoFactorAuthentication()     # True between steps 1 and 3

user.recoveryCodes()                         # the unused recovery codes
user.generateNewRecoveryCodes()

user.disableTwoFactorAuthentication()
```

```python async
await user.enableTwoFactorAuthentication()         # step 1: makes the secret and recovery codes

user.twoFactorQrCodeSvg()                               # the QR code, as SVG markup
user.twoFactorQrCodeUrl()                               # the otpauth:// address inside the QR code

await user.confirmTwoFactorAuthentication(code)    # step 2: True when the code is right

user.hasEnabledTwoFactorAuthentication()                # True once confirmed
user.hasPendingTwoFactorAuthentication()                # True between steps 1 and 3

user.recoveryCodes()                                    # the unused recovery codes
await user.generateNewRecoveryCodes()

await user.disableTwoFactorAuthentication()
```

<a name="the-two-factor-challenge"></a>
### Logging In

The login controller asks one question before it logs anyone in: do these credentials belong to a user with two-factor authentication on? If so, it sends them to the code form instead:

```python
from venom import Auth, TwoFactor, ctx, public, redirect


@public
def login(this, request: ctx.Request):
    credentials = {'email': request.input('email'), 'password': request.input('password')}

    if TwoFactor.required(credentials):
        return TwoFactor.challenge(request, remember=request.boolean('remember'))

    if Auth.attempt(credentials, remember=request.boolean('remember')):
        request.session().regenerate()
        return redirect().intended('/dashboard')

    ...
```

```python async
from venom import Auth, TwoFactor, ctx, public, redirect


@public
async def login(this, request: ctx.Request):
    credentials = {'email': request.input('email'), 'password': request.input('password')}

    if await TwoFactor.required(credentials):
        return await TwoFactor.challenge(request, remember=request.boolean('remember'))

    if await Auth.attempt(credentials, remember=request.boolean('remember')):
        await request.session().regenerate()
        return redirect().intended('/dashboard')

    ...
```

`TwoFactor.required` checks the password without logging the user in. `TwoFactor.challenge` remembers who is half-way through and redirects to the `two-factor.login` route. There, `TwoFactor.attempt` finishes the login when the code, or a recovery code, is right:

```python
if TwoFactor.attempt(request, code=request.input('code'), recoveryCode=request.input('recovery_code')):
    return redirect().intended('/dashboard')
```

```python async
if await TwoFactor.attempt(request, code=request.input('code'), recoveryCode=request.input('recovery_code')):
    return redirect().intended('/dashboard')
```

A code works once. Venom remembers the last code each user spent, so a code read over someone's shoulder cannot be used a second time, and the form is rate limited to five tries a minute.

This catches honest users too: someone who logs in and goes straight on to a page that asks for a code again, such as one that turns two-factor authentication off, types the code still on their screen and is refused. The code is right, so do not tell them it is wrong. `twoFactorCodeWasUsed` tells the two cases apart, and the challenge page `venom install:two-factor` writes already uses it:

```python
if not user.verifyTwoFactorCode(code):
    if user.twoFactorCodeWasUsed(code):
        abort(422, 'You have already used that code. Wait for the next one in your app, then try again.')
    abort(422, 'That code is not valid.')
```

```python async
if not await user.verifyTwoFactorCode(code):
    if await user.twoFactorCodeWasUsed(code):
        abort(422, 'You have already used that code. Wait for the next one in your app, then try again.')
    abort(422, 'That code is not valid.')
```

<a name="recovery-codes"></a>
### Recovery Codes

A user who loses their phone logs in with one of their recovery codes instead of an app code. Each recovery code works once and is replaced by a new one when it is used, so the user always has eight. They can make a fresh set from the settings page at any time; the old set stops working.

<a name="adding-custom-guards"></a>
## Adding Custom Guards

`Auth.extend` adds a guard driver. Call it from the `boot` method of a service provider. The
factory receives the guard's name, its settings from `config/auth.py` and the request's auth
scope (which carries `request`, `session`, `cookies` and the `manager`), and returns a guard:

```python
from venom import Auth, ServiceProvider, public
from venom_auth import Guard


class ApiKeyGuard(Guard):
    def resolveUser(this):
        key = this.request.header('x-api-key') if this.request else None
        if not key:
            return None
        return this.provider.retrieveByCredentials({'api_key': key})


class AuthServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Auth.extend('api-key', lambda name, settings, scope: ApiKeyGuard(
            name, scope.manager.createUserProvider(settings.get('provider')), scope.request))
```

Then use the driver in `config/auth.py`:

```python
'guards': {
    'partners': {'driver': 'api-key', 'provider': 'users'},
},
```

A guard subclass only has to implement `resolveUser`, returning the user or `None`. `Guard`
gives it `user`, `check`, `guest`, `id`, `authenticate`, `setUser`, `validate`, and the helpers
`bearerToken()` and `basicCredentials()`. To support `attempt`, `login` and `logout`, extend
`StatefulGuard` instead.

<a name="closure-request-guards"></a>
### Closure Request Guards

The quickest custom guard is a callback. `Auth.viaRequest` registers a driver whose callback
receives the request and the guard's user provider and returns the user or `None`:

```python
from venom import Auth

Auth.viaRequest('custom-token', lambda request, provider: provider.retrieveByCredentials({
    'api_token': request.query('token'),
}) if request.query('token') else None)
```

```python
'guards': {
    'api': {'driver': 'custom-token', 'provider': 'users'},
},
```

<a name="adding-custom-user-providers"></a>
## Adding Custom User Providers

If your users live somewhere other than a model, such as another service's API, write a user
provider and register it with `Auth.provider`. The factory receives the provider's settings:

```python
from venom import Auth, ServiceProvider, public
from venom_auth import GenericUser, Hash, UserProvider


class LdapUserProvider(UserProvider):
    def __init__(this, settings):
        this.directory = connectToDirectory(settings['host'])

    def retrieveById(this, identifier):
        row = this.directory.find(identifier)
        return GenericUser(row) if row else None

    def retrieveByToken(this, identifier, token):
        return None

    def updateRememberToken(this, user, token):
        pass

    def retrieveByCredentials(this, credentials):
        row = this.directory.findByEmail(credentials.get('email'))
        return GenericUser(row) if row else None

    def validateCredentials(this, user, credentials):
        return this.directory.bind(user.email, credentials['password'])


class AuthServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Auth.provider('ldap', lambda settings: LdapUserProvider(settings))
```

```python
'providers': {
    'users': {'driver': 'ldap', 'host': env('LDAP_HOST')},
},
```

<a name="the-user-provider-contract"></a>
### The User Provider Contract

A `UserProvider` has these methods:

| Method | What it does |
| --- | --- |
| `retrieveById(identifier)` | The user with that primary key, or `None` |
| `retrieveByToken(identifier, token)` | The user whose remember token matches, for "remember me" |
| `updateRememberToken(user, token)` | Store a new remember token |
| `retrieveByCredentials(credentials)` | The user matching the credentials, ignoring the password |
| `validateCredentials(user, credentials)` | `True` when `credentials['password']` is the user's password |
| `rehashPasswordIfRequired(user, credentials, force=False)` | Optional: rehash an outdated password hash |

<a name="the-authenticatable-contract"></a>
### The Authenticatable Contract

The `Authenticatable` mixin reads the columns a VenomORM model already has. Override a getter
when your columns are named differently:

| Method | Default |
| --- | --- |
| `getAuthIdentifierName()` | The model's primary key name (`id`) |
| `getAuthIdentifier()` | The primary key's value |
| `getAuthPasswordName()` | `'password'` |
| `getAuthPassword()` | The hashed password |
| `getRememberTokenName()` | `'remember_token'` |
| `getRememberToken()` / `setRememberToken(value)` | Read and write that column |

```python
class User(Model, Authenticatable):
    def getAuthPasswordName(this):
        return 'password_hash'
```

<a name="events"></a>
## Events

Every guard reports what it does. `Auth.listen` hears an event from every guard, so call it from a
service provider's `boot` method:

```python
from venom import Auth, Log

Auth.listen('login', lambda user, remember: Log.info(f'{user.email} logged in'))
Auth.listen('failed', lambda user, credentials: Log.warning(f"Failed login for {credentials.get('email')}"))
```

| Event | Callback arguments | When |
| --- | --- | --- |
| `attempting` | `credentials, remember` | `attempt` or `attemptWhen` starts |
| `validated` | `user` | The credentials matched a user |
| `failed` | `user, credentials` | The attempt failed (`user` is `None` when nobody matched) |
| `login` | `user, remember` | A user logged in, including through the remember cookie |
| `authenticated` | `user` | A guard found the current user for this request |
| `logout` | `user` | A user logged out |

Listen to `'*'` to hear everything. The callback then receives the event name first:

```python
Auth.listen('*', lambda event, *payload: Log.debug(f'auth: {event}'))
```

> [!NOTE]
> These are callbacks on the auth manager, not classes in Venom's event system, so there is
> nothing to register in an event service provider.
