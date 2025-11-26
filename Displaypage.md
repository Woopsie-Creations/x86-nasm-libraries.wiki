# `display.asm`

The `display.asm` file is a library that provides macros to **display sprites on a viewport** in memory. Keep in mind that **it renders using the** [**viewport** library](https://github.com/Woopsie-Creations/x86-nasm-libraries/wiki/Viewportpage).

The macros are designed to deal with video memory of the `INT 13h - AH = 13h`. The interrupt should be executed **before using** the graphics library.

