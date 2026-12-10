# Awe — Omarchy Theme

A dark cosmic theme for [Omarchy](https://omarchy.org) built from the infrared color palette of the **Carina Nebula Complex (Gum 31)** captured in the first images from NASA's **Nancy Grace Roman Space Telescope**.

![Awe Omarchy theme preview](preview.png)

## Install

Install directly from GitHub:

```bash
omarchy theme install https://github.com/xtiang7c0/omarchy-awe-theme.git
```

Once listed in the [Omarchy Theme Registry](https://themes.omarchy.org):

```bash
omarchy theme install awe
```

Then activate it:

```bash
omarchy theme set Awe
```

Omarchy generates all app themes (terminals, Hyprland borders, Neovim, btop, Chromium, Helix, shell bar, lock screen, and boot splash) directly from `colors.toml`.

## Wallpapers

Includes the complete set of NASA's **Nancy Grace Roman Space Telescope** first-light observations — eight high-resolution 16:9 wallpapers, centered and cropped cleanly around each focal object:

| # | Preview | File | Resolution | Subject | Source |
| - | ------- | ---- | ---------- | ------- | ------ |
| 1 | <img src="backgrounds/1-carina-gum31-centered.jpg" width="220" alt="Carina Gum 31 centered" /> | `1-carina-gum31-centered.jpg` | 1960 × 1102 | Carina Nebula — Gum 31 cavity circle-centered | [NASA](https://www.nasa.gov/image-detail/carina-crop/) |
| 2 | <img src="backgrounds/2-carina-nebula-wide.jpg" width="220" alt="Carina Nebula wide field" /> | `2-carina-nebula-wide.jpg` | 2512 × 1413 | Carina Nebula Complex — wide field | [NASA](https://www.nasa.gov/image-detail/carina-crop/) |
| 3 | <img src="backgrounds/3-orion-nebula-centered.jpg" width="220" alt="Orion Nebula centered" /> | `3-orion-nebula-centered.jpg` | 2320 × 1305 | Orion Nebula — Trapezium core centered | [NASA](https://www.nasa.gov/image-detail/orion-crop/) |
| 4 | <img src="backgrounds/4-fornax-a-centered.jpg" width="220" alt="Fornax A galaxy centered" /> | `4-fornax-a-centered.jpg` | 2240 × 1260 | Fornax A galaxy & tidal shells — core centered | [NASA](https://www.nasa.gov/image-detail/fornax-a-crop/) |
| 5 | <img src="backgrounds/5-galactic-center.jpg" width="220" alt="Milky Way Galactic Center" /> | `5-galactic-center.jpg` | 2512 × 1413 | Milky Way Galactic Center | [NASA](https://www.nasa.gov/image-detail/galactic-center-crop/) |
| 6 | <img src="backgrounds/6-abell-3128.jpg" width="220" alt="Abell 3128 galaxy cluster" /> | `6-abell-3128.jpg` | 2512 × 1413 | Abell 3128 galaxy cluster | [NASA](https://www.nasa.gov/image-detail/abell3128-crop/) |
| 7 | <img src="backgrounds/7-large-magellanic-cloud.jpg" width="220" alt="Large Magellanic Cloud" /> | `7-large-magellanic-cloud.jpg` | 1920 × 1080 | Large Magellanic Cloud — twin nebulae framed | [NASA](https://www.nasa.gov/image-detail/lmc-crop/) |
| 8 | <img src="backgrounds/8-coronagraph.jpg" width="220" alt="Roman Coronagraph" /> | `8-coronagraph.jpg` | 2512 × 1413 | Roman Coronagraph instrument view | [NASA](https://www.nasa.gov/image-detail/coronagraph-pie/) |

Cycle wallpapers in Omarchy with `omarchy theme bg next` or `omarchy theme bg-switcher`.

## Palette

Sampled from the Carina Nebula infrared mosaic and tuned for high-contrast dark-mode readability (14.7:1 body text contrast, 8.3:1 accent contrast, 9.8:1 selection contrast):

| Role | Hex | Inspiration |
| ---- | --- | ----------- |
| `background` | `#111624` | Deep space indigo |
| `dark_background` | `#0c101b` | Panel & bar shadow |
| `darker_background` | `#080b12` | Cosmic void |
| `lighter_background` | `#1b2338` | Elevated surface |
| `selection` | `#283656` | Deep sapphire nebula wash |
| `muted` | `#637394` | Interstellar dust haze |
| `foreground` | `#e4e8f2` | Starlight text |
| `accent` / `blue` | `#82b4ea` | Gum 31 glowing blue cavity |
| `cyan` | `#78c8dc` | Ionized nebula core |
| `yellow` | `#e8b96b` | Golden starlight & dust pillars |
| `orange` | `#e38d58` | Copper dust ridges |
| `red` | `#e06c65` | Crimson hydrogen filaments |
| `magenta` | `#b88be0` | Lower-right amethyst star cluster |
| `green` | `#7ec4a0` | Stellar sage tint |
| `brown` | `#a66d4f` | Terracotta dust lanes |
| `hyprland_active_border` | `#82b4ea` → `#e8a862` (45°) | Gum 31 blue to golden dust gradient |

## Credits & License

- **Theme configuration:** MIT License (see [LICENSE](LICENSE)).
- **Wallpapers:** Public-domain imagery from NASA's [Roman First Images](https://www.nasa.gov/romanfirstimages/) release ([official NASA announcement](https://www.nasa.gov/news-release/nasa-releases-first-images-from-nancy-grace-roman-space-telescope/)). Image Credit: NASA, Nancy Grace Roman Space Telescope / STScI. Use of NASA imagery does not imply NASA endorsement.
