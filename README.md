# 육사오 데이터랩

공통 버전 **9.10.2** · Android 빌드 **10102**

[Windows 실행 파일](LottoAnalyzer.exe) · [Windows 릴리스와 ZIP](https://github.com/hwanhonglee/LottoAnalyzer/releases/tag/v9.10.2) · [사용 안내](README.txt) · [이전 화면 예시](previews/9.10.1/README.md)

공개 6/45 자료로 번호와 조합 구조를 분석하고, 번호 생성·내 번호 저장·QR·과거 모의검증을 제공합니다.

## 9.10.2 · 회차별 검증으로 번호 생성

- 최신 추첨 결과까지 11가지 번호 생성 방식을 같은 10줄 조건으로 비교합니다.
- 목표 등수를 선택해 방식별 과거 적중률과 이번 선택 근거를 확인합니다. 꾸준히 앞선 방식이 확인되지 않으면 동일확률 분산을 적용합니다.
- 새 추첨 결과를 반영해 검증을 갱신하고, 다음 회차용 번호 10줄을 생성해 내 번호에 저장합니다.

Windows는 위 실행 파일 또는 릴리스 ZIP을 사용하세요. Android 업데이트 상태는 Google Play 비공개 테스트 트랙에서 확인할 수 있습니다. [이전 Android APK와 릴리스](https://github.com/hwanhonglee/LottoAnalyzer/releases/tag/v9.10.1)

Windows·Android·iOS 소스와 분석 상세 기록은 비공개 저장소에서 관리합니다. iOS IPA 빌드와 App Store 배포에는 Mac·Xcode·Apple 서명이 필요합니다.

과거 검증 결과는 같은 조건에서의 모의 생성 성적입니다. 미래 당첨확률과 구매 판단의 근거를 제공하지 않습니다. 복권 구매·결제·당첨금 지급 기능은 제공하지 않습니다.

[개인정보처리방침](PRIVACY.md) · [제3자 데이터 고지](THIRD_PARTY_NOTICES.md)

프로그램 파일을 확인하려면 같은 폴더의 SHA-256 목록과 함께 검증 스크립트를 실행하세요. [무결성 검증 실행 파일](verify_program_integrity.bat)
