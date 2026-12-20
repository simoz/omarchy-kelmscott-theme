# Kelmscott · Omarchy 4

A dark Arts and Crafts theme for Omarchy: indigo-discharge prints after William Morris that look calm and orderly at first glance, with something wrong in every repeat.

[![Kelmscott wallpaper with song thrushes among strawberries](docs/previews/01-thrushes.jpg)](backgrounds/01-thrushes.webp)

## Backgrounds

Nine wallpapers, all 3840 × 2160. Click a preview to open the full-resolution WebP.

| | |
| --- | --- |
| [![Thrushes and strawberries](docs/previews/01-thrushes.jpg)](backgrounds/01-thrushes.webp)<br>Thrushes and strawberries | [![Acanthus scroll](docs/previews/02-acanthus-scroll.jpg)](backgrounds/02-acanthus-scroll.webp)<br>Acanthus scroll |
| [![Willow river](docs/previews/03-willow-river.jpg)](backgrounds/03-willow-river.webp)<br>Willow river | [![Rose arbour](docs/previews/04-rose-arbour.jpg)](backgrounds/04-rose-arbour.webp)<br>Rose arbour |
| [![Fritillaries](docs/previews/05-fritillaries.jpg)](backgrounds/05-fritillaries.webp)<br>Fritillaries | [![Forest](docs/previews/06-forest.jpg)](backgrounds/06-forest.webp)<br>Forest |
| [![Night honeysuckle](docs/previews/07-night-honeysuckle.jpg)](backgrounds/07-night-honeysuckle.webp)<br>Night honeysuckle | [![Lilies and tulips](docs/previews/08-lilies-tulips.jpg)](backgrounds/08-lilies-tulips.webp)<br>Lilies and tulips |
| [![Yellow pattern](docs/previews/09-yellow-pattern.jpg)](backgrounds/09-yellow-pattern.webp)<br>Yellow pattern | |

## Inspiration

William Morris and the Arts and Crafts textiles of the 1880s, above all the indigo-discharge prints made at Merton Abbey: cotton dyed a deep indigo, the pattern bleached out of it, then printed over with madder, weld and indigo-over-weld green. The name comes from Kelmscott Manor, Morris's house on the upper Thames, where thrushes stole the strawberries from his kitchen garden. Thrushes, acanthus, willow, briar roses, fritillaries, a tapestry forest, honeysuckle, lilies and tulips: every design is a strict mirrored repeat with one break in it, and something watching, wilting or crawling among the leaves. The last wallpaper is a nod to Charlotte Perkins Gilman's *The Yellow Wallpaper* (1892). Indigo, unbleached linen, madder and woad carry from the wallpapers into the interface.

<details>
<summary>What hides in each wallpaper (spoilers)</summary>

| Wallpaper | Look for |
| --- | --- |
| Thrushes and strawberries | A thrush that turns to look at you, a strawberry that is an eye, a slug in a half-eaten strawberry, a snail and its trail, a cat's eyes in the dark |
| Acanthus scroll | A fox inside a scroll, a snake winding through the leaves, a stag beetle, a moth, a browned leaf |
| Willow river | A pike just under the surface, an eel along a bough, a dragonfly nymph, a cloud of midges, a rotting lily bud |
| Rose arbour | A bird facing you, a spider in its web, a wasp nest, thorns curled like claws, withered roses |
| Fritillaries | A snake's head among the bells, a toad in the grass, a molehill, withered bells, ants climbing a stem |
| Forest | A hare looking out at you, wolf eyes in the canopy, a stag among the branches, a raven with a ring, bracket fungus on a trunk |
| Night honeysuckle | A bat hanging among the leaves, a hawk-moth at a flower, eyes in the dark, a rotting tulip, moth eggs under a leaf |
| Lilies and tulips | A crab spider inside a lily, a caterpillar on a leaf, a beetle in a bud, a tulip blown open, pollen fallen like soot |
| Yellow pattern | Seed heads that stare back, two moths on the flowers, a small tear, a patch rubbed thin along the wall |

</details>

## Installation

Run this command on your Omarchy 4 machine:

```sh
omarchy theme install https://github.com/simoz/omarchy-kelmscott-theme
```

Installing from the repository includes the full shell styling in `shell.toml`. To switch back, select your previous theme from Omarchy's theme menu.

## Shell

Indigo surfaces, unbleached-linen text and madder borders carry through the bar, menus, launcher, notifications and authentication dialogs. Selected rows use a solid woad background. The bar sets linen text on indigo (`#1F2A3F`), which also tints the mist Omarchy lays behind a clear bar. `shell.toml` defines the appearance; personal shell settings take precedence.

## Desktop previews

Captured live on **Omarchy 4.6.0** at 1744 × 981: the overview uses Acanthus scroll, the other screenshots Thrushes and strawberries. Click a screenshot to open it at full size.

[![Kelmscott with git log, Neovim and the terminal palette](preview.png)](preview.png)

| Desktop | Terminal |
| --- | --- |
| [![Kelmscott desktop with Thrushes and strawberries](docs/screenshots/desktop.webp)](docs/screenshots/desktop.webp) | [![Kelmscott terminal palette](docs/screenshots/terminal.webp)](docs/screenshots/terminal.webp) |
| **Omarchy menu** | |
| [![Kelmscott Omarchy menu](docs/screenshots/menu.webp)](docs/screenshots/menu.webp) | |

## Palette

![Kelmscott palette](docs/palette.svg)

| Role | Color |
| --- | --- |
| Indigo background | `#151D2C` |
| Indigo surfaces and bar | `#1F2A3F` |
| Unbleached-linen text | `#E9E0CA` |
| Madder accent | `#E07F6C` |
| Weld yellow | `#DDBD62` |
| Woad selection | `#34456A` |
| Secondary text | `#BDB5A0` |

`colors.toml` contains the complete palette, including bright terminal variants.

Opaque-color contrast: primary text 12.85:1 on the background; primary text 7.25:1 on selection; secondary text 7.04:1 on indigo surfaces; bar text 10.94:1. Every text and terminal color exceeds 4.5:1 on all background surfaces.

## Compatibility

The theme uses the Omarchy 4 central palette format. Omarchy generates application configurations from its [official templates](https://github.com/omacom/omarchy/tree/quattro/default/themed); `shell.toml` customizes the shared shell surfaces.

## Image credits

Artwork created for Kelmscott with OpenAI image generation (`gpt-image-2`). Wallpapers are 3840 × 2160, with no post-generation upscaling; gallery previews are reduced copies. The designs are original, made in the manner of William Morris, and are not reproductions of Morris & Co. patterns. The [prompt for each wallpaper](docs/prompts/README.md) is included.

## License

See the [MIT License](LICENSE).
