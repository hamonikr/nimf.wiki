
This document describe to build nimf on Manjaro-Arm OS
(env : rasberry pi 4, [Manjaro-arm8-raspberry-pi-4-xfce](https://manjaro.org/downloads/arm/raspberry-pi-4/arm8-raspberry-pi-4-xfce/))

1. git clone
```
git clone -b manjaro-arm --single-branch https://github.com/hamonikr/nimf.git
```

2. install depend pkgs
```
sudo pacman -S meson ninja qt5-tools
```

3. build
```
cd nimf/manjaro-arm
makepkg -s
```
4. Install
```
sudo pacman -U nimf-*.pkg.tar.xz
```
5. Setting
edit or create .xprofile at your home directory as below
```
nano ~/.xprofile

export GTK_IM_MODULE=nimf
export QT4_IM_MODULE="nimf"
export QT_IM_MODULE=nimf
export XMODIFIERS="@im=nimf"
nimf
```

6. reboot
```
sudo reboot
```