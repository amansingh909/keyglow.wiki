Keyglow works with every Razer keyboard, laptop and keypad that the OpenRazer driver can light key by key: 92 models under 94 USB IDs. It finds yours by its USB ID and sizes every frame to that model's light grid, using the same grid sizes as OpenRazer.

Only the BlackWidow V3 Tenkeyless has been tested so far. Everything else here should work but hasn't been tried, so if you have one of these, please [open an issue](https://github.com/amansingh909/keyglow/issues) and say how it went, even if it all just works.

## Finding your model

Run `lsusb` and look for a line with `1532:`, which is Razer's vendor ID. The four characters after it are your keyboard's USB ID in the tables below. The status line at the bottom of the settings window also shows the name of the model Keyglow found.

## How well key effects fit

Ripple and Reactive need to know where each key sits. Keyglow uses Razer's standard key grid for that, the same one OpenRazer's own ripple uses:

- Full-size keyboards (6 × 22) and tenkeyless ones (6 × 18) follow it, so key effects should start from the right key, number pad included.
- Compact keyboards, laptops and keypads have grids of their own. On those, some keys may light the wrong spot or nothing at all.
- Keyboards lit in zones instead of key by key, such as the Ornata V3, show the effects across their zones.

The effects that don't follow keys (Static, Breathing, Spectrum, Wave, Wheel, Starlight and Fire) work the same on all of them.

## Keyboards (55)

| Model | USB ID | Light grid |
|---|---|---|
| BlackWidow 2019 | `1532:0241` | 6 × 22 |
| BlackWidow Chroma | `1532:0203` | 6 × 22 |
| BlackWidow Chroma (Overwatch) | `1532:0211` | 6 × 22 |
| BlackWidow Chroma Tournament Edition | `1532:0209` | 6 × 22 |
| BlackWidow Chroma V2 | `1532:0221` | 6 × 22 |
| BlackWidow Elite | `1532:0228` | 6 × 22 |
| BlackWidow Essential | `1532:0237` | 6 × 22 |
| BlackWidow Ultimate 2016 | `1532:0214` | 6 × 22 |
| BlackWidow V3 | `1532:024e` | 6 × 22 |
| BlackWidow V3 Mini HyperSpeed (Wired) | `1532:0258` | 5 × 16 |
| BlackWidow V3 Mini HyperSpeed (Wireless) | `1532:0271` | 5 × 16 |
| BlackWidow V3 Pro (Wired) | `1532:025a` | 6 × 22 |
| BlackWidow V3 Pro (Wireless) | `1532:025c` | 6 × 22 |
| BlackWidow V3 Tenkeyless **(tested)** | `1532:0a24` | 6 × 18 |
| BlackWidow V4 | `1532:0287` | 8 × 23 |
| BlackWidow V4 75% | `1532:02a5` | 6 × 16 |
| BlackWidow V4 Mini Hyperspeed (Wired) | `1532:02b9` | 5 × 14 |
| BlackWidow V4 Mini Hyperspeed (Wireless) | `1532:02ba` | 5 × 14 |
| BlackWidow V4 Pro | `1532:028d` | 8 × 23 |
| BlackWidow V4 Tenkeyless HyperSpeed (Wired) | `1532:02d7` | 6 × 18 |
| BlackWidow V4 Tenkeyless HyperSpeed (Wireless) | `1532:02d5` | 6 × 18 |
| BlackWidow V4 X | `1532:0293` | 6 × 22 |
| BlackWidow X Chroma | `1532:0216` | 6 × 22 |
| BlackWidow X Chroma Tournament Edition | `1532:021a` | 6 × 22 |
| BlackWidow X Ultimate | `1532:0217` | 6 × 22 |
| Cynosa Chroma | `1532:022a` | 6 × 22 |
| Cynosa Chroma Pro | `1532:022c` | 6 × 22 |
| Cynosa V2 | `1532:025e` | 6 × 22 |
| DeathStalker Chroma | `1532:0204` | zones |
| DeathStalker V2 | `1532:0295` | 6 × 22 |
| DeathStalker V2 Pro (Wired) | `1532:0292` | 6 × 22 |
| DeathStalker V2 Pro (Wireless) | `1532:0290` | 6 × 22 |
| DeathStalker V2 Pro TKL (Wired) | `1532:0298` | 6 × 17 |
| DeathStalker V2 Pro TKL (Wireless) | `1532:0296` | 6 × 17 |
| Huntsman | `1532:0227` | 6 × 22 |
| Huntsman Elite | `1532:0226` | 9 × 22 |
| Huntsman Mini | `1532:0257` | 5 × 15 |
| Huntsman Mini (JP) | `1532:0269` | 5 × 15 |
| Huntsman Mini Analog | `1532:0282` | 5 × 15 |
| Huntsman Tournament Edition | `1532:0243` | 6 × 18 |
| Huntsman V2 | `1532:026c` | 6 × 22 |
| Huntsman V2 Analog | `1532:0266` | 8 × 22 |
| Huntsman V2 Tenkeyless | `1532:026b` | 6 × 18 |
| Huntsman V3 Pro | `1532:02a6` | 6 × 22 |
| Huntsman V3 Pro 8KHz | `1532:02cf` | 6 × 22 |
| Huntsman V3 Pro Mini | `1532:02b0` | 5 × 15 |
| Huntsman V3 Pro TKL | `1532:02a7` | 6 × 22 |
| Ornata | `1532:021f` | 6 × 22 |
| Ornata Chroma | `1532:021e` | 6 × 22 |
| Ornata V2 | `1532:025d` | 6 × 22 |
| Ornata V3 | `1532:028f` | zones |
| Ornata V3 | `1532:02a1` | zones |
| Ornata V3 Tenkeyless | `1532:02a3` | zones |
| Ornata V3 X | `1532:0294` | zones |
| Ornata V3 X | `1532:02a2` | zones |

