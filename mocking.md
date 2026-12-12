# Mocking

- [Introduction](#introduction)
    - [When Fakes Are Reset](#when-fakes-are-reset)
- [Mocking Objects](#mocking-objects)
    - [Partial Mocks](#partial-mocks)
    - [Spies](#spies)
    - [Using unittest.mock Directly](#using-unittest-mock-directly)
- [Bus Fake](#bus-fake)
    - [Faking a Subset of Jobs](#faking-a-subset-of-bus-jobs)
    - [Job Chains](#bus-job-chains)
    - [Job Batches](#bus-job-batches)
- [Event Fake](#event-fake)
    - [Faking a Subset of Events](#faking-a-subset-of-events)
    - [Scoped Event Fakes](#scoped-event-fakes)
- [HTTP Fake](#http-fake)
- [Log Fake](#log-fake)
- [Mail Fake](#mail-fake)
    - [Inspecting Mailables](#inspecting-mailables)
- [Notification Fake](#notification-fake)
    - [On-Demand Notifications](#on-demand-notifications)
- [Queue Fake](#queue-fake)
    - [Job Chains](#queue-job-chains)
- [Storage Fake](#storage-fake)
- [Interacting With Time](#interacting-with-time)

<a name="introduction"></a>
## Introduction

When testing Venom applications, you may wish to "fake" certain aspects of your application so
they are not actually executed during a given test. For example, when testing a controller that
dispatches an event, you may wish to fake the event listeners so they are not actually executed
during the test. This allows you to only test the controller's HTTP response without worrying about
the execution of the event listeners, since the event listeners can be tested in their own test
case.

Venom provides helpful methods for faking events, jobs, mail, notifications, storage and logs out
of the box. Each facade has a `fake` method that swaps the real service for one that records what
happened, and assertion methods that check the record.

```python
from venom import Mail
from venom.testing import RefreshDatabase, TestCase
from app.Mail.OrderShipped import OrderShipped
from app.Models import Order


class OrderShippingTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Mail.fake()

        order = Order.factory().create()

        this.post(f'/orders/{order.id}/ship').assertRedirect()

        Mail.assertSent(OrderShipped)
```

Call `fake` inside the test (or in `setUp`, after `super().setUp()`). The application is booted in
`setUp`, and every request the test makes afterwards goes through the fake.

<a name="when-fakes-are-reset"></a>
### When Fakes Are Reset

Each test boots a brand-new application, and booting turns the `Bus`, `Event`, `Log`, `Mail`,
`Notification`, `Queue` and `Storage` fakes off again. A fake from one test never leaks into the
next.

To turn a fake off part-way through a test, call the facade's `restore` method:

```python
Mail.fake()
# ...
Mail.restore()
```

> [!WARNING]
> The `Http` fake is not reset when the application boots. Call `Http.restore()` in your
> `tearDown` method when a test class fakes HTTP requests.

<a name="mocking-objects"></a>
## Mocking Objects

When you need to replace one of your own classes with a stand-in for a test, use the `mock`
method of your test case. Give it the class (or its dotted path as a string) and, optionally, a
function that sets the mock up. From then on, building the class anywhere in your application
returns the mock instead of a real instance:

```python
from venom.testing import TestCase
from app.Services.PaymentGateway import PaymentGateway


class ChargeTest(TestCase):
    def test_the_charge_route_uses_the_gateway(this):
        this.mock(PaymentGateway, lambda mock: setattr(mock.charge, 'return_value', 'mocked'))

        this.getJson('/charge').assertJson({'charged': 'mocked'})
```

The mock is a standard `unittest.mock.MagicMock`, limited to the attributes the real class has,
and `mock` returns it, so you may also set it up and check its calls with the usual `unittest.mock`
methods:

```python
gateway = this.mock(PaymentGateway)
gateway.charge.return_value = 'mocked'

this.getJson('/charge')

gateway.charge.assert_called_once_with(500)
```

The swap is undone when the test ends.

> [!NOTE]
> Laravel's `mock` swaps a binding in the service container. Python code usually builds its
> objects directly (`PaymentGateway()`), so Venom's `mock` replaces the class, for the length of
> the test, in every loaded module that imported it, with a factory that returns the mock.

<a name="partial-mocks"></a>
### Partial Mocks

When you only need to change a few methods and let the rest run for real, use `partialMock`. It
wraps a real instance of the class: methods you give a return value are mocked, the others call
through to the real implementation:

```python
partial = this.partialMock('app.Services.PaymentGateway.PaymentGateway')
partial.charge.return_value = 'partial'

partial.refund(3)   # runs the real refund method

this.getJson('/charge').assertJson({'charged': 'partial'})

partial.charge.assert_called_once_with(500)
```

<a name="spies"></a>
### Spies

`spy` gives a mock to make assertions about after the code under test has run, instead of setting
expectations up front. It records every call made to it:

```python
from app.Services.PaymentGateway import PaymentGateway

spy = this.spy(PaymentGateway)

this.post('/orders/1/refund')

spy.refund.assert_called_once()
```

<a name="using-unittest-mock-directly"></a>
### Using unittest.mock Directly

Python's standard `unittest.mock` module is always there too. `patch` replaces an attribute for
the length of a `with` block and puts the original back afterwards:

```python
from unittest import mock

from venom.testing import TestCase


class WeatherTest(TestCase):
    def test_the_forecast_page_uses_the_weather_service(this):
        with mock.patch('app.Services.Weather.Weather.forecast', return_value='Sunny') as forecast:
            this.get('/forecast').assertOk().assertSee('Sunny')

        forecast.assert_called_once()
```

Name the attribute where your code looks it up, which is usually the module that imports it.

<a name="bus-fake"></a>
## Bus Fake

When testing code that dispatches jobs, you typically want to assert that a given job was
dispatched but not actually run it. The job's own execution can be tested in a separate test.

You may use the `Bus` facade's `fake` method to prevent jobs from being dispatched. Then, after
executing the code under test, you may inspect which jobs the application attempted to dispatch
using the `assertDispatched` and `assertNotDispatched` methods:

```python
from venom import Bus
from venom.testing import RefreshDatabase, TestCase
from app.Jobs.ShipOrder import ShipOrder


class OrderTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Bus.fake()

        # Perform order shipping...

        # Assert that a job was dispatched...
        Bus.assertDispatched(ShipOrder)

        # Assert a job was not dispatched...
        Bus.assertNotDispatched(AnotherJob)

        # Assert that a job was dispatched synchronously...
        Bus.assertDispatchedSync(AnotherJob)

        # Assert that a job was not dispatched synchronously...
        Bus.assertNotDispatchedSync(AnotherJob)

        # Assert that a job was dispatched after the response was sent...
        Bus.assertDispatchedAfterResponse(AnotherJob)

        # Assert a job was not dispatched after the response was sent...
        Bus.assertNotDispatchedAfterResponse(AnotherJob)

        # Assert no jobs were dispatched...
        Bus.assertNothingDispatched()
```

You may pass a function to the assertion methods to assert that a job was dispatched that passes a
given "truth test". If at least one job was dispatched that passes the test, the assertion
succeeds:

```python
Bus.assertDispatched(ShipOrder, lambda job: job.order.id == order.id)
```

Pass a number instead to check how many times the job was dispatched, or use
`assertDispatchedTimes`:

```python
Bus.assertDispatched(ShipOrder, 2)

Bus.assertDispatchedTimes(ShipOrder, 2)
```

The `dispatched` method returns the matching jobs, so you may inspect them yourself:

```python
jobs = Bus.dispatched(ShipOrder)

this.assertEqual(jobs[0].order.id, order.id)
```

A job is matched by its class, by its class name as a string (`'ShipOrder'`), or by its full
dotted path (`'app.Jobs.ShipOrder.ShipOrder'`).

> [!NOTE]
> With `Bus` faked, dispatched jobs stop at the bus and never reach a queue, so `Queue.assertPushed`
> sees nothing. Fake one or the other in a test, not both.

<a name="faking-a-subset-of-bus-jobs"></a>
### Faking a Subset of Jobs

If you only want to prevent certain jobs from being dispatched, you may pass the jobs that should be
faked to the `fake` method. Every other job is dispatched as normal:

```python
Bus.fake([ShipOrder, RecordShippingInformation])
```

<a name="bus-job-chains"></a>
### Job Chains

The `assertChained` method checks that a chain of jobs was dispatched, in order. The first entry is
the job that was dispatched, and the rest are the jobs chained after it:

```python
from venom import Bus

Bus.fake()

Bus.chain([ShipOrder(order), RecordShipment(order), UpdateInventory(order)]).dispatch()

Bus.assertChained([ShipOrder, RecordShipment, UpdateInventory])
```

The `assertDispatchedWithoutChain` method checks that a job was dispatched with nothing chained
after it:

```python
Bus.assertDispatchedWithoutChain(ShipOrder)
```

<a name="bus-job-batches"></a>
### Job Batches

With the bus faked, a [batch of jobs](/docs/{{version}}/queues#job-batching) is recorded instead of
run. Call `assertBatched` on the facade (or on the fake `Bus.fake()` returns). The function you give
receives each pending batch, with its `jobs`, its `batchName` and its `options` (such as the
`queue` it goes to), and returns whether it is the batch you expect:

```python
from venom import Bus

Bus.fake()

# ...

Bus.assertBatched(lambda batch: batch.batchName == 'Import CSV' and len(batch.jobs) == 10)
```

`assertBatchCount` asserts how many batches were dispatched, and `assertNothingBatched` that none
were:

```python
fake.assertBatchCount(3)

fake.assertNothingBatched()
```

<a name="event-fake"></a>
## Event Fake

When testing code that dispatches events, you may wish to instruct Venom to not actually execute
the event's listeners. Using the `Event` facade's `fake` method, you may prevent listeners from
executing, execute the code under test, and then assert which events were dispatched by your
application using the `assertDispatched`, `assertNotDispatched` and `assertNothingDispatched`
methods:

```python
from venom import Event
from venom.testing import RefreshDatabase, TestCase
from app.Events.OrderFailedToShip import OrderFailedToShip
from app.Events.OrderShipped import OrderShipped


class OrderTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Event.fake()

        # Perform order shipping...

        # Assert that an event was dispatched...
        Event.assertDispatched(OrderShipped)

        # Assert an event was dispatched twice...
        Event.assertDispatched(OrderShipped, 2)

        # Assert an event was dispatched once...
        Event.assertDispatchedTimes(OrderShipped, 1)

        # Assert an event was not dispatched...
        Event.assertNotDispatched(OrderFailedToShip)

        # Assert that no events were dispatched...
        Event.assertNothingDispatched()
```

You may pass a function to the `assertDispatched` or `assertNotDispatched` methods in order to
assert that an event was dispatched that passes a given "truth test":

```python
Event.assertDispatched(OrderShipped, lambda event: event.order.id == order.id)
```

String events work the same way. The truth test receives the event's payload as its arguments:

```python
Event.dispatch('user.login', [user])

Event.assertDispatched('user.login', lambda loggedIn: loggedIn.id == user.id)
```

If you would simply like to assert that an event listener is listening to a given event, you may
use the `assertListening` method:

```python
Event.assertListening(OrderShipped, SendShipmentNotification)
```

The `dispatched` method returns the matching events for you to inspect:

```python
event = Event.dispatched(OrderShipped)[0]

this.assertEqual(event.order.id, order.id)
```

> [!WARNING]
> After calling `Event.fake()`, no event listeners will be executed. So, if your tests use model
> factories that rely on events, such as a listener that fills in a column when a model is
> created, fake only the events you assert on.

<a name="faking-a-subset-of-events"></a>
### Faking a Subset of Events

If you only want to fake event listeners for a specific set of events, you may pass them to the
`fake` method. Every other event is dispatched to its listeners as normal:

```python
def test_orders_can_be_processed(this):
    Event.fake([OrderCreated])

    order = Order.factory().create()

    Event.assertDispatched(OrderCreated)

    # Other events are dispatched as normal...
    order.update({...})
```

You may fake all events except for a set of specified events using the `fakeExcept` method:

```python
Event.fakeExcept([OrderCreated])
```

<a name="scoped-event-fakes"></a>
### Scoped Event Fakes

If you only want to fake event listeners for a portion of your test, you may use the `fakeFor`
method. It fakes events while the function you give runs, restores the real dispatcher afterwards,
and returns what the function returned:

```python
from venom import Event


def test_orders_can_be_processed(this):
    order = Event.fakeFor(lambda: Order.factory().create())

    # Events are dispatched as normal and listeners will run...
    order.update({...})
```

Pass a list as the second argument to fake only those events:

```python
order = Event.fakeFor(lambda: Order.factory().create(), [OrderCreated])
```

<a name="http-fake"></a>
## HTTP Fake

The `Http` facade's `fake` method stops outgoing requests made with Venom's
[HTTP client](/docs/{{version}}/http-client) and answers them with stub responses, so your tests never
call a real API:

```python
from venom import Http
from venom.testing import TestCase


class GithubTest(TestCase):
    def tearDown(this):
        Http.restore()
        super().tearDown()

    def test_the_profile_page_shows_the_github_bio(this):
        Http.fake({
            'api.github.com/*': Http.response({'bio': 'Building Venom'}, 200),
        })

        this.get('/profile/ada').assertOk().assertSee('Building Venom')

        Http.assertSent(lambda request: request.url().startswith('https://api.github.com'))
```

The HTTP client's own page covers [faking responses](/docs/{{version}}/http-client#testing) in full:
response sequences, `Http.failedConnection()`, `preventStrayRequests`, and the `assertSent`,
`assertNotSent`, `assertSentCount`, `assertSentInOrder` and `assertNothingSent` assertions.

<a name="log-fake"></a>
## Log Fake

The `Log` facade's `fake` method sends every log entry to memory instead of your log files, and
returns a `LogFake` that carries the assertions. Keep the returned object, since the assertions are
called on it rather than on the facade:

```python
from venom import Log
from venom.testing import TestCase


class PaymentTest(TestCase):
    def test_a_declined_card_is_logged(this):
        log = Log.fake()

        this.postJson('/api/payments', {'card': 'declined'})

        # Assert something was logged at a level, with text in the message...
        log.assertLogged('warning', 'Card declined')

        # Or with a truth test that receives the record...
        log.assertLogged('warning', lambda record: record.context['card'] == 'declined')

        # Assert nothing was logged at a level...
        log.assertNotLogged('error')
```

When the second argument is a string, the assertion passes when a message at that level contains
it. When it is a function, the function receives a record with `level`, `message`, `context`,
`channel` and `time` attributes.

To assert that nothing was logged at all, use `assertNothingLogged`. To inspect the entries
yourself, use `records`, or `logged` to filter them by level:

```python
log.assertNothingLogged()

warnings = log.logged('warning')

this.assertEqual([record.message for record in log.records()], ['Card declined'])
```

While `Log` is faked, every channel (`Log.channel('slack')`, `Log.stack([...])`) writes to the same
in-memory record.

<a name="mail-fake"></a>
## Mail Fake

You may use the `Mail` facade's `fake` method to prevent mail from being sent. Typically, sending
mail is unrelated to the code you are actually testing. Most likely, it is sufficient to simply
assert that Venom was instructed to send a given mailable.

After calling the `Mail` facade's `fake` method, you may then assert that
[mailables](/docs/{{version}}/mail) were instructed to be sent to users and even inspect the data the
mailables received:

```python
from venom import Mail
from venom.testing import RefreshDatabase, TestCase
from app.Mail.OrderShipped import OrderShipped


class OrderTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Mail.fake()

        # Perform order shipping...

        # Assert that no mailables were sent...
        Mail.assertNothingSent()

        # Assert that a mailable was sent...
        Mail.assertSent(OrderShipped)

        # Assert a mailable was sent twice...
        Mail.assertSent(OrderShipped, 2)

        # Assert a mailable was sent twice, another way...
        Mail.assertSentTimes(OrderShipped, 2)

        # Assert a mailable was not sent...
        Mail.assertNotSent(AnotherMailable)

        # Assert 3 total mailables were sent...
        Mail.assertSentCount(3)
```

If you are queueing mailables for delivery in the background, you should use the `assertQueued`
method instead of `assertSent`. A mailable that implements `ShouldQueue` and is sent with
`Mail.to(...).send(...)` is queued, as is one passed to `Mail.queue` or `Mail.later`:

```python
Mail.assertQueued(OrderShipped)
Mail.assertNotQueued(OrderShipped)
Mail.assertNothingQueued()
Mail.assertQueuedCount(3)
```

To check sent and queued mailables together, use the "outgoing" assertions:

```python
Mail.assertOutgoingCount(3)
Mail.assertNotOutgoing(OrderShipped)
Mail.assertNothingOutgoing()
```

You may pass a function to the `assertSent`, `assertNotSent`, `assertQueued` or `assertNotQueued`
methods in order to assert that a mailable was sent that passes a given "truth test". If at least
one mailable was sent that passes the given truth test then the assertion will be successful:

```python
Mail.assertSent(OrderShipped, lambda mail: mail.order.id == order.id)
```

The mailable instance the function receives offers several helpful methods for examining it:

```python
Mail.assertSent(OrderShipped, lambda mail: (
    mail.hasTo(user.email)
    and mail.hasCc('...')
    and mail.hasBcc('...')
    and mail.hasReplyTo('...')
    and mail.hasFrom('...')
    and mail.hasSubject('...')
    and mail.hasTag('...')
    and mail.hasMetadata('key', 'value')
))
```

To check attachments, use `hasAttachment` with a path (and, optionally, the name and MIME type it
was attached as), `hasAttachedData` for raw data, or `hasAttachmentFromStorage` for a file in
`storage/app`:

```python
Mail.assertSent(OrderShipped, lambda mail: mail.hasAttachment('/path/to/file', {'as': 'name.pdf', 'mime': 'application/pdf'}))

Mail.assertSent(OrderShipped, lambda mail: mail.hasAttachedData(pdfData, 'name.pdf', {'mime': 'application/pdf'}))

Mail.assertSent(OrderShipped, lambda mail: mail.hasAttachmentFromStorage('invoices/1.pdf'))
```

The `assertSentTo` method checks that something was sent to an address, through `to`, `cc` or
`bcc`. Give a mailable class as well to narrow it down:

```python
Mail.assertSentTo('ada@example.com')

Mail.assertSentTo('ada@example.com', OrderShipped)
```

<a name="inspecting-mailables"></a>
### Inspecting Mailables

The `sentMailables` and `queuedMailables` methods return the recorded mailables, all of them or
only those of a class, so you may assert on one in detail. A mailable carries Laravel's mailable
assertions, each of which returns the mailable so they chain:

```python
Mail.fake()

Mail.to('ada@example.com').cc('team@example.com').send(Welcome(user))

mail = Mail.sentMailables(Welcome)[0]

mail.assertHasTo('ada@example.com') \
    .assertHasCc('team@example.com') \
    .assertHasSubject('Welcome aboard') \
    .assertHasTag('onboarding') \
    .assertSeeInHtml(user.name) \
    .assertDontSeeInHtml('Invoice')
```

> [!NOTE]
> The `\` at the end of a line tells Python the statement carries on to the next line, so a long
> chain can put each call on its own line. Wrapping the chain in `( ... )` does the same. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

The full list:

| Assertion | Checks |
| --- | --- |
| `assertHasTo(address)` | a `to` recipient |
| `assertHasCc(address)` | a `cc` recipient |
| `assertHasBcc(address)` | a `bcc` recipient |
| `assertHasReplyTo(address)` | the reply-to address |
| `assertFrom(address)` | the sender |
| `assertHasSubject(subject)` | the subject |
| `assertHasTag(tag)` | a tag |
| `assertHasMetadata(key, value)` | a metadata entry |
| `assertHasAttachment(file, options)` | an attached file |
| `assertHasAttachedData(data, name, options)` | attached raw data |
| `assertSeeInHtml(text)` / `assertDontSeeInHtml(text)` | the rendered HTML body |
| `assertSeeInOrderInHtml([...])` | strings in order in the HTML body |
| `assertSeeInText(text)` / `assertDontSeeInText(text)` | the plain-text body |
| `assertSeeInOrderInText([...])` | strings in order in the plain-text body |

The HTML assertions escape the text you give before looking for it, as Fang does when it renders
`{{ }}`. Pass `escape=False` to look for raw HTML:

```python
mail.assertSeeInHtml('<strong>Thanks</strong>', escape=False)
```

These assertions also work on a mailable you build yourself, without faking anything, which is a
good way to unit test a mailable's content:

```python
def test_the_welcome_mail_greets_the_user(this):
    mail = Welcome(User.factory().make({'name': 'Ada'}))

    mail.assertHasSubject('Welcome aboard').assertSeeInHtml('Hello Ada')
```

<a name="notification-fake"></a>
## Notification Fake

You may use the `Notification` facade's `fake` method to prevent notifications from being sent.
Typically, sending notifications is unrelated to the code you are actually testing. Most likely, it
is sufficient to simply assert that Venom was instructed to send a given notification.

After calling the `Notification` facade's `fake` method, you may then assert that
[notifications](/docs/{{version}}/notifications) were instructed to be sent to users and even inspect
the data the notifications received:

```python
from venom import Notification
from venom.testing import RefreshDatabase, TestCase
from app.Notifications.OrderShipped import OrderShipped


class OrderTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Notification.fake()

        # Perform order shipping...

        # Assert that no notifications were sent...
        Notification.assertNothingSent()

        # Assert a notification was sent to the given users...
        Notification.assertSentTo([user], OrderShipped)

        # Assert a notification was not sent...
        Notification.assertNotSentTo([user], AnotherNotification)

        # Assert nothing at all was sent to a user...
        Notification.assertNothingSentTo(user)

        # Assert that a given number of notifications were sent...
        Notification.assertCount(3)

        # Assert a notification of one class was sent a number of times...
        Notification.assertSentTimes(OrderShipped, 1)
```

> [!NOTE]
> In Venom, `Notification` is both the base class your notifications extend and the facade, so
> one import gives you `class OrderShipped(Notification)` and `Notification.fake()`.

You may pass a function to the `assertSentTo` or `assertNotSentTo` methods in order to assert that a
notification was sent that passes a given "truth test". The function receives up to three
arguments, the notification, the list of channels and the notifiable, so take only the ones you
need:

```python
Notification.assertSentTo(user, OrderShipped, lambda notification: notification.order.id == order.id)

Notification.assertSentTo(user, OrderShipped, lambda notification, channels: 'mail' in channels)
```

A notifiable is matched by identity, or by its class and primary key, so a model you load again
from the database still matches.

> [!WARNING]
> The fake records a notification once per channel. `assertSentToTimes(user, OrderShipped, 1)` and
> `assertSentTo(user, OrderShipped, 1)` therefore count `2` for a notification whose `via` returns
> two channels. `assertSentTimes` and `assertCount` count each notification once.

The `sentNotifications` method returns every recorded entry, each a dictionary with the
`notifiable`, `notification`, `channel` and `id`:

```python
entries = Notification.sentNotifications()

this.assertEqual({entry['channel'] for entry in entries}, {'mail', 'database'})
```

<a name="on-demand-notifications"></a>
### On-Demand Notifications

If the code you are testing sends [on-demand notifications](/docs/{{version}}/notifications#on-demand-notifications),
you can test that the on-demand notification was sent via the `assertSentOnDemand` method:

```python
Notification.route('mail', 'taylor@example.com').notify(OrderShipped(order))

Notification.assertSentOnDemand(OrderShipped)

Notification.assertSentOnDemandTimes(OrderShipped, 1)
```

By passing a function as the second argument, you may check the on-demand route the notification
was sent to. The function's third argument is the anonymous notifiable:

```python
Notification.assertSentOnDemand(
    OrderShipped,
    lambda notification, channels, notifiable: notifiable.routes['mail'] == user.email,
)
```

<a name="queue-fake"></a>
## Queue Fake

You may use the `Queue` facade's `fake` method to prevent queued jobs from being pushed to the
queue. Most likely, it is sufficient to simply assert that Venom was instructed to push a given
job to the queue, since the queued jobs themselves may be tested in another test class.

After calling the `Queue` facade's `fake` method, you may then assert that the application
attempted to push jobs to the queue:

```python
from venom import Queue
from venom.testing import RefreshDatabase, TestCase
from app.Jobs.ShipOrder import ShipOrder


class OrderTest(TestCase, RefreshDatabase):
    def test_orders_can_be_shipped(this):
        Queue.fake()

        # Perform order shipping...

        # Assert that no jobs were pushed...
        Queue.assertNothingPushed()

        # Assert a job was pushed to a given queue...
        Queue.assertPushedOn('queue-name', ShipOrder)

        # Assert a job was pushed twice...
        Queue.assertPushed(ShipOrder, 2)

        # Assert a job was pushed twice, another way...
        Queue.assertPushedTimes(ShipOrder, 2)

        # Assert a job was not pushed...
        Queue.assertNotPushed(AnotherJob)

        # Assert that the total number of jobs pushed matches the expected count...
        Queue.assertCount(3)
```

You may pass a function to the `assertPushed`, `assertNotPushed` or `assertPushedOn` methods in order
to assert that a job was pushed that passes a given "truth test". Take a second argument to also
receive the queue's name:

```python
Queue.assertPushed(ShipOrder, lambda job: job.order.id == order.id)

Queue.assertPushed(ShipOrder, lambda job, queue: queue == 'shipping')
```

If you only need to fake specific jobs while allowing your other jobs to be pushed to the queue as
normal, you may pass the jobs that should be faked to the `fake` method:

```python
Queue.fake([ShipOrder])
```

The `pushed` method returns the matching jobs, and `pushedJobs` returns every recorded push as a
dictionary with the `job`, `queue`, `delay` and `connection`:

```python
ShipOrder.dispatch(order).onQueue('shipping').delay(60)

entry = Queue.pushedJobs()[0]

this.assertEqual(entry['queue'], 'shipping')
this.assertEqual(entry['delay'], 60)
```

<a name="queue-job-chains"></a>
### Job Chains

The `assertPushedWithChain` method checks the jobs chained after a pushed job, and
`assertPushedWithoutChain` checks that nothing was chained after it. The arguments given to a
chain's `dispatch` build its first job:

```python
ShipOrder.withChain([RecordShipment(order), UpdateInventory(order)]).dispatch(order)

Queue.assertPushedWithChain(ShipOrder, [RecordShipment, UpdateInventory])

Queue.assertPushedWithoutChain(SendReceipt)
```

<a name="storage-fake"></a>
## Storage Fake

The `Storage` facade's `fake` method allows you to easily generate a fake disk that, combined with
the file upload support of the [HTTP tests](/docs/{{version}}/http-tests#testing-file-uploads), greatly
simplifies the testing of file uploads. For example:

```python
from venom import Storage
from venom.testing import RefreshDatabase, TestCase


class PhotoTest(TestCase, RefreshDatabase):
    def test_albums_can_be_uploaded(this):
        Storage.fake('photos')

        response = this.post('/photos', files={
            'photo1': ('photo1.jpg', b'first', 'image/jpeg'),
            'photo2': ('photo2.jpg', b'second', 'image/jpeg'),
        })

        # Assert one or more files were stored...
        Storage.disk('photos').assertExists('photo1.jpg')
        Storage.disk('photos').assertExists(['photo1.jpg', 'photo2.jpg'])

        # Assert one or more files were not stored...
        Storage.disk('photos').assertMissing('missing.jpg')
        Storage.disk('photos').assertMissing(['missing.jpg', 'non-existing.jpg'])

        # Assert that the number of files in a given directory matches the expected count...
        Storage.disk('photos').assertCount('/wallpapers', 2)

        # Assert that a given directory exists...
        Storage.disk('photos').assertDirectoryExists('/wallpapers')

        # Assert that a given directory is empty...
        Storage.disk('photos').assertDirectoryEmpty('/drafts')
```

`assertExists` may also check a file's contents, and `assertCount` counts files in subdirectories
too when you pass `recursive=True`:

```python
Storage.disk('photos').assertExists('notes.txt', 'Remember the milk')

Storage.disk('photos').assertCount('/', 5, recursive=True)
```

By default, the `fake` method will delete all files in its temporary directory. If you would like
to keep these files, you may use the `persistentFake` method instead. A fake disk is a local disk
at `storage/framework/testing/disks/<name>`, so you can open the files in your editor after a test
run:

```python
Storage.persistentFake('photos')
```

Without a name, `fake` fakes your default disk, and the facade's own methods (`Storage.put`,
`Storage.assertExists` and the rest) use it:

```python
Storage.fake()

Storage.put('reports/q4.txt', 'hello')

Storage.assertExists('reports/q4.txt', 'hello')
```

The fake keeps the faked disk's other settings from `config/filesystems.py`, and you may override
them with a dictionary as the second argument:

```python
Storage.fake('public', {'url': '/files'})
```

> [!NOTE]
> The disk assertions are methods of every disk, not only fakes, so you may use them on a real
> local disk too.

<a name="interacting-with-time"></a>
## Interacting With Time

When testing, you may occasionally need to change the time returned by `Carbon.now()` and the
`now` helper. Your test case can move the clock and freeze it. The time is put back at the end of
every test:

```python
from venom import Carbon


def test_time_can_be_manipulated(this):
    # Travel into the future...
    this.travel(5).milliseconds()
    this.travel(5).seconds()
    this.travel(5).minutes()
    this.travel(5).hours()
    this.travel(5).days()
    this.travel(5).weeks()
    this.travel(5).years()

    # Travel into the past...
    this.travel(-5).hours()

    # Travel to an explicit time...
    this.travelTo(Carbon.now().subHours(6))

    # Return back to the present time...
    this.travelBack()
```

Each call freezes the clock at the new time, so it does not move on while the test runs.

You may also give `travelTo` a function. The clock is moved for the length of the call only, and
the function receives the frozen time when it takes an argument. Its return value is returned:

```python
year = this.travelTo(Carbon.parse('2030-06-01'), lambda now: now.year)
```

`freezeTime` freezes the clock at the current time, and `freezeSecond` at the start of the current
second. Both accept a function in the same way:

```python
this.freezeTime(lambda: this.post('/orders'))

this.freezeSecond()
```

> [!NOTE]
> These helpers move Venom's `Carbon` clock. Code that calls Python's `datetime.now()` directly
> is not affected.
