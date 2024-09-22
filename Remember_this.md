## Niri WM on Nvidia

> [!IMPORTANT]
> Niri wm does not work on Nvidia out of the box. Follow the below steps to fix that:

- Add to grub the following `sudo nvim /etc/default/grub`
- `GRUB_CMDLINE_LINUX_DEFAULT="quiet udev.log_priority=3 nvidia-drm.modeset=1"`\
- Run command `sudo update_grub`

## Helix runtime folder

### If you install helix with nix

- Runtime folder needs to symlinked from `/nix/store/xyz-helix/lib` to `/nix/store/xyz-helix/bin`.

### If you install helix via brew or pacman

- Uncomment the Helix env at `shell/.exports` file.

## How do i clone my dotfile wiki?

- Run `git clone git@github.com:jokyv/dotfiles.wiki.git`

> **_NOTE:_** You must have at least one page to be able to clone the wiki repo.

## Nix Home Manager

### Remember to do this after installation:

- `sudo systemctl enable nix-daemon`
- Add jokyv to nix-users

### I am using nix home manager for everything that:

- was installed using `paru` before such as `brave`.
- was installed using `cargo` before such as `dprint` or `trash`.
- was ihstalled with `git clone` and `cargo install` such as `helix`

> [!NOTE]
> Therefore i do NOT need to use `paru` or `cargo`.
