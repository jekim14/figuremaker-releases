# FigureMaker 배포본.

Precision Food Lab의 논문 figure 제작 앱 FigureMaker의 Windows 설치 파일을 배포하는 저장소다. 소스 코드는 별도 비공개 저장소에 있다.

## 설치.

1. [최신 릴리스](https://github.com/jekim14/figuremaker-releases/releases/latest)의 `FigureMaker-<버전>-Windows.zip`을 받아 새 폴더에 압축을 푼다.
2. `Install.cmd`를 실행한다. `%LOCALAPPDATA%\Programs\PrecisionFoodLab\FigureMaker` 아래 버전별 폴더에 설치되고 시작 메뉴에 바로가기가 생긴다. 관리자 권한과 Python은 필요 없고 Windows WebView2 런타임은 필요하다.

## 자동 업데이트.

통합 설치본은 자동 업데이트를 켜 두면 앱 시작 시 새 버전을 확인한다. 기본 설정에서는 연구실 서버를 먼저 확인하고, 목록을 읽을 수 없으면 아래 GitHub 주소를 사용한다. 다운로드한 ZIP의 크기와 SHA-256을 검사하고, 준비가 끝난 뒤 앱을 정상 종료하면 새 버전 폴더에 설치한다. 이전 버전은 지우지 않는다.

GitHub를 항상 먼저 확인하려면 **도움말 → 업데이트 · 배포 설정**에서 아래 주소를 **1순위 배포 위치**에 넣고 자동 설치를 선택한 뒤 **설정 저장**을 누른다. **확인·다운로드**로 바로 확인할 수 있다. 작업을 저장하고 다운로드가 끝난 뒤 앱을 종료한다.

```
https://github.com/jekim14/figuremaker-releases/releases/latest/download/latest.json
```

이 저장소에는 설치 파일만 있으며 연구 데이터는 없다. 앱이 이 주소로 보내는 것은 업데이트 파일 요청뿐이다.
