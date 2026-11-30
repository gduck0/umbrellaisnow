# 우산있나우

캠퍼스 우산 보관함을 앱으로 열고, 실제 수령과 반납을 센서로 확인하는 무인 대여 서비스입니다.

<table>
  <tr>
    <td align="center" valign="middle">
      <img src="docs/images/slot-selection.jpg" alt="대여 가능, 대여 중, 점검 중인 슬롯을 보여 주는 Android 앱" width="144"><br>
      <sub>앱의 슬롯 선택 화면</sub>
    </td>
    <td valign="middle">
      <h3>QR로 열고, 센서로 확정</h3>
      <ol>
        <li><strong>QR 받기:</strong> 앱에서 대여할 슬롯을 고릅니다.</li>
        <li><strong>보관함 열기:</strong> QR을 검증하면 슬롯이 열리고 보증금 포인트가 차감됩니다.</li>
        <li><strong>대여 확정:</strong> 우산을 꺼내면 센서가 감지해 서버에 알립니다.</li>
      </ol>
      <p>반납은 센서가 우산이 들어온 것을 확인한 뒤 완료됩니다. <strong>같은 반납 신호 두 건을 동시에 처리해도 포인트 반환은 한 건</strong>이었습니다.</p>
      <sub>보증금은 개발용 포인트입니다. 실제 결제와 연결하지 않았습니다.</sub>
    </td>
  </tr>
</table>

**3인 팀 캡스톤디자인 (2026년 3–6월)**

- **내 역할:** Android 앱, FastAPI 서버, 보관함 연동 API
- **팀원 역할:** 보관함 제작, Raspberry Pi 제어 (장치 코드는 이 저장소에 없음)
- **개인 후속 개선 (2026년 8–10월):** 중복 QR과 센서 요청이 대여 상태나 포인트에 두 번 반영되지 않도록 개선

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
