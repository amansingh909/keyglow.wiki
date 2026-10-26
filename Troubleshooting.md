Start with the log. It's short, and it never contains your key presses:

```sh
journalctl --user -u keyglowd
```

## The window says the keyboard isn't found

- Check that your model is on the [[Supported keyboards]] page. `lsusb` shows its USB ID.
- Check that the OpenRazer driver is loaded with `lsmod | grep razerkbd`.
- Check that you're in the `plugdev` group with `id`. After joining it, log out and back in.
- Unplug the keyboard and plug it back in. `keyglowd` looks for it again every 2 seconds.

The status line at the bottom of the window also shows how the frames reach the keyboard: `through the OpenRazer daemon`, or the driver's folder under `/sys` while the daemon isn't running. Check the daemon with `systemctl --user status openrazer-daemon`. If it runs but can't be used, the status line says why after `OpenRazer daemon not used:`, and `keyglowd` tries it again later.

## Other Razer devices change while Keyglow runs

OpenRazer's effect sync is on, and it hands the keyboard's custom mode on to your other Razer devices, such as a mouse, with every frame. Turn effect sync off in Polychromatic, or set `sync_effects_enabled = False` in `~/.config/openrazer/razer.conf` and restart the daemon. The status line at the bottom of the window says when sync is on.

## The lighting flickers or keeps changing back

Another program is lighting the keyboard as well. Turn OpenRGB, Polychromatic or any other lighting tool off for this keyboard. The OpenRazer daemon on its own is fine.

## Ripple and Reactive don't react to keys

`keyglowd` can't read the keyboard's key events. Your user needs read access to the `usb-Razer_*event-kbd` links for your keyboard in `/dev/input/by-id` and the devices they point to. The desktop usually gives the logged-in user that access, and joining the `input` group is another way to get it.

Also check that the setup has a Ripple or Reactive layer that is switched on, with its opacity above 0.

## The keyboard goes dark when the screen locks

OpenRazer dims the keyboard for the screen saver, and `keyglowd` pauses until the brightness comes back. It lights up again when you unlock.

## The lights lag when I type fast

- Check `uname -r`. On Linux 6.12 or newer Keyglow stays on time even when the computer is busy (see [[Performance]]).
- Thick ripple rings overlap when you type fast and can fill the keyboard with one colour. Turning down Ring thickness keeps them apart.

## A ripple starts from the wrong key

Key positions come from Razer's standard key grid. Full-size and tenkeyless keyboards follow it, so there it's a bug, and the fix is one line in `crates/keyglow-core/src/keymap.rs`. Compact keyboards, laptops and keypads can differ from it (see [[Supported keyboards]]). Either way, please [open an issue](https://github.com/amansingh909/keyglow/issues) that says which keyboard and which key.

## The downloaded programs won't start

They need glibc 2.39 or newer, and `ldd --version` shows yours. On an older system, install from source instead (see [[Installation]]).

## Changes in the window don't reach the keyboard

Look at the status line at the bottom of the window. If `keyglowd` isn't running, start it with:

```sh
systemctl --user enable --now keyglowd
```

If it is running, its log says why it couldn't use the settings.
