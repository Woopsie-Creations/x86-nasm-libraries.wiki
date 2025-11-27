# `Graphics/display.asm`

The `display.asm` file is a library that provides macros to **display sprites on a viewport** in memory. Keep in mind that **it renders using the** [**viewport** library](https://github.com/Woopsie-Creations/x86-nasm-libraries/wiki/Viewport).

The macros are designed to deal with video memory of the `INT 13h - AH = 13h`. The interrupt should be executed **before using** the graphics library.

## 1. `spriteDisplay`
   - Place a sprite onto the viewport.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.
     2. Address of the sprite in memory.
     3. Y coordinates on the viewport to draw the item. (top left corner of the sprite).
     4. X coordinates on the viewport to draw the item. (top left corner of the sprite).
     5. Height of the sprite.
     6. Width of the sprite.
     7. Is sprite uni-color flag (0 = no, 1 = yes).
   - **Usage**: `spriteDisplay viewport_allocated_block_pos, sprite, y_coordinates, x_coordinates, sprite_height, sprite_width, FALSE`
     - `viewport_allocated_block_pos` is a *word variable*
     - `sprite` is an *array of word variables*, containing hexadecimal values for colors
     - `y_coordinates` is a *word variable*
     - `x_coordinates` is a *word variable*
     - `sprite_height` is a *word variable*
     - `sprite_width` is a *word variable*
     - `FALSE` is a *constant variable*, equals 0

---

## 2. `textDisplay`
   - Place a text (an array of letters' sprites) onto the viewport.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.
     2. Address of the sprite in memory.
     3. Length of the text (number of letters).     
     4. Y coordinates on the viewport to draw the item. (top left corner of the sprite).
     5. X coordinates on the viewport to draw the item. (top left corner of the sprite).
     6. Height of the sprite.
     7. Width of the sprite.
   - **Usage**: `textDisplay viewport_allocated_block_pos, text, 5, y_coordinates, x_coordinates, sprite_height, sprite_width`
     - `viewport_allocated_block_pos` is a *word variable*
     - `text` is an *array of sprite variables*
     - `y_coordinates` is a *word variable*
     - `x_coordinates` is a *word variable*
     - `sprite_height` is a *word variable*
     - `sprite_width` is a *word variable*

---