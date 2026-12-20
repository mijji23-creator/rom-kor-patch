# FC 헤라클레스의 영광 ~투인마경전~ (Heracles no Eikou) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/heracles-fc-v1.0/Heracles_FC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 헤라클레스의 영광 ~투인마경전~ (Heracles no Eikou) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/v10-fc.html) |
| 실제 파일명 | `Heracles_FC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `Heracles_FC_한글패치_v1.0.zip` |
| 파일 크기 | 58.98 KiB (60,397 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`9321e10c64016e08fd2b16ef2319783bbe5f1d1e4ea87130345bf7f8208f1069`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `h1.nes` | 131,088 bytes (128.02 KiB) | CRC32 `825F8089` | 작업 원본명. 검색용 판명 Heracles no Eikou - Toujin Makyou Den (Japan). iNES 헤더 16바이트 포함, 헤더 제외 CRC32 B15653BD |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 롬 (iNES 헤더 포함 131,088바이트)

원본 롬에 씌우는 BPS·IPS 패치 형태입니다.

## 준비물

- 일본판 헤라클레스의 영광 투인마경전 롬 파일 (iNES 헤더 포함 131,088바이트, CRC32 825F8089 )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## FC 헤라클레스의 영광 한글패치 적용 방법

1. 아래 버튼으로 Heracles_FC_한글패치_v1.0.zip 을 받아서 압축을 풉니다.
2. Heracles_FC_한글.bps 를 Flips나 Rom Patcher JS로 원본 롬에 적용합니다. BPS는 원본 롬이 맞는지 먼저 검사해 줍니다. 구형 패처를 쓰신다면 같은 내용의 IPS 파일도 들어 있습니다.
3. 다 된 롬은 크기가 262,160바이트로 늘어나고 CRC32는 BD279328 입니다. 에뮬레이터로 열어 새로 시작했을 때 마을 대사가 한글로 나오면 된 겁니다.

롬을 직접 고치기 싫으면 RetroArch처럼 자동 패치를 지원하는 에뮬레이터를 쓰셔도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. 예를 들어 Heracles.nes 옆에 Heracles.bps 를 두는 식입니다.

Heracles_FC_한글.bps, Heracles_FC_한글.ips, 읽어주세요.txt, Galmuri-LICENSE.txt

## 패치가 안 될 때

원본이 다르다고 나올 때 이 패치는 iNES 헤더가 붙은 131,088바이트 롬에 맞춰 만들었습니다. 헤더를 뗀 131,072바이트 롬이라면 헤더를 붙인 다음 적용해 주십시오. 헤더를 뺀 내용의 CRC32는 B15653BD 입니다.

패스워드가 안 먹을 때 패스워드는 원판과 똑같이 만들어지므로 한글판에서 받은 패스워드를 일본판에, 일본판 패스워드를 한글판에 넣어도 됩니다. 글자판에서 탁점(゛)이 붙은 글자를 잘 구분해서 넣어 주십시오.

실기나 플래시카트에서 쓸 때 한글 글꼴과 대사를 넣느라 롬이 128KB에서 256KB로 커졌습니다. 매퍼는 원판과 같은 UNROM(매퍼 2)입니다. 에뮬레이터 Mesen2와 RetroArch(FCEUmm 코어)에서 돌려 봤고, 실기는 확인하지 못했습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
