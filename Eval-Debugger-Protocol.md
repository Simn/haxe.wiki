The new haxe interpreter target, called `eval`, that is now used for macros and `--interp` runs has debugger support built-in. This page describes the protocol used by the debugger so a tool author can implement a frontend for it.

## Connection

Debugger interacts with the frontend by connecting to a TCP port supplied through a compiler define flag `eval-debugger`. The value format for the flag is `<host>:<port>` (for example, `haxe build.hxml -D eval-debugger=127.0.0.1:6666`). The frontend must open a listening socket at this address, launch haxe with specified arguments and wait for eval debugger to connect. After connection is established, a two-way message exchange between debugger and frontend is active.

## Packet format

Frontend and debugger send and receive messages to each other using the following simple packet format: `<len><body>`, where `<len>` is the length of the following `<body>`, encoded as *16-bit little-endian unsigned integer*. The format of the `<body>` depends on the type of the message, which are described below.

## Message types

There are three types of message:

 * command - sent from the frontend to the debugger in a format `<cmd> <arg>`, where `<cmd>` is one of the commands supported by the debugger, and `<arg>` is the argument for that command. Argument format depends on the command and can be missing when command supports no arguments.
 * result - a response to a command, sent from the debugger to the frontend immediately in response to command execution. Encoded in JSON object with one of the following fields:
   * `result` - present when command is successful. the value of this field depends on the command
   * `error` - present when command failed. the value of this field is a string containing the error message
 * event - sent from the debugger to the frontend in case of event that happened in the debugger, such as "breakpoint stop". Encoded in a JSON object with a mandatory `event` field, which value is a string containing event name, and optional `result` field, containing additional data about the event. The presense and value of the `result` field depends on the event.

## Commands

### Set breakpoint

Name: `b`

Argument: `<path>:<line>` OR `<path>:<line>:<column>`, where `<path>` is the file path, `<line>` is 1-based line number, `<column>` is 0-based optional column number. If `:<column>` is omitted, the interpreter will stop at any expression on given line.

Result: breakpoint id (integer)

### Delete breakpoint

Name: `d`

Argument: `<id>` (breakpoint id returned by the "set breakpoint" command).

Result: `"ok"`

### Continue

Name: `c`

Argument: none

Result: `"ok"`

### Step over (next)

Name: `n`

Argument: none

Result: `"ok"`

### Step in

Name: `s`

Argument: none

Result: `"ok"`

### Step out

Name: `f`

Argument: none

Result: `"ok"`

### Get stacktrace

Name: `w`

Argument: none

Result: array of stack frame information objects with the following structure:

```haxe
typedef StackFrameInfo = {
	var id:Int;
	var name:String;
	var source:String;
	var line:Int;
	var column:Int;
	var endLine:Int;
	var endColumn:Int;
	var artificial:Bool;
}
```

## Switch current frame

Name: `frame`

Argument: `<frameId>` (integer id, the value of the field `id` in the `StackFrameInfo` object described above)

Result: `"ok"`

When *stop* happens, the debugger is always at frame `0`, so explicit switching to it is not necessary.

## Events

