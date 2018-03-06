When we analyze packets on some application, we want only the part of tcp data without ip headers.

#### `-x`
For example, we can get redis packet like follows. 

```shell
% tcpsniffer -p 6379 -d -x
16:54:22.630705 IP 127.0.0.1.52208 > 127.0.0.1.6379: Flags [PA], seq 2289178948, ack 1688915194, win 342, length 14
        0x0000:  00000000  00 00 00 00 00 00 00 00  00 00 00 00 08 00 45 00  ..............E.
        0x0010:  00000010  00 42 b5 77 40 00 40 06  87 3c 7f 00 00 01 7f 00  .B.w@.@..<......
        0x0020:  00000020  00 01 cb f0 18 eb 88 72  19 44 64 aa cc fa 80 18  .......r.Dd
.....
        0x0030:  00000030  01 56 fe 36 00 00 01 01  08 0a 32 c7 ac 36 32 c7  .V.6......2..62.
        0x0040:  00000040  ac 36 2a 31 0d 0a 24 34  0d 0a 50 49 4e 47 0d 0a  .6*1..$4..PING..
```

But, we need only `*1..$4..PING..` for analyzing redis protocol here.

#### -W DIR

`-W DIR` writes each tcp data by file in the DIR.

```shell
% tcpsniffer -p 6379 -d -W redis

% ls -l redis
total 8
-rw-r--r-- 1 root root 14 Mar  6 16:59 1.pcap
-rw-r--r-- 1 root root  7 Mar  6 16:59 2.pcap

% hd redis/1.pcap
00000000  2a 31 0d 0a 24 34 0d 0a  50 49 4e 47 0d 0a        |*1..$4..PING..|
0000000e

% hd redis/2.pcap
00000000  2b 50 4f 4e 47 0d 0a                              |+PONG..|
00000007
```

Yep, this is the very thing we want!