## Laptops (36)

| Model | USB ID | Light grid |
|---|---|---|
| Blade (Late 2016) | `1532:0224` | 6 × 16 |
| Blade 14 (2021) | `1532:0270` | 6 × 16 |
| Blade 14 (2022) | `1532:028c` | 6 × 16 |
| Blade 14 (2023) | `1532:029d` | 6 × 16 |
| Blade 14 (2024) | `1532:02b6` | 6 × 16 |
| Blade 14 (2025) | `1532:02c5` | 6 × 16 |
| Blade 15 (2018) | `1532:0233` | 6 × 16 |
| Blade 15 (2018) Mercury | `1532:0240` | 6 × 16 |
| Blade 15 (2019) Advanced | `1532:023a` | 6 × 16 |
| Blade 15 (2023) | `1532:029e` | 6 × 16 |
| Blade 15 (Mid 2019) Mercury White | `1532:0245` | 6 × 16 |
| Blade 15 Advanced (2020) | `1532:0253` | 6 × 16 |
| Blade 15 Advanced (Early 2021) | `1532:026d` | 6 × 16 |
| Blade 15 Advanced (Early 2022) | `1532:028a` | 6 × 16 |
| Blade 15 Advanced (Mid 2021) | `1532:0276` | 6 × 16 |
| Blade 15 Studio Edition (2019) | `1532:024d` | 6 × 16 |
| Blade 16 (2023) | `1532:029f` | 6 × 16 |
| Blade 16 (2025) | `1532:02c6` | 6 × 17 |
| Blade 17 (2022) | `1532:028b` | 6 × 16 |
| Blade 17 Pro (Early 2021) | `1532:026e` | 6 × 16 |
| Blade 17 Pro (Mid 2021) | `1532:0279` | 6 × 16 |
| Blade 18 (2023) | `1532:02a0` | 6 × 16 |
| Blade 18 (2024) | `1532:02b8` | 6 × 16 |
| Blade 18 (2025) | `1532:02c7` | 6 × 19 |
| Blade Advanced (Late 2019) | `1532:024b` | 6 × 16 |
| Blade Pro (2017) | `1532:0225` | 6 × 25 |
| Blade Pro (2019) | `1532:0234` | 6 × 16 |
| Blade Pro (Early 2020) | `1532:0256` | 6 × 16 |
| Blade Pro (Late 2016) | `1532:0210` | 6 × 22 |
| Blade Pro (Late 2019) | `1532:024c` | 6 × 16 |
| Blade Pro FullHD (2017) | `1532:022f` | 6 × 25 |
| Blade Stealth | `1532:0205` | 6 × 22 |
| Blade Stealth (Late 2016) | `1532:0220` | 6 × 16 |
| Blade Stealth (Late 2017) | `1532:0232` | 6 × 16 |
| Blade Stealth (Mid 2017) | `1532:022d` | 6 × 16 |
| Blade Stealth (QHD) | `1532:020f` | 6 × 16 |

## Keypads (3)

| Model | USB ID | Light grid |
|---|---|---|
| Orbweaver Chroma | `1532:0207` | 5 × 22 |
| Tartarus Pro | `1532:0244` | zones |
| Tartarus V2 | `1532:022b` | 4 × 6 |
