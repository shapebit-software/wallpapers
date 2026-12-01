# ShapeBit wallpapers

The wallpapers of [ShapeBit OS](https://github.com/shapebit-software/os): the
original pictures, as PNGs. The OS includes this repository as a Git
submodule at `packages/wallpaper/backgrounds`, and its build installs each
picture as a high-quality JPEG (`packages/wallpaper/pictures/build.py` there).

## Layout

- A picture at the top level is one wallpaper, named by its file name:
  `pebbles.png` is "Pebbles".
- A folder is one adaptive wallpaper, named by the folder: `four-seasons/` is
  "Four Seasons". Its pictures' file names say when and where each shows.

File names are lowercase words joined by hyphens. In an adaptive wallpaper,
each word is one of these, in any order:

| Kind | Words |
| --- | --- |
| Season | `spring` `summer` `autumn` `winter` |
| Continent | `africa` `asia` `australia` `europe` `north-america` `south-america`, and `antarctica` |
| Area | `north`, `desert`, `tropics`: where the landscape is not its continent's |
| Time of day | `day` `night` |

For example `four-seasons/europe-winter-night.png`. The OS shows the picture
that fits the season, the time of day, and the place where the computer is,
by its time zone; how it picks is in the OS's
`packages/wallpaper/Wallpaper/adaptive.js`. Four Seasons has every season by
day and by night for each continent and area: 72 pictures.

## Changing a picture

1. Add or replace it here, with a name as above, and commit.
2. In the OS repository, update the submodule to that commit
   (`git -C packages/wallpaper/backgrounds pull`, then commit the change).
   The OS's tests check the names and that Four Seasons is complete.

Pictures are 3840 × 2160 PNGs.

## License

The pictures are licensed under
[CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) ([REUSE.toml](REUSE.toml)).
