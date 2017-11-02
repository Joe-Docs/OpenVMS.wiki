# All My command reference

###  COMMAND TO GET THE HOT FILE WITH MORE IO'S
$ SHOW MEMORY /CACHE=(VOLUME=PNI_AGENTS:,TOPQIO:1)

***

###  NFS: TCPIP MOUNT Related
`Tcpip Mount/TranS=TCP Dnfs3: test disk$test /SYSTEM /Host=oldn1014 /Path="/zones/XXXX/YYYY" `
`tcpip show proxy`
`tcpip show map`
`tcpip show mount`
`tcpip show export`

***

###  TCPDUMP TCPTRACE 
`@sys$manager:tcpip$define_commands.com `
`tcpdump "-X" -s 0 -w sybase.cap host 10.x.x.x`
`tcpdump "-X" -s 0 host 10.x.x.x `
`tcpdump "-X" - 0 -w sybase.cap host 10.x.x.x`
`tcpdump "-X" -r sybase.cap `
`tcpdump "-X" -s 0 port 58080 `
`tcpdump "-X" -s 0 host 45.x.x.x`
`tcpdump "-X" -s 0 host 45.x.x.x`
`tcpdump src or dst port 49152`
`tcpdump udp src or dst port 49152`
`tcpdump src or dst port 22 -s 10.x.x.x host 0`


***
