<p align="center">
  <img src=".github/assets/aionyx-logo.png" alt="AIONYX" width="380">
</p>

<p align="center"><strong>Beyond the Battle.</strong></p>

<p align="center">
  <a href="https://github.com/msriver/AIONYX-releases/releases/latest"><img alt="최신 버전" src="https://img.shields.io/github/v/release/msriver/AIONYX-releases?style=flat-square&label=release&color=7C3AED"></a>
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/platform-Windows%2011%20x64-0078D4?style=flat-square">
  <img alt="Rust" src="https://img.shields.io/badge/core-Rust-B7410E?style=flat-square&logo=rust&logoColor=white">
  <img alt="egui (eframe)" src="https://img.shields.io/badge/UI-egui%20(eframe)-C9A45C?style=flat-square">
  <img alt="Npcap" src="https://img.shields.io/badge/capture-Npcap-2D6DB5?style=flat-square">
  <img alt="무료" src="https://img.shields.io/badge/price-free-2EA043?style=flat-square">
</p>

<p align="center">
  <a href=".github/assets/screens/meter.png"><img src=".github/assets/screens/meter.png" alt="딜미터 오버레이: 파티원별 DPS와 보스 체력, 전투 시간" height="200"></a>
  <a href=".github/assets/screens/job-overlay.png"><img src=".github/assets/screens/job-overlay.png" alt="딜사이클 알리미의 직업 오버레이: 살의 중첩과 남은 시간 (테마 세 가지)" height="200"></a>
  <a href=".github/assets/screens/damage-floater.png"><img src=".github/assets/screens/damage-floater.png" alt="데미지 플로터: 내가 준 피해와 치명타·강타 표시" height="200"></a>
</p>

<p align="center"><sub>딜미터 오버레이 · 딜사이클 알리미 · 데미지 플로터 (시험 데이터 화면)</sub></p>

## 소개

**AIONYX**는 AION2(아이온2) 플레이를 더 빛나게 해 줄 유틸리티 앱입니다.
무료로 쓸 수 있고, AION2 공식 앱이 아닌 팬 메이드 앱입니다. 지금은 아이온2 한국 서버를 지원합니다.

이 저장소에는 실행 파일과 릴리스 노트만 있고, 소스 코드는 없습니다.

### 주요 기능

- **딜미터 오버레이**: 나와 파티원의 DPS·누적 피해, 공격 대상의 체력, 전투 시간을 게임 화면 위에 작게 보여 줍니다. 보스는 늘 추적하고, 일반 몬스터와 허수아비는 설정에서 켭니다.
- **딜사이클 알리미**: 고른 버프가 끝나기 몇 초 전(기본 1초)에 소리로 알리고, 작은 직업 오버레이에 남은 시간과 중첩을 보여 줍니다. 지금은 살성의 "살의"를 지원하며, 처음에는 꺼져 있습니다.
- **데미지 플로터**: 내가 적에게 준 피해를 원하는 자리에 숫자로 띄웁니다. 설정에서 켭니다.
- **숙제 추적기**: 캐릭터·서버별 일일·주간 숙제를 체크합니다. 초기화 시각이 지난 체크는 앱을 켤 때 풀리고, 캐릭터 목록은 게임에 접속하면 저절로 채워집니다.
- **게임을 가리지 않는 오버레이**: 위치를 잠그면 마우스 클릭이 게임으로 통과하고, 투명도를 조절할 수 있습니다.
- **자동 업데이트**: 켤 때 새 버전이 있으면 받아서 바꿉니다. 끌 수 있습니다.

> AION2(아이온2)는 해당 권리자의 상표입니다. AIONYX는 AION2의 공식 앱이 아닙니다.

## 받는 법

