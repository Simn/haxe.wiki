The new haxe interpreter target, called `eval`, that is now used for macros and `--interp` runs has debugging support built-in. This page describes the protocol used by the debugger so a tool author can implement a frontend for it.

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

### Switch current frame

Name: `frame`

Argument: `<frameId>` (integer id, the value of the field `id` in the `StackFrameInfo` object described above)

Result: `"ok"`

When *stop* happens, the debugger is always at frame `0`, so explicit switching to it is not necessary.

### Get variable scopes

Name: `scopes`

Argument: none

Result: array of `{id:Int, name:String}` objects describing non-empty variable scopes for the current frame.

### Get scope variables

Name: `vars_scope`

Argument: `<scopeId>` (the integer id of a variable scope within current frame, returned in the `id` field of the `scopes` request described above)

Result: array of variable info objects with the following structure:

```haxe
typedef VarInfo = {
	/** Variable/field name, for array elements or enum ctor arguments looks like `[0]` **/
	var name:String;
	/** Value type **/
	var type:String;
	/** Current value to display (structured child values are rendered with `...`) **/
	var value:String;
	/** True if this variable is structured, meaning that we can request "subvariables" (fields/elements) **/
	var structured:Bool;
	/** Access expression used to reference this variable.
	    For scope-level vars it's the same as name, for child vars it's an expression like `a.b[0].c[1]`.
	**/
	var access:String;
}
```

### Get inner variables

Name: `vars_inner`

Argument: `<accessPath>` (an expression pointing to a specific variable as returned in the `access` field of the `VarInfo` object described above.

Result: array of variable info objects with the structure described as the `VarInfo` object above.

### Set value

Name: `s`

Argument: `<accessPath> = <value>`, where `accessPath` is an expression poininng to a specific variable as returned in the `access` field of the `VarInfo` object described above, and `value` is a value expression supported by Haxe.

Result: a `VarInfo` object describing this variable after the successful change.

## Events

### Breakpoint stop

Name: `breakpoint_stop`

Result: none

### Exception stop

Name: `exception_stop`

Result: a `{text:String}` object describing the exception that caused the stop.
