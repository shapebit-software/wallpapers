# ShapeBit wallpapers

The wallpapers of [ShapeBit OS](https://github.com/shapebit-software/os), the
originals. The OS includes this repository as a Git submodule at
`packages/wallpaper/backgrounds`; its build checks every wallpaper, installs
each picture as a high-quality JPEG with a small preview, and stops with a
message at a mistake (`packages/wallpaper/pictures/build.py` there).

## Two kinds

- **A picture** is one wallpaper: a PNG or JPEG at the top level, named in
  lowercase words joined by hyphens. Its title is its name's words:
  `pebbles.png` is "Pebbles".
- **An adaptive wallpaper** is a folder with a `wallpaper.json` and its
  pictures, each a state. The OS shows the state that fits the season, the
  time of day, and the place where the computer is, by its time zone, and
  fades to the next as they change. A folder without a `wallpaper.json` is a
  mistake.

## wallpaper.json

The [schema](https://github.com/shapebit-software/os/blob/main/packages/wallpaper/pictures/wallpaper-1.schema.json)
describes it; with its `$schema`, an editor checks a manifest while you
write it. Four Seasons':

```json
{
  "$schema": "https://raw.githubusercontent.com/shapebit-software/os/main/packages/wallpaper/pictures/wallpaper-1.schema.json",
  "version": 1,
  "title": "Four Seasons",
  "authors": ["Marcin Syngajewski"],
  "states": { "pattern": "{place}-{season}-{time}.png", "complete": true },
  "transitions": {
    "default": { "style": "crossfade", "seconds": 60 },
    "chosen": { "style": "crossfade", "seconds": 0.4 }
  }
}
```

- `states` is a **pattern**, the pictures named by their conditions, or a
  **list** of states, each `{ "id", "image", "when" }`, or a moving one, an
  `animation`, an animated WebP, or a `video`, a WebM looping without sound,
  with a `poster`, a still of it, which the build makes from its first frame
  if it has none. It moves only on the wallpaper itself, and keeps still with
  Reduce motion, while locked, behind a window in full screen, and on a
  battery under 30%:

  ```json
  "states": [
    { "image": "meadow-morning.png", "when": { "sun": 10 } },
    { "image": "meadow-noon.png", "when": { "sun": 50 } },
    { "image": "meadow-night.png", "when": { "time": "night" } }
  ]
  ```

  With `complete`, every combination of a pattern's words must be there,
  but Antarctica.
- `when`, the conditions, any of:

  | Condition | Values |
  | --- | --- |
  | `season` | `spring` `summer` `autumn` `winter` |
  | `time` | `day` `night` |
  | `continent` | `africa` `antarctica` `asia` `australia` `europe` `north-america` `south-america` |
  | `area` | `north` (Nordic countries, Greenland, Canada, Alaska, Siberia, Mongolia), `desert` (North Africa, the Middle East, Central Asia), `tropics` (Southeast Asia, India, Central America, the Caribbean, the Amazon, tropical Africa, the Pacific islands) |
  | `sun` | The sun's height in degrees: of the states with one, the nearest to the real sun's shows |
  | `clock` | From and to by the local clock, such as `["06:00", "09:00"]` |

  A pattern's placeholders are `{season}`, `{time}`, `{continent}`,
  `{area}`, and `{place}`, a continent or an area. The season comes first,
  then the time of day, then the area, then the continent; a state without
  a condition fits any.
- `transitions`: how the next state comes in: `default`, as the light and
  the seasons change; `chosen`, when the person chooses the wallpaper; each
  a `style` and `seconds`. The styles: `crossfade` fades it in, `dissolve` in
  grains, `wipe` from the bottom up, and `blur` blurs the one before away.
  `between` sets one change apart, the first whose `from` and `to`
  conditions the two states have, with a style of its own or a clip, a WebM
  (VP9 or AV1) in the folder, played once, ending as the next state begins:

  ```json
  "transitions": {
    "default": { "style": "dissolve", "seconds": 60 },
    "chosen": { "style": "crossfade", "seconds": 0.4 },
    "between": [
      { "from": { "time": "day" }, "to": { "time": "night" }, "video": "sunset.webm" }
    ]
  }
  ```
- `layers`: pictures with transparency, PNGs, drawn over the state shown,
  in order, while the wallpaper changes, each shown while its `when` fits:
  one that moves along a `path` of `[x, y]` points by the sun, its start at
  sunrise and its end at sunset, `size` its width as a share of the
  screen's, stepping each `every` minutes and gliding over `glide` seconds;
  one that fades by the sun's height, none at the first and all at the
  second; or one that fills the screen, such as land in front of the sun:

  ```json
  "layers": [
    { "image": "sun.png", "when": { "time": "day" }, "size": 0.08, "every": 15, "glide": 4,
      "move": { "by": "sun", "path": [[0.1, 0.75], [0.5, 0.2], [0.9, 0.75]] } },
    { "image": "stars.png", "fade": { "sun": [-2, -12] } },
    { "image": "hills.png" }
  ]
  ```
- `focus`: the point kept in view when the pictures are cropped to the
  screen, `[x, y]` from 0 to 1.

Pictures are 3840 × 2160 PNGs.

## Changing a wallpaper

1. Add or change it here, and commit.
2. In the OS repository, update the submodule to that commit
   (`git -C packages/wallpaper/backgrounds pull`), and commit that. The OS's
   build and tests check the wallpapers.

## License

Everything in this repository is licensed under
[CC BY-SA 4.0](LICENSE).
