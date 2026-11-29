# Cobblefont

A small pixel font for people who are still learning to read. It was drawn for
[Cobblespoons](https://cobblespoons.snowdrop.quest), a cosy game about a stray kitten, and it is free for
anyone to use.

![Cobblefont: the alphabet, the numbers and two sentences](specimen.png)

## What is in it

| file | what it is |
|---|---|
| `cobblefont.fnt` and `cobblefont.png` | the font, as a BMFont text file and its picture. Keep the two together |
| `cobblefont.aseprite` | the drawing the font is made from, one letter per 9 x 15 cell on the `letters` layer |
| `LICENSE` | the SIL Open Font License 1.1 |

97 characters: `A` to `Z`, `a` to `z`, `0` to `9`, every mark on an English keyboard, the multiplication
sign and the long dash. Accented letters and curly quotes are not drawn yet.

## The shapes

- A small letter's body is 5 pixels wide and 6 tall. Tall letters and capitals stand 3 above it, and tails hang
  4 below. A line is 16 pixels.
- Schoolbook letters: a one-storey `a` and `g`, and a foot on `l`, `t` and `d`.
- Look-alikes are kept apart: `I` has bars, `1` has a flag and no base, `0` is narrower than `O`.
- The `q` has a straight tail with a one-pixel flag. The flag sits under the letter that follows, so "qu" has no
  hole in it.

## Using it in Godot 4

1. Copy `cobblefont.fnt` and `cobblefont.png` into your project, side by side.
2. Select `cobblefont.fnt`, open the Import dock, set **Scaling Mode** to whole multiples only (`scaling_mode=1`
   in the `.import` file) and reimport.
3. Use it as the font of a Label or of your Theme, at size 12.

It is a picture font, so it is sharp only at whole multiples of its own size: 12 is 1x, 24 is 2x, 36 is 3x.

For wider letter or word spacing, wrap it in a `FontVariation` and change **Extra Spacing**:

```gdscript
var spaced := FontVariation.new()
spaced.base_font = load("res://fonts/cobblefont.fnt")
spaced.spacing_glyph = 1  # extra pixels between letters
spaced.spacing_space = 2  # extra pixels on every space
$Label.add_theme_font_override("font", spaced)
```

Any other engine or tool that reads BMFont text files can use the same two files.

## Changing it

Open `cobblefont.aseprite` and draw on the `letters` layer. The layers whose names start with `_` are guides and
a sample, not part of the font. The `.fnt` in this repository was built from the sheet by a script that lives in
the game's own project, so after changing a letter you will need to export the picture and update the `.fnt`
yourself.

## Licence

[SIL Open Font License 1.1](LICENSE). In plain words:

- Use it in your game or any other project, including ones you sell.
- Change it and pass it on, as long as it stays under this same licence.
- Do not sell the font by itself.

You do not have to ask and you do not have to credit us in your game. Keep the `LICENSE` file with the font
files when you pass them on.

If you would like to credit it anyway, thank you: *Cobblefont by Lady Snowdrop, with Claude (Snowdrop Quest)*.
