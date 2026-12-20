# SCD 윙 커맨더 (Wing Commander) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/wingcommander-scd-v1.0/WingCommander_SCD_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SCD 윙 커맨더 (Wing Commander) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/scd-wing-commander-cd.html) |
| 실제 파일명 | `WingCommander_SCD_KoreanPatch_v1.0.zip` |
| 표시 이름 | `WingCommander_SCD_한글패치_v1.0.zip` |
| 파일 크기 | 5.60 MiB (5,873,839 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`e1ccc5d3cd5b7dce6a8580c44f331719f915b7f044fbcd98d3f4e831c885f809`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Wing_Commander_USA.bin` | 404,177,264 bytes (385.45 MiB) | CRC32 `00E9A4A3` | 미국판 단일 BIN |
| `Wing_Commander_USA.cue` | 376 bytes (376 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

세가 CD 미국판의 원본 BIN 파일 하나를 준비합니다. 원본 BIN의 크기는 404,177,264바이트이고 CRC32는 00E9A4A3 입니다. ZIP의 압축을 푼 뒤 한글패치 적용기.html 을 웹 브라우저에서 엽니다. 적용기에는 원본 BIN과 패치 파일을 각각 선택하는 칸이 있습니다. 두 번째 칸에는 같은 ZIP에 있는 .xdelta 파일을 넣습니다. 원본 CUE는 적용기 입력으로 선택할 필요가 없습니다.

- 원본 BIN과 xdelta 파일을 각각 선택합니다.

- 두 파일을 같은 폴더에 저장하고 세가 CD 에뮬레이터에서 새 CUE를 엽니다.

![안내 화면](https://lh3.googleusercontent.com/d/1EaVNO4PEfQmvfeKyvm3782CJrYfA9gJ7)

적용기는 원본 BIN과 패치 파일의 체크섬을 확인하고 작업이 끝난 뒤 결과물의 체크섬도 비교합니다. 원본 판본 오류가 나오면 ZIP 압축을 푼 폴더에서 xdelta 파일을 골랐는지, 처음 넣은 BIN이 위 판본과 맞는지 확인합니다. 여러 트랙으로 나눈 디스크 이미지나 다른 판본은 지원하는 BIN과 바이트 구성이 다릅니다.

BIN만 열 경우 에뮬레이터에 따라 디스크 인식이나 음악 재생이 다를 수 있습니다.

파일을 옮길 때는 두 파일을 함께 옮깁니다.

### 메가드라이브(MD) 새 글

메가드라이브(MD) 글 모아 보기

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

적용을 누른 뒤 BIN 저장과 CUE 저장이 나타날 때까지 기다립니다.

완성된 BIN과 CUE는 한 폴더에 두고 생성된 이름을 그대로 사용합니다. CUE에는 데이터 트랙과 음악 트랙의 위치가 기록되어 있습니다. 출력 BIN은 500MB가 넘으므로 적용할 때 메모리 여유가 있는 데스크톱 브라우저를 사용합니다.
