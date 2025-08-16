# Configuration

This guide explains how to configure and use Nimf.

## 🎛️ Configuration Tool

### Running nimf-settings

```bash
# Run GUI configuration tool
nimf-settings

# Or run "Nimf Settings" from application menu
```

## ⌨️ Default Key Combinations

### Input Method Switching
- **Ctrl + Space**: Toggle input method on/off
- **Shift + Space**: Korean/English toggle (when Korean input is active)
- **Ctrl + Shift**: Switch input engines

### Korean Input (nimf-libhangul)
- **Shift + Space**: Korean/English toggle
- **Ctrl + Period (.)**: Hanja conversion
- **F9**: Full-width/half-width toggle

### Japanese Input (nimf-anthy)
- **Ctrl + J**: Hiragana mode
- **Ctrl + K**: Katakana mode
- **Space**: Conversion
- **Enter**: Commit

### Chinese Input (nimf-rime)
- **Shift**: Chinese/English toggle
- **Space**: Conversion
- **Enter**: Commit

## 📋 Configuration Options

### 1. General Settings

#### Input Method Toggle Key
- **Default**: Ctrl+Space
- **Change**: Settings → Key Bindings → Input Method Toggle

#### Auto-start on Login
- **Default**: Enabled
- **Change**: Settings → General → Auto-start on login

#### System Tray Display
- **Default**: Enabled
- **Change**: Settings → General → Show in system tray

### 2. Korean Settings (nimf-libhangul)

#### Keyboard Layout
- **Dubeolsik**: Standard Korean layout
- **Sebeolsik 390**: Sebeolsik final layout
- **Sebeolsik 391**: Sebeolsik old Hangul layout
- **Others**: Custom layouts

#### Korean/English Toggle Key
- **Shift+Space**: Default
- **Right Alt**: Right Alt key
- **Hangul**: Hangul key (Korean keyboard)

#### Hanja Conversion
- **Enabled**: Hanja conversion with Ctrl+Period
- **Disabled**: Turn off Hanja conversion feature

#### Auto-completion
- **Enabled**: Auto-completion suggestions during input
- **Disabled**: Turn off auto-completion feature

### 3. Japanese Settings (nimf-anthy)

#### Input Mode
- **Hiragana**: Default input mode
- **Katakana**: Katakana input mode
- **Half-width Katakana**: Half-width katakana input

#### Conversion Settings
- **Auto-conversion**: Automatic conversion during input
- **Manual conversion**: Manual conversion with Space key

### 4. Chinese Settings (nimf-rime)

#### Input Schema
- **Pinyin**: Pinyin input
- **Wubi**: Wubi input
- **Cangjie**: Cangjie input

#### Simplified/Traditional Settings
- **Simplified**: Simplified Chinese
- **Traditional**: Traditional Chinese

### 5. Multilingual Settings (nimf-i18n)

**100+ Language Support** (m17n-based):
- **Indian Languages**: Hindi, Bengali, Tamil, Telugu, Marathi, etc.
- **Southeast Asian**: Thai, Vietnamese, Myanmar, Khmer, etc.
- **Middle Eastern**: Arabic, Persian, Hebrew, Urdu, etc.
- **European**: Russian, Greek, Czech, Polish, etc.
- **Others**: Amharic, Tigrinya, Mongolian, etc.

**Installation:**
```bash
# Install multilingual extension package
sudo apt install nimf-i18n  # Debian/Ubuntu
sudo dnf install nimf-i18n  # Fedora
```

## 🎨 Theme and Appearance (v1.4.0+)

### Enhanced UI Settings
- **GTK4 Theme Support**: Full integration with system themes
- **Dark Mode**: Automatic dark/light mode switching
- **High-resolution Display**: HiDPI/Retina display optimization

### Preedit Window Settings
- **Font**: Preedit window font settings (system font integration)
- **Size**: Preedit window size adjustment (DPI aware)
- **Color**: Background and text colors (theme integration)

