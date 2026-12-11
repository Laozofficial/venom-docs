# Starter Kit

- [Introduction](#introduction)
- [Installing the Kit](#installing-the-kit)
    - [What It Writes](#what-it-writes)
    - [The Routes](#the-routes)
- [Tailwind](#tailwind)
- [The Form Components](#the-form-components)
- [The Profile Page](#the-profile-page)
- [Testing Your Pages](#testing-your-pages)
- [Without Node](#without-node)

<a name="introduction"></a>
## Introduction

The starter kit gives a new application the pages almost every application needs: login,
registration, password reset, a dashboard for logged-in users and a profile page where a user
changes their name, email and password or deletes their account. The pages are Fang views
styled with [Tailwind CSS](https://tailwindcss.com), built by
[Vite](/docs/{{version}}/vite). Every file lands in your project, so the kit is a starting
point you edit, not a package you configure.

<a name="installing-the-kit"></a>
## Installing the Kit

Run the command in a fresh application, then migrate, install the JavaScript packages and
start both servers:

```shell
venom install:starter-kit
venom migrate

npm install
npm run dev

venom serve
```

Open `/register` in your browser and create an account. You land on `/dashboard`.

Files that already exist are skipped. Pass `--force` to overwrite them:

```shell
venom install:starter-kit --force
```

> [!NOTE]
> The kit writes VenomORM models and migrations, so it needs VenomORM installed, and its pages
> need Node.js to build their styles. See [Without Node](#without-node) for the plain
> alternative.

<a name="what-it-writes"></a>
### What It Writes

| File | What it is |
| --- | --- |
| `app/Models/User.py` | The user model |
| `app/Http/Controllers/Auth/*.py` | Login, registration, forgot password and reset password controllers |
| `app/Http/Controllers/ProfileController.py` | The profile page: save, change password, delete account |
| `database/migrations/..._create_users_table.py` | The `users` and `password_reset_tokens` tables, when the project has none |
| `config/auth.py`, `config/hashing.py`, `config/session.py` | Configuration, when the files do not exist yet |
| `resources/views/layouts/app.fang.html` | The layout for logged-in pages, with the navigation bar |
| `resources/views/layouts/guest.fang.html` | The layout for the login and registration pages |
| `resources/views/auth/*.fang.html` | `login`, `register`, `forgot-password` and `reset-password` |
| `resources/views/dashboard.fang.html` | The page a user lands on after logging in |
| `resources/views/profile/edit.fang.html` | The profile page |
| `resources/views/components/*.fang.html` | The [form components](#the-form-components) |

The controllers in `Auth` are the same ones [`make:auth`](/docs/{{version}}/authentication#generating-the-scaffolding)
writes, with `redirectTo` set to `/dashboard`. A `sessions` migration is written only when no
migration of yours creates that table already.

<a name="the-routes"></a>
### The Routes

The command adds this to `routes/web.py`:

```python
from app.Http.Controllers.ProfileController import ProfileController

Auth.routes()

with Route.middleware('auth').group():
    Route.get('/dashboard', lambda: view('dashboard')).name('dashboard')
    Route.get('/profile', [ProfileController, 'edit']).name('profile.edit')
    Route.patch('/profile', [ProfileController, 'update']).name('profile.update')
    Route.put('/password', [ProfileController, 'updatePassword']).name('password.change')
    Route.delete('/profile', [ProfileController, 'destroy']).name('profile.destroy')
```

`Auth.routes()` registers login, logout, registration and password reset; the
[authentication documentation](/docs/{{version}}/authentication#the-generated-routes) lists
them. Add your own pages inside the `auth` group.

A logged-in user who opens a guest page such as `/login` is sent to the route named
`dashboard`. When there is no such route, the `guest` middleware uses the route named `home`.

<a name="tailwind"></a>
## Tailwind

The command sets Tailwind up in three places, and leaves each alone when Tailwind is already
there:

- `package.json` gains `tailwindcss` and `@tailwindcss/vite`.
- `vite.config.js` gains the Tailwind plugin, next to the `venom` plugin.
- `resources/css/app.css` starts with the Tailwind import. Styles you already had stay below it.

```css
@import 'tailwindcss';

/* Tailwind reads your views to learn which classes you use. */
@source '../views';
```

Both layouts load the stylesheet with `@vite(['resources/css/app.css', 'resources/js/app.js'])`.
While `npm run dev` runs, a class you add to a view shows in the browser at once. Before you
deploy, run `npm run build`; the [Vite documentation](/docs/{{version}}/vite) covers the rest.

> [!WARNING]
> If a page shows a `ViteError` about a missing manifest, neither `npm run dev` nor
> `npm run build` has run yet. Run one of them.

<a name="the-form-components"></a>
## The Form Components

The pages are built from five small [components](/docs/{{version}}/fang#components) in
`resources/views/components`. Use them in your own forms:

```blade
<div>
    <x-input-label for="title" value="Title" />
    <x-text-input id="title" type="text" name="title" :value="old('title', $post->title)" required />
    <x-input-error field="title" />
</div>

<x-primary-button>Save</x-primary-button>
<x-danger-button>Delete</x-danger-button>
```

| Component | What it renders |
| --- | --- |
| `<x-input-label>` | A `<label>`. The text comes from `value` or from the slot. |
| `<x-text-input>` | An `<input>`. Every attribute you pass is kept. |
| `<x-input-error field="...">` | The validation message for that field, when there is one. |
| `<x-primary-button>` | The main submit button. |
| `<x-danger-button>` | A red submit button for actions that destroy something. |

Each one merges the classes you pass with its own, so `<x-text-input class="w-40" />` works.
To restyle the whole kit, edit the class list inside the component file once.

<a name="the-profile-page"></a>
## The Profile Page

`ProfileController` has four actions. Each one is short, and each is yours to change:

```python
def update(this, request: ctx.Request):
    user = request.user()
    validated = request.validate({
        'name': ['required', 'string', 'max:255'],
        'email': ['required', 'string', 'lowercase', 'email', 'max:255', Rule.unique('users').ignore(user.id)],
    })
    user.fill(validated)
    if user.isDirty('email'):
        user.email_verified_at = None
    user.save()
    return redirect().route('profile.edit').with_('status', 'Your profile was saved.')
```

- `update` saves the name and email. A changed email is marked unverified again.
- `updatePassword` asks for the current password before it stores the new one.
- `destroy` asks for the password, logs the user out and deletes the account.

To add a field to the profile, add an input to `profile/edit.fang.html`, a rule to `update`,
and the column to the model's `fillable` list.

<a name="testing-your-pages"></a>
## Testing Your Pages

A test should not need a Vite build. Call `this.withoutVite()` and `@vite` writes nothing:

```python
from venom.testing import TestCase


class DashboardTest(TestCase):
    def test_a_guest_is_sent_to_login(this):
        this.withoutVite()
        this.get('/dashboard').assertRedirect('/login')
```

<a name="without-node"></a>
## Without Node

When you would rather not install Node.js, use
[`venom make:auth`](/docs/{{version}}/authentication#generating-the-scaffolding) instead. It
writes the same login, registration and password reset flow with a small built-in stylesheet
and no build step. It has no dashboard layout and no profile page.
