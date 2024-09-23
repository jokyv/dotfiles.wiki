# Arch installation

- Download Arch ISO from the following [link](https://archlinux.org/download/).
- Verify the integrity of the ISO image.

- Write the ISO into a USB drive using the command:

```console
dd bs=4M if=path/to/archlinux-version-x86_64.iso of=/dev/sdx conv=fsync oflag=direct status=progress
```

- For more detailed instructions on [link](https://wiki.archlinux.org/title/USB_flash_installation_medium).
- Boot computer with the USB drive plugged in.
- Press F2 or F7 to go to bios and choose to boot from the USB.
- Check if you have internet

```console
ping -c 3 archlinux.org
```

- if no internet follow instructions on this [link](https://wiki.archlinux.org/index.php/Iwd#iwctl) or follow the commands below.

```console
iwctl
device list
station wlan0 connect <wifi name>
# enter password to connect
exit
```

- Enable parallel downloads by uncommenting the `ParallelDownloads`
- Also uncomment `Color` and `VerbosePkgLists` at:

```console
sudo nvim /etc/pacman.conf
```

### Installation - Option 1

```console
archinstall
```

- Follow on screen instructions with end outcome like the below:

![Arch installation](images/archinstallation.png)

Some notes to consider:

- Add needed packages: `git neovim`
- Go for bare minimum desktop enviroment.
- Rest of packages will be installed with my bootstrap script.
- At the end just `reboot`.

### Installation - Option 2

[Manual Arch Configuration](https://github.com/jokyv/arch_installation/wiki/Manual_Installation)

## Install WM, suggested applications and my configs

```
cd dot/.install
./system_bootstrap.sh
```
