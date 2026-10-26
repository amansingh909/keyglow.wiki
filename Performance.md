Keyglow is meant to be left running all day without anyone noticing it.

| | |
|---|---|
| CPU while animating at 30 frames a second | About 4% of one core through the OpenRazer daemon, counting the daemon and the session bus. About 1 to 3% without the daemon |
| CPU while nothing moves | None. It sleeps, waking only to resend the last frame every 5 seconds |
| Memory | Under 3 MB |
| Settings window | Uses nothing when closed and almost nothing when open and idle |

Most of that CPU time goes into getting each frame to the keyboard. Through the daemon, `keyglowd` itself uses about 0.4%, the daemon most of the rest, and a frame reaches the keyboard in about 14 ms. Without the daemon, `keyglowd` does the USB transfers itself and a frame takes about 10 ms.

The resend every 5 seconds is there so that another program can't take the keyboard over for long.

## Through the OpenRazer daemon

OpenRazer keeps its daemon's D-Bus interface stable for other programs. The driver's files under `/sys` are only meant for the daemon, and they can change in any OpenRazer release. So `keyglowd` sends its frames through the daemon whenever it runs, and only writes to the files while it doesn't. If the daemon starts later or restarts, the frames move over to it within a couple of seconds.

`keyglowd` still reads the keyboard's brightness from the driver's folder, to pause while the screen saver has it dimmed, because the daemon doesn't report it then. It never writes there while the daemon runs. If that file ever changes, the lighting just keeps running while the screen is locked.

The daemon path costs about 3% of one core more at 30 frames a second, and about 4 ms more per frame. You can see which path is in use on the status line at the bottom of the window: it says `through the OpenRazer daemon`, or names the driver's folder.

## Frame rate

The default is 30 frames a second, and the top bar of the window sets anything from 10 to 60. More frames look smoother, but every frame is one more USB transfer, so the CPU use goes up with them.

## Key presses

A key press is drawn as soon as it arrives instead of waiting for the next frame, so a ripple starts under your finger. Setups without a Ripple or Reactive layer never draw these extra frames.

## On a busy computer

Each frame wakes the program that sends it about twenty times inside the keyboard driver: the OpenRazer daemon, or `keyglowd` while the daemon isn't running. When other programs keep every CPU busy, each of those wake-ups has to wait for the running program to finish its turn, and frames and ripples come late.

To avoid that, `keyglowd` asks the kernel for a short time slice of 0.1 ms, which lets it go first when it wakes. It doesn't take any more CPU time, and it needs no root. In a test with two busy programs sharing its CPUs, the time `keyglowd` spent waiting for a CPU went from about 275 ms of every second down to about 3 ms.

Through the daemon, those wake-ups happen in the daemon's own process instead, which `keyglowd` leaves as it is. In a test with every core busy, the slowest frame took under 30 ms on either path.

This needs Linux 6.12 or newer, and `uname -r` shows which one you have. On an older kernel, `keyglowd` says so once in its log when it starts and otherwise runs as before.

Raising its priority with `nice` doesn't help. Nice levels only rank processes inside the same cgroup, and on Pop!_OS system76-scheduler gives every user service a priority of its own anyway.

## Limits on the service

The login service runs `keyglowd` at low priority with a cap of 15% of one core and 64 MB of memory, so even a bug couldn't take over the computer. You can see the service file at `~/.config/systemd/user/keyglowd.service`.
