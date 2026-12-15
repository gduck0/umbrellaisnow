# 우산있나우

![캠퍼스 우산 무인 대여 서비스. 앱에서 QR 발급 → 보관함 열기 → 센서로 대여·반납 확인. 오른쪽은 실제 Android 앱의 대여 시작 화면과 슬롯 선택 화면.](docs/images/readme-overview.webp)

Android 앱에서 QR로 보관함을 열고, 센서가 우산의 이동을 감지하면 서버가 대여·반납을 확정합니다. **개인 후속 서버 테스트**에서 같은 반납 신호를 동시에 두 번 보내도 보증금 포인트는 한 번만 돌아왔습니다. 실제 결제는 연동하지 않았습니다.

**3인 팀 캡스톤디자인** (2026년 3–6월)

- **담당:** Android 앱, FastAPI 서버, 보관함 연동 API
- **팀원 담당:** 보관함 제작과 Raspberry Pi 제어. 장치 코드는 이 저장소에 없습니다.
- **개인 후속 개선 (2026년 8–10월):** 같은 QR이나 센서 신호가 겹쳐도 대여 상태와 포인트를 중복 처리하지 않도록 개선했습니다.

앱 화면 크게 보기: [대여 시작](docs/images/app-home.webp) / [슬롯 선택](docs/images/slot-selection.jpg)

<a id="qr-sensor-tests"></a>

## 1. 같은 QR로 동시에 요청해도 대여 허가는 한 건

- **설계:** SQLite에서 `BEGIN IMMEDIATE`로 조회 전에 쓰기 트랜잭션을 시작하고, 아직 사용되거나 폐기되지 않은 토큰만 사용 처리했습니다. 대여 QR을 새로 발급할 때는 같은 사용자 **또는** 같은 슬롯의 이전 미사용 QR을 폐기합니다.
- **검증:** 폐기된 QR은 API에서 `409`로 거부됐습니다. 현재 QR을 별도 DB 연결에서 동시에 검증했을 때는 대여 허가 1건과 `409` 예외 1건을 확인했습니다.

## 2. 센서 신호가 반복돼도 포인트는 한 번만 반환

- **설계:** 수령 대기 또는 반납 대기 상태에서만 대여 상태를 변경합니다. 이미 확정된 뒤에 같은 신호가 들어오면 센서 값만 갱신합니다.
- **검증:** 수령 신호와 반납 신호를 각각 두 건씩 동시에 처리해, 각 단계가 한 번만 확정되는지 확인했습니다. DB에서 **반납 완료, 차감·반환 기록 각 1건, 대여 전 잔액 복원**을 확인했습니다.

[QR·센서 동시 처리 테스트](server/tests/test_concurrency.py) / [서버 API 명세](server/API.md)

## 팀 프로젝트에서 해결한 연동 문제

- **정상 QR이 거부되는 문제:** 서버가 토큰을 만들 때 사용한 32바이트와 장치가 검사한 인코딩 문자열의 길이가 달랐습니다. 양쪽에서 기대한 토큰 형식을 비교해 원인을 찾았습니다.
- **앱에서 대여 위치가 표시되지 않는 문제:** 서버의 실제 응답을 확인하고 앱 데이터 모델을 수정했습니다.

## 기술과 검증 범위

[![서버 테스트](https://github.com/gduck0/umbrellaisnow/actions/workflows/server-tests.yml/badge.svg)](https://github.com/gduck0/umbrellaisnow/actions/workflows/server-tests.yml)
[![Android 빌드](https://github.com/gduck0/umbrellaisnow/actions/workflows/android-build.yml/badge.svg)](https://github.com/gduck0/umbrellaisnow/actions/workflows/android-build.yml)

- **Android:** Kotlin, Retrofit, OkHttp, ZXing. 슬롯 조회, QR 발급, 센서 확정 결과 표시, 대여 이력과 고장 신고를 제공합니다.
- **서버:** Python, FastAPI, SQLite, pytest. 보관함 QR 검증과 센서 이벤트 외에 슬롯 사용 중지·재개와 상태 변경 이력을 처리합니다.

<details>
<summary>CI 구성, 테스트 범위와 현재 한계</summary>

- [서버 CI](.github/workflows/server-tests.yml)는 Ubuntu와 Windows에서 테스트를 실행하고, [Android CI](.github/workflows/android-build.yml)는 디버그와 릴리스 APK를 빌드합니다.
- 동시성 테스트는 두 작업의 출발 시점을 맞춘 뒤 별도 SQLite 연결에서 서비스 함수를 직접 호출합니다. HTTP 요청 전체와 실물 보관함은 동시성 테스트에 포함되지 않습니다.
- QR 검증 후 우산을 꺼내지 않으면 수령 대기를 자동으로 취소하지 않습니다. 프로젝트 당시 서버를 Railway에 배포했고, 현재는 배포를 중단했습니다.

</details>

## 로컬 실행

<details>
<summary>서버 실행, 테스트, Android 연결</summary>

```bash
cd server
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

실행 후 `http://127.0.0.1:8000/docs`에서 API 문서를 확인할 수 있습니다.

같은 `server/` 폴더에서 테스트를 실행합니다.

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

Android 앱을 연결하려면 [AppSession.kt](app/app/src/main/java/com/example/umbrella/AppSession.kt)의 서버 주소를 개발 환경에 맞게 설정한 뒤 빌드합니다.

</details>
