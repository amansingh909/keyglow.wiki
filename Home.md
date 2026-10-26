<p align="center">
  <img src="https://github.com/amansingh909/keyglow/raw/main/docs/media/hero.webp" alt="Keyglow lighting a BlackWidow V3 TKL with a cyan to purple wave, twinkles and red ripples" width="100%">
</p>

<p align="center">
  <a href="https://github.com/amansingh909/keyglow/releases/latest"><img src="https://img.shields.io/github/v/release/amansingh909/keyglow?style=for-the-badge&labelColor=111111&color=44D62C&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Linux-44D62C?style=for-the-badge&labelColor=111111&logo=linux&logoColor=white" alt="Linux">
  <a href="https://github.com/sponsors/amansingh909"><img src="https://img.shields.io/badge/sponsor-on%20GitHub-44D62C?style=for-the-badge&labelColor=111111&logo=githubsponsors&logoColor=EA4AAA" alt="Sponsor on GitHub"></a>
</p>

Keyglow lights Razer keyboards on Linux the way Chroma Studio does on Windows. You stack effects as layers and they all play on the keyboard at once, so a colour wave can run underneath while keys twinkle on top and every key you press sends out a ripple.

It is two small programs. `keyglowd` starts at login, runs in the background and draws every frame. `keyglow` is the settings window, and you only open it when you want to change something. Closing it leaves the lighting running.

## Pages

- [[Supported keyboards]] lists every model it runs on and how well key effects fit each one.
- [[Installation]] covers what you need, installing from a release or from source, updating and removing it.
- [[Effects]] lists the nine effects and every setting they have.
- [[Setups and presets]] explains saved setups and opening Razer Chroma Studio presets.
- [[Settings files]] shows where Keyglow keeps its files and how to edit them by hand.
- [[Performance]] is about what it costs to run and how it stays smooth on a busy computer.
- [[Troubleshooting]] has fixes for the usual problems.

## At a glance

| | |
|---|---|
| Keyboards | 92 Razer keyboards, laptops and keypads, tested on the BlackWidow V3 Tenkeyless |
| You need | The OpenRazer driver, ideally its daemon, and your user in the `plugdev` group |
| Root | Not needed to install or run |
| CPU | About 4% of one core while animating through the OpenRazer daemon, 1 to 3% without it, nothing while still |
| Memory | Under 3 MB |
| Tested on | Pop!_OS 24.04 with COSMIC on Wayland |
| License | MIT |

Get the newest version from the [releases page](https://github.com/amansingh909/keyglow/releases/latest).
