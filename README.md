# FTP Lite - FANUC 장비 FTP 파일 전송 (간단 버전)

설비의 FTP 데이터 서버와 내 PC 폴더 사이로 파일을 올리고 내려받는 창 하나만 있는 버전입니다.
모니터링(FOCAS), 시간 알람, 장비 패널 정보, 휴대폰 연결, 설정 백업, 사용 기간(라이선스)은 없습니다.

저장소 맨 위(루트)에 아래 파일이 있어야 합니다.

- `FTP_Lite.pyw`
- `FTP_Lite.ico`
- `.github/workflows/build-exe.yml`

## 빌드
파일을 올리면(push) 자동으로 빌드됩니다. Actions 탭 → 맨 위 실행 → 아래 Artifacts 의 `FTP_Lite-exe` 를 받아 압축을 풀면 EXE 입니다.
수동 실행: Actions → Build EXE → Run workflow.

- `FTP_Lite.exe` : 일반 (윈도우 임시 폴더에 풀림)
- `FTP_Lite_tmp.exe` : 임시 폴더가 막힌 PC 용 (C:\ProgramData 에 풀림)

## 설정 파일
`%LOCALAPPDATA%\FTP Lite\Settings.json` (기존 FTP Manager 와 폴더가 달라서 서로 설정을 건드리지 않습니다).

## 포스트하면 바로 전송 (1.2.0)
설정 → 설정 탭 → "포스트하면 바로 전송" 을 켜면, 지정한 폴더에 새로 저장된 NC 파일을 장비로 바로 보냅니다.

- 저장이 끝나고 1.5초쯤 지나면 장비 목록을 새로 읽고 전송합니다 (번호 규칙은 Enter 전송과 같음).
- 같은 O번호가 장비에 있으면 덮어쓸지 묻습니다.
- 켤 때 이미 있던 파일, 장비에서 내려받은 파일, 이름만 바꾼 파일은 보내지 않습니다. 고쳐서 저장한 파일은 보냅니다.
- 한꺼번에 6개 이상 생기거나 장비가 30초 안에 준비되지 않으면 보내지 않고 창을 띄웁니다.
