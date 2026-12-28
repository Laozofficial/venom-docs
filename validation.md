# Validation

- [Introduction](#introduction)
- [Validation Quickstart](#validation-quickstart)
    - [Defining the Routes](#quick-defining-the-routes)
    - [Creating the Controller](#quick-creating-the-controller)
    - [Writing the Validation Logic](#quick-writing-the-validation-logic)
    - [Displaying the Validation Errors](#quick-displaying-the-validation-errors)
    - [Repopulating Forms](#repopulating-forms)
    - [A Note on Optional Fields](#a-note-on-optional-fields)
    - [Validation Error Response Format](#validation-error-response-format)
- [Form Request Validation](#form-request-validation)
    - [Creating Form Requests](#creating-form-requests)
    - [Authorizing Form Requests](#authorizing-form-requests)
    - [Customizing the Error Messages](#customizing-the-error-messages)
    - [Preparing Input for Validation](#preparing-input-for-validation)
- [Live Validation With Precognition](#live-validation-with-precognition)
- [Manually Creating Validators](#manually-creating-validators)
    - [Automatic Redirection](#automatic-redirection)
    - [Named Error Bags](#named-error-bags)
    - [Customizing the Error Messages](#manual-customizing-the-error-messages)
    - [Performing Additional Validation](#performing-additional-validation)
- [Working With Validated Input](#working-with-validated-input)
- [Working With Error Messages](#working-with-error-messages)
    - [Specifying Custom Messages Globally](#specifying-custom-messages-globally)
    - [Specifying Attributes and Values](#specifying-attributes-and-values)
- [Available Validation Rules](#available-validation-rules)
- [Conditionally Adding Rules](#conditionally-adding-rules)
- [Validating Arrays](#validating-arrays)
    - [Validating Nested Array Input](#validating-nested-array-input)
- [Validating Files](#validating-files)
- [Validating Passwords](#validating-passwords)
- [Custom Validation Rules](#custom-validation-rules)
    - [Using Rule Objects](#using-rule-objects)
    - [Using Closures](#using-closures)
    - [Implicit Rules](#implicit-rules)
    - [Extending the Validator](#extending-the-validator)
- [Database Rules Outside Venom](#database-rules-outside-venom)

<a name="introduction"></a>
## Introduction

Venom provides several different approaches to validate your application's incoming data. It is most common to use the `validate` method available on all incoming HTTP requests. However, we will discuss other approaches to validation as well.

Venom's validator is Laravel's, with Laravel's rule names and parameters, written in Python. It lives in the `venom-validator` package, which has no dependencies and can be used on its own. Every rule is listed in [Available Validation Rules](#available-validation-rules).

<a name="validation-quickstart"></a>
## Validation Quickstart

To learn about Venom's powerful validation features, let's look at a complete example of validating a form and displaying the error messages back to the user. By reading this high-level overview, you'll be able to gain a good general understanding of how to validate incoming request data.

<a name="quick-defining-the-routes"></a>
### Defining the Routes

First, let's assume we have the following routes defined in our `routes/web.py` file:

```python
from venom import Route
from app.Http.Controllers.PostController import PostController

Route.get('/post/create', [PostController, 'create'])
Route.post('/post', [PostController, 'store'])
```

The `GET` route will display a form for the user to create a new blog post, while the `POST` route will store the new blog post in the database.

<a name="quick-creating-the-controller"></a>
### Creating the Controller

Next, let's take a look at a simple controller that handles incoming requests to these routes. We'll leave the `store` method empty for now:

```python
from venom import Controller, ctx, public, redirect, view


class PostController(Controller):
    @public
    def create(this):
        """Show the form to create a new blog post."""
        return view('post.create')

    @public
    def store(this, request: ctx.Request):
        """Store a new blog post."""
        # Validate and store the blog post...

        return redirect('/posts')
```

<a name="quick-writing-the-validation-logic"></a>
### Writing the Validation Logic

Now we are ready to fill in our `store` method with the logic to validate the new blog post. To do this, we will use the `validate` method provided by the request object. If the validation rules pass, your code will keep executing normally; however, if validation fails, a `ValidationException` is raised and the proper error response is automatically sent back to the user.

If validation fails during a traditional HTTP request, a redirect response to the previous URL is generated. If the incoming request is an XHR request, asks for JSON, or comes to a route in `routes/api.py`, a JSON response containing the validation error messages is returned. [API routes](/docs/{{version}}/routing#api-routes-answer-in-json) always answer validation failures this way, even when the client sends no `Accept` header.

To get a better understanding of the `validate` method, let's jump back into the `store` method:

```python
@public
def store(this, request: ctx.Request):
    validated = request.validate({
        'title': 'required|max:255',
        'body': 'required',
    })

    # The blog post is valid...

    return redirect('/posts')
```

```python async
@public
async def store(this, request: ctx.Request):
    validated = await request.validate({
        'title': 'required|max:255',
        'body': 'required',
    })

    # The blog post is valid...

    return redirect('/posts')
```

As you can see, the validation rules are passed into the `validate` method. Don't worry, all available validation rules are [documented](#available-validation-rules). Again, if the validation fails, the proper response will automatically be generated. If the validation passes, our controller will continue executing normally.

`validate` returns only the fields that had rules, so you can hand the result straight to a model:

```python
post = Post.create(request.validate({
    'title': 'required|string|max:120',
    'body': 'required|string|min:10',
}))
```

```python async
post = await Post.create(await request.validate({
    'title': 'required|string|max:120',
    'body': 'required|string|min:10',
}))
```

Alternatively, validation rules may be specified as lists of rules instead of a single `|` delimited string:

```python
validated = request.validate({
    'title': ['required', 'unique:posts', 'max:255'],
    'body': ['required'],
})
```

```python async
validated = await request.validate({
    'title': ['required', 'unique:posts', 'max:255'],
    'body': ['required'],
})
```

`validate` also accepts custom messages and attribute names as its second and third arguments; see [customizing the error messages](#manual-customizing-the-error-messages).

<a name="stopping-on-first-validation-failure"></a>
#### Stopping on First Validation Failure

Sometimes you may wish to stop running validation rules on an attribute after the first validation failure. To do so, assign the `bail` rule to the attribute:

```python
request.validate({
    'title': 'bail|required|unique:posts|max:255',
    'body': 'required',
})
```

In this example, if the `unique` rule on the `title` attribute fails, the `max` rule will not be checked. Rules will be validated in the order they are assigned.

Even without `bail`, a failed presence rule such as `required` stops the field's other rules, so an empty field gets one message, not five.

<a name="a-note-on-nested-attributes"></a>
#### A Note on Nested Attributes

If the incoming HTTP request contains "nested" field data, you may specify these fields in your validation rules using "dot" syntax:

```python
request.validate({
    'title': 'required|unique:posts|max:255',
    'author.name': 'required',
    'author.description': 'required',
})
```

<a name="quick-displaying-the-validation-errors"></a>
### Displaying the Validation Errors

So, what if the incoming request fields do not pass the given validation rules? As mentioned previously, Venom will automatically redirect the user back to their previous location. In addition, all of the validation errors and [request input](/docs/{{version}}/requests#retrieving-old-input) will automatically be [flashed to the session](/docs/{{version}}/session#flash-data).

An `$errors` variable is shared with every view rendered by the `view` helper. It is a `MessageBag` holding the errors of the previous request, or an empty bag, so you may always assume it is defined:

```fang
<!-- /resources/views/post/create.fang.html -->

<h1>Create Post</h1>

@if ($errors->any())
    <div class="alert alert-danger">
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

<!-- Create Post Form -->
```

<a name="quick-the-at-error-directive"></a>
#### The @error Directive

You may use the `@error` [Fang](/docs/{{version}}/fang) directive to quickly determine if validation error messages exist for a given attribute. Within an `@error` directive, you may echo the `$message` variable to display the error message:

```fang
<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    name="title"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

<a name="repopulating-forms"></a>
### Repopulating Forms

When Venom redirects back after a validation failure, it flashes the request's input to the session, so you can refill the form. Passwords (`password`, `password_confirmation`, `current_password`), `_token`, `_method` and uploaded files are never flashed.

To retrieve the flashed input, use the global `old` helper in your template, with an optional default:

```fang
<input type="text" name="title" value="{{ old('title') }}">

<textarea name="body">{{ old('body', $post->body ?? '') }}</textarea>
```

In a controller, `request.old('title')` reads the same value.

<a name="a-note-on-optional-fields"></a>
### A Note on Optional Fields

Rules other than the presence rules (`required`, `present`, `accepted` and the rest of the [implicit](#implicit-rules) family) skip a field that is missing or holds an empty string. So a form field left blank passes `integer` or `email` unless it is also `required`.

A field that holds `None` is checked, though, so a JSON body with `"published_at": null` fails `date`. Mark the field `nullable` to allow it:

```python
request.validate({
    'title': 'required|string|max:255',
    'body': 'required',
    'publish_at': 'nullable|date',
})
```

> [!NOTE]
> Laravel converts empty strings to `null` with a middleware. Venom does not, so a blank optional field arrives in the validated data as `''`. If you want `None` there, convert it in a form request's [`prepareForValidation`](#preparing-input-for-validation).

<a name="validation-error-response-format"></a>
### Validation Error Response Format

When a validation exception is raised and the incoming request expects a JSON response, Venom formats the error messages for you and answers with a `422 Unprocessable Entity` status. The `message` is the first error, followed by how many more there are:

```json
{
    "message": "The team name field must be a string. (and 4 more errors)",
    "errors": {
        "team_name": [
            "The team name field must be a string.",
            "The team name field must be at least 1 characters."
        ],
        "authorization.role": [
            "The selected authorization.role is invalid."
        ],
        "users.0.email": [
            "The users.0.email field is required."
        ],
        "users.2.email": [
            "The users.2.email field must be a valid email address."
        ]
    }
}
```

A request expects JSON when it sends `Accept: application/json` or `X-Requested-With: XMLHttpRequest`, and every request to a route in `routes/api.py` does, whatever its headers. See [API routes answer in JSON](/docs/{{version}}/routing#api-routes-answer-in-json).

<a name="form-request-validation"></a>
## Form Request Validation

<a name="creating-form-requests"></a>
### Creating Form Requests

For more complex validation scenarios, you may wish to create a "form request". Form requests are custom request classes that encapsulate their own validation and authorization logic. To create a form request class, you may use the `make:request` command:

```shell
venom make:request StorePostRequest
```

The generated form request class will be placed in the `app/Http/Requests` directory. Each form request has two methods: `authorize` and `rules`, plus `messages`:

```python
from venom import FormRequest, public


class StorePostRequest(FormRequest):
    @public
    def authorize(this):
        """Decide whether the user may make this request."""
        return True

    @public
    def rules(this):
        """Validation rules, in Laravel's syntax."""
        return {
            'title': 'required|string|max:120',
            'body': 'required|string|min:10',
            'published': 'boolean',
        }

    @public
    def messages(this):
        return {
            'title.required': 'Give your post a title.',
            'body.min': 'A post needs at least :min characters.',
        }
```

So, how are the validation rules evaluated? All you need to do is type-hint the request on your controller method. The incoming form request is validated before the controller method is called, meaning you do not need to clutter your controller with any validation logic:

```python
from app.Http.Requests import StorePostRequest
from app.Models import Post


@public
def store(this, request: StorePostRequest):
    # The incoming request is valid...

    # Retrieve the validated input data...
    validated = request.validated()

    post = Post.create(validated)

    return redirect().route('posts.show', {'post': post.id}).with_('status', 'Post created.')
```

If validation fails, a redirect response will be generated to send the user back to their previous location. The errors will also be flashed to the session so they are available for display. If the request was an XHR request, an HTTP response with a 422 status code will be returned to the user including a [JSON representation of the validation errors](#validation-error-response-format).

A form request is also a full request, so everything on `ctx.Request` (`input`, `user`, `file`, `header` and the rest) works on it.

`validated` accepts a key and a default, to read one field (dot notation works):

```python
title = request.validated('title')
city = request.validated('address.city', 'Unknown')
```

`safe()` returns the validated data as a [`ValidatedInput`](#working-with-validated-input), and `validator()` returns the `Validator` itself.

<a name="adding-after-hooks-to-form-requests"></a>
#### Performing Additional Validation on Form Requests

Sometimes you need to perform additional validation after your initial validation is complete. You can accomplish this using the form request's `after` method.

The `after` method should return a list of functions which will be invoked after validation is complete. Each one receives the `Validator`, allowing you to raise additional error messages if necessary:

```python
@public
def after(this):
    return [
        lambda validator: validator.errors().add('field', 'Something is wrong with this field!')
            if this.somethingElseIsInvalid() else None,
    ]
```

For hooks that need more than one line, define a method and return it:

```python
@public
def after(this):
    return [this.checkStock]

def checkStock(this, validator):
    if this.input('quantity', 0) > 10:
        validator.errors().add('quantity', 'Only 10 left in stock.')
```

The `withValidator(validator)` method is called with the validator before it runs, so you may also call `validator.after(...)` or `validator.sometimes(...)` there.

<a name="request-stopping-on-first-validation-rule-failure"></a>
#### Stopping on the First Validation Failure

By adding a `stopOnFirstFailure` attribute to your request class, you may inform the validator that it should stop validating all attributes once a single validation failure has occurred:

```python
class StorePostRequest(FormRequest):
    stopOnFirstFailure = True
```

<a name="customizing-the-redirect-location"></a>
#### Customizing the Redirect Location

When form request validation fails, a redirect response will be generated to send the user back to their previous location. However, you are free to customize this behavior. To do so, define a `redirect` attribute on your form request:

```python
class StorePostRequest(FormRequest):
    redirect = '/dashboard'
```

Or, if you would like to redirect users to a named route, you may define a `redirectRoute` attribute instead:

```python
class StorePostRequest(FormRequest):
    redirectRoute = 'dashboard'
```

<a name="the-passed-validation-hook"></a>
#### The passedValidation Hook

The `passedValidation` method runs after validation succeeds and before the controller method is entered:

```python
@public
def passedValidation(this):
    this.merge({'slug': Str.slug(this.input('title'))})
```

<a name="authorizing-form-requests"></a>
### Authorizing Form Requests

The form request class also contains an `authorize` method. Within this method, you may determine if the authenticated user actually has the authority to update a given resource. For example, you may determine if a user actually owns a blog comment they are attempting to update. Most likely, you will interact with your [authorization gates and policies](/docs/{{version}}/authorization) within this method:

```python
from venom import FormRequest, Gate, public
from app.Models import Comment


class UpdateCommentRequest(FormRequest):
    @public
    def authorize(this):
        comment = Comment.find(this.input('comment_id'))

        return comment is not None and Gate.allows('update', comment)
```

If the `authorize` method returns `False`, an `AuthorizationException` is raised and the user receives a 403 response before your controller method runs. Authorization is checked before the rules, so a refused request is never validated.

If you plan to handle authorization logic for the request in another part of your application, you may remove the `authorize` method completely, or simply return `True`.

<a name="customizing-the-error-messages"></a>
### Customizing the Error Messages

You may customize the error messages used by the form request by overriding the `messages` method. This method should return a dict of attribute and rule pairs and their corresponding error messages:

```python
@public
def messages(this):
    return {
        'title.required': 'A title is required',
        'body.required': 'A message is required',
    }
```

<a name="customizing-the-validation-attributes"></a>
#### Customizing the Validation Attributes

Many of Venom's built-in validation rule error messages contain an `:attribute` placeholder. If you would like the `:attribute` placeholder of your validation message to be replaced with a custom attribute name, you may specify the custom names by overriding the `attributes` method. This method should return a dict of attribute and name pairs:

```python
@public
def attributes(this):
    return {
        'email': 'email address',
    }
```

<a name="preparing-input-for-validation"></a>
### Preparing Input for Validation

If you need to prepare or sanitize any data from the request before you apply your validation rules, you may use the `prepareForValidation` method. Inside it, `merge` adds or replaces input values:

```python
from venom import FormRequest, Str, public


class StorePostRequest(FormRequest):
    @public
    def prepareForValidation(this):
        this.merge({
            'slug': Str.slug(this.input('slug') or this.input('title') or ''),
        })
```

`replace(values)` swaps the whole input for the dict you give it. To validate something other than the request's input, override `validationData`:

```python
@public
def validationData(this):
    return {**this.all(), 'ip': this.ip()}
```

<a name="live-validation-with-precognition"></a>
## Live Validation With Precognition

Precognition lets a form validate itself while the user is still typing, using the rules you already wrote on the server. Add the `precognitive` middleware to the route that receives the form:

```python
from venom import Route
from app.Http.Controllers.PostController import PostController

Route.post(/post, [PostController, 'store']).middleware('precognitive')
```

A request sent to that route with the header `Precognition: true` runs the route's middleware and its validation, and stops there. The post is not stored. When the input is valid, the response is `204 No Content` with the header `Precognition-Success: true`; when it is not, the response is the usual [422 JSON](#validation-error-response-format). The `Precognition-Validate-Only` header limits the check to the fields it names:

```
POST /post
Precognition: true
Precognition-Validate-Only: title
```

Both a form request and `request.validate` take part. The [Precognition documentation](/docs/{{version}}/precognition) covers the headers, the browser helper, side effects and testing.

<a name="manually-creating-validators"></a>
## Manually Creating Validators

If you do not want to use the `validate` method on the request, you may create a validator instance manually. Pass the data under validation, then the rules:

```python
from venom import Controller, Validator, ctx, public, redirect


class PostController(Controller):
    @public
    def store(this, request: ctx.Request):
        validator = Validator(request.all(), {
            'title': 'required|unique:posts|max:255',
            'body': 'required',
        })

        if validator.fails():
            return redirect('/post/create').withErrors(validator).withInput()

        # Retrieve the validated input...
        validated = validator.validated()

        # Retrieve a portion of the validated input...
        validated = validator.safe().only('title', 'body')
        validated = validator.safe().exclude('title', 'body')

        # Store the blog post...

        return redirect('/posts')
```

```python async
from venom import Controller, Validator, ctx, public, redirect


class PostController(Controller):
    @public
    async def store(this, request: ctx.Request):
        validator = Validator(request.all(), {
            'title': 'required|unique:posts|max:255',
            'body': 'required',
        })

        if await validator.fails():
            return redirect('/post/create').withErrors(validator).withInput()

        # Retrieve the validated input...
        validated = await validator.validated()

        # Retrieve a portion of the validated input...
        validated = validator.safe().only('title', 'body')
        validated = validator.safe().exclude('title', 'body')

        # Store the blog post...

        return redirect('/posts')
```

The first argument passed to `Validator` is the data under validation. The second argument is a dict of the validation rules that should be applied to the data. The third and fourth are custom messages and attribute names. `Validator.make(data, rules, messages, attributes)` is the same thing written as Laravel's facade, and the global `validator(data, rules, messages, attributes)` helper returns one too:

```python
from venom import validator

checker = validator(request.all(), {'email': 'required|email'})
```

After determining whether the request validation failed, you may use the `withErrors` method to flash the error messages to the session. When using this method, the `$errors` variable will automatically be shared with your views after redirection, allowing you to easily display them back to the user. `withErrors` accepts a validator, a `MessageBag`, or a dict.

`passes()` is the opposite of `fails()`. Both run the rules again each time you call them.

<a name="stopping-on-first-validation-failure-manual"></a>
#### Stopping on First Validation Failure

The `stopOnFirstFailure` method will inform the validator that it should stop validating all attributes once a single validation failure has occurred:

```python
if validator.stopOnFirstFailure().fails():
    # ...
```

<a name="automatic-redirection"></a>
### Automatic Redirection

If you would like to create a validator instance manually but still take advantage of the automatic redirection offered by the request's `validate` method, you may call the `validate` method on an existing validator instance. If validation fails, the user will automatically be redirected or, in the case of an XHR request, a JSON response will be returned:

```python
validated = Validator(request.all(), {
    'title': 'required|unique:posts|max:255',
    'body': 'required',
}).validate()
```

```python async
validated = await Validator(request.all(), {
    'title': 'required|unique:posts|max:255',
    'body': 'required',
}).validate()
```

The `venom_validator` package also has a one-line function that does the same:

```python
from venom_validator import validate

validated = validate(request.all(), {'title': 'required'})
```

You may raise the exception yourself with messages of your own, which is useful for checks that are not rules, such as a failed login:

```python
from venom import ValidationException

raise ValidationException.withMessages({
    'email': 'These credentials do not match our records.',
})
```

<a name="named-error-bags"></a>
### Named Error Bags

`validateWithBag` validates like `validate`, but marks the failure with an error bag name, the way Laravel's named error bags work:

```python
request.validateWithBag('login', {
    'email': 'required|email',
    'password': 'required',
})
```

```python async
await request.validateWithBag('login', {
    'email': 'required|email',
    'password': 'required',
})
```

On a form request, set the `errorBag` attribute:

```python
class LoginRequest(FormRequest):
    errorBag = 'login'
```

> [!NOTE]
> Venom flashes a named bag's errors into the `$errors` your views receive, in place of the default bag's, and also under `session('errorBags')[name]`. Views read them through `$errors` and `@error` as usual; there is no `$errors->login` accessor.

<a name="manual-customizing-the-error-messages"></a>
### Customizing the Error Messages

If needed, you may provide custom error messages that a validator instance should use instead of the default error messages provided by Venom. First, you may pass the custom messages as the third argument:

```python
validator = Validator(data, rules, {
    'required': 'The :attribute field is required.',
})
```

In this example, the `:attribute` placeholder will be replaced by the actual name of the field under validation. You may also utilize other placeholders in validation messages. For example:

```python
messages = {
    'same': 'The :attribute and :other must match.',
    'size': 'The :attribute must be exactly :size.',
    'between': 'The :attribute value :input is not between :min - :max.',
    'in': 'The :attribute must be one of the following types: :values',
}
```

`:ATTRIBUTE` prints the name in capitals and `:Attribute` capitalizes its first letter. `:input` is the value that was submitted.

<a name="specifying-a-custom-message-for-a-given-attribute"></a>
#### Specifying a Custom Message for a Given Attribute

Sometimes you may wish to specify a custom error message only for a specific attribute. You may do so using "dot" notation. Specify the attribute's name first, followed by the rule:

```python
messages = {
    'email.required': 'We need to know your email address!',
}
```

For wildcard fields, use the wildcard in the key: `'items.*.name.required': 'Each item needs a name.'`.

<a name="specifying-custom-attribute-values"></a>
#### Specifying Custom Attribute Values

Many of Venom's built-in error messages include an `:attribute` placeholder that is replaced with the name of the field or attribute under validation. To customize the values used to replace these placeholders for specific fields, you may pass a dict of custom attributes as the fourth argument:

```python
validator = Validator(data, rules, messages, {
    'email': 'email address',
})
```

Without a custom name, the field's name is shown with underscores turned into spaces: `first_name` reads `first name`.

The request's `validate` takes messages and attributes the same way:

```python
request.validate(
    {'email': 'required|email'},
    {'email.required': 'We need your email.'},
    {'email': 'email address'},
)
```

<a name="performing-additional-validation"></a>
### Performing Additional Validation

Sometimes you need to perform additional validation after your initial validation is complete. You can accomplish this using the validator's `after` method. The `after` method accepts a function which will be invoked after validation is complete, receiving the validator:

```python
validator = Validator(data, rules)


def checkSlots(validator):
    if somethingElseIsInvalid():
        validator.errors().add('field', 'Something is wrong with this field!')


validator.after(checkSlots)

if validator.fails():
    # ...
```

`addFailure(attribute, rule, parameters)` records a failure with a rule's standard message:

```python
validator.after(lambda v: v.addFailure('code', 'min', [6]))
```

The validator also offers `failed()` (each failing field's failed rules and their parameters), `valid()` (the fields that passed), `invalid()` (the fields that failed, with their values), `setData`, `setRules`, `addRules`, `getData`, and `getRules`.

<a name="working-with-validated-input"></a>
## Working With Validated Input

After validating incoming request data using a form request or a manually created validator instance, you may wish to retrieve the incoming request data that actually underwent validation. `validated()` returns a dict of only the fields that had rules, nested the same way as the input:

```python
validated = request.validated()

validated = validator.validated()
```

Fields that were not sent are left out; fields sent as `None`, `False` or `0` are kept. Fields removed by an [`exclude` rule](#conditionally-adding-rules) are left out too.

Inside an array, a key no rule names is left out as soon as another key of that array has a rule of its own. With rules for `user` and `user.name`, a request that also sends `user.is_admin` gives you `{'user': {'name': ...}}`. An array with only a rule for itself comes back whole. To get every key, as before Venom 1.0, call `Validator.includeUnvalidatedArrayKeys()` in a service provider.

Alternatively, you may call the `safe` method on a form request or validator instance. This method returns a `ValidatedInput`. This object exposes `only`, `exclude`, `merge` and `all` methods to retrieve a subset of the validated data or the entire dict:

```python
validated = request.safe().only('name', 'email')

validated = request.safe().exclude('name', 'email')

validated = request.safe().all()
```

`except_` is another name for `exclude`. `safe(['name', 'email'])` is a shortcut for `safe().only('name', 'email')`.

In addition, the `ValidatedInput` may be read like a dict or an object:

```python
safe = request.safe()

safe['email']
safe.email
safe.get('nickname', 'none')
safe.has('email')
'email' in safe

for key in safe:
    # ...
```

If you would like to add additional fields to the validated data, you may call the `merge` method:

```python
validated = request.safe().merge({'name': 'Taylor Otwell'})
```

`toDict()` returns a plain dict.

<a name="working-with-error-messages"></a>
## Working With Error Messages

After calling the `errors` method on a validator instance, you will receive a `MessageBag` instance, which has a variety of convenient methods for working with error messages. The `$errors` variable that is automatically made available to all views is also a `MessageBag`.

<a name="retrieving-the-first-error-message-for-a-field"></a>
#### Retrieving the First Error Message for a Field

To retrieve the first error message for a given field, use the `first` method. Without a field, it returns the very first message:

```python
errors = validator.errors()

errors.first('email')

errors.first()
```

`first` returns an empty string when there is no message.

<a name="retrieving-all-error-messages-for-a-field"></a>
#### Retrieving All Error Messages for a Field

If you need to retrieve a list of all the messages for a given field, use the `get` method:

```python
for message in errors.get('email'):
    # ...
```

If you are validating an array form field, you may retrieve all of the messages for each of the array elements using the `*` character. You then get a dict of field name to messages:

```python
for field, messages in errors.get('attachments.*').items():
    # ...
```

<a name="retrieving-all-error-messages-for-all-fields"></a>
#### Retrieving All Error Messages for All Fields

To retrieve a list of all messages for all fields, use the `all` method:

```python
for message in errors.all():
    # ...
```

`unique()` returns them without repeats, and `messages()` (also `toDict()`, `toArray()`, `getMessages()`) returns the dict of field to messages. `toJson()` returns that dict as JSON.

<a name="determining-if-messages-exist-for-a-field"></a>
#### Determining if Messages Exist for a Field

The `has` method may be used to determine if any error messages exist for a given field:

```python
if errors.has('email'):
    # ...
```

`has` accepts a list and is true only when every field has a message; `hasAny('email', 'name')` is true when any of them does, and `missing('email')` is the opposite of `has`. Wildcards work here too: `errors.has('items.*.price')`.

<a name="message-bag-other-methods"></a>
#### Other MessageBag Methods

| Method | Description |
| --- | --- |
| `any()`, `isNotEmpty()` | Whether there is at least one message. |
| `isEmpty()` | Whether there are none. |
| `count()`, `len(errors)` | The number of messages. |
| `keys()` | The fields that have messages. |
| `add(key, message)` | Adds a message. |
| `addIf(condition, key, message)` | Adds a message when the condition is true. |
| `merge(otherBag)` | Adds every message of another bag or dict. |
| `forget(key)` | Removes a field's messages. |
| `setFormat(format)` | Wraps every message: `setFormat('<li>:message</li>')`. |

`first`, `get`, and `all` also take a format of their own:

```python
errors.all('<li>:message</li>')
```

A `MessageBag` is truthy when it holds messages, supports `'email' in errors` and `errors['email']`, and iterating it yields the field names.

<a name="specifying-custom-messages-globally"></a>
### Specifying Custom Messages Globally

Venom's default messages are English, and are Laravel's `validation.php` line for line. To replace any of them for the whole application, for a translation or a house style, call `Validator.messagesFrom` once at boot:

```python
from venom import Validator

Validator.messagesFrom({
    'required': 'Le champ :attribute est obligatoire.',
    'email': 'Le champ :attribute doit être une adresse e-mail valide.',
})
```

The size rules (`size`, `min`, `max`, `between`, `gt`, `gte`, `lt`, `lte`) have one message per kind of value. Override them with a dict:

```python
Validator.messagesFrom({
    'min': {
        'string': 'The :attribute must be at least :min characters long.',
        'numeric': 'The :attribute must be at least :min.',
        'array': 'Pick at least :min :attribute.',
        'file': 'The :attribute must be at least :min kilobytes.',
    },
})
```

As in Laravel, the messages may also live in a language file. Run `venom lang:publish` to write `lang/en/validation.py`, which holds every message, then edit it or copy it into another language's directory. The validator uses the file of the current locale and follows the locale when it changes. See [publishing the language files](/docs/{{version}}/localization#publishing-the-language-files).

> [!NOTE]
> Give a rule's message in one place, either `messagesFrom` or a `validation.py` language file. Laravel's `custom` and `attributes` entries of `validation.php` are not read from `validation.py`.

<a name="specifying-attributes-and-values"></a>
### Specifying Attributes and Values

Besides the `attributes` argument, `setAttributeNames(dict)` (also `addCustomAttributes`) names fields on an existing validator, and `setCustomMessages(dict)` adds messages.

Some messages print a value of another field, such as `required_if`'s `:value`. To show a readable label instead of the raw value, use `addCustomValues`:

```python
validator = Validator(
    {'payment_type': 'cc', 'credit_card_number': ''},
    {'credit_card_number': 'required_if:payment_type,cc'},
)

validator.addCustomValues({
    'payment_type': {'cc': 'credit card'},
})

validator.errors().first()
# The credit card number field is required when payment type is credit card.
```

<a name="available-validation-rules"></a>
## Available Validation Rules

Below is a list of all available validation rules and their function:

<div class="collection-method-list" markdown="1">

[accepted](#rule-accepted)
[accepted_if](#rule-accepted-if)
[active_url](#rule-active-url)
[after](#rule-after)
[after_or_equal](#rule-after-or-equal)
[alpha](#rule-alpha)
[alpha_dash](#rule-alpha-dash)
[alpha_num](#rule-alpha-num)
[array](#rule-array)
[ascii](#rule-ascii)
[bail](#rule-bail)
[before](#rule-before)
[before_or_equal](#rule-before-or-equal)
[between](#rule-between)
[boolean](#rule-boolean)
[confirmed](#rule-confirmed)
[contains](#rule-contains)
[date](#rule-date)
[date_equals](#rule-date-equals)
[date_format](#rule-date-format)
[decimal](#rule-decimal)
[declined](#rule-declined)
[declined_if](#rule-declined-if)
[different](#rule-different)
[digits](#rule-digits)
[digits_between](#rule-digits-between)
[dimensions](#rule-dimensions)
[distinct](#rule-distinct)
[doesnt_contain](#rule-doesnt-contain)
[doesnt_end_with](#rule-doesnt-end-with)
[doesnt_start_with](#rule-doesnt-start-with)
[email](#rule-email)
[ends_with](#rule-ends-with)
[enum](#rule-enum)
[exclude](#rule-exclude)
[exclude_if](#rule-exclude-if)
[exclude_unless](#rule-exclude-unless)
[exclude_with](#rule-exclude-with)
[exclude_without](#rule-exclude-without)
[exists](#rule-exists)
[extensions](#rule-extensions)
[file](#rule-file)
[filled](#rule-filled)
[gt](#rule-gt)
[gte](#rule-gte)
[hex_color](#rule-hex-color)
[image](#rule-image)
[in](#rule-in)
[in_array](#rule-in-array)
[integer](#rule-integer)
[ip](#rule-ip)
[ipv4](#rule-ipv4)
[ipv6](#rule-ipv6)
[json](#rule-json)
[list](#rule-list)
[lowercase](#rule-lowercase)
[lt](#rule-lt)
[lte](#rule-lte)
[mac_address](#rule-mac)
[max](#rule-max)
[max_digits](#rule-max-digits)
[mimetypes](#rule-mimetypes)
[mimes](#rule-mimes)
[min](#rule-min)
[min_digits](#rule-min-digits)
[missing](#rule-missing)
[missing_if](#rule-missing-if)
[missing_unless](#rule-missing-unless)
[missing_with](#rule-missing-with)
[missing_with_all](#rule-missing-with-all)
[multiple_of](#rule-multiple-of)
[not_in](#rule-not-in)
[not_regex](#rule-not-regex)
[nullable](#rule-nullable)
[numeric](#rule-numeric)
[present](#rule-present)
[present_if](#rule-present-if)
[present_unless](#rule-present-unless)
[present_with](#rule-present-with)
[present_with_all](#rule-present-with-all)
[prohibited](#rule-prohibited)
[prohibited_if](#rule-prohibited-if)
[prohibited_if_accepted](#rule-prohibited-if-accepted)
[prohibited_if_declined](#rule-prohibited-if-declined)
[prohibited_unless](#rule-prohibited-unless)
[prohibits](#rule-prohibits)
[regex](#rule-regex)
[required](#rule-required)
[required_if](#rule-required-if)
[required_if_accepted](#rule-required-if-accepted)
[required_if_declined](#rule-required-if-declined)
[required_unless](#rule-required-unless)
[required_with](#rule-required-with)
[required_with_all](#rule-required-with-all)
[required_without](#rule-required-without)
[required_without_all](#rule-required-without-all)
[required_array_keys](#rule-required-array-keys)
[same](#rule-same)
[size](#rule-size)
[sometimes](#validating-when-present)
[starts_with](#rule-starts-with)
[string](#rule-string)
[timezone](#rule-timezone)
[ulid](#rule-ulid)
[unique](#rule-unique)
[uppercase](#rule-uppercase)
[url](#rule-url)
[uuid](#rule-uuid)

</div>

> [!NOTE]
> Laravel's `can`, `current_password` and `uploaded` rules are not built in. A [custom rule](#custom-validation-rules) covers each of them in a few lines.

<a name="rule-accepted"></a>
#### accepted

The field under validation must be `"yes"`, `"on"`, `1`, `"1"`, `True`, or `"true"` (strings in any case). This is useful for validating "Terms of Service" acceptance or similar fields. It runs even when the field is missing, so a missing field fails.

<a name="rule-accepted-if"></a>
#### accepted_if:anotherfield,value,...

The field under validation must be accepted (as above) if another field under validation is equal to a specified value.

```python
'terms': 'accepted_if:role,seller'
```

<a name="rule-active-url"></a>
#### active_url

The field under validation must be a valid `http` or `https` URL whose host name resolves in DNS.

<a name="rule-after"></a>
#### after:_date_

The field under validation must be a value after a given date. The value and the date are read by the same date parser as the [date](#rule-date) rule:

```python
'start_date': 'required|date|after:tomorrow'
```

The date may be `today`, `tomorrow`, `yesterday`, `now`, a relative amount such as `+7 days` or `-1 month`, or a date string. Instead of passing a date string, you may specify another field to compare against the date:

```python
'finish_date': 'required|date|after:start_date'
```

When the field also has a `date_format` rule, that format is used to read both dates.

<a name="rule-after-or-equal"></a>
#### after\_or\_equal:_date_

The field under validation must be a value after or equal to the given date. For more information, see the [after](#rule-after) rule.

<a name="rule-alpha"></a>
#### alpha

The field under validation must be entirely Unicode alphabetic characters. To restrict it to the characters `a-z` and `A-Z`, add the `ascii` option:

```python
'username': 'alpha:ascii'
```

<a name="rule-alpha-dash"></a>
#### alpha_dash

The field under validation must be entirely Unicode alpha-numeric characters, as well as ASCII dashes (`-`) and ASCII underscores (`_`). `alpha_dash:ascii` restricts it to `a-z`, `A-Z`, `0-9`, `-` and `_`.

<a name="rule-alpha-num"></a>
#### alpha_num

The field under validation must be entirely Unicode alpha-numeric characters. `alpha_num:ascii` restricts it to `a-z`, `A-Z` and `0-9`.

<a name="rule-array"></a>
#### array

The field under validation must be a list, tuple, or dict.

When additional values are provided to the `array` rule, each key in a dict input must be present within the list of values provided to the rule. In the following example, the `admin` key in the input is invalid since it is not contained in the list of values provided to the `array` rule:

```python
from venom import Validator

data = {
    'user': {
        'username': 'taylorotwell',
        'locale': 'en',
        'admin': True,
    },
}

Validator(data, {
    'user': 'array:username,locale',
})
```

`Rule.array(['username', 'locale'])` builds the same rule.

<a name="rule-ascii"></a>
#### ascii

The field under validation must be entirely 7-bit ASCII characters.

<a name="rule-bail"></a>
#### bail

Stop running validation rules for the field after the first validation failure.

While the `bail` rule will only stop validating a specific field when it encounters a validation failure, the `stopOnFirstFailure` method will inform the validator that it should stop validating all attributes once a single validation failure has occurred:

```python
if validator.stopOnFirstFailure().fails():
    # ...
```

<a name="rule-before"></a>
#### before:_date_

The field under validation must be a value preceding the given date. The date accepts the same values as the [after](#rule-after) rule, including the name of another field.

<a name="rule-before-or-equal"></a>
#### before\_or\_equal:_date_

The field under validation must be a value preceding or equal to the given date. The date accepts the same values as the [after](#rule-after) rule, including the name of another field.

<a name="rule-between"></a>
#### between:_min_,_max_

The field under validation must have a size between the given _min_ and _max_ (inclusive). Strings, numerics, arrays, and files are evaluated in the same fashion as the [size](#rule-size) rule.

<a name="rule-boolean"></a>
#### boolean

The field under validation must be able to be cast as a boolean. Accepted input are `True`, `False`, `1`, `0`, `"1"`, `"0"`, `"true"` and `"false"`.

<a name="rule-confirmed"></a>
#### confirmed

The field under validation must have a matching field of `{field}_confirmation`. For example, if the field under validation is `password`, a matching `password_confirmation` field must be present in the input.

You may also pass a custom confirmation field name. For example, `confirmed:repeat_username` will expect the field `repeat_username` to match the field under validation.

<a name="rule-contains"></a>
#### contains:_foo_,_bar_,...

The field under validation must be a list that contains all of the given parameter values:

```python
'roles': 'required|array|contains:admin'
```

<a name="rule-date"></a>
#### date

The field under validation must be a valid date: a `date` or `datetime` object, or a string the date parser understands. It reads ISO 8601 (`2026-12-09`, `2026-12-09T10:30:00`, with or without `Z` or an offset), `2026-12-09 10:30`, `2026/12/09`, `09-12-2026`, `09/12/2026`, `12/09/2026`, `09 Dec 2026`, `09 December 2026`, `Dec 09, 2026`, `20261209`, and the words `today`, `tomorrow`, `yesterday` and `now`. Numbers are not dates.

<a name="rule-date-equals"></a>
#### date_equals:_date_

The field under validation must be equal to the given date. The date accepts the same values as the [after](#rule-after) rule.

<a name="rule-date-format"></a>
#### date_format:_format_,...

The field under validation must match one of the given _formats_. You should use **either** `date` or `date_format` when validating a field, not both.

Formats are written with PHP's letters, as in Laravel (`Y-m-d`, `d/m/Y H:i`), and are translated to Python's. A format that contains `%` is taken as a Python `strftime` format as it is:

```python
'published_on': 'date_format:Y-m-d'
'starts_at': 'date_format:Y-m-d H:i,Y-m-d'
'birthday': 'date_format:%d.%m.%Y'
```

<a name="rule-decimal"></a>
#### decimal:_min_,_max_

The field under validation must be numeric and must contain the specified number of decimal places:

```python
# Must have exactly two decimal places (9.99)...
'price': 'decimal:2'

# Must have 2 to 4 decimal places...
'price': 'decimal:2,4'
```

<a name="rule-declined"></a>
#### declined

The field under validation must be `"no"`, `"off"`, `0`, `"0"`, `False`, or `"false"`.

<a name="rule-declined-if"></a>
#### declined_if:anotherfield,value,...

The field under validation must be declined (as above) if another field under validation is equal to a specified value.

<a name="rule-different"></a>
#### different:_field_

The field under validation must have a different value than _field_.

<a name="rule-digits"></a>
#### digits:_value_

The integer under validation must have an exact length of _value_. Only the characters `0-9` count, so signs and decimal points fail.

<a name="rule-digits-between"></a>
#### digits_between:_min_,_max_

The integer validation must have a length between the given _min_ and _max_.

<a name="rule-dimensions"></a>
#### dimensions

The file under validation must be an image meeting the dimension constraints as specified by the rule's parameters:

```python
'avatar': 'dimensions:min_width=100,min_height=200'
```

Available constraints are: _min\_width_, _max\_width_, _min\_height_, _max\_height_, _width_, _height_, _ratio_.

A _ratio_ constraint should be represented as width divided by height. This can be specified either by a fraction like `3/2` or a float like `1.5`:

```python
'avatar': 'dimensions:ratio=3/2'
```

Since this rule requires several arguments, you may use the `Rule.dimensions` method to fluently construct the rule:

```python
from venom import Rule, Validator

Validator(data, {
    'avatar': [
        'required',
        Rule.dimensions().maxWidth(1000).maxHeight(500).ratio('3/2'),
    ],
})
```

Image sizes are read from PNG, GIF, JPEG, BMP, WebP and SVG files without any imaging library.

<a name="rule-distinct"></a>
#### distinct

When validating arrays, the field under validation must not have any duplicate values:

```python
'foo.*.id': 'distinct'
```

Distinct uses loose comparisons by default (`'1'` equals `1`). To use strict comparisons, you may add the `strict` parameter to your validation rule definition:

```python
'foo.*.id': 'distinct:strict'
```

You may add `ignore_case` to the validation rule's arguments to make the rule ignore capitalization differences:

```python
'foo.*.id': 'distinct:ignore_case'
```

Every copy of a duplicated value is reported, so two equal items give two errors.

<a name="rule-doesnt-contain"></a>
#### doesnt_contain:_foo_,_bar_,...

The field under validation must be a list that contains none of the given parameter values:

```python
'tags': 'required|array|doesnt_contain:spam,ads'
```

<a name="rule-doesnt-start-with"></a>
#### doesnt_start_with:_foo_,_bar_,...

The field under validation must not start with one of the given values.

<a name="rule-doesnt-end-with"></a>
#### doesnt_end_with:_foo_,_bar_,...

The field under validation must not end with one of the given values.

<a name="rule-email"></a>
#### email

The field under validation must be formatted as an email address. By default the address is checked against an RFC-style pattern, with a 64 character limit on the part before `@` and 320 characters overall. You may add options:

```python
'email': 'email:dns,spoof'
```

| Option | What it adds |
| --- | --- |
| `rfc`, `strict`, `filter` | The standard pattern check (also done with no options). |
| `dns` | The domain must resolve in DNS. |
| `spoof` | The address must be plain ASCII, ruling out look-alike characters. |

<a name="rule-ends-with"></a>
#### ends_with:_foo_,_bar_,...

The field under validation must end with one of the given values.

<a name="rule-enum"></a>
#### enum

The `Enum` rule validates whether the field under validation contains a valid enum value. It takes the enum class, so it is always built with `Rule.enum`:

```python
from enum import Enum

from venom import Rule


class ServerStatus(Enum):
    ACTIVE = 'active'
    INACTIVE = 'inactive'


request.validate({
    'status': [Rule.enum(ServerStatus)],
})
```

A member's value or its name both pass. The `Enum` rule's `only` and `exclude` methods may be used to limit which enum cases should be considered valid:

```python
Rule.enum(ServerStatus).only([ServerStatus.ACTIVE])

Rule.enum(ServerStatus).exclude([ServerStatus.INACTIVE])
```

<a name="rule-exclude"></a>
#### exclude

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods.

<a name="rule-exclude-if"></a>
#### exclude_if:_anotherfield_,_value_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if the _anotherfield_ field is equal to _value_.

If complex conditional exclusion logic is required, you may utilize the `Rule.excludeIf` method. This method accepts a boolean or a function. When given a function, the function should return `True` or `False` to indicate if the field under validation should be excluded:

```python
from venom import Rule, Validator

Validator(request.all(), {
    'role_id': Rule.excludeIf(request.user().isAdmin),
})

Validator(request.all(), {
    'role_id': Rule.excludeIf(lambda: request.user().isAdmin),
})
```

<a name="rule-exclude-unless"></a>
#### exclude_unless:_anotherfield_,_value_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods unless _anotherfield_'s field is equal to _value_.

<a name="rule-exclude-with"></a>
#### exclude_with:_anotherfield_,...

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if any of the _anotherfield_ fields are present.

<a name="rule-exclude-without"></a>
#### exclude_without:_anotherfield_,...

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if any of the _anotherfield_ fields are not present.

<a name="rule-exists"></a>
#### exists:_table_,_column_

The field under validation must exist in a given database table.

<a name="basic-usage-of-exists-rule"></a>
#### Basic Usage of Exists Rule

```python
'state': 'exists:states'
```

If the `column` option is not specified, the field name will be used. So, in this case, the rule will validate that the `states` database table contains a record with a `state` column value matching the request's `state` attribute value.

<a name="specifying-a-custom-column-name"></a>
#### Specifying a Custom Column Name

You may explicitly specify the database column name that should be used by the validation rule by placing it after the database table name:

```python
'state': 'exists:states,abbreviation'
```

`exists:states.abbreviation` is the same rule written with a dot. When the field holds a list, every value in it must exist.

If you would like to customize the query executed by the validation rule, you may use the `Rule` class to fluently define the rule:

```python
from venom import Rule, Validator

Validator(data, {
    'email': [
        'required',
        Rule.exists('staff').where('account_id', 1),
    ],
})
```

The builder offers `where(column, value)` (a list value means "in"), `whereNot`, `whereNull`, `whereNotNull`, `whereIn`, `whereNotIn`, `withoutTrashed(column='deleted_at')` and `onlyTrashed(column='deleted_at')`. `where` also accepts a function, which receives the query so you can add clauses of your own. The first argument may be a model class instead of a table name: `Rule.exists(User, 'email')`.

<a name="rule-extensions"></a>
#### extensions:_foo_,_bar_,...

The file under validation must have a user-assigned extension corresponding to one of the listed extensions:

```python
'photo': ['required', 'extensions:jpg,png']
```

> [!WARNING]
> You should never rely on validating a file by its user-assigned extension alone. This rule should typically always be used in combination with the [mimes](#rule-mimes) or [mimetypes](#rule-mimetypes) rules.

<a name="rule-file"></a>
#### file

The field under validation must be a successfully uploaded file.

<a name="rule-filled"></a>
#### filled

The field under validation must not be empty when it is present.

<a name="rule-gt"></a>
#### gt:_field_

The field under validation must be greater than the given _field_ or _value_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [size](#rule-size) rule:

```python
'max_price': 'integer|gt:min_price'
'age': 'integer|gt:17'
```

<a name="rule-gte"></a>
#### gte:_field_

The field under validation must be greater than or equal to the given _field_ or _value_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [size](#rule-size) rule.

<a name="rule-hex-color"></a>
#### hex_color

The field under validation must contain a valid color value in [hexadecimal](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color) format: `#` followed by 3, 4, 6 or 8 hex digits.

<a name="rule-image"></a>
#### image

The file under validation must be an image (jpg, jpeg, png, bmp, gif, or webp), judged by the file's actual content, not its name.

> [!WARNING]
> By default, the image rule does not allow SVG files due to the possibility of XSS vulnerabilities. If you need to allow SVG files, you may provide the `allow_svg` directive to the `image` rule (`image:allow_svg`).

<a name="rule-in"></a>
#### in:_foo_,_bar_,...

The field under validation must be included in the given list of values. Since this rule often requires you to build a list, the `Rule.in_` method may be used to fluently construct the rule:

```python
from venom import Rule, Validator

Validator(data, {
    'zones': [
        'required',
        Rule.in_(['first-zone', 'second-zone']),
    ],
})
```

When the `in` rule is combined with the `array` rule, each value in the input array must be present within the list of values provided to the `in` rule. In the following example, the `LAS` airport code in the input array is invalid since it is not contained in the list of airports provided to the `in` rule:

```python
input = {
    'airports': ['NYC', 'LAS'],
}

Validator(input, {
    'airports': [
        'required',
        'array',
    ],
    'airports.*': Rule.in_(['NYC', 'LIT']),
})
```

`Rule.in_` also accepts an `Enum` class, whose values become the list. The method is `in_` because `in` is a reserved word in Python.

<a name="rule-in-array"></a>
#### in_array:_anotherfield_.*

The field under validation must exist in _anotherfield_'s values:

```python
'pick': 'in_array:options.*'
```

<a name="rule-integer"></a>
#### integer

The field under validation must be an integer: a Python `int` (not `bool`), or a string of digits with an optional sign.

<a name="rule-ip"></a>
#### ip

The field under validation must be an IP address.

<a name="rule-ipv4"></a>
#### ipv4

The field under validation must be an IPv4 address.

<a name="rule-ipv6"></a>
#### ipv6

The field under validation must be an IPv6 address.

<a name="rule-json"></a>
#### json

The field under validation must be a valid JSON string.

<a name="rule-list"></a>
#### list

The field under validation must be a list (or tuple). A dict fails.

<a name="rule-lowercase"></a>
#### lowercase

The field under validation must be lowercase.

<a name="rule-lt"></a>
#### lt:_field_

The field under validation must be less than the given _field_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [size](#rule-size) rule.

<a name="rule-lte"></a>
#### lte:_field_

The field under validation must be less than or equal to the given _field_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [size](#rule-size) rule.

<a name="rule-mac"></a>
#### mac_address

The field under validation must be a MAC address, such as `00:1A:2B:3C:4D:5E`, `00-1A-2B-3C-4D-5E` or `001A.2B3C.4D5E`.

<a name="rule-max"></a>
#### max:_value_

The field under validation must be less than or equal to a maximum _value_. Strings, numerics, arrays, and files are evaluated in the same fashion as the [size](#rule-size) rule.

<a name="rule-max-digits"></a>
#### max_digits:_value_

The integer under validation must have a maximum length of _value_.

<a name="rule-mimetypes"></a>
#### mimetypes:_text/plain_,...

The file under validation must match one of the given MIME types:

```python
'video': 'mimetypes:video/avi,video/mpeg,video/quicktime'
```

A type may end in `/*` to match a whole family: `mimetypes:image/*`. The MIME type is detected from the file's content, falling back to the type the browser sent.

<a name="rule-mimes"></a>
#### mimes:_foo_,...

The file under validation must have a MIME type corresponding to one of the listed extensions:

```python
'photo': 'mimes:jpg,bmp,png'
```

Even though you only need to specify the extensions, this rule actually validates the MIME type of the file by reading the file's contents and guessing its MIME type. `jpg` and `jpeg` are treated as the same.

<a name="rule-min"></a>
#### min:_value_

The field under validation must have a minimum _value_. Strings, numerics, arrays, and files are evaluated in the same fashion as the [size](#rule-size) rule.

<a name="rule-min-digits"></a>
#### min_digits:_value_

The integer under validation must have a minimum length of _value_.

<a name="rule-multiple-of"></a>
#### multiple_of:_value_

The field under validation must be a multiple of _value_. Decimals work exactly: `'0.3'` is a multiple of `0.1`.

<a name="rule-missing"></a>
#### missing

The field under validation must not be present in the input data.

<a name="rule-missing-if"></a>
#### missing_if:_anotherfield_,_value_,...

The field under validation must not be present if the _anotherfield_ field is equal to any _value_.

<a name="rule-missing-unless"></a>
#### missing_unless:_anotherfield_,_value_

The field under validation must not be present unless the _anotherfield_ field is equal to any _value_.

<a name="rule-missing-with"></a>
#### missing_with:_foo_,_bar_,...

The field under validation must not be present _only if_ any of the other specified fields are present.

<a name="rule-missing-with-all"></a>
#### missing_with_all:_foo_,_bar_,...

The field under validation must not be present _only if_ all of the other specified fields are present.

<a name="rule-not-in"></a>
#### not_in:_foo_,_bar_,...

The field under validation must not be included in the given list of values. The `Rule.notIn` method may be used to fluently construct the rule:

```python
from venom import Rule

Validator(data, {
    'toppings': [
        'required',
        Rule.notIn(['sprinkles', 'cherries']),
    ],
})
```

<a name="rule-not-regex"></a>
#### not_regex:_pattern_

The field under validation must not match the given regular expression.

The pattern may be written between delimiters, PHP style (`/^.+$/i`, with the flags `i`, `m`, `s`, `x` and `u`), or bare. Python's `re` module runs it:

```python
'username': 'not_regex:/^admin/i'
```

> [!WARNING]
> When using the `regex` / `not_regex` patterns, a pattern that contains `|` is kept whole after `regex:`, but it is still clearer to give the rules as a list instead of a `|` delimited string.

<a name="rule-nullable"></a>
#### nullable

The field under validation may be `None`. The other rules on the field are skipped when it is.

<a name="rule-numeric"></a>
#### numeric

The field under validation must be numeric: an `int`, `float` or `Decimal` (not `bool`, NaN or infinity), or a string such as `'42'`, `'-1.5'` or `'1e3'`.

<a name="rule-present"></a>
#### present

The field under validation must exist in the input data, even if it is empty.

<a name="rule-present-if"></a>
#### present_if:_anotherfield_,_value_,...

The field under validation must be present if the _anotherfield_ field is equal to any _value_.

<a name="rule-present-unless"></a>
#### present_unless:_anotherfield_,_value_

The field under validation must be present unless the _anotherfield_ field is equal to any _value_.

<a name="rule-present-with"></a>
#### present_with:_foo_,_bar_,...

The field under validation must be present _only if_ any of the other specified fields are present.

<a name="rule-present-with-all"></a>
#### present_with_all:_foo_,_bar_,...

The field under validation must be present _only if_ all of the other specified fields are present.

<a name="rule-prohibited"></a>
#### prohibited

The field under validation must be missing or empty. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `None`.
- The value is an empty string, or only whitespace.
- The value is an empty list or dict.
- The value is an uploaded file with no content.

</div>

<a name="rule-prohibited-if"></a>
#### prohibited_if:_anotherfield_,_value_,...

The field under validation must be missing or empty if the _anotherfield_ field is equal to any _value_.

If complex conditional prohibition logic is required, you may utilize the `Rule.prohibitedIf` method. This method accepts a boolean or a function. When given a function, the function should return `True` or `False` to indicate if the field under validation should be prohibited:

```python
from venom import Rule, Validator

Validator(request.all(), {
    'role_id': Rule.prohibitedIf(request.user().isAdmin),
})

Validator(request.all(), {
    'role_id': Rule.prohibitedIf(lambda: request.user().isAdmin),
})
```

<a name="rule-prohibited-if-accepted"></a>
#### prohibited_if_accepted:_anotherfield_,...

The field under validation must be missing or empty if the _anotherfield_ field is [accepted](#rule-accepted).

<a name="rule-prohibited-if-declined"></a>
#### prohibited_if_declined:_anotherfield_,...

The field under validation must be missing or empty if the _anotherfield_ field is [declined](#rule-declined).

<a name="rule-prohibited-unless"></a>
#### prohibited_unless:_anotherfield_,_value_,...

The field under validation must be missing or empty unless the _anotherfield_ field is equal to any _value_.

<a name="rule-prohibits"></a>
#### prohibits:_anotherfield_,...

If the field under validation is not missing or empty, all fields in _anotherfield_ must be missing or empty.

<a name="rule-regex"></a>
#### regex:_pattern_

The field under validation must match the given regular expression. The pattern is written as for [not_regex](#rule-not-regex), and is searched for anywhere in the value, so anchor it with `^` and `$` to match the whole value:

```python
'code': 'regex:/^[A-Z]{3}-\\d{4}$/'
```

<a name="rule-required"></a>
#### required

The field under validation must be present in the input data and not empty. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `None`.
- The value is an empty string, or only whitespace.
- The value is an empty list or dict.
- The value is an uploaded file with no content.

</div>

<a name="rule-required-if"></a>
#### required_if:_anotherfield_,_value_,...

The field under validation must be present and not empty if the _anotherfield_ field is equal to any _value_. Values compare loosely, as a form would: `'1'` equals `1` and `'true'` equals `True`.

If you would like to construct a more complex condition for the `required_if` rule, you may use the `Rule.requiredIf` method. This method accepts a boolean or a function. When passed a function, the function should return `True` or `False` to indicate if the field under validation is required:

```python
from venom import Rule, Validator

Validator(request.all(), {
    'role_id': Rule.requiredIf(request.user().isAdmin),
})

Validator(request.all(), {
    'role_id': Rule.requiredIf(lambda: request.user().isAdmin),
})
```

<a name="rule-required-if-accepted"></a>
#### required_if_accepted:_anotherfield_,...

The field under validation must be present and not empty if the _anotherfield_ field is [accepted](#rule-accepted).

<a name="rule-required-if-declined"></a>
#### required_if_declined:_anotherfield_,...

The field under validation must be present and not empty if the _anotherfield_ field is [declined](#rule-declined).

<a name="rule-required-unless"></a>
#### required_unless:_anotherfield_,_value_,...

The field under validation must be present and not empty unless the _anotherfield_ field is equal to any _value_.

<a name="rule-required-with"></a>
#### required_with:_foo_,_bar_,...

The field under validation must be present and not empty _only if_ any of the other specified fields are present and not empty.

<a name="rule-required-with-all"></a>
#### required_with_all:_foo_,_bar_,...

The field under validation must be present and not empty _only if_ all of the other specified fields are present and not empty.

<a name="rule-required-without"></a>
#### required_without:_foo_,_bar_,...

The field under validation must be present and not empty _only when_ any of the other specified fields are empty or not present.

<a name="rule-required-without-all"></a>
#### required_without_all:_foo_,_bar_,...

The field under validation must be present and not empty _only when_ all of the other specified fields are empty or not present.

<a name="rule-required-array-keys"></a>
#### required_array_keys:_foo_,_bar_,...

The field under validation must be a dict and must contain at least the specified keys.

<a name="rule-same"></a>
#### same:_field_

The given _field_ must match the field under validation.

<a name="rule-size"></a>
#### size:_value_

The field under validation must have a size matching the given _value_. For string data, _value_ corresponds to the number of characters. For numeric data, _value_ corresponds to a given integer value (the attribute must also have the `numeric` or `integer` rule). For an array, _size_ corresponds to the number of items. For files, _size_ corresponds to the file size in kilobytes. Let's look at some examples:

```python
# Validate that a string is exactly 12 characters long...
'title': 'size:12'

# Validate that a provided integer equals 10...
'seats': 'integer|size:10'

# Validate that an array has exactly 5 elements...
'tags': 'array|size:5'

# Validate that an uploaded file is exactly 512 kilobytes...
'image': 'file|size:512'
```

<a name="rule-starts-with"></a>
#### starts_with:_foo_,_bar_,...

The field under validation must start with one of the given values.

<a name="rule-string"></a>
#### string

The field under validation must be a string. If you would like to allow the field to also be `None`, you should assign the `nullable` rule to the field.

<a name="rule-timezone"></a>
#### timezone

The field under validation must be a valid timezone identifier, such as `Africa/Lagos` or `UTC`, according to Python's `zoneinfo` database.

<a name="rule-ulid"></a>
#### ulid

The field under validation must be a valid [Universally Unique Lexicographically Sortable Identifier](https://github.com/ulid/spec) (ULID).

<a name="rule-unique"></a>
#### unique:_table_,_column_

The field under validation must not exist within the given database table.

**Specifying a Custom Column Name:**

The `column` option may be used to specify the field's corresponding database column. If the `column` option is not specified, the name of the field under validation will be used:

```python
'email': 'unique:users,email_address'
```

<a name="forcing-a-unique-rule-to-ignore-a-given-id"></a>
**Forcing a Unique Rule to Ignore a Given ID:**

Sometimes, you may wish to ignore a given ID during unique validation. For example, consider an "update profile" screen that includes the user's name, email address, and location. You will probably want to verify that the email address is unique. However, if the user only changes the name field and not the email field, you do not want a validation error to be thrown because the user is already the owner of the email address in question.

To instruct the validator to ignore the user's ID, we'll use the `Rule` class to fluently define the rule:

```python
from venom import Rule, Validator

Validator(data, {
    'email': [
        'required',
        Rule.unique('users').ignore(user.id),
    ],
})
```

Instead of passing the model key's value to the `ignore` method, you may also pass the entire model instance. Venom will automatically extract the key from the model:

```python
Rule.unique('users').ignore(user)
```

If your table uses a primary key column name other than `id`, you may specify the name of the column when calling the `ignore` method:

```python
Rule.unique('users').ignore(user.id, 'user_id')
```

The string form takes the same values in order: `unique:users,email,5,user_id` ignores the row whose `user_id` is 5.

**Adding Additional Where Clauses:**

You may specify additional query conditions by customizing the query using the `where` method. For example, let's add a query condition that scopes the query to only search records that have an `account_id` column value of `1`:

```python
Rule.unique('users').where('account_id', 1)
```

`Rule.unique` has the same `where` methods as [`Rule.exists`](#rule-exists), including `withoutTrashed()`.

<a name="rule-uppercase"></a>
#### uppercase

The field under validation must be uppercase.

<a name="rule-url"></a>
#### url

The field under validation must be a valid URL. By default the schemes `http`, `https`, `ftp`, `ftps`, `mailto`, `file`, `ssh` and `git` are allowed. If you would like to specify the URL protocols that should be considered valid, you may pass the protocols as validation rule parameters:

```python
'url': 'url'
'url': 'url:http,https'
'game': 'url:minecraft,steam'
```

<a name="rule-uuid"></a>
#### uuid

The field under validation must be a valid RFC 9562 universally unique identifier (UUID), in its canonical hyphenated form.

You can also validate that the given UUID matches a UUID specification by version:

```python
'uuid': 'uuid:4'
```

<a name="conditionally-adding-rules"></a>
## Conditionally Adding Rules

<a name="skipping-validation-when-fields-have-certain-values"></a>
#### Skipping Validation When Fields Have Certain Values

You may occasionally wish to not validate a given field if another field has a given value. You may accomplish this using the `exclude_if` validation rule. In this example, the `appointment_date` and `doctor_name` fields will not be validated if the `has_appointment` field has a value of `False`:

```python
from venom import Validator

validator = Validator(data, {
    'has_appointment': 'required|boolean',
    'appointment_date': 'exclude_if:has_appointment,false|required|date',
    'doctor_name': 'exclude_if:has_appointment,false|required|string',
})
```

Alternatively, you may use the `exclude_unless` rule to not validate a given field unless another field has a given value:

```python
validator = Validator(data, {
    'has_appointment': 'required|boolean',
    'appointment_date': 'exclude_unless:has_appointment,true|required|date',
    'doctor_name': 'exclude_unless:has_appointment,true|required|string',
})
```

<a name="validating-when-present"></a>
#### Validating When Present

In some situations, you may wish to run validation checks against a field **only** if that field is present in the data being validated. To quickly accomplish this, add the `sometimes` rule to your rule list:

```python
validator = Validator(data, {
    'email': 'sometimes|required|email',
})
```

In the example above, the `email` field will only be validated if it is present in the data. The demo application's update request uses this so its API can change one field at a time:

```python
return {
    'title': 'sometimes|required|string|max:120',
    'body': 'sometimes|required|string|min:10',
    'published': 'boolean',
}
```

<a name="complex-conditional-validation"></a>
#### Complex Conditional Validation

Sometimes you may wish to add validation rules based on more complex conditional logic. For example, you may wish to require a given field only if another field has a greater value than 100. Or, you may need two fields to have a given value only when another field is present. Adding these validation rules doesn't have to be a pain. First, create a `Validator` instance with your _static rules_ that never change:

```python
from venom import Validator

validator = Validator(request.all(), {
    'email': 'required|email',
    'games': 'required|integer|min:0',
})
```

Let's assume our web application is for game collectors. If a game collector registers with our application and they own more than 100 games, we want them to explain why they own so many games. For example, perhaps they run a game resale shop, or maybe they just enjoy collecting games. To conditionally add this requirement, we can use the `sometimes` method on the `Validator` instance:

```python
validator.sometimes('reason', 'required|max:500', lambda input: int(input.games) >= 100)
```

The first argument passed to the `sometimes` method is the name of the field we are conditionally validating. The second argument is a list of the rules we want to add. If the function passed as the third argument returns `True`, the rules will be added. This method makes it a breeze to build complex conditional validations. You may even add conditional validations for several fields at once:

```python
validator.sometimes(['reason', 'cost'], 'required', lambda input: int(input.games) >= 100)
```

> [!NOTE]
> The `input` parameter passed to your function reads the data under validation as attributes (`input.games`) or keys (`input['games']`, which accepts dot notation), and a missing field reads as `None`.

<a name="complex-conditional-array-validation"></a>
#### Complex Conditional Array Validation

Sometimes you may want to validate a field based on another field in the same nested array whose index you do not know. In these situations, you may allow your function to receive a second argument which will be the current individual item in the array being validated:

```python
input = {
    'channels': [
        {
            'type': 'email',
            'address': 'abigail@example.com',
        },
        {
            'type': 'url',
            'address': 'https://example.com',
        },
    ],
}

validator.sometimes('channels.*.address', 'email', lambda input, item: item.type == 'email')

validator.sometimes('channels.*.address', 'url', lambda input, item: item.type != 'email')
```

Like the `input` parameter passed to the function, the `item` parameter is read as attributes or keys when the item is a dict.

<a name="rule-when"></a>
#### Choosing Rules With Rule.when

`Rule.when(condition, rules, defaultRules)` picks between two sets of rules while the rules are read. The condition is a boolean, a function with no arguments, or a function that receives the data:

```python
from venom import Rule

Validator(data, {
    'company': [Rule.when(data.get('type') == 'business', 'required|string', 'nullable')],
    'vat_number': [Rule.when(lambda input: input.get('country') == 'NG', ['required', 'digits:10'])],
})
```

`Rule.unless` is the same with the condition reversed.

<a name="validating-arrays"></a>
## Validating Arrays

As discussed in the [array validation rule documentation](#rule-array), the `array` rule accepts a list of allowed array keys. If any additional keys are present within the array, validation will fail:

```python
from venom import Validator

input = {
    'user': {
        'name': 'Taylor Otwell',
        'username': 'taylorotwell',
        'admin': True,
    },
}

Validator(input, {
    'user': 'array:name,username',
})
```

<a name="validating-nested-array-input"></a>
### Validating Nested Array Input

Validating nested array based form input fields doesn't have to be a pain. You may use "dot notation" to validate attributes within an array. For example, if the incoming HTTP request contains a `photos[profile]` field, you may validate it like so:

```python
validator = Validator(request.all(), {
    'photos.profile': 'required|image',
})
```

You may also validate each element of an array. For example, to validate that each email in a given array input field is unique, you may do the following:

```python
validator = Validator(request.all(), {
    'person.*.email': 'email|unique:users',
    'person.*.first_name': 'required_with:person.*.last_name',
})
```

Errors are reported under the concrete key, such as `person.1.email`. A wildcard rule with no matching items passes: `'items.*.name': 'required'` is satisfied by an empty `items`. Add `'items': 'required|array'` when the list itself must have entries.

Likewise, you may use the `*` character when specifying [custom validation messages](#manual-customizing-the-error-messages), making it a breeze to use a single validation message for array based fields:

```python
messages = {
    'person.*.email.unique': 'Each person must have a unique email address',
}
```

The same goes for attribute names: `{'person.*.email': 'email'}`.

<a name="validating-files"></a>
## Validating Files

Uploaded files reach the rules as `UploadedFile` objects (`request.file('avatar')` returns one). Use the [file](#rule-file), [image](#rule-image), [mimes](#rule-mimes), [mimetypes](#rule-mimetypes), [extensions](#rule-extensions) and [dimensions](#rule-dimensions) rules, and the size rules, which count kilobytes for files:

```python
request.validate({
    'attachment': 'required|file|mimes:pdf,docx|max:2048',
    'avatar': 'nullable|image|dimensions:min_width=200,min_height=200|max:1024',
})
```

The `Rule.file()` builder expresses the same thing fluently. Sizes may be numbers of kilobytes or strings with a unit (`'b'`, `'kb'`, `'mb'`, `'gb'`):

```python
from venom import Rule

request.validate({
    'attachment': [
        'required',
        Rule.file().extensions(['pdf', 'docx']).min(1).max('10mb'),
    ],
    'photo': [
        'required',
        Rule.imageFile().max('2mb').dimensions(Rule.dimensions().maxWidth(2000).maxHeight(2000)),
    ],
})
```

`extensions` (or `withTypes`) checks by MIME type: a list of extensions becomes a `mimes` rule, and a list of MIME types such as `['application/pdf']` becomes a `mimetypes` rule. `size(kilobytes)` sets an exact size.

Outside a request, build an upload yourself, which is handy in tests:

```python
from venom import UploadedFile

avatar = UploadedFile('avatar.png', pngBytes, 'image/png')

avatar.getSize()        # bytes
avatar.getMimeType()    # detected from the content
avatar.extension()      # 'png'
avatar.dimensions()     # (width, height)
avatar.store('storage/app/avatars')
```

<a name="validating-passwords"></a>
## Validating Passwords

To ensure that passwords have an adequate level of complexity, you may use the `Password` rule object:

```python
from venom import Validator
from venom_validator import Password

validator = Validator(request.all(), {
    'password': ['required', 'confirmed', Password.min(8)],
})
```

> [!WARNING]
> Import the rule from `venom_validator`. The `Password` exported by `venom` is the password reset broker from authentication. `Rule.password()` also returns the rule class: `Rule.password().min(8)`.

The `Password` rule object allows you to easily customize the password complexity requirements for your application, such as specifying that passwords require at least one letter, number, symbol, or characters with mixed casing:

```python
# Require at least 8 characters...
Password.min(8)

# Require at least one letter...
Password.min(8).letters()

# Require at least one uppercase and one lowercase letter...
Password.min(8).mixedCase()

# Require at least one number...
Password.min(8).numbers()

# Require at least one symbol...
Password.min(8).symbols()

# No more than 64 characters...
Password.min(8).max(64)
```

In addition, you may ensure that a password has not been compromised in a public password data breach leak using the `uncompromised` method:

```python
Password.min(8).uncompromised()
```

Internally, the `Password` rule object uses the [k-Anonymity](https://en.wikipedia.org/wiki/K-anonymity) model to determine if a password has been leaked via the [haveibeenpwned.com](https://haveibeenpwned.com) service without sacrificing the user's privacy or security: only the first five characters of the password's SHA-1 hash leave your server. If the service cannot be reached, the check passes.

By default, if a password appears at least once in a data leak, it will be considered compromised. You can customize this threshold using the first argument of the `uncompromised` method:

```python
# Ensure the password appears less than 3 times in the same data leak...
Password.min(8).uncompromised(3)
```

In tests, replace the lookup so nothing goes over the network:

```python
Password.compromisedChecker = lambda value, threshold: value == 'password123'
```

Of course, you may chain all the methods in the examples above:

```python
Password.min(8).letters().mixedCase().numbers().symbols().uncompromised()
```

`rules([...])` adds rules of your own to the password check:

```python
Password.min(8).rules(['not_in:password,secret'])
```

<a name="defining-default-password-rules"></a>
#### Defining Default Password Rules

You may find it convenient to specify the default validation rules for passwords in a single location of your application. You can easily accomplish this using the `Password.defaults` method, which accepts a function. The function given to the `defaults` method should return the default configuration of the Password rule. Typically, the `defaults` rule should be called within the `boot` method of one of your application's service providers:

```python
from venom import ServiceProvider, config, public
from venom_validator import Password


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Password.defaults(lambda: Password.min(12).mixedCase().uncompromised()
                          if config('app.env') == 'production' else Password.min(8))
```

Then, when you would like to apply the default rules to a particular password undergoing validation, you may invoke `Password.defaults` with no arguments, or use `Password.default()`:

```python
'password': ['required', Password.defaults()]
```

`Password.required()` and `Password.sometimes()` return the default rule together with `required` or `sometimes`:

```python
'password': Password.required()
```

<a name="custom-validation-rules"></a>
## Custom Validation Rules

<a name="using-rule-objects"></a>
### Using Rule Objects

Venom provides a variety of helpful validation rules; however, you may wish to specify some of your own. One method of registering custom validation rules is using rule objects. A rule object is a class that extends `ValidationRule` and has a `validate` method. It receives the attribute name, its value, and a function that should be invoked on failure with the validation error message:

```python
from venom import ValidationRule


class Uppercase(ValidationRule):
    def validate(this, attribute, value, fail):
        if value.upper() != value:
            fail('The :attribute must be uppercase.')
```

The message may use `:attribute` and the other placeholders. Calling `fail` more than once adds several messages. Once the rule has been defined, you may attach it to a validator by passing an instance of the rule object with your other validation rules:

```python
request.validate({
    'name': ['required', 'string', Uppercase()],
})
```

Rule objects take arguments in their constructor like any class:

```python
class Divisible(ValidationRule):
    def __init__(this, by):
        this.by = by

    def validate(this, attribute, value, fail):
        if int(value) % this.by:
            fail(f'The :attribute must be divisible by {this.by}.')


'seats': ['integer', Divisible(4)]
```

<a name="accessing-additional-data"></a>
#### Accessing Additional Data

If your custom validation rule class needs to access all of the other data undergoing validation, it can read `this.data`, which the validator sets before calling `validate`. The validator itself is `this.validator`:

```python
from venom import ValidationRule


class SameCurrencyAsAccount(ValidationRule):
    def validate(this, attribute, value, fail):
        if value != this.data.get('account_currency'):
            fail('The :attribute must match the account currency.')
```

A class that does not extend `ValidationRule` works too, as long as it has a `validate(attribute, value, fail)` method; `setData` and `setValidator` are called on it when it defines them.

<a name="using-closures"></a>
### Using Closures

If you only need the functionality of a custom rule once throughout your application, you may use a function instead of a rule object. The function receives the attribute's name, the attribute's value, and a `fail` callback that should be called if validation fails:

```python
from venom import Validator


def notFoo(attribute, value, fail):
    if value == 'foo':
        fail(f'The {attribute} is invalid.')


validator = Validator(request.all(), {
    'title': [
        'required',
        'max:255',
        notFoo,
    ],
})
```

A lambda works for short checks:

```python
'title': ['required', lambda attribute, value, fail: fail('No.') if value == 'no' else None]
```

<a name="implicit-rules"></a>
### Implicit Rules

By default, when an attribute being validated is not present or contains an empty string, normal validation rules, including custom rules, are not run. For example, the [unique](#rule-unique) rule will not be run against an empty string:

```python
from venom import Validator

rules = {'name': 'unique:users,name'}

input = {'name': ''}

Validator(input, rules).passes()  # True
```

For a custom rule to run even when an attribute is empty, the rule must imply that the attribute is required. To quickly create a new implicit rule object, extend `ImplicitRule`:

```python
from venom import ImplicitRule


class RequiredForAdmins(ImplicitRule):
    def validate(this, attribute, value, fail):
        if this.data.get('role') == 'admin' and not value:
            fail('Admins must fill in the :attribute.')
```

A missing value arrives as `None`.

> [!WARNING]
> An "implicit" rule only _implies_ that the attribute is required. Whether it actually invalidates a missing or empty attribute is up to you.

<a name="extending-the-validator"></a>
### Extending the Validator

You may also register a rule under a name, so it can be used in rule strings. `Validator.extend` takes the rule name, a function that returns `True` when the value passes, and an optional default message. The function receives the attribute, the value, the rule's parameters and the validator; it may accept fewer arguments, from the left:

```python
from venom import ServiceProvider, Validator, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Validator.extend('even', lambda attribute, value, parameters: int(value) % 2 == 0,
                         'The :attribute must be even.')

        Validator.extend('startsWithPrefix', lambda attribute, value, parameters, validator:
                         str(value).startswith(parameters[0]))
```

```python
request.validate({
    'count': 'required|even',
    'code': 'starts_with_prefix:NG',
})
```

A camelCase name is registered in snake case, so `startsWithPrefix` is written `starts_with_prefix` in rule strings (or `startsWithPrefix`, which is converted the same way). `Validator.extendImplicit` registers a rule that runs on missing and empty fields too.

To fill in placeholders of your own, register a replacer. It receives the message, the attribute, the rule and the parameters:

```python
Validator.extend('max_words', lambda attribute, value, parameters: len(str(value).split()) <= int(parameters[0]),
                 'The :attribute may not have more than :words words.')

Validator.replacer('max_words', lambda message, attribute, rule, parameters: message.replace(':words', parameters[0]))
```

<a name="database-rules-outside-venom"></a>
## Database Rules Outside Venom

The `exists` and `unique` rules ask a "presence verifier" to count rows. Inside a Venom application this is wired up at boot to the application's database, so they just work. When you use `venom-validator` on its own, give it a connection resolver: a function that returns a connection with Laravel's `table(name)` builder:

```python
from venom_validator import Validator

Validator.useConnection(DB.connection)
```

For tests, an in-memory verifier holds tables as lists of dicts:

```python
from venom_validator import MemoryPresenceVerifier, Validator

Validator.usePresenceVerifier(MemoryPresenceVerifier({
    'users': [
        {'id': 1, 'email': 'ada@example.com'},
    ],
}))

Validator({'email': 'ada@example.com'}, {'email': 'unique:users'}).fails()  # True
```
