 Wiki_ ▸ [[How To Build]] ▸ **IO Mapped Memory Address Table**
.. _Wiki: Home

|Address|     Size (Byte)| Permission| Port| Description
|00     |     1          | rw        | TX0 | MODE (00h:STOP, 80h:IPv4, C0h:IPv6, 81h:FullRoute)
|04-07  |     4          | rw        | TX0 | Frame size
|08-0B  |     4          | rw        | TX0 |      Inter Frame Gap (minimal value:40h)
