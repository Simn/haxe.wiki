The new haxe interpreter target, called `eval`, that is now used for macros and `--interp` runs has debugger support built-in. This page describes the protocol used by the debugger so a tool author can implement a frontend for it.

## Connection

Debugger interacts with the frontend by connecting to a TCP port supplied through a compiler define flag `eval-debugger`. The value format for the flag is `<host>:<port>` (for example, `haxe build.hxml -D eval-debugger=127.0.0.1:6666`). The frontend must open a listening socket at this address, launch haxe with specified arguments and wait for eval debugger to connect. After connection is established, a two-way message exchange between debugger and frontend is active.

## Packet format

Frontend and debugger send and receive messages to each other using the following simple packet format: `<len><body>`, where `<len>` is the length of the following `<body>`, encoded as *16-bit little-endian unsigned integer*. The format of the `<body>` depends on the type of the message, which are described below.
