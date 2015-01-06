 Wiki_ ▸ [[How To Build]] ▸ **IO Mapped Memory Address Table**
.. _Wiki: Home

=========== =========== ========== ========= =========================
Address     Size (Byte) Permission Area
00-03       4           rw         system    Interface IPv4 addr
04-09       6           rw         system    Interface MAC addr
10-13       4           rw         dest      dest IPv4 addr
14-19       6           rw         dest      dest MAC addr
20-23       4           rw         mem0      memory addr (offset from BAR2)
24-27       4           rw         mem0      memory subnet-mask
28-2F       8           rw         mem0      remote physical memory (64-bit)
30-33       4           rw         mem1      memory addr (offset from BAR2)
34-37       4           rw         mem1      memory subnet-mask
38-3F       8           rw         mem1      remote physical memory (64-bit)
40-43       4                                Unused
34-37       4                                Unused
38-3B       4                                Unused
3C-3F       4                                Unused
=========== =========== ========== ========= =========================
