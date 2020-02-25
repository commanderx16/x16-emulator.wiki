# Registers $9F23 and $9F24 (and $9F25)

Reading and writing memory on the VERA is very straightforward: Write the low, middle, and high bytes of the VRAM address to registers $9F20, $9F21, and $9F22, respectively, with your automatic address increment value set in the upper 4 bits of register $9F22. Then read or write data on register $9F23. $9F23 is VERA_DATA0 in the [VERA Programmer's Reference](https://github.com/commanderx16/x16-docs/blob/master/VERA%20Programmer's%20Reference.md), and $9F20-$9F22 set the VRAM address for VERA_DATA0.

But what about VERA_DATA1, on $9F24?

## $9F25 selects which VERA_DATA register we're talking about on $9F20-$9F22

To configure the VRAM address on $9F24, first write $01 to $9F25. Now, the VRAM address in $9F20-$9F22 refers to VERA_DATA1 on $9F24. Write the low, middle, and high bytes of the VRAM address, just as if we were setting the VRAM address for $9F23. Then read or write data on register $9F24.

We can still read or write data on $9F23 - its configuration has remained untouched, and it will continue to behave as it did before setting up $9F24. To go back to configuring $9F23, simply write $00 to $9F25. At this point, $9F24 will continue to behave as we had configured it, while we can change the configuration of $9F23.

## But why?

This is generally useful anytime you want to read or write data at some location in VRAM and then continue reading or writing where you had previously left off. For instance, your program might normally use VERA_DATA0 to read and write, and reserve VERA_DATA1 for use during [interrupts](https://github.com/commanderx16/x16-emulator/wiki/(ASM-Programming)-Interrupts-and-interrupt-handling).

In some special cases, you may wish to rapidly copy a block of data from one location in VRAM to another, such as if you need to copy sprite data in a game because one enemy type has left the screen and you're compacting VRAM so that adding new enemy types at the end of used memory can be done quickly. In this case, you might setup VERA_DATA0 to point to the VRAM you want to copy from, setup VERA_DATA1 to point to the VRAM you want to copy to, and then repeatedly read VERA_DATA0 and write to VERA_DATA1 for how many bytes need to be copied.

## $9F25's Other Purpose

While we're on the subject, $9F25 can perform one other task. If you write $80 to $9F25, the VERA will restore all of its internal settings to their defaults, including (or perhaps most notably) the color palette.