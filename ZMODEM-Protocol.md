# ZMODEM

WIP

## Simple Sequence

1 file only simple transmit.

```mermaid
sequenceDiagram
participant s as Sender
participant r as Receiver
s->>r: ZRQINIT
r->>s: ZRINIT
opt option
s->>r: ZSINIT
r->>s: ZACK
end
s->>r: ZFILE
loop repeat
r->>s: ZRPOS
s->>r: ZDATA
end
s->>r: ZEOF
r->>s: ZRINIT
s->>r: ZFIN
r->>s: ZFIN
s->>r: "OO" (0x4f 0x4f)
```

## Frames

2 types
- Frame = Header
- Frame = Header + Data Subpackets

### HEX/Binary Header

- The beginning of frame is the header
- There are two types of headers + HEX
  - 16 Bit CRC Binary Header
  - 32 Bit CRC Binary Header (Tera Term:send not impliment)
  - HEX Header
- Use either HEX header or Binary header depending on the situation or frame type.
  - Considering communication channels that are not 8-bit clean, ZRQINIT and ZRINIT must use Hex Header.

#### 16 Bit CRC Binary Header

| offset | length | means             | remark              |
|--------|--------|-------------------|---------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                     |
| 1      | 1      | ZDLE (0x18)       |                     |
| 2      | 1      | ZBIN (0x41, "A")  | "A" = Binary Header |
| 3      | 1      | (0x??)            | Frame Type          |
| 4      | 1      | ZF3/ZP0(0x??)     |                     |
| 5      | 1      | ZF2/ZP1(0x??)     |                     |
| 6      | 1      | ZF1/ZP2(0x??)     |                     |
| 7      | 1      | ZF0/ZP3(0x??)     |                     |
| 8      | 2      | 16bit CRC         | 2byte = 16bit       |
| 10     |        |                   |                     |
| \:     |        |                   |                     |

#### 32 Bit CRC Binary Header

略

#### HEX Header

- Hex Header is usable on communication channels that are not 8-bit clean.
- When receiving Hex Header, ignore MSB(0x80)

