# Build from source

## HamoniKR (>= 4.0), ubuntu (>= 20.04), linuxmint (>= 20) 

### Download source from github

```git clone -b before-ubuntu21.10 https://github.com/hamonikr/nimf.git```

### Install required pkgs for build
```
sudo apt install -y libglib2.0-dev intltool libgtk-3-dev libgtk2.0-dev qtbase5-dev qtbase5-private-dev libappindicator3-dev librsvg2-bin libhangul-dev libanthy-dev anthy librime-dev libxkbcommon-dev libwayland-dev wayland-protocols libxklavier-dev libm17n-dev m17n-db gtk-doc-tools devscripts build-essential debhelper

또는 

$ sudo mk-build-deps --install debian/control

```

### make binary pkg
```
debuild -b -uc -us
```

***


## HamoniKR (>= 1.4), ubuntu 18.04, linuxmint (>= 19) 

### 빌드에 필요한 패키지 설치
```
sudo apt install -y libglib2.0-dev intltool libgtk-3-dev libgtk2.0-dev libqt4-dev qtbase5-dev qtbase5-private-dev libappindicator3-dev librsvg2-bin libhangul-dev libanthy-dev anthy librime-dev libxkbcommon-dev libwayland-dev wayland-protocols libxklavier-dev libm17n-dev m17n-db gtk-doc-tools devscripts build-essential debhelper

또는 

$ sudo mk-build-deps --install debian/control
```

### make binary pkg
```
debuild -b -uc -us
```
