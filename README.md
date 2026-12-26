# niri-dmem-boost

A simple python script put under "$HOME/.local/bin/niri-dmem-boost" along with a user level systemd service put under "$HOME/.config/systemd/user/niri-dmem-boost.service"
Once copied over, simply run:

```bash
systemctl --user enable niri-dmem-boost
systemctl start niri-dmem-boost
```

**Requirements:**

- systemd
- dmemcg
- recent kernel

---

## Why not use niri-focused-booster?

Simple, 1Naim/niri-focused-booster may work for some (can't verify), but I have for whatever reason never been able to get it working on base-arch, regardless of whether I install it via the AUR, or build it myself. Likely an issue with the rust-tooling and the latest niri-git, however, I never bothered troubleshooting it enough to verify it. Regardless, this seems to work fine and does the exact same thing niri-focused-booster does, and shouldn't have issues with the latest niri-git (non-release).
