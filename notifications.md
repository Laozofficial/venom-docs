# Notifications

- [Introduction](#introduction)
- [Generating Notifications](#generating-notifications)
- [Sending Notifications](#sending-notifications)
    - [Using the Notifiable Mixin](#using-the-notifiable-mixin)
    - [Using the Notification Facade](#using-the-notification-facade)
    - [Specifying Delivery Channels](#specifying-delivery-channels)
    - [Queueing Notifications](#queueing-notifications)
    - [Delaying Notifications](#delaying-notifications)
    - [Customizing the Queue Connection and Queue](#customizing-the-notification-queue-connection)
    - [On-Demand Notifications](#on-demand-notifications)
- [Mail Notifications](#mail-notifications)
    - [Formatting Mail Messages](#formatting-mail-messages)
    - [Error Messages](#error-messages)
    - [Other Formatting Options](#other-mail-notification-formatting-options)
    - [Customizing the Sender](#customizing-the-sender)
    - [Customizing the Recipient](#customizing-the-recipient)
    - [Customizing the Subject](#customizing-the-subject)
    - [Customizing the Mailer](#customizing-the-mailer)
    - [Customizing the Templates](#customizing-the-templates)
    - [Attachments](#attachments)
    - [Adding Tags and Metadata](#adding-tags-metadata)
    - [Customizing the Message](#customizing-the-message)
    - [Using Mailables](#using-mailables)
    - [Previewing Mail Notifications](#previewing-mail-notifications)
- [Markdown Mail Notifications](#markdown-mail-notifications)
- [Database Notifications](#database-notifications)
    - [Prerequisites](#database-prerequisites)
    - [Formatting Database Notifications](#formatting-database-notifications)
    - [Accessing the Notifications](#accessing-the-notifications)
    - [Marking Notifications as Read](#marking-notifications-as-read)
- [Broadcast Notifications](#broadcast-notifications)
- [SMS Notifications](#sms-notifications)
    - [Prerequisites](#sms-prerequisites)
    - [Formatting SMS Notifications](#formatting-sms-notifications)
    - [Customizing the "From" Number](#customizing-the-from-number)
    - [Adding a Client Reference](#adding-a-client-reference)
    - [Routing SMS Notifications](#routing-sms-notifications)
- [Slack Notifications](#slack-notifications)
    - [Prerequisites](#slack-prerequisites)
    - [Formatting Slack Notifications](#formatting-slack-notifications)
    - [Slack Attachments](#slack-attachments)
    - [Routing Slack Notifications](#routing-slack-notifications)
- [Notification Events](#notification-events)
- [Custom Channels](#custom-channels)
- [Testing](#testing)
    - [On-Demand Notifications](#on-demand-notifications-testing)
    - [Asserting the Channel](#asserting-the-channel)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Besides [sending email](/docs/{{version}}/mail), Venom can notify your users across several delivery channels: email, a row in the database that your interface shows as an in-app notification, SMS through Vonage, Slack, and any channel you add yourself.

Notifications are short, informational messages that tell users about something that happened in your application. For example, a billing application might send an "Invoice Paid" notification by email and keep it in the database for the user's notification bell.

<a name="generating-notifications"></a>
## Generating Notifications

Each notification is a class, stored in the `app/Notifications` folder. Don't worry if you don't see it yet: `make:notification` creates it:

```shell
venom make:notification InvoicePaid
```

The new class has a `via` method and a message building method for each channel it uses, `toMail` and `toArray` to begin with:

```python
from venom import MailMessage, Notification, public


class InvoicePaid(Notification):
    def __init__(this):
        pass

    @public
    def via(this, notifiable):
        """The channels: 'mail', 'database', or a channel class of your own."""
        return ['mail']

    @public
    def toMail(this, notifiable):
        return (MailMessage()
            .line('The introduction to the notification.')
            .action('Notification Action', '/')
            .line('Thank you for using our application!'))

    @public
    def toArray(this, notifiable):
        """What the database channel stores in the data column."""
        return {}
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

Pass `--markdown` (or `-m`) to write a [Markdown mail](#markdown-mail-notifications) notification and create its template. `--force` overwrites an existing class.

<a name="sending-notifications"></a>
## Sending Notifications

<a name="using-the-notifiable-mixin"></a>
### Using the Notifiable Mixin

Notifications are sent in one of two ways: with the `notify` method of the `Notifiable` mixin, or with the `Notification` facade. Add `Notifiable` to a model to give it `notify`:

```python
from venom import Notifiable
from venomorm import Model


class User(Model, Notifiable):
    ...
```

```python
from app.Notifications import InvoicePaid

user.notify(InvoicePaid(invoice))
```

```python async
from app.Notifications import InvoicePaid

await user.notifyAsync(InvoicePaid(invoice))
```

`Notifiable` works on any object, not only models. The mail channel only needs an `email` attribute, and the database channel a key.

<a name="using-the-notification-facade"></a>
### Using the Notification Facade

To notify several notifiables at once, such as a list of users, use `Notification.send`:

```python
from venom import Notification

Notification.send(users, InvoicePaid(invoice))
```

```python async
from venom import Notification

await Notification.sendAsync(users, InvoicePaid(invoice))
```

`Notification.sendNow` sends at once even when the notification is [queued](#queueing-notifications). Its third argument limits the channels:

```python
Notification.sendNow(developers, DeploymentCompleted(deployment))

Notification.sendNow(developers, DeploymentCompleted(deployment), ['mail'])
```

```python async
await Notification.sendNowAsync(developers, DeploymentCompleted(deployment))

await Notification.sendNowAsync(developers, DeploymentCompleted(deployment), ['mail'])
```

> [!NOTE]
> In Venom the `Notification` base class is also the facade. `Notification.send(...)` sends, while a subclass such as `InvoicePaid` is the notification itself.

<a name="specifying-delivery-channels"></a>
### Specifying Delivery Channels

Every notification has a `via` method that returns the channels it goes out on. The built-in channels are `mail`, `database` and `broadcast`. The method receives the notifiable, so the answer can depend on who is notified:

```python
@public
def via(this, notifiable):
    return ['database'] if notifiable.prefers_sms else ['mail', 'database']
```

A channel may also be a [channel class of your own](#custom-channels).

A `shouldSend` method decides at the last moment, per channel. Return `False` to skip that channel:

```python
def shouldSend(this, notifiable, channel):
    return this.invoice.isPaid()
```

<a name="queueing-notifications"></a>
### Queueing Notifications

> [!WARNING]
> Configure your queue and start a worker before queueing notifications. See the [queue documentation](/docs/{{version}}/queues).

Sending notifications can take time, especially when a channel calls an outside service. Inherit `ShouldQueue` to send the notification from the queue:

```python
from venom import MailMessage, Notification, ShouldQueue


class InvoicePaid(Notification, ShouldQueue):
    ...
```

Then send it as usual. Each notifiable and channel becomes its own queued job:

```python
user.notify(InvoicePaid(invoice))
```

`notifyNow` sends a queued notification right away:

```python
user.notifyNow(InvoicePaid(invoice))
```

```python async
await user.notifyNowAsync(InvoicePaid(invoice))
```

<a name="delaying-notifications"></a>
### Delaying Notifications

To send the notification later, set its `delay` attribute. It takes seconds, a `timedelta` or a `datetime`:

```python
class InvoicePaid(Notification, ShouldQueue):
    delay = 600
```

To decide per notifiable or per channel, define a `withDelay` method. It receives the notifiable and the channel name, and may return a delay or a dict of delays keyed by channel:

```python
from venom import now

def withDelay(this, notifiable, channel):
    return {
        'mail': now().addMinutes(5),
        'database': 0,
    }
```

> [!NOTE]
> Laravel's `$notification->delay(...)` is a method. In Venom `delay` is an attribute, so set it on the class or on the instance (`notification.delay = 600`) before you send.

<a name="customizing-the-notification-queue-connection"></a>
### Customizing the Queue Connection and Queue

`onConnection` and `onQueue` choose where the jobs go. Set them in the constructor, or chain them when you send:

```python
class InvoicePaid(Notification, ShouldQueue):
    def __init__(this, invoice):
        this.invoice = invoice
        this.onConnection('redis')
        this.onQueue('notifications')
```

For a different queue or connection per channel, define `viaQueues` or `viaConnections`, each returning a dict keyed by channel:

```python
def viaQueues(this):
    return {'mail': 'mail-queue', 'database': 'database-queue'}

def viaConnections(this):
    return {'mail': 'redis', 'database': 'sync'}
```

The class attributes `tries`, `backoff` and `timeout` shape the jobs' retries, as on a [job](/docs/{{version}}/queues#max-job-attempts-and-timeout), and a `failed(exception)` method runs when a queued notification has failed for good.

<a name="on-demand-notifications"></a>
### On-Demand Notifications

Sometimes you need to notify someone who is not a user of your application. `Notification.route` builds an anonymous notifiable with the address you give:

```python
from venom import Notification

Notification.route('mail', 'taylor@example.com').notify(InvoicePaid(invoice))
```

```python async
from venom import Notification

await Notification.route('mail', 'taylor@example.com').notifyAsync(InvoicePaid(invoice))
```

Pass a dict to give the address a name, and chain `route` for more channels:

```python
Notification.route('mail', {'barrett@example.com': 'Barrett Blair'}).route('vonage', '5555555555').notify(InvoicePaid(invoice))
```

`Notification.routes` takes every route at once:

```python
Notification.routes({
    'mail': {'barrett@example.com': 'Barrett Blair'},
    'vonage': '5555555555',
    'slack': 'https://hooks.slack.com/services/...',
}).notify(InvoicePaid(invoice))
```

The database channel needs a real notifiable to store the row against, so `route('database', ...)` raises an error.

<a name="mail-notifications"></a>
## Mail Notifications

<a name="formatting-mail-messages"></a>
### Formatting Mail Messages

A notification that goes out by email defines a `toMail` method. It receives the notifiable and returns a `MailMessage`. Mail messages are built from lines of text and a call to action, and Venom turns them into a clean, responsive email:

```python
from venom import MailMessage, url

def toMail(this, notifiable):
    link = url(f'/invoice/{this.invoice.id}')

    return (MailMessage()
        .greeting('Hello!')
        .line('One of your invoices has been paid!')
        .lineIf(this.amount > 0, f'Amount paid: {this.amount}')
        .action('View Invoice', link)
        .line('Thank you for using our application!'))
```

Lines before the `action` go above the button and lines after it go below. `lines` and `linesIf` add several lines at once, `salutation` replaces the closing "Regards" line, and `with_` adds a line too.

<a name="error-messages"></a>
### Error Messages

Some notifications tell users about an error, such as a failed payment. Call `error` to mark the message: the button turns red, and the default greeting becomes "Whoops!". `success` gives a green button:

```python
return (MailMessage()
    .error()
    .subject('Invoice Payment Failed')
    .line('...'))
```

<a name="other-mail-notification-formatting-options"></a>
### Other Formatting Options

Instead of lines, a mail message may render a view of your own. Pass the view name and its data:

```python
def toMail(this, notifiable):
    return MailMessage().view('mail.invoice.paid', {'invoice': this.invoice})
```

Pass a list to give an HTML and a plain text view, or use `text` to name the plain text view:

```python
return MailMessage().view(['mail.invoice.paid', 'mail.invoice.paid-text'], {'invoice': this.invoice})

return MailMessage().text('mail.invoice.paid-text', {'invoice': this.invoice})
```

<a name="customizing-the-sender"></a>
### Customizing the Sender

Mail notifications are sent from the address in `config/mail.py`. Use `from_` to send one from another address:

```python
return (MailMessage()
    .from_('barrett@example.com', 'Barrett Blair')
    .line('...'))
```

`replyTo`, `cc` and `bcc` work the same way.

<a name="customizing-the-recipient"></a>
### Customizing the Recipient

The mail channel sends to the notifiable's `email` attribute, with its `name` when it has one. To send somewhere else, define `routeNotificationForMail` on the notifiable. It receives the notification and returns an address, an address with a name as a dict, or a list of addresses:

```python
class User(Model, Notifiable):
    def routeNotificationForMail(this, notification):
        # Return the email address only...
        return this.email_address

        # Return the email address and name...
        return {this.email_address: this.name}
```

Every channel looks for a method named the same way, `routeNotificationFor` followed by the channel's name with a capital first letter, so `routeNotificationForSlack` answers for a `slack` channel.

<a name="customizing-the-subject"></a>
### Customizing the Subject

By default the subject is the notification's class name in title case: `InvoicePaid` is sent as "Invoice Paid". Call `subject` to set your own:

```python
return (MailMessage()
    .subject('Notification Subject')
    .line('...'))
```

<a name="customizing-the-mailer"></a>
### Customizing the Mailer

Mail notifications go through the default mailer. `mailer` picks another one from `config/mail.py`:

```python
return (MailMessage()
    .mailer('postmark')
    .line('...'))
```

<a name="customizing-the-templates"></a>
### Customizing the Templates

Mail notifications are rendered with the Markdown mail components. To change them, publish them with `mail:publish` and edit the copies in `resources/views/vendor/mail`; see [customizing the components](/docs/{{version}}/mail#customizing-the-components). `theme` picks a theme for one message:

```python
return MailMessage().theme('brand').line('...')
```

<a name="attachments"></a>
### Attachments

Attach files with `attach`. The second argument may set the name and type the recipient sees:

```python
return (MailMessage()
    .greeting('Hello!')
    .attach('/path/to/file'))

return (MailMessage()
    .attach('/path/to/file', {
        'as': 'name.pdf',
        'mime': 'application/pdf',
    }))
```

`attachMany` attaches a list of files, and `attachData` attaches bytes you have in memory:

```python
return (MailMessage()
    .attachData(this.pdf, 'name.pdf', {'mime': 'application/pdf'}))
```

<a name="adding-tags-metadata"></a>
### Adding Tags and Metadata

Providers such as Mailgun and Postmark group and track messages by tags and metadata. Add them with `tag` and `metadata`:

```python
return (MailMessage()
    .greeting('Comment Upvoted!')
    .action('View Comment', link)
    .tag('upvote')
    .metadata('comment_id', this.comment.id))
```

<a name="customizing-the-message"></a>
### Customizing the Message

`withMessage` registers a function that receives the outgoing `Message` before it is sent, for anything the mail message has no method for. `withSymfonyMessage` is the same method under its Laravel name:

```python
return (MailMessage()
    .withMessage(lambda message: message.header('Custom-Header', 'Header Value')))
```

`priority` sets the message priority, 1 being the highest.

<a name="using-mailables"></a>
### Using Mailables

`toMail` may return a whole [mailable](/docs/{{version}}/mail) instead. Address it yourself, since the mailable has no other way to know the recipient:

```python
from app.Mail import InvoicePaid as InvoicePaidMailable

def toMail(this, notifiable):
    return InvoicePaidMailable(this.invoice).to(notifiable.email)
```

<a name="previewing-mail-notifications"></a>
### Previewing Mail Notifications

A mail message can render itself, which makes it easy to look at in the browser while you design it:

```python
from venom import Route
from app.Models import Invoice, User
from app.Notifications import InvoicePaid

Route.get('/notification', lambda: InvoicePaid(Invoice.first()).toMail(User.first()).render())
```

<a name="markdown-mail-notifications"></a>
## Markdown Mail Notifications

Markdown mail notifications let you write a longer, custom message while still using the prebuilt mail components. Generate one with `--markdown`:

```shell
venom make:notification InvoicePaid --markdown=mail.invoice.paid
```

In `toMail`, call `markdown` with the template and its data instead of building lines:

```python
def toMail(this, notifiable):
    link = url(f'/invoice/{this.invoice.id}')

    return (MailMessage()
        .subject('Invoice Paid')
        .markdown('mail.invoice.paid', {'url': link}))
```

The template uses the same components as [Markdown mailables](/docs/{{version}}/mail#writing-markdown-messages):

```fang
<x-mail::message>
# Invoice Paid

Your invoice has been paid!

<x-mail::button :url="$url">
View Invoice
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

<a name="database-notifications"></a>
## Database Notifications

<a name="database-prerequisites"></a>
### Prerequisites

The `database` channel stores each notification as a row in a `notifications` table, which your interface reads to show notifications in the app. Create the table's migration with `notifications:table`, then migrate:

```shell
venom notifications:table

venom migrate
```

> [!NOTE]
> `notifications:table` writes a VenomORM migration, so it needs VenomORM installed. Reading notifications back through `notifications()` also needs a model for the table: VenomORM registers one for you. With another ORM, register yours with `useDatabaseNotificationModel` from `venom.notifications`.

<a name="formatting-database-notifications"></a>
### Formatting Database Notifications

Define a `toArray` (or `toDatabase`) method that returns a dict. It is stored as JSON in the row's `data` column:

```python
def toArray(this, notifiable):
    return {
        'invoice_id': this.invoice.id,
        'amount': this.invoice.amount,
    }
```

Without either method, the notification's public attributes are stored. The row's `type` column holds the notification's class path; define `databaseType` to store something shorter:

```python
def databaseType(this, notifiable):
    return 'invoice-paid'
```

<a name="accessing-the-notifications"></a>
### Accessing the Notifications

The `Notifiable` mixin gives a model three queries over its notifications, newest first:

```python
user = User.find(1)

for notification in user.notifications().get():
    print(notification.type)

for notification in user.unreadNotifications().get():
    print(notification.data['amount'])

read = user.readNotifications().get()
```

Each one is an ordinary query, so you can paginate it, count it or narrow it down:

```python
user.unreadNotifications().count()

user.notifications().where('type', 'invoice-paid').paginate(20)
```

> [!NOTE]
> In Laravel, `$user->notifications` is a relationship property. In Venom `notifications()` is a method that returns a query; call `get()` on it for the rows.

<a name="marking-notifications-as-read"></a>
### Marking Notifications as Read

Each notification row has `markAsRead` and `markAsUnread` methods, and `read()` and `unread()` to ask about its state:

```python
for notification in user.unreadNotifications().get():
    notification.markAsRead()
```

```python async
for notification in await user.unreadNotifications().getAsync():
    await notification.markAsReadAsync()
```

To mark them all at once without loading them, update the query:

```python
from venom import now

user.unreadNotifications().update({'read_at': now()})
```

Delete them the same way:

```python
user.notifications().delete()
```

<a name="broadcast-notifications"></a>
## Broadcast Notifications

The `broadcast` channel sends the notification to the browser over [broadcasting](/docs/{{version}}/broadcasting). It goes out on the notifiable's private channel, `private-app.Models.User.{id}` for a user, as the event Laravel Echo's `notification` method listens for. The payload is `toBroadcast`, or `toArray` when there is no `toBroadcast`, plus the notification's `id` and `type`:

```python
from venom.notifications import BroadcastMessage

def toBroadcast(this, notifiable):
    return BroadcastMessage({'invoice_id': this.invoice.id, 'amount': this.invoice.amount})
```

```js
Echo.private(`app.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type, notification.invoice_id);
    });
```

`BroadcastMessage(...).onConnection('pusher')` picks the broadcasting connection. To broadcast from a queue worker, make the notification itself queued with `ShouldQueue`. A notifiable can name its own channel:

```python
def receivesBroadcastNotificationsOn(this, notification):
    return f'users.{this.id}'
```

<a name="sms-notifications"></a>
## SMS Notifications

<a name="sms-prerequisites"></a>
### Prerequisites

Venom sends SMS notifications through [Vonage](https://www.vonage.com/) (formerly Nexmo), calling its REST API with Venom's [HTTP client](/docs/{{version}}/http-client), so there is no package to install. Add your Vonage key, secret and the number your messages come from to `config/services.py`:

```python
from venom import env

config = {
    'vonage': {
        'key': env('VONAGE_KEY'),
        'secret': env('VONAGE_SECRET'),
        'sms_from': '15556666666',
    },
}
```

<a name="formatting-sms-notifications"></a>
### Formatting SMS Notifications

If a notification supports being sent as an SMS, return `vonage` from `via` and define a `toVonage` method. It receives the notifiable and returns a `VonageMessage`:

```python
from venom import VonageMessage


def toVonage(this, notifiable):
    return VonageMessage().content('Your SMS message content')
```

A plain string works too, for the message content alone.

<a name="unicode-content"></a>
#### Unicode Content

If your SMS message contains characters outside the GSM alphabet, such as emoji or tone marks, call `unicode` when building the message:

```python
def toVonage(this, notifiable):
    return VonageMessage().content('Your unicode message').unicode()
```

<a name="customizing-the-from-number"></a>
### Customizing the "From" Number

To send a notification from a number other than `sms_from`, call `from_` on the message:

```python
def toVonage(this, notifiable):
    return VonageMessage().content('Your SMS message content').from_('15554443333')
```

> [!NOTE]
> The method is `from_` because `from` is a Python keyword.

<a name="adding-a-client-reference"></a>
### Adding a Client Reference

To keep track of costs per user, team or client, add a client reference. Vonage includes it in its reports:

```python
def toVonage(this, notifiable):
    return VonageMessage().clientReference(str(notifiable.id)).content('Your SMS message content')
```

<a name="routing-sms-notifications"></a>
### Routing SMS Notifications

Define `routeNotificationForVonage` on the notifiable to say which phone number the message goes to:

```python
from venom import Notifiable
from venomorm import Model


class User(Model, Notifiable):
    def routeNotificationForVonage(this, notification):
        return this.phone_number
```

When it returns nothing, the SMS is skipped. When Vonage refuses the message, the channel raises a `RuntimeError` with Vonage's error text.

<a name="slack-notifications"></a>
## Slack Notifications

<a name="slack-prerequisites"></a>
### Prerequisites

Venom posts Slack notifications to a Slack [incoming webhook](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks), through Venom's [HTTP client](/docs/{{version}}/http-client). Create a webhook for your workspace in Slack; there is no package to install and nothing to configure. Each notifiable [routes](#routing-slack-notifications) to its webhook URL.

<a name="formatting-slack-notifications"></a>
### Formatting Slack Notifications

If a notification supports being sent as a Slack message, return `slack` from `via` and define a `toSlack` method. It receives the notifiable and returns a `SlackMessage`. Build the message with text and Slack's Block Kit blocks:

```python
from venom import SlackMessage


def toSlack(this, notifiable):
    return (SlackMessage()
            .text('One of your invoices has been paid!')
            .headerBlock('Invoice Paid')
            .contextBlock('Customer #1234')
            .sectionBlock('An invoice has been paid.')
            .dividerBlock())
```

`text` is the message, and what Slack shows in notifications. `headerBlock`, `sectionBlock`, `contextBlock` and `dividerBlock` add the common blocks. A section's text is Slack markdown; pass `markdown=False` for plain text. Any other block goes in as a dict with `block`:

```python
SlackMessage().block({
    'type': 'image',
    'image_url': 'https://example.com/chart.png',
    'alt_text': 'Monthly revenue',
})
```

These methods change how the message is posted:

| Method | Effect |
|---|---|
| `username('Billing')` | the name the message is posted as |
| `emoji(':moneybag:')` | the icon: an emoji, or an image URL |
| `from_('Billing', ':moneybag:')` | both at once |
| `to('#billing')` | a channel to post to, instead of the webhook's own |
| `unfurlLinks()` | let Slack expand the links in the message |
| `success()`, `warning()`, `error()` | color the message's [attachments](#slack-attachments) green, yellow or red |

A plain string from `toSlack` posts that text alone.

<a name="slack-attachments"></a>
### Slack Attachments

Slack's attachments are colored blocks with a title, text and fields. Add one with `attachment`, which hands you the attachment to build:

```python
def toSlack(this, notifiable):
    return (SlackMessage()
            .error()
            .text('Whoops! Something went wrong.')
            .attachment(lambda attachment: attachment
                        .title('Exception: File Not Found', 'https://example.com/exceptions/1')
                        .content('File [background.jpg] was not found.')
                        .fields({'Title': 'Server Expenses', 'Amount': '$1,234', 'Via': 'American Express'})
                        .footer('Venom')))
```

On an attachment, `title(text, url)` sets the title and its link, `content` the text, `fields` several short fields from a dict, `field(title, value, short=True)` one field, `color` its own color, `footer` a footer and `imageUrl` an image. A dict passed to `attachment` is used as the attachment as it is.

<a name="routing-slack-notifications"></a>
### Routing Slack Notifications

Define `routeNotificationForSlack` on the notifiable to return the incoming webhook URL its messages are posted to:

```python
from venom import Notifiable
from venomorm import Model


class Team(Model, Notifiable):
    def routeNotificationForSlack(this, notification):
        return 'https://hooks.slack.com/services/...'
```

When it returns nothing, the message is skipped. A webhook that answers with an error raises an exception.

To notify a Slack webhook that is not tied to a model, use an [on-demand notification](#on-demand-notifications):

```python
Notification.route('slack', 'https://hooks.slack.com/services/...').notify(InvoicePaid(invoice))
```

<a name="notification-events"></a>
## Notification Events

Before a notification goes out on a channel, Venom dispatches the `notification.sending` event with the notifiable, the notification and the channel name. A listener that returns `False` stops it on that channel. After it went out, `notification.sent` is dispatched with the channel's response added:

```python
from venom import Event, Log

Event.listen('notification.sending', lambda notifiable, notification, channel: False if notifiable.muted else None)

Event.listen('notification.sent', lambda notifiable, notification, channel, response: Log.info(f'{type(notification).__name__} sent by {channel}'))
```

See [events the framework dispatches](/docs/{{version}}/events#events-the-framework-dispatches).

<a name="custom-channels"></a>
## Custom Channels

Venom ships a few channels, and you will want others. A channel is any class with a `send` method that receives the notifiable and the notification:

```python
class VoiceChannel:
    def send(this, notifiable, notification):
        message = notification.toVoice(notifiable)

        # Send the notification to the notifiable...
        VoiceClient().call(notifiable.routeNotificationFor('voice', notification), message)
```

Return the class from a notification's `via` method, and add the message method your channel calls:

```python
from venom import Notification
from app.Notifications.Channels import VoiceChannel


class InvoicePaid(Notification):
    def via(this, notifiable):
        return [VoiceChannel]

    def toVoice(this, notifiable):
        return f'Your invoice of {this.invoice.amount} was paid.'
```

To use a short name in `via` instead of the class, register the channel with `Notification.extend`. The creator takes no arguments and returns the channel:

```python
Notification.extend('voice', lambda: VoiceChannel())
```

```python
def via(this, notifiable):
    return ['voice', 'database']
```

<a name="testing"></a>
## Testing

`Notification.fake()` stops notifications from being sent and records them instead, so you can assert on who would have been notified:

```python
from venom import Notification
from app.Notifications import AnotherNotification, OrderShipped


def test_orders_can_be_shipped():
    Notification.fake()

    # Perform order shipping...

    # Assert that no notifications were sent...
    Notification.assertNothingSent()

    # Assert a notification was sent to the given users...
    Notification.assertSentTo([user], OrderShipped)

    # Assert a notification was not sent...
    Notification.assertNotSentTo([user], AnotherNotification)

    # Assert that a given number of notifications were sent...
    Notification.assertCount(3)

    Notification.restore()
```

Pass a function to `assertSentTo` or `assertNotSentTo` to check the notification. It receives the notification, its channels and the notifiable, and the assertion passes when at least one recorded notification makes it return `True`:

```python
Notification.assertSentTo(user, OrderShipped, lambda notification, channels, notifiable: notification.order.id == order.id)
```

A number instead of a function checks how many times it was sent:

```python
Notification.assertSentTo(user, OrderShipped, 2)
Notification.assertSentToTimes(user, OrderShipped, 2)
Notification.assertSentTimes(OrderShipped, 2)
Notification.assertNothingSentTo(user)
```

<a name="on-demand-notifications-testing"></a>
### On-Demand Notifications

Check notifications sent with `Notification.route` using `assertSentOnDemand`:

```python
Notification.assertSentOnDemand(OrderShipped)

Notification.assertSentOnDemandTimes(OrderShipped, 1)
```

To fake only some notifications and send the rest for real, pass them to `fake`:

```python
Notification.fake([OrderShipped])
```

<a name="asserting-the-channel"></a>
### Asserting the Channel

`assertSentVia` checks that a notification went out on a given channel, whoever received it. Pass a function to check the notification as well:

```python
Notification.assertSentVia(InvoicePaid, 'slack')

Notification.assertSentVia(InvoicePaid, 'vonage', lambda notification: notification.invoice.id == invoice.id)

Notification.assertNotSentVia(InvoicePaid, 'mail')
```

The function receives the notification, its channels and the notifiable, as with `assertSentTo`; it may take only the first ones it needs.

<a name="async"></a>
## Async

In `async def` code, send with `notifyAsync` or `Notification.sendAsync`. The notification goes to the same channels, with the same `notification.sending` and `notification.sent` events:

```python
from venom import Notification

await user.notifyAsync(InvoicePaid(invoice))
await Notification.sendAsync(users, InvoicePaid(invoice))
await Notification.route('mail', 'taylor@example.com').notifyAsync(InvoicePaid(invoice))
await user.notifyNowAsync(InvoicePaid(invoice), ['mail'])
```

A notification that implements `ShouldQueue` is queued, as with `notify`. The mail channel sends through the mailer's `sendAsync`. A channel of your own may add `sendAsync(notifiable, notification)`; without it, its `send` runs on a worker thread, as do the database, broadcast, Slack and Vonage channels. `Notification.fake()` records async sends, so the same assertions work.

> [!NOTE]
> See [Async](/docs/{{version}}/async) for running Venom with async controllers.
