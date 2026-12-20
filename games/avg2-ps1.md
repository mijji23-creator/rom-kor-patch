# PS1 어드밴스드 V.G. 2 (Advanced VG2) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/avg2-ps1-v1.0/AVG2_PS1_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 어드밴스드 V.G. 2 (Advanced VG2) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/ps1-advanced-vg2-korean-patch-v1.html) |
| 실제 파일명 | `AVG2_PS1_KoreanPatch_v1.0.zip` |
| 표시 이름 | `AVG2_PS1_한글패치_v1.0.zip` |
| 파일 크기 | 10.89 MiB (11,422,036 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`8511fb951784e9c61c3243807460114736ea65a50bb9e05742adcea8e2382f7a`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Advanced V.G. 2 (Japan) (Track 1).bin` | 567,688,128 bytes (541.39 MiB) | CRC32 `7AFDC65D` | 패치 대상인 데이터 트랙 |
| `Advanced V.G. 2 (Japan) (Track 2).bin` | 58,668,288 bytes (55.95 MiB) | CRC32 `F9C23D68` | 원본 오디오 트랙 보존. 작업 기록의 MD5 34602d39a3a7e092731a25cf08b0876f와 Redump 계열 메타데이터 일치 |
| `Advanced V.G. 2 (Japan).cue` | 216 bytes (216 B) | MD5 `070dff10ad7e5e1341d457425d048ca6` | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 SLPS-01318, 2트랙 bin/cue

디스크 이미지의 Track 1에 xdelta 패치를 적용하는 방식이고, 디스크 이미지는 들어 있지 않습니다.

## 준비물

- 일본판 어드밴스드 V.G. 2 디스크 이미지 (2트랙 bin/cue)
- Track 1 파일 Advanced V.G. 2 (Japan) (Track 1).bin : 567,688,128바이트, CRC32 7AFDC65D
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: 웹에서 쓰는 Rom Patcher JS, 또는 Delta Patcher·xdelta UI 같은 xdelta 패처

패치 파일에는 게임 데이터가 들어 있지 않습니다. 디스크 이미지는 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 이미지를 올리거나 받는 곳을 안내하지 않습니다.

## PS1 어드밴스드 V.G. 2 한글패치 적용 방법

1. 아래 버튼으로 AVG2_PS1_한글패치_v1.0.zip 을 받아서 압축을 풉니다.
2. 패처에서 원본 Advanced V.G. 2 (Japan) (Track 1).bin 과 AVG2_한글패치_Track1.xdelta 를 고르고 적용합니다. Track 2는 음악 트랙이라 건드리지 않습니다.
3. 만들어진 파일 이름을 Advanced V.G. 2 (Japan) (Track 1) (Ko).bin 으로 바꿉니다. 크기는 571,312,560바이트, CRC32는 2AD0F354 입니다.
4. 압축 파일에 든 Advanced V.G. 2 (Japan) (Ko).cue 를 원본 Track 2 파일과 같은 폴더에 두고, 에뮬레이터에서 이 cue 파일을 엽니다.

Track 1 파일만 바뀌고 크기도 원본보다 조금 커집니다. 한글 글꼴과 다시 그린 그림이 들어가서 그렇습니다. 명령줄을 쓰신다면 xdelta3 -d -s "원본 Track 1.bin" AVG2_한글패치_Track1.xdelta "결과.bin" 으로도 됩니다.

AVG2_한글패치_Track1.xdelta, Advanced V.G. 2 (Japan) (Ko).cue, 읽어주세요.txt, 글꼴 라이선스 3개

- 에뮬레이터 SwanStation(RetroArch)에서 스토리 1장, 대사가 많은 장면 12곳, 챕터 화면 11개, 메뉴와 설정, 일시정지, 연습 모드, 타임 어택 전투, 배경음악을 확인했습니다. 나머지 대사는 한 줄 길이가 대사창을 넘지 않는지 자동으로 검사했습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 xdelta 패치는 Track 1 파일에만 맞습니다. 하나로 합쳐진 bin이나 iso, chd 같은 다른 형식이면 적용되지 않습니다. 2트랙 bin/cue로 된 원본의 Track 1 크기와 CRC32가 위 준비물과 같은지 먼저 봐 주십시오.

배경음악이 안 나올 때 음악은 Track 2에 들어 있습니다. 한글판 cue 파일과 원본 Track 2 파일이 같은 폴더에 있어야 하고, Track 2 파일 이름이 cue 안에 적힌 이름과 같아야 합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
