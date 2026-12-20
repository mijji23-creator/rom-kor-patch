# PS1 뱀파이어 헌터 D (Vampire Hunter D) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/vampirehunterd-ps1-v1.0/VampireHunterD_PS1_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 뱀파이어 헌터 D (Vampire Hunter D) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/ps1-d-d-vampire-hunter-d.html) |
| 실제 파일명 | `VampireHunterD_PS1_KoreanPatch_v1.0.zip` |
| 표시 이름 | `VampireHunterD_PS1_한글패치_v1.0.zip` |
| 파일 크기 | 44.35 MiB (46,500,026 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`5541566bae55a797507624ad6e86f370c77aa5fbc3faa923da0aa3c1efeb5aae`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Vampire Hunter D (Japan) (Rev 1).bin` | 552,362,496 bytes (526.77 MiB) | CRC32 `5BD215C4` | 일본판 Rev 1 |
| `Vampire Hunter D (Japan) (Rev 1).cue` | 98 bytes (98 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | Vampire Hunter D (Japan) (Rev 1), 단일 트랙 BIN/CUE

## 준비물과 적용 방법

일본판 Vampire Hunter D의 Rev 1 BIN 파일이 필요합니다. 한 트랙으로 된 BIN/CUE 구성이어야 하고, 원본 CRC32는 5BD215C4입니다. 초판(Rev 0, CRC32 3C15EDBB)과 북미·유럽판, 이미 패치된 파일에는 적용되지 않습니다. 적용기가 파일 이름이 아니라 내용을 검사해서 맞지 않으면 안내 문구를 띄웁니다.

1. 아래 파일을 받아 새 폴더에 압축을 풉니다.
2. 한글패치 적용기.html 을 Chrome이나 Edge에서 엽니다.
3. 일본판 Rev 1 원본 BIN을 고르고 2. 한글 패치 적용 을 누릅니다.
4. 완성된 BIN 저장 과 실행용 CUE 저장 을 눌러 같은 폴더에 저장합니다. 파일 이름은 바꾸지 않습니다.
5. 저장한 CUE를 에뮬레이터에서 실행합니다.

원본 BIN을 고르고 적용하는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/155ELi5R7Vxo9RMttn5YSCLX-qrdvGj0p=s0)

적용기는 파일을 인터넷으로 보내지 않고 PC 안에서만 처리하며, 원본은 덮어쓰지 않습니다. 영상에 자막을 넣느라 패치 파일이 큰 편이어서 브라우저 메모리가 부족하면 다른 프로그램을 닫고 다시 시도합니다. 그래도 안 되면 압축 파일에 든 apply_patch.py를 쓰면 됩니다. 이 방법에는 Python 3.11 이상과 xdelta3가 따로 필요합니다.

## 적용이 안 될 때

원본이 맞지 않는다는 안내가 나오면 CUE가 아니라 BIN을 골랐는지, 일본판 Rev 1이 맞는지 확인합니다. 초판이라는 안내가 나오면 Rev 1 원본을 따로 구해야 합니다. 그래도 안 되면 압축 파일 안의 읽어주세요.txt에 적힌 해시와 원본 파일의 해시를 비교합니다. 원래대로 돌아가려면 보관해 둔 일본판 CUE를 실행하면 됩니다.

번역 오류나 화면 문제를 알려 주실 때는 어느 장소에서 무엇을 조사했는지, 어떤 대사 바로 뒤였는지 적어 주시면 찾기 쉽습니다.

번역·패치: 미지23 글꼴: Galmuri11(OFL) 적용기: RomPatcher.js · Marc Robledo

패치 파일만 포함하며 원본 게임은 제공하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

일본판 Rev 1 원본 BIN에 적용합니다.

SwanStation과 PCSX ReARMed에서 실행을 확인했습니다. 이 글의 사진은 SwanStation의 내부 해상도를 높여 찍은 화면입니다.
