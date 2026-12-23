# PS1 프론트 미션 2 (Front Mission 2) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/frontmission2-ps1-v2.2/FrontMission2_PS1_KoreanPatch_v2.2.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 프론트 미션 2 (Front Mission 2) 한글패치 |
| 버전 | v2.2 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/ps1-2-front-mission-2.html) |
| 실제 파일명 | `FrontMission2_PS1_KoreanPatch_v2.2.zip` |
| 표시 이름 | `FrontMission2_PS1_한글패치_v2.2.zip` |
| 파일 크기 | 23.77 MiB (24,925,641 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`5695204a8d3b996104b2b31f29f1941dbd364f790dfea8a195ca05befff2b78e`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Front Mission 2 (Japan, Asia).bin` | 430,455,984 bytes (410.51 MiB) | CRC32 `119787E4` | 일본·아시아판 BIN |
| `Front Mission 2 (Japan, Asia).cue` | 95 bytes (95 B) | CRC32 `9C8B16FD` | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본·아시아 초판 SLPS-01000 / SCPS-45116

파일럿 상태 화면

![안내 화면](https://lh3.googleusercontent.com/d/14jrIMZMAPnufWIj4LPXszJKVNZIP0xvO=s0)

파일럿은 적 파츠를 부술 때마다 아너 포인트를 얻고, 별이 3개를 넘으면 별이 늘 때마다 아너 스킬을 익힐 수 있습니다.

원작에서 영어로 나오던 메인 메뉴, 격납고·셋업 메뉴, 전투 중 유닛 메뉴와 상태 화면, 세이브 화면도 한글로 바꿨습니다.

## 패치 적용

일본·아시아 초판의 단일 트랙 BIN, 또는 그 BIN이 든 ZIP을 준비합니다. 원본 BIN의 CRC32는 119787E4 입니다.

1. 한글 패치 ZIP을 새 폴더에 풉니다.
2. Chrome에서 한글패치_적용.html 을 열고 원본 ZIP이나 BIN을 고릅니다.
3. 한글 패치 적용 을 누르고 결과 BIN과 CUE를 같은 폴더에 저장합니다.
4. 에뮬레이터에서 결과 CUE를 엽니다.

원본 ZIP을 고른 오프라인 한글 패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1EBXS8AK0MDoOMIBaq1wxE3_0MrIxs16z=s0)

파일은 내 PC 안에서만 처리됩니다. 브라우저로 안 되면 Python 3.11과 xdelta3를 설치하고 같이 들어 있는 apply_patch.py를 쓰면 됩니다.

에뮬레이터에서 원작과 나란히 놓고 오프닝, 튜토리얼, 초반 임무와 지도 이동, 후반 대사, 엔딩 영상과 스태프 롤, 마지막 저작권 화면까지 확인했습니다.

게임별로 메모리 카드를 따로 만드는 에뮬레이터에서는 한글판 BIN 이름이 달라 새 카드로 잡힐 수 있습니다.

원본으로 하던 세이브를 이어 하려면 카드 파일을 복사해 두고 옮겨 쓰면 됩니다.

## 적용이 안 될 때

원본이 맞지 않는다고 나오면 ZIP 안 BIN의 CRC32부터 확인합니다. 제목이 같아도 재발매판이나 다른 패치를 씌운 BIN은 내용이 다릅니다. 패치한 뒤 에뮬레이터에서 열리지 않으면 결과 BIN과 CUE가 같은 폴더에 있는지 봅니다. BIN 이름을 바꿨다면 CUE 첫 줄의 이름도 똑같이 바꿔야 합니다.

번역이나 화면 문제를 알려 주실 때는 임무 번호와 장소, 문제가 나오기 직전에 한 조작을 같이 적어 주시면 같은 장면을 찾기 쉽습니다.

번역·패치 미지23 한글 글꼴 나눔고딕·Galmuri11·Galmuri9·Galmuri7·나눔명조(OFL) 적용기 RomPatcher.js · Marc Robledo

배포 파일에는 패치와 적용기만 들어 있습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

### 이전 수정 내역

2026-12-20 · v2.1 · 지도 화면 왼쪽 작은 기록창에서 적·아군이 수리나 탄약 보충 아이템을 쓸 때 제목과 부위 이름이 깨지던 문제를 고쳤습니다. 이 창은 원작처럼 영문(H.POINT GAIN, BULLET GAIN, Body 등)으로 표시되고, 유닛 상태 창 등의 부위 이름은 한글 그대로입니다.

## 수정 내역

2026-12-23 · v2.2 · 스토리 투기장 상대 이름이 전투 화면과 공격 안내 지도에서 깨지던 문제를 고쳤습니다. 이 이름들은 원작처럼 영문(PYTHON, JAN, MEAT 등)으로 표시되며, 같은 문제가 생길 수 있던 다른 마을 투기장의 상대 이름(MINE, DINE, PINE)도 함께 고쳤습니다. 작은 메뉴에서 알아보기 어렵던 술집·아지트·파츠 등의 글자 모양을 다듬고, 전체 대사를 원문과 다시 대조해 어색하거나 빠진 번역과 서로 다른 표기를 바로잡았습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