1. 오른쪽 **Releases**에서 최신 버전을 엽니다.
2. `AIONYX.exe`를 받아 원하는 폴더에 두고 실행합니다. Windows 11(x64)에서 씁니다.
3. 패킷을 읽으려면 [Npcap](https://npcap.com/)이 설치되어 있어야 합니다.

받은 파일이 맞는지는 같은 Release의 `AIONYX.exe.sha256`(SHA-256 값)과 비교해 확인할 수 있습니다.

```powershell
Get-FileHash .\AIONYX.exe -Algorithm SHA256
```

### 자동 업데이트

AIONYX는 켤 때 이 저장소의 최신 Release를 보고, 새 버전이 있으면 받아서 바꾼 뒤 다시 켭니다.
이 저장소에서 받기만 하고 아무것도 올리지 않습니다. 설정 창 > 시스템에서 끌 수 있습니다.

## 라이선스

- AIONYX는 무료로 쓸 수 있습니다. 소스 코드는 공개하지 않습니다.
- `AIONYX.exe`에 함께 들어 있는 라이브러리·글꼴·효과음·아이콘의 라이선스 고지는 각 Release의 `THIRD-PARTY-LICENSES.txt`에 있습니다.
- Npcap은 AIONYX에 들어 있지 않습니다. 사용자가 [Npcap](https://npcap.com/)을 따로 설치하며, Npcap에는 Npcap 자체의 라이선스가 적용됩니다.

## 권한과 정보 수집

### 필요한 것

| 항목 | 내용 |
| --- | --- |
| Npcap | 게임 패킷을 읽는 데 씁니다. Npcap 설치 프로그램은 드라이버를 설치하므로 설치할 때 관리자 권한이 필요합니다. |
| 관리자 권한 | AIONYX를 실행할 때는 필요 없습니다. 다만 Npcap을 설치할 때 `Restrict Npcap driver's access to Administrators only`를 켰다면 AIONYX도 관리자 권한으로 실행해야 패킷을 읽을 수 있습니다. |
| 인터넷 연결 | 자동 업데이트에만 씁니다. 연결되지 않아도 딜미터는 그대로 켜집니다. |

### 하는 일

- 게임 서버와 주고받는 패킷의 복사본을 Npcap으로 **읽기만** 합니다.
- 어느 연결이 게임의 것인지 찾으려고 Windows의 프로세스 목록(실행 파일 이름)과 TCP 연결 목록을 봅니다.
- 단축키 두 개(`Ctrl + Shift + F9` 오버레이 잠금, `Ctrl + Shift + F10` 종료)를 Windows에 등록합니다. 키보드를 후킹하지 않습니다.
- 잠긴 오버레이의 단추를 누를 수 있게 마우스 커서의 위치와 표시 여부를 읽습니다.

### 하지 않는 일

- 게임 패킷을 만들거나 바꾸거나 보내지 않습니다.
- 게임 클라이언트 파일과 게임 프로세스의 메모리를 건드리지 않습니다. 게임 프로세스를 열지도 않습니다.
- 게임에 키보드·마우스 입력을 보내지 않습니다. 매크로 기능이 없습니다.

### 이 PC에 저장하는 것

아래 표의 파일은 모두 `%APPDATA%\AIONYX` 폴더에 저장합니다. 디버깅 모드나 패킷 저장을 켜면 설정 창 > 일반 설정 > 문제 해결에 **저장 폴더 열기** 단추가 보입니다. 탐색기 주소 창에 `%APPDATA%\AIONYX`를 넣어도 열립니다.

| 파일 | 언제 | 내용 |
| --- | --- | --- |
| `settings.json` | 늘 | 설정 창의 값(표시 옵션, 알림, 고른 소리 파일의 경로, 자동 업데이트 등) |
| `overlay-position.txt`, `job-overlay-position.txt`, `floater-position.txt` | 창을 옮겼을 때 | 메인 오버레이, 직업 오버레이, 데미지 플로터의 위치 |
| `homework.json` | 게임에 접속했을 때 (숙제 창을 열지 않아도 자동) | 내 캐릭터의 ID·이름·레벨·직업·서버, 마지막으로 접속한 시각, 숙제 체크와 체크한 시각 |
| `logs\AIONYX-<날짜>.log` | 디버깅 모드를 켰을 때 (기본 꺼짐) | 오류와 상태 변화, 해석하지 못한 패킷의 일부. 파티원 기록도 들어갈 수 있습니다. |
| `logs\AIONYX-오류종료-….log`, `logs\AIONYX-시작실패-….log` | 앱이 오류로 꺼지거나 시작하지 못했을 때 (설정과 관계없이) | 앱 버전, 오류 내용과 위치. 패킷 내용은 넣지 않습니다. |
| `captures\AIONYX-capture-….pcap` | 패킷 저장을 켰을 때 (기본 꺼짐) | 게임 연결의 패킷 전체. 파티원 기록도 들어 있습니다. |
| `captures\AIONYX-미확인보스-….pcap`, 같은 이름의 `.txt` | 앱의 보스 목록에 없는 보스를 만났을 때 (설정과 관계없이 자동) | 그 전투의 패킷(보스가 나오기 30초 전부터)과 알아낸 값·전투 결과. 파티원 기록도 들어 있습니다. 밖으로 보내지 않습니다. |

- 딜미터의 전투 기록은 앱이 켜져 있는 동안 메모리에만 두고, 앱을 끄면 사라집니다. 전투 기록을 따로 파일로 저장하는 기능은 없습니다. 다만 위 표의 미확인 보스 기록(`.txt`)에는 그 전투의 결과가, 디버깅 로그에는 전투의 시작과 끝이 남습니다.
- 로그는 켤 때 7일이 지난 것과, 합계가 20MB를 넘으면 오래된 것부터 지웁니다. 패킷 저장 파일은 하나가 500MB를 넘으면 새 파일로 나누고, 합계가 2GB를 넘으면 오래된 것부터 지웁니다. 미확인 보스 패킷(`.pcap`)은 합계가 1GB를 넘으면 오래된 것부터 지웁니다. 같은 이름의 `.txt`는 지우지 않습니다.
- 설정 창의 **캐시 삭제**는 로그와 패킷 저장 파일을 지웁니다. 미확인 보스 기록은 지우지 않으므로, 필요 없으면 `captures` 폴더에서 직접 지웁니다.
- `homework.json`을 읽지 못하면 새로 시작하기 전에 원래 파일을 `homework.json.bak`으로 복사해 둡니다.
- 자동 업데이트 중에는 `AIONYX.exe` 옆에 `AIONYX.exe.new`(받는 중인 파일)와 `AIONYX.exe.old`(바꾸기 전 파일)가 생깁니다. `.new`는 바꾸면서 `AIONYX.exe`가 되고, `.old`는 새 버전이 켜질 때 지웁니다. 같은 폴더에 `VERSION.txt`가 있으면 새 버전 값으로 고칩니다.
- `AIONYX.exe`를 쓰기 권한이 없는 폴더(예: `C:\Program Files`)에 두면 자동 업데이트가 파일을 바꾸지 못하므로, 받지 않고 지금 버전으로 켭니다.
- 이 파일들은 내 PC에만 남습니다. AIONYX에는 이것을 밖으로 올리거나 공유하는 기능이 없습니다. 로그와 패킷 파일에는 파티원의 캐릭터 이름 같은 다른 사람의 정보가 들어 있을 수 있으니, 다른 사람에게 보낼 때 주의해 주세요.

### 네트워크로 보내는 것

- **업데이트 확인만** 합니다. `api.github.com`에서 이 저장소의 최신 Release 정보를 받고(GET), 새 버전이 있으면 이 저장소의 Release에서 `AIONYX.exe.sha256`과 `AIONYX.exe`를 받습니다. 받을 때 GitHub의 파일 서버로 넘겨질 수 있습니다.
- 앱이 요청에 넣는 정보는 앱 이름과 버전이 든 User-Agent(예: `AIONYX/0.1.12`)뿐입니다. 일반 웹 요청이므로 GitHub는 접속한 IP 주소를 알 수 있습니다.
- 설정 창 아래 줄(버전 옆)과 시스템 화면의 GitHub 마크나 **저장소 열기**를 누르면 기본 브라우저로 이 저장소를 엽니다.
- 그 밖의 통신은 하지 않습니다. 전투 기록, 캐릭터 정보, 개인 정보를 밖으로 보내지 않습니다.
- 자동 업데이트를 끄려면 설정 창 > **시스템** > **자동 업데이트**를 끄고 **적용**합니다. 끄면 켤 때 확인도 하지 않고, 같은 화면의 **업데이트 확인**을 누를 때만 확인합니다.

### 정보 수집

AIONYX에는 사용 통계·오류 보고를 보내는 원격 측정 기능과 광고가 없습니다. 오류 로그도 내 PC에만 남습니다.
