# PS1 프론트 미션 1st (Front Mission 1st) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/frontmission1st-ps1-final/FrontMission1st_PS1_KoreanPatch_Final.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 프론트 미션 1st (Front Mission 1st) 한글패치 |
| 버전 | Final |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/ps1-1st-front-mission-1st.html) |
| 실제 파일명 | `FrontMission1st_PS1_KoreanPatch_Final.zip` |
| 표시 이름 | `FrontMission1st_PS1_한글패치_Final.zip` |
| 파일 크기 | 1.49 MiB (1,562,028 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`97106e859d476b3a21c88326fa49134bb53e78dd2357dcb6e8af55ade70c8688`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Front Mission 1st (Japan).bin` | 94,639,776 bytes (90.26 MiB) | CRC32 `15581A1E` | 일본판 BIN |
| `Front Mission 1st (Japan).cue` | 91 bytes (91 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | Front Mission 1st (Japan), 단일 트랙 BIN/CUE

## 준비물과 적용 방법

일본판 Front Mission 1st의 BIN 파일이 필요합니다. 한 트랙으로 된 BIN/CUE 구성이어야 하고, 원본 CRC32는 15581A1E입니다. 다른 지역판이나 이미 패치된 파일에는 적용되지 않습니다.

1. 아래 파일을 받아 새 폴더에 압축을 풉니다.
2. 한글패치_적용.html 을 Chrome에서 엽니다.
3. 일본판 원본 BIN을 고르고 한글 패치 적용 을 누릅니다.
4. 완성된 BIN 저장 과 실행용 CUE 저장 을 눌러 같은 폴더에 저장합니다.
5. 저장한 CUE를 에뮬레이터에서 실행합니다.

원본 BIN을 고르고 적용하는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1jUBf1qHrImwh1dLcQqKyqv8Kt2TMKMMJ=s0)

적용기는 파일을 인터넷으로 보내지 않고 PC 안에서만 처리하며, 원본은 덮어쓰지 않습니다. 브라우저에서 메모리가 부족하면 압축 파일에 든 apply_patch.py를 쓰면 됩니다. 이 방법에는 Python 3.11 이상과 xdelta3가 따로 필요합니다.

## 적용이 안 될 때

원본이 맞지 않는다는 안내가 나오면 CUE가 아니라 BIN을 골랐는지, 일본판이 맞는지 확인합니다. 그래도 같으면 압축 파일 안의 읽어주세요.txt에 적힌 해시와 원본 파일의 해시를 비교해 보세요. 원래대로 돌아가려면 보관해 둔 일본판 CUE를 실행하면 됩니다.

번역 오류나 화면 문제를 알려 주실 때는 어느 시나리오의 몇 번째 임무인지, 어떤 장소에서 무엇을 눌렀는지 적어 주시면 찾기 쉽습니다.

번역·패치: 미지23 검수: 제보자(한식구 카페) 글꼴: Galmuri(OFL) 적용기: RomPatcher.js · Marc Robledo

패치 파일만 포함하며 원본 게임은 제공하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

일본판 원본 BIN에 적용합니다.
