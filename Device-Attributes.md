このドキュメントは書きかけです。追記/修正などお願いします。

This document is a work in progress.

[#689](https://github.com/TeraTermProject/teraterm/issues/689) の資料です。

documents for [#689](https://github.com/TeraTermProject/teraterm/issues/689).

----------

# Primary Device Attribute

Device Attributes, DA

- <a href="https://teratermproject.github.io/manual/5/ja/about/ctrlseq.html#TerminalID">DA(ja)</a>
- <a href="https://teratermproject.github.io/manual/5/en/about/ctrlseq.html#TerminalID">DA(en)</a>

## Attributes

first parameter

| Ps    | Level             |
|-------|-------------------|
| 1     | VT10x             |
| 4     | VT132             |
| 6     | VT102             |
| 7     | VT131             |
| 61-69 | service class 1-9 |

After 2nd parameters

| Ps | Levels | Extension Name                                | Tera Term Support |
|----|--------|-----------------------------------------------|-------------------|
| 1  | 1-4    | 132 Column Display                            | ?                 |
| 2  | 1-4    | Printer Port                                  | ?                 |
| 3  | 1-4    | ReGIS Display                                 | x                 |
| 4  | 1-4    | Sixels Display                                | x                 |
| 5  | 1-3    | Katakana                                      | o                 |
| 6  | 2-4    | Selectively Erasable Characters               |                   |
| 7  | 2-4    | Dynamically Redefinable Character Sets (DRCS) | ?                 |
| 8  | 2-4    | User Defined Keys (UDKs)                      | o                 |
| 9  | 1-4    | National Replacement Character Sets (NRCS)    | ?                 |
| 10 | 1-3    | Kanji                                         | o                 |
| 11 | 2      | Status Display                                | o                 |
| 12 | 1-3    | Serbo-Croation (SCS)                          | ?                 |
| 13 | 1,3    | Block Mode                                    | ?                 |
| 14 | 2      | 8-bit Interface Architecture                  | o                 |
| 15 | 2-4    | Technical Character Set                       |                   |
| 16 | 1-4    | Locator Port                                  |                   |
| 17 | 2      | Terminal State Interrogation                  |                   |
| 18 | 2-4    | Windowing                                     |                   |
| 19 | 2-4    | Multiple Sessions (TD/SMP)                    |                   |
| 20 | 1-4    | APL                                           |                   |
| 21 | 2-4    | Horizontal Scrolling                          |                   |
| 22 | 2-4    | Color Text                                    |                   |
| 23 | 1-3    | Greek                                         |                   |
| 24 | 1,3    | Turkish                                       |                   |
| 25 | 2,3    | Arabic Bilingual Mode 1                       |                   |
| 26 | 2,3    | Arabic Bilingual Mode 2                       |                   |
| 27 | 2,3    | Arabic Bilingual Mode 3                       |                   |
| 28 | 2,3    | Rectangular Editing                           |                   |
| 29 | 2-4    | Text Locator                                  |                   |
| 30 | 2,3    | Hanzi                                         |                   |
| 31 |        |                                               |                   |
| 32 | 2-4    | Text Macros                                   |                   |
| 33 | 2,3    | Hangul and Hanja                              |                   |
| 34 | 2,3    | Icelandic                                     |                   |
| 35 | 2,3    | Arabic Bilingual with Text Controls           |                   |
| 36 | 2,3    | Arabic Bilingual with no Text Controls        |                   |
| 37 | 2,3    | Thai                                          |                   |
| 38 | 2,3    | Character Outlining                           |                   |
| 42 |        | ISO Latin-2                                   |                   |
| 44 |        | PCTerm                                        |                   |
| 45 |        | Soft key mapping                              |                   |
| 46 |        | ASCII terminal emulation                      |                   |

```
Tera Term Support
o = support
x = not support
? = ?
  = ?
```

| Ps | VT100 | VT100J | VT101 | VT102 | VT102J | VT220 | VT220J | VT282 | VT320 | VT382 | VT420 | VT520 | VT525 |
|----|-------|--------|-------|-------|--------|-------|--------|-------|-------|-------|-------|-------|-------|
| 60 |       |        |       |       |        | o     |        |       |       |       |       |       |       |
| 61 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 62 |       |        |       |       |        |       | o      | o     |       |       |       |       |       |
| 63 |       |        |       |       |        |       |        |       | o     | o     |       |       |       |
| 64 |       |        |       |       |        |       |        |       |       |       | o     |       |       |
| 65 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 0  |       |        | o     |       |        |       |        |       |       |       |       |       |       |
| 1  | o     |        | o     |       |        | o     | o      | o     | o     | o     | o     | o     | o     |
| 2  | o     | o      |       |       |        | o     | o      | o     | o     | o     | o     | o     | o     |
| 3  |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 4  |       |        |       |       |        |       |        | o     |       | o     |       |       |       |
| 5  |       | o      |       |       |        |       | o      | o     |       | o     |       |       |       |
| 6  |       |        |       | o     |        | o     | o      | o     | o     | o     | *     |       |       |
| 7  |       |        |       |       |        | *     | o      | o     | o     | o     | o     | o     | o     |
| 8  |       |        |       |       |        | o     | o      | o     | o     | o     | o     | o     | *     |
| 9  |       |        |       |       |        | o     |        |       | *     |       | o     | o     | o     |
| 10 |       |        |       |       |        |       |        | o     |       | o     |       |       |       |
| 11 |       |        |       |       |        |       |        | o     |       |       |       |       |       |
| 12 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 13 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 14 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 15 |       |        |       |       | o      | x     |        |       |       | o     | o     |       |       |
| 16 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 17 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 18 |       |        |       |       |        |       |        |       |       |       | o     | o     | o     |
| 19 |       |        |       |       |        |       |        |       |       |       | *     | o     | o     |
| 20 |       |        |       |       |        |       |        |       |       |       |       |       |       |
| 21 |       |        |       |       |        |       |        |       |       |       | o     | o     | o     |
| 22 |       |        |       |       |        |       |        |       |       |       |       |       | o     |
| 23 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 24 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 42 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 44 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 45 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |
| 46 |       |        |       |       |        |       |        |       |       |       |       | o     | o     |

```
o = ok
* = missing extension
x = remove extension
```

## reference

- VT100 User Guide
  - DA – Device Attributes
  - https://vt100.net/docs/vt100-ug/chapter3.html#DA
- VT220 Programmer Reference Manual
  - 4.17.1 Device Attributes (DA)
  - https://vt100.net/docs/vt220-rm/chapter4.html#S4.17.1
- VT520/VT525 Programmer Information
  - DA1—Primary Device Attributes
  - page 5-10 , 164/610
  - https://bitsavers.org/pdf/dec/terminal/vt5xx/EK-VT520-RM_VT520_VT525_Programmer_Information_Jul94.pdf
- DEC STD 070 Video Systems Reference Manual
  - DEVICE ATTRIBUTES (Primary)
  - page 04-17 , 221/1252
  - https://archive.org/embed/bitsavers_decstandar0VideoSystemsReferenceManualDec91_74264381
  - https://vt100.net/manx/details/1,10422
