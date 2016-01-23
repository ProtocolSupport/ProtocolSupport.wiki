There is a number of properties which you can use to attempt to tweak protocolsupport

1)protocolsupport.ping152delay<br>
Delay in ms before connection is assumed as 1.5.2 ping<br>
Default: 500
Values: any integer

2)protocolsupport.pinglegacydelay<br>
Delay in ms before connection is assumed as legacy ping (1.1 ping protocol)<br>
Default: 1000
Values: any integer

3)protocolsupport.compressionlevel<br>
Compression level which is used to compress chunk packets for protocols < 1.8<br>
Default: 1<br>
Values: 0-10 (fastest->best)

4)protocolsupport.buffer<br>
Netty buffer property: use direct or heap memory<br>
Default: direct<br>
Values: direct, heap

5)protocolsupport.allocator<br>
Netty buffer property: use buffer pool or not<br>
Default: pooled<br>
Values: pooled, unpooled

6)protocolsupport.loginthreads<br>
Number of threads that are used to process login packets<br>
Default: 8<br>
Values: any integer