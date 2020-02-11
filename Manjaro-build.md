# Nimf Build after new Manjaro installed (manjaro-gnome-18.1.1-191015-linux53)

## Install from pkg

### 1) Download and Install
```
wget https://github.com/hamonikr/nimf/raw/master/archlinux/nimf-2019.08.14-1-any.pkg.tar.xz

sudo pacman -U ./nimf-2019.08.14-1-any.pkg.tar.xz 
```
### 2) im setting
```
vi ~/.xprofile

export GTK_IM_MODULE=nimf
export QT4_IM_MODULE="nimf"
export QT_IM_MODULE=nimf
export XMODIFIERS="@im=nimf"
nimf
```

### 3) system reboot

![Manjaro](https://github.com/hamonikr/nimf/blob/master/docs/manjaro.png)


***

## Install from source

### 1) upadte all latest pkgs from pkg manager

### 2) Install build required pkgs
```
sudo pacman -S binutils base-devel intltool qt4 libappindicator-gtk3 libhangul anthy librime m17n-lib m17n-db gtk-doc
```
### 3) nimf build
```
sudo vi /etc/makepkg.conf

CFLAGS="-march=x86-64 -mtune=generic -O2 -pipe -fstack-protector-strong -fno-plt -Wno-error=deprecated-declarations"

cd ~/
https://github.com/hamonikr/nimf.git
cd ~/nimf
makepkg
```
### 4) Install
```
sudo pacman -Sy

sudo pacman -U ./nimf-2019.08.14-1-any.pkg.tar.xz 
```
### 5) im setting
```
vi ~/.xprofile

export GTK_IM_MODULE=nimf
export QT4_IM_MODULE="nimf"
export QT_IM_MODULE=nimf
export XMODIFIERS="@im=nimf"
nimf
```

### 6) system reboot

![Manjaro](https://github.com/hamonikr/nimf/blob/master/docs/manjaro.png)

# 빌드한 pacman 패키지 다운로드
* [nimf-2019.08.14-1-any.pkg.tar.xz](https://github.com/hamonikr/nimf/raw/master/archlinux/nimf-2019.08.14-1-any.pkg.tar.xz)