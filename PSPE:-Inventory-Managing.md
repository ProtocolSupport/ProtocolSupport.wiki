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
Figuring this out is like playing economics 😄  
We start by inserting the transactions one by one and putting them into deques.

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
`surpluses:[Glass->[{2, 5, 5}]] deficits:[Sand->[{2, 0, 10}]]`

In both the surplus and deficit balances a slotAmount is also stored.
This slotAmount is used in telling the server how many of an item is still present at that position.

#### Figuring out surplus / deficit
First we check if the old item is the same type as the new item.  
If this is the case we can subtract the amount of both items from eachother.
Depending if the amount falls below 0 or not, we know whether we're dealing with a surplus or deficit.  
If this is not the case we can always* say that the oldItem is a surplus and the newItem is a deficit.

In the last case however we don't always want to deal with the surplus or deficit.  
It is for instance meaningless to add 0xNULL to either deficit or surplus.  

#### Cursor
We will eventually have to remap these deficits and surpluses to clicks. Whether PE uses the cursor or not, to simulate all actions on PC as accurately we can we need to use the cursor to move things. Therefore we always want to start by getting rid of what we have in our cursor and end up by regetting what we want in our cursor. For this reason we use the ArrayDequeMultiMap, which is sorted to have all surplus / deficit with the cursor on top and it is also the reason why we never specify a cursor surplus. _The cursor is always surplus_. If in the end of all kinds of remapping we have an itemstack (so deficit slotamount, not amount) leftover in the cursor we can assume it gets reused in the following transaction.

#### Crafting
For some dubious reason crafting (and anvil crafting) has its transactions split.
When expecting something like:  
`[{2, 5xGlass, 20xGlass}]`  
You get the following mess:  
`[{2, 5xGlass, 0xNULL}, {2, 0xNULL, 5xGLASS}]`  
For this reason we have rectify the surpluses or deficits to make a sensible transaction.  
If we are adding deficit, we have to match a surplus beloning to the slot and subtract the deficit from that.  
If we are adding surplus, we have to match a deficit beloning to the slot add add the surplus (adding surplus is effectively removing debt).  
Of course we could have more surplus or debt in the end in which case we need to readd the surplus or debt.

### Remapping
#### Simple Cases
For a simple left-click action we would excpect to see the following transactions:  
`[{5, 20xGlass, 0xNULL}, {CURSOR, 0xNULL, 20xGlass}]`  
In this case we want a left-click on 5.

However in POCKET inventory modes there is no cursor in PE, moving glass around would look like this:  
`[{8, 0xNULL, 20xGlass}, {5, 20xGlass, 0xNULL}]`  
In this case we want a left-click on 5 followed by a left-click on 8.

#### Special Cases
Because the cursor is our vessel we need to work deeply with the logics of its behaviour.
When we have a more complex transaction such as:  
`[{8, 20xGlass, 5xGlass}, {5, 0xNULL, 15xGlass}]`  
We will need a left-click on 8 to get the stack into our cursor, 
right-click 15 times on 5 and leftclick 8 again to put the remaining stack back.

When dealing with swapping items or crafting different click rules might apply.
In the worst of cases we even need a bit of cache to see what kind of situation we're in.  
When crafting for instance, we need to keep clicking the slot until we have enough in our cursor,
when swapping two items we need one left-click less.

#### Difficult Cases
The worst cases are nasty redistributes such as dragging actions.
In these cases a surplus has many deficts or a deficit has many surpluses to be paid from.
Dragging actions don't have to be so bad:  
`[{CURSOR, 18xWOOD, 0xNULL}, {0, 0xNULL, 9xWOOD}, {1, 0xNULL, 9xWOOD}]`  
In that situation we have:  
`surpluses:[WOOD->[{CURSOR, 18, 18}]] deficits:[WOOD->[{0, 0, 9}, {1, 0, 9}]]`  
So we right-click 9 times on slot 0 and suptract that from our surplus. One debt is paid.
When we come to the next debt we see that we have 9 left to pay and 9 left to give so we can
simple left-click on slot 2 and we're done.

