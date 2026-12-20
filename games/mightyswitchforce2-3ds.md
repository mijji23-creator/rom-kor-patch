# 3DS 마이티 스위치 포스 2 (Mighty Switch Force! 2) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/mightyswitchforce2-3ds-v1.1/MightySwitchForce2_3DS_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | 3DS 마이티 스위치 포스 2 (Mighty Switch Force! 2) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/3ds-2-mighty-switch-force-2-3ds.html) |
| 실제 파일명 | `MightySwitchForce2_3DS_KoreanPatch_v1.1.zip` |
| 표시 이름 | `MightySwitchForce2_3DS_한글패치_v1.1.zip` |
| 파일 크기 | 2.17 MiB (2,278,780 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`f82fd0ead9fc526178f71cc03646ea261031c0819c02b328b78e46489e9a224a`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Mighty Switch Force! 2 (USA) (eShop).3ds` | 134,217,728 bytes (128.00 MiB) | CRC32 `22B84361` | 북미판 eShop 원본 |
| `msf2.Main.ncch` | 39,813,120 bytes (37.97 MiB) | SHA-256 `57d38c5aa840335bcb6600f15b2b57d5bcc84bc136d974d0901c0f4ce9b66b78` | 본편, 적용 기준 원본 |

<!-- krpatch-original-files:end -->

## 패치 준비물과 적용 방법

북미 eShop판 Mighty Switch Force! 2 (USA) (eShop) 을 준비합니다. 게임 제품 코드는 CTR-N-JMGE 이며 이 배포본은 별도 Rev 표기가 없는 판을 기준으로 만들었습니다. 한국어 글꼴은 패치 파일에 들어 있어 따로 설치할 글꼴이 없습니다.

### 본편 CXI 파일 패치

한글이 들어간 CXI 파일을 따로 만들어 두고 싶을 때 사용합니다. 기준 파일과 내용이 다르면 적용되지 않으므로 원본이 다르다는 메시지가 나오면 원본 파일의 종류와 해시를 다시 확인해 주십시오.

1. ZIP의 CXI패치 폴더에서 한글패치 적용기.html 을 PC의 Chrome 또는 Edge로 엽니다.
2. 원본 파일 선택 을 눌러 미국판 3DS 파일이나 본편 CXI·NCCH를 지정합니다.
3. 한글판 파일 만들기 를 누르고 저장 창에서 원본과 다른 파일명을 정합니다. 기본 출력 확장자는 .cxi 입니다.
4. 적용과 결과 확인이 끝났다는 문구를 읽은 뒤 저장한 CXI를 Azahar에서 엽니다.

적용 중에는 브라우저 창을 열어 둡니다. 적용기는 입력 파일을 읽고 별도 CXI를 만들며 인터넷 연결 없이 실행할 수 있습니다.

마이티 스위치 포스 2 오프라인 한글패치 적용기 화면

![안내 화면](https://lh3.googleusercontent.com/d/15a5yNq_zEIMU4pKdGwnmP-IN60lTIEWw=s0)

## 문제 해결

적용기에서 원본이 다르다고 나옵니다. 3DS 게임은 같은 북미판이라도 CIA·3DS 등 파일 형식에 따라 파일 내용이 조금씩 달라집니다. 이때는 지원 원본 파일의 해시와 같은지 다시 확인해 주십시오.

화면이 영어가 아닌 다른 언어로 나옵니다. 게임의 영어 슬롯에 한국어를 넣었습니다. 본체나 에뮬레이터의 시스템 언어를 영어로 바꾼 뒤 게임을 다시 실행합니다.

실행 화면이 다른 언어로 나오면 에뮬레이터의 시스템 언어를 영어로 선택한 뒤 게임을 다시 실행합니다.

설정을 바꾼 뒤에는 이전 에뮬레이터 저장 상태를 불러오지 않고 게임을 새로 시작하면 타이틀부터 확인할 수 있습니다.

같은 이름의 파일이어도 다른 지역판이면 적용할 수 없습니다. 내려받은 ZIP을 열 수 없을 때는 압축을 다시 내려받아 확인합니다. 패치 설명서의 제품 코드와 해시를 대조할 수 있습니다.

에뮬레이터에서 만드는 순간 저장과 게임이 사건을 마칠 때 기록하는 저장 데이터는 별개의 파일입니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 추가 적용 안내

기존 게임 저장 데이터는 별도로 보관하십시오.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
