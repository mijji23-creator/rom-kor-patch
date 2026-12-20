# FC 젠 인터글락틱 닌자 (Zen: Intergalactic Ninja) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/zenintergalacticninja-fc-v1.0/ZenIntergalacticNinja_FC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 젠 인터글락틱 닌자 (Zen: Intergalactic Ninja) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/fc-zen-intergalactic-ninja.html) |
| 실제 파일명 | `ZenIntergalacticNinja_FC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `ZenIntergalacticNinja_FC_한글패치_v1.0.zip` |
| 파일 크기 | 47.49 KiB (48,633 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`93e1bc35210d63a8df8e9202a90028f6de28a090f2832e0c4d7dc067cfd42a1e`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Zen - Intergalactic Ninja (USA).nes` | 262,160 bytes (256.02 KiB) | CRC32 `F2C4836F` | iNES 헤더 16바이트 포함 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 미국판 원본 NES 파일 · CRC32 F2C4836F

원래 영어 글자는 8픽셀이라 한글을 넣을 자리가 모자라서 롬 용량을 늘리고, 장면마다 한글 전용 그래픽을 따로 불러오게 했습니다.

## 준비물과 적용 방법

미국판 Zen - Intergalactic Ninja (USA) 원본 NES 파일과 아래의 한글 패치 ZIP이 필요합니다. 대상 파일은 iNES 헤더를 포함해 262,160바이트이며 CRC32는 F2C4836F 입니다. 원본 파일은 ZIP에 들어 있지 않습니다.

1. 한글 패치 ZIP을 내려받아 압축을 풉니다.
2. 한글패치 적용기.html 을 크롬, 엣지, 파이어폭스 같은 브라우저로 엽니다.
3. 미국판 NES 파일을 고릅니다. NES 파일 하나만 든 ZIP을 그대로 골라도 됩니다.
4. 패치 적용 및 저장 을 누르면 한국어판 NES 파일이 저장됩니다.
5. 저장된 파일을 Mesen 같은 에뮬레이터에서 엽니다.

적용기는 브라우저 안에서만 동작해서 인터넷 연결이 없어도 됩니다. 고른 원본 파일은 바뀌지 않고 새 파일이 따로 만들어집니다. 다른 패치 도구를 쓴다면 ZIP 안의 BPS 파일을 미국판 원본에 적용합니다. Python 3이 있으면 python3 패치하기.py 원본.nes 출력.nes 로도 적용됩니다.

설치 없이 브라우저로 여는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1BQlb7vBdPzGTq_e6gfcifut5o02a5BBW)

한국어판은 롬 용량이 원본의 두 배(512KB)입니다.

같은 매퍼(MMC3)를 그대로 쓰므로 Mesen, FCEUmm 같은 일반 NES 에뮬레이터에서 실행됩니다.

원본 CRC32가 다르다고 나오면 유럽판이거나 이미 패치한 파일일 수 있습니다.

미국판에서 만든 에뮬레이터 순간 저장(세이브 스테이트)은 한국어판과 내부 구조가 달라서 쓸 수 없습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

Mesen과 FCEUmm에서 오프닝부터 각 스테이지, 보너스, 최종 보스, 엔딩과 크레딧까지 확인했습니다.

한글 글꼴은 Galmuri11이며 글꼴 이용 조건은 패치 ZIP에 들어 있습니다.
