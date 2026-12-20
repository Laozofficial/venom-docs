# Mail

- [Introduction](#introduction)
    - [Configuration](#configuration)
    - [Driver Prerequisites](#driver-prerequisites)
    - [Mailgun Driver](#mailgun-driver)
    - [Postmark Driver](#postmark-driver)
    - [Resend Driver](#resend-driver)
    - [SES Driver](#ses-driver)
    - [Failover Configuration](#failover-configuration)
    - [Round Robin Configuration](#round-robin-configuration)
- [Generating Mailables](#generating-mailables)
- [Writing Mailables](#writing-mailables)
    - [Configuring the Sender](#configuring-the-sender)
    - [Configuring the View](#configuring-the-view)
    - [Plain Text Emails](#plain-text-emails)
    - [View Data](#view-data)
    - [Attachments](#attachments)
    - [Inline Attachments](#inline-attachments)
    - [Headers](#headers)
    - [Tags and Metadata](#tags-and-metadata)
    - [Customizing the Message](#customizing-the-message)
    - [The Classic Build Method](#the-classic-build-method)
- [Markdown Mailables](#markdown-mailables)
    - [Generating Markdown Mailables](#generating-markdown-mailables)
    - [Writing Markdown Messages](#writing-markdown-messages)
    - [Button Component](#button-component)
    - [Panel Component](#panel-component)
    - [Table Component](#table-component)
    - [Subcopy](#subcopy-slot)
    - [Customizing the Components](#customizing-the-components)
    - [Customizing the CSS](#customizing-the-css)
- [Sending Mail](#sending-mail)
    - [Looping Over Recipients](#looping-over-recipients)
    - [Sending Mail via a Specific Mailer](#sending-mail-via-a-specific-mailer)
    - [Queueing Mail](#queueing-mail)
    - [Delayed Message Queueing](#delayed-message-queueing)
    - [Pushing to Specific Queues](#pushing-to-specific-queues)
    - [Queueing by Default](#queueing-by-default)
    - [Sending Without a Mailable](#sending-without-a-mailable)
- [Rendering Mailables](#rendering-mailables)
    - [Previewing Mailables in the Browser](#previewing-mailables-in-the-browser)
- [Using a Global "To" Address](#using-a-global-to-address)
- [Events](#events)
- [Testing Mailables](#testing-mailables)
- [Testing Mail Sending](#testing-mail-sending)
- [Mail and Local Development](#mail-and-local-development)
    - [Log Driver](#log-driver)
    - [Array Driver](#array-driver)
    - [Mailpit and Mailtrap](#mailpit-mailtrap)
- [Custom Transports](#custom-transports)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Sending email doesn't have to be complicated. Venom provides a clean, simple email API with drivers for SMTP, Amazon SES, Mailgun, Postmark, Resend and `sendmail`, so you can start with a local SMTP server and move to a cloud provider by changing configuration. Every driver is built in: the providers are called over HTTP directly, with no SDK to install.

Each type of email your application sends is a "mailable" class, usually in `app/Mail`. You send it with the `Mail` facade:

```python
from venom import Mail
from app.Mail import OrderShipped

Mail.to(request.user()).send(OrderShipped(order))
```

```python async
from venom import Mail
from app.Mail import OrderShipped

await Mail.to(request.user()).sendAsync(OrderShipped(order))
```

<a name="configuration"></a>
### Configuration

Email is configured in `config/mail.py`. Each entry under `mailers` is a named mailer with its own transport, and `default` names the mailer used when you don't pick one:

```python
from venom import env

config = {
    'default': env('MAIL_MAILER', 'log'),

    'mailers': {
        'smtp': {
            'transport': 'smtp',
            'host': env('MAIL_HOST', '127.0.0.1'),
            'port': env('MAIL_PORT', 2525),
            'encryption': env('MAIL_ENCRYPTION', 'tls'),
            'username': env('MAIL_USERNAME'),
            'password': env('MAIL_PASSWORD'),
            'timeout': None,
        },
        'ses': {'transport': 'ses'},
        'mailgun': {'transport': 'mailgun'},
        'postmark': {'transport': 'postmark'},
        'resend': {'transport': 'resend'},
        'sendmail': {'transport': 'sendmail', 'path': env('MAIL_SENDMAIL_PATH', '/usr/sbin/sendmail -bs -i')},
        'log': {'transport': 'log', 'channel': env('MAIL_LOG_CHANNEL')},
        'array': {'transport': 'array'},
        'failover': {'transport': 'failover', 'mailers': ['smtp', 'log']},
    },

    'from': {
        'address': env('MAIL_FROM_ADDRESS', 'hello@example.com'),
        'name': env('MAIL_FROM_NAME', 'Example'),
    },
}
```

The `log` mailer, the default in a new project, writes every message to the application log instead of sending it. That keeps development safe: nothing leaves your machine until you choose a real transport.

Besides `from`, the configuration may hold a global `reply_to` address and a `return_path`, plus a `markdown` section for [Markdown mail](#customizing-the-components).

The SMTP transport accepts these options:

| Option | Meaning |
|---|---|
| `host`, `port` | the server |
| `encryption` | `tls` for STARTTLS, `ssl` for a TLS connection from the start (port 465), or `None` |
| `username`, `password` | the login, when the server needs one |
| `timeout` | seconds to wait for the server |
| `local_domain` | the name sent in `EHLO` |
| `verify_peer` | set to `False` to accept a certificate that does not verify, for a local test server |

<a name="driver-prerequisites"></a>
### Driver Prerequisites

The API based drivers read their credentials from `config/services.py`, as in Laravel. Anything set on the mailer itself in `config/mail.py` wins over the services file.

<a name="mailgun-driver"></a>
### Mailgun Driver

Set the mailer's transport to `mailgun` and add your domain and API key to `config/services.py`. For Mailgun's EU region, set the `endpoint`:

```python
'mailgun': {
    'domain': env('MAILGUN_DOMAIN'),
    'secret': env('MAILGUN_SECRET'),
    'endpoint': env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme': 'https',
},
```

<a name="postmark-driver"></a>
### Postmark Driver

Add your server token to `config/services.py`. `message_stream_id` picks a message stream other than the default:

```python
'postmark': {
    'token': env('POSTMARK_TOKEN'),
    'message_stream_id': env('POSTMARK_MESSAGE_STREAM_ID'),
},
```

<a name="resend-driver"></a>
### Resend Driver

Add your API key to `config/services.py`:

```python
'resend': {
    'key': env('RESEND_KEY'),
},
```

<a name="ses-driver"></a>
### SES Driver

The SES driver signs its requests to the SES v2 API itself. Add your credentials to `config/services.py`. A `token` holds a session token for temporary credentials, and `endpoint` points the driver at another address:

```python
'ses': {
    'key': env('AWS_ACCESS_KEY_ID'),
    'secret': env('AWS_SECRET_ACCESS_KEY'),
    'region': env('AWS_DEFAULT_REGION', 'us-east-1'),
},
```

<a name="failover-configuration"></a>
### Failover Configuration

Sometimes the service you send through is down. A `failover` mailer lists other mailers in order. When one of them fails, the next one is tried:

```python
'mailers': {
    'failover': {
        'transport': 'failover',
        'mailers': ['postmark', 'mailgun', 'sendmail'],
        'retry_after': 60,
    },
    # ...
},
```

Then make it your default mailer:

```ini
MAIL_MAILER=failover
```

<a name="round-robin-configuration"></a>
### Round Robin Configuration

A `roundrobin` mailer spreads your mail over several mailers. Each message starts with the next mailer in turn and falls back to the others if that one fails:

```python
'roundrobin': {
    'transport': 'roundrobin',
    'mailers': ['ses', 'postmark'],
},
```

<a name="generating-mailables"></a>
## Generating Mailables

Each type of email is a mailable class in `app/Mail`. Create one with the `make:mail` command:

```shell
venom make:mail OrderShipped
```

Pass `--view` to also create a Fang template, or `--markdown` (or `-m`) for a [Markdown template](#markdown-mailables). Given without a value, the template is named after the class, `mail.order-shipped`, which is the file `resources/views/mail/order-shipped.fang.html`:

```shell
venom make:mail OrderShipped --view

venom make:mail OrderShipped --markdown=mail.orders.shipped
```

The command refuses to overwrite an existing class or template unless you pass `--force`.

<a name="writing-mailables"></a>
## Writing Mailables

A mailable is configured in a few methods: `envelope`, `content` and `attachments`. The `envelope` method returns an `Envelope` with the subject and, sometimes, the recipients. The `content` method returns a `Content` naming the template that renders the message. The `attachments` method returns a list of attachments:

```python
from venom import Attachment, Content, Envelope, Mailable, public


class OrderShipped(Mailable):
    def __init__(this, order):
        this.order = order

    @public
    def envelope(this):
        return Envelope(subject='Order Shipped')

    @public
    def content(this):
        return Content(view='mail.orders.shipped')

    @public
    def attachments(this):
        return [Attachment.fromPath(f'storage/app/invoices/{this.order.id}.pdf')]
```

A mailable without a subject gets one from its class name: `OrderShipped` is sent as "Order Shipped". A class can also set the subject as a class attribute named `subjectLine`:

```python
class WelcomeMail(Mailable):
    subjectLine = 'Welcome aboard'
```

<a name="configuring-the-sender"></a>
### Configuring the Sender

The envelope sets who the message is from. `from_` takes an address, and `replyTo` takes a list of them:

```python
from venom import Address, Envelope

@public
def envelope(this):
    return Envelope(
        from_=Address('jeffrey@example.com', 'Jeffrey Way'),
        replyTo=[Address('taylor@example.com', 'Taylor Otwell')],
        subject='Order Shipped',
    )
```

An address may be written in any of these ways, everywhere Venom takes one:

```python
'ada@example.com'
'Ada Lovelace <ada@example.com>'
Address('ada@example.com', 'Ada Lovelace')
('ada@example.com', 'Ada Lovelace')
{'email': 'ada@example.com', 'name': 'Ada Lovelace'}
user                                       # any object with an `email` (and optionally `name`) attribute
```

The envelope also accepts `to`, `cc` and `bcc` lists, for a mailable that always goes to the same people.

> [!NOTE]
> `from` is a reserved word in Python, so the argument and method are spelled `from_`. The same goes for `with_` and `as_` further down this page.

If your application sends all of its email from the same address, set it once in the `from` section of `config/mail.py`. A mailable that names no sender uses it. Set `reply_to` there the same way:

```python
'from': {'address': env('MAIL_FROM_ADDRESS', 'hello@example.com'), 'name': env('MAIL_FROM_NAME', 'Example')},
'reply_to': {'address': 'support@example.com', 'name': 'Support'},
```

<a name="configuring-the-view"></a>
### Configuring the View

The `content` method names the template that renders the email's HTML. Mail templates are ordinary [Fang views](/docs/{{version}}/fang); keeping them in `resources/views/mail` is a good habit:

```python
@public
def content(this):
    return Content(view='mail.orders.shipped')
```

`html` is a synonym for `view`. To send HTML you already have as a string, use `htmlString`:

```python
return Content(htmlString='<p>Your order is on its way.</p>')
```

<a name="plain-text-emails"></a>
### Plain Text Emails

To send a plain text version next to the HTML, name a text template too. A message with both is sent as `multipart/alternative`, so every mail client shows the best version it can:

```python
@public
def content(this):
    return Content(
        view='mail.orders.shipped',
        text='mail.orders.shipped-text',
    )
```

<a name="view-data"></a>
### View Data

Every public attribute of the mailable is available in its template. So the usual way to get data into the view is to set it in the constructor:

```python
class OrderShipped(Mailable):
    def __init__(this, order):
        this.order = order

    @public
    def content(this):
        return Content(view='mail.orders.shipped')
```

```fang
<div>
    Price: {{ $order->price }}
</div>
```

Attributes whose names start with an underscore stay private to the class.

To shape the data before it reaches the template, pass it in the `with_` argument of `Content`. Keep the raw object in a private attribute so it isn't passed along as well:

```python
class OrderShipped(Mailable):
    def __init__(this, order):
        this._order = order

    @public
    def content(this):
        return Content(
            view='mail.orders.shipped',
            with_={
                'orderName': this._order.name,
                'orderPrice': this._order.price,
            },
        )
```

```fang
<div>
    Price: {{ $orderPrice }}
</div>
```

<a name="attachments"></a>
### Attachments

Return attachments from the `attachments` method. `Attachment.fromPath` attaches a file on disk:

```python
from venom import Attachment

@public
def attachments(this):
    return [Attachment.fromPath('/path/to/file')]
```

Chain `as_` to give it another name and `withMime` to set its type. Without them, the file keeps its name and the type is guessed from it:

```python
return [
    Attachment.fromPath('/path/to/file')
        .as_('name.pdf')
        .withMime('application/pdf'),
]
```

To attach a file from one of your [filesystem disks](/docs/{{version}}/filesystem), use `fromStorage`, or `fromStorageDisk` for a disk other than the default:

```python
return [
    Attachment.fromStorage('/path/to/file'),
    Attachment.fromStorageDisk('s3', '/path/to/file').as_('name.pdf'),
]
```

`fromData` attaches bytes or a string you have in memory, such as a PDF you just generated. Give the attachment a name:

```python
return [
    Attachment.fromData(this.pdf, 'Report.pdf').withMime('application/pdf'),
]
```

<a name="inline-attachments"></a>
### Inline Attachments

Embedding an image in the message body is usually awkward; Venom makes it simple. Every HTML mail template receives a `$message` variable, and its `embed` method attaches an image and returns the `cid:` URL that shows it:

```fang
<body>
    Here is an image:

    <img src="{{ $message->embed($pathToImage) }}">
</body>
```

To embed bytes you already have, use `embedData`:

```fang
<img src="{{ $message->embedData($data, 'example-image.jpg', 'image/jpeg') }}">
```

<a name="headers"></a>
### Headers

Return a `Headers` object from the `headers` method to set the `Message-Id`, the `References` header, or any other text header:

```python
from venom import Headers

@public
def headers(this):
    return Headers(
        messageId='custom-message-id@example.com',
        references=['previous-message@example.com'],
        text={'X-Custom-Header': 'Custom Value'},
    )
```

<a name="tags-and-metadata"></a>
### Tags and Metadata

Providers such as Mailgun and Postmark let you tag messages and attach metadata, for grouping and tracking. Add them in the envelope:

```python
@public
def envelope(this):
    return Envelope(
        subject='Order Shipped',
        tags=['shipment'],
        metadata={'order_id': str(this.order.id)},
    )
```

The Mailgun, Postmark, Resend and SES drivers send them in each provider's own format. Other transports carry them as `X-Tag` and `X-Metadata-*` headers.

<a name="customizing-the-message"></a>
### Customizing the Message

To change the outgoing message directly, add functions to the envelope's `using` list. Each one receives the `Message` just before it is sent:

```python
@public
def envelope(this):
    return Envelope(
        subject='Order Shipped',
        using=[lambda message: message.priority(1).header('X-Campaign', 'autumn')],
    )
```

The `Message` has methods for everything an email can hold: `from_`, `sender`, `returnPath`, `to`, `cc`, `bcc`, `replyTo`, `subject`, `priority` (1 is highest, 5 lowest), `html`, `text`, `attach`, `attachData`, `embed`, `embedData`, `header`, `tag`, `metadata` and `messageId`.

<a name="the-classic-build-method"></a>
### The Classic Build Method

Mailables written in the older Laravel style, with a `build` method and a fluent chain, work too. The chain methods are the ones you know, with `from_` and `with_` spelled for Python:

```python
class OrderShipped(Mailable):
    def __init__(this, order):
        this.order = order

    def build(this):
        return (this.from_('orders@example.com', 'Shop')
            .subject('Your order has shipped')
            .view('mail.orders.shipped')
            .text('mail.orders.shipped-text')
            .with_('trackingUrl', this.order.trackingUrl())
            .attach('/path/to/invoice.pdf', as_='invoice.pdf', mime='application/pdf')
            .attachData(this.order.labelPdf(), 'label.pdf', mime='application/pdf')
            .attachFromStorage('receipts/7.pdf', 'receipt.pdf')
            .tag('shipment')
            .metadata('order_id', this.order.id))
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

The other chain methods are `to`, `cc`, `bcc`, `replyTo`, `markdown`, `html`, `attachMany`, `mailer` (send through a particular mailer), `withMessage` (a function that receives the `Message`, like `using`) and `withTheme`. You may mix both styles: values from `envelope` and `content` win, and recipients from both are combined.

<a name="markdown-mailables"></a>
## Markdown Mailables

Markdown mailables let you use the prebuilt templates and components of mail notifications in your own mailables. You write the message in Markdown, and Venom renders a responsive HTML email from it, with a plain text version alongside.

<a name="generating-markdown-mailables"></a>
### Generating Markdown Mailables

Pass `--markdown` to `make:mail` to create the template as well:

```shell
venom make:mail OrderShipped --markdown=mail.orders.shipped
```

In the mailable's `content` method, name the template with `markdown` instead of `view`:

```python
@public
def content(this):
    return Content(
        markdown='mail.orders.shipped',
        with_={'url': this.orderUrl},
    )
```

<a name="writing-markdown-messages"></a>
### Writing Markdown Messages

Markdown mailables combine Fang components with Markdown, so you can build a message quickly from Venom's prebuilt pieces:

```fang
<x-mail::message>
# Order Shipped

Your order has been shipped!

<x-mail::button :url="$url">
View Order
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!WARNING]
> Don't indent the content of a Markdown mail template. Markdown treats indented lines as code blocks.

<a name="button-component"></a>
### Button Component

The button component renders a centered link button. It takes a `url` and an optional `color`: `primary` (the default), `success` or `error`. Add as many buttons as you like:

```fang
<x-mail::button :url="$url" color="success">
View Order
</x-mail::button>
```

<a name="panel-component"></a>
### Panel Component

The panel component puts a block of text on a slightly different background, to draw attention to it:

```fang
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
### Table Component

The table component turns a Markdown table into an HTML one. Column alignment follows the Markdown syntax:

```fang
<x-mail::table>
| Laravel       | Table         | Example       |
| ------------- | :-----------: | ------------: |
| Col 2 is      | Centered      | $10           |
| Col 3 is      | Right-Aligned | $20           |
</x-mail::table>
```

<a name="subcopy-slot"></a>
### Subcopy

A `subcopy` slot on the message adds small print below the body, the place for a "having trouble with the button?" link:

```fang
<x-mail::message>
Thanks for signing up.

<x-slot:subcopy>
If the button does not work, paste this address into your browser: {{ $url }}
</x-slot:subcopy>
</x-mail::message>
```

<a name="customizing-the-components"></a>
### Customizing the Components

To change how the components look, copy them into your application with `mail:publish`:

```shell
venom mail:publish
```

The files land in `resources/views/vendor/mail`: an `html` folder with the components, a `text` folder with their plain text versions, and the themes in `html/themes`. Then tell Venom to look there first, in `config/mail.py`:

```python
'markdown': {
    'theme': 'default',
    'paths': ['resources/views/vendor/mail'],
},
```

Files you already published are left alone; pass `--force` to overwrite them.

<a name="customizing-the-css"></a>
### Customizing the CSS

The styles of Markdown mail live in `resources/views/vendor/mail/html/themes/default.css` once published. Venom moves the CSS into inline `style` attributes when it renders the message, because many mail clients ignore style sheets.

To build a theme of your own, put a CSS file next to `default.css`, for example `html/themes/brand.css`, and set `theme` in `config/mail.py` to its name:

```python
'markdown': {
    'theme': 'brand',
    'paths': ['resources/views/vendor/mail'],
},
```

To use a theme for one mailable only, set its `theme` class attribute, or call `withTheme('brand')` in a `build` method:

```python
class OrderShipped(Mailable):
    theme = 'brand'
```

<a name="sending-mail"></a>
## Sending Mail

To send a message, call `to` on the `Mail` facade with the recipient and `send` with the mailable. The recipient may be an address, a model with an `email` attribute, or a list of them:

```python
from venom import Controller, Mail, ctx, redirect
from app.Mail import OrderShipped
from app.Models import Order


class OrderShipmentController(Controller):
    def store(this, request: ctx.Request):
        order = Order.findOrFail(request.input('order_id'))

        # Ship the order...

        Mail.to(request.user()).send(OrderShipped(order))

        return redirect('/orders')
```

```python async
from venom import Controller, Mail, ctx, redirect
from app.Mail import OrderShipped
from app.Models import Order


class OrderShipmentController(Controller):
    async def store(this, request: ctx.Request):
        order = await Order.findOrFailAsync(request.input('order_id'))

        # Ship the order...

        await Mail.to(request.user()).sendAsync(OrderShipped(order))

        return redirect('/orders')
```

You are not limited to "to" recipients. Chain `cc` and `bcc` as well:

```python
Mail.to(request.user()).cc(moreUsers).bcc(evenMoreUsers).send(OrderShipped(order))
```

`send` returns a `SentMessage`, whose `getMessageId()` is the id of the message that went out.

<a name="looping-over-recipients"></a>
### Looping Over Recipients

To send a mailable to a list of people one by one, create a new mailable instance for each of them. Reusing one instance would add every earlier recipient to each message:

```python
for recipient in ['taylor@example.com', 'dries@example.com']:
    Mail.to(recipient).send(OrderShipped(order))
```

<a name="sending-mail-via-a-specific-mailer"></a>
### Sending Mail via a Specific Mailer

`Mail.mailer` picks a mailer from your configuration other than the default:

```python
Mail.mailer('postmark').to(request.user()).send(OrderShipped(order))
```

```python async
await Mail.mailer('postmark').to(request.user()).sendAsync(OrderShipped(order))
```

<a name="queueing-mail"></a>
### Queueing Mail

Sending email can slow down a response, so many applications send it from the queue. Use `queue` instead of `send`. Remember to [configure your queues](/docs/{{version}}/queues) first:

```python
Mail.to(request.user()).cc(moreUsers).bcc(evenMoreUsers).queue(OrderShipped(order))
```

```python async
await Mail.to(request.user()).cc(moreUsers).bcc(evenMoreUsers).queueAsync(OrderShipped(order))
```

The mailable is pushed onto the queue as a `SendQueuedMailable` job and sent by a worker. Like any queued object, it must be something Python can pickle.

<a name="delayed-message-queueing"></a>
### Delayed Message Queueing

`later` queues the message and holds it back. The delay is a number of seconds, a `timedelta` or a `datetime`:

```python
from venom import now

Mail.to(request.user()).later(now().addMinutes(10), OrderShipped(order))
```

```python async
from venom import now

await Mail.to(request.user()).laterAsync(now().addMinutes(10), OrderShipped(order))
```

<a name="pushing-to-specific-queues"></a>
### Pushing to Specific Queues

`Mail.queue` and `Mail.later` take the queue name as their last argument:

```python
Mail.queue(OrderShipped(order).to(user), 'emails')

Mail.later(600, OrderShipped(order).to(user), 'emails')
```

```python async
await Mail.queueAsync(OrderShipped(order).to(user), 'emails')

await Mail.laterAsync(600, OrderShipped(order).to(user), 'emails')
```

<a name="queueing-by-default"></a>
### Queueing by Default

If a mailable should always be queued, inherit `ShouldQueue`. Then even `send` queues it:

```python
from venom import Mailable, ShouldQueue


class OrderShipped(Mailable, ShouldQueue):
    ...
```

`sendNow` sends such a mailable right away anyway:

```python
Mail.to(user).sendNow(OrderShipped(order))
```

```python async
await Mail.to(user).sendNowAsync(OrderShipped(order))
```

<a name="sending-without-a-mailable"></a>
### Sending Without a Mailable

For a quick message that doesn't deserve a class, `Mail.send` also takes a view, its data and a function that builds the message:

```python
Mail.send('mail.welcome', {'user': user}, lambda message: message.to(user.email).subject('Welcome!'))
```

```python async
await Mail.sendAsync('mail.welcome', {'user': user}, lambda message: message.to(user.email).subject('Welcome!'))
```

The view may be a list of an HTML and a text view, `['mail.welcome', 'mail.welcome-text']`, or a dict with `html`, `text`, `raw` or `markdown` keys.

`Mail.raw` sends plain text and `Mail.html` sends an HTML string, each with a function that addresses the message:

```python
Mail.raw('The nightly export finished.', lambda message: message.to('ops@example.com').subject('Export done'))

Mail.html('<p>Hello!</p>', lambda message: message.to('ada@example.com').subject('Hi'))
```

```python async
await Mail.rawAsync('The nightly export finished.', lambda message: message.to('ops@example.com').subject('Export done'))

await Mail.htmlAsync('<p>Hello!</p>', lambda message: message.to('ada@example.com').subject('Hi'))
```

`Mail.plain(view, data, callback)` renders a view as the text body only.

<a name="rendering-mailables"></a>
## Rendering Mailables

Sometimes you want the HTML of a mailable without sending it. Call `render`:

```python
html = OrderShipped(order).render()
```

`renderText` returns the plain text version.

<a name="previewing-mailables-in-the-browser"></a>
### Previewing Mailables in the Browser

While you design a template, it helps to see it in the browser. Return the rendered HTML from a route:

```python
from venom import Route
from app.Mail import InvoicePaid
from app.Models import Invoice

Route.get('/mailable', lambda: InvoicePaid(Invoice.first()).render())
```

<a name="using-a-global-to-address"></a>
## Using a Global "To" Address

During development you may want every message to go to one inbox, whoever it was meant for. Set a `to` address in `config/mail.py`, or call `Mail.alwaysTo` in a service provider's `boot` method when the environment is local:

```python
from venom import Mail, ServiceProvider, config, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        if config('app.env') == 'local':
            Mail.alwaysTo('taylor@example.com')
```

The real recipients are kept in an `X-To` header so you can still see who the message was for. `Mail.alwaysFrom` and `Mail.alwaysReplyTo` set the sender and reply address of every message the same way.

<a name="events"></a>
## Events

`Mail.sending` registers a function that runs before each message is sent. It receives the `Message` and the mailable (or `None`), and returning `False` cancels the send. `Mail.sent` runs after a message went out and receives the `SentMessage` and the mailable:

```python
from venom import Log, Mail

Mail.sending(lambda message, mailable: False if any(address.email.endswith('@blocked.test') for address in message.getTo()) else None)

Mail.sent(lambda sent, mailable: Log.info(f'Mail sent: {sent.getMessageId()}'))
```

> [!NOTE]
> Laravel fires `MessageSending` and `MessageSent` event classes. In Venom you register the listeners directly with `Mail.sending` and `Mail.sent`. They attach to the default mailer.

<a name="testing-mailables"></a>
## Testing Mailables

Mailables have methods for checking their contents. Use them to test that a mailable renders what you expect, without sending it:

```python
from app.Mail import InvoicePaid


def test_mailable_content():
    user = User.factory().create()

    mailable = InvoicePaid(user)

    mailable.assertFrom('jeffrey@example.com')
    mailable.assertHasTo('taylor@example.com')
    mailable.assertHasCc('abigail@example.com')
    mailable.assertHasBcc('victoria@example.com')
    mailable.assertHasReplyTo('tyler@example.com')
    mailable.assertHasSubject('Invoice Paid')
    mailable.assertHasTag('example-tag')
    mailable.assertHasMetadata('key', 'value')

    mailable.assertSeeInHtml(user.email)
    mailable.assertSeeInHtml('Invoice Paid')
    mailable.assertSeeInOrderInHtml(['Invoice Paid', 'Thanks'])

    mailable.assertSeeInText(user.email)
    mailable.assertSeeInOrderInText(['Invoice Paid', 'Thanks'])

    mailable.assertHasAttachment('/path/to/file')
    mailable.assertHasAttachedData(pdfData, 'name.pdf', {'mime': 'application/pdf'})
```

The `assertDontSeeInHtml` and `assertDontSeeInText` assertions check the opposite. Each assertion returns the mailable, so they chain. For your own checks, the same questions are available as `hasTo`, `hasCc`, `hasBcc`, `hasReplyTo`, `hasFrom`, `hasSubject`, `hasTag`, `hasMetadata`, `hasAttachment`, `hasAttachedData` and `hasAttachmentFromStorage`, which return `True` or `False`.

<a name="testing-mail-sending"></a>
## Testing Mail Sending

Test the content of a mailable apart from the code that sends it. For the code that sends it, `Mail.fake()` stops mail from going out and records it instead, so you can assert on what would have been sent:

```python
from venom import Mail
from app.Mail import OrderShipped


def test_orders_can_be_shipped():
    Mail.fake()

    # Perform order shipping...

    # Assert that no mailables were sent...
    Mail.assertNothingSent()

    # Assert that a mailable was sent...
    Mail.assertSent(OrderShipped)

    # Assert a mailable was sent twice...
    Mail.assertSent(OrderShipped, 2)

    # Assert a mailable was sent to an email address...
    Mail.assertSentTo('example@example.com', OrderShipped)

    # Assert a mailable was not sent...
    Mail.assertNotSent(AnotherMailable)

    # Assert 3 total mailables were sent...
    Mail.assertSentCount(3)

    Mail.restore()
```

Queued mail has its own assertions, since queueing is not sending:

```python
Mail.assertQueued(OrderShipped)
Mail.assertNotQueued(OrderShipped)
Mail.assertNothingQueued()
Mail.assertQueuedCount(3)
```

And these look at sent and queued mail together:

```python
Mail.assertOutgoingCount(3)
Mail.assertNotOutgoing(AnotherMailable)
Mail.assertNothingOutgoing()
```

Pass a function to `assertSent`, `assertNotSent`, `assertQueued` or `assertNotQueued` to check the mailable itself. The assertion passes if at least one recorded mailable makes the function return `True`:

```python
Mail.assertSent(OrderShipped, lambda mail: mail.order.id == order.id)
```

The mailable in the function has the methods from [testing mailables](#testing-mailables), so you can check its recipients:

```python
Mail.assertSent(OrderShipped, lambda mail: (
    mail.hasTo(user.email)
    and mail.hasCc('...')
    and mail.hasSubject('Order Shipped')
))
```

`Mail.fake()` returns the fake, whose `sentMailables` and `queuedMailables` lists hold what was recorded, for checks of your own:

```python
fake = Mail.fake()

# ...

assert len(fake.sentMailables) == 1
```

<a name="mail-and-local-development"></a>
## Mail and Local Development

While you build an application that sends email, you rarely want it to reach real addresses. Venom offers several ways to keep it local.

<a name="log-driver"></a>
### Log Driver

The `log` mailer, the default in a new project, writes each message to your log files instead of sending it. Set `channel` on the mailer to send it to a particular log channel, or `path` to write it to a file of its own.

<a name="array-driver"></a>
### Array Driver

The `array` mailer keeps sent messages in memory. Read them through the mailer's transport:

```python
messages = Mail.mailer('array').transport().messages()
```

`transport().flush()` empties the list.

<a name="mailpit-mailtrap"></a>
### Mailpit and Mailtrap

Tools such as Mailpit or Mailtrap run an SMTP server that catches every message and shows it in a web inbox. Point the `smtp` mailer at it in `.env`:

```ini
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_ENCRYPTION=null
```

<a name="custom-transports"></a>
## Custom Transports

To send through a service Venom has no driver for, write a transport. A transport extends `Transport` from `venom.mail.transports` and implements `send`, which receives the `Message` and returns a `SentMessage`:

```python
from venom.mail.message import SentMessage
from venom.mail.transports import Transport


class MailchimpTransport(Transport):
    name = 'mailchimp'

    def __init__(this, client):
        this.client = client

    def send(this, message):
        response = this.client.messages.send({
            'message': {
                'from_email': message.getFrom().email,
                'to': [{'email': address.email, 'type': 'to'} for address in message.getTo()],
                'subject': message.getSubject(),
                'html': message.getHtmlBody(),
                'text': message.getTextBody(),
            },
        })
        return SentMessage(message, response[0]['_id'])
```

`message.toString()` returns the complete MIME message, for services that accept raw email.

Register the transport with `Mail.extend` in a service provider's `boot` method. The function receives the mailer's configuration:

```python
from venom import Mail, ServiceProvider, public


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Mail.extend('mailchimp', lambda config: MailchimpTransport(MailchimpClient(config['key'])))
```

Then add a mailer that uses it to `config/mail.py`:

```python
'mailchimp': {
    'transport': 'mailchimp',
    'key': env('MAILCHIMP_API_KEY'),
},
```

<a name="async"></a>
## Async

In `async def` code, send with `sendAsync`. The message is built the same way, the same `sending` and `sent` listeners run, and the event loop keeps serving other requests while the message goes out:

```python
from venom import Mail

await Mail.to(request.user()).sendAsync(OrderShipped(order))
await Mail.mailer('postmark').to(user).sendAsync(Invoice(order))
await OrderShipped(order).to(user).sendAsync()
```

`Mail.sendAsync`, `Mail.rawAsync`, `Mail.htmlAsync` and `Mail.plainAsync` are there too. A mailable that implements `ShouldQueue` is queued, as with `send`. To queue a message from async code, use `queueAsync` and `laterAsync`, on `Mail`, on `Mail.to(...)` or on the mailable itself: the job is pushed without blocking the event loop, and the worker sends it.

The `smtp` transport talks to the server through `aiosmtplib` when it is installed. Every other transport (`ses`, `postmark`, `resend`, `mailgun`, `sendmail`, `log`, failover, round robin and transports of your own) runs its `send` on a worker thread. A custom transport may add `sendAsync(message)` to send natively. `Mail.fake()` records async sends, so the same assertions work.

> [!NOTE]
> `venom install:async` installs `aiosmtplib`. Without it, SMTP still works from async code, on a worker thread. See [Async](/docs/{{version}}/async).
