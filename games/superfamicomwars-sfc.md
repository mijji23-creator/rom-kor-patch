# SFC 슈퍼 패미컴 워즈 (Super Famicom Wars) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/superfamicomwars-sfc-v1.0/SuperFamicomWars_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 슈퍼 패미컴 워즈 (Super Famicom Wars) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-super-famicom-wars.html) |
| 실제 파일명 | `SuperFamicomWars_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `SuperFamicomWars_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 383.19 KiB (392,389 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`d643c01bd8dacfea902d71bdeb9f748536c3aadc3dabfa56bc11ae34ca23b3cd`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Super Famicom Wars (Japan) (NP).sfc` | 2,097,152 bytes (2.00 MiB) | CRC32 `D6EACBEA` | 실제 작업 파일명: sfw.sfc. 작업 파일명. Nintendo Power 판본. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Super Famicom Wars (Japan), 2MB 롬 (헤더 있는 롬용 패치도 들어 있음)

배포 파일은 BPS·IPS 패치뿐이라 원본 롬이 필요합니다.

## 준비물

- 일본판 슈퍼 패미컴 워즈 롬 파일 (헤더 없는 2MB, CRC32 D6EACBEA )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 슈퍼 패미컴 워즈 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기를 먼저 봅니다. 2,097,152바이트면 헤더 없는 롬이고, 2,097,664바이트(.smc 파일에 많음)면 앞에 512바이트 헤더가 붙은 롬입니다.
3. 헤더 없는 롬은 SuperFamicomWars_한글.bps , 헤더 있는 롬은 SuperFamicomWars_한글_헤더있는롬용.ips 를 Flips나 Rom Patcher JS로 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다.
4. 한글 글자와 그림을 넣느라 롬이 4MB로 늘어납니다. 다 된 롬(헤더 없는 쪽)의 CRC32는 DF077E76 입니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 SuperFamicomWars.sfc 옆에 SuperFamicomWars.bps 를 두는 식입니다.

SuperFamicomWars_한글.bps, SuperFamicomWars_한글.ips, SuperFamicomWars_한글_헤더있는롬용.ips, 읽어주세요.txt, 글꼴 라이선스

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 헤더 없는 롬에만 맞습니다. 롬 크기가 2,097,664바이트라면 헤더 있는 롬용 IPS를 쓰시거나, 헤더를 떼고 2,097,152바이트로 만든 다음 BPS를 적용해 주십시오.

화면이 하얗거나 멈출 때 롬이 4MB로 늘어나므로 4MB 롬을 읽을 수 있는 에뮬레이터를 쓰셔야 합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