### Candidate Window Settings
- **Position**: Candidate window display position (smart placement)
- **Size**: Candidate window size and item count
- **Style**: Candidate window style (modern design)

## 🔧 Advanced Configuration

### Configuration File Locations

#### User Configuration
```
~/.config/nimf/
├── nimf.conf              # Main configuration
├── nimf-libhangul.conf    # Korean settings
├── nimf-anthy.conf        # Japanese settings
├── nimf-rime.conf         # Chinese settings
└── nimf-m17n.conf         # Multilingual settings
```

#### System Configuration
```
/etc/nimf/
├── nimf.conf              # System-wide configuration
└── ...
```

### Configuration Backup and Restore

#### Backup Configuration
```bash
# Backup user configuration
tar -czf nimf-config-backup.tar.gz ~/.config/nimf/

# Backup system configuration (requires admin privileges)
sudo tar -czf nimf-system-config-backup.tar.gz /etc/nimf/
```

#### Restore Configuration
```bash
# Restore user configuration
tar -xzf nimf-config-backup.tar.gz -C ~/

# Restore system configuration (requires admin privileges)
sudo tar -xzf nimf-system-config-backup.tar.gz -C /
```

### Reset Configuration

#### Reset User Configuration
```bash
# Delete configuration files
rm -rf ~/.config/nimf/

# Restart nimf
killall nimf
nimf
```

#### Reset System Configuration
```bash
# Delete system configuration (requires admin privileges)
sudo rm -rf /etc/nimf/

# Restart nimf
sudo systemctl restart nimf  # When using systemd
```

## 🌐 Multi-language Environment Setup

### Language-specific Input Method Settings

#### 1. Default Language Setting
```bash
# Edit ~/.config/nimf/nimf.conf
[General]
default-engine=nimf-libhangul  # Default input engine
```

#### 2. Automatic Language Switching
- **Korean documents**: Automatically activate nimf-libhangul
- **Japanese documents**: Automatically activate nimf-anthy
- **Chinese documents**: Automatically activate nimf-rime

### Application-specific Settings

#### Disable Input Method for Specific Applications
```bash
# Add to ~/.config/nimf/nimf.conf
[Applications]
exclude-list=terminal,vim,emacs
```

#### Enable Only for Specific Applications
```bash
# Add to ~/.config/nimf/nimf.conf
[Applications]
include-list=libreoffice,firefox,thunderbird
```

## 🐛 Configuration Troubleshooting

### 1. Configuration Not Saved
```bash
# Check configuration directory permissions
ls -la ~/.config/nimf/

# Fix permissions
chmod 755 ~/.config/nimf/
chmod 644 ~/.config/nimf/*.conf
```

### 2. Key Bindings Not Working
```bash
# Check for key conflicts with other applications
# Check system keyboard shortcut settings
```

### 3. Input Not Working in Specific Applications
```bash
# Check application-specific environment variables
env | grep IM_MODULE

# For Qt applications
export QT_IM_MODULE=nimf

# For GTK applications
export GTK_IM_MODULE=nimf
```

## 📱 Desktop Environment-specific Settings

### GNOME
- **Settings**: GNOME Settings → Region & Language → Input Sources
- **Extensions**: Additional features via GNOME Shell extensions

### KDE Plasma
- **Settings**: System Settings → Regional Settings → Input Method
- **Panel**: Add input method indicator to system tray

### XFCE
- **Settings**: Settings → Keyboard → Layout
- **Panel**: Add input method plugin to panel

### i3/Sway
```bash
# Add to ~/.config/i3/config or ~/.config/sway/config
exec --no-startup-id nimf
```

## 🌐 Language Support

- **[🇺🇸 English Documentation](Configuration)** - This page
- **[🇰🇷 한국어 문서](Configuration-ko)** - Korean documentation

## 📚 Related Documentation

- **[Keyboard Layouts](Keyboard-Layouts)** - Adding Korean keyboard layouts
- **[Troubleshooting](Troubleshooting)** - Problem solving guide
- **[Installation Guide](Installation-Guide)** - Installation methods
