# FC 헤라클레스의 영광 2 ~타이탄의 멸망~ (Heracles no Eikou II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/heracles2-fc-v1.1/Heracles2_FC_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 헤라클레스의 영광 2 ~타이탄의 멸망~ (Heracles no Eikou II) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/fc-2-v10.html) |
| 실제 파일명 | `Heracles2_FC_KoreanPatch_v1.1.zip` |
| 표시 이름 | `Heracles2_FC_한글패치_v1.1.zip` |
| 파일 크기 | 110.53 KiB (113,181 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`df15e41e9fb7ab9e889f1807d2756b2367592b28311dcaf7097d1203128a76fb`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `h2.nes` | 262,160 bytes (256.02 KiB) | CRC32 `DFD9A811` | 작업 원본명. 검색용 판명 Heracles no Eikou II - Titan no Metsubou (Japan). iNES 헤더 16바이트 포함, 헤더 제외 CRC32 BA766EC6 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 롬 (iNES 헤더 포함 262,160바이트)

배포하는 것은 BPS·IPS 패치이고 원본 롬은 따로 있어야 합니다.

2026년 11월 6일 오류 수정 시작 마을에서 여성 NPC의 이름을 입력하고 대화를 마친 뒤 배경이 깨지거나 주인공의 이동이 틀어지는 문제를 수정했습니다. 같은 한글 출력 코드를 사용하는 다른 대사와 메뉴에도 좌표 보존 수정을 적용했습니다. Mesen 2.2.1에서 해당 이벤트와 이후 다리 통과를 확인했습니다. 원본 일본판 롬에 새 패치를 적용해 주세요. 구버전 한글 롬에 덧씌우지 마십시오. 이전 버전의 세이브스테이트에는 손상된 좌표가 남을 수 있습니다. 에뮬레이터를 리셋한 다음 오류가 발생하기 전의 게임 내 저장을 불러오거나 새 게임으로 시작해 주세요. 오류 발생 후 저장한 데이터는 패치만으로 복구되지 않습니다.

## 준비물

- 일본판 헤라클레스의 영광 II 타이탄의 멸망 롬 파일 (iNES 헤더 포함 262,160바이트, CRC32 DFD9A811 )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## FC 헤라클레스의 영광 2 한글패치 적용 방법

1. 아래 버튼으로 Heracles2_FC_한글패치_v1.1.zip 을 받아서 압축을 풉니다.
2. Heracles2_FC_한글.bps 를 Flips나 Rom Patcher JS로 원본 롬에 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다. 구형 패처를 쓰신다면 같은 내용의 IPS 파일도 들어 있습니다.
3. 다 된 롬은 크기가 524,304바이트로 늘어나고 CRC32는 84556897 입니다. 에뮬레이터로 열어 새로 시작했을 때 오프닝 글이 한글로 나오면 된 겁니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 Heracles2.nes 옆에 Heracles2.bps 를 두는 식입니다.

Heracles2_FC_한글.bps, Heracles2_FC_한글.ips, 읽어주세요.txt, Galmuri-LICENSE.txt

- 일본판에서 만든 세이브 파일은 이름 글자 체계가 달라서 이름이 이상하게 보일 수 있습니다. 새로 시작하시는 것을 권합니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 이 패치는 iNES 헤더가 붙은 262,160바이트 롬에 맞춰 만들었습니다. 헤더를 뗀 262,144바이트 롬이라면 헤더를 붙인 다음 적용해 주십시오. 헤더를 뺀 내용의 CRC32는 BA766EC6 입니다.

실기나 플래시카트에서 쓸 때 한글 글꼴과 대사를 넣느라 롬이 256KB에서 512KB로 커졌습니다. 매퍼는 원판과 같은 MMC1(매퍼 1)이고, 512KB 구성(SUROM)이라 드래곤 퀘스트 4와 같은 방식입니다. 에뮬레이터 Mesen2와 RetroArch(FCEUmm 코어)에서 돌려 봤고, 실기는 확인하지 못했습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
