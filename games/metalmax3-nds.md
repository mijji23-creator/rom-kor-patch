# NDS 메탈맥스3 (Metal Max 3) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/metalmax3-nds-v1.0/MetalMax3_NDS_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | NDS 메탈맥스3 (Metal Max 3) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/nds-3-metal-max-3-ds.html) |
| 실제 파일명 | `MetalMax3_NDS_KoreanPatch_v1.0.zip` |
| 표시 이름 | `MetalMax3_NDS_한글패치_v1.0.zip` |
| 파일 크기 | 3.43 MiB (3,594,707 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`fc1b4f609d0bbfbf1112bcfdefcc76c3633fb939d1f5d1784f18ff6f89c24d88`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Metal Max 3 (Japan).nds` | 67,108,864 bytes (64.00 MiB) | CRC32 `03440034` | 실제 작업 파일명 mm3.nds, 검색용 No-Intro 판명과 CRC32 일치 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 롬 (게임 코드 BM9J)

xdelta 패치 파일만 있으니 원본 롬은 직접 준비하셔야 합니다.

## 준비물

- 일본판 메탈맥스3 롬 파일 (.nds), 크기 67,108,864바이트 (64MB)
- 정상 롬: CRC32 03440034
- 헤더 일부가 다른 [b] 롬: CRC32 0FC508B3
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: 웹에서 쓰는 Rom Patcher JS, 또는 Delta Patcher·xdelta UI 같은 xdelta 패처

인터넷에 도는 롬 중에는 "[b]"가 붙은 파일이 있는데, 헤더 몇 바이트만 다르고 게임 내용은 같습니다. 그래서 패치 파일을 두 개 넣었습니다. 가지고 계신 롬의 CRC32를 보고 맞는 쪽을 쓰시면 되고, 어느 쪽으로 만들어도 결과 롬은 똑같습니다. 패치 파일에는 게임 데이터가 들어 있지 않으니 롬은 직접 가지고 계신 카트리지에서 뽑은 것을 쓰셔야 합니다.

## NDS 메탈맥스3 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 정상 롬이면 _정상롬.xdelta , [b] 롬이면 _b롬.xdelta 를 고릅니다.
3. 패처에서 원본 롬과 고른 xdelta 파일을 넣고 적용합니다.
4. 만들어진 롬을 에뮬레이터(melonDS, DeSmuME 등)에서 실행합니다. 크기는 원본과 같은 64MB입니다.

명령줄을 쓰신다면 xdelta3 -d -s 원본.nds 패치파일.xdelta "Metal Max 3 (Ko).nds" 로도 됩니다. 결과 롬의 CRC32는 압축 파일 안의 읽어주세요.txt에 적어 두었습니다.

xdelta 패치 파일 2개, 읽어주세요.txt, 글꼴 라이선스

- 에뮬레이터 melonDS에서 오프닝, 연구실, 트레이더 캠프 이벤트, 메뉴와 장비 화면, 전투(공격·도주·승리·레벨업), 와라 마을(상점·술집·도장 가게·현상수배)을 확인했습니다. DeSmuME에서는 부팅과 이름 입력, 오프닝까지 봤습니다. 나머지 대사는 한 줄 길이와 제어 코드를 자동으로 검사했습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 롬 크기가 64MB이고 CRC32가 위 준비물의 두 값 중 하나와 같은지 먼저 봐 주십시오. 정상 롬에 [b]용 패치를 넣거나 그 반대로 하면 적용되지 않습니다. 크기를 줄인(트림한) 롬도 안 됩니다.

글자가 깨져 보일 때 패치하지 않은 롬에서 만든 스테이트 저장을 불러오면 화면이 깨지거나 멈출 수 있습니다. 세이브 파일(.sav)은 그대로 써도 되지만, 스테이트 저장은 한글 롬에서 새로 만들어 주십시오.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
