# SFC 신 모모타로 전설 (Shin Momotarou Densetsu) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/shinmomotaro-sfc-v1.1/ShinMomotaro_SFC_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 신 모모타로 전설 (Shin Momotarou Densetsu) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-shin-momotarou-densetsu-korean-patch.html) |
| 실제 파일명 | `ShinMomotaro_SFC_KoreanPatch_v1.1.zip` |
| 표시 이름 | `ShinMomotaro_SFC_한글패치_v1.1.zip` |
| 파일 크기 | 732.21 KiB (749,778 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`a890209c731f07cec632dbc051abd1b27ca3651aa47e5bce94718a794f570825`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Shin Momotarou Densetsu (Japan).sfc` | 2,097,152 bytes (2.00 MiB) | CRC32 `68AEA5B8` | 실제 작업 파일명: smd.sfc. 작업 파일명. 표준 비인터리브 덤프. |
| `신 모모타로 전설(J).smc` | 2,097,152 bytes (2.00 MiB) | CRC32 `62F1D274` | 옛 인터리브 덤프, 동봉 전용 BPS. 작업 파일명 smd_interleaved_orig.sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Shin Momotarou Densetsu (Japan), 2MB 롬 (표준 덤프·헤더 있는 롬·인터리브 덤프용 패치가 모두 들어 있음)

원본 롬에 BPS·IPS 패치를 적용하는 방식입니다.

- 메뉴: 대화·도구·술·장비·능력·명령·특별·조사, 설정(대사 속도·걸음 속도·음악), 파일 선택

## 준비물

- 일본판 신 모모타로 전설 롬 파일 (헤더 없는 2MB, CRC32 68AEA5B8 )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 신 모모타로 전설 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기와 CRC32를 먼저 봅니다. 이 게임은 옛 복사기 형식(인터리브)으로 뜬 롬도 돌아다니기 때문에, 크기가 같아도 내용이 다를 수 있습니다.
3. CRC32가 68AEA5B8 이면 ShinMomotaro_SFC_한글.bps 를 적용합니다. 크기가 2,097,664바이트(앞에 512바이트 헤더)면 ShinMomotaro_SFC_한글_헤더있는롬용.ips 를 씁니다.
4. CRC32가 62F1D274 인 인터리브 롬이면 ShinMomotaro_SFC_한글_인터리브롬용.bps 를 적용합니다. 어느 쪽에서 만들어도 결과는 같은 롬이 됩니다.
5. 한글 글꼴과 대사를 넣느라 롬이 4MB로 늘어납니다. 다 된 롬의 CRC32는 9B0CE942 입니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 ShinMomotaro.sfc 옆에 ShinMomotaro.bps 를 두는 식입니다.

ShinMomotaro_SFC_한글.bps, ShinMomotaro_SFC_한글.ips, ShinMomotaro_SFC_한글_헤더있는롬용.ips, ShinMomotaro_SFC_한글_인터리브롬용.bps, 읽어주세요.txt, 글꼴 라이선스

이름 칸이 4바이트라서 영문 4자까지 들어갑니다.

파일 선택, 오프닝, 필드 메뉴 전체와 설정 화면, 무기점·찻집·의원·여관·신사, 전투(명령·대상·보상·레벨업·날씨 표시), 퀴즈, 영문 이름 입력, 후반 보스전과 엔딩 스태프 롤까지 원작과 나란히 놓고 확인했고, Mesen2와 RetroArch(snes9x 코어)에서 돌려 봤습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 정해진 롬에만 맞습니다. 롬의 CRC32가 68AEA5B8 인지 62F1D274 인지 확인하고 맞는 파일을 써 주십시오. 롬 크기가 2,097,664바이트라면 헤더 있는 롬용 IPS를 쓰시면 됩니다.

화면이 하얗거나 멈출 때 롬이 4MB로 늘어나므로 4MB 롬을 읽을 수 있는 에뮬레이터를 쓰셔야 합니다.

예전 저장 파일 원판에서 만든 저장 파일은 이름이 일본어로 남아 있어서, 한글 롬에서 새로 시작하시는 것을 권합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.

## 수정 내역

2026-12-26 · v1.1 · 대사 500곳 이상을 원문과 다시 대조해 어색한 문장과 뜻이 다른 문장을 고쳤습니다.
2026-12-26 · v1.1 · 사람·선인·땅·물건·술법 이름이 장면마다 다르게 나오던 것을 한 가지 표기로 통일했습니다.
2026-12-26 · v1.1 · 아수라의 세 가지 노래 수수께끼와 별의 우물의 칼 이름이 서로 맞지 않던 것을 고쳤습니다.
2026-12-26 · v1.1 · 동물 동료의 기본 이름과 능력 창, 전투 문구의 표현을 맞췄습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