| offset | length | means               | remark           |
|--------|--------|---------------------|------------------|
| 0      | 1      | ZPAD (0x2A, "\*")   |                  |
| 1      | 1      | ZPAD (0x2A ,"\*")   |                  |
| 2      | 1      | ZDLE (0x18)         |                  |
| 3      | 1      | ZHEX (0x42, "B")    | "B" = Hex Header |
| 4      | 1      | (0x??, "??")        | Frame Type       |
| 6      | 2      | ZF3/ZP0(0x??, "??") |                  |
| 8      | 2      | ZF2/ZP1(0x??, "??") |                  |
| 10     | 2      | ZF1/ZP2(0x??, "??") |                  |
| 12     | 2      | ZF0/ZP3(0x??, "??") |                  |
| 14     | 4      | 16bit CRC           | 4char = 16bit    |
| 18     |        |                     |                  |
| \:     |        |                     |                  |
| ?      | 1      | CR (0x0D)           | [#889][#889]     |
| ?      | 1      | LF\|0x80 (0x8A)     |                  |
| ?      | 1      | XON (0x11)          |                  |

- convert binary -> "01234567890abcdef" (upper case hex are not allowed)
- add CR/LF (one or two characters)
  - LF(0x0A)
  - CR(0x0D) LF(0x0A)
  - CR(0x0D) LF\|0x80(0x8A)
    - defact standard, MSB is ignored
  - CR/LF aids debugging from printouts
- add XON(0x11)
  - expect frame type is ZFIN or ZACK.
  - XON for releases from spurious XOFF flow control characters

### Data Subpackets

#### Binary Data Subpackets

- length is 0...1024 bytes
- convert ZDLE(0x18)
  - ZDLE(0x18) -> ZDLE(0x18) ZDLEE(0x58)

#### ASCII Encoded Data Subpacket

- ASCII Encoded Data Subpacket is used in 7 bit environment.
- ASCII Encoded Data Subpacket follows Hex Header.

### Link Escape Encoding

To avoid sending control codes in communication channel, convert the control codes.

send

- When sending following data
  - ZDLE(0x18)
  - DLE(0x10) or 0x90(DLE|0x80)
  - XON(0x11) or 0x91(XON|0x80)
  - XOFF(0x13) or 0x93(XOFF|0x80)
  - '@'(0x40) or 0xc0('@'|0x80)
  - CR(0x0d) or 0x8d(CR|0x80)
  - ((data & 0x60) == 0) && (ESCCTL == 1)
    - ESCCTL is in ZSINIT frame
- send ZDLE and data inverted bit 6
  - send ZDLE(0x18) and (data ^ 0x40)
  - ZDLEE(0x58) = ZDLE ^ 0x40
    - ZDLE -> ZDEL ZDLEE

receive

- ignore
  - XON(0x11) or 0x91(XON|0x80)
  - XOFF(0x13) or 0x93(XOFF|0x80)
- receive ZDEL data
  - data ^ 0x40

### frame

- Frame descriptions are written in 32 Bit CRC Binary Header.
- In some cases, frames may use a HEX header.

#### ZRQINIT(0x00)

HEX Header

| offset | length | means                | remark             |
|--------|--------|----------------------|--------------------|
| 0      | 1      | ZPAD (0x2A, "\*")    |                    |
| 1      | 1      | ZPAD (0x2A ,"\*")    |                    |
| 2      | 1      | ZDLE (0x18)          |                    |
| 3      | 1      | ZHEX (0x42, "B")     | Hex Header         |
| 4      | 2      | ZRQINIT (0x00, "00") |                    |
| 6      | 2      | ZF3(0x00, "00")      |                    |
| 8      | 2      | ZF2(0x00, "00")      |                    |
| 10     | 2      | ZF1(0x00, "00")      |                    |
| 12     | 2      | ZF0                  | CANFDX(0x01) = 1   |
|        |        |                      | CANOVIO(0x02) = 1  |
|        |        |                      | ESCCTL(0x40) = 0/1 |
| 14     | 4      | 16bit CRC            | 4char = 16bit      |
|--------|--------|----------------------|--------------------|
| 18     | 1      | CR (0x0D)            | [#889][#889]       |
| 19     | 1      | LF\|0x80 (0x8A)      |                    |
| 20     | 1      | XON (0x11)           |                    |

Tera Term
- ESCCTL=1 when TERATERM.INI ZmodemEscCtl=ON

[#889]:https://github.com/TeraTermProject/teraterm/issues/889

#### ZRINIT(0x01)

HEX Header

| offset | length | means               | remark             |
|--------|--------|---------------------|--------------------|
| 0      | 1      | ZPAD (0x2A, "\*")   |                    |
| 1      | 1      | ZPAD (0x2A ,"\*")   |                    |
| 2      | 1      | ZDLE (0x18)         |                    |
| 3      | 1      | ZHEX (0x42, "B")    | Hex Header         |
| 4      | 2      | ZRINIT (0x01, "01") |                    |
| 6      | 2      | ZF3(0x00, "00")     | MaxDataLen Low     |
| 8      | 2      | ZF2(0x00, "00")     | MaxDataLen High    |
| 10     | 2      | ZF1(0x00, "00")     |                    |
| 12     | 2      | ZF0(0x??, "??")     | 0bit(0x01) CANFDX  |
|        |        |                     | 1bit(0x02) CANOVIO |
|        |        |                     | 6bit(0x40) ESCCTL  |
| 14     | 4      | 16bit CRC           | 4char = 16bit      |
|--------|--------|---------------------|--------------------|
| 18     | 1      | CR (0x0D)           | [#889][#889]       |
| 19     | 1      | LF\|0x80 (0x8A)     |                    |
| 20     | 1      | XON (0x11)          |                    |

#### ZSINIT(0x02)

(Binary header)

| offset | length | means             | remark                    |
|--------|--------|-------------------|---------------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                           |
| 1      | 1      | ZDLE (0x18)       |                           |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header                |
| 3      | 1      | ZSINIT (0x02)     |                           |
| 4      | 1      | 0x00              |                           |
| 5      | 1      | 0x00              |                           |
| 6      | 1      | 0x00              |                           |
| 7      | 1      | 0x00              |                           |
|        |        | 0x40 (ESCCTL = 1) | HEX Header is used        |
|        |        | 0x80 (ESC8 = 1)   | Tera Term not implimented |
| 8      | 2      | 16bit CRC         | 2byte = 16bit             |

#### ZACK(0x03)

(Binary header)

| offset | length | means             | remark        |
|--------|--------|-------------------|---------------|
| 0      | 1      | ZPAD (0x2A, "\*") |               |
| 1      | 1      | ZDLE (0x18)       |               |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header    |
| 3      | 1      | ZDATA (0x03)      |               |
| 4      | 1      | 0x00              |               |
| 5      | 1      | 0x00              |               |
| 6      | 1      | 0x00              |               |
| 7      | 1      | 0x00              |               |
| 8      | 2      | 16bit CRC         | 2byte = 16bit |

#### ZFILE(0x04)

Binary/Hex Header

| offset | length | means             | remark                                   |
|--------|--------|-------------------|------------------------------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                                          |
| 1      | 1      | ZDLE (0x18)       |                                          |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header                               |
| 3      | 1      | ZFILE (0x04)      |                                          |
| 4      | 1      | ZF3(0x00)         |                                          |
| 5      | 1      | ZF2(0x00)         |                                          |
| 6      | 1      | ZF1(0x00)         |                                          |
| 7      | 1      | ZF0(0x0?)         | 0bit(0x01) CANFDX                        |
| 8      | 2      | 16bit CRC         | 4byte = 16bit                            |
|--------|--------|-------------------|------------------------------------------|
| 10     | ?      | PATHNAME          | UTF-8?                                   |
| ?      | ?      | 0x00              |                                          |
| ?      | ?      | LENGTH            | "[0-9]+" %lu                             |
| ?      | ?      | 0x20, " "         |                                          |
| ?      | ?      | MODIFICATION DATE | "[0-7]+" %lo (seconds from 1970/1/1 UTC) |
| ?      | ?      | 0x20, " "         |                                          |
| ?      | ?      | FILE MODE         | "[0-7]+" %lo (UNIX由来)                  |
| ?      | ?      | 0x00              | terminator                               |

- MODIFICATION DATE and FILE MODE is option

#### ZRPOS(0x09)

HEX header

| offset | length | means              | remark                  |
|--------|--------|--------------------|-------------------------|
| 1      | 1      | ZPAD (0x2A ,"\*")  |                         |
| 2      | 1      | ZDLE (0x18)        |                         |
| 3      | 1      | ZHEX (0x42, "B")   | HEX Header              |
| 4      | 2      | ZRPOS (0x09, "09") |                         |
| 6      | 2      | ZP0                | file pos, little endian |
| 8      | 2      | ZP1                |                         |
| 10     | 2      | ZP2                |                         |
| 12     | 2      | ZP3                |                         |
| 14     | 4      | 16bit CRC          | 4char = 16bit           |
| 18     | 1      | CR (0x0D)          | [#889][#889]            |
| 19     | 1      | LF\|0x80 (0x8A)    |                         |
| 20     | 1      | XON (0x11)         |                         |

#### ZDATA(0x0A)

Binary header

| offset | length | means             | remark                         |
|--------|--------|-------------------|--------------------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                                |
| 1      | 1      | ZDLE (0x18)       |                                |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header                     |
| 3      | 1      | ZDATA (0x04)      |                                |
| 4      | 1      | ZP0               | file pos, little endian        |
| 5      | 1      | ZF2               |                                |
| 6      | 1      | ZF1               |                                |
| 7      | 1      | ZF0               |                                |
| 8      | 2      | 16bit CRC         | 2byte = 16bit                  |
| :      | ?      | Data              |                                |
| ?      | 1      | ZCRCE (0x68, 'h') | last frame                     |
|        |        | ZCRCG (0x69, 'i') | sender dose not wait           |
|        |        | ZCRCQ (0x6A, 'j') | sender waits response (Query?) |
|        |        | ZCRCW (0x6B, 'k') | sender waits response (Wait?)  |
| 2      | 2      | CRC 16bit         |                                |

#### ZEOF(0x0B)

Binary header

| offset | length | means             | remark                     |
|--------|--------|-------------------|----------------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                            |
| 1      | 1      | ZDLE (0x18)       |                            |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header                 |
| 3      | 1      | ZEOF (0x0B)       |                            |
| 4      | 4      | ?? ?? ?? ??       | file length, little endian |
| 8      | 2      | 16bit CRC         | 2byte = 16bit              |

#### ZFIN(0x08)

Binary header

| offset | length | means             | remark                         |
|--------|--------|-------------------|--------------------------------|
| 0      | 1      | ZPAD (0x2A, "\*") |                                |
| 1      | 1      | ZDLE (0x18)       |                                |
| 2      | 1      | ZBIN (0x41, "A")  | Bin Header                     |
| 3      | 1      | ZDATA (0x08)      |                                |
| 4      | 1      | 0x00              |                                |
| 5      | 1      | 0x00              |                                |
| 6      | 1      | 0x00              |                                |
| 7      | 1      | 0x00              |                                |
| 8      | 2      | 16bit CRC         | 2byte = 16bit                  |

