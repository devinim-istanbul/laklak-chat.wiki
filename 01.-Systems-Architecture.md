Let's talk about the systems architecture of `laklak` first.

The initial design of `laklak` contains five main components:

- Client: The app that is responsible with presenting a UI for the user to interact with in order to send and receive messages. This will initially contain both the UI and the actual libraries that contain the business logic, but we can decouple this later if we ever need to.
- Chat server: What this repository contains. This will be responsible with both relaying messages between clients and other parties in the ecosystem, and when requested, all messages sent to a user after a certain point in time.
- Authentication server: The server responsible with authenticating and authorizing users upon login. The chat server may also use this server to authenticate incoming messages and connection requests. Other login-related stuff like registration, password resets, password reminders, profiles etc. can live here for the time being.
- Relayer: The background worker responsible with persisting each message in a database and relaying them to appropriate queues (see [Message Queues)(#message-queues) for more info)
- Message Queue: The communication medium between servers and workers. We'll most likely use RabbitMQ for this purpose.
- Database: The place where we store messages forever. We're currently evaluating Postgres, Cassandra, and Riak.
