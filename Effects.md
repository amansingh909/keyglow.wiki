<p align="center">
  <img src="https://github.com/amansingh909/keyglow/raw/main/docs/media/effects.webp" alt="All nine effects, each running on its own keyboard" width="100%">
</p>

## How layers work

A setup is a stack of layers. Each layer runs one effect over the whole keyboard, and Keyglow mixes the layers from the bottom up. The window lists them with the top layer first.

Every layer has an **On** switch, to hide it without deleting it, and an **Opacity** slider from 0 to 100%. At 50% opacity, half of whatever is below shows through.

Starlight, Reactive and Ripple only colour the keys they are lighting, so the layers below show everywhere else. The other six effects cover every key, so they work best at the bottom of the stack or with their opacity turned down. You can have as many layers as you like, and use the same effect more than once.

Speed works the same way for every effect: at 1 it runs one cycle every 20 seconds, and at 100 it runs one cycle a second. Changing a setting while an effect runs doesn't restart it, so a wave carries on from where it was.

## Static

One colour on every key.

| Setting | Range | Default |
|---|---|---|
| Colour | Any colour | White |

## Breathing

The whole keyboard fades in and out. With two colours it switches colour on every breath. With Random it picks a new colour for every breath.

| Setting | Range | Default |
|---|---|---|
| Palette | 1 or 2 colours, or Random | `#03FFFA` |
| Speed | 1 to 100 | 30 |

## Spectrum

The whole keyboard cycles through the rainbow.

| Setting | Range | Default |
|---|---|---|
| Speed | 1 to 100 | 30 |

## Wave

Bands of colour slide across the keyboard.

| Setting | Range | Default |
|---|---|---|
| Palette | 2 to 16 colours, or Rainbow | `#03FFFA`, `#55007F` |
| Speed | 1 to 100 | 40 |
| Direction | 0 to 359°, or the Left, Right, Up and Down buttons | 0° |
| Band width | 2 to 36 keys | 18 keys |

At 0° the wave moves left to right, at 90° bottom to top, at 180° right to left and at 270° top to bottom. Band width is how wide one colour band is, so a wider band looks calmer.

## Wheel

The colours turn around the middle of the keyboard.

| Setting | Range | Default |
|---|---|---|
| Palette | 2 to 16 colours, or Rainbow | Rainbow |
| Speed | 1 to 100 | 30 |
| Turning | Clockwise or anticlockwise | Clockwise |

## Starlight

Random keys light up and fade out.

| Setting | Range | Default |
|---|---|---|
| Palette | 1 to 16 colours, or Random | Random |
| Density | 1 to 100 | 30 |
| Fade time | 100 to 10,000 ms | 1,200 ms |

Density is how many keys twinkle at once, and fade time is how long each star lasts.

## Reactive

A key lights up when you press it, then fades. Pressing it again while it is still lit starts it over.

| Setting | Range | Default |
|---|---|---|
| Palette | 1 to 16 colours, or Random | White |
| Fade time | 100 to 10,000 ms | 800 ms |

## Ripple

A ring spreads out from every key you press and fades as it travels.

| Setting | Range | Default |
|---|---|---|
| Palette | 1 to 16 colours, or Random | White |
| Speed | 1 to 100 | 50 |
| Reach | 1 to 36 keys | 12 keys |
| Ring thickness | 0.5 to 6.0 keys | 1.5 keys |

At speed 50 a ring travels about 9 keys a second, from 2 keys a second at 1 up to 40 at 100. Reach is how far it goes before it is gone. When you type fast, thick rings overlap and can fill the keyboard with one colour, and a thinner ring keeps them apart.

## Fire

Flickering flames rise from the bottom row.

| Setting | Range | Default |
|---|---|---|
| Palette | 1 to 16 colours, coolest first and hottest last | Red, orange, yellow |
| Speed | 1 to 100 | 50 |
| Height | 1 to 100% | 60% |

Height is how far up the keyboard the flames reach.

## Settings for the whole setup

The top bar of the window has two more sliders. **Brightness** goes from 0 to 100% and dims every layer together. **Frame rate** goes from 10 to 60 frames a second, with 30 as the default. More frames look smoother and cost more CPU time (see [[Performance]]).

## Picking colours

Click any colour in a layer to open the picker under it. You can pick one of the quick colours, drag the strips for colour, vividness and brightness, or type or paste a hex code such as `#03FFFA`. The keyboard follows while you drag.
