# SFC 두근두근 메모리얼 전설의 나무 아래서 (Tokimeki Memorial) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/tokimekimemorial-sfc-v1.01/TokimekiMemorial_SFC_KoreanPatch_v1.01.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 두근두근 메모리얼 전설의 나무 아래서 (Tokimeki Memorial) 한글패치 |
| 버전 | v1.01 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-v10-tokimeki-memorial.html) |
| 실제 파일명 | `TokimekiMemorial_SFC_KoreanPatch_v1.01.zip` |
| 표시 이름 | `TokimekiMemorial_SFC_한글패치_v1.01.zip` |
| 파일 크기 | 1.04 MiB (1,093,389 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`c02035c4815677d430455caf475a31cd32b6b6421abf5dd148fd530a4312625d`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Tokimeki Memorial - Densetsu no Ki no Shita de (Japan) (Rev 1).sfc` | 4,194,304 bytes (4.00 MiB) | CRC32 `AE9F3602` | Rev 1. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 4MB 롬 (헤더 있는 롬용 패치도 들어 있음)

일본판 롬에 BPS·IPS 패치를 적용해 쓰시면 됩니다.

- 메뉴, 능력치·명령 창, 수첩(프로필·전화번호부), 클럽 목록, 시험 결과, 설정 화면, 앨범(세이브)

## 준비물

- 일본판 두근두근 메모리얼 ~전설의 나무 아래서~ Rev 1 롬 파일 (헤더 없는 4MB, CRC32 AE9F3602 , No-Intro 이름 "Tokimeki Memorial - Densetsu no Ki no Shita de (Japan) (Rev 1)")
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 두근두근 메모리얼 한글패치 적용 방법

1. 롬은 Rev 1판(CRC32 AE9F3602 )을 준비합니다. 처음 판(CRC32 6A3CCEB1 )에는 맞지 않습니다.
2. 아래 버튼으로 zip 파일을 받아서 압축을 풉니다.
3. 롬 크기를 먼저 봅니다. 4,194,304바이트면 헤더 없는 롬이고, 4,194,816바이트(.smc 파일에 많음)면 앞에 512바이트 헤더가 붙은 롬입니다.
4. 헤더 없는 롬은 TokimekiMemorial_한글_Rev1.bps , 헤더 있는 롬은 TokimekiMemorial_한글_Rev1_헤더있는롬용.ips 를 Flips나 Rom Patcher JS로 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다.
5. 다 된 롬(헤더 없는 쪽)은 크기가 원본과 같은 4,194,304바이트이고 CRC32는 6894B245 입니다. 에뮬레이터로 열어 타이틀 메뉴가 "게임 시작"으로 나오면 된 겁니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 Tokimemo.sfc 옆에 Tokimemo.bps 를 두는 식입니다.

TokimekiMemorial_한글_Rev1.bps, TokimekiMemorial_한글_Rev1.ips, TokimekiMemorial_한글_Rev1_헤더있는롬용.ips, 읽어주세요.txt, Galmuri-LICENSE.txt, neodgm-LICENSE.txt

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 헤더 없는 롬에만 맞습니다. 롬 크기가 4,194,816바이트라면 헤더 있는 롬용 IPS를 쓰시거나, 헤더를 떼고 4,194,304바이트로 만든 다음 BPS를 적용해 주십시오.

일본판 세이브를 이어서 하고 싶을 때 이름이 일본어로 저장돼 있어서 이름 칸이 깨져 보일 수 있습니다. 처음부터 새로 시작하시는 걸 권합니다.

실기나 플래시카트에서 쓸 때 롬 크기는 원본과 같은 4MB입니다. 에뮬레이터 Mesen2에서 돌려 봤고, 실기는 확인하지 못했습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
