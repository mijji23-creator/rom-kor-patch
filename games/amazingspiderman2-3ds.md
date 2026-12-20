# 3DS 어메이징 스파이더맨 2 (The Amazing Spider-Man 2) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/amazingspiderman2-3ds-v1.1/AmazingSpiderMan2_3DS_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | 3DS 어메이징 스파이더맨 2 (The Amazing Spider-Man 2) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/3ds-2-amazing-spider-man-2-3ds.html) |
| 실제 파일명 | `AmazingSpiderMan2_3DS_KoreanPatch_v1.1.zip` |
| 표시 이름 | `AmazingSpiderMan2_3DS_한글패치_v1.1.zip` |
| 파일 크기 | 41.10 MiB (43,100,617 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`d521273c408efe8177e8eec2abeed301d695643ec284cc07fc9060366a350416`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Amazing Spider-Man 2 The (USA).cia` | 877,831,168 bytes (837.17 MiB) | CRC32 `8CCCC410` | 북미판 CTR-P-AXYE, Title ID 00040000000F4800, TMD 버전 0. LayeredFS 적용 가능 |
| `main.cxi` | 877,715,456 bytes (837.05 MiB) | CRC32 `E9B8F071` | 위 CIA에서 복호화한 본편, 방법 2 기준 원본 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 북미판 CTR-P-AXYE / 00040000000F4800

영상과 음성은 원본을 사용합니다.

## 준비물과 패치 방법

북미판 게임과 3DS 에뮬레이터 또는 게임 패치 기능을 켤 수 있는 3DS가 필요합니다. 패치 방법은 두 가지입니다. 원본 파일의 종류와 상관없이 쓸 수 있는 LayeredFS 방식 을 먼저 권장합니다. 번역된 글꼴과 타이틀은 패치 파일에 들어 있어 별도로 설치할 글꼴이 없습니다.

### 방법 1. LayeredFS 폴더 넣기 (권장)

게임 파일을 직접 고치지 않습니다. 바뀐 데이터만 따로 읽게 하는 방식이라 CIA, 3DS, CXI 형식이나 복호화 도구가 달라도 북미판이면 그대로 적용됩니다. ZIP의 방법1_LayeredFS 폴더 안에 Title ID 이름의 00040000000F4800 폴더가 들어 있습니다.

1. Azahar 등 Citra 계열 에뮬레이터에서는 게임 목록의 게임을 오른쪽 클릭해 Open Mods Location (모드 위치 열기)을 누릅니다.
2. 열린 00040000000F4800 폴더 안에 ZIP의 00040000000F4800 폴더 안에 있는 code.bin 과 romfs 폴더를 그대로 복사합니다.
3. 게임을 평소처럼 실행합니다. 타이틀 아래 화면에 한글 로고와 START 안내가 나오면 적용된 것입니다.

Luma3DS의 게임 패치 기능을 쓰는 3DS에서는 00040000000F4800 폴더를 SD 카드의 luma/titles 폴더에 넣습니다. 자세한 위치는 ZIP의 읽어주세요에 적었습니다. 한글패치를 끄고 싶으면 복사한 폴더를 지우면 됩니다.

### 방법 2. 본편 CXI 파일 패치

한글이 들어간 CXI 파일을 따로 만들어 두고 싶을 때 사용합니다. 기준 파일과 1바이트라도 다르면 적용되지 않으므로 원본이 다르다는 메시지가 나오면 방법 1을 사용합니다.

1. ZIP의 방법2_CXI패치 폴더에서 한글패치 적용기.html 을 PC의 Chrome 또는 Edge로 엽니다.
2. 원본 파일 선택 을 눌러 복호화한 북미판 본편 CXI 또는 NCCH를 고릅니다.
3. 한글패치 적용 을 누르고 결과를 저장할 새 파일 이름을 선택합니다.
4. 적용기가 결과 확인을 마치면 에뮬레이터에서 저장한 CXI를 엽니다.

적용기는 선택한 파일을 PC의 브라우저 안에서 읽으며 인터넷에 연결하지 않아도 동작합니다. 별도의 차분 적용 도구를 쓸 때는 읽어주세요에 적힌 SHA-256의 본편 CXI와 동봉한 xdelta 파일을 사용합니다.

오프라인 한글패치 적용기 화면

![안내 화면](https://lh3.googleusercontent.com/d/1hURHYk1pB5v0Q8JVcS18WS4l9PDRLQDt=s0)

방법 2의 적용기는 북미판 본편 파일의 데이터를 확인한 뒤 동작합니다.

이미 다른 패치를 적용한 파일이라면 손대지 않은 원본으로 다시 적용하고 새 이름으로 저장합니다.

## 문제 해결

적용기에서 원본이 다르다고 나옵니다. 3DS 게임은 같은 북미판이라도 CIA·3DS 형식과 복호화 도구에 따라 파일 내용이 조금씩 달라집니다. 이때는 원본 파일과 상관없이 적용되는 방법 1 LayeredFS를 사용해 주십시오.

LayeredFS 폴더를 넣었는데 영어로 나옵니다. 폴더 이름이 00040000000F4800인지, 그 안에 code.bin과 romfs 폴더가 바로 들어 있는지 확인합니다. 폴더가 한 번 더 겹쳐 들어가면 적용되지 않습니다. 북미판이 아닌 다른 지역판에는 적용되지 않습니다.

적용을 눌렀는데 저장할 수 없습니다. 원본과 다른 이름을 지정합니다. 이미 같은 이름을 사용했으면 새 이름을 선택하고, 결과 CXI를 저장할 공간이 남아 있는지 확인합니다.

영상 음성도 한국어로 나오나요? 사전 렌더링 영상의 음성은 영어입니다. 플레이 도중 화면에 출력되는 자막과 안내 문구에 한글패치가 적용됩니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

사용한 Noto Sans KR 글꼴의 라이선스는 ZIP의 OFL.txt에 담았습니다.
