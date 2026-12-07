# Words to Bits

An interactive website that follows a word or phrase through a computer in 7 steps: characters, Unicode numbers, UTF-8 bytes, binary, memory, electricity and the CPU. A bonus scene then sends it across the world through an undersea cable.

Made for students aged 14 to 16 as an MYP Design project.

**Live site:** https://romanyakhimovich-collab.github.io/words-to-bits/

## How to use

- Type anything (a name, a number or an emoji) and press Enter.
- Move between steps with the ← → keys or the Back and Next buttons.
- Click a bit in step 4 to flip it and watch the letter change.
- Switch **Effects** to Simple if there is too much movement.

## Technical notes

- One self-contained `index.html` with no build step and no dependencies (fonts load from Google Fonts).
- Respects `prefers-reduced-motion`.

Facts from the Unicode Standard, RFC 3629 (UTF-8) and the Intel 64 and IA-32 Software Developer’s Manual. Made with HTML, CSS and JavaScript, with help from an AI assistant (Claude).
