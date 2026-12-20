# FC 메탈맥스 (Metal Max) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/metalmax-fc-v1.3/MetalMax_FC_KoreanPatch_v1.3.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 메탈맥스 (Metal Max) 한글패치 |
| 버전 | v1.3 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/fc-v10-metal-max.html) |
| 실제 파일명 | `MetalMax_FC_KoreanPatch_v1.3.zip` |
| 표시 이름 | `MetalMax_FC_한글패치_v1.3.zip` |
| 파일 크기 | 891.35 KiB (912,746 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`24a0d47300db06ce84243589cb19b79a29c2c4e2749ab1430d534c3fdb411ea3`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `mm.nes` | 524,304 bytes (512.02 KiB) | CRC32 `BDBBFD7B` | 작업 원본명. 검색용 판명 Metal Max (Japan). iNES 헤더 16바이트 포함, 헤더 제외 CRC32 9509F703 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 롬 (iNES 헤더 포함 524,304바이트)

롬 파일은 각자 준비하시고, 받으신 BPS·IPS 패치를 적용하시면 됩니다.

그래서 롬을 512KB에서 768KB로 키우고 매퍼를 192번으로 바꿨습니다.

## 준비물

- 일본판 메탈맥스 롬 파일 (iNES 헤더 포함 524,304바이트)
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS
- 매퍼 192를 지원하는 에뮬레이터 (Mesen, RetroArch 등)

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## FC 메탈맥스 한글패치 적용 방법

1. 아래 버튼으로 MetalMax_FC_한글패치_v1.2.zip 을 받아서 압축을 풉니다.
2. 롬의 CRC32를 확인합니다. 같은 롬인데 헤더 한 바이트만 다른 덤프가 두 가지 있습니다. BDBBFD7B 이면 MetalMax_FC_한글.bps , 334F45BB 이면 MetalMax_FC_한글_NoIntro.bps 를 쓰시면 됩니다.
3. Flips나 Rom Patcher JS로 원본 롬에 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다. 구형 패처용 IPS 파일도 들어 있습니다.
4. 다 된 롬은 크기가 786,448바이트로 늘어나고 CRC32는 A9AACFB8 입니다. 새로 시작해서 이름을 정한 뒤 첫 대사가 한글로 나오면 된 겁니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 MetalMax.nes 옆에 MetalMax.bps 를 두는 식입니다.

MetalMax_FC_한글.bps / .ips, MetalMax_FC_한글_NoIntro.bps / .ips, 읽어주세요.txt, Galmuri-LICENSE.txt

- 제보해 주신 오류(인트로 첫 글자 빠짐, 자판기 화면 깨짐, 자판기를 쓴 뒤 대화창 깨짐)와 검수 중 찾은 장비 화면 글자 깨짐, 전투 메시지 겹침을 고쳤습니다. 예전에 받으신 분은 새로 받아 원본 롬에 다시 적용해 주십시오.

- 일본판에서 만든 세이브 파일은 이름 글자 체계가 달라서 이름이 이상하게 보일 수 있습니다. 새로 시작하시는 것을 권합니다.

- 매퍼 192를 지원하지 않는 에뮬레이터에서는 화면이 깨지거나 켜지지 않습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 이 패치는 iNES 헤더가 붙은 524,304바이트 롬에 맞춰 만들었습니다. 헤더를 뗀 524,288바이트 롬이라면 헤더를 붙인 다음 적용해 주십시오. 헤더를 뺀 내용의 CRC32는 9509F703 입니다. 헤더 6번째 바이트가 43인지 42인지에 따라 맞는 패치 파일이 다릅니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
