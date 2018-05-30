There is a number of properties which you can use to attempt to tweak ProtocolSupport

**protocolsupport.ping152delay**<br>
Delay in ms before connection is assumed as 1.5.2 server ping<br>
Default: 500<br>
Values: any integer

**protocolsupport.pinglegacydelay**<br>
Delay in ms before connection is assumed as legacy server ping (1.1 server ping protocol)<br>
Default: 1000<br>
Values: any integer

**protocolsupport.chunksend18interval**<br>
Delay in ms between chunk packet sending for 1.8 clients
Default: 5<br>
Values: any integer

**protocolsupport.compressionlevel**<br>
Compression level which is used to compress packets
Default: 3<br>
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
Note: Limiting number of threads is dangerous because Bukkit AsyncPlayerPreLoginEvent event and some ProtocolSupport events are fired from this threads, any plugins may not expect that number of threads may be limited <br>
Default: Integer.MAX_VALUE<br>
Values: any integer

**protocolsupport.loginthreadskeepalive**<br>
Amount of seconds for which not used login thread is kept alive<br>
Default: 60<br>
Values: any integer

**protocolsupport.statusthreads**<br>
Number of threads that are used to process status packets<br>
Default: 2<br>
Values: any integer

**protocolsupport.statusthreadskeepalive**<br>
Amount of seconds for which not used satus thread is kept alive<br>
Default: 60<br>
Values: any integer

**protocolsupport.replaceencoderdecoder**
Replace standard encoders and decoders with protocolsupport ones (should produce less garbage)<br>
Default: false<br>
Values: true/false