# SS 참마초오의 발홀리언 (Valhollian) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/valhollian-ss-v1.0/Valhollian_SS_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SS 참마초오의 발홀리언 (Valhollian) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/ss-valhollian.html) |
| 실제 파일명 | `Valhollian_SS_KoreanPatch_v1.0.zip` |
| 표시 이름 | `Valhollian_SS_한글패치_v1.0.zip` |
| 파일 크기 | 1.23 MiB (1,286,705 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`84990a6f3487c72757cdd81bb18e8ec9e67b85f81ac452167f63c021c273fa03`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Zanma_Chouougi_Valhollian_JAP.bin` | 508,925,760 bytes (485.35 MiB) | MD5 `6b546ae807228343c04ad4a95a52fc78` | 일본판 단일 BIN |
| `Zanma_Chouougi_Valhollian_JAP.cue` | 1,120 bytes (1.09 KiB) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 세가 새턴 일본판 T-38201G V1.004 · 단일 BIN/CUE(데이터 1트랙 + 오디오 25트랙)

## 준비물

대상 버전의 일본판 원본 디스크와 세가 새턴 실행 환경이 필요합니다. 이 파일에는 원본 게임이 들어 있지 않습니다. 데이터 트랙과 오디오 트랙이 한 BIN에 들어 있는 단일 BIN/CUE 덤프를 지원하며, 적용기가 크기와 해시를 검사해 맞는 파일인지 알려 줍니다.

패치는 원본을 덮어쓰지 않고 새 한글판 BIN을 만듭니다. 그래도 적용하기 전에 원본 파일과 기존 세이브를 따로 보관해 두십시오.

## 적용 방법

1. 다운로드한 ZIP을 일반 폴더에 풉니다.
2. 한글패치_적용.html 을 Chrome 또는 Edge에서 엽니다.
3. 일본판 원본 BIN 파일을 고릅니다.
4. 한글 패치 적용 을 누릅니다. 파일은 PC 안에서만 처리되며 서버로 보내지 않습니다.
5. 완료되면 BIN과 CUE를 각각 저장해 같은 폴더에 둡니다.
6. 에뮬레이터에서 새로 만든 CUE를 선택해 실행합니다.

원본 BIN을 고르는 오프라인 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1HZs1hcj51gBCE5wqFIzTStCeMsJ1X19x)

완성된 BIN과 CUE의 이름을 바꾸려면 CUE 안의 FILE 줄도 같은 이름으로 맞추어야 합니다. CUE의 AUDIO 트랙과 INDEX 위치는 바꾸지 마십시오. 브라우저 메모리가 부족하면 동봉한 안내문의 명령줄 적용 방법을 사용할 수도 있습니다.

패치 전에 만든 에뮬레이터 중간 저장에는 당시의 글꼴과 화면 데이터가 남아 있을 수 있습니다.

## 적용이 되지 않을 때

원본 파일이 맞지 않는다는 안내가 나옵니다. 일본판 T-38201G인지, 트랙이 여러 파일로 나뉜 덤프가 아닌지 확인하십시오. 이미 수정한 파일이나 다른 덤프 구조는 검사를 통과하지 못합니다. 압축 파일 안의 BIN을 바로 고르지 말고 먼저 풀어서 적용하십시오.

실행할 때 게임을 읽지 못합니다. 새 BIN과 CUE를 같은 폴더에 저장했는지 확인하십시오. 원본 CUE가 원본 BIN을 가리키고 있으면 일본판이 실행됩니다. 오디오 트랙을 지운 CUE도 원래 구성과 다르므로 배경 음악이 나오지 않습니다.

브라우저에서 적용 도중 멈춥니다. 큰 BIN을 처리할 메모리가 필요합니다. 다른 프로그램을 닫고 데스크톱용 64비트 브라우저에서 다시 적용하거나, 동봉한 명령줄 적용 방법을 사용하십시오.

번역·한글패치: 미지23 글꼴: Galmuri · SIL Open Font License 적용기 기반: RomPatcher.js · Marc Robledo · MIT License 원작: DATT JAPAN INC.

배포 파일은 한국어 표시를 위한 차분 패치와 적용기, 안내문으로 구성되어 있으며 원본 게임은 포함하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

세가 새턴 일본판 BIN/CUE에 적용하는 패치입니다.

한글판을 새로 실행한 뒤 게임 안의 일반 저장을 불러와 이어 하는 방법을 권합니다.
