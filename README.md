# Appchat

A small chat for the desktop: an example of an app made with [Oxy](https://github.com/mysbryce/oxy), in the [Blood](https://blood-lang.org/) language. The window is drawn natively, without a browser. The messages travel over a WebSocket, and the server keeps them in SQLite.

![The chat, with messages by three people. Your own are blue and on the right](chat.png)

- Everybody on the same server sees the same messages, and who else is there.
- Whoever comes in gets the last 100 messages.
- When the connection breaks, the app comes back by itself. A message that the server did not get is in the text field again.
- The list stays at the newest message, unless you scroll back to read.

> **This is an AI-driven project**, like Oxy itself. AI agents write the code, and a human maintainer directs the work.

## Try it

You need Windows, [Blood 0.0.23](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md) and the [`oxy` command](https://oxy.bloodpkgs.org/install).

```sh
git clone https://github.com/mysbryce/oxy-example-appchat
cd oxy-example-appchat
blood run server.main
```

The server is now at `ws://127.0.0.1:7878`. Open the app in a second terminal:

```sh
cd oxy-example-appchat/app
oxy dev
```

Write a name and press Enter. To talk to somebody, start `oxy dev` in one more terminal and choose another name.

The server also runs on Linux. The app does not yet, because of a [bug in Blood](https://github.com/anomalyco/blood/issues/229).

### With other computers

By default, only your own computer can reach the server. This opens it for the whole network:

```sh
blood run server.main 0.0.0.0:7878
```

The others then write the address of your computer into the app, such as `192.168.1.20:7878`.

> **Only do this in a network that you trust.** There are no passwords, so anybody who reaches the server can read everything and choose any free name. The messages are not encrypted either. For the internet, put the server behind a proxy with a certificate and a login, and use an address with `wss://`.

## How it works

| Folder | What it is |
|---|---|
| [`app`](app) | the Oxy app, with [the folders that every Oxy app has](https://oxy.bloodpkgs.org/structure) |
| [`app/state`](app/state) | what the app knows, the messages that can come, and `update`, which says what each one changes |
| [`app/view`](app/view) | what the window shows: the [door](app/view/door.blood), the [room](app/view/room.blood), and [how both look](app/view/app.style) |
| [`app/services`](app/services) | the connection to the server |
| [`app/tests`](app/tests) | the test that uses the real window |
| [`server`](server) | the program that everybody connects to |
| [`server/network`](server/network) | the sockets, and the frames of a WebSocket |
| [`server/chat`](server/chat) | who is here and what they said, and the SQLite file |
| [`wire`](wire) | the messages between the app and the server, which both use |

The connection runs in a thread of its own ([`connection.blood`](app/services/connection.blood)), so the window never waits for the network:

- `update` puts an `Order` into a channel, such as `Say("Hi")`, and the thread sends it to the server.
- What the server says becomes a message of the app with `oxy.send`, which any thread can call.

The server has one thread for everybody ([`serve.blood`](server/network/serve.blood)). [`client.blood`](server/network/client.blood) reads the frames of one connection, [`room.blood`](server/chat/room.blood) knows who is here and what they said, and [`store.blood`](server/chat/store.blood) has the three SQL statements. Neither `client.blood` nor `room.blood` touches a socket, so their tests need none.

A message is JSON, so other programs can take part: `{"Join":{"0":"Ann"}}` first, then `{"Say":{"0":"Hi"}}`. Web pages cannot, because the server refuses browsers. Otherwise any website that you visit could read along.

## Tests

```sh
cd app
oxy test
```

This runs the tests of all three folders. One of them starts a server, opens the real window, writes a message and presses Enter, as a person would.

## Make an installer

```sh
cd app
oxy build
```

The installer and a portable version are then in `app/release`. They are about 4 MB and 2 MB.

## License

[MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE-2.0), at your choice.
