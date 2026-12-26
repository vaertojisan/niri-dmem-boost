# niri-dmem-boost

Keeps `dmem.low` raised on the cgroup of the focused niri window, so the focused
app/game doesn't have its GPU VRAM reclaimed while you're using it. `dmem` is
the kernel's device-memory cgroup controller; the VRAM region comes from the GPU
driver (e.g. `nvidia/…/vidmem`).

It listens to niri's JSON event stream (`niri msg --json event-stream`), sets
`dmem.low` to the values from `/sys/fs/cgroup/dmem.capacity` on the focused
window's cgroup, and resets it to 0 when focus moves away or the service exits.
Only cgroups under `app.slice` are touched.

## Requirements

- systemd (user services)
- niri (`niri msg --json event-stream`)
- python3
- xdotool — needed for X11 apps running under `xwayland-satellite`; niri only
  reports the satellite's pid, so the script asks X who actually has focus
- Linux 7.3+ with the dmem cgroup controller: `dmem` must be listed in
  `/sys/fs/cgroup/cgroup.controllers` and `/sys/fs/cgroup/dmem.capacity` must
  exist. 7.3 is the first release with the full VRAM protection semantics; older
  kernels only have the controller. `dmemcg-booster` populates the capacity.
- a GPU driver that exposes a dmem region (NVIDIA open kernel module 615+,
  amdgpu 6.15+, xe 6.14+)

## Installation

The script goes under `$HOME/.local/bin/niri-dmem-boost` and the user-level
systemd service under `$HOME/.config/systemd/user/niri-dmem-boost.service`.

From a clone of this repo:

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
install -m755 local/bin/niri-dmem-boost ~/.local/bin/niri-dmem-boost
install -m644 config/systemd/user/niri-dmem-boost.service ~/.config/systemd/user/niri-dmem-boost.service
systemctl --user daemon-reload
systemctl --user enable --now niri-dmem-boost.service
```

Check it:

```bash
systemctl --user status niri-dmem-boost.service
journalctl --user -u niri-dmem-boost.service -f
```

After editing the script or unit, reinstall and `systemctl --user restart niri-dmem-boost.service`.

## Options

Normally run by the service with no arguments. For manual debugging:

```bash
niri-dmem-boost -d          # verbose logging
niri-dmem-boost --dry-run   # log what it would write, change nothing
niri-dmem-boost --allow-any # also boost cgroups outside app.slice
niri-dmem-boost -n SOCKET   # explicit niri IPC socket (default: $NIRI_SOCKET)
```

## Caveats

- If niri doesn't report a pid for the focused window (X11 windows), xdotool is
  used to resolve the real X client. Without xdotool, X11 apps won't be boosted.
- Cgroups outside `app.slice` are skipped unless `--allow-any` is passed.

---

## Why not use niri-focused-booster?

Simple, 1Naim/niri-focused-booster may work for some (can't verify), but I have for whatever reason never been able to get it working on base-arch, regardless of whether I install it via the AUR, or build it myself. Likely an issue with the rust-tooling and the latest niri-git, however, I never bothered troubleshooting it enough to verify it. Regardless, this seems to work fine and does the exact same thing niri-focused-booster does, and shouldn't have issues with the latest niri-git (non-release).
