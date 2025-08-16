# Installation Guide

This guide explains how to install Nimf on various Linux distributions.

## 🚀 Automatic Installation (Recommended)

### One-Line Installation

Automatic installation script available for all supported distributions:

```bash
# Using curl
curl -fsSL https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo bash

# Or using wget
wget -qO- https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo -E bash -
```

**Automatic Installation Script Features:**
- ✅ Automatic distribution detection and appropriate package installation
- ✅ **Automatic ibus conflict resolution** (disables ibus-daemon)
- ✅ Automatic environment variable setup for all desktop environments
- ✅ Sets Nimf as the default input method
- ✅ ARM64 architecture support

## 🔧 Manual Installation

### Ubuntu, Debian, LinuxMint

#### GitHub Releases Download (Recommended)
```bash
# Download latest release (e.g., Ubuntu 24.04)
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf_1.4.0-1_amd64.deb

# Install package
sudo dpkg -i nimf_*.deb
sudo apt-get install -f  # Resolve dependencies

# Configure input method
im-config -n nimf
```

#### Using APT Repository
```bash
# Add HamoniKR repository
wget -qO- https://pkg.hamonikr.org/add-hamonikr.apt | sudo -E bash -

# Install core package
sudo apt install nimf

# Add multilingual support (optional)
sudo apt install nimf-i18n

# Configure input method
im-config -n nimf
```

### Arch Linux, Manjaro

#### Package Installation
```bash
# Download latest release
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1-any.pkg.tar.zst

# Install package
sudo pacman -U ./nimf-*.pkg.tar.zst
```

#### Environment Variable Setup
```bash
# Edit ~/.xprofile file
vi ~/.xprofile

# Add the following content
export GTK_IM_MODULE=nimf
export QT4_IM_MODULE="nimf"
export QT_IM_MODULE=nimf
export XMODIFIERS="@im=nimf"
```

### Fedora, CentOS, RedHat

#### Package Installation
```bash
# Download latest release (Fedora 40+)
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1.fc40.x86_64.rpm

# Install package
sudo dnf install ./nimf-*.rpm
```

### openSUSE Leap

#### GPG Key Installation
```bash
# Download GPG key
wget https://github.com/hamonikr/nimf/raw/master/RPM-GPG-KEY-nimf

# Install GPG key
sudo rpm --import RPM-GPG-KEY-nimf

# Verify installed key
rpm -qa gpg-pubkey --qf "%{NAME}-%{VERSION}-%{RELEASE}\n" | grep e42665b8
```

#### Package Installation
```bash
# Download and install latest version
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1.opensuse_leap.x86_64.rpm
sudo zypper install ./nimf-*.rpm
```

## ⚙️ Post-Installation Setup

### 1. System Reboot
```bash
sudo reboot
```

### 2. Verify Input Method
Nimf will start automatically after system reboot.

### 3. Run Configuration Tool
```bash
nimf-settings
```

## 🔧 Advanced Configuration

### Environment Variable Setup (Manual)

#### Bash/Zsh Users
```bash
# Add to ~/.bashrc or ~/.zshrc
echo -e "\nexport GTK_IM_MODULE=nimf\nexport QT4_IM_MODULE=xim\nexport QT_IM_MODULE=nimf\nexport XMODIFIERS=@im=nimf" >> ~/.bashrc
echo -e "\nexport GTK_IM_MODULE=nimf\nexport QT4_IM_MODULE=xim\nexport QT_IM_MODULE=nimf\nexport XMODIFIERS=@im=nimf" >> ~/.zshrc
```

#### System-wide Configuration
```bash
# Add to /etc/environment
sudo tee -a /etc/environment << EOF
GTK_IM_MODULE=nimf
QT4_IM_MODULE=xim
QT_IM_MODULE=nimf
XMODIFIERS=@im=nimf
EOF
```

### Using im-config (Debian/Ubuntu)
```bash
# Run im-config
im-config

# Select nimf and click OK
```

### Using im-chooser (Fedora/CentOS)
```bash
# Run im-chooser
im-chooser

# Select nimf
```

## 📦 Package Structure

### Modular Package Structure (v1.3.9+)

#### Core Package (`nimf`)
- **Input Engines**
  - Korean input (built-in libhangul)
  - Japanese input (anthy)
  - Chinese input (rime)
  - System keyboard

- **Client Modules**
  - GTK2, GTK3, **GTK4** support
  - Qt5, **Qt6** support

- **Service Modules**
  - System tray indicator (ayatana-appindicator)
  - **Enhanced Wayland** support
  - XIM support
  - Preedit window
  - Candidate window

#### Multilingual Extension Package (`nimf-i18n`)
- **100+ language support** (m17n-based)
- Indian, Southeast Asian, Middle Eastern, European languages, etc.
- Optional installation

## 🐛 Installation Troubleshooting

### 1. Package Dependency Errors
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -f

# Fedora
sudo dnf check-update && sudo dnf install --best --allowerasing

# Arch Linux
sudo pacman -Syu
```

### 2. Input Method Not Working
```bash
# Check environment variables
echo $GTK_IM_MODULE
echo $QT_IM_MODULE
echo $XMODIFIERS

# Check nimf process
ps aux | grep nimf

# Restart nimf
killall nimf
nimf
```

### 3. Qt Applications Input Issues
```bash
# Check Qt input modules
ls /usr/lib/*/qt*/plugins/platforminputcontexts/

# Set Qt environment variables
export QT_IM_MODULE=nimf
```

### 4. Wayland Issues
```bash
# Force X11 execution
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
```

## 🗑️ Complete Removal

### Ubuntu/Debian
```bash
sudo apt purge '*nimf*'
sudo apt autoremove
```

### Fedora/CentOS
```bash
sudo yum remove nimf
```

### Arch Linux
```bash
sudo pacman -Rns nimf
```

### Remove Configuration Files
```bash
# Remove user configuration
rm -rf ~/.config/nimf
rm -rf ~/.local/share/nimf

# Remove system configuration (optional)
sudo rm -rf /etc/nimf
```

## 📚 Related Documentation

- **[Configuration (English)](Configuration-en)** - Nimf configuration methods
- **[Troubleshooting (English)](Troubleshooting-en)** - Problem solving guide
- **[Build Instructions (English)](Build-Instructions-en)** - Building from source
