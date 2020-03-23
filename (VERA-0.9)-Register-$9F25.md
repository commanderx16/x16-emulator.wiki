# VERA 0.9 Register $9F25: CTRL

$9F25 is the VERA I/O control register. It is used to assign the functionality of registers $9F20-$9F22 (ADDR_LO/MID/HIGH) and registers $9F29-$9F2C (the display composer registers). It can also reset the VERA to its initialization default settings.

CTRL uses the following bit pattern: %A00000BC

|Bit|Name|Description|
|-|-|-|
|A|Reset|When a "1" is written here, the VERA resets to its initialization default settings.|
|B|DCSEL|Toggles the behavior of the display composer registers|
|C|ADDRSEL|Toggles the behavior of the ADDR registers|

## Controlling the address registers

When ADDRSEL is set to 0, any reads or writes to $9F20-$9F22 will refer to the VRAM address used by $9F23 (DATA0). When ADDSEL is set to 1, instead, any reads and writes to $9F20-$9F22 will refer to the VRAM address used by $9F24 (DATA1).

One reason for two DATA registers is to quickly copy VRAM data from one location to another. Consider the following example, which copies the "X" logo at startup from the top-left corner, to the top-right:

### BASIC

```BASIC
10 FOR I=0 TO 6
20 POKE$9F25,0 : REM THE VERA NORMALLY STARTS THIS WAY, BUT LET'S BE CERTAIN.
30 POKE$9F20,0
40 POKE$9F21,I : REM THE SCREEN IS 256 BYTES "WIDE", WE CAN USE THE MID ADDRESS BYTE AS OUR ROW
50 POKE$9F22,$10
60 POKE$9F25,1 : REM NOW LET'S CONFIGURE $9F24
70 POKE$9F20,138 : REM 138 = 69TH COLUMN
80 POKE$9F21,I
90 POKE$9F22,$10
100 FOR J=0 TO 21:A=PEEK($9F23):POKE$9F24,A:NEXT J
110 NEXT I
```
(See note about using [POKE vs. VPOKE](https://github.com/commanderx16/x16-emulator/wiki/(VERA-0.9)-Getting-Started#why-use-poke-instead-of-vpoke))

### 6502

```ASM
    ldy #0
copy_line:
    stz $9F25
    stz $9F20
    sty $9F21
    lda #$10
    sta $9F22
    lda #1
    sta $9F25
    lda #138
    sta $9F20
    sty $9F21
    lda #$10
    sta $9F22
    ldx #22
copy_byte:
    lda $9F23
    sta $9F24
    dex
    bne copy_byte
    iny
    cpy #7
    bne copy_line

    rts
```

## Controlling the display composer registers

When DCSEL is set to 0, any reads and writes to $9F29-$9F2C will operate based on following table:

|Register|Name|Description|
|-|-|-|
|$9F29|DC_VIDEO|Sets output mode and global layer/sprite visibility, and holds the current NTSC field|
|$9F2A|DC_HSCALE|Sets the horizontal scaling|
|$9F2B|DC_VSCALE|Sets the vertical scaling|
|$9F2C|DC_BORDER|Sets the border color|

When DCSEL is set to 1, these registers change to the following:

|Register|Name|Description|
|-|-|-|
|$9F29|DC_HSTART|The horizontal start of the display area, divided by 4|
|$9F2A|DC_HSTOP|The horizontal stop of the display area, divided by 4|
|$9F2B|DC_VSTART|The vertical start of the display area, divided by 2|
|$9F2C|DC_VSTOP|The vertical stop of the display area, divided by 2|

If we wanted to adjust the size of the display area and change the color of the border, that would necessitate toggling DCSEL:

### BASIC

```BASIC
10 REM LET'S ADJUST THE DISPLAY AREA
20 POKE$9F25,2
30 POKE$9F29,10 : POKE$9F2A,150 : POKE$9F2B,20 : POKE$9F2C,220
40 REM NOW LET'S CHANGE THE BORDER COLOR
50 POKE$9F25,0
60 POKE$9F2C,3
```

### 6502

```ASM
; Let's adjust the display area
lda #2
sta $9F25 ; Setting DCSEL so we can adjust the system display area.
lda #10
sta $9F29
lda #150
sta $9F2A
lda #20
sta $9F2B
lda #220
sta $9F2C
; Now let's adjust the border color
stz $9F25 ; Clearing DCSEL so $9F2C refers to the border color, not vertical stop.
lda #3
sta $9F2C
```