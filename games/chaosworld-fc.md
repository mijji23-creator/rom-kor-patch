# FC 카오스 월드 (Chaos World) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/chaosworld-fc-v1.0/ChaosWorld_FC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 카오스 월드 (Chaos World) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/fc-chaos-world.html) |
| 실제 파일명 | `ChaosWorld_FC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `ChaosWorld_FC_한글패치_v1.0.zip` |
| 파일 크기 | 120.10 KiB (122,981 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`e5833e4be05580d1aef5215a11253e89f0b5c546e0531acd2360122ca4de3a8e`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Chaos World (J).nes` | 393,232 bytes (384.02 KiB) | CRC32 `E2AE3E63` | iNES 헤더 16바이트 포함 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 원본 NES 파일 · CRC32 E2AE3E63

## 준비물과 적용 방법

일본판 카오스 월드 원본과 아래의 한글 패치 ZIP을 준비합니다. 대상 파일은 헤더를 포함해 393,232바이트이며 CRC32는 E2AE3E63 입니다. 파일 이름이 같아도 개조되거나 헤더가 바뀐 원본은 검사에서 거절될 수 있습니다. 원본 파일은 패치 ZIP에 포함돼 있지 않습니다.

1. 한글 패치 ZIP을 내려받은 뒤 압축을 풉니다.
2. 동봉된 한글패치 적용기.html 을 브라우저에서 엽니다.
3. 게임 원본 일본판 NES 파일을 선택합니다. 일본판 NES 한 개가 들어 있는 ZIP도 선택할 수 있습니다.
4. 패치 적용 및 저장 을 눌러 한국어판 NES를 내려받습니다.
5. mapper 176을 지원하는 Mesen에서 저장한 파일을 엽니다.

적용기는 원본을 브라우저 안에서 읽어 검사합니다. 인터넷이 끊겨 있어도 적용과 저장이 됩니다. 원본 파일은 그대로 남고, 한국어판 NES가 새로 만들어집니다. 평소 BPS 적용기를 쓰는 경우에는 같은 ZIP에 있는 BPS 파일을 일본판 원본에 적용합니다. 압축 안의 읽어주세요 문서에도 대상 CRC와 실행 방법을 적어 두었습니다. 적용된 NES의 이름은 브라우저의 저장 설정에 따라 바꿀 수 있습니다.

![안내 화면](https://lh3.googleusercontent.com/d/1WY32JAU2-P3Ey9EZHomR6yw-j83L4cHN)

다운로드가 시작되면 폴더 안에 ZIP이 완전히 저장된 뒤 압축을 풉니다. 원본 CRC32가 다르다고 표시되면 국가판과 파일 크기를 확인합니다. 이미 패치를 적용한 파일을 다시 지정하거나, 원본 NES 여러 개를 압축한 파일을 고르면 적용에 실패할 수 있습니다. 그때는 압축을 풀어 일본판 NES 하나를 직접 지정합니다.

일본판이 정상 실행되던 에뮬레이터에서도 mapper 176 지원에 따라 패치본을 여는 결과가 달라집니다.

에뮬레이터가 mapper 지원 오류를 표시하면 지원되는 Mesen에서 결과물인 NES 파일을 열어 확인합니다.

일본판에서 만든 에뮬레이터 순간 저장은 패치본과 내부 구조가 다르므로 패치본을 새로 실행해 게임 메뉴를 이용합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

한글 글꼴로 Galmuri7을 사용했으며 글꼴 이용 조건은 패치 ZIP에 포함돼 있습니다.
