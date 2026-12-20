# NDS 메탈 사가 ~강철의 계절~ (Metal Saga) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/metalsagasteelseason-nds-v1.0/MetalSagaSteelSeason_NDS_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | NDS 메탈 사가 ~강철의 계절~ (Metal Saga) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/nds-metal-saga-korean-patch-season-of.html) |
| 실제 파일명 | `MetalSagaSteelSeason_NDS_KoreanPatch_v1.0.zip` |
| 표시 이름 | `MetalSagaSteelSeason_NDS_한글패치_v1.0.zip` |
| 파일 크기 | 360.60 KiB (369,252 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`b0f27c4e514d2ae4774a70526201c718fe0323292817e448d6c1f5e7633d1254`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Metal Saga - Hagane no Kisetsu (Japan).nds` | 67,108,864 bytes (64.00 MiB) | CRC32 `09D9E5F1` | 실제 작업 파일명 metalsaga.nds, 검색용 No-Intro 판명과 CRC32 일치 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 롬 (게임 코드 AMSJ)

패치는 xdelta 형식이고 롬은 포함되어 있지 않습니다.

- 메뉴, 능력치·장비 화면, 아이템과 특기 설명, 상점·여관·세이브 화면

## 준비물

- 일본판 메탈 사가 ~강철의 계절~ 롬 파일 (.nds)
- 롬 크기 67,108,864바이트 (64MB), CRC32 09D9E5F1
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: 웹에서 쓰는 Rom Patcher JS, 또는 Delta Patcher·xdelta UI 같은 xdelta 패처

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬 파일은 직접 가지고 계신 카트리지에서 뽑은 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## NDS 메탈사가 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 패처에서 원본 롬과 압축 파일 안의 .xdelta 파일을 고르고 적용합니다.
3. 만들어진 롬을 에뮬레이터(melonDS, DeSmuME 등)에서 실행합니다. 크기는 원본과 같은 64MB입니다.

명령줄을 쓰신다면 xdelta3 -d -s 원본.nds 패치파일.xdelta "Metal Saga (Ko).nds" 로도 됩니다. 결과 롬의 CRC32는 압축 파일 안의 읽어주세요.txt에 적어 두었습니다.

xdelta 패치 파일, 읽어주세요.txt, 글꼴 라이선스

![안내 화면](https://lh3.googleusercontent.com/d/1P-fTtd1SI7RWw7CZsfdeuqJ_1-Yv7cmW)

파일 선택 화면과 세이브 화면도 한글로 나옵니다.

- 에뮬레이터 melonDS에서 오프닝, 집과 농장 이벤트, 메뉴 전체, 세이브 화면, 전투(공격·도구·도주·승리)를 확인했습니다. 나머지 대사는 한 줄 길이와 제어 코드를 자동으로 검사했습니다.

- 원작 자체가 터치펜 전용이라 버튼으로는 조작할 수 없습니다. 에뮬레이터에서는 마우스로 아래 화면을 누르시면 됩니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 이 패치는 일본판 롬에만 맞습니다. 롬 크기가 64MB이고 CRC32가 위 준비물과 같은지 먼저 봐 주십시오. 크기를 줄인(트림한) 롬이면 적용되지 않습니다.

글자가 깨져 보일 때 패치하지 않은 롬의 세이브 상태(스테이트)를 불러오면 한글이 깨질 수 있습니다. 세이브 파일(.sav)은 그대로 써도 되지만, 스테이트 저장은 한글 롬에서 새로 만들어 주십시오.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
