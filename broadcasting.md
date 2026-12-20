# Broadcasting

- [Introduction](#introduction)
- [Quickstart](#quickstart)
- [Server Side Installation](#server-side-installation)
    - [Configuration](#configuration)
    - [Drivers](#drivers)
- [Running the Websocket Server](#running-the-websocket-server)
    - [Running in Production](#running-in-production)
- [Client Side Installation](#client-side-installation)
- [Concept Overview](#concept-overview)
- [Defining Broadcast Events](#defining-broadcast-events)
    - [Broadcast Name](#broadcast-name)
    - [Broadcast Data](#broadcast-data)
    - [Broadcast Queue](#broadcast-queue)
    - [Broadcast Conditions](#broadcast-conditions)
- [Authorizing Channels](#authorizing-channels)
    - [Defining Authorization Callbacks](#defining-authorization-callbacks)
    - [Model Parameters](#model-parameters)
    - [Authentication Guards](#authentication-guards)
- [Broadcasting Events](#broadcasting-events)
    - [Only to Others](#only-to-others)
    - [Choosing the Connection](#choosing-the-connection)
- [Receiving Broadcasts](#receiving-broadcasts)
- [Presence Channels](#presence-channels)
    - [Authorizing Presence Channels](#authorizing-presence-channels)
    - [Joining Presence Channels](#joining-presence-channels)
    - [Client Events](#client-events)
- [Model Broadcasting](#model-broadcasting)
    - [Customizing the Event](#customizing-model-broadcasting-event-creation)
    - [Queues and Database Transactions](#model-broadcasting-and-the-queue)
    - [Broadcasting by Hand](#broadcasting-a-model-by-hand)
    - [Model Broadcasting Conventions](#model-broadcasting-conventions)
    - [Listening for Model Broadcasts](#listening-for-model-broadcasts)
- [Notifications](#notifications)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

Many web applications update a page while the user looks at it: an order changes status, a new
message arrives, a teammate starts typing. Polling the server for changes is wasteful. Broadcasting
lets the server push the change to the browser over a websocket connection the moment it happens.

You broadcast the same events your application already dispatches. Mark an event `ShouldBroadcast`,
say which channels it goes out on, and Venom sends it to every browser listening on those channels.
In the browser, Laravel Echo subscribes to the channels and calls your JavaScript when an event
arrives.

Venom ships its own websocket server, started with `venom broadcast:serve`. It speaks the Pusher
protocol, the same one Laravel Reverb speaks, so Laravel Echo and `pusher-js` connect to it as they
are. You can also send broadcasts to [Pusher Channels](https://pusher.com/channels) instead.

Everything on this page is imported from `venom`.

<a name="quickstart"></a>
## Quickstart

```shell
venom install:broadcasting
venom broadcast:serve
```

The first command writes `config/broadcasting.py`, `routes/channels.py` and the broadcasting keys in
`.env`. The second starts the websocket server on port 8080. Then define an event:

```python
from venom import Dispatchable, PrivateChannel, ShouldBroadcast


class OrderShipmentStatusUpdated(Dispatchable, ShouldBroadcast):
    def __init__(this, order):
        this.order = order

    def broadcastOn(this):
        return [PrivateChannel(f'orders.{this.order.id}')]
```

Say who may listen, in `routes/channels.py`:

```python
from venom import Broadcast
from app.Models import Order

Broadcast.channel('orders.{orderId}', lambda user, orderId: user.id == Order.findOrFail(orderId).user_id)
```

Dispatch it as you would any event:

```python
OrderShipmentStatusUpdated.dispatch(order)
```

And listen in the browser:

```js
Echo.private(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order);
    });
```

<a name="server-side-installation"></a>
## Server Side Installation

Run the install command once per project:

```shell
venom install:broadcasting
```

It creates two files and fills in `.env`:

| File | What it holds |
| --- | --- |
| `config/broadcasting.py` | The default connection and every connection's settings |
| `routes/channels.py` | Who may listen on each private and presence channel |
| `.env` | `BROADCAST_CONNECTION=venom` and a new app id, key and secret |

The command never overwrites a file you already have, and never replaces a key already in `.env`.
Pass `--force` to write the two files again.

<a name="configuration"></a>
### Configuration

`config/broadcasting.py` names the default connection and lists the connections:

```python
config = {
    'default': env('BROADCAST_CONNECTION', 'null'),

    'connections': {
        'venom': {
            'driver': 'venom',
            'app_id': env('BROADCAST_APP_ID'),
            'key': env('BROADCAST_APP_KEY'),
            'secret': env('BROADCAST_APP_SECRET'),
            'options': {
                'host': env('BROADCAST_HOST', '127.0.0.1'),
                'port': env('BROADCAST_PORT', 8080),
                'scheme': env('BROADCAST_SCHEME', 'http'),
                'allowed_origins': ['*'],
            },
        },
        # pusher, log and null follow
    },
}
```

The `key` is public: the browser sends it when it connects. The `secret` never leaves the server.
It signs every broadcast your application sends and every private channel subscription it allows.

`allowed_origins` limits which sites may open a websocket. In production, list your own host names,
such as `['example.com', 'www.example.com']`.

<a name="drivers"></a>
### Drivers

| Driver | What it does |
| --- | --- |
| `venom` | Sends to Venom's websocket server, `venom broadcast:serve` |
| `pusher` | Sends to Pusher Channels, with `PUSHER_APP_ID`, `PUSHER_APP_KEY`, `PUSHER_APP_SECRET` and `PUSHER_APP_CLUSTER` |
| `log` | Writes each broadcast to the log, for development without a websocket server |
| `null` | Sends nothing |

The `reverb` driver name is accepted as another name for `venom`, so a configuration copied from a
Laravel application works. A custom driver is registered with `Broadcast.extend`:

```python
Broadcast.extend('ably', lambda config: AblyBroadcaster(config))
```

The class needs one method, `broadcast(channels, event, payload, socketId=None)`.

<a name="running-the-websocket-server"></a>
## Running the Websocket Server

```shell
venom broadcast:serve
```

The server reads the app id, key and secret from the `venom` connection and listens on
`0.0.0.0:8080`. Change the address with `--host` and `--port`:

```shell
venom broadcast:serve --host=127.0.0.1 --port=6001
```

Your application sends each broadcast to the server over HTTP, signed with the secret, so any number
of application workers and queue workers can broadcast through one server. Browsers connect to
`ws://host:8080/app/{key}`.

The server keeps every connection in memory. Run one server per application. `GET /up` answers
`OK` for health checks.

<a name="running-in-production"></a>
### Running in Production

Keep the server running with your process manager, as you do `venom queue:work`. A Supervisor
program:

```ini
[program:venom-broadcast]
command=/srv/app/.venv/bin/venom broadcast:serve --host=127.0.0.1 --port=8080
directory=/srv/app
autostart=true
autorestart=true
stdout_logfile=/srv/app/storage/logs/broadcast.log
```

Put nginx in front of it so browsers connect over `wss://` on your own domain:

```nginx
location /app/ {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 120s;
}
```

The application itself can keep sending to `127.0.0.1:8080`. Only the browsers go through nginx.

<a name="client-side-installation"></a>
## Client Side Installation

Install Laravel Echo and the Pusher client:

```shell
npm install --save-dev laravel-echo pusher-js
```

Then create the Echo instance, in `resources/js/echo.js` or wherever your JavaScript starts:

```js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: 'your BROADCAST_APP_KEY',
    wsHost: window.location.hostname,
    wsPort: 8080,
    wssPort: 443,
    forceTLS: false,
    enabledTransports: ['ws', 'wss'],
    namespace: false,
});
```

`namespace: false` matters. Laravel names events after their PHP class, `App\Events\OrderShipped`,
and Echo adds that prefix for you. Venom names an event after its class, `OrderShipped`, so Echo must
not add a prefix.

For private and presence channels, Echo asks your application for permission at
`POST /broadcasting/auth`. Venom registers that route when `routes/channels.py` exists. It sits in
the `web` middleware group, so the browser's session cookie identifies the user, and the request
needs the CSRF token. Echo reads it from a meta tag in your layout:

```fang
<meta name="csrf-token" content="{{ csrf_token() }}">
```

To use Pusher Channels instead, set `broadcaster: 'pusher'`, your Pusher key and `cluster`, and drop
the host and port settings.

<a name="concept-overview"></a>
## Concept Overview

Events go out on channels. There are three kinds:

| Class | Name on the wire | Who may listen |
| --- | --- | --- |
| `Channel('news')` | `news` | Anyone |
| `PrivateChannel('orders.1')` | `private-orders.1` | Users your callback in `routes/channels.py` allows |
| `PresenceChannel('chat.1')` | `presence-chat.1` | The same, and each listener sees who else is there |

When a browser subscribes to a private channel, Echo asks `/broadcasting/auth` first. Venom finds the
matching pattern in `routes/channels.py`, runs its callback with the signed-in user, and if the
callback says yes, signs the subscription with the secret. The websocket server checks the signature
before it lets the browser in, so a browser cannot listen on a channel your application did not
allow.

<a name="defining-broadcast-events"></a>
## Defining Broadcast Events

An event broadcasts when it implements `ShouldBroadcast` and has a `broadcastOn` method returning a
channel or a list of channels:

```python
from venom import Channel, Dispatchable, PrivateChannel, ShouldBroadcast


class ServerCreated(Dispatchable, ShouldBroadcast):
    def __init__(this, user, server):
        this.user = user
        this.server = server

    def broadcastOn(this):
        return [PrivateChannel(f'user.{this.user.id}'), Channel('servers')]
```

Dispatch the event and it is broadcast, after its listeners are called:

```python
ServerCreated.dispatch(user, server)
```

<a name="broadcast-name"></a>
### Broadcast Name

The event goes out under its class name, `ServerCreated`. Give it another name with `broadcastAs`:

```python
def broadcastAs(this):
    return 'server.created'
```

<a name="broadcast-data"></a>
### Broadcast Data

The event's public attributes are sent as JSON. Attributes whose names start with an underscore are
left out. A model becomes its `toArray()`, and a date becomes an ISO 8601 string:

```json
{"user": {"id": 1, "name": "Ada"}, "server": {"id": 7, "name": "web-1"}}
```

To send something else, return it from `broadcastWith`:

```python
def broadcastWith(this):
    return {'id': this.server.id, 'name': this.server.name}
```

<a name="broadcast-queue"></a>
### Broadcast Queue

A `ShouldBroadcast` event is broadcast by a job on the queue, so a slow websocket server never slows
down the request. With the `sync` queue the job runs at once. Choose the queue with `broadcastQueue`
and the queue connection with `connection`:

```python
class ServerCreated(Dispatchable, ShouldBroadcast):
    connection = 'redis'
    broadcastQueue = 'broadcasts'
```

To skip the queue, implement `ShouldBroadcastNow` instead:

```python
from venom import ShouldBroadcastNow


class ServerCreated(Dispatchable, ShouldBroadcastNow):
    ...
```

<a name="broadcast-conditions"></a>
### Broadcast Conditions

Return `False` from `broadcastWhen` to skip the broadcast:

```python
def broadcastWhen(this):
    return this.order.value > 100
```

<a name="authorizing-channels"></a>
## Authorizing Channels

<a name="defining-authorization-callbacks"></a>
### Defining Authorization Callbacks

`routes/channels.py` holds one `Broadcast.channel` call per channel pattern. The callback receives
the signed-in user, then each part of the channel name in braces. Return `True` to let the user
listen:

```python
from venom import Broadcast
from app.Models import Order

Broadcast.channel('orders.{orderId}', lambda user, orderId: user.id == Order.findOrFail(orderId).user_id)
```

Write the prefix-free name: the pattern `orders.{orderId}` covers `private-orders.7` and
`presence-orders.7`. A guest gets a 403, and so does a channel no pattern matches.

`venom route:list` shows the `POST /broadcasting/auth` route.

<a name="model-parameters"></a>
### Model Parameters

Type hint a parameter with a model and the callback receives the model, looked up by its key. A
missing model refuses the subscription:

```python
from app.Models import Order


def canListen(user, order: Order):
    return user.id == order.user_id


Broadcast.channel('orders.{order}', canListen)
```

<a name="authentication-guards"></a>
### Authentication Guards

The callback receives the user of the default guard. Name other guards to try them in order:

```python
Broadcast.channel('channel', lambda user: True, guards=['web', 'admin'])
```

<a name="broadcasting-events"></a>
## Broadcasting Events

Dispatching a `ShouldBroadcast` event runs its listeners and broadcasts it. To broadcast it without
running the listeners, use the `broadcast` helper or the event's own `broadcast` method:

```python
from venom import broadcast

broadcast(OrderShipmentStatusUpdated(order))

OrderShipmentStatusUpdated.broadcast(order)
```

```python async
from venom import broadcastAsync

await broadcastAsync(OrderShipmentStatusUpdated(order))

await OrderShipmentStatusUpdated.broadcastAsync(order)
```

<a name="only-to-others"></a>
### Only to Others

When a user adds a task, the page that added it already shows it. If the broadcast came back to that
page, the task would show twice. `toOthers()` leaves out the browser that made the request:

```python
broadcast(TaskCreated(task)).toOthers()
```

```python async
await broadcastAsync(TaskCreated(task)).toOthers()
```

Echo sends its socket id in an `X-Socket-ID` header with every request made through axios, and
`toOthers()` reads it. Inside the event, `this.dontBroadcastToCurrentUser()` does the same when the
event uses the `InteractsWithSockets` mixin.

<a name="choosing-the-connection"></a>
### Choosing the Connection

```python
broadcast(OrderShipmentStatusUpdated(order)).via('pusher')
```

```python async
await broadcastAsync(OrderShipmentStatusUpdated(order)).via('pusher')
```

Or set `broadcastConnection = 'pusher'` on the event class.

<a name="receiving-broadcasts"></a>
## Receiving Broadcasts

```js
Echo.channel('servers')
    .listen('ServerCreated', (e) => {
        console.log(e.server.name);
    });

Echo.private(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => { /* ... */ })
    .listen('OrderCancelled', (e) => { /* ... */ });
```

An event renamed with `broadcastAs` is listened for with a leading dot, `.listen('.server.created')`.
Stop listening with `stopListening('ServerCreated')`, and leave a channel with
`Echo.leave('orders.7')`.

<a name="presence-channels"></a>
## Presence Channels

A presence channel is a private channel that also tells each listener who else is listening: the
people in a chat room, or the teammates looking at the same document.

<a name="authorizing-presence-channels"></a>
### Authorizing Presence Channels

The callback returns a dict about the user instead of `True`. Every listener receives it:

```python
Broadcast.channel('chat.{roomId}', lambda user, roomId: {'id': user.id, 'name': user.name} if user.canJoinRoom(roomId) else False)
```

<a name="joining-presence-channels"></a>
### Joining Presence Channels

```js
Echo.join(`chat.${roomId}`)
    .here((users) => {
        // everyone on the channel, you included
    })
    .joining((user) => {
        console.log(user.name);
    })
    .leaving((user) => {
        console.log(user.name);
    });
```

A user with two tabs open counts once. `leaving` fires when their last tab leaves.

Events are broadcast on presence channels like any other:

```python
def broadcastOn(this):
    return PresenceChannel(f'chat.{this.message.room_id}')
```

<a name="client-events"></a>
### Client Events

A browser can send an event straight to the other browsers on a private or presence channel, without
a trip through your application. "Is typing" indicators are the usual case:

```js
Echo.private(`chat.${roomId}`).whisper('typing', { name: user.name });

Echo.private(`chat.${roomId}`).listenForWhisper('typing', (e) => {
    console.log(`${e.name} is typing`);
});
```

The server refuses client events on public channels.

<a name="model-broadcasting"></a>
## Model Broadcasting

> [!WARNING]
> Before reading about model broadcasting, get to know broadcast events, channels and how a channel is authorized, all described above.

It is common to broadcast an event when a [VenomORM model](/docs/{{version}}/venomorm) is created, updated or deleted. You could write an event class for each of those, but a model whose only news is its own state can announce it by itself.

Add the `BroadcastsEvents` mixin to the model, after `Model`, and define a `broadcastOn` method that returns the channels the model's events go out on:

```python
from venom import BroadcastsEvents
from venomorm import Model

from app.Models.User import User


class Post(Model, BroadcastsEvents):
    def user(this):
        return this.belongsTo(User)

    def broadcastOn(this, event):
        return [this, this.user]
```

From then on the model broadcasts when a row is created, updated, deleted, trashed or restored. The `event` argument is what happened, as one of the strings `created`, `updated`, `deleted`, `trashed` and `restored`. The last two are broadcast only by a model that uses [soft deletes](/docs/{{version}}/venomorm#soft-deleting).

Return no channels to keep an event to yourself. This model broadcasts everything except its deletion:

```python
def broadcastOn(this, event):
    if event == 'deleted':
        return []

    return [this, this.user]
```

A model that does not define `broadcastOn` broadcasts on its own private channel.

> [!NOTE]
> A model broadcast is muted with the model's other events: nothing goes out for `saveQuietly()` or inside `Model.withoutEvents(...)`. A change made by a query, such as `Post.where(...).update({...})`, loads no model and broadcasts nothing.

<a name="customizing-model-broadcasting-event-creation"></a>
### Customizing the Event

The event a model broadcasts is a `BroadcastableModelEventOccurred`, made by the model's `newBroadcastableModelEvent` method. Override it to change the event before it goes out. This model leaves out the browser that made the change, as [`toOthers()`](#only-to-others) does:

```python
class Post(Model, BroadcastsEvents):
    def newBroadcastableModelEvent(this, event):
        return super().newBroadcastableModelEvent(event).dontBroadcastToCurrentUser()
```

<a name="model-broadcasting-and-the-queue"></a>
### Queues and Database Transactions

Like every `ShouldBroadcast` event, a model broadcast is sent by a job on the queue. Name the queue connection and the queue on the model:

```python
class Post(Model, BroadcastsEvents):
    broadcastConnection = 'redis'
    broadcastQueue = 'broadcasts'
```

The `deleted` broadcast of a model without soft deletes skips the queue, since its row is gone by the time a worker would run.

When a model changes inside a [database transaction](/docs/{{version}}/database#database-transactions), its broadcast waits for the commit, so a browser never hears about a change that was rolled back. A rollback drops the broadcast. Outside a transaction it goes out at once. To broadcast without waiting, set `broadcastAfterCommit` to `False`:

```python
class Post(Model, BroadcastsEvents):
    broadcastAfterCommit = False
```

> [!NOTE]
> Laravel leaves `broadcastAfterCommit` off unless you turn it on. Venom turns it on, because a broadcast about a row that was never committed is almost never what you want.

<a name="broadcasting-a-model-by-hand"></a>
### Broadcasting by Hand

Each event has a method that broadcasts it on demand: `broadcastCreated`, `broadcastUpdated`, `broadcastDeleted`, `broadcastTrashed` and `broadcastRestored`. Each accepts channels to use in place of the ones `broadcastOn` returns, and returns the pending broadcast, so `toOthers()` works:

```python
from venom import Channel

post.broadcastUpdated()

post.broadcastUpdated(Channel('feed')).toOthers()
```

To change models without broadcasting, run the work inside `withoutBroadcasting`:

```python
from venom import BroadcastsEvents

BroadcastsEvents.withoutBroadcasting(lambda: Post.where('draft', True).get().each(lambda post: post.delete()))
```

<a name="model-broadcasting-conventions"></a>
### Model Broadcasting Conventions

<a name="model-broadcasting-channel-conventions"></a>
#### Channel Conventions

The `broadcastOn` method above returns models, not channels. A model in the list stands for its own private channel, named after the model's module and its key. A `Post` in `app/Models/Post.py` with an `id` of `1` broadcasts on `private-app.Models.Post.1`, the convention [broadcast notifications](#notifications) already follow. You can mix models and `Channel`, `PrivateChannel` or `PresenceChannel` instances in the list, and a relationship that is empty (`None`) is left out.

> [!NOTE]
> Laravel writes this name as `App.Models.Post.1`, after the PHP namespace. In Venom it is the Python module path, so it starts with a lowercase `app`.

`broadcastChannel` returns a row's channel name, and a channel accepts a model in place of a name:

```python
from venom import PrivateChannel

post.broadcastChannel()        # 'app.Models.Post.1'

PrivateChannel(post)           # the channel 'private-app.Models.Post.1'
```

A private channel has to be authorized in `routes/channels.py`. Pass the model class to `Broadcast.channel` and Venom writes the pattern, `app.Models.Post.{post}`, and hands your callback the row the browser asked for. A row that does not exist is refused:

```python
from venom import Broadcast

from app.Models.Post import Post

Broadcast.channel(Post, lambda user, post: user.id == post.user_id)
```

`post.broadcastChannelRoute()` returns that pattern, if you would sooner write it out yourself.

<a name="model-broadcasting-event-conventions"></a>
#### Event Conventions

A model broadcast has no event class in `app/Events`, so its name and payload follow a convention. The name is the model's class name and what happened to it: updating a `Post` broadcasts `PostUpdated`, deleting it `PostDeleted`. The payload is the model under the `model` key:

```json
{
    "model": {
        "id": 1,
        "title": "My first post"
    }
}
```

Define `broadcastAs` and `broadcastWith` on the model to choose your own. Both receive the event, and returning `None` keeps the convention for that event:

```python
class Post(Model, BroadcastsEvents):
    def broadcastAs(this, event):
        return 'post.created' if event == 'created' else None

    def broadcastWith(this, event):
        if event == 'created':
            return {'title': this.title}

        return None
```

<a name="listening-for-model-broadcasts"></a>
### Listening for Model Broadcasts

Listen on the model's private channel with Echo, under the event's conventional name. The model arrives under the `model` key:

```js
Echo.private(`app.Models.Post.${postId}`)
    .listen('PostUpdated', (e) => {
        console.log(e.model);
    });
```

<a name="notifications"></a>
## Notifications

A notification whose `via` includes `'broadcast'` goes out on the notifiable's private channel. For
the `User` model in `app/Models/User.py` that is `private-app.Models.User.{id}`, and the
`routes/channels.py` that `install:broadcasting` writes already allows each user onto their own
channel. Listen with Echo's `notification` method:

```js
Echo.private(`app.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type);
    });
```

The payload is `toBroadcast` (or `toArray`), plus the notification's `id` and `type`. To use another
channel, define `receivesBroadcastNotificationsOn` on the model:

```python
def receivesBroadcastNotificationsOn(this, notification):
    return f'users.{this.id}'
```

See [broadcast notifications](/docs/{{version}}/notifications#broadcast-notifications).

<a name="testing"></a>
## Testing

`Broadcast.fake()` records broadcasts instead of sending them:

```python
from venom import Broadcast, PrivateChannel


def test_shipping_an_order_broadcasts_its_status(this):
    fake = Broadcast.fake()

    this.post(f'/orders/{order.id}/ship')

    fake.assertBroadcasted(OrderShipmentStatusUpdated)
    fake.assertBroadcastedOn(PrivateChannel(f'orders.{order.id}'))
    Broadcast.restore()
```

| Method | Asserts |
| --- | --- |
| `assertBroadcasted(Event)` | The event was broadcast |
| `assertBroadcasted(Event, 2)` | It was broadcast exactly twice |
| `assertBroadcasted(Event, lambda sent: sent['payload']['id'] == 7)` | A broadcast matching the callback was sent |
| `assertNotBroadcasted(Event)` | The event was not broadcast |
| `assertBroadcastedOn(channel, Event=None)` | Something, or that event, went out on the channel |
| `assertNothingBroadcasted()` | Nothing was broadcast |

While faked, `ShouldBroadcast` events are recorded at once instead of being pushed to the queue.

[Model broadcasts](#model-broadcasting) are recorded the same way, under their conventional names, and a channel assertion accepts a model:

```python
fake = Broadcast.fake()

post = Post.create({'title': 'My first post'})

fake.assertBroadcasted('PostCreated')
fake.assertBroadcastedOn(PrivateChannel(post), 'PostCreated')
```
