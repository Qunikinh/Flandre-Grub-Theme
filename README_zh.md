# Flandre Scarlet GRUB Theme

![预览](preview.jpg)

## 安装

```bash
chmod +x ./install.sh
sudo ./install.sh
```

- 2560×1600（16:10）用 `2560x1600`；2560×1440 用 `2560x1440`；4K 用 `3840x2160`。不传参数会自动检测，建议显式传：
```bash
sudo ./install.sh 2560x1600
```
- 背景图由使用超分和去字工具处理过，共8个分辨率。16:10 版本从原图右侧裁 258px，保留左侧红框/城堡，右侧 Remilia 竖排标题会被裁掉，16:9 版本保留完整构图。

## 故障排除

### 字体显示不正确

如果你能看到背景图，但字体显示为 GRUB 默认字体（小号等宽字体），通常是因为安装时字体生成步骤失败。可以尝试以下方案：

#### 方案一：使用字体工具重新运行安装（推荐）

安装 GRUB 字体工具（如果尚未安装）：

```bash
# Ubuntu/Debian
sudo apt install grub2-common
# Fedora/RHEL/CentOS
sudo dnf install grub2-tools
# Arch Linux
sudo pacman -S grub
```

重新运行安装脚本：

```bash
sudo ./install.sh
```

#### 方案二：手动重新生成字体

如果上面的方法不起作用，可以手动重新生成字体文件：

```bash
cd /usr/share/grub/themes/flandre
sudo grub-mkfont -s 16 -o dersu_uzala_brush_16.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 54 -o dersu_uzala_brush_54.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 60 -o dersu_uzala_brush_60.pf2 "Dersu Uzala brush.ttf"
sudo grub-mkfont -s 16 -o fira_code_16.pf2 "FiraCode-Regular.ttf"
sudo grub-mkfont -s 20 -o fira_code_20.pf2 "FiraCode-Regular.ttf"
```

根据显示器分辨率不同，某些字体大小可能看起来偏大或偏小。

更新 GRUB 配置：

```bash
sudo update-grub
# 或者在某些系统上：
sudo grub-mkconfig -o /boot/grub/grub.cfg
# 或者：
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

#确认字体文件存在：
ls -la /usr/share/grub/themes/flandre/*.pf2
```

### 主题不加载

- 确认 `/etc/default/grub` 中设置了 `GRUB_TERMINAL_OUTPUT="gfxterm"`
- 检查 `/etc/default/grub` 中的主题路径是否正确（应为 `/usr/share/grub/themes/flandre/theme.txt`）
- 使用 sudo 权限运行安装脚本

## 上游资源

- **角色**：フランドール・スカーレット，出自《东方Project》，版权归 **上海アリス幻樂団 /**（ZUN）。
- **Omokage GRUB Theme**（本仓库沿用它的 `install.sh` 结构和字体）：https://github.com/CECHAMO81/Omokage_Grub_Theme 。
- **背景图**：https://v.douyin.com/jL7EO1ZoiqQ/ 。