# Flandre Scarlet GRUB Theme

![Preview](preview.jpg)

## Installation

```bash
chmod +x ./install.sh
sudo ./install.sh
```

- For 2560×1600 (16:10) use `2560x1600`; for 2560×1440 use `2560x1440`; for 4K use `3840x2160`. If omitted, it auto-detects; passing it explicitly is recommended:

```bash
sudo ./install.sh 2560x1600
```

- The background was processed with upscaling and text-removal tools; there are 8 resolutions in total. The 16:10 version crops 258 px from the right of the original, keeping the red frame/castle on the left; the vertical Remilia title on the right will be cropped; the 16:9 version keeps the full composition.

## Troubleshooting

### Fonts Not Displaying Correctly

If you can see the background image but the fonts appear as the default GRUB font (small monospace), it is usually because the font generation step failed during installation. Try the following:

#### Option 1: Re-run the installation with the font tools (Recommended)

Install the GRUB font tools (if not already installed):

```bash
# Ubuntu/Debian
sudo apt install grub2-common
# Fedora/RHEL/CentOS
sudo dnf install grub2-tools
# Arch Linux
sudo pacman -S grub
```

Re-run the installation script:

```bash
sudo ./install.sh
```

#### Option 2: Manually regenerate the fonts

If the above does not work, manually regenerate the font files:

```bash
cd /usr/share/grub/themes/flandre
sudo grub-mkfont -s 16 -o dersu_uzala_brush_16.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 54 -o dersu_uzala_brush_54.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 60 -o dersu_uzala_brush_60.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 16 -o fira_code_16.pf2 "FiraCode-Regular.ttf"
sudo grub-mkfont -s 20 -o fira_code_20.pf2 "FiraCode-Regular.ttf"
```

Depending on your monitor resolution, some font sizes may appear larger or smaller.

Update the GRUB configuration:

```bash
sudo update-grub
# or on some systems:
sudo grub-mkconfig -o /boot/grub/grub.cfg
# or:
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Confirm the font files exist:
ls -la /usr/share/grub/themes/flandre/*.pf2
```

### Theme Not Loading

- Make sure `GRUB_TERMINAL_OUTPUT="gfxterm"` is set in `/etc/default/grub`
- Check that the theme path in `/etc/default/grub` is correct (it should be `/usr/share/grub/themes/flandre/theme.txt`)
- Run the installation script with sudo privileges

## Upstream Resources

- **Character**: Flandre Scarlet (フランドール・スカーレット), from Touhou Project; copyright Team Shanghai Alice / 上海アリス幻樂団 (ZUN).
- **Omokage GRUB Theme** (this repo reuses its `install.sh` structure and fonts): https://github.com/CECHAMO81/Omokage_Grub_Theme.
- **background pic**：https://v.douyin.com/jL7EO1ZoiqQ/.