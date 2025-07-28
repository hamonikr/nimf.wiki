# Build Instructions

Nimf는 **통합 빌드 시스템**을 제공하여 모든 Linux 배포판에서 일관된 빌드 환경을 제공합니다.

## 🚀 빠른 빌드

### 자동 빌드 (권장)

```bash
# 현재 시스템 자동 감지하여 빌드
./build.sh

# 특정 배포판 지정
./build.sh ubuntu
./build.sh fedora
./build.sh arch
```

### Docker 빌드 (권장)

```bash
# Docker를 사용한 깨끗한 환경에서 빌드
./build.sh --docker ubuntu

# 모든 배포판에서 병렬 빌드
./build.sh --docker --parallel --all

# 특정 배포판들만 빌드
./build.sh --docker ubuntu fedora arch
```

## 📦 빌드 결과물

통합 빌드 시스템은 **모든 기능이 포함된 단일 패키지**를 생성합니다:

### ✅ 포함된 기능들
- **모든 입력 엔진**: 한국어(libhangul), 일본어(anthy), 중국어(rime), 다국어(m17n)
- **모든 클라이언트 모듈**: GTK2, GTK3, Qt5, Qt6 지원
- **모든 서비스 모듈**: 표시기, Wayland, XIM, 미리편집/후보 창
- **개발 파일**: 헤더, 라이브러리, pkg-config 파일
- **내장 libhangul**: 외부 의존성 불필요
- **Qt6 지원**: 지원 배포판에서 기본 활성화

### 📁 출력 위치
```
build/
├── DEBS/           # Debian/Ubuntu 패키지 (.deb)
├── RPMS/           # RPM 패키지 (.rpm)
├── ARCH/           # Arch Linux 패키지 (.pkg.tar.zst)
└── docker-output/  # Docker 빌드 결과물
    ├── ubuntu/
    ├── fedora/
    ├── opensuse/
    └── arch/
```

## 🎯 지원 배포판

| 배포판 | 패키지 형식 | 상태 | 빌드 방법 |
|--------|-------------|------|-----------|
| Ubuntu | .deb | ✅ 안정 | Native/Docker |
| Debian | .deb | ✅ 안정 | Native/Docker |
| Fedora | .rpm | ✅ 안정 | Docker |
| openSUSE | .rpm | ✅ 안정 | Docker |
| Arch Linux | .pkg.tar.zst | ✅ 안정 | Docker |

## ⚙️ 고급 옵션

### 빌드 옵션

```bash
# 사용자 정의 설정 파일 사용
./build.sh --config my-config.yaml

# 소스만 빌드 (패키지 생성 안함)
./build.sh --source-only

# 의존성 설치 건너뛰기
./build.sh --no-deps

# 상세 출력 모드
./build.sh --verbose

# 도움말 보기
./build.sh --help
```

### Python API 직접 사용

```bash
# 네이티브 빌드
python3 scripts/build-system.py

# 특정 배포판 빌드
python3 scripts/build-system.py --distrib fedora

# Docker 빌드
python3 scripts/docker-builder.py --distributions ubuntu fedora --parallel
```

## 🔧 수동 빌드 (고급 사용자)

### 의존성 설치

#### Ubuntu/Debian
```bash
sudo apt install build-essential devscripts debhelper autoconf automake \
    libglib2.0-dev intltool gtk-doc-tools libgtk-3-dev libgtk2.0-dev \
    qtbase5-dev qt6-base-dev libayatana-appindicator3-dev librsvg2-bin \
    libhangul-dev anthy libxkbcommon-dev libxklavier-dev libm17n-dev \
    m17n-db librime-dev
```

#### Fedora
```bash
sudo dnf install anthy-devel gcc-c++ glib2-devel gtk-doc gtk2-devel \
    gtk3-devel intltool libappindicator-gtk3-devel libhangul-devel \
    librime-devel librsvg2-tools libtool libxkbcommon-devel \
    libxklavier-devel m17n-db-devel m17n-lib-devel qt5-qtbase-devel \
    qt5-qtbase-private-devel qt6-qtbase-devel qt6-qtbase-private-devel \
    wayland-devel wayland-protocols-devel
```

#### Arch Linux
```bash
sudo pacman -S base-devel git glib2 gtk3 gtk2 qt5-base qt6-base \
    libappindicator-gtk3 librsvg noto-fonts-cjk libhangul anthy \
    librime libxkbcommon wayland libxklavier m17n-lib m17n-db gtk-doc
```

### 소스에서 빌드

```bash
git clone --recurse-submodules https://github.com/hamonikr/nimf.git
cd nimf
./autogen.sh
./configure --prefix=/usr --enable-gtk-doc --enable-bundled-libhangul
make -j$(nproc)
sudo make install
```

### Configure 옵션

```bash
--prefix=/usr                # 설치 경로
--enable-gtk-doc             # API 문서 생성
--enable-bundled-libhangul   # 내장 libhangul 사용
--enable-qt6                 # Qt6 지원 활성화
--disable-nimf-anthy         # 일본어 입력 비활성화
--disable-nimf-m17n          # 다국어 입력 비활성화
--disable-nimf-rime          # 중국어 입력 비활성화
--with-im-config-data        # im-config 데이터 설치
--with-imsettings-data       # imsettings 데이터 설치
```

## 🐛 문제 해결

### 일반적인 문제들

1. **gettext 버전 오류**
   ```
   AM_GNU_GETTEXT_VERSION 오류 발생 시
   ```
   → 자동으로 해결됨 (`autogen.sh`에서 자동 수정)

2. **Qt6 관련 오류**
   ```
   Qt6 라이브러리를 찾을 수 없음
   ```
   → `--disable-qt6` 옵션 사용 또는 Qt6 패키지 설치

3. **Docker 권한 오류**
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

### 디버그 빌드

```bash
# 상세 로그 출력
./build.sh --verbose

# Docker 빌드 로그 확인
docker logs nimf-build-ubuntu
```

## 📚 관련 문서

- **[Installation Guide](Installation-Guide)** - 빌드된 패키지 설치 방법
- **[Docker Build](Docker-Build)** - Docker 빌드 상세 가이드
- **[Development Setup](Development-Setup)** - 개발 환경 설정
- **[Troubleshooting](Troubleshooting)** - 문제 해결 가이드 