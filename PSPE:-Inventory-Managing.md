# Introduction
In here is documented why we do inventory mapping the way we do it.  
_For decoding see [PSPE: GodPacket](https://github.com/ProtocolSupport/ProtocolSupport/wiki/PSPE:-GodPacket)_  

Using inventory transactions, encoded in the GodPacket, the PE client tries to tell us what it is doing.
It does so by sending us what updated in its inventory. There are three things we can use:

| Variable | Meaning |
| -------- | ------- |
| slot     | The slot. |
| oldItem  | The item that's in the slot. |
| newItem  | The item the client wants in the slot. |

For each and every action there is no logical order, no action (there's an action field but it contains no useful information) and they can be split between packets, or all be send in one big GodPacket.  
While it would be easy to simply let the client set slots on the server (and even do a bit of rudimentary checking if the item was inside the player's inventory), we cannot do that as the Java version sends clicks and its inventory is practically entirely handled on the server.

The only bright light at the end of the tunnel is that we theoretically have enough information to remap it to the PC's clicks.

------
# Handling

TODO: write