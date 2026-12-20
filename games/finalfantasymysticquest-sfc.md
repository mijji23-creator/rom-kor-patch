# SFC 파이널 판타지 USA 미스틱 퀘스트 (Final Fantasy USA: Mystic Quest) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/finalfantasymysticquest-sfc-v1.0/FinalFantasyMysticQuest_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 파이널 판타지 USA 미스틱 퀘스트 (Final Fantasy USA: Mystic Quest) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/sfc-usa-final-fantasy-usa-mystic-quest.html) |
| 실제 파일명 | `FinalFantasyMysticQuest_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `FinalFantasyMysticQuest_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 203.09 KiB (207,961 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`56b2163db1f81dc14a769e30be6bbe05b801beed15c5cbfd8cb95903f4e25664`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Final Fantasy USA - Mystic Quest (J).smc` | 524,288 bytes (512.00 KiB) | CRC32 `1DA17F0C` | No-Intro 검색명: Final Fantasy USA - Mystic Quest (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | Final Fantasy USA - Mystic Quest (Japan) · 원본 CRC32 1DA17F0C

## 준비물과 적용 방법

슈퍼패미컴 일본판 롬 파일이 필요합니다. 헤더 없는 512KB 원본의 CRC32는 1DA17F0C 입니다. 앞에 512바이트 헤더가 붙은 파일도 적용기가 알아서 처리합니다.

1. 압축 파일을 풀고 한글패치_적용기.html 을 브라우저로 엽니다.
2. 일본판 롬 파일을 고르고 적용하고 저장 을 누릅니다.
3. Final Fantasy USA - Mystic Quest (K).sfc 가 저장되면 에뮬레이터로 엽니다.

패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1mxLreqqM9ncVxpskwl26iO4D7XAlP06G)

다른 BPS 적용 프로그램을 쓸 때는 헤더 없는 원본에 동봉된 FinalFantasyMysticQuest_JP.bps 를 적용하면 됩니다. 결과 파일의 CRC32는 9CC6E67C 입니다.

북미판이나 다른 판 롬에는 적용되지 않습니다. 적용기에 다른 파일을 고르면 일본판 원본을 고르라는 안내가 나옵니다.

일본판에서 만든 게임 내 저장 파일은 이름 칸에 일본어가 들어 있어서 한글판에서는 이름이 깨져 보입니다.

에뮬레이터 상태 저장도 원본판과 한글판을 섞어 쓰지 않는 편이 좋습니다.

글꼴은 Galmuri11 Condensed와 Galmuri7을 사용했고, 압축 파일에 글꼴 라이선스를 넣었습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

오프닝부터 첫 전투, 메뉴와 저장, 여관, 최종전과 엔딩 스태프롤은 Snes9x로 직접 확인했습니다.
