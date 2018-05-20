This page serves as an overview to the workings of the ProtocolSupport plugin.
We target each packet in random order. To see what a package is for specifically,
please refer to the following list:

- [protocolsupport](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#main-class)
  - [api](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#api)
  - [commands](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#commands)
  - [listeners](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#listeners)
  - [protocol](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packets)
    - [packets](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packets)
      - [handler](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packet-handler)
      - [middle](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packets)
      - [middleimpl](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#middleimpl)
    - [pipeline](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packets)
    - [serliazer](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#type-serialization)
    - [storage](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#networkdatacache)
    - [typeremapper](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#type-remapping)
    - [utils](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#packet-utils)
  - [utils](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#general-utils)
  - [zplatform](https://github.com/ProtocolSupport/ProtocolSupport/wiki/How-it-works#zplatform)

What you need to keep in mind is that PS is a plugin for bukkit. With a few exceptions we operate entirely between that a bukkit implementation forms a packet and actually sends it. (The protocol package houses all of this) In here we remap the packets (Living in the protocol/packet package). To transform a packet we do a few things. Sometimes order of things in a packet is the only change, or new versions get more information. In this case we just need to transform the packet. 

### Packets
We actually transform all packets. We read them in first, this is done in the protocol/packet/middle package. These are the packet objects that are then transformed and send. Packet remappers and their workings are registered in the pipeline package (protocol/pipeline) IF you go deeper you can see that in the encoder and decoder all packets of certain version are listed.

### MiddleImpl
Inside the middleimpl you can see this. Here we group together versions with (roughly) the same format for certain packets, and rewrite them for that version. This is done the same way for PE. (Although more complex remapping is often required) This goes for serverbound aswell as clientbound packets.

### NetworkDataCache
Because some packets miss information, which might be send in other packers, we employ a cache. This cache can be accessed on every packet read / write and is used to store specific data that is required in another packet. We can see that especially in PE where lots of stuff is send in differeny packets the cache is used to transfer data from one to multiple or anothor packet(s).
The cache is housed splitted in protocol/storage/netcache.

### Custom Packets
When one packet needs to be remapped to multiple packets, multiple can be added in the returning list. When you need to have multiple packets remapped to one, you might need to cache and return an empty list of packets on the first received packet and return the remapped packet with the last packet. Some packets are custom to a version (we see this especially in PE). These can be implemented from abstract ServerboundMiddlePacket and read in or ClientBoundMiddlePacket and written customly. In the pipeline they can be registered and they can remap to a list of middlepackets the server does understand.

### Packet Handler
Inside the protocol/packet/handler package there are some classes that help with handling packets. Especially done here is a replacement of the login chain that supports multiple versions.

### Packet Utils
Inside the protocol/packet/util package we find utility types, some leftover serializers, metadata types, a lot of stuff about language remapping (i18n) and packet id remapping and spoofed data (bungeecord format).

### WatchedEntitiesCache
For some remapping having to do with entities it is vital that we know what kind of entity we are talking about. (Think of entitymetadata, which contains stuff like if a sheap is sheared or what stripes a horse has). Since the way this information is send has changed quite a bit, the remapping is quite complex. (you can see entitymetadata done specifically inside protocol/typeremapper/watchedentity/remapper/SpecificRemapper) Because we can only see the type of entity at spawn, we actually track all entities for our remapping. They are thus also stored in the cache (WatchedEntityCache).

### Type Remapping
EntityMetadata is one of the examples of remapping that is not done at packet level, but rather at an object level. Another big example is item or block remapping. Since multiple packets contain objects (or it made more sense to do it that way) these can be done on a specific level. Itemstacks are for instance wrapped and go through multiple remap phases. We perform id remaps (item ids might have changed or non-existing items are remapped to something else) but also nbt remaps. These are a bit more complex and can actually have itemspecific classes (think of books or maps needing remaps) or remappers applied to a certain set of items (think of enchantments). These remaps specifically can be found in protocol/typeremapper/itemstack/from(& to)Client. The id remapping of for example blocks is done inside the protocol/typeremapper/id package (for PE currently inside protocol/typeremapper/pe/PEDataValues). Items are done in protocol/typeremapper/itemstack/ItemStackRemapper (for PE in the same place as blocks) Most of these remaps can be expanded by api. You can see that we register a bunch of materials or ids from and to certain versions. Concrete for instance is remapped to brick for every version below 1.12 (these versions did not have concrete yet). Since itemstacks are remapped inside the writing / reading code you only have to add the remaps (or change the way remaps work in a new version) and then you can just read in the itemstack and write out with the specified version.

### Other Type Remaps
Other object remaps can be found inside the protocol/typeremapper package, such as subchunks, mapcolors, sounds etc.
Inside the package protocol/typeremapper/packet you can find some advanced packet reordering classes.
Inside the package protocol/typeremapper/utils you can find some remap utilities.
Inside the package protocol/typremapper/pe you can find PE specific remaps. (They are housed sperately for now)

### Type Serialization
This brings us to the way objects are written on the network. Some objects (heck even String) have changed over time or are custom mojang things (read as not contained in Netty). They are housed inside the protocol/serializer package.

### Listeners
Some things, like the sound of burning in fire is handled by the client in later versions. To make sure older versions still hear something, we actually hook into bukkit and send packets if we have an old client nearby. This is done inside the listeners/FeatureEmulation class. Inside the listeners package we also block /reload (this could cause things to get very unstable) and restrict multiplepassengers for when we have versions below 1.9 (they cannot be handled yet). We also listen to custom information requists from certain packets inside the InternalPluginMessageRequest class. When we have a non-full chunk send to PE for example it asks the server to resend a full chunk so it can be send correctly.

### General Utils
The utils package contains mostly some utility objects such as custom maps and collection as well as some useful reflection utils, netty utils and chat serializers (?)

### Api
Inside the api package we have a meriad of api stuff that can be used to interact with PS. Most importantly is the Connection class wich can be used to send or receive packets (raw and through remapper) and the ProtocolSupportAPI interface class that you can use to get connections or versions of players. The api/chat package you can use to send custom chat components. The events you can hook into are custom events send by ProtocolSupport that you can hookinto to change stuff, such as uuid of a player or have full controll over an itemstack when remapping. The api/remapper package you can use to add custom remaps. The api/tab and api/title packages can be used to implement tab and titles for multiple versions. The utils contain some utility objects that are used in the api and the api/unsafe package contains unsafe (subject to much change and only rely on that when you know you update along with PS)

### Commands
The commands package houses everything about the /protocolsupport command. Setting debug, listing player versions, detecting leakage etc.

### ZPlatform
To make the whole thing work we need to inject PS to handle the packets in the server. This is done in the zplatform package. Here we wrap around itemstacks, have an abstracted place to create packets and injectors for spigot, glowstone and paperspigot. The pe package (zplatform/impl/pe) houses the server instatiator and custom compressors / decompressors to make the custom UDP RakNet server function. Bescides that it also houses the CreativeInventory and Crafting since currently these are packets that need to be compiled from bukkitdata and send at PE login.

### Main Class
The ProtocolSupport class inside the main package is where it all begins. This loads in the remaps, finds the platform, injects the packet stuff, registers the command, registers the custom listeners, registers the internal plugin channel, reads extra remaps from json and starts the Pocket Edition server.

![ProtocolSupport - Connecting People](blob:https://imgur.com/866be2ae-4dec-43cb-a569-dd50b202dec8)