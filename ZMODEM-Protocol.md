WIP

## Simple Sequence

Only 1 file simple transmit.

```mermaid
sequenceDiagram
participant s as Sender
participant r as Receiver
s->>r: ZRQINIT
r->>s: ZRINIT
s->>r: ZFILE
r->>s: ZRPOS
s->>r: ZDATA
s->>r: ZEOF
r->>s: ZRINIT
s->>r: ZFIN
r->>s: ZFIN
s->>r: "OO"
```

## packets

### ZRQINIT(0x00)

HEX Packet

| offset | length | means                | remark                   |
|--------|--------|----------------------|--------------------------|
| 0      | 1      | ZPAD (0x2A, "\*")    |                          |
| 1      | 1      | ZPAD (0x2A ,"\*")    |                          |
| 2      | 1      | ZDLE (0x18)          |                          |
| 3      | 1      | ZHEX (0x42, "B")     | Header Type = Hex Header |
| 4      | 2      | ZRQINIT (0x00, "00") |                          |
| 6      | 8      | (0x00, "00") x 4     | 8char = 8*4byte          |
| 14     | 4      | 16bit CRC            | 4char = 16bit            |
| 18     | 1      | CR (0x0D)            | [#889][#889]             |
| 19     | 1      | LF\|0x80 (0x8A)      |                          |


[#889]:https://github.com/TeraTermProject/teraterm/issues/889