Now consider the following case:  
`[{CURSOR, 19xWOOD, 1xWOOD}, {0, 0xNULL, 9xWOOD}, {1, 0xNULL, 9xWOOD}]`  
Our surplus / deficit cache will have:  
`surpluses:[WOOD->[{CURSOR, 19, 18}]] deficits:[WOOD->[{0, 0, 9}, {1, 0, 9}]]`  
We can see that the surplus / debts are the same as the privious example.  
However when we had 9 left to pay and 9 left to give the first time we now also have
9 left to give after paying the first debt, but there are still 10 items in the Cursor.
Based on the slotAmount we will have to decide to pay out using right-clicks and one item will be left
in our cursor at the end. Exactly how we wanted it.

#### Worst Cases
Unluckily we aren't done with transactions yet.
If the user descides to dragg on the following will happen and destoy our day:  
`[{0, 9xWOOD, 6xWOOD}, {1, 9xWOOD, 6xWOOD}, {3, 0xNULL, 6xWOOD}]` 
PE only sends changes and nothing changed in the cursor.
However we still have that one wood in there from the privious split and we want it to be there at the end!
This is one of the reasons we do not add cursor surplus but wrap it around from last missing deficit slotAmount.
This way we will have the following surpluses and deficits:  
`surpluses:[WOOD->[{CURSOR, 1, 1}, {0, 9, 3}, {1, 9, 3}]] deficits:[WOOD->[{2, 0, 6}]]`  
Here we see again why it is so important to have our list sorted by cursor.
If we start clicking other items before adressing the cursor everything goes wrong.  
Now we begin with the cursor, with a left-click on 2 we pay out our one wood and remove the surplus.
The next surplus is slot 0, we left-click it, right-click slot 2 3 times and left-click slot 0 again.
The next surplus is slot 1, we left-click it, right-click slot 2 2 times and hmm.  
Now we have one surplus too much.  
To solve this, if just one surplus left and that isn't the cursor and the cursor is empty already,
we redistribute that surplus to the cursor. 

#### Paying debt
Once we have all surplus and deficit cached and ready to go, 
we can start by matching up the surplus with the deficit.
To payout the cursor first and set it last we begin by cycling down (top to bottem) 
the surplus and cycling up (bottem to top) the deficit.  
We calculate the money to give to be most of our deficit, but not more than we have surplus.  
Onto the real stuff!

#### The real stuff
To pay we first need to get the surplus into the cursor.
We do this by left-clicking the stack, but not if the stack is:
* Already the cursor
* The deficit is to used in table
* The deficit is in cursor and already has a stack and is the crafting result.

The last two cases are special and are just here to spare us the first left-click.
Since we get the surplus from slot we know there are slotAmount surplus in there right now.

If the cursor is the deficit we've already transported it there with our first left-click.
It could be the case there was already some stack in the cursor from which we are compounding.
In that case (deficit has stack) we left click once more, because our first left-click actually
put the items back on the surplus slot. In this slot there is now the amount of surplus and deficit combined.  
Now we have the entire surplus stack inside the cursor, we want to pay back if we took more than our surplus was.
Richt-clicks on surplus (there is now 0 there) and keep incrementing until we only payed what surplus we had.

If the deficit is not the cursor and not used in crafting we have a normal case.
If we have need to pay as much money as the slotamount of the surplus, we can pay out by left-clicking.
Otherwise we need to right-click the number of times.
Unless... We're swapping the items. This happens in the first clause and nly if the deficit and last surplus in the deque have the same slot. In that case we want to lose the last left-click because we already did it with the first.

Now we can subtract the surplus and deficit sofar as we've paid them out (money).
The last click we have to perform is only when the surplus is not the cursor
the deficit wasn't the cursor but the surplus still has to have a stack.
In this case we need to put back the stack that is in our cursor rightnow on the empty surplus slot.

Last but not least we wrap around the stuff with the cursor I talked earlier about.

### Inventory Locking
Everytime we receive a GodPacket we can get new surplus and deficit and everytime we try to pay out.  
Whenever the server sends an inventory update or the inventory is closed all surpluses and deficits are removed, the client will send us new ones.