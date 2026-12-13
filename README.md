# BANANA ZOOM 내려받기

현미경 관찰부터 AI 탐구까지, 작은 세상을 발견하는 초등 과학 탐구 프로그램 **BANANA ZOOM**의 Windows 배포 파일을 올리는 저장소예요.

- 다운로드 페이지: https://banana-zoom.vercel.app/download
- 설치 및 이용 안내(선생님용): https://banana-zoom.vercel.app/download/guide
- 설치 없이 웹에서 체험: https://banana-zoom.vercel.app/preview

## 지금 상태

**v0.95.1을 공개했어요(2026-12-14).** 설치 파일은 [다운로드 페이지](https://banana-zoom.vercel.app/download)나 이 저장소의 [Releases](https://github.com/sinjhon1245-cell/banana-zoom-downloads/releases/latest)에서 받아요. 이미 설치한 0.95.0·0.95.1 예전 빌드는 운영자 설정의 ‘업데이트 및 다시 시작’으로 새 버전을 받을 수 있어요(설정과 기록은 그대로). 이전 버전 v0.95.0은 Releases에 그대로 있어요.

## 릴리스에 들어가는 파일

| 파일 | 용도 |
| --- | --- |
| `BANANA_ZOOM_Setup.exe` | 설치 파일(권장). 관리자 권한 없이 지금 Windows 사용자 계정에 설치 |
| `BANANA_ZOOM_Portable.zip` | 무설치 버전. 설치가 막힌 PC에서 압축을 풀어 `BANANA ZOOM.exe` 실행 |
| `BANANA_ZOOM_Guide.pdf` | 선생님용 빠른 사용 안내(A4 한 쪽) |
| `SHA256SUMS.txt`, `BUILD.json` | 파일별 SHA-256, 버전과 빌드 정보 |
| `BANANA_ZOOM_THIRD_PARTY_SOURCES.zip` | 함께 든 LGPL·MPL 구성 요소의 대응 소스 |
| `THIRD-PARTY-NOTICES.txt` | 함께 든 소프트웨어의 라이선스 고지 |

- 한 버전의 파일은 공개한 뒤 바꾸지 않아요. 고칠 것이 있으면 새 버전으로 올려요.
- 설치 파일에는 아직 코드 서명이 없어요. “Windows의 PC 보호” 창이 뜰 수 있어요. 학교 보안 정책은 우회하지 말고 정보 담당자에게 문의해 주세요.
- SHA-256은 받은 파일이 공개된 파일과 같은지 확인하는 값이에요(만든 사람을 보증하는 코드 서명과는 달라요). PowerShell: `Get-FileHash .\BANANA_ZOOM_Setup.exe -Algorithm SHA256`
- 설치 파일에는 학생 정보, 운영자 코드, 서버 인증키가 들어 있지 않아요. 0.95.1부터 새 설치는 운영자 코드가 정해지지 않은 채로 시작해요: 앱을 처음 실행하면 열리는 운영자 설정의 ‘공통 운영자 코드’에서 학교나 행사에서 정한 공통 코드를 저장해요(모든 부스 PC에 같은 코드). 예전 안내서에 있던 기본 코드는 이제 새 코드로 쓸 수 없고, 그 코드를 쓰는 PC에는 바꾸라는 안내가 보여요.

이 저장소에는 배포 파일과 안내만 있어요. 현미경 참고 사진의 출처와 라이선스는 https://banana-zoom.vercel.app/explore#credits 에 있어요.
