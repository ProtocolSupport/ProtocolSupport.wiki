There is a number of properties which you can use to attempt to tweak protocolsupport

**protocolsupport.ping152delay**<br>
Delay in ms before connection is assumed as 1.5.2 ping<br>
Default: 500
Values: any integer

**protocolsupport.pinglegacydelay**<br>
Delay in ms before connection is assumed as legacy ping (1.1 ping protocol)<br>
Default: 1000
Values: any integer

**protocolsupport.compressionlevel**<br>
Compression level which is used to compress chunk packets for protocols < 1.8<br>
Default: 1<br>
Values: 0-10 (fastest->best)

**protocolsupport.buffer**<br>
Netty buffer property: use direct or heap memory<br>
Default: direct<br>
Values: direct, heap

**protocolsupport.allocator**<br>
Netty buffer property: use buffer pool or not<br>
Default: pooled<br>
Values: pooled, unpooled

**protocolsupport.loginthreads**<br>
Number of threads that are used to process login packets<br>
Default: 8<br>
Values: any integer

**protocolsupport.loginthreadskeepalive**<br>
Amount of seconds for which not used thread is kept alive<br>
Default: 80<br>
Values: any integer

**protocolsupport.nonblockingconection**<br>
Use non blocking server connection (World only with late-bind enabled and only if ServerConnection wasn't initalized before ProtocolSupport load)<br>
Default: false<br>
Values: true/false

**protocolsupport.allowepoll**<br>
Allow using of epoll (use-native-transport). Using native transport may result in sudden network connection break so enable this only if you are testing.<br>
Default: false<br>
Values: true/false