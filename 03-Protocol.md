Since we'll be using raw TCP sockets, we need to implement our own way of interpreting messages. This includes reading an unknown number of bytes into memory, parsing them, and (hopefully) creating something meaningful out of them. This flow can be abused easily, so we'll add some security measures, including timeouts between individual bytes, length limits, and delimiters.

## Messages
Sent by either a client or server, a `Message` can have an arbitrary number of arguments with various types. Below is a list of all messages `laklak` can handle:

| Command | Name | Arguments | Description |
|-----|------|-----------|-------------|
| `PING` | Ping | - | Good old ping message. Expected response: `PONG` |
| `PONG` | Pong | - | Good old pong message. Expected response: `PING` |

## Message Codec
Messages are delimited by `\n`, and their arguments are delimited by `|`. As such, a message can have the following format:

```<command>[|<argument1: type1>|<argument2: type2>|...]\n```

### Examples
- `PING\n`
- `PONG\n`

## Message Interpreter
The message interpreter will accept incoming bytes from a stream, and turn them into meaningful messages. Since we'll never know how many messages we'll interpret, the output of our interpreter will also be a stream. As such, our interpreter will have the following method signature: `fn interpret(stream: Stream<u8>) -> Stream<Message>`

The most common way of implementing an interpreter of this sort with failsafe measures we talked about, is to implement a state machine.

This state machine will hold two buffers, one for the command (length: `4`), and another for the remainder of the message (length: `65535`). For each incoming byte, it'll change its state to either `reading command` or `reading argument(command, n)`.

- It'll keep a timer which gets reset on each byte, and causes the interpreter to discard the message and emit an error if it reaches its timeout
- While reading the command
    - If it receives a `\n`, it'll attempt to emit its command. This implies that the command is expected to be self-contained (a.k.a. parameterless)
    - If it receives a `|`, it'll attempt to begin reading argument. This implies that the command is expected to be parameterized
    - If it receives another character, it'll discard the first character in its buffer, and push the current character on top of it
- While reading arguments
    - If it reaches the 65536th character, it'll discard all buffers and return to the `reading command` state
    - If it receives a `|`, it'll attempt to materialize the latest argument and push it to the list of arguments
    - If it receives a `\n`, it'll attempt to execute the command with the list of arguments it has accepted
    - If it receives a valid character in terms of argument length and type, it'll push it to the current argument buffer
    - If it receives an invalid character, it'll discard all buffers and return to the `reading command` state
