라즈베리파이 4에서 nimf 를 사용하는 방법은 다음과 같습니다.

## APT 저장소 추가
이전의 저장소가 있는 경우 삭제하고 새로 저장소를 추가합니다.
```
sudo rm -f /etc/apt/sources.list.d/hamonikr.list
curl -sL https://pkg.hamonikr.org/add-hamonikr-arm64.apt | sudo -E bash -
```

## 패키지 설치 및 환경 설정
```
sudo apt install nimf nimf-libhangul
```

## 패키지 설치 및 환경 설정
만약 일본어, 중국어 등 다른언어를 사용하고 싶은경우에는 다음과 같이 추가 패키지를 설치해줍니다.
# Install additional packages as follows if you want to use other languages(Japanese, Chinese, etc.)
```
sudo apt install libnimf1 nimf nimf-anthy nimf-dev nimf-libhangul nimf-m17n nimf-rime

im-config -n nimf
```