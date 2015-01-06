 Wiki_ ▸ [[How To Build]] ▸ **IO Mapped Memory Address Table**
.. _Wiki: Home

=========== =========== ========== ========= =========================
Address     Size (Byte) Permission Port
00          1           rw         TX0       MODE (00h:STOP, 80h:IPv4, C0h:IPv6, 81h:FullRoute)
04-07       4           rw         TX0       Frame size
08-0B       4           rw         TX0       Inter Frame Gap (minimal value:40h)
0C-0F       4           rw         TX0       Send ARP Request
10-13       4           rw         TX0       Source IPv4 address
14-17       4           rw         TX0       Source MAC address [47:32]
18-1B       4           rw         TX0       Source MAC address [31:0]
1C-1F       4                                Unused
20-23       4           rw         TX0       Gateway IPv4 address
24-27       4           r          TX0       Destination MAC address [47:32]
28-2B       4           r          TX0       Destination MAC address [31:0]
2C-2F       4           rw         TX0       Destination IPv4 address
30-33       4                                Unused
34-37       4                                Unused
38-3B       4                                Unused
3C-3F       4                                Unused
40-43       4           r          TX0       PPS
44-47       4           r          TX0       Throughput (bytes/sec)
48-4B       4                                Unused
4C-4F       4           r          TX0       Destination IPv4 address
50-53       4           r          RX1       PPS
54-57       4           r          RX1       Throughput (bytes/sec)
58-5B       4           r          RX1       Latency (nsec)
5C-5F       4           r          RX1       Received IPv4 address
60-63       4           r          RX2       PPS
64-67       4           r          RX2       Throughput (bytes/sec)
68-6B       4           r          RX2       Latency (nsec)
6C-6F       4           r          RX2       Received IPv4 address
70-73       4           r          RX3       PPS
74-77       4           r          RX3       Throughput (bytes/sec)
78-7B       4           r          RX3       Latency (nsec)
7C-7F       4           r          RX3       Received IPv4 address
80-8F       4           rw         TX0       Source IPv6 address
90-9F       4           rw         TX0       Destination IPv6 address
=========== =========== ========== ========= =========================