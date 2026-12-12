# Precognition

- [Introduction](#introduction)
- [Live Validation](#live-validation)
    - [Making a Route Precognitive](#making-a-route-precognitive)
    - [How a Precognitive Request Is Answered](#how-a-precognitive-request-is-answered)
    - [Validating Only Some Fields](#validating-only-some-fields)
    - [Form Requests and Inline Validation](#form-requests-and-inline-validation)
- [The Browser Helper](#the-browser-helper)
    - [Installing the Helper](#installing-the-helper)
    - [Watching a Form](#watching-a-form)
    - [Validating by Hand](#validating-by-hand)
    - [Handling File Uploads](#handling-file-uploads)
- [Customizing Validation Rules](#customizing-validation-rules)
- [Managing Side Effects](#managing-side-effects)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Venom Precognition allows you to anticipate the outcome of a future HTTP request. Its main use is "live" validation: a form shows the error under a field as soon as the user leaves it, without you writing the validation rules a second time in JavaScript. The rules stay where they are, in your form request or your controller.

When Venom receives a "precognitive request", it runs all of the route's middleware and the route's validation, and then stops. The controller action does not do its work: nothing is saved, no email is sent. The response says only whether the input would pass.

> [!NOTE]
> Laravel pairs Precognition with the `laravel-precognition` packages for Vue, React and Alpine. Venom ships the server side, which speaks the same headers, and a small dependency-free [browser helper](#the-browser-helper) for plain forms.

<a name="live-validation"></a>
## Live Validation

<a name="making-a-route-precognitive"></a>
### Making a Route Precognitive

To enable Precognition for a route, add the `precognitive` middleware to it. The alias points at the `HandlePrecognitiveRequests` middleware. You should also write the route's validation rules, here in a [form request](/docs/{{version}}/validation#form-request-validation):

```python
from venom import Route
from app.Http.Controllers.UserController import UserController

Route.post('/users', [UserController, 'store']).middleware('precognitive')
```

```python
from venom import FormRequest, public


class StoreUserRequest(FormRequest):
    @public
    def rules(this):
        return {
            'name': 'required|string|min:3',
            'email': 'required|email|unique:users',
        }
```

```python
from venom import Controller, public, redirect
from app.Http.Requests.StoreUserRequest import StoreUserRequest
from app.Models.User import User


class UserController(Controller):
    @public
    def store(this, request: StoreUserRequest):
        User.create(request.validated())

        return redirect('/users')
```

A normal request to `/users` behaves exactly as before. Only a request that carries the `Precognition` header is treated differently.

<a name="how-a-precognitive-request-is-answered"></a>
### How a Precognitive Request Is Answered

A request is precognitive when it is sent to a route with the `precognitive` middleware and carries the header `Precognition: true`:

```
POST /users
Precognition: true
Accept: application/json
```

Venom answers it in one of two ways:

| Outcome | Status | Headers | Body |
| --- | --- | --- | --- |
| The input passes validation | `204 No Content` | `Precognition: true`, `Precognition-Success: true` | Empty |
| The input fails validation | `422` | `Precognition: true` | The usual [JSON errors](/docs/{{version}}/validation#validation-error-response-format) |

A failed precognitive request is always answered in JSON, whatever its `Accept` header, and never redirects back to the form. Every response from a precognitive route, precognitive or not, also carries `Vary: Precognition`, so a cache keeps the two kinds of response apart.

Everything that runs before validation still decides the response, as it would on any request: a request the `auth` middleware turns away, a form request whose `authorize` method returns `False` (a 403), or a route model binding that finds nothing (a 404).

On a route without the middleware, the `Precognition` header has no effect: the request is handled in full.

<a name="validating-only-some-fields"></a>
### Validating Only Some Fields

While a user is filling in a form, most of its fields are still empty, and you do not want an error under each of them. The `Precognition-Validate-Only` header names the fields to check, separated by commas. Rules for other fields are skipped:

```
POST /users
Precognition: true
Precognition-Validate-Only: name,email
```

A field of a nested array is named with its index, and matches the wildcard rule that covers it. `items.0.name` in the header selects the rule written for `items.*.name`.

<a name="form-requests-and-inline-validation"></a>
### Form Requests and Inline Validation

How far a precognitive request runs depends on where the action validates.

When the action receives a form request, the form request is authorized and validated while the action's arguments are resolved, as on any request, and the action is not entered at all.

When the action validates inline with `request.validate` or `request.validateWithBag`, Venom enters the action and runs it as far as that call. If the input fails, the 422 is returned. If it passes, the action ends there and the 204 is returned. Nothing after the call runs:

```python
from venom import Controller, ctx, public, redirect
from app.Models.User import User


class UserController(Controller):
    @public
    def store(this, request: ctx.Request):
        validated = request.validate({
            'name': 'required|string|min:3',
            'email': 'required|email|unique:users',
        })

        # Not reached on a precognitive request
        User.create(validated)

        return redirect('/users')
```

An action that neither receives a form request nor calls `validate` in its own body is not entered, and the precognitive request is answered with the 204.

> [!WARNING]
> Code written above the `request.validate` call runs on a precognitive request too. Call `validate` first, before anything that writes to the database or sends a message. Venom looks for the call in the action itself: validation done inside a helper method the action calls, or with a validator you [create manually](/docs/{{version}}/validation#manually-creating-validators), does not end a precognitive request. Use a form request or `request.validate` on a precognitive route.

> [!NOTE]
> Laravel never enters the controller method on a precognitive request, so only form requests validate there. Running an action up to its `request.validate` call is Venom's addition.

<a name="the-browser-helper"></a>
## The Browser Helper

<a name="installing-the-helper"></a>
### Installing the Helper

Venom includes a small script, with no dependencies and no build step, that sends precognitive requests for a plain HTML form. Publish it with the `install:precognition` command:

```shell
venom install:precognition
```

The command writes `public/js/precognition.js`. It leaves a file that is already there alone; pass `--force` to overwrite it. The script is yours to edit.

<a name="watching-a-form"></a>
### Watching a Form

Load the script on the page that holds the form, mark the element that shows each field's error with a `data-error` attribute, and pass the form to `Precognition.watch`:

```fang
<form method="post" action="/users">
    @csrf

    <label for="name">Name</label>
    <input id="name" name="name" type="text">
    <p data-error="name"></p>

    <label for="email">Email</label>
    <input id="email" name="email" type="email">
    <p data-error="email"></p>

    <button type="submit">Create User</button>
</form>

<script src="/js/precognition.js"></script>
<script>
    Precognition.watch(document.querySelector('form'))
</script>
```

Each time a field changes, the helper sends the form to its own `action` with the `Precognition` header and a `Precognition-Validate-Only` header naming that field, then writes the field's first error into the element marked `data-error="<field>"`, or empties it when the field is valid. The form's hidden `_token` field travels with the request, so [CSRF protection](/docs/{{version}}/csrf) is satisfied.

The helper waits 300 milliseconds after a change before it sends the request. Pass another delay as the second argument:

```html
<script>
    Precognition.watch(document.querySelector('form'), { delay: 500 })
</script>
```

For a field of a nested array, such as `items[0][name]`, mark the error element with the dotted name the server reports: `data-error="items.0.name"`.

Submitting the form is unchanged. The browser posts it as usual, the action runs, and a failure redirects back with the errors as described in the [validation documentation](/docs/{{version}}/validation#quick-displaying-the-validation-errors).

<a name="validating-by-hand"></a>
### Validating by Hand

`Precognition.validate` sends one precognitive request and returns a promise of the result, an object with a `valid` flag and the `errors` the server reported. Its second argument is the list of fields to check; leave it out to check the whole form. `Precognition.show` writes a set of errors into the `data-error` elements:

```html
<script>
    const form = document.querySelector('form')

    form.querySelector('button').addEventListener('click', async function (event) {
        event.preventDefault()

        const result = await Precognition.validate(form)

        if (result.valid) {
            form.submit()
        } else {
            Precognition.show(form, result.errors)
        }
    })
</script>
```

The promise is rejected when the server answers with anything other than the 204 or a 422, for example a 419 for an expired session.

<a name="handling-file-uploads"></a>
### Handling File Uploads

The helper does not send files with a precognitive request, so a large upload is not repeated every time a field changes. Files are validated when the form is submitted in full. To keep a `required` file rule from failing while the form is being filled in, apply it only to full submissions, as shown in the next section.

<a name="customizing-validation-rules"></a>
## Customizing Validation Rules

It is possible to customize the validation rules executed during a precognitive request by using the request's `isPrecognitive` method.

For example, on a user creation form, you may want to check that a password is "uncompromised" only on the final form submission, because the check calls another service. For precognitive validation requests, you only check that the password is present and long enough:

```python
from venom import FormRequest, public
from venom_validator import Password


class StoreUserRequest(FormRequest):
    @public
    def rules(this):
        password = Password.min(8)

        if not this.isPrecognitive():
            password = password.uncompromised()

        return {
            'name': 'required|string|min:3',
            'password': ['required', password],
            'avatar': 'nullable|image' if this.isPrecognitive() else 'required|image',
        }
```

Two methods on the request tell you about Precognition:

| Method | Returns `True` when |
| --- | --- |
| `request.isPrecognitive()` | The request carries `Precognition: true` and has passed through the `precognitive` middleware |
| `request.isAttemptingPrecognition()` | The request carries `Precognition: true`, whether or not its route allows it |

<a name="managing-side-effects"></a>
## Managing Side Effects

When adding the `precognitive` middleware to a route, you should consider if there are any side effects in *other* middleware that should be skipped during a precognitive request.

For example, you may have a middleware that increments the total number of "interactions" each user has with your application, but you may not want precognitive requests to be counted as an interaction. To accomplish this, check the request's `isPrecognitive` method before incrementing the interaction count:

```python
from venom import Middleware, public
from app.Facades.Interaction import Interaction


class InteractionMiddleware(Middleware):
    @public
    def handle(this, request, next):
        if not request.isPrecognitive():
            Interaction.incrementFor(request.user())

        return next(request)
```

`isPrecognitive` is `True` only after the `precognitive` middleware has seen the request, so list `precognitive` before a middleware that asks:

```python
Route.post('/users', [UserController, 'store']).middleware('precognitive', InteractionMiddleware)
```

<a name="testing"></a>
## Testing

If you would like to make precognitive requests in your tests, the `TestCase` has a `withPrecognition` helper which adds the `Precognition` request header.

Additionally, if you would like to assert that a precognitive request was successful, meaning it did not return any validation errors, you may use the `assertSuccessfulPrecognition` method on the response. It asserts the 204 status and the `Precognition-Success` header:

```python
from venom.testing import TestCase


class UserTest(TestCase):
    def test_it_validates_registration_form_with_precognition(this):
        response = this.withPrecognition().post('/users', {
            'name': 'Taylor Otwell',
            'email': 'taylor@example.com',
        })

        response.assertSuccessfulPrecognition()

        this.assertDatabaseCount('users', 0)

    def test_it_reports_a_field_that_is_wrong(this):
        response = this.withPrecognition() \
            .withHeader('Precognition-Validate-Only', 'email') \
            .post('/users', {'email': 'not-an-address'})

        response.assertUnprocessable().assertJsonValidationErrors(['email'])
```
