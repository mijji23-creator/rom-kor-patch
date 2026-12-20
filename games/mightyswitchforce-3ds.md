# 3DS 마이티 스위치 포스! (Mighty Switch Force!) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/mightyswitchforce-3ds-v1.1/MightySwitchForce_3DS_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | 3DS 마이티 스위치 포스! (Mighty Switch Force!) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/3ds-mighty-switch-force-3ds.html) |
| 실제 파일명 | `MightySwitchForce_3DS_KoreanPatch_v1.1.zip` |
| 표시 이름 | `MightySwitchForce_3DS_한글패치_v1.1.zip` |
| 파일 크기 | 0.62 MiB (654,304 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`b5b868d690c60631af31093128be2c9a72fb5684f51f334c019d54ab92c248d0`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Mighty Switch Force! (USA) (eShop).3ds` | 536,870,912 bytes (512.00 MiB) | SHA-256 `d2bc5c91b325d8f593efe42392ff3794e27a17f6e500070abf9c389f6f4c6b2d` | 북미판 eShop 원본 |
| `msf.Main.ncch` | 235,401,216 bytes (224.50 MiB) | SHA-256 `1402adef99003915ddedfbfd738919562e97b5fea233e14f1f5029d8a47282a0` | 본편, 적용 기준 원본 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 미국 eShop판 · CTR-N-JMFE 적용기 입력: 본편 CXI/NCCH 또는 3DS 파일

한글 글꼴은 패치 파일에 들어 있으므로 따로 설치하지 않아도 됩니다.

## 준비물과 패치 방법

미국 eShop판 CTR-N-JMFE 와 3DS 에뮬레이터가 필요합니다. 한글 글꼴은 패치 파일에 들어 있어 따로 설치하지 않아도 됩니다.

### 본편 CXI 파일 패치

한글이 들어간 CXI 파일을 따로 만들어 두고 싶을 때 사용합니다. 본편 CXI/NCCH 또는 3DS 파일이 필요하며, 게임 데이터가 기준 파일과 다르면 적용되지 않습니다.

1. 원본 파일을 따로 보관해 둡니다.
2. ZIP의 CXI패치 폴더에서 패치적용기.html 을 PC의 Chrome 또는 Edge로 엽니다.
3. 원본 파일 선택을 눌러 원본을 고르고, 한글판 파일 만들기를 눌러 새 이름으로 저장합니다.
4. “적용과 결과 확인이 끝났습니다”가 나오면 저장한 CXI를 CXI를 지원하는 3DS 에뮬레이터 에서 실행합니다.

파일은 브라우저 안에서만 처리하며 서버로 전송하지 않습니다. 브라우저를 쓸 수 없으면 ZIP의 읽어주세요.txt에 있는 Python 적용 방법을 쓰십시오.

결과 파일은 에뮬레이터용 CXI이며 실기 설치용 CIA가 아닙니다. 실행 확인은 Azahar에서 했고, 다른 에뮬레이터와 실기는 확인하지 않았습니다. 다른 지역판이나 이미 수정된 파일에는 적용되지 않습니다.

에뮬레이터의 시스템 언어는 영어로 두십시오.

## 적용이 되지 않을 때

원본이 다르다는 오류가 나옵니다.

3DS 게임은 같은 미국판이라도 CIA·3DS 등 파일 형식에 따라 파일 내용이 조금씩 달라집니다. 이때는 지원 원본 파일의 해시와 같은지 다시 확인하십시오. 다른 지역판이나 이미 패치된 파일에는 적용되지 않습니다.

브라우저에서 저장이 안 됩니다.

ZIP을 모두 풀었는지, 저장할 폴더에 쓰기 권한이 있는지 보십시오. 이미 있는 파일은 덮어쓰지 않으니 새 이름으로 저장해야 합니다. Chrome이나 Edge가 아니면 Python 적용기를 쓰십시오.

예전 중간 저장을 불러왔더니 글자가 이상합니다.

에뮬레이터의 중간 저장은 당시의 화면과 글꼴이 같이 들어 있습니다. 지우고 새로 시작하십시오. 게임 내 저장 데이터는 쓸 수 있지만 먼저 백업해 두십시오.

배포 파일에는 원본 게임이 들어 있지 않으며, 한국어 표시를 위한 패치와 오프라인 적용기, 안내문을 담았습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
