# SFC 마신전생 (Majin Tensei) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/majintensei-sfc-final/MajinTensei_SFC_KoreanPatch_Final.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 마신전생 (Majin Tensei) 한글패치 |
| 버전 | Final |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-majin-tensei.html) |
| 실제 파일명 | `MajinTensei_SFC_KoreanPatch_Final.zip` |
| 표시 이름 | `MajinTensei_SFC_한글패치_Final.zip` |
| 파일 크기 | 570.78 KiB (584,483 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`2036166b2076f5f6dfd7528a7dd6fdc216066bc8ae27be12f02288c6a19cbd57`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Majin Tensei (Japan) (Rev 2).sfc` | 1,572,864 bytes (1.50 MiB) | CRC32 `5415B5E9` | 실제 작업 파일명: mt1.sfc. 작업 파일명. 최초 마신전생1(J).smc. Rev 2. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Majin Tensei (Japan) (Rev 2) 1.2판, 1.5MB 롬 (헤더 있는 롬용 패치도 들어 있음)

롬은 들어 있지 않고 BPS·IPS 패치 파일만 있습니다.

## 준비물

- 일본판 마신전생 Rev 2(1.2판) 롬 파일 (헤더 없는 1.5MB, CRC32 5415B5E9 ). 버전 표시가 없는 초판 롬에는 패치가 맞지 않습니다
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 마신전생 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기를 먼저 봅니다. 1,572,864바이트면 헤더 없는 롬이고, 1,573,376바이트(.smc 파일에 많음)면 앞에 512바이트 헤더가 붙은 롬입니다.
3. 헤더 없는 롬은 MajinTensei_한글.bps , 헤더 있는 롬은 MajinTensei_한글_헤더있는롬용.ips 를 Flips나 Rom Patcher JS로 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다.
4. 한글 글꼴과 문장을 넣느라 롬이 2MB로 늘어납니다. 다 된 롬(헤더 없는 쪽)의 CRC32는 6EC155FA 입니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 MajinTensei.sfc 옆에 MajinTensei.bps 를 두는 식입니다.

MajinTensei_한글.bps, MajinTensei_한글.ips, MajinTensei_한글_헤더있는롬용.ips, 읽어주세요.txt, 글꼴 라이선스

Mesen2와 RetroArch(snes9x) 두 에뮬레이터에서 돌려 봤고, 실기와 플래시카트는 확인하지 못했습니다.

일본판 세이브 파일은 그대로 이어서 쓸 수 있습니다.

한글 처리에 쓰는 작업 공간과 저장 예비본 때문에 세이브 파일 크기가 8KB에서 64KB로 늘어나는데, 게임 기록은 그대로 남습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 헤더 없는 롬에만 맞습니다. 롬 크기가 1,573,376바이트라면 헤더 있는 롬용 IPS를 쓰시거나, 헤더를 떼고 1,572,864바이트로 만든 다음 BPS를 적용해 주십시오.

화면이 하얗거나 멈출 때 롬이 2MB로 늘어나므로 2MB 롬을 읽을 수 있는 에뮬레이터를 쓰셔야 합니다. 요즘 쓰는 에뮬레이터는 대부분 문제없습니다.

## 수정 내역

2026-12-27 · Final · LIGHT 엔딩 마지막의 프로그램 삭제 화면에서 한글이 깨지던 문제를 고쳤습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
