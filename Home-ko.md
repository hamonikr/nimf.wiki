# Nimf Wiki

**Nimf**는 가볍고 빠르며 확장 가능한 다국어 입력기 프레임워크입니다.

![nimf](https://raw.githubusercontent.com/hamonikr/nimf/master/docs/nimf.png)

## 🚀 빠른 시작

### 자동 설치 (권장)
```bash
# 한 줄 명령으로 최신 버전 설치
curl -fsSL https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo bash

# 또는 wget 사용
wget -qO- https://raw.githubusercontent.com/hamonikr/nimf/master/install | sudo -E bash -
```

### Docker 기반 빌드
```bash
# 특정 배포판용 빌드
./scripts/build-docker.sh ubuntu.2404
./scripts/build-docker.sh debian.bookworm

# 모든 플랫폼 빌드
./scripts/build-docker.sh --all
```

## 📚 문서 가이드

### 🔧 **설치 및 빌드**
- **[Installation Guide (한국어)](Installation-Guide-ko)** - 배포판별 설치 방법
- **[Build Instructions (한국어)](Build-Instructions-ko)** - 통합 빌드 시스템 사용법

### ⚙️ **설정 및 사용**
- **[Configuration (한국어)](Configuration-ko)** - Nimf 설정 및 사용법
- **[Troubleshooting (한국어)](Troubleshooting-ko)** - 문제 해결 가이드

### 🎯 **특수 환경**
- **[ARM Platforms (한국어)](ARM-Platforms-ko)** - ARM64/ARM32 지원 플랫폼 (라즈베리파이, Armbian 등)

## 📦 주요 특징

- **🌍 다국어 입력**: 한국어, 일본어, 중국어, 100+ 언어(m17n) 지원
- **🖥️ 플랫폼 지원**: GTK2/3/4, Qt5/6, Wayland, X11 완전 지원
- **⚡ 가볍고 빠름**: 최소한의 리소스 사용과 빠른 시작
- **🔧 모듈형 구조**: 코어 패키지 + 선택적 다국어 확장 (nimf-i18n)
- **📦 통합 빌드**: ARM64 포함 모든 주요 배포판 지원
- **🚀 자동 설치**: ibus 충돌 해결 및 환경 설정 자동화

## 🌐 언어 지원

- **[🇰🇷 한국어 문서](Home-ko)** - 이 페이지
- **[🇺🇸 English Documentation](Home)** - 영어 문서

## 🆘 도움이 필요하신가요?

- **[GitHub Issues](https://github.com/hamonikr/nimf/issues)** - 버그 리포트 및 기능 요청
- **[HamoniKR Community](https://hamonikr.org)** - 커뮤니티 지원
- **[Troubleshooting-ko](Troubleshooting-ko)** - 일반적인 문제 해결

## 🤝 기여하기

Nimf 프로젝트에 기여하고 싶으시다면:
1. 저장소를 포크하세요
2. 기능 브랜치를 만드세요 (`git checkout -b feature/amazing-feature`)
3. 변경사항을 커밋하세요 (`git commit -m 'Add amazing feature'`)
4. 브랜치에 푸시하세요 (`git push origin feature/amazing-feature`)
5. Pull Request를 생성하세요

---

**📋 라이센스**: [LGPL-3.0](https://github.com/hamonikr/nimf/blob/master/COPYING) 