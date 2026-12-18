# Ft_irc

A C++ IRC server for the 42 Network. It uses sockets and `poll` to
handle connected clients, dispatch commands, and maintain channel
membership, roles and messages.

## Run locally

Use Make and a C++ compiler with support for the project Makefile.

```sh
make
./ircserv 6667 local-demo-password
```

On the same machine, connect an IRC client to port 6667 with the sample
password. Choose a nickname and username, then join `#demo`. From a
second client, join the same channel and send a message to confirm
delivery. Use a disposable local network for development.

[`Server.cpp`](Server.cpp) coordinates sockets and polling,
[`Command.cpp`](Command.cpp) routes commands, and
[`Client.cpp`](Client.cpp) and [`Channel.cpp`](Channel.cpp) represent
connection and channel state. Keeping that state consistent across join,
part, mode and disconnect events is the central implementation problem.
