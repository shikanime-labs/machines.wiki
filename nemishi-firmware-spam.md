<!-- owner: Automata | zone: technical | purpose: Silencing the raspberrypi-firmware download spam on nemishi. -->
# raspberrypi-firmware Spam on nemishi

## Message Origin

`raspberrypi-firmware soc@...: Request 0x0003xxxx returned status 0x00000000` is
emitted by `drivers/firmware/raspberrypi.c` at the `dev_err` path, lines 118-126 on current
mainline. The mailbox transaction succeeded with no timeout, but the VPU returned
`RPI_FIRMWARE_STATUS_REQUEST` with value 0x00000000 instead of `RPI_FIRMWARE_STATUS_SUCCESS`
with value 0x80000000. The kernel returns `-EINVAL` and logs it. The cause is a kernel<->VPU
clock-ID mismatch on the Pi 5 bcm2712, recurring ~9.5 msg/s in a SET/GET clock-rate poll loop. Benign: no crash, no timeout, no
data loss. The clock still works.

## No Fix From `consoleLogLevel=4`

The message is `dev_err` -> **KERN_ERR at priority 3**. The kernel only echoes a
message to the console when `priority < console_loglevel`. `consoleLogLevel=4`
sets the console threshold to 4, so priority-3 ERR is still printed.
`consoleLogLevel=4` is _already set_ in `modules/nixos/hardware/rpi.nix:17` and
the spam continues -- so that knob cannot silence this line. That prior
recommendation in t_89d70263 is ineffective for this exact message.

## No Clean Userspace Mute

- `loglevel=3`, the same as `consoleLogLevel=3`, WOULD stop the console/serial echo because
  3 < 3 is false. But it also hides _every_ ERR-level console message, and it does NOT
  remove the lines from the ring buffer. They still appear in `dmesg` /
  `journalctl -k -f`, and the format pasted above is ring-buffer output. On nemishi,
  serial-console ERR visibility is part of the operator's recovery discipline,
  so silencing all ERR is risky.
- journald has no per-message kernel drop; `MaxLevelStore` is global and would
  also discard real errors.
- A kernel patch to downgrade this one `dev_err` to `dev_dbg` is out-of-scope
  for this repo and contradicts the "no firmware/kernel change without fallback
  media" rule for nemishi.

## Remediation Options

1. Leave it. Benign noise, and operation is unaffected. This is the recommendation unless the
   volume causes a real problem.
2. Pursue the root cause: align the kernel/firmware clock-ID handling on Pi 5 through a kernel
   or `hardware.raspberry-pi.firmware` version bump. This is the only
   change that actually removes the message -- but it is a firmware/kernel
   change on a safety-critical host and needs the operator's fallback-media
   sign-off first.

## Open Decision

The choice is open. If option 2 wins, a follow-up task will bump the kernel/firmware pin on
nemishi behind the usual recovery gates.
