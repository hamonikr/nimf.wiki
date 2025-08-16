# Installation Guide

Nimf를 다양한 Linux 배포판에 설치하는 방법을 안내합니다.

## 🚀 자동 설치 (권장)

### 한 줄 명령으로 설치

모든 지원 배포판에서 사용할 수 있는 자동 설치 스크립트입니다:

```bash
# curl 사용
curl -fsSL https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo bash

# 또는 wget 사용
wget -qO- https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo -E bash -
```

**자동 설치 스크립트의 기능:**
- ✅ 배포판 자동 감지 및 적절한 패키지 설치
- ✅ **ibus 충돌 자동 해결** (ibus-daemon 비활성화)
- ✅ 모든 데스크톱 환경용 환경 변수 자동 설정
- ✅ Nimf를 기본 입력기로 설정
- ✅ ARM64 아키텍처 지원

## 🔧 수동 설치

### Ubuntu, Debian, LinuxMint

#### GitHub Releases에서 다운로드 (권장)
```bash
# 최신 릴리스 다운로드 (예: Ubuntu 24.04)
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf_1.4.0-1_amd64.deb

# 패키지 설치
sudo dpkg -i nimf_*.deb
sudo apt-get install -f  # 의존성 해결

# 입력기 설정
im-config -n nimf
```

#### APT 저장소 사용
```bash
# HamoniKR 저장소 추가
wget -qO- https://pkg.hamonikr.org/add-hamonikr.apt | sudo -E bash -

# 코어 패키지 설치
sudo apt install nimf

# 다국어 지원 추가 (선택사항)
sudo apt install nimf-i18n

# 입력기 설정
im-config -n nimf
```

### Arch Linux, Manjaro

#### 1. 패키지 설치
```bash
# 최신 릴리스 다운로드
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1-any.pkg.tar.zst

# 패키지 설치
sudo pacman -U ./nimf-*.pkg.tar.zst
```

#### 2. 환경 변수 설정
```bash
# ~/.xprofile 파일 편집
vi ~/.xprofile

# 다음 내용 추가
export GTK_IM_MODULE=nimf
export QT4_IM_MODULE="nimf"
export QT_IM_MODULE=nimf
export XMODIFIERS="@im=nimf"
```

### Fedora, CentOS, RedHat

#### 1. 패키지 설치
```bash
# 최신 릴리스 다운로드 (Fedora 40+)
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1.fc40.x86_64.rpm

# 패키지 설치
sudo dnf install ./nimf-*.rpm
```

### openSUSE Leap

#### 1. GPG 키 설치
```bash
# GPG 키 다운로드
wget https://github.com/hamonikr/nimf/raw/master/RPM-GPG-KEY-nimf

# GPG 키 설치
sudo rpm --import RPM-GPG-KEY-nimf

# 설치된 키 확인
rpm -qa gpg-pubkey --qf "%{NAME}-%{VERSION}-%{RELEASE}\n" | grep e42665b8
```

#### 2. 패키지 설치
```bash
# 최신 버전 다운로드 및 설치
wget https://github.com/hamonikr/nimf/releases/latest/download/nimf-1.4.0-1.opensuse_leap.x86_64.rpm
sudo zypper install ./nimf-*.rpm
```

## ⚙️ 설치 후 설정

### 1. 시스템 재부팅
```bash
sudo reboot
```

### 2. 입력기 확인
시스템 재부팅 후 Nimf가 자동으로 시작됩니다.

### 3. 설정 도구 실행
```bash
nimf-settings
```

## 🔧 고급 설정

### 환경 변수 설정 (수동)

#### Bash/Zsh 사용자
```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
echo -e "\nexport GTK_IM_MODULE=nimf\nexport QT4_IM_MODULE=xim\nexport QT_IM_MODULE=nimf\nexport XMODIFIERS=@im=nimf" >> ~/.bashrc
echo -e "\nexport GTK_IM_MODULE=nimf\nexport QT4_IM_MODULE=xim\nexport QT_IM_MODULE=nimf\nexport XMODIFIERS=@im=nimf" >> ~/.zshrc
```

#### 시스템 전역 설정
```bash
# /etc/environment에 추가
sudo tee -a /etc/environment << EOF
GTK_IM_MODULE=nimf
QT4_IM_MODULE=xim
QT_IM_MODULE=nimf
XMODIFIERS=@im=nimf
EOF
```

### im-config 사용 (Debian/Ubuntu)
```bash
# im-config 실행
im-config

# nimf 선택 후 OK
```

### im-chooser 사용 (Fedora/CentOS)
```bash
# im-chooser 실행
im-chooser

# nimf 선택
```

## 📦 패키지 구성

### 모듈형 패키지 구조 (v1.3.9+)

#### 코어 패키지 (`nimf`)
- **입력 엔진**
  - 한국어 입력 (내장 libhangul)
  - 일본어 입력 (anthy)
  - 중국어 입력 (rime)
  - 시스템 키보드

- **클라이언트 모듈**
  - GTK2, GTK3, **GTK4** 지원
  - Qt5, **Qt6** 지원

- **서비스 모듈**
  - 시스템 트레이 표시기 (ayatana-appindicator)
  - **향상된 Wayland** 지원
  - XIM 지원
  - 미리편집 창
  - 후보 창

#### 다국어 확장 패키지 (`nimf-i18n`)
- **100+ 언어 지원** (m17n 기반)
- 인도어, 동남아시아어, 중동어, 유럽어 등
- 선택적 설치 가능

## 🐛 설치 문제 해결

### 1. 패키지 의존성 오류
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -f

# Fedora
sudo dnf check-update && sudo dnf install --best --allowerasing

# Arch Linux
sudo pacman -Syu
```

### 2. 입력기가 작동하지 않는 경우
```bash
# 환경 변수 확인
echo $GTK_IM_MODULE
echo $QT_IM_MODULE
echo $XMODIFIERS

# nimf 프로세스 확인
ps aux | grep nimf

# nimf 재시작
killall nimf
nimf
```

### 3. Qt 애플리케이션에서 입력이 안 되는 경우
```bash
# Qt 입력 모듈 확인
ls /usr/lib/*/qt*/plugins/platforminputcontexts/

# Qt 환경 변수 설정
export QT_IM_MODULE=nimf
```

### 4. Wayland에서 문제가 있는 경우
```bash
# X11으로 강제 실행
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
```

## 🗑️ 완전 제거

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

### 설정 파일 제거
```bash
# 사용자 설정 제거
rm -rf ~/.config/nimf
rm -rf ~/.local/share/nimf

# 시스템 설정 제거 (선택사항)
sudo rm -rf /etc/nimf
```

## 📚 관련 문서

- **[Configuration](Configuration)** - Nimf 설정 방법
- **[Troubleshooting](Troubleshooting)** - 문제 해결 가이드
- **[Build Instructions](Build-Instructions)** - 소스에서 빌드하기 