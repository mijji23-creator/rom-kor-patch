# SFC 드래곤 나이트 4 (Dragon Knight 4) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/dragonknight4-sfc-v1.0/DragonKnight4_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 드래곤 나이트 4 (Dragon Knight 4) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/) |
| 실제 파일명 | `DragonKnight4_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `DragonKnight4_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 1.23 MiB (1,285,032 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`63baf2796aed3419692977e7e0eaf13af5c65ebf5b9e034a797ea9fd354138d6`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Dragon Knight 4 (J).smc` | 3,145,728 bytes (3.00 MiB) | SHA-256 `c48795aec0ba04da3409892aa89988e7d4757b4e6e63a5de9f16794ce17a9617` |  |

<!-- krpatch-original-files:end -->

## 사용 방법

1. 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html을 브라우저에서 엽니다.
2. 아래의 일본판을 선택하고 한글패치 적용을 누릅니다.
3. 한글판 파일 저장을 눌러 생성된 SFC 파일을 실행합니다.

적용기는 인터넷 연결 없이 작동합니다. 헤더 없는 3,145,728바이트 파일과 512바이트 복사기 헤더가 붙은 파일을 지원합니다. 별도 BPS·IPS 도구를 사용한다면 헤더 없는 원본에 둘 중 하나만 적용하세요.

원본 CRC32 `52FC7228` · 한글판 4,194,304바이트 · CRC32 `D050D7CE` · SHA-256 `4b71a2e88edcbb9a2e60f3398283a47d9bfa5aa5614a6e5867e16013bcbc4e3c`

## 변경 내역

2026-12-26 v1.0 최초 배포

- 대사와 선택지, 메뉴, 부대·적 이름, 지명, 아이템, 전투 대사, 후일담, 제작진 소개를 한국어로 옮겼습니다.
- 타이틀 로고, 전투 말풍선, 확인창, 전투 장면의 부대 이름을 한글로 새로 그렸습니다.
- New Game, Continue, SAVE, YES, NO, GAME OVER와 저작권 표기는 원작 표기를 사용합니다.
- 글꼴은 Galmuri와 나눔명조입니다. 라이선스는 동봉된 파일에서 확인할 수 있습니다.

## 확인 및 문제 해결

SNES9x에서 이야기 구간 63곳의 진입, 선택지, 전투 배치와 교전, 승리와 패배, 전투 중 저장과 이어하기, 엔딩 마지막 화면을 확인했고 bsnes에서 타이틀과 도입부를 확인했습니다. 각 구간은 디버그로 진입해 확인했으며, 처음부터 끝까지 이어서 진행한 것은 아닙니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이미 한글패치가 적용된 파일에는 다시 적용할 필요가 없습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
