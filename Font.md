# `UI/font.asm`

The `font.asm` file is a library that provides alphanumeric characters as sprite variables to be **displayed on a viewport** in memory. Keep in mind that **it renders using** the [**viewport** library](https://github.com/Woopsie-Creations/x86-nasm-libraries/wiki/Viewport) and the [**display** library](https://github.com/Woopsie-Creations/x86-nasm-libraries/wiki/Display).

The sprites are designed to be rendered on video memory of the `INT 13h - AH = 13h`. The interrupt should be executed **before using** the graphics library.

## 1. `FONT_WIDTH & FONT_HEIGHT`
   - The dimensions of the alphanumeric sprites.
   - Values: **5**. 
      - You can change its values locally if you want, though, you'll need to update all the sprites in `font.asm`.

---

## 2. Letters
   - Letters' sprites from A to Z.
   - Named exactly like the letter in CAPS: `Letter A's sprite is 'A'`
      - You can then make a text variable like this: `text dw H,E,L,L,O`

---

## 3. Numbers
   - Numbers' sprites from 0 to 9.
   - Named like the number, with the prefix 'font': `Number 3's sprite is 'font3'`

---

## 4. Special characters
   - Special characters and symbols' sprites which are basically none of the above.
   - Named like the special character (mostly), with the prefix 'font'.
   - Special characters: 
      - Space (` `), sprite name: `fontSpace`
      - Dash (`-`), sprite name: `fontDash`
      - Underscore (`_`), sprite name: `fontUnderS`
      - Slash (`/`), sprite name: `fontSlash`
      - Back Slash (`\`), sprite name: `fontBSlash`
      - Column (`:`), sprite name: `fontColumn`
      - Dot (`.`), sprite name: `fontDot`
      - Comma (`,`), sprite name: `fontComma`
      - Semicolon (`;`), sprite name: `fontSemi`
      - Exclamation Mark (`!`), sprite name: `fontExclMark`
      - Question Mark (`?`), sprite name: `fontQuestMark`

---