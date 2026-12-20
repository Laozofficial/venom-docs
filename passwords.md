# Resetting Passwords

- [Introduction](#introduction)
    - [Model Preparation](#model-preparation)
    - [Database Preparation](#database-preparation)
    - [Configuration](#configuration)
- [Routing](#routing)
    - [Requesting the Password Reset Link](#requesting-the-password-reset-link)
    - [Resetting the Password](#resetting-the-password)
- [Sending the Reset Link](#sending-the-reset-link)
    - [Using a Callback](#using-a-callback)
    - [Using a Notification](#using-a-notification)
- [Statuses and Messages](#statuses-and-messages)
- [Deleting Expired Tokens](#deleting-expired-tokens)
- [Customization](#customization)
    - [Multiple Password Brokers](#multiple-password-brokers)
    - [The Email Address](#the-email-address)
    - [Working With Tokens Directly](#working-with-tokens-directly)
    - [Custom Token Storage](#custom-token-storage)

<a name="introduction"></a>
## Introduction

Most web applications let users reset a forgotten password. Rather than building that again for
every application, Venom gives you a password broker, `Password`, that creates reset tokens,
stores them safely, checks them and throttles requests, in the shape of Laravel's.

> [!NOTE]
> Want to get started fast? `venom make:auth` generates the whole flow: the forms, the routes
> and the `ForgotPasswordController` and `ResetPasswordController` described on this page. See
> the [authentication quickstart](/docs/{{version}}/authentication#authentication-quickstart).

<a name="model-preparation"></a>
### Model Preparation

Before using the password reset features, make sure your `app.Models.User` model mixes in
`Authenticatable` and has an `email` column. The model `make:auth` writes already does:

```python
from venom import Authenticatable, HasApiTokens, MustVerifyEmail, Notifiable
from venomorm import Model


class User(Model, Authenticatable, HasApiTokens, MustVerifyEmail, Notifiable):
    fillable = ['name', 'email', 'password']
    hidden = ['password', 'remember_token']
    casts = {'email_verified_at': 'datetime'}
```

<a name="database-preparation"></a>
### Database Preparation

Reset tokens are stored in a table. The users migration that `make:auth` generates creates it
alongside the `users` table:

```python
with Schema.create('password_reset_tokens') as table:
    table.string('email').primary()
    table.string('token')
    table.timestamp('created_at').nullable()
```

There is one row per email address. Asking for a new link replaces the old token, and the token
column holds a hash of the token, never the token itself, so a leaked table cannot be used to
reset anybody's password.

<a name="configuration"></a>
### Configuration

The `passwords` block of `config/auth.py` configures each broker:

```python
'defaults': {'guard': 'web', 'passwords': 'users'},

'passwords': {
    'users': {
        'provider': 'users',
        'table': 'password_reset_tokens',
        'expire': 60,
        'throttle': 60,
    },
},
```

| Key | Meaning | Default |
| --- | --- | --- |
| `provider` | The [user provider](/docs/{{version}}/authentication#user-providers) the broker finds users with | the default provider |
| `table` | The table the tokens are stored in | `password_reset_tokens` |
| `connection` | The database connection to use | the default connection |
| `expire` | Minutes a token stays valid | `60` |
| `throttle` | Seconds a user must wait before asking for another link (`0` turns it off) | `60` |

`defaults.passwords` names the broker `Password` uses when you do not name one.

> [!NOTE]
> Tokens are stored through the database connection your ORM's bridge registers. A Venom app
> without one keeps tokens in memory, which only suits tests: they vanish when the process ends.

<a name="routing"></a>
## Routing

Resetting a password takes four routes: one shows a form asking for the email address, one sends
the link, one shows the "choose a new password" form the link points to, and one saves the new
password. `Auth.routes()` registers all four:

| Method | URI | Name |
| --- | --- | --- |
| GET | `/forgot-password` | `password.request` |
| POST | `/forgot-password` | `password.email` |
| GET | `/reset-password/{token}` | `password.reset` |
| POST | `/reset-password` | `password.update` |

The rest of this section shows what the generated controllers do, so you can write your own.

<a name="requesting-the-password-reset-link"></a>
### Requesting the Password Reset Link

<a name="the-password-reset-link-request-form"></a>
#### The Password Reset Link Request Form

The first route returns a view with a form for the email address:

```python
from venom import Route

Route.view('/forgot-password', 'auth.forgot-password').middleware('guest').name('password.request')
```

```fang
<form method="post" action="/forgot-password">
    @csrf
    <label for="email">Email</label>
    <input id="email" type="email" name="email" value="{{ old('email') }}" required>
    @error('email')<p class="error">{{ $message }}</p>@enderror
    <button type="submit">Email password reset link</button>
</form>
```

<a name="handling-the-form-submission"></a>
#### Handling the Form Submission

The second route validates the address and asks the broker to send the link:

```python
from venom import Password, Route, ctx, redirect


@Route.post('/forgot-password').middleware('guest').name('password.email')
def sendResetLink(request: ctx.Request):
    request.validate({'email': 'required|email'})

    status = Password.sendResetLink(request.only('email'), deliverResetLink)

    if status == Password.RESET_LINK_SENT:
        return redirect().back().with_('status', Password.message(status))

    return redirect().back().withInput(request.only('email')).withErrors({'email': Password.message(status)})
```

```python async
from venom import Password, Route, ctx, redirect


@Route.post('/forgot-password').middleware('guest').name('password.email')
async def sendResetLink(request: ctx.Request):
    await request.validateAsync({'email': 'required|email'})

    status = await Password.sendResetLinkAsync(request.only('email'), deliverResetLink)

    if status == Password.RESET_LINK_SENT:
        return redirect().back().with_('status', Password.message(status))

    return redirect().back().withInput(request.only('email')).withErrors({'email': Password.message(status)})
```

`sendResetLink` finds the user by the credentials you pass (every key is a column), refuses if a
link was sent to them less than `throttle` seconds ago, creates a token and hands the user and the
plain token to your callback (see [sending the reset link](#sending-the-reset-link)). It returns a
status string, compared against the constants on `Password`.

<a name="resetting-the-password"></a>
### Resetting the Password

<a name="the-password-reset-form"></a>
#### The Password Reset Form

The link in the email points at the `password.reset` route, with the token in the URL and the
email address in the query string. That route shows the form:

```python
@Route.get('/reset-password/{token}').middleware('guest').name('password.reset')
def showResetForm(request: ctx.Request, token: str):
    return view('auth.reset-password', {'token': token, 'email': request.query('email')})
```

The form sends the token back in a hidden field:

```fang
<form method="post" action="/reset-password">
    @csrf
    <input type="hidden" name="token" value="{{ $token }}">
    <input type="email" name="email" value="{{ old('email', $email) }}" required>
    <input type="password" name="password" required>
    <input type="password" name="password_confirmation" required>
    <button type="submit">Reset password</button>
</form>
```

<a name="handling-the-reset-submission"></a>
#### Handling the Form Submission

The last route checks the token and saves the new password:

```python
from venom import Auth, Hash, Password, Route, ctx, redirect


@Route.post('/reset-password').middleware('guest').name('password.update')
def resetPassword(request: ctx.Request):
    request.validate({
        'token': 'required',
        'email': 'required|email',
        'password': 'required|min:8|confirmed',
    })

    def saveNewPassword(user, password):
        user.password = Hash.make(password)
        user.setRememberToken(None)
        user.save()
        Auth.login(user)

    status = Password.reset(request.only('email', 'password', 'token'), saveNewPassword)

    if status == Password.PASSWORD_RESET:
        return redirect('/login').with_('status', Password.message(status))

    return redirect().back().withInput(request.only('email', 'token')).withErrors({'email': Password.message(status)})
```

```python async
from venom import Auth, Hash, Password, Route, ctx, redirect


@Route.post('/reset-password').middleware('guest').name('password.update')
async def resetPassword(request: ctx.Request):
    await request.validateAsync({
        'token': 'required',
        'email': 'required|email',
        'password': 'required|min:8|confirmed',
    })

    # The callback runs on a worker thread, so it stays sync
    def saveNewPassword(user, password):
        user.password = Hash.make(password)
        user.setRememberToken(None)
        user.save()
        Auth.login(user)

    status = await Password.resetAsync(request.only('email', 'password', 'token'), saveNewPassword)

    if status == Password.PASSWORD_RESET:
        return redirect('/login').with_('status', Password.message(status))

    return redirect().back().withInput(request.only('email', 'token')).withErrors({'email': Password.message(status)})
```

`Password.reset` finds the user by the credentials other than `token`, `password` and
`password_confirmation`, and checks that the token belongs to them and has not expired. When
everything is valid it calls your callback with the user and the new plain password, deletes the
token so it cannot be used twice, and returns `Password.PASSWORD_RESET`.

Hashing and saving the password is the callback's job. Clearing the remember token, as above,
logs the user out of every browser that was remembered with the old password.

<a name="sending-the-reset-link"></a>
## Sending the Reset Link

The broker creates the token. How the link reaches the user is up to you, in one of two ways.

<a name="using-a-callback"></a>
### Using a Callback

Pass a callable as the second argument of `sendResetLink`. It receives the user and the plain
token. Build the link with the `password.reset` route and send it however you like:

```python
from urllib.parse import urlencode

from venom import Mail, route, url
from app.Mail import ResetPasswordMail


def deliverResetLink(user, token):
    link = url(route('password.reset', {'token': token})) + '?' + urlencode({'email': user.email})
    Mail.to(user.email).send(ResetPasswordMail(link))
```

> [!NOTE]
> The `ForgotPasswordController` that `make:auth` generates prints the link to the console in
> its `sendResetLink` method, so the flow works before mail is configured. Replace that method's
> body with a real delivery before going live.

<a name="using-a-notification"></a>
### Using a Notification

When you leave the callback out, the broker calls the user's `sendPasswordResetNotification`
method with the token, as Laravel does. Venom does not ship a reset notification, so define the
method on your model and send a [notification](/docs/{{version}}/notifications) of your own:

```python
from urllib.parse import urlencode

from venom import MailMessage, Notification, public, route, url


class ResetPasswordNotification(Notification):
    def __init__(this, token):
        this.token = token

    @public
    def via(this, notifiable):
        return ['mail']

    @public
    def toMail(this, notifiable):
        link = url(route('password.reset', {'token': this.token})) + '?' + urlencode({'email': notifiable.email})
        return (MailMessage()
                .subject('Reset your password')
                .line('You are receiving this email because we received a password reset request for your account.')
                .action('Reset Password', link)
                .line('This password reset link will expire in 60 minutes.')
                .line('If you did not request a password reset, no further action is required.'))
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

```python
from venom import Authenticatable, Notifiable
from venomorm import Model
from app.Notifications.ResetPasswordNotification import ResetPasswordNotification


class User(Model, Authenticatable, Notifiable):
    def sendPasswordResetNotification(this, token):
        this.notify(ResetPasswordNotification(token))
```

Now the controller needs no callback:

```python
status = Password.sendResetLink(request.only('email'))
```

`venom make:notification ResetPasswordNotification` generates the notification class to start
from.

<a name="statuses-and-messages"></a>
## Statuses and Messages

`sendResetLink` and `reset` return one of these strings. `Password.message(status)` turns one into
the English sentence the generated views show:

| Constant | Value | `Password.message()` |
| --- | --- | --- |
| `Password.RESET_LINK_SENT` | `passwords.sent` | We have emailed your password reset link. |
| `Password.PASSWORD_RESET` | `passwords.reset` | Your password has been reset. |
| `Password.INVALID_USER` | `passwords.user` | We can't find a user with that email address. |
| `Password.INVALID_TOKEN` | `passwords.token` | This password reset token is invalid. |
| `Password.RESET_THROTTLED` | `passwords.throttled` | Please wait before retrying. |

The values are Laravel's translation keys, so `__(status)` gives the same sentence, read from the
`passwords` language file. The controllers `venom make:auth` writes use `__(status)`, so they show
your own wording once you [publish the language files](/docs/{{version}}/localization#publishing-the-language-files)
and edit `lang/en/passwords.py`. `Password.message(status)` always answers in the built-in English.

> [!WARNING]
> Answering "We can't find a user with that email address" tells a visitor which addresses have
> accounts. If that matters for your application, show the `RESET_LINK_SENT` message for
> `INVALID_USER` too.

<a name="deleting-expired-tokens"></a>
## Deleting Expired Tokens

Expired tokens stay in the table until they are replaced. Delete them with the
`auth:clear-resets` command:

```shell
venom auth:clear-resets
```

Name a broker to clear another broker's tokens:

```shell
venom auth:clear-resets admins
```

To keep the table tidy, put the command on the [schedule](/docs/{{version}}/scheduling) in
`routes/console.py`:

```python
from venom import Schedule

Schedule.command('auth:clear-resets').everyFifteenMinutes()
```

<a name="customization"></a>
## Customization

<a name="multiple-password-brokers"></a>
### Multiple Password Brokers

An application with several kinds of user, each with its own provider, defines one broker per
provider:

```python
'passwords': {
    'users': {'provider': 'users', 'table': 'password_reset_tokens', 'expire': 60, 'throttle': 60},
    'admins': {'provider': 'admins', 'table': 'admin_password_reset_tokens', 'expire': 15, 'throttle': 60},
},
```

`Password.broker()` returns a named broker; every method on this page works on it:

```python
status = Password.broker('admins').sendResetLink({'email': email}, deliverAdminLink)
```

<a name="the-email-address"></a>
### The Email Address

Tokens are keyed by the user's `email` attribute. When the address lives in another column,
define `getEmailForPasswordReset` on the model:

```python
class User(Model, Authenticatable):
    def getEmailForPasswordReset(this):
        return this.contact_email
```

<a name="working-with-tokens-directly"></a>
### Working With Tokens Directly

The broker's lower level methods are there when you build a flow of your own, such as resetting
a password from an admin panel or a mobile app:

```python
broker = Password.broker()

user = broker.getUser({'email': 'ada@example.com'})     # find the user (or None)
token = broker.createToken(user)                        # a new plain token; the hash is stored
broker.tokenExists(user, token)                         # True while it is valid
broker.deleteToken(user)                                # forget it
```

`Password.reset` is `getUser`, `tokenExists`, your callback and `deleteToken` in a row.

<a name="custom-token-storage"></a>
### Custom Token Storage

To keep tokens somewhere other than a database table, write a repository with `create(user)`,
`exists(user, token)`, `recentlyCreatedToken(user)`, `delete(user)` and `deleteExpired()`, and give
an instance to the broker's config under `repository`:

```python
from venom_auth.passwords import TokenRepository


class CacheTokenRepository(TokenRepository):
    ...


'passwords': {
    'users': {'provider': 'users', 'repository': CacheTokenRepository()},
},
```

`venom_auth.passwords` also has the two repositories Venom uses itself:
`DatabaseTokenRepository` and `MemoryTokenRepository`.
