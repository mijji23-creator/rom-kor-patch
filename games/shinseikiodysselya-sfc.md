# SFC 신성기 오딧세리아 (Shinseiki Odysselya) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/shinseikiodysselya-sfc-v1.0/ShinseikiOdysselya_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 신성기 오딧세리아 (Shinseiki Odysselya) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/sfc-shinseiki-odysselya.html) |
| 실제 파일명 | `ShinseikiOdysselya_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `ShinseikiOdysselya_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 493.55 KiB (505,394 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`9145fe8f1aa92d4f5e8b15c7ba45ff75d13e796b7282e55cf1a9eec81abff817`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Shinseiki Odysselya (J).smc` | 1,572,864 bytes (1.50 MiB) | CRC32 `B01EE410` | No-Intro 검색명: Shinseiki Odysselya (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 (CRC32 B01EE410)

슈퍼패미컴(SFC) 에뮬레이터에서 바로 실행할 수 있습니다.

## 준비물

신성기 오딧세리아 일본판 원본 파일과 슈퍼패미컴 에뮬레이터가 필요합니다. 원본 크기는 1,572,864바이트이고 CRC32는 B01EE410 입니다. 앞에 512바이트 헤더가 붙은 파일도 적용기가 자동으로 처리합니다.

## 적용 방법

1. 내려받은 ZIP 파일의 압축을 풉니다.
2. 한글패치 적용기.html 을 브라우저에서 엽니다.
3. 일본판 원본 .smc 또는 .sfc 파일을 선택하고 한글패치 적용 을 누릅니다.
4. 한글판 파일 저장 을 눌러 저장한 뒤 에뮬레이터에서 엽니다.

적용기는 인터넷 연결 없이 브라우저 안에서만 동작합니다. 다른 도구를 쓰고 싶다면 ZIP 안의 BPS나 IPS 파일을 헤더 없는 원본에 적용하면 됩니다.

![안내 화면](https://lh3.googleusercontent.com/d/1E5jkFd18B0uJsASxJDA4s3ktdU_kfkcY)

한글판 파일은 2MiB로 늘어납니다. 한글 글자와 번역문을 넣을 자리를 만들기 위해서이며, 파일 크기가 원본과 다른 것은 정상입니다.

일본판에서 만든 세이브나 에뮬레이터 상태 저장 파일은 한글판에서 쓰지 않는 것이 좋습니다.

## 문제 해결

적용기에서 파일 크기가 다르다고 나오면 ZIP 파일을 고른 것인지 확인합니다. ZIP은 먼저 풀고 안의 롬 파일을 선택합니다. 이미 한글패치를 적용한 파일을 다시 고르면 그대로 실행하면 된다는 안내가 나옵니다.

원본과 일치하지 않는다는 안내가 나오면 다른 판이거나 이미 수정된 파일입니다. CRC32가 B01EE410 인 일본판을 준비합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
