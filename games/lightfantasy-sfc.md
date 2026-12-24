# SFC 라이트 판타지 (Light Fantasy) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/lightfantasy-sfc-v1.1/LightFantasy_SFC_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 라이트 판타지 (Light Fantasy) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/) |
| 실제 파일명 | `LightFantasy_SFC_KoreanPatch_v1.1.zip` |
| 표시 이름 | `LightFantasy_SFC_한글패치_v1.1.zip` |
| 파일 크기 | 310.41 KiB (317,859 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`c8e9ff48ac5eb4b1aaa5ebfdaa5124bb9f4562b8fc0bcc3d04b1602bf92cf74b`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Light Fantasy (J).smc` | 1,048,576 bytes (1.00 MiB) | SHA-256 `051f53364975cb37ffb5af639f79a21543592db42c7cee1d6d8d52b5dceebbc2` |  |

<!-- krpatch-original-files:end -->

## 사용 방법

1. 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html을 브라우저에서 엽니다.
2. 아래의 일본판을 선택하고 한글패치 적용을 누릅니다.
3. 한글판 파일 저장을 눌러 생성된 SFC 파일을 실행합니다.

적용기는 인터넷 연결 없이 작동합니다. 일본판 리비전 0의 헤더 없는 1,048,576바이트 파일과 512바이트 복사기 헤더가 붙은 파일을 지원합니다. 별도 BPS·IPS 도구를 사용한다면 헤더 없는 원본에 둘 중 하나만 적용하세요.

원본 CRC32 `17BBF914` · 한글판 2,097,152바이트 · CRC32 `B2F5ED3E` · SHA-256 `d5ea5af0eeade2ce70972026326e01089ba3a947c2b046cc781883bf43736daa`

## 변경 내역

2026-12-24 v1.0 최초 배포

- 대사와 선택지, 주요 메뉴, 아이템과 마법, 동료 정보, 전투 안내, 엔딩 자막을 한국어로 옮겼습니다.
- 기존 타이틀 배경과 색상을 살려 한글 로고를 새로 그렸습니다. 전투 중 말풍선도 한글로 바꿨습니다.
- 이름 입력은 영문과 숫자부터 표시합니다. 일부 능력치와 제작진 이름은 영문 표기를 사용합니다.
- 나눔바른고딕과 나눔명조를 사용했습니다. 글꼴 라이선스는 동봉된 Nanum-OFL.txt에서 확인할 수 있습니다.
- 기술 자료는 [Zarby89의 LightFantasyEnglish](https://github.com/Zarby89/LightFantasyEnglish)를 참조했습니다.

## 확인 및 문제 해결

SNES9x와 Mesen 2에서 부팅과 대사를 확인했습니다. 최종전과 후일담은 디버그로 해당 구간에 진입해 확인했습니다. 마룡전에서 승리 조건을 설정해 후속 대사를 확인하고 엔딩 이벤트에서 크레딧과 마지막 화면까지 진행했습니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이미 한글패치가 적용된 파일에는 다시 적용할 필요가 없습니다. 기존 즉시저장 데이터를 불러왔을 때 표시가 어긋나면 새로 부팅한 뒤 게임 내 저장 데이터로 이어서 진행하세요.

## 수정 내역

2026-12-25 · v1.1 · 상태창의 종족·특징·상태와 전투 중 “대상이 없습니다” 안내를 12픽셀 높이로 키웠습니다. 이름·레벨·상태 항목을 한글로 표시하고 전투 안내창의 여백을 넓혔습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
