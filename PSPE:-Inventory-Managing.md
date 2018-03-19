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
We will use the following format to represent transactions:  
`[{slot, amountxOldItem, amountxNewItem}, {slot, ...}]`  
Budgets (surplus / deficit) are represented as follows:  
`surpluses: [{ItemKey -> [{slot, slotAmount, amount}]}, {ItemKey -> [{slot, ...}]}]`  
`deficits: [{ItemKey -> [{slot, slotAmount, amount}]}, {ItemKey -> [{slot, ...}]}]`

### Economics
To get frome these transactions to clicks it's imperative to know where the items come from and where they end up.  
Figuring this out is like playing economics 😄 We start by inserting the transactions one by one and putting them into deques.

#### Surplus & Deficit
In economics we can have surplus and deficit. We always want to pay deficit with our surplus.  
We define a surplus as follows:
> A surplus is a transaction that has more item in the beginning than in the end.

_Examples:_

`[{2, 20xGlass, 0xNULL}]`  
Here we had 20 Glass and the client wants it to be 0, so we have 20xGlass leftover as surplus.  
`[{2, 20xGlass, 5xGlass}]`  
Here we had 20 Glass and the client wants it to be 5. We have 15 in surplus.

A deficit is the opposite:
> A deficit is a transaction that has less item in the beginning than in the end.

_Examples:_

`[{2, 0xNULL, 20xGlass}]`  
Here we had 0 Glass and the client wants it to be 20, so we need to get 20 glass to here.  
`[{2, 5xGlass, 20xGlass}]`  
Here we had 5 Glass and the client wants it to be 20. We have 15 in deficit.  
In case of swapping we can even have a surplus and deficit in the same transaction:  
`[{2, 5xGlass, 10xSand}]`  
Here we have 5xGlass surplus and 10xSand deficit on the same slot or  
`Surplus[Glass->{2, 5, 5}]`

#### Figuring out surplus / deficit
First we check if the old item is the same type as the new item.  
If this is the case we can subtract the amount of both items from eachother.
Depending if the amount falls below 0 or not, we know whether we're dealing with a surplus or deficit.  
If this is not the case we can always* say that the oldItem is a surplus and the newItem is a deficit.

In the last case however we don't always want to deal with the surplus or deficit.  
It is for instance meaningless to add 0xNULL to either deficit or surplus.  

#### Cursor
We also don't want to add our cursor to the surplus, _the cursor is always surplus_, because before we do any kind of clicking we'd always start with what is already in our cursor.


For a simple left-click action we would excpect to see the following transactions:  
`[{5, 20xGlass, NULL}, {CURSOR, NULL, 20xGlass}]`  
However in POCKET inventory modes there is no cursor in PE, moving glass around would look like this:  
`[{8, NULL, 20xGlass}, {5, 20xGlass, NULL}]`  
In this case we want a left-click on 5 followed by a left-click on 8.


Everytime we receive a GodPacket we can get new surplus and deficit and everytime we try to pay out.  
Whenever the server sends an inventory update or the inventory is closed all surpluses and deficits are removed, the client will send us new ones.