# To send/receive data, RetrOS uses its own protocol: SLUP
SLUP (Serial Line Upload Protocol) was born when the `load` command got implemented: a way of storing some other data about the packet (size, for example) was needed. 

The protocol is very simple. It works like this
- **SIGNATURE** _(4 bytes)_: 0xD72A90B1.
- **PACKET SIZE** _(4 bytes)_: the size in bytes of sent data. If it's too small, connection may be truncated earlier.
- **PACKET DATA** _(n bytes)_: the data to be sent. It has to fit in `PACKET_SIZE` bytes. 

You can send and receive data via serial by connecting  to a server located in **localhost:4321** (if you run with current Makefile settings). 