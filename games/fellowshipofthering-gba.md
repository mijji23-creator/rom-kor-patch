# GBA 반지의 제왕 반지 원정대 (The Lord of the Rings: The Fellowship of the Ring) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/fellowshipofthering-gba-v1.0/FellowshipOfTheRing_GBA_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | GBA 반지의 제왕 반지 원정대 (The Lord of the Rings: The Fellowship of the Ring) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/gba-lord-of-rings-fellowship-of-ring.html) |
| 실제 파일명 | `FellowshipOfTheRing_GBA_KoreanPatch_v1.0.zip` |
| 표시 이름 | `FellowshipOfTheRing_GBA_한글패치_v1.0.zip` |
| 파일 크기 | 205.39 KiB (210,319 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`9756b3349d684ada4217ca6b642b6b9bb55b2a1477b2d9672a1d71ad737311c1`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Lord of the Rings, The - The Fellowship of the Ring (USA).gba` | 8,388,608 bytes (8.00 MiB) | CRC32 `EE0C58BC` |  |

<!-- krpatch-original-files:end -->

## 패치 안내

타이틀은 ROM 안에 따로 들어 있는 원래의 무문자 배경에 금색 한글 로고를 얹었습니다.

## 패치 적용 방법

북미 초판 ALOE(Rev.00)의 원본 .gba 파일을 준비합니다. 이 판본의 CRC32는 EE0C58BC 입니다. 원본의 SHA-256은 압축 파일 안의 읽어주세요.txt 에 적었습니다. 제목이 같은 다른 기종판이나 유럽판에 적용하면 판본 검사에서 멈춥니다.

1. ZIP 파일을 내려받아 원하는 위치에 압축을 풉니다.
2. 브라우저에서 한글패치 적용기.html 을 열고 북미 초판 원본 .gba 파일을 선택합니다.
3. 한글패치 적용 을 누릅니다. 원본과 결과 파일을 검증한 뒤 한글판 저장 버튼이 나타납니다.
4. 한글판을 저장하고, GBA 에뮬레이터에서 저장한 파일을 엽니다.

적용기는 인터넷 연결 없이 작동합니다. BPS 적용 도구를 쓰는 경우 같은 ZIP의 .bps 를 선택해도 됩니다. 이전 플레이를 이어가려면 에뮬레이터에서 만든 기존 저장 파일을 복사한 뒤 한글판 ROM과 파일 이름을 맞춥니다. 예를 들어 ROM 이름의 확장자가 .gba 라면 저장 파일에는 에뮬레이터가 쓰는 .sav 확장자를 둡니다.

원본을 선택한 뒤 적용과 저장을 진행하는 오프라인 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1pIbUlidy-j9Qyn5JPqBuhXKPKyEu6YsL=s0)

파일을 골랐는데 적용기가 원본과 일치하지 않는다고 표시하면 파일 확장자와 CRC32를 먼저 확인하십시오. .zip 을 고른 경우에는 그 안에 있는 원본 .gba 를 꺼내 선택합니다. 이미 패치한 파일을 다시 적용기에 넣어도 같은 판본 검사에서 멈춥니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

- 적용 판본 | 북미 초판, ALOE Rev.00

새 게임 시작, 대사 선택지, 소지품과 원정대 창, 필드와 동굴 전환을 mGBA에서 확인했습니다.
