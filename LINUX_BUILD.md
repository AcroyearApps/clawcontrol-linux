# ClawControl Linux Build Guide

This guide covers building and installing ClawControl on Linux systems.

## Overview

ClawControl for Linux is distributed in multiple formats:
- **AppImage** - Portable, run-anywhere executable
- **.deb** - For Debian/Ubuntu-based distributions
- **.rpm** - For Red Hat/Fedora-based distributions
- **tar.gz** - Generic tarball for any distribution

## Building from Source

### Prerequisites

Ensure you have the following installed:

```bash
# Node.js 20+ and npm
node --version  # Should be v20.0.0 or higher

# Required build tools
npm install
```

### Build Commands

```bash
# Build all Linux targets
npm run build:linux

# Build specific formats
npm run build:linux:appimage   # Creates .AppImage
npm run build:linux:deb        # Creates .deb package
npm run build:linux:rpm        # Creates .rpm package
npm run build:linux:tar        # Creates .tar.gz archive
```

Build outputs will be in the `release/` directory.

## Installation

### AppImage (Recommended for Portable Use)

1. Download the `.AppImage` file
2. Make it executable:
   ```bash
   chmod +x ClawControl-1.0.1.AppImage
   ```
3. Run it:
   ```bash
   ./ClawControl-1.0.1.AppImage
   ```

**Optional:** Move to a system location for global access:
```bash
sudo mv ClawControl-1.0.1.AppImage /usr/local/bin/clawcontrol
sudo chmod +x /usr/local/bin/clawcontrol
clawcontrol  # Run from anywhere
```

### Debian/Ubuntu (.deb)

Install using dpkg:
```bash
sudo dpkg -i clawcontrol_1.0.1_amd64.deb
sudo apt-get install -f  # Fix any dependency issues
```

Or install with gdebi (handles dependencies automatically):
```bash
sudo gdebi clawcontrol_1.0.1_amd64.deb
```

Uninstall:
```bash
sudo apt remove clawcontrol
```

### Red Hat/Fedora (.rpm)

Install using dnf:
```bash
sudo dnf install clawcontrol-1.0.1.x86_64.rpm
```

Or using rpm:
```bash
sudo rpm -i clawcontrol-1.0.1.x86_64.rpm
```

Uninstall:
```bash
sudo dnf remove clawcontrol
```

### Tarball (.tar.gz)

1. Extract the archive:
   ```bash
   tar -xzf clawcontrol-1.0.1.tar.gz
   ```

2. Run the executable:
   ```bash
   ./clawcontrol-1.0.1/clawcontrol
   ```

3. Optional - Install system-wide:
   ```bash
   sudo cp -r clawcontrol-1.0.1 /opt/
   sudo ln -s /opt/clawcontrol-1.0.1/clawcontrol /usr/local/bin/clawcontrol
   ```

## CachyOS-Specific Notes

CachyOS is an Arch-based distribution optimized for performance. ClawControl works great on CachyOS!

### Installation on CachyOS

**Option 1: AppImage (Easiest)**
```bash
# Download and run
chmod +x ClawControl-1.0.1.AppImage
./ClawControl-1.0.1.AppImage
```

**Option 2: Build from AUR (Future)**
An AUR package may be available in the future:
```bash
yay -S clawcontrol
# or
paru -S clawcontrol
```

**Option 3: Build from Source**
```bash
git clone https://github.com/dreamofspirals/clawcontrol-linux.git
cd clawcontrol-linux
npm install
npm run build:linux:appimage
```

### CachyOS Optimization Tips

1. **Use the BORE scheduler**: ClawControl benefits from CachyOS's BORE scheduler for responsive UI
2. **Memory allocation**: The app uses ~200-400MB RAM during normal operation
3. **Wayland support**: ClawControl runs natively on Wayland (CachyOS default)
4. **Faster builds**: Use `npm run build:linux` with `makepkg -j$(nproc)` for parallel compilation

### Troubleshooting on CachyOS

**Issue: AppImage won't run**
```bash
# Install FUSE if not present
sudo pacman -S fuse2

# Or extract and run without FUSE
./ClawControl-1.0.1.AppImage --appimage-extract
./squashfs-root/AppRun
```

**Issue: Wayland rendering issues**
```bash
# Force XWayland mode
QT_QPA_PLATFORM=xcb ./ClawControl-1.0.1.AppImage
```

**Issue: Permission denied on /dev/ttyUSB***
```bash
# Add user to dialout group for serial device access
sudo usermod -a -G dialout $USER
# Log out and back in for changes to take effect
```

## Desktop Integration

All package formats include a `.desktop` file for application menu integration.

**Manual desktop entry creation:**
```bash
cat > ~/.local/share/applications/clawcontrol.desktop << 'EOF'
[Desktop Entry]
Name=ClawControl
Comment=Desktop client for OpenClaw AI assistant
Exec=/path/to/ClawControl-1.0.1.AppImage
Icon=/path/to/icon.png
Type=Application
Categories=Office;Network;
StartupWMClass=ClawControl
EOF
```

Update desktop database:
```bash
update-desktop-database ~/.local/share/applications/
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CLAWCONTROL_GATEWAY_URL` | Override default gateway URL |
| `CLAWCONTROL_DEBUG` | Enable debug logging |
| `ELECTRON_ENABLE_LOGGING` | Enable Electron logging |

## System Requirements

- **OS**: Linux kernel 4.15+ (5.x recommended)
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 500MB for installation
- **Display**: X11 or Wayland
- **Network**: Internet connection for AI features

## Support

- **GitHub Issues**: https://github.com/dreamofspirals/clawcontrol-linux/issues
- **Original Project**: https://github.com/jakeledwards/ClawControl

## License

MIT License - See LICENSE file for details.
