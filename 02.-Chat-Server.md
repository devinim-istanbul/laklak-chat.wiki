[![Whats-App-Image-2018-10-18-at-11-11-18.jpg](https://i.postimg.cc/Y0vxfj63/Whats-App-Image-2018-10-18-at-11-11-18.jpg)](https://postimg.cc/64NRBW12)

The chat server will accept connections through TCP sockets, and relay them to individual actors created for each active user session. Any message sent by the client, or to be sent to the client will pass through this actor, which will send or receive messages through the message queue.

## Message Queues
Each client-connected actor for a user will listen on three different queues:

- User-specific (`user`): Direct messages to a user will always pass through this queue. This will act as a fanout queue, meaning that it will send a copy of each message to every listeners. We'll also use this queues to send delivery notifications
- Group-specific (`group`): Messages sent to a group will always pass through this queue. Like `user`, this will also be a fanout queue
- Broadcast/System-wide (`group`): We might want to send a message to every client on the planet, so we'll create this queue beforehand. This will also be a fanout queue

To send messages, however, the actors will use the `incoming` queue. A cloud of `relayer` instances will be listening on this queue, persisting each message first, and then sending them to individual queues (`user` or `group`). Client-connected actors will in turn receive these messages from the queue and send them to clients through the open TCP socket.

And that's how we'll achieve a completely event-driven system.

## Example Flow
The image above illustrates the `A sends "Hello" to B` scenario. The steps in the image are explained below:

- `1` User A sends a message to B from their client #1 (let's say iOS). This messages passes through the open TCP socket over to the chat server
- `2` The chat server's client-connected actor #1 (connected only to client#1, listening on queues `user-a`, `broadcast`) receives this message and sends it to the `incoming` queue
- `3` One of the active relayers receives this message...
- `4` ...persists it on the DB
- `5` ...and sends it to the `user-B` queue
- `5B` ...it also sends a delivery notification (containing both the message and the recipient) to `user-A`
- `6` User B's client-connected actor #3 (connected only to B's client#1, listening on queues `user-B` and `broadcast`) receives the message from `user-B`, and sends it to B's client#1
- `6B and 6C` User A's client connected actors actor#1 and actor#2 receives the delivery notification from `user-A` and sends it to the clients connected to them