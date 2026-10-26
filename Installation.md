## What you need

- A Razer keyboard, laptop or keypad from the [[Supported keyboards]] list.
- The OpenRazer kernel driver, `razerkbd`, and ideally the OpenRazer daemon, which most installs start at login. Keyglow sends its frames through the daemon while it runs, and writes to the driver's files itself while it doesn't (see [[Performance]]).
- Your user in the `plugdev` group, so the daemon or Keyglow can write to the keyboard's lighting files. Check with `id`, and log out and back in after you join the group.
- Read access to the keyboard's input device, for Ripple and Reactive. The logged-in user normally has it already. Without it the lighting still works, but nothing reacts to keys.
- Nothing else lighting this keyboard. Turn OpenRGB, Polychromatic and similar tools off for it, or the two will flicker against each other.
- Linux 6.12 or newer is best. Older kernels work, but frames can lag when the computer is busy (see [[Performance]]).

## From a release

The release download has both programs already built, so you don't need Rust. Download `keyglow-v0.3.0-x86_64-linux.tar.gz` from the [releases page](https://github.com/amansingh909/keyglow/releases/latest), then run:

```sh
tar xf keyglow-v0.3.0-x86_64-linux.tar.gz
cd keyglow-v0.3.0-x86_64-linux
./install.sh --enable
```

The programs were built on Pop!_OS 24.04 and need glibc 2.39 or newer, which Ubuntu 24.04 and later have. `ldd --version` shows yours. On an older system, install from source instead.

Every release also has a `SHA256SUMS` file. Put it next to the download and check it before installing:

```sh
sha256sum -c SHA256SUMS
```

## From source

You need Rust, with `cargo` either in `~/.cargo/bin` or on your PATH. Then:

```sh
git clone https://github.com/amansingh909/keyglow.git
cd keyglow
./install.sh --enable
```

The installer builds a release version first, at low priority and with at most 4 build jobs. Set `CARGO_BUILD_JOBS` to use a different number.

## What the installer does

- Copies `keyglowd` and `keyglow` to `~/.local/bin`.
- Installs the login service at `~/.config/systemd/user/keyglowd.service`.
- Adds Keyglow to your app launcher, with its icon.
- With `--enable`, starts the lighting now and at every login. Without it nothing starts, and you can turn it on later with `systemctl --user enable --now keyglowd`.

## Updating

Download the new release, or run `git pull` in your copy of the source, and run `./install.sh` again. If the lighting is running, it stops it, swaps in the new programs and starts it again. Your setups stay as they are.

## Checking that it runs

```sh
systemctl --user status keyglowd
```

The settings window shows the same thing in its status line, along with whether `keyglowd` can see the keyboard.

## Removing it

```sh
./install.sh --uninstall
```

This stops and disables the service and removes the programs, the service file, the launcher entry and the icon. Your settings in `~/.config/keyglow` are kept. Delete that folder as well if you want them gone.
