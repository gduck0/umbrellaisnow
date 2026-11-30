# 우산있나우

캠퍼스에서 우산을 빌리고 반납하는 무인 대여 서비스입니다. Android 앱에서 QR을 발급받아 보관함을 열고, IR 센서가 우산의 이동을 감지하면 서버가 대여나 반납을 확정합니다.

**3인 팀 캡스톤디자인** (2026년 3–6월)에서 Android 앱, FastAPI 서버, 보관함과 서버 사이의 API를 맡았습니다. 보관함 제작과 Raspberry Pi 제어 프로그램은 팀원이 담당했으며, 장치 제어 코드는 이 저장소에 없습니다. 프로젝트 종료 후에는 QR과 센서 요청이 겹쳐도 대여 상태나 포인트 기록이 중복 처리되지 않도록 서버를 개선했습니다(2026년 8–10월).

[![서버 테스트](https://github.com/gduck0/umbrellaisnow/actions/workflows/server-tests.yml/badge.svg)](https://github.com/gduck0/umbrellaisnow/actions/workflows/server-tests.yml)
[![Android 빌드](https://github.com/gduck0/umbrellaisnow/actions/workflows/android-build.yml/badge.svg)](https://github.com/gduck0/umbrellaisnow/actions/workflows/android-build.yml)

## QR로 열고, 센서로 대여와 반납을 확정

**QR은 보관함을 열도록 허가하고, 센서 신호는 우산이 실제로 빠지거나 들어왔음을 알려 줍니다.** 서버는 두 단계를 구분해 처리합니다.

| 단계 | 일어나는 일 | 서버 처리 |
| --- | --- | --- |
| 대여 QR 발급 | 앱에서 대여할 슬롯을 선택 | 일회용 QR을 발급하고 토큰 해시를 저장 |
| 대여 QR 검증 | 보관함이 서버에 QR을 검증받고 슬롯을 엶 | 대여를 수령 대기(`pending_pickup`)로 기록하고 포인트 차감 |
| 수령 확인 | 센서가 우산이 빠진 것을 감지 | 대여 중(`active`)으로 확정하고 반납 기한 설정 |
| 반납 | 반납 QR로 슬롯을 열고 센서가 우산이 들어온 것을 감지 | 반납 대기(`pending_return`)에서 반납 완료(`completed`)로 바꾸고 포인트 반환 |

<img src="docs/images/slot-selection.jpg" alt="앱에서 대여 가능, 대여 중, 점검 중인 슬롯을 구분해 보여 주는 화면" width="285">

보증금은 개발용 포인트이며 실제 결제와 연결하지 않았습니다.

## 1. 같은 QR은 한 번만 사용

토큰을 읽고 사용 처리하기까지 두 요청이 겹치면 둘 다 같은 QR을 미사용으로 판단할 수 있었습니다. SQLite에서 `BEGIN IMMEDIATE`로 조회 전에 쓰기 트랜잭션을 시작하고, **아직 사용되거나 폐기되지 않은 토큰만** 사용 처리하도록 바꿨습니다. 새 대여 QR을 발급할 때는 같은 사용자 **또는** 같은 슬롯에 해당하는 기존 미사용 대여 QR을 폐기합니다.

테스트에서 이전 QR은 API가 `409`로 거부했습니다. 현재 QR을 별도 DB 연결에서 동시에 검증했을 때는 **대여 허가 1건과 `409` 예외 1건**을 확인했습니다.

[QR과 센서 동시 처리 테스트](server/tests/test_concurrency.py)

## 2. 같은 센서 신호가 반복돼도 포인트는 한 번만 반환

슬롯이 열렸다고 해서 우산을 가져가거나 돌려놓았다고 볼 수는 없습니다. 그래서 서버는 센서 신호를 받아도 **수령 대기 또는 반납 대기 상태일 때만** 대여 상태를 바꿉니다. 두 센서 처리가 겹치면 쓰기 트랜잭션에서 순서를 정하고, 이미 확정된 경우에는 센서 값만 갱신합니다.

같은 수령 신호 두 개와 같은 반납 신호 두 개를 각각 동시에 처리했습니다. 각 단계에서 상태 확정은 한 번만 일어났고, 다른 처리는 센서 값만 갱신했습니다. 최종 DB에서 **반납 완료, 포인트 차감·반환 기록 각 1건, 대여 전 잔액으로 복원**을 확인했습니다.

[QR과 센서 동시 처리 테스트](server/tests/test_concurrency.py) / [서버 API](server/API.md)

## 팀 프로젝트에서 해결한 연동 문제

장치가 정상 QR을 거절한 원인을 서버와 장치가 기대한 토큰 형식의 차이에서 찾았습니다. 서버 라이브러리에 전달한 값은 32바이트였고, 장치 쪽에서는 인코딩된 토큰을 32글자로 가정하고 있었습니다. 또 앱이 대여 위치를 표시하지 못했을 때는 서버의 실제 응답 구조를 확인해 앱의 데이터 모델을 수정했습니다.

## 기능과 화면

- **Android 앱:** 보관함과 슬롯 상태 조회, 대여·반납 QR 발급, 반납 기한과 대여 이력 조회, 고장 신고. QR을 표시한 뒤 서버를 주기적으로 조회해 센서 확정 결과를 화면에 반영합니다.
- **서버 관리 기능:** 슬롯 사용 중지·재개, 사용자 관리, 상태 변경 이력 조회
- **보관함 API:** QR 검증을 요청하고 슬롯 센서 이벤트를 전달

## 기술과 검증 범위

- **앱:** Kotlin, Retrofit, OkHttp, ZXing
- **서버:** Python, FastAPI, SQLite, pytest
- **자동 검증:** [서버 테스트](.github/workflows/server-tests.yml)는 Ubuntu와 Windows에서 실행하고, [Android 빌드](.github/workflows/android-build.yml)는 디버그와 릴리스 APK를 빌드합니다.

동시성 테스트는 두 작업의 출발 시점을 맞추고, 별도 SQLite 연결에서 서비스 함수를 직접 호출합니다. HTTP 요청 전체나 실물 보관함을 포함한 자동 테스트는 아닙니다. 또 QR 검증 후 우산을 가져가지 않으면 수령 대기 상태를 자동으로 취소하는 기능은 없습니다. 프로젝트 당시에는 서버를 Railway에 배포했고, 현재는 배포를 중단했습니다.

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
