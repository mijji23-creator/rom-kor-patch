# 3DS 스팀월드 디그 2 (SteamWorld Dig 2) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/steamworlddig2-3ds-v1.1/SteamWorldDig2_3DS_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | 3DS 스팀월드 디그 2 (SteamWorld Dig 2) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/3ds-2-steamworld-dig-2-3ds.html) |
| 실제 파일명 | `SteamWorldDig2_3DS_KoreanPatch_v1.1.zip` |
| 표시 이름 | `SteamWorldDig2_3DS_한글패치_v1.1.zip` |
| 파일 크기 | 6.19 MiB (6,491,463 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`0e41bd162aa2eb882299ad3c6ba8c6988bbf2990ac382ea96f9e07f6b518470a`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `SteamWorld Dig 2 (USA) (eShop).cia` | 170,506,560 bytes (162.61 MiB) | SHA-256 `f64bb7e63bf7a0cec30cd3fc682f637465a244305014a179fc1b2d9818c230f0` | 북미판 eShop |
| `steamworld-dig-2.0.ncch` | 170,446,848 bytes (162.55 MiB) | SHA-256 `9e9e9949364a0673f9b105b8edc7c35d4d30abbdfe34b6ec0bfa7314a740e9f7` | 본편, 적용 기준 원본 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 미국 eShop판 · CTR-N-KW4E Title ID 00040000001B2D00

한글 글꼴은 결과 파일에 포함되어 별도 설치가 필요하지 않습니다.

## 준비물과 패치 방법

미국 eShop판 CTR-N-KW4E 게임과 3DS 에뮬레이터가 필요합니다. 한글 글꼴은 패치 파일에 들어 있어 별도로 설치할 필요가 없습니다.

### 본편 CXI 파일 패치

한글이 들어간 CXI 파일을 따로 만들어 두고 싶을 때 사용합니다. 게임 데이터가 기준 원본과 다르면 적용되지 않으므로, 원본이 다르다는 메시지가 나오면 원본 파일의 종류와 해시를 다시 확인해 주십시오.

1. 원본 파일은 따로 보관해 둡니다.
2. ZIP의 CXI패치 폴더에서 패치적용기.html 을 PC의 Chrome 또는 Edge로 엽니다.
3. CIA 또는 본편 NCCH/CXI를 선택하고 한글판 파일 만들기를 눌러 새 이름으로 저장합니다. CIA에서는 적용기가 본편을 자동으로 찾습니다.
4. 완료 안내 뒤 저장한 CXI를 CXI 실행을 지원하는 3DS 에뮬레이터 에서 새로 실행합니다.

파일은 브라우저 안에서 처리하며 서버로 전송하지 않습니다. Python 3 적용기와 xdelta 파일을 사용하는 방법도 동봉 안내문에 적었습니다.

## 적용이 되지 않을 때

원본이 다르다는 오류가 나옵니다.

3DS 게임은 같은 미국판이라도 CIA·3DS 등 파일 형식에 따라 파일 내용이 조금씩 달라집니다. 이때는 지원 원본 파일의 해시와 같은지 다시 확인해 주십시오. 이미 다른 패치를 적용한 파일이나 다른 지역판에는 적용할 수 없습니다.

브라우저에서 결과 파일이 저장되지 않습니다.

패치 ZIP을 모두 풀었는지, 저장할 폴더에 권한이 있는지 확인하고 PC의 Chrome 또는 Edge에서 적용기를 다시 열어 보십시오. 이미 있는 파일을 덮어쓰지 않도록 새 이름을 지정해야 합니다. Python 적용기를 사용하는 방법도 동봉 안내문에 적었습니다.

이전 중간 저장을 불러온 뒤 화면이 이상합니다.

에뮬레이터를 완전히 종료한 뒤 새로 만든 한글판 CXI를 실행하십시오. 다른 빌드의 중간 저장에는 당시의 화면과 글꼴, 실행 상태가 함께 들어 있으므로 새 게임에서도 같은 문제가 생기는지 확인하는 편이 좋습니다. 기존 저장 데이터는 먼저 백업해 두십시오.

배포 파일에는 원본 게임이 들어 있지 않으며, 한국어 표시를 위한 패치와 오프라인 적용기, 안내문을 담았습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

다른 지역판이나 Steam·Switch판에는 적용할 수 없습니다. 실행 확인은 Azahar에서 진행했으며, 한 번만 적용하면 됩니다.
