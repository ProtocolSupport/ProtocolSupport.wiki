There is a number of properties which you can use to attempt to tweak ProtocolSupport

**protocolsupport.ping152delay**<br>
Delay in ms before connection is assumed as 1.5.2 ping<br>
Default: 500
Values: any integer

**protocolsupport.pinglegacydelay**<br>
Delay in ms before connection is assumed as legacy ping (1.1 ping protocol)<br>
Default: 1000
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
Default: Integer.MAX_VALUE<br>
Values: any integer

**protocolsupport.loginthreadskeepalive**<br>
Amount of seconds for which not used thread is kept alive<br>
Default: 60<br>
Values: any integer

**protocolsupport.errlog.enabled**
Enables or disables error logging to file<br>
Default: true<br>
Values: true/false

**protocolsupport.errlog.maxsize**
Max size of error log file in bytes (max file size check is done on start only)<br>
Default: 1024 * 1024 * 20 (20mb)<br>
Values: any integer

**protocolsupport.errlog.path**
Path of the error log file<br>
Default: ProtocolSupport-errlog<br>
Values: any string

**protocolsupport.replaceencoderdecoder**
Replace standard encoders and decoders with protocolsupport ones (should produce less garbage)<br>
Default: false<br>
Values: true/false

**protocolsupport.api.getconnection.checkall**
If enabled: When using ProotocolSupportAPI::getConnection(InetSocketAddress) will additionally iterate over all connections and compare addresses after map lookup (Useful if you have plugins that change network manager socket address)<br>
Default: false<br>
Values: true/false