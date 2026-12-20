# Events

- [Introduction](#introduction)
- [Generating Events and Listeners](#generating-events-and-listeners)
- [Registering Events and Listeners](#registering-events-and-listeners)
    - [Event Discovery](#event-discovery)
    - [Manually Registering Events](#manually-registering-events)
    - [Closure Listeners](#closure-listeners)
    - [Wildcard Event Listeners](#wildcard-event-listeners)
    - [String Events and Payloads](#string-events-and-payloads)
- [Defining Events](#defining-events)
- [Defining Listeners](#defining-listeners)
    - [Stopping the Propagation of an Event](#stopping-the-propagation-of-an-event)
- [Queued Event Listeners](#queued-event-listeners)
    - [Customizing the Queue Connection, Name, and Delay](#customizing-the-queue-connection-name-and-delay)
    - [Conditionally Queueing Listeners](#conditionally-queueing-listeners)
    - [Handling Failed Jobs](#handling-failed-jobs)
- [Dispatching Events](#dispatching-events)
    - [Halting Dispatch](#halting-dispatch)
    - [Dispatching Conditionally](#dispatching-conditionally)
- [Event Subscribers](#event-subscribers)
    - [Writing Event Subscribers](#writing-event-subscribers)
    - [Registering Event Subscribers](#registering-event-subscribers)
- [Model Events](#model-events)
- [Events the Framework Dispatches](#events-the-framework-dispatches)
- [Listing Events and Listeners](#listing-events-and-listeners)
- [Testing](#testing)
    - [Faking a Subset of Events](#faking-a-subset-of-events)
    - [Scoped Event Fakes](#scoped-event-fakes)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Venom's events are a simple observer pattern implementation: your code announces that something happened, and any number of listeners react to it. Event classes usually live in `app/Events` and their listeners in `app/Listeners`. Don't worry if you don't see these folders yet: the `make:event` and `make:listener` commands create them.

Events are a great way to decouple the parts of your application, since one event can have many listeners that know nothing of each other. When an order ships you might want to email the customer, update the warehouse system and post to a team chat. Instead of putting all of that in the controller, the controller dispatches an `OrderShipped` event, and each of those jobs becomes a listener.

The dispatcher lives in the core of the framework, so events work with no ORM installed. Everything on this page is imported from `venom`:

```python
from venom import Dispatchable, Event, ShouldQueue, event
```

<a name="generating-events-and-listeners"></a>
## Generating Events and Listeners

To quickly generate events and listeners, use the `make:event` and `make:listener` commands:

```shell
venom make:event PodcastProcessed

venom make:listener SendPodcastNotification --event=PodcastProcessed
```

`make:event` writes `app/Events/PodcastProcessed.py`. `make:listener` writes `app/Listeners/SendPodcastNotification.py`, and with `--event` (or `-e`) its `handle` method is already type hinted with the event, so the listener is discovered without any registration:

```python
from venom import public
from app.Events import PodcastProcessed

class SendPodcastNotification:
    @public
    def handle(this, event: PodcastProcessed):
        """Handle the event."""
        pass
```

Add `--queued` to generate a listener that runs on the queue:

```shell
venom make:listener SendPodcastNotification --event=PodcastProcessed --queued
```

Both commands refuse to overwrite an existing file unless you pass `--force`. Each one also adds an import line to its folder's `__init__.py`, so `from app.Events import PodcastProcessed` works right away.

<a name="registering-events-and-listeners"></a>
## Registering Events and Listeners

<a name="event-discovery"></a>
### Event Discovery

By default, Venom finds and registers your listeners by scanning `app/Listeners` (subfolders included) when the application boots. Every class in that folder with a `handle` method whose first parameter is type hinted with an event class is registered as a listener for that event:

```python
from app.Events import PodcastProcessed

class SendPodcastNotification:
    def handle(this, event: PodcastProcessed):
        ...
```

Files whose names start with an underscore are skipped. A listener module that fails to import stops the boot with an error naming the module, so a typo in a listener never goes unnoticed.

<a name="manually-registering-events"></a>
### Manually Registering Events

Use `Event.listen` to register a listener yourself, typically in the `boot` method of your application's `AppServiceProvider`:

```python
from venom import Event, ServiceProvider, public
from app.Events import PodcastProcessed
from app.Listeners import SendPodcastNotification


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Event.listen(PodcastProcessed, SendPodcastNotification)
```

`Event.listen` also accepts a list of events, and a listener given as a dotted string, which is imported when the event first fires:

```python
Event.listen([OrderShipped, OrderDelivered], 'app.Listeners.UpdateWarehouse.UpdateWarehouse')
```

A service provider may instead carry a `listen` dict, Laravel's `$listen` property. Each event maps to one listener or a list of them:

```python
from venom import ServiceProvider
from app.Events import OrderShipped
from app.Listeners import LogShipment, SendShipmentNotification


class EventServiceProvider(ServiceProvider):
    listen = {
        OrderShipped: [SendShipmentNotification, LogShipment],
    }
```

A listener class that is both discovered and named in a provider is registered once, so it never runs twice.

<a name="closure-listeners"></a>
### Closure Listeners

Listeners are usually classes, but a function works too. Pass it to `Event.listen` along with the event:

```python
from venom import Event
from app.Events import PodcastProcessed

Event.listen(PodcastProcessed, lambda event: Log.info(f'Processed {event.podcast.title}'))
```

When the function's first parameter is type hinted with the event, you can leave the event out and Venom reads it from the hint:

```python
def notifyEditors(event: PodcastProcessed):
    ...

Event.listen(notifyEditors)
```

<a name="wildcard-event-listeners"></a>
### Wildcard Event Listeners

Register a listener with a `*` in the event name to catch many events with one listener. A wildcard listener receives the event name as its first argument and the event (or the payload of a string event) as its second:

```python
Event.listen('order.*', lambda name, payload: Log.info(f'{name} happened', {'payload': payload}))
```

Class events have names too: the module and the class name, such as `app.Events.OrderShipped.OrderShipped`. So `Event.listen('app.Events.*', ...)` hears every event class defined in `app/Events`.

<a name="string-events-and-payloads"></a>
### String Events and Payloads

An event does not have to be a class. Any string names an event, and you may hand a payload along with it. A list payload is spread over the listener's parameters, any other payload is passed as one argument:

```python
Event.listen('order.refunded', lambda orderId, method: Log.info(f'Order {orderId} refunded by {method}'))

Event.dispatch('order.refunded', [9, 'card'])
```

```python
Event.listen('order.paid', lambda order: ...)

event('order.paid', {'id': 8})
```

Class events are easier to discover and refactor, so prefer them in application code. String events shine for the framework's own events and for quick integrations.

<a name="defining-events"></a>
## Defining Events

An event class is a data container that holds whatever the listeners need. Inheriting `Dispatchable` gives the class a `dispatch` class method, so the event can dispatch itself:

```python
from venom import Dispatchable


class OrderShipped(Dispatchable):
    def __init__(this, order):
        this.order = order
```

As you can see, the class has no logic. It carries the order that shipped. Listeners read `event.order`.

`Dispatchable` is optional: any class works as an event when you dispatch an instance of it with `Event.dispatch` or `event()`.

Listeners registered for a parent class also fire for its subclasses, much as a Laravel listener for an interface fires for every class that implements it:

```python
class OrderEvent(Dispatchable):
    def __init__(this, order):
        this.order = order

class OrderShipped(OrderEvent):
    pass

Event.listen(OrderEvent, AuditOrders)

OrderShipped.dispatch(order)    # AuditOrders runs too
```

<a name="defining-listeners"></a>
## Defining Listeners

A listener is a class with a `handle` method that receives the event. Do whatever the event calls for inside it:

```python
from venom import Mail, public
from app.Events import OrderShipped
from app.Mail import OrderShippedMail


class SendShipmentNotification:
    @public
    def handle(this, event: OrderShipped):
        Mail.to(event.order.user).send(OrderShippedMail(event.order))
```

```python async
from venom import Mail, public
from app.Events import OrderShipped
from app.Mail import OrderShippedMail


class SendShipmentNotification:
    @public
    async def handle(this, event: OrderShipped):
        await Mail.to(event.order.user).sendAsync(OrderShippedMail(event.order))
```

A new listener instance is created for every event it handles. Whatever `handle` returns is collected by the dispatcher and returned from `dispatch`, which is useful with [`Event.until`](#halting-dispatch).

<a name="stopping-the-propagation-of-an-event"></a>
### Stopping the Propagation of an Event

Sometimes you want to stop an event from reaching the remaining listeners. Return `False` from a listener's `handle` method and the listeners after it are not called:

```python
class CheckInventory:
    def handle(this, event: OrderPlaced):
        if not event.order.inStock():
            return False
```

<a name="queued-event-listeners"></a>
## Queued Event Listeners

Queueing listeners helps when a listener does something slow, like sending an email or calling an API. Before using queued listeners, configure a queue and start a worker as described in the [queue documentation](/docs/{{version}}/queues).

To queue a listener, inherit `ShouldQueue`:

```python
from venom import ShouldQueue, public
from app.Events import OrderShipped


class SendShipmentNotification(ShouldQueue):
    @public
    def handle(this, event: OrderShipped):
        ...
```

That's it. When the event is dispatched, the dispatcher pushes a `CallQueuedListener` job onto the queue instead of calling `handle`, and the worker runs the listener later. The event travels inside the job, so it must be something Python can pickle: plain attributes, models and dates are fine, open files and lambdas are not.

On the `sync` connection, the default in a new project, a queued listener still runs immediately. Switch `QUEUE_CONNECTION` to `database` or `redis` to run it in the background.

<a name="customizing-the-queue-connection-name-and-delay"></a>
### Customizing the Queue Connection, Name, and Delay

Set the `connection`, `queue` and `delay` attributes on the listener to choose where and when it runs, and `tries`, `backoff` and `timeout` to shape its retries:

```python
class SendShipmentNotification(ShouldQueue):
    connection = 'redis'      # the queue connection the job is sent to
    queue = 'listeners'       # the name of the queue
    delay = 60                # seconds before the job becomes available
    tries = 3
    backoff = [10, 60, 300]

    def handle(this, event: OrderShipped):
        ...
```

To decide at runtime, define `viaConnection`, `viaQueue` or `withDelay` methods. Each one receives the event:

```python
class SendShipmentNotification(ShouldQueue):
    def viaConnection(this, event):
        return 'redis'

    def viaQueue(this, event):
        return 'priority' if event.order.isExpress() else 'listeners'

    def withDelay(this, event):
        return 0 if event.order.isExpress() else 300
```

<a name="conditionally-queueing-listeners"></a>
### Conditionally Queueing Listeners

Sometimes you only know at runtime whether a listener should be queued at all. Add a `shouldQueue` method. When it returns `False`, the listener is skipped for that event:

```python
class RewardGiftCard(ShouldQueue):
    def handle(this, event: OrderCreated):
        ...

    def shouldQueue(this, event: OrderCreated):
        return event.order.subtotal >= 5000
```

<a name="handling-failed-jobs"></a>
### Handling Failed Jobs

A queued listener may fail. Once it has used up its `tries`, the worker calls the listener's `failed` method with the event and the exception that caused the failure:

```python
class SendShipmentNotification(ShouldQueue):
    tries = 5

    def handle(this, event: OrderShipped):
        ...

    def failed(this, event: OrderShipped, exception):
        Log.error(f'Could not notify about order {event.order.id}', {'error': str(exception)})
```

The failed job is also recorded in the failed jobs table, where `venom queue:failed` lists it and `venom queue:retry` pushes it back. See [dealing with failed jobs](/docs/{{version}}/queues#dealing-with-failed-jobs).

<a name="dispatching-events"></a>
## Dispatching Events

To dispatch an event, call the `dispatch` class method of a `Dispatchable` event. The arguments are passed to the event's constructor:

```python
from venom import Controller, ctx
from app.Events import OrderShipped
from app.Models import Order


class OrderShipmentController(Controller):
    def store(this, request: ctx.Request):
        order = Order.findOrFail(request.input('order_id'))

        # Order shipment logic...

        OrderShipped.dispatch(order)

        return redirect().route('orders')
```

```python async
from venom import Controller, ctx
from app.Events import OrderShipped
from app.Models import Order


class OrderShipmentController(Controller):
    async def store(this, request: ctx.Request):
        order = await Order.findOrFailAsync(request.input('order_id'))

        # Order shipment logic...

        await OrderShipped.dispatchAsync(order)

        return redirect().route('orders')
```

`Event.dispatch` and the `event()` helper do the same with an event you built yourself:

```python
from venom import Event, event

Event.dispatch(OrderShipped(order))
event(OrderShipped(order))
```

```python async
from venom import Event
from venom.events import eventAsync

await Event.dispatchAsync(OrderShipped(order))
await eventAsync(OrderShipped(order))
```

Every form returns the list of the listeners' return values, in the order the listeners ran.

<a name="halting-dispatch"></a>
### Halting Dispatch

`Event.until` calls the listeners one by one and stops at the first one that returns something other than `None`, returning that value. It returns `None` when no listener answered:

```python
reason = Event.until(PaymentRequested(order))

if reason is not None:
    abort(422, reason)
```

```python async
reason = await Event.untilAsync(PaymentRequested(order))

if reason is not None:
    abort(422, reason)
```

This is how a listener can veto an action: the framework itself uses `until` for model events and notifications, so a listener that returns `False` cancels the save or the send.

<a name="dispatching-conditionally"></a>
### Dispatching Conditionally

`dispatchIf` and `dispatchUnless` dispatch only when the condition allows. On a `Dispatchable` event the condition comes first, followed by the constructor arguments:

```python
OrderShipped.dispatchIf(order.isPaid(), order)

OrderShipped.dispatchUnless(order.isCancelled(), order)
```

```python async
await OrderShipped.dispatchIfAsync(order.isPaid(), order)

await OrderShipped.dispatchUnlessAsync(order.isCancelled(), order)
```

On the facade, the condition comes before the event:

```python
Event.dispatchIf(order.isPaid(), OrderShipped(order))
```

```python async
await Event.dispatchIfAsync(order.isPaid(), OrderShipped(order))
```

Both return `None` when the event was not dispatched.

<a name="event-subscribers"></a>
## Event Subscribers

<a name="writing-event-subscribers"></a>
### Writing Event Subscribers

An event subscriber is a class that listens to several events from within itself, so related handlers live together. A subscriber defines a `subscribe` method, which receives the dispatcher. It can register its listeners directly:

```python
from venom.events import Dispatcher


class UserEventSubscriber:
    def handleUserLogin(this, event):
        ...

    def handleUserLogout(this, event):
        ...

    def subscribe(this, events: Dispatcher):
        events.listen(Login, this.handleUserLogin)
        events.listen(Logout, this.handleUserLogout)
```

Or, more briefly, return a dict that maps each event to the name of a method, or a list of names:

```python
class UserEventSubscriber:
    def handleUserLogin(this, event):
        ...

    def handleUserLogout(this, event):
        ...

    def subscribe(this, events):
        return {
            Login: 'handleUserLogin',
            Logout: ['handleUserLogout'],
        }
```

Wildcards work in the dict as well. The method then receives the event name and the payload:

```python
class Audit:
    def subscribe(this, events):
        return {UserLoggedIn: ['onLogin'], 'user.*': ['onAnything']}

    def onLogin(this, event):
        return 'audited ' + event.name

    def onAnything(this, name, payload):
        Log.info(name)
```

<a name="registering-event-subscribers"></a>
### Registering Event Subscribers

Register a subscriber with `Event.subscribe`, passing the class or an instance:

```python
from venom import Event, ServiceProvider, public
from app.Listeners.UserEventSubscriber import UserEventSubscriber


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Event.subscribe(UserEventSubscriber)
```

A service provider may also list its subscribers in a `subscribe` attribute, Laravel's `$subscribe` property:

```python
class EventServiceProvider(ServiceProvider):
    subscribe = [UserEventSubscriber]
```

<a name="model-events"></a>
## Model Events

When your application uses VenomORM, every model event also reaches the event dispatcher. VenomORM's service provider bridges them, so you can listen to model events exactly as you listen to any other event.

Each model event is dispatched as a string event named `eloquent.<event>: <module>.<Model>`, with the model as the payload. The event kinds are `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `restoring`, `restored`, `forceDeleting` and `forceDeleted`:

```python
from venom import Event

Event.listen('eloquent.created: app.Models.Post.Post', lambda post: Log.info(f'Post {post.id} created'))

Event.listen('eloquent.created: *', lambda name, model: Log.info(name))
```

To dispatch one of your own event classes instead, map the model events to them with a `dispatchesEvents` dict on the model. The class is built with the model and dispatched before the `eloquent.` string event:

```python
from venomorm import Model
from app.Events import PostCreated, PostDeleted


class Post(Model):
    fillable = ['title']
    dispatchesEvents = {
        'created': PostCreated,
        'deleted': PostDeleted,
    }
```

```python
from venom import Dispatchable

class PostCreated(Dispatchable):
    def __init__(this, post):
        this.post = post
```

A listener that returns `False` for one of the events that happen before a write (`creating`, `updating`, `saving`, `deleting`, `restoring`) cancels that write:

```python
Event.listen('eloquent.saving: *', lambda name, post: False if post.title == 'blocked' else None)
```

> [!NOTE]
> Laravel names model events after the model's class, `eloquent.created: App\Models\Post`. Venom uses the Python path of the class, module first, so the name of `class Post` in `app/Models/Post.py` is `app.Models.Post.Post`. A wildcard such as `eloquent.created: *` saves you from spelling it out.

<a name="events-the-framework-dispatches"></a>
## Events the Framework Dispatches

Venom dispatches string events at interesting moments, so you can hook into them without touching framework code. Their payload is a list, spread over the listener's parameters:

| Event | Listener receives |
|---|---|
| `queue.JobProcessing` | the connection name, the job |
| `queue.JobProcessed` | the connection name, the job |
| `queue.JobExceptionOccurred` | the connection name, the job, the exception |
| `queue.JobFailed` | the connection name, the job, the exception |
| `notification.sending` | the notifiable, the notification, the channel name |
| `notification.sent` | the notifiable, the notification, the channel name, the channel's response |
| `schedule.starting` | the scheduled task |
| `schedule.finished` | the scheduled task, its runtime in milliseconds |
| `schedule.failed` | the scheduled task, the exception |

```python
from venom import Event, Log

Event.listen('queue.JobFailed', lambda connection, job, error: Log.error(f'{job.resolveName()} failed on {connection}: {error}'))

Event.listen('schedule.finished', lambda task, runtime: Log.info(f'{task.getSummaryForDisplay()} took {runtime}ms'))
```

`notification.sending` is dispatched with `until`, so a listener that returns `False` stops that notification on that channel.

<a name="listing-events-and-listeners"></a>
## Listing Events and Listeners

`event:list` boots the application and prints every registered event with its listeners. Queued listeners are marked `(queued)`:

```shell
venom event:list
```

```shell
+--------------------------------------+-----------------------------------------------------------------+
| Event                                | Listener                                                        |
+--------------------------------------+-----------------------------------------------------------------+
| app.Events.OrderShipped.OrderShipped | app.Listeners.SendShipmentNotification.SendShipmentNotification |
| app.Events.OrderShipped.OrderShipped | app.Listeners.UpdateWarehouse.UpdateWarehouse (queued)          |
+--------------------------------------+-----------------------------------------------------------------+
```

Filter the list with `--event`, which matches any part of the event name:

```shell
venom event:list --event=Order
```

<a name="testing"></a>
## Testing

When testing code that dispatches events, you often want to check that the right events were dispatched without running their listeners. `Event.fake()` stops listeners from running and records every dispatch instead. Then assert on what happened:

```python
from venom import Event
from app.Events import OrderFailedToShip, OrderShipped


def test_orders_can_be_shipped():
    Event.fake()

    # Perform order shipping...

    # Assert that an event was dispatched...
    Event.assertDispatched(OrderShipped)

    # Assert an event was dispatched twice...
    Event.assertDispatched(OrderShipped, 2)

    # Assert an event was not dispatched...
    Event.assertNotDispatched(OrderFailedToShip)

    Event.restore()
```

Pass a function to `assertDispatched` or `assertNotDispatched` to check the event's contents. The assertion passes if at least one dispatched event makes the function return `True`:

```python
Event.assertDispatched(OrderShipped, lambda event: event.order.id == order.id)
```

For a string event, the function receives the payload, spread like a listener's arguments:

```python
Event.assertDispatched('order.note', lambda payload: payload == 'hi')
```

The other assertions:

```python
Event.assertDispatchedTimes(OrderShipped, 2)
Event.assertNothingDispatched()
Event.assertListening(OrderShipped, SendShipmentNotification)
```

`assertListening` checks the registrations, so it is the quick way to make sure discovery picked up a listener. `Event.dispatched(OrderShipped)` returns the recorded events for your own checks, and `Event.restore()` puts the real dispatcher back.

> [!WARNING]
> After `Event.fake()`, no listener runs, model event listeners included. Fake only the events you are testing when your code relies on other listeners.

<a name="faking-a-subset-of-events"></a>
### Faking a Subset of Events

To fake only some events, pass them to `fake`. Other events dispatch to their listeners as usual:

```python
Event.fake([OrderCreated])

order = Order.factory().create()

Event.assertDispatched(OrderCreated)

# Other events are dispatched as normal...
order.update({'status': 'paid'})
```

`fakeExcept` fakes everything except the events you list:

```python
Event.fakeExcept([OrderCreated])
```

<a name="scoped-event-fakes"></a>
### Scoped Event Fakes

To fake events for only part of a test, wrap that part in a function and pass it to `fakeFor`. The fake is removed when the function returns, and `fakeFor` returns what the function returned:

```python
order = Event.fakeFor(lambda: Order.factory().create())

# Events are dispatched as normal from here on...
order.update({'status': 'paid'})
```

<a name="async"></a>
## Async

A listener may be `async def`. In async code, dispatch with `dispatchAsync`: async listeners are awaited, plain ones run on a worker thread, in the order they were registered:

```python
from venom import Event


class SendShipmentNotification:
    async def handle(this, event: OrderShipped):
        await Mail.to(event.order.email).sendAsync(Shipped(event.order))


await OrderShipped.dispatchAsync(order)
await Event.dispatchAsync(OrderShipped(order))
answer = await Event.untilAsync('order.checking', [order])
```

Returning `False` from a listener stops the rest, as with `dispatch`, and `Event.fake()` records async dispatches. `dispatchIfAsync`, `dispatchUnlessAsync` and the `eventAsync` helper from `venom.events` are there too.

`dispatch` still works with an async listener where no event loop is running, such as a console command or a queued job: it runs the listener to the end. Inside async code, `dispatch` raises an error that points at `dispatchAsync`, because waiting there would stall the event loop.

> [!NOTE]
> See [Async](/docs/{{version}}/async) for running Venom with async controllers.
