# SFC 게임의 달인 (Game no Tatsujin) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/gamenotatsujin-sfc-v1.0/GameNoTatsujin_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 게임의 달인 (Game no Tatsujin) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/sfc-game-no-tatsujin.html) |
| 실제 파일명 | `GameNoTatsujin_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `GameNoTatsujin_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 167.74 KiB (171,761 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`9e4f77f20f8c235815e678999c45481a19f27293455bcbe226098e3d2a1e6f5f`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Game no Tatsujin (J).smc` | 2,097,152 bytes (2.00 MiB) | CRC32 `A3203356` | No-Intro 검색명: Game no Tatsujin (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 준비물과 적용 방법

사용할 원본은 슈퍼패미컴용 Game no Tatsujin 일본 초판입니다. 헤더 없는 원본은 2,097,152바이트이며 CRC32는 A3203356 입니다. 압축 파일에는 오프라인 한글패치 적용기, BPS 패치, 읽어주세요 파일이 들어 있습니다.

1. 받은 ZIP 파일의 압축을 풉니다.
2. 한글패치 적용기.html 을 브라우저에서 엽니다.
3. 일본판 원본 파일 에서 가지고 있는 SFC 또는 SMC 파일을 선택합니다.
4. 패치 적용 및 저장 을 눌러 새 파일을 저장합니다.
5. 에뮬레이터에서 생성된 Game no Tatsujin (K).sfc 를 실행합니다.

오프라인 한글패치 적용기 화면

![안내 화면](https://lh3.googleusercontent.com/d/1IgTq7uF1YTUNk7zR4xBl-eYljO50Cf8w)

적용기는 원본 파일과 결과 파일을 각각 검사합니다.

같은 파일로 다시 적용해도 저장할 결과는 같습니다.

BPS 적용기를 따로 쓰는 경우에는 같은 일본 초판 원본과 ZIP 안의 Game no Tatsujin (K).bps 를 선택하면 됩니다.

에뮬레이터 상태 저장을 쓸 때에는 한글판을 연 상태에서 새 슬롯에 저장하면, 이후 같은 파일을 열었을 때 당시 화면부터 계속할 수 있습니다.

## 문제 해결

적용기에 지원하는 일본판 원본을 확인하라는 문구가 나오면 파일명보다 크기와 CRC32를 먼저 확인하십시오. 적용이 끝났는데 타이틀 글자가 일본어로 나온다면, 에뮬레이터가 열고 있는 파일명이 Game no Tatsujin (K).sfc 인지 확인하십시오. 같은 문제가 반복되면 종목과 모드, 화면에 나온 문구, 직전 입력을 함께 기록하면 해당 지점을 다시 재현하기 쉽습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

패치를 적용하기 전 원본은 이후에도 다시 쓸 수 있도록 별도 위치에 보관하십시오.
