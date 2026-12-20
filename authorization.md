# Authorization

- [Introduction](#introduction)
- [Gates](#gates)
    - [Writing Gates](#writing-gates)
    - [Authorizing Actions](#authorizing-actions-via-gates)
    - [Gate Responses](#gate-responses)
    - [Intercepting Gate Checks](#intercepting-gate-checks)
    - [Resource Gates](#resource-gates)
- [Creating Policies](#creating-policies)
    - [Generating Policies](#generating-policies)
    - [Registering Policies](#registering-policies)
- [Writing Policies](#writing-policies)
    - [Policy Methods](#policy-methods)
    - [Policy Responses](#policy-responses)
    - [Methods Without Models](#methods-without-models)
    - [Guest Users](#guest-users)
    - [Policy Filters](#policy-filters)
- [Authorizing Actions Using Policies](#authorizing-actions-using-policies)
    - [Via the User Model](#via-the-user-model)
    - [Via the Gate](#via-the-gate)
    - [Via Controllers](#via-controllers)
    - [Via Middleware](#via-middleware)
    - [Via Form Requests](#via-form-requests)
    - [Via Fang Templates](#via-blade-templates)
    - [Supplying Additional Context](#supplying-additional-context)

<a name="introduction"></a>
## Introduction

Besides [authentication](/docs/{{version}}/authentication), Venom gives you a simple way to
decide whether a user may perform an action. Even when a user is logged in, they may not be
allowed to update or delete every post in your application. Venom's authorization features
keep those rules in one place.

Venom has two ways to authorize actions, the same two as Laravel: gates and policies. Think of
gates and policies like routes and controllers. Gates are closures for actions that are not tied
to a model, such as viewing an admin dashboard. Policies group the rules around one model, such as
everything a user may do to a `Post`.

You do not have to choose one or the other. Most applications use some gates and some policies.

<a name="gates"></a>
## Gates

<a name="writing-gates"></a>
### Writing Gates

Gates are closures that decide whether a user may perform an action. Define them with
`Gate.define`, usually in the `boot` method of your `AppServiceProvider`. A gate always receives
the user first, then whatever arguments the check passed:

```python
from venom import Gate, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Gate.define('update-post', lambda user, post: user.id == post.user_id)
```

When the rule is longer than a lambda, write a function:

```python
def canPublish(user, post):
    if user.is_banned:
        return False
    return user.id == post.user_id or user.role == 'editor'


Gate.define('publish-post', canPublish)
```

Like controllers, a gate can point at a class method with a `[Class, 'method']` list:

```python
from app.Policies import PostPolicy

Gate.define('update-post', [PostPolicy, 'update'])
```

> [!NOTE]
> Laravel's `'Class@method'` string is not supported in Python. Venom raises a `TypeError`
> that points you to the list form.

<a name="authorizing-actions-via-gates"></a>
### Authorizing Actions

To check a gate, call `allows` or `denies` with the ability name. You never pass the user:
Venom passes the logged in user to the gate for you.

```python
from venom import Gate, abort, ctx
from app.Models import Post


def update(this, request: ctx.Request, post: Post):
    if not Gate.allows('update-post', post):
        abort(403)

    # Update the post...
```

```python async
from venom import Gate, abort, ctx
from app.Models import Post


async def update(this, request: ctx.Request, post: Post):
    if not await Gate.allowsAsync('update-post', post):
        abort(403)

    # Update the post...
```

To check a different user, use `forUser`:

```python
if Gate.forUser(user).allows('update-post', post):
    # The user can update the post...
    pass

if Gate.forUser(user).denies('update-post', post):
    # The user can't update the post...
    pass
```

Several abilities at once:

```python
# True only when every ability is allowed
if Gate.check(['update-post', 'delete-post'], post):
    pass

# True when at least one is allowed
if Gate.any(['update-post', 'delete-post'], post):
    pass

# True when none is allowed
if Gate.none(['update-post', 'delete-post'], post):
    pass
```

```python async
# True only when every ability is allowed
if await Gate.checkAsync(['update-post', 'delete-post'], post):
    pass

# True when at least one is allowed
if await Gate.anyAsync(['update-post', 'delete-post'], post):
    pass

# True when none is allowed
if await Gate.noneAsync(['update-post', 'delete-post'], post):
    pass
```

`Gate.has('update-post')` tells you whether an ability is defined, and `Gate.abilitiesList()`
returns every defined name.

> [!WARNING]
> When the first argument is a model that has a policy, Venom asks the policy and never falls
> back to a gate. With a `PostPolicy` in `app/Policies`, `Gate.allows('update-post', post)` looks
> for a `PostPolicy` method named `update-post` (`updatePost`), finds none, and is denied without
> calling the `update-post` gate. Keep the rules for a model that has a policy in the policy.

<a name="authorizing-or-throwing-exceptions"></a>
#### Authorizing or Throwing Exceptions

`Gate.authorize` checks the ability and raises `AuthorizationException` when it is denied.
Venom turns that exception into a `403` response: an error page for browsers, and
`{"message": "This action is unauthorized."}` for JSON requests.

```python
Gate.authorize('update-post', post)

# The action is authorized...
```

```python async
await Gate.authorizeAsync('update-post', post)

# The action is authorized...
```

<a name="gate-responses"></a>
### Gate Responses

So far the gates returned booleans. To give a reason with a refusal, return a `Response`:

```python
from venom_auth import Response

Gate.define('edit-settings', lambda user: Response.allow() if user.is_admin
            else Response.deny('You must be an administrator.'))
```

`Gate.allows` still returns a plain boolean. `Gate.inspect` returns the whole response:

```python
response = Gate.inspect('edit-settings')

if response.allowed():
    # The action is authorized...
    pass
else:
    print(response.message())
```

```python async
response = await Gate.inspectAsync('edit-settings')

if response.allowed():
    # The action is authorized...
    pass
else:
    print(response.message())
```

When `Gate.authorize` meets a denial with a message, the message becomes the message of the
`AuthorizationException`, and so of the error page or JSON body:

```python
Gate.authorize('edit-settings')
```

A denial can also carry a code of your own: `Response.deny('You must be an administrator.', 'not-admin')`,
read back with `response.code()`.

<a name="customising-the-http-response-status"></a>
#### Customizing the HTTP Response Status

A denial is a `403` by default. `denyWithStatus` picks another status, and `denyAsNotFound`
answers `404`, which hides that the resource exists at all:

```python
Gate.define('edit-settings', lambda user: Response.allow() if user.is_admin
            else Response.denyWithStatus(404))

Gate.define('view-report', lambda user, report: Response.allow() if user.id == report.user_id
            else Response.denyAsNotFound())
```

<a name="intercepting-gate-checks"></a>
### Intercepting Gate Checks

Sometimes you want to grant every ability to one user. `Gate.before` registers a callback that
runs before every check:

```python
Gate.before(lambda user, ability: True if user.is_administrator() else None)
```

When a `before` callback returns anything other than `None`, that is the answer and the gate
itself is not called. Return `None` to let the normal check run. A `before` callback with more
than two parameters also receives the check's arguments:

```python
def beforeCheck(user, ability, *arguments):
    if user.is_suspended:
        return False
    return None


Gate.before(beforeCheck)
```

`Gate.after` runs after the check. It receives the user, the ability, the result and the
arguments. Returning `None` keeps the result; anything else replaces it:

```python
Gate.after(lambda user, ability, result, *arguments: True if user.is_administrator() else None)
```

<a name="resource-gates"></a>
### Resource Gates

`Gate.resource` defines one gate per method of a policy class, named after a prefix:

```python
from app.Policies import PostPolicy

Gate.resource('posts', PostPolicy)
```

That defines `posts.viewAny`, `posts.view`, `posts.create`, `posts.update` and `posts.delete`.
Pass a dict to choose the abilities and the methods they call:

```python
Gate.resource('posts', PostPolicy, {'publish': 'publish', 'update': 'update'})
```

> [!NOTE]
> Resource gates are checked like any other gate, so the warning [above](#authorizing-actions-via-gates)
> applies: once the model passed to `posts.update` has its own policy, the policy is asked
> instead. Resource gates are useful for classes that have no policy of their own.

<a name="creating-policies"></a>
## Creating Policies

<a name="generating-policies"></a>
### Generating Policies

Policies are classes that organize the authorization logic around a model. A blog might have a
`PostPolicy` deciding who may create, update and delete posts.

Generate a policy with the `make:policy` command. The policy goes in `app/Policies`:

```shell
venom make:policy PostPolicy --model=Post
```

The generated class extends `Policy` and has a method for each action, with the model already
imported:

```python
from venom import Policy, public
from app.Models import User, Post


class PostPolicy(Policy):
    @public
    def viewAny(this, user: User):
        return True

    @public
    def view(this, user: User, post: Post):
        return True

    @public
    def create(this, user: User):
        return True

    @public
    def update(this, user: User, post: Post):
        return user.id == post.user_id

    @public
    def delete(this, user: User, post: Post):
        return user.id == post.user_id
```

`--model` defaults to the policy's name without `Policy`, so `venom make:policy PostPolicy`
generates the same class. `venom make:model Post --all` generates the policy together with the
model, migration and controller. Add `--force` to overwrite an existing policy.

<a name="registering-policies"></a>
### Registering Policies

<a name="policy-discovery"></a>
#### Policy Discovery

You usually do not register policies at all. Venom finds a model's policy by naming
convention: the policy for `Post` is the class `PostPolicy` in `app/Policies/PostPolicy.py`, or
exported from the `app.Policies` package. That is where `make:policy` puts it. If you keep policies
somewhere else, set `policies` in [`[tool.venom.paths]`](/docs/{{version}}/structure#moving-folders):
`make:policy` writes there and discovery looks there.

To use a different convention, give the gate a callback that receives the model class and
returns the policy class (or `None`):

```python
from venom import Gate
import importlib


def findPolicy(modelClass):
    module = importlib.import_module(f'app.Authorization.{modelClass.__name__}Rules')
    return getattr(module, f'{modelClass.__name__}Rules', None)


Gate.guessPolicyNamesUsing(findPolicy)
```

<a name="manually-registering-policies"></a>
#### Manually Registering Policies

Register a policy yourself with `Gate.policy`, in the `boot` method of your `AppServiceProvider`:

```python
from venom import Gate, ServiceProvider, public
from app.Models import Order
from app.Policies import OrderPolicy


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Gate.policy(Order, OrderPolicy)
```

A policy registered for a class also covers its subclasses.

<a name="writing-policies"></a>
## Writing Policies

<a name="policy-methods"></a>
### Policy Methods

Once the policy is found, add a method for each action it authorizes. This `update` method
decides whether a user may update a post:

```python
from venom import Policy, public
from app.Models import Post, User


class PostPolicy(Policy):
    @public
    def update(this, user: User, post: Post):
        return user.id == post.user_id
```

The method receives the user and the model and returns `True` or `False`. Add as many methods as
your application needs; `publish`, `restore` or `archive` are as valid as `update`.

An ability written with dashes or underscores calls the camelCase method, so checking
`view-any` or `view_any` calls `viewAny`.

<a name="policy-responses"></a>
### Policy Responses

Like gates, a policy method can return a `Response` with a reason. The `Policy` base class has
shortcuts for building one: `this.allow()`, `this.deny(message)`, `this.denyWithStatus(status)`
and `this.denyAsNotFound()`:

```python
class PostPolicy(Policy):
    @public
    def update(this, user: User, post: Post):
        if user.id == post.user_id:
            return this.allow()
        return this.deny('You do not own this post.')

    @public
    def view(this, user: User, post: Post):
        if post.published or user.id == post.user_id:
            return True
        return this.denyAsNotFound()
```

`Gate.inspect('update', post).message()` returns `'You do not own this post.'`, and
`Gate.authorize('update', post)` raises an `AuthorizationException` carrying it.

<a name="methods-without-models"></a>
### Methods Without Models

Some actions, like `create`, have no model instance yet. Pass the model class instead and
Venom finds the policy from it:

```python
Gate.authorize('create', Post)
```

> [!WARNING]
> Unlike Laravel, Venom passes the class on to the policy method, after the user. A method
> like `create` therefore needs a parameter to receive it, or the check fails with a `TypeError`.
> The `create` and `viewAny` methods `make:policy` generates take only the user, so add the
> parameter yourself:
>
> ```python
> @public
> def create(this, user: User, postClass=None):
>     return user.role == 'writer'
> ```

<a name="guest-users"></a>
### Guest Users

By default, gates and policy methods are not called for guests: the check is simply denied. To
let a guest through, give the user parameter a default of `None` (or an `Optional` / `| None`
type hint):

```python
class PostPolicy(Policy):
    @public
    def view(this, user: User | None = None, post: Post = None):
        if post.published:
            return True
        return user is not None and user.id == post.user_id
```

The same works for gates:

```python
Gate.define('read-docs', lambda user=None: True)
```

<a name="policy-filters"></a>
### Policy Filters

A `before` method on a policy runs before every other method of that policy. It receives the
user and the ability name. Returning anything other than `None` is the answer:

```python
from venom import Policy, public


class PostPolicy(Policy):
    @public
    def before(this, user, ability):
        if user.is_administrator():
            return True
        return None
```

Return `False` to deny every action of the policy for that user. Return `None` to fall through
to the method for the ability.

> [!NOTE]
> A policy's `before` method is only called when the policy has a method for the ability being
> checked.

<a name="authorizing-actions-using-policies"></a>
## Authorizing Actions Using Policies

<a name="via-the-user-model"></a>
### Via the User Model

Every user model that uses `Authenticatable` (the one `venom new` writes does) has `can` and
`cannot` methods, from Venom's `Authorizable`. They ask the gate about that user, whether or not
it is the one logged in:

```python
from venom import abort, ctx
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class PostController(Controller):
    def update(this, request: ctx.Request, auth: ctx.Auth, post: Post):
        if auth.user().cannot('update', post):
            abort(403)

        # Update the post...
```

```python async
from venom import abort, ctx
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class PostController(Controller):
    async def update(this, request: ctx.Request, auth: ctx.Auth, post: Post):
        user = await auth.userAsync()

        if await user.cannotAsync('update', post):
            abort(403)

        # Update the post...
```

When a policy is registered for the model, `can` calls the policy method named by the ability, and
returns a boolean. When there is no policy, it calls the gate of that name.

`cant` is another name for `cannot`, and `canAny` is true when any of the abilities is allowed:

```python
user.can('update', post)
user.can(['update', 'delete'], post)      # every ability must be allowed
user.canAny(['update', 'delete'], post)   # one is enough
```

#### Actions That Don't Require Models

For a policy method such as `create`, which takes no model, pass the model class instead:

```python
if user.can('create', Post):
    # PostPolicy.create said yes...
    pass
```

<a name="via-the-gate"></a>
### Via the Gate

Every gate method works with policies. Pass the model as the argument, and the gate calls the
method of the model's policy named by the ability:

```python
from venom import Gate

if Gate.allows('update', post):
    # PostPolicy.update said yes...
    pass

Gate.authorize('delete', post)

Gate.forUser(someoneElse).denies('update', post)
```

<a name="via-controllers"></a>
### Via Controllers

Every controller that extends Venom's `Controller` (generated ones do) has an `authorize` method,
as in Laravel. It asks the gate about the logged in user; when the answer is no, it raises
`AuthorizationException`, which becomes a `403` response, or the status the policy chose with
`denyWithStatus` or `denyAsNotFound`:

```python
from venom import ctx, redirect
from app.Http.Controllers.Controller import Controller
from app.Models import Post


class PostController(Controller):
    def update(this, request: ctx.Request, post: Post):
        this.authorize('update', post)

        post.update(request.validate({'title': 'sometimes|string|max:255'}))

        return redirect().route('posts.show', {'post': post.id})

    def store(this, request: ctx.Request):
        this.authorize('create', Post)

        # ...
```

To authorize for another user than the one logged in, use `authorizeForUser`:

```python
this.authorizeForUser(user, 'update', post)
```

You can also ask for the gate itself: type hint `ctx.Gate` and call `gate.authorize('update', post)`.
`ctx.Gate` and the `Gate` facade are the same object.

<a name="via-middleware"></a>
### Via Middleware

The `can` middleware authorizes a request before it reaches the route. Name the ability after a
colon:

```python
Route.get('/admin', [AdminController, 'index']).middleware('auth', 'can:view-admin')
```

Parameters after the ability are handed to the gate. A name like `Post` is imported from
`app.Models`, and a dotted path is imported as written, so you can authorize actions that take a
model class:

```python
Route.post('/posts', [PostController, 'store']).middleware('auth', 'can:create,Post')
```

> [!WARNING]
> Route model binding runs after the route's middleware, so a route parameter named in `can`
> (as in `can:update,post`) reaches the gate as the raw value from the URL, not as the bound
> model. For checks against a model instance, authorize inside the controller with
> `gate.authorize('update', post)`.

<a name="via-form-requests"></a>
### Via Form Requests

A [form request](/docs/{{version}}/validation#form-request-validation) can authorize itself in
its `authorize` method. When it returns `False`, the request is refused with a `403` before
validation runs:

```python
from venom import FormRequest, Gate, public
from app.Models import Post


class UpdatePostRequest(FormRequest):
    @public
    def authorize(this):
        post = Post.find(this.route('post'))
        return post is not None and Gate.allows('update', post)

    @public
    def rules(this):
        return {'title': 'required|string|max:255', 'body': 'required'}
```

<a name="via-blade-templates"></a>
### Via Fang Templates

To show part of a page only to users who are allowed an action, use the `@can` and `@cannot`
directives. They ask the gate about the logged in user, as Blade's do:

```fang
@can('update', $post)
    <!-- The current user can update the post... -->
@elsecan('create', $post)
    <!-- The current user can create new posts... -->
@else
    <!-- ... -->
@endcan

@cannot('update', $post)
    <!-- The current user cannot update the post... -->
@elsecannot('create', $post)
    <!-- The current user cannot create new posts... -->
@endcannot
```

`@canany` shows its content when the user is allowed any of the abilities:

```fang
@canany(['update', 'view', 'delete'], $post)
    <!-- The current user can update, view, or delete the post... -->
@elsecanany(['create'], Post)
    <!-- The current user can create a post... -->
@endcanany
```

For an action without a model, pass the model class, and share it with the view or pass it in the
view's data:

```fang
@can('create', Post)
    <a href="{{ route('posts.create') }}">New post</a>
@endcan
```

Each of these is closed by its own `@end...` directive or by `@endif`. The `@auth` and `@guest`
directives are built in too; see
[authentication](/docs/{{version}}/authentication#retrieving-the-authenticated-user).

<a name="supplying-additional-context"></a>
### Supplying Additional Context

To pass more than one value to a gate or policy, pass a list. The first item is the one the
policy is found by; the rest follow it as extra arguments:

```python
class PostPolicy(Policy):
    @public
    def update(this, user: User, post: Post, category: str):
        return user.id == post.user_id and user.canUpdateCategory(category)
```

```python
Gate.authorize('update', [post, request.input('category')])
```

> [!NOTE]
> Because a list means "several arguments", wrap a single list argument in another list:
> `Gate.allows('reorder', [[1, 2, 3]])`.
