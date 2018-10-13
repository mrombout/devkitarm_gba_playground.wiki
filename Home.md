Welcome to the devkitarm_gba_playground wiki!

# Palette

Colors in the palette are stored in a 16 bit format, using 5 bits for each color, the first bit is left unused. The bit format is `xbbbbbgggggrrrrr`.

| Color | HEX      | Bin                  |
| ----- | -------- | -------------------- |
| Red   | `0x001F` | `0b0000000000011111` |
| Green | `0x03E0` | `0b0000001111100000` |
| Blue  | `0x7C00` | `0b0111110000000000` |

The simplest way to get a color into the palette using `libgba` is to use the following line:

```
SPRITE_PALETTE[1] = RGB8(255, 0, 0);
```