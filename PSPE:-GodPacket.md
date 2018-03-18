# Introduction
First of all, I can't thanks dktapps enough, he tought me most of this.  
So.. The inventorytransaction packet..  
It handles:

* Clicking blocks
* Clicking / attacking mobs
* Using items
* Moving items
For ProtocolSupport we need to extract the following information from it:
* Blockplace / Right click block
* (creative) ista-block break.
* Entity Interact
* Entity Attack
* Releasing Items
* Anvil renaming
* Selecting enchantment option (using fake hoppers)
* Inventory Click
* Inventory Transaction
* Creative Inventory action

For this reason we call it; ___the GodPacket___.

---------
# Decoding
The PE client guesses ALOT. It is true to say that the Bedrock edition of the game doesn't trust the server, instead of the client.  
However, since 1.2 we have... no changes to this. The client still guesses everything.  
But, it now does send what it guesses and it now sends what it does.  
The GodPacket can be seen as a big wrapper for 5 actions and a list of 'things' happening to the PE inventory.
Which of the 5 actions is wrapped is the first thing send, as unsigned VarInt.

The actions can be:

0. NORMAL
1. MISMATCH
2. USE_ITEM
3. INTERACT
4. RELEASE_ITEM

The first two options do not contain a primary 'action' but serve only to carry the list of 'things' happening to the PE inventory.  
After the actionId, the list of 'things' is send.  
Its length is send as unsigned VarInt too and this list is always send,   
the transactions vary in length and thus always needs to be read.

## Inventory Transaction
All 'things' or transactions have a source. Send as unsigned VarNum these also determine a bit of the decoding.  
The sources can be the following:

0. CONTAINER
1. GLOBAL
2. WORLD_INTERACTION
3. CREATIVE
99999. TODO (FFS)

For CONTAINER and TODO transactions first a signed VarInt is send containing the inventory id.  
For WORLD_INTERACTION an unsinged VarInt is send containing the action.  
For the other sources there is no extra varint!

Common to all sources the following details are then encoded:
Inventory slot: unsinged VarInt
oldItem: ItemStack
newItem: ItemStack

## Primary Actions
For NORMAL and MISMATCH actions there is no further decoding required.
The other actions are kind of there own packets.  
All contain a further subTypeId, which specifies the action of that action.  
Itemstack means the itemstack this action is happening with and slot means the slot that that item is in.
Also all actions contain fromX, Y and Z. I think this contains the player's position while performing an action. 
The cX, Y, Z are the cursor position while performing the action and can be found in the INTERACT and RELEASE actions.

Within USE_ITEM face is the blockface that is clicked and position the block's position.  
Within INTERACT targetID is the entityID the action is performed on.

Decode as follows:

#### USE_ITEM
|Variable  | type      | Extra |
| -------- |---------- | ----- |
|subTypeId | VaruInt   |
|position  | BlockPos  | (VarsInt, VaruInt, VarsInt) |
|face      | VarsInt   |
|slot      | VarsInt   |
|itemstack | ItemStack |
|fromX     | FloatLE   |
|fromY     | FloatLE   |
|fromZ     | FloatLE   |
|cX        | FloatLE   |
|cY        | FloatLE   |
|cZ        | FloatLE   |

#### INTERACT
|Variable  | type      | Extra |
| -------- |---------- | ----- |
|targetId  | VaruLong  |
|subTypeId | VaruInt   |
|slot      | VarsInt   |
|itemstack | ItemStack |
|fromX     | FloatLE   |
|fromY     | FloatLE   |
|fromZ     | FloatLE   |
|cX        | FloatLE   |
|cY        | FloatLE   |
|cZ        | FloatLE   |

#### RELEASE_ITEM
|Variable  | type      | Extra |
| -------- |---------- | ----- |
|subTypeId | VaruInt   |
|slot      | VarsInt   |
|itemstack | ItemStack |
|fromX     | FloatLE   |
|fromY     | FloatLE   |
|fromZ     | FloatLE   |

---------
# Handling
_Warning: This section contains a lot of invormation specific to the use in ProtocolSupport._

We can observe that alot of times useless crap is send in the transactions list.  
We don't need to know that the sword that was used in atacking entity X is damaged, we just need to know who entity X is.  
For this reason I first switch out the actionId; only with ACTION_NORMAL do we need to actually handle the transactions.  
The other actions are just like normal packets and are handled that way.

## Primary Actions
#### ACTION_USE_ITEM
In PC we just have the BlockPlace for either rightclicking air, placing block or rightclicking block.
When rightclicking air the face is set to -1. The server decides what to do.
The subtypes in PE mean:

0. USE_CLICK_BLOCK - Right click a block
1. USE_CLICK_AIR - Right click air
2. USE_DIG_BLOCK - Send when block is finished digging.

On USE_CLICK_AIR we set the face to -1 and overflow into  
on USE_CLICK_BLOCK. We send position of the block, face, 0 (PE only has mainhand for blocks for now) and the cursorPosition.  
On USE_DIG_BLOCK we don't have to do anything, but we fake creative's insta block breaking (by sending START- and FINISH_DIG.  
BlockDig packets in rapid succession.

Because PE has a further reach distance than PC and 'guesses' the placed blocks aswell,
we generally want to send a blockupdate on that position. For the RightClick we do need to modify that position,
the placedblock is of course placed on the face of the clicked block.

#### ACTION_INTERACT
In PC we have all the same entity interact subtypes as in PE. 
It seems however InteractAt is not always send like in PC.  
In PC it would seem interact and interactat are both always send, unless it is an amourstand, then only interact at.  
We fake this behaviour too by getting the type of the interacted entity to make sure also both bukkit events are called.  

The subtypes for interacting in PE are as follows:

0. INTERACT_INTERACT
1. INTERACT_ATTACK
2. INTERACT_AT

#### ACTION_RELEASE_ITEMS
In PE both consuming and finishing the use of items (food, potions and bows) are send.
For PC we only need to send the finishing (the begin is already send as placeblock / right click)
So on RELEASE_RELEASE we send the FINISH_USE blockdig packet with the fake position 0, -0, 0.

The subtypes are:

0. RELEASE_RELEASE
1. RELEASE_CONSUME

## Inventory Transaction
TODO: write about extra things  
_For remapping to inventory clicks see [PSPE: Inventory Managing](https://github.com/ProtocolSupport/ProtocolSupport/wiki/PSPE:-Inventory-Managing)_