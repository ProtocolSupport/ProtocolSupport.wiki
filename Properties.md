There is a number of properties which you can use to attempt to tweak protocolsupport

1)protocolsupport.ping152delay
Delay in ms before connection is assumed as 1.5.2 ping
Default: 500

2)protocolsupport.pinglegacydelay
Delay in ms before connection is assumed as legacy ping (1.1 ping protocol)
Default: 1000

3)protocolsupport.compressionlevel
Compression level which is used to compress chunk packets for protocols < 1.8
Default: 1
Values: 0-10 (fastest->best)

4)protocolsupport.buffer
Netty buffer property: use direct or heap memory
Default: direct
Values: direct, heap

5)protocolsupport.allocator
Netty buffer property: use buffer pool or not
Default: pooled
Values: pooled, unpooled