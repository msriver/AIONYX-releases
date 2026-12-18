# AIONYX 릴리스

아이온2 한국 서버용 무료 PC 보조 앱 **AIONYX**(딜미터기·딜사이클 알리미)의 실행 파일을 내려받는 곳입니다.
이 저장소에는 실행 파일과 릴리스 노트만 있고, 소스 코드는 없습니다.

## 받는 법

1. 오른쪽 **Releases**에서 최신 버전을 엽니다.
2. `AIONYX.exe`를 받아 원하는 폴더에 두고 실행합니다. Windows 11(x64)에서 씁니다.
3. 패킷을 읽으려면 [Npcap](https://npcap.com/)이 설치되어 있어야 합니다.

받은 파일이 맞는지는 같은 Release의 `AIONYX.exe.sha256`(SHA-256 값)과 비교해 확인할 수 있습니다.

```powershell
Get-FileHash .\AIONYX.exe -Algorithm SHA256
```

## 자동 업데이트

AIONYX는 켤 때 이 저장소의 최신 Release를 보고, 새 버전이 있으면 받아서 바꾼 뒤 다시 켭니다.
이 저장소에서 받기만 하고 아무것도 올리지 않습니다. 설정 창 > 시스템에서 끌 수 있습니다.

## 라이선스 고지

AIONYX.exe에 들어 있는 글꼴·라이브러리의 라이선스는 각 Release의 `THIRD-PARTY-LICENSES.txt`에 있습니다.
