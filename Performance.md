Keyglow is meant to be left running all day without anyone noticing it.

| | |
|---|---|
| CPU while animating at 30 frames a second | About 1 to 3% of one core |
| CPU while nothing moves | None. It sleeps, waking only to resend the last frame every 5 seconds |
| Memory | Under 3 MB |
| Settings window | Uses nothing when closed and almost nothing when open and idle |

Almost all of that CPU time is the keyboard driver's USB transfers. Sending one frame to the keyboard takes about 11 ms.

The resend every 5 seconds is there so that another program can't take the keyboard over for long.

## Frame rate

The default is 30 frames a second, and the top bar of the window sets anything from 10 to 60. More frames look smoother, but every frame is one more USB transfer, so the CPU use goes up with them.

## Key presses

A key press is drawn as soon as it arrives instead of waiting for the next frame, so a ripple starts under your finger. Setups without a Ripple or Reactive layer never draw these extra frames.

## On a busy computer

Each frame wakes `keyglowd` about twenty times inside the keyboard driver. When other programs keep every CPU busy, each of those wake-ups has to wait for the running program to finish its turn, and frames and ripples come late.

To avoid that, `keyglowd` asks the kernel for a short time slice of 0.1 ms, which lets it go first when it wakes. It doesn't take any more CPU time, and it needs no root. In a test with two busy programs sharing its CPUs, the time `keyglowd` spent waiting for a CPU went from about 275 ms of every second down to about 3 ms.

This needs Linux 6.12 or newer, and `uname -r` shows which one you have. On an older kernel, `keyglowd` says so once in its log when it starts and otherwise runs as before.

Raising its priority with `nice` doesn't help. Nice levels only rank processes inside the same cgroup, and on Pop!_OS system76-scheduler gives every user service a priority of its own anyway.

## Limits on the service

The login service runs `keyglowd` at low priority with a cap of 15% of one core and 64 MB of memory, so even a bug couldn't take over the computer. You can see the service file at `~/.config/systemd/user/keyglowd.service`.
