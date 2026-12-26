# SFC 마신전생2 ~스파이럴 네메시스~ (Majin Tensei II Spiral Nemesis) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/majintensei2-sfc-v1.3/MajinTensei2_SFC_KoreanPatch_v1.3.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 마신전생2 ~스파이럴 네메시스~ (Majin Tensei II Spiral Nemesis) 한글패치 |
| 버전 | v1.3 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-2-ii-majin-tensei-ii-spiral-nemesis.html) |
| 실제 파일명 | `MajinTensei2_SFC_KoreanPatch_v1.3.zip` |
| 표시 이름 | `MajinTensei2_SFC_한글패치_v1.3.zip` |
| 파일 크기 | 644.92 KiB (660,394 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`38945ac83da87067dd865219909b2ef7af2852271317b4d990384bd250c12ac0`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Majin Tensei II - Spiral Nemesis (Japan).sfc` | 3,145,728 bytes (3.00 MiB) | CRC32 `31B2B1B4` | 실제 작업 파일명: mt2_31b2b1b4.sfc. 작업 파일명. 동봉 전용 BPS. |
| `mt2.sfc` | 3,145,728 bytes (3.00 MiB) | CRC32 `E0976A14` | 작업 파일명. 별도 지원 덤프(일반 BPS). 원본 마신전생2(J).smc는 헤더 포함 3,146,240바이트. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Majin Tensei II - Spiral Nemesis (Japan), 3MB 롬 (헤더 있는 롬용 패치도 들어 있음)

갖고 계신 원본 롬에 BPS·IPS 패치를 덮어 쓰시면 됩니다.

## 준비물

- 일본판 마신전생2 스파이럴 네메시스 롬 파일 (헤더 없는 3MB, CRC32 E0976A14 또는 31B2B1B4 )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 마신전생2 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기를 먼저 봅니다. 3,145,728바이트면 헤더 없는 롬이고, 3,146,240바이트(.smc 파일에 많음)면 앞에 512바이트 헤더가 붙은 롬입니다.
3. 헤더 없는 롬은 MajinTensei2_한글.bps (CRC32 31B2B1B4 롬은 MajinTensei2_한글_31B2B1B4롬용.bps ), 헤더 있는 롬은 MajinTensei2_한글_헤더있는롬용.ips 를 Flips나 Rom Patcher JS로 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다.
4. 한글 글꼴과 문장을 넣느라 롬이 4MB로 늘어납니다. 다 된 롬(헤더 없는 쪽)의 CRC32는 11D9CD6B 입니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 MajinTensei2.sfc 옆에 MajinTensei2.bps 를 두는 식입니다.

MajinTensei2_한글.bps, MajinTensei2_한글_31B2B1B4롬용.bps, MajinTensei2_한글.ips, MajinTensei2_한글_헤더있는롬용.ips, 읽어주세요.txt, 글꼴 라이선스

일본판 세이브를 그대로 쓰면 이름이 깨져 보이니 새로 시작하시는 것을 권합니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 헤더 없는 롬에만 맞습니다. 롬 크기가 3,146,240바이트라면 헤더 있는 롬용 IPS를 쓰시거나, 헤더를 떼고 3,145,728바이트로 만든 다음 BPS를 적용해 주십시오.

화면이 하얗거나 멈출 때 롬이 4MB로 늘어나므로 4MB 롬을 읽을 수 있는 에뮬레이터를 쓰셔야 합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.

## 수정 내역

2026-12-26 · v1.3 · REMIX STATION에서 합체할 두 번째 악마를 고르면 게임이 멈추던 문제를 고쳤습니다.
2026-12-26 · v1.3 · REMIX STATION 악마 목록의 종족과 이름이 깨지고 결과 이름이 나오지 않던 문제를 고쳤습니다.
2026-12-26 · v1.3 · 상태창의 작은 글자가 빈칸으로 나오던 문제와 기본 이름 표시를 고쳤습니다.
2026-12-26 · v1.3 · 사탄이 나오는 맵 도입부의 번역되지 않은 대사를 고쳤습니다.
2026-12-26 · v1.3 · 전투 비교 창의 무기 이름 겹침과 공격 횟수 표시를 고쳤습니다.
2026-12-26 · v1.3 · 동료 합류 문구의 조사 위치를 고치고, 대사와 아이템 번역을 다듬고 이름을 통일했습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
