# SS 솔로 크라이시스 (Solo Crisis) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/solo-crisis-ss-v1.0/Solo_Crisis_SS_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SS 솔로 크라이시스 (Solo Crisis) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/ss-solo-crisis.html) |
| 실제 파일명 | `Solo_Crisis_SS_KoreanPatch_v1.0.zip` |
| 표시 이름 | `Solo_Crisis_SS_한글패치_v1.0.zip` |
| 파일 크기 | 12.33 MiB (12,923,902 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`0d47c5145ff847c3af39997f102165d090b5c4e3a9f6eb4dfedcc9bdad2a5479`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Solo_Crisis_JAP.bin` | 95,441,808 bytes (91.02 MiB) |  | 일본판 단일 BIN |
| `Solo_Crisis_JAP.cue` | 122 bytes (122 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 T-23501G V1.000 (BIN/CUE)

## 준비물

- 세가 새턴 일본판 솔로 크라이시스 T-23501G V1.000 단일 BIN/CUE 파일
- 기준 BIN 크기 95,441,808바이트, CRC32 84D63FD7
- Chrome 또는 Edge 브라우저
- 세가 새턴 에뮬레이터(Beetle Saturn, Mednafen, SSF 등)

트랙이 여러 개로 나뉜 덤프는 BIN 하나로 합친 뒤 적용해야 합니다. 적용기는 파일 크기와 해시를 비교해서 맞지 않으면 적용을 멈추고 안내합니다.

## 패치 적용 방법

1. 내려받은 ZIP의 압축을 모두 풉니다. 압축 프로그램 안에서 HTML만 바로 열면 적용기가 제대로 동작하지 않을 수 있습니다.
2. Chrome 또는 Edge로 한글패치_적용.html 을 엽니다.
3. 원본 BIN 파일을 고르고 한글패치 적용 을 누릅니다.
4. 완성된 BIN과 CUE를 각각 저장해 같은 폴더에 둡니다.
5. 에뮬레이터에서 새 CUE 파일을 엽니다.

적용기는 인터넷 연결 없이 PC 안에서만 동작하고 원본 BIN을 덮어쓰지 않습니다. 명령줄이 익숙하다면 ZIP 안의 apply_patch.py와 xdelta3로도 같은 결과를 만들 수 있습니다. 두 방법 모두 결과 BIN의 해시가 같습니다.

## 기존 세이브와 즉시 저장

게임 안에서 저장한 본체·카트리지 RAM 기록은 그대로 이어서 쓸 수 있습니다. 반면 에뮬레이터의 즉시 저장(스테이트)은 일본어 디스크를 읽던 메모리 상태를 통째로 담고 있어, 한국어 디스크에 불러오면 글자가 섞여 나오거나 멈출 수 있습니다. 패치 후에는 타이틀 화면부터 시작하고 게임 안 저장 기능을 사용하십시오.

## 문제 해결

적용기가 원본이 다르다고 합니다. T-23501G V1.000 판인지, 트랙이 BIN 하나로 합쳐진 덤프인지 확인하십시오. 크기 95,441,808바이트와 CRC32 84D63FD7이 모두 맞아야 합니다.

CUE를 열었는데 디스크를 찾지 못합니다. 저장한 BIN과 CUE를 같은 폴더에 두고 BIN 파일 이름을 바꾸지 마십시오. CUE 안에 BIN 이름이 적혀 있습니다.

배경 음악이 나오지 않습니다. 오디오 트랙 위치가 원본 CUE와 같아야 합니다. 다른 CUE를 섞지 말고 적용기가 저장한 CUE를 그대로 쓰십시오.

한글패치 제작 미지23. 게임 글꼴은 Galmuri, 오프닝 자막 글꼴은 나눔바른고딕(SIL Open Font License)을 사용했습니다. ZIP에는 패치와 적용기, 안내 문서만 들어 있습니다. 게임과 원작 그래픽의 권리는 원저작권자에게 있습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
