# `Graphics/viewport.asm`

The `viewport.asm` file is a library that provides macros to **manage and display a viewport** in memory. 
It includes functionality for **memory allocation, deallocation, and rendering**.

The macros are designed to deal with video memory of the `INT 13h - AH = 13h`. 
The interrupt should be executed **before using** the graphics library.

## 1. `initViewport`
   - Initializes the viewport by allocating a memory block.
   - **Arguments**:
     1. Resolution's size in bytes (e.g: 320 * 200 is the default resolution size of DOSBox).
     2. Address to store the position of the allocated block.
     3. Label to jump to if memory allocation fails.
   - **Usage**: `initViewport 320*200, viewport_allocated_block_pos, AllocationFailed`
     - `viewport_allocated_block_pos` is a *word variable*
     - `AllocationFailed` is a *label*

---

## 2. `deallocationViewport`
   - Deallocates the memory block used for the viewport.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.
     2. Label to jump to if memory deallocation fails.
   - **Usage**: `deallocationViewport viewport_allocated_block_pos, DeallocationFailed`
     - `viewport_allocated_block_pos` is a *word variable*
     - `DeallocationFailed` is a *label*

---

## 3. `displayPixelBlock` 
-- *can be used, but not necessary for a viewport use* --
   - Displays a block of the viewport on the screen.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.

---

## 4. `displayViewport`
   - Displays the entire viewport on the screen by splitting the task into multiple blocks.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.
     2. Screen's size in bytes (e.g., `SCREEN_HEIGHT * SCREEN_WIDTH`).
   - **Usage**: `displayViewport viewport_allocated_block_pos, 320*200`
     - `viewport_allocated_block_pos` is a *word variable*

---

## 5. `clearViewport`
   - Clears the viewport by setting all pixels to a color.
   - **Arguments**:
     1. Address where the position of the allocated block is stored.
     2. Color's hexadecimal code.
     3. Screen's size in bytes (e.g: `SCREEN_HEIGHT * SCREEN_WIDTH`).
   - **Usage**: `clearViewport viewport_allocated_block_pos, 0x00, 320*200`
     - `viewport_allocated_block_pos` is a *word variable*
     - `0x00` is *color black in hexadecimal*
