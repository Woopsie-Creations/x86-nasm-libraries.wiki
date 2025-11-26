# `display.asm`

The `display.asm` file is a library that provides macros to **display sprites on a viewport** in memory. Keep in mind that **it renders using the** [**viewport** library](https://github.com/Woopsie-Creations/x86-nasm-libraries/wiki/Viewport).

The macros are designed to deal with video memory of the `INT 13h - AH = 13h`. The interrupt should be executed **before using** the graphics library.

## 1. `spriteDisplay`
   - Place the sprite onto the viewport.
   - **Arguments**:
     1. Address of the viewport in memory
     2. Address to store the position of the allocated block.
     3. Label to jump to if memory allocation fails.
   - **Usage**: `initViewport 320*200, viewport_allocated_block_pos, AllocationFailed`
     - `viewport_allocated_block_pos` is a *word*
     - `AllocationFailed` is a *label*

spriteDisplay 7
    ; arg1: address of the viewport in memory.
    ; arg2: address of the sprite in memory.
    ; arg3: Y coordinates on the viewport to draw the item. (top left corner of the sprite)
    ; arg4: X coordinates on the viewport to draw the item. (top left corner of the sprite)
    ; arg5: height of the item.
    ; arg6: width of the item.
    ; arg7: is sprite uni-color flag (0 = no, 1 = yes).

---