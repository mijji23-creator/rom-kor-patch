# PS1 여신이문록 페르소나 (Be Your True Mind Megami Ibunroku Persona) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/persona1-ps1-v1.8/Persona1_PS1_KoreanPatch_v1.8.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 여신이문록 페르소나 (Be Your True Mind Megami Ibunroku Persona) 한글패치 |
| 버전 | v1.8 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/ps1-1-be-your-true-mind-megami-ibunroku.html) |
| 실제 파일명 | `Persona1_PS1_KoreanPatch_v1.8.zip` |
| 표시 이름 | `Persona1_PS1_한글패치_v1.8.zip` |
| 파일 크기 | 118.06 MiB (123,796,160 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`0bbd6e6d45bb0e3e6fe31bab830e2ebfefa3942c13b337feec91aa982075dc19`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Megami Ibunroku Persona - Be Your True Mind (Japan) (Rev 1).bin` | 699,672,960 bytes (667.26 MiB) | CRC32 `FB8E5E2D` | 일본판 Rev 1 |
| `Megami Ibunroku Persona - Be Your True Mind (Japan) (Rev 1).cue` | 125 bytes (125 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | Megami Ibunroku Persona - Be Your True Mind (Japan) (Rev 1), 단일 트랙 BIN/CUE

## 준비물과 적용 방법

일본판 Rev 1의 BIN 파일이 필요합니다. 한 트랙으로 된 BIN/CUE 구성이고 CRC32는 FB8E5E2D입니다. 초판과 북미판, 이미 패치한 파일에는 적용되지 않습니다. 적용기가 파일 이름 대신 내용을 검사해서 맞지 않으면 안내 문구를 띄웁니다.

1. 아래 파일을 받아 새 폴더에 압축을 풉니다.
2. 한글패치 적용기.html 을 PC의 Chrome이나 Edge에서 엽니다.
3. 일본판 Rev 1 원본 BIN을 고르고 2. 한글 패치 적용 을 누릅니다.
4. 완성된 BIN 저장 과 실행용 CUE 저장 을 눌러 같은 폴더에 저장합니다. 파일 이름은 바꾸지 않습니다.
5. 저장한 CUE를 에뮬레이터에서 엽니다.

원본 BIN을 고르고 적용을 마친 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1UJLN8sE80X6Kd54eGpg5VeAC7gVn36Uy=s0)

적용기는 파일을 인터넷으로 보내지 않고 원본도 덮어쓰지 않습니다. 자막을 넣은 영상이 들어 있어 패치 파일이 큰 편입니다. 브라우저 메모리가 부족하면 다른 프로그램을 닫고 다시 시도하거나 압축 파일에 든 apply_patch.py를 쓰면 됩니다. 이 방법에는 Python 3.11 이상과 xdelta3가 따로 필요합니다.

에뮬레이터의 강제 저장 파일도 패치 전에 만든 것은 쓰지 않습니다.

## 적용이 안 될 때

판본이 맞지 않는다는 안내가 나오면 CUE가 아니라 BIN을 골랐는지, 일본판 Rev 1이 맞는지 봅니다. 압축 파일 안의 읽어주세요.txt에 원본과 결과 파일의 해시가 적혀 있습니다. 원래대로 돌아가려면 보관해 둔 일본판 CUE를 실행하면 됩니다.

번역·패치: 미지23 글꼴: Galmuri(OFL), 나눔글꼴(OFL) 적용기: RomPatcher.js · Marc Robledo

패치 파일만 포함하며 원본 게임은 제공하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

이 글의 PS1 여신이문록 페르소나 한글패치는 이벤트와 악마 교섭 대사, 전투와 메뉴, 던전 간판, 영상 음성까지 한국어로 바꾼 것이고 일본판 Rev 1 BIN에 적용합니다.

## 수정 내역

2026-12-25 · v1.8 · - 대사와 소지품에서 서로 다르게 나오던 물건 이름을 통일했습니다. (시큐리티 카드, 로제타 석비, 버팔로 비츠, 풀바 대거, 보름달 석판, 거울 조각, 대모테 안경, 가글 드링크)
2026-12-25 · v1.8 · - 이세계 학교 안뜰 보스의 이름을 대사와 전투에서 모두 「텟소」로 맞췄습니다.
2026-12-25 · v1.8 · - 난조와 마키의 어색한 대사 두 곳을 고쳤습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
