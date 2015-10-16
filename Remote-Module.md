The remote module allows you to controll compatible Locomotives (from Railcraft) in a range of 4 blocks.
Simply right-click the item on the locomotive to install the module.

The module reacts on network messages. In the standart configuration it listen on port 2 and response on port 1 with a broadcast.

Remote modules also react on private messages to their address. To get the address right-click
with a Remote Module Analyzer on a Cart/Locomotive with a Remote Module.
(Shift right-click to copy the address)

Example call:
`modem.broadcast(2, "<command>", <arg1>, <arg2>, ...)`

### Standard functions:
`doc([function name or "-t":sting]):string`   Returns:
*  The documentation of the given command
*  A serialized table with all commands
*  (if arg1 is "-t") A compressed serialized table with all commands (no '\n' or space)

`response_port([port:number]):number` sets the response port and returns the new port. -1 to response on the same port as the last recieved message

`command_port([port:number]):number` sets the command port and returns the new port. -1 to accept all ports

`response_broadcast([value:boolean]):boolean` if the value is true it will respond with private messages.