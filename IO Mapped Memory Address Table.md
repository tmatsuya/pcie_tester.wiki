 Wiki_ ▸ [[How To Build]] ▸ **IO Mapped Memory Address Table**
.. _Wiki: Home

|BAR0 address|R/W|Name                                    |Description    |
|------|---|-----------------|------------------------------------------------------|
|+00   |R/W|Link Speed/Width |0X:Gen1 1X:Gen2 X0:×1 X1:×2 X2:X4 X3:×8               |
|+03   |R/W|TEST mode        |00:stop 01:write 02:read bulk 03:read 04:read&write   |
|+04-05|R/W|TLP buffer max   |Default:16H|
|+06   |R/W|read TLP TX cycle|Default:0AH|
|+07   |R/W|TLP length (DW)  |Default:10H (64 byte)|
|+08-0B|R  |CFG,CFG_L        ||
|+0C-0D|R  |Max Pay Load     |128-4096|
|+0E-0F|R  |Max Read Request Size|128-4096|
|+12-13|R/W|DMA BASE ADDRH        |(b47-b32)|
|+14-17|R/W|DMA BASE ADDRL        |(b31-b2)|
|+18-1B|R/W|DMA LENGTH            |(b31-b2)|
|+20-23|R  |TX PPS           ||
|+24-27|R  |TX BYTES         ||
|+28-2B|R  |RX PPS           ||
|+2C-2F|R  |RX BYTES         ||
|+40-43|R  |DEBUG1           ||
|+44-47|R  |DEBUG2           ||
|+58-5B|R  |DEBUG3           ||
|+5C-5F|R  |DEBUG4           ||