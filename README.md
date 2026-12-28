# niri-dmem-boost

Keeps `dmem.low` raised on the cgroup of the focused niri window, so the focused
app or game doesn't have its GPU VRAM reclaimed while you're using it. `dmem`
is the kernel's device-memory cgroup controller; the VRAM region comes from the
GPU driver (e.g. `nvidia/.../vidmem`).

It listens to niri's JSON event stream (`niri msg --json event-stream`), sets
`dmem.low` to the values from `/sys/fs/cgroup/dmem.capacity` on the focused
window's cgroup, and resets it to 0 when focus moves away or the service exits.
Only cgroups under `app.slice` are touched.

It also raises `dmem.low` on `session.slice` (where `niri.service` runs) to the
same capacity at startup, and puts it back to 0 on exit if the value is still
its own. `dmemcg-booster` protects `app.slice` to the whole of VRAM but leaves
`session.slice` at 0, so under VRAM pressure the compositor's buffers would be
the preferred eviction target (NVIDIA's driver leaks the evicted texture path
into host RAM). Protecting `session.slice` puts the compositor on a par with
`app.slice`, like `gnome-vram-booster`'s `VRAM_PROTECT_SESSION`.

## Requirements

- systemd (user services)
- niri (`niri msg --json event-stream`)
- `dmemcg-booster` (AUR): enables the dmem controller in the user slice,
  populates `dmem.capacity` and sets `app.slice` to the whole of VRAM. Without
  it `dmem.capacity` is empty and the script exits at startup.
- python3 (stdlib only; no extra Python packages)
- xdotool, libx11 and libxres: needed for X11 apps running under
  `xwayland-satellite`. Niri only reports the satellite's pid, so the script
  asks X who actually has focus. xdotool resolves the pid via `_NET_WM_PID`;
  for clients that don't set it (xeyes, xmessage, ...), it falls back to XRes.
- Linux 7.3+ with the dmem cgroup controller: `dmem` must be listed in
  `/sys/fs/cgroup/cgroup.controllers` and `/sys/fs/cgroup/dmem.capacity` must
  exist. 7.3 is the first release with the full VRAM protection semantics;
  older kernels only have the controller.
- a GPU driver that exposes a dmem region (NVIDIA open kernel module 615+,
  amdgpu 6.15+, xe 6.14+)

## Installation

### Arch Linux (PKGBUILD)

The PKGBUILD installs the script to `/usr/bin/niri-dmem-boost` and the user
unit to `/usr/lib/systemd/user/niri-dmem-boost.service`, and pulls in the
dependencies above.

From a clone of this repo:

```bash
makepkg -si
systemctl --user daemon-reload
systemctl --user enable --now niri-dmem-boost.service
```

If you previously installed manually, remove the old copies first so they don't
shadow the package:

```bash
rm ~/.local/bin/niri-dmem-boost ~/.config/systemd/user/niri-dmem-boost.service
```

### Manual install

The script goes under `$HOME/.local/bin/niri-dmem-boost` and the user-level
systemd service under `$HOME/.config/systemd/user/niri-dmem-boost.service`.

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
install -m755 local/bin/niri-dmem-boost ~/.local/bin/niri-dmem-boost
install -m644 config/systemd/user/niri-dmem-boost.service ~/.config/systemd/user/niri-dmem-boost.service
systemctl --user daemon-reload
systemctl --user enable --now niri-dmem-boost.service
```

### Checking it

```bash
systemctl --user status niri-dmem-boost.service
journalctl --user -u niri-dmem-boost.service -f
```

After editing the script or unit, reinstall (or rebuild the package) and run
`systemctl --user restart niri-dmem-boost.service`.

## Options

Normally run by the service with no arguments. For manual debugging:

```bash
niri-dmem-boost -d                    # verbose logging
niri-dmem-boost --dry-run             # log what it would write, change nothing
niri-dmem-boost --allow-any           # also boost cgroups outside app.slice
niri-dmem-boost --no-protect-session  # don't raise dmem.low on session.slice
niri-dmem-boost -n SOCKET             # explicit niri IPC socket (default: $NIRI_SOCKET)
```

## Caveats

- For X11 windows, niri only reports the pid of `xwayland-satellite`. xdotool
  resolves the real client (or XRes if the window has no `_NET_WM_PID`).
  Without xdotool, X11 apps won't be boosted.
- Cgroups outside `app.slice` are skipped unless `--allow-any` is passed.

## Why not use niri-focused-booster?

1Naim/niri-focused-booster does the same job in Rust and is on the AUR. The
0.3.0 release pins `niri-ipc = "=26.4.0"` at build time. On niri-git (26.04+399
here), the newer `TouchpadToggled` event is not in that crate, so the event
stream fails to deserialize and the process exits silently. This script reads
the raw JSON event stream and ignores events it does not know, so new niri
events cannot break it.
