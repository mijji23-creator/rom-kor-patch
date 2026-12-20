# SS 루나2 이터널 블루 (Lunar2 Eternal Blue) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/lunar2-ss-v1.2/Lunar2_SS_KoreanPatch_v1.2.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SS 루나2 이터널 블루 (Lunar2 Eternal Blue) 한글패치 |
| 버전 | v1.2 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/ss-2-lunar2-eternal-blue.html) |
| 실제 파일명 | `Lunar2_SS_KoreanPatch_v1.2.zip` |
| 표시 이름 | `Lunar2_SS_한글패치_v1.2.zip` |
| 파일 크기 | 8.30 MiB (8,700,620 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`85e8fe0922e5392703d21e4153e6f47e942882a8b967adc1d5c02cea9d1313be`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Lunar_2_Eternal_Blue_Disc-1_JAP.bin` | 657,543,936 bytes (627.08 MiB) | SHA-256 `3471716aa8fe1031410a259a371a6e91140fbdd4fa5449a5d81a2d10b3f03dd5` | 일본판 Disc 1 |
| `Lunar_2_Eternal_Blue_Disc-1_JAP.cue` | 138 bytes (138 B) |  | Disc 1 구성 정보 |
| `Lunar_2_Eternal_Blue_Disc-2_JAP.bin` | 662,788,896 bytes (632.08 MiB) | SHA-256 `acead6eeb77b5bfb1d0d7372abba8f19a1b5d7e2234405d139a3e703636d8929` | 일본판 Disc 2 |
| `Lunar_2_Eternal_Blue_Disc-2_JAP.cue` | 138 bytes (138 B) |  | Disc 2 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 세가 새턴 일본판 T-27906G · 두 디스크 · 단일 BIN/CUE 덤프

에뮬레이터의 이전 즉시저장 대신 게임을 새로 실행한 뒤 게임 내 일반 저장으로 이어 하는 것을 권장합니다.

## 준비물

대상 버전의 일본판 원본 두 디스크와 세가 새턴 실행 환경이 필요합니다. 이 파일에는 원본 게임이 들어 있지 않습니다. 원본 BIN 안에 데이터 트랙과 오디오 트랙이 함께 들어 있는 단일 BIN/CUE 덤프를 지원하며, 적용기에서 크기와 해시를 검사합니다. 같은 제목이어도 PS1판과 메가CD판에는 적용되지 않습니다.

패치 파일은 원본을 덮어쓰지 않고 새 한글판 BIN을 만듭니다. 적용하기 전에 원본 두 디스크와 기존 일반 세이브를 따로 보관하십시오. 한 디스크만 적용하면 디스크를 바꾼 뒤 일본어가 다시 나오므로 Disc1과 Disc2를 모두 적용해야 합니다.

## 적용 방법

1. 다운로드한 ZIP을 일반 폴더에 풉니다.
2. 한글패치_적용.html 을 Chrome 또는 Edge에서 엽니다.
3. Disc1을 선택하고 일본판 원본 BIN과 같은 디스크의 xdelta 패치를 고릅니다.
4. 한글 패치 적용 을 누릅니다. 파일은 PC 안에서 처리되며 서버로 전송되지 않습니다.
5. 완료되면 BIN과 CUE를 각각 저장하여 같은 폴더에 둡니다.
6. Disc2도 같은 순서로 적용합니다. 실행할 때에는 새로 만든 CUE를 선택합니다.

원본 BIN과 같은 디스크의 패치를 고르는 오프라인 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1U414UnNJmeVCuFFXs9cubAUsgg-PIw1u)

완성된 BIN과 CUE의 이름을 바꾸려면 CUE 안의 FILE 줄도 같은 이름으로 맞추어야 합니다. CUE의 AUDIO 트랙과 INDEX 위치는 바꾸지 마십시오. 적용기가 만든 CUE와 동봉된 CUE에는 디스크별 원래 트랙 위치가 들어 있습니다. 브라우저의 메모리가 부족한 경우에는 동봉 안내문에 적힌 xdelta3 명령으로 적용할 수도 있습니다.

세가 새턴의 일반 저장과 에뮬레이터의 중간 저장은 서로 다릅니다.

진행 중 디스크를 바꾸라는 안내가 나오면 사용 중인 에뮬레이터의 디스크 교체 기능으로 적용한 다른 디스크의 CUE를 선택하십시오.

세이브 파일은 패치 ZIP에 포함하지 않았습니다.

다른 기기나 에뮬레이터로 옮길 때에는 중간 저장보다 일반 저장을 기준으로 옮기는 편이 좋습니다.

## 적용이 되지 않을 때

원본 파일이 맞지 않는다는 안내가 나옵니다. 일본판 T-27906G의 해당 디스크인지 확인하십시오. 다른 덤프 구조나 이미 수정된 파일은 검사를 통과하지 못합니다. BIN과 xdelta가 같은 디스크용인지 확인하고, 압축 안에 있는 파일을 직접 고르지 말고 먼저 풀어서 적용하십시오.

실행할 때 게임을 읽지 못합니다. 새 BIN과 CUE를 같은 폴더에 저장했는지 확인하십시오. 원본 CUE가 원본 BIN을 계속 가리키고 있으면 원래 일본판이 실행됩니다. 두 트랙을 하나의 데이터 트랙으로 바꾸거나 AUDIO 트랙을 지운 CUE도 원래 구성과 다릅니다.

브라우저에서 적용 도중 멈춥니다. 큰 BIN을 처리할 메모리가 필요합니다. 다른 프로그램을 닫고 데스크톱용 64비트 브라우저에서 다시 적용하거나 xdelta3를 사용하십시오. 적용이 끝난 뒤에는 결과 확인이 완료됐다는 안내와 BIN·CUE 저장 링크가 나옵니다.

번역·한글패치: 미지23 글꼴: Galmuri · SIL Open Font License 적용기 기반: RomPatcher.js · Marc Robledo · MIT License 원작: GAME ARTS · VANGUARD · 角川書店 · ESP

배포 파일은 한국어 표시를 위한 차분 패치와 적용기, 안내문으로 구성되어 있으며 원본 게임은 포함하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

세가 새턴 일본판 두 디스크에 각각 적용하는 패치입니다.

이전 패치를 사용했다면 일본판 원본에 새 패치를 적용해 주세요.
