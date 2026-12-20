# WiiU 좀비U (ZombiU) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/zombiu-wiiu-v1.0/ZombiU_WiiU_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | WiiU 좀비U (ZombiU) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/11/wii-u-u-zombiu.html) |
| 실제 파일명 | `ZombiU_WiiU_KoreanPatch_v1.0.zip` |
| 표시 이름 | `ZombiU_WiiU_한글패치_v1.0.zip` |
| 파일 크기 | 233.13 MiB (244,451,650 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`0bf6f2b7141e4f42f21047bb1bef69d6adec3e409643b5705cd83534d865e08a`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `ZombiU (USA) (En,Fr,Es,Pt).wux` | 6,111,821,824 bytes (5.69 GiB) |  | 북미판 v0 기준. Cemu 그래픽팩 적용, 업데이트 v32 제외 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | ZombiU 북미판 v0 (타이틀 ID 00050000-1010DD00)

## 준비물과 적용 방법

Wii U 에뮬레이터 Cemu 2.x와 북미판 ZombiU가 필요합니다. 디스크 이미지(.wux/.wud)든 설치 폴더든 상관없습니다. 업데이트를 설치하지 않은 v0을 기준으로 만들었고, Cemu에서는 업데이트 v32를 설치하면 게임이 시작되지 않는 문제가 원래부터 알려져 있으니 업데이트는 빼고 실행합니다.

1. 아래 파일을 받아 압축을 풀고, 안에 있는 ZombiU_KR 폴더를 Cemu의 graphicPacks 폴더에 통째로 복사합니다.
2. Cemu 메뉴에서 Options → Graphic packs 를 엽니다.
3. ZombiU → Mods → Korean Translation 에 체크하고 창을 닫습니다.

1. 게임을 실행합니다. 게임 언어는 영어로 둡니다. 영어 자리에 한국어가 나옵니다.
2. 대사 자막을 보려면 옵션 → 화면 및 사운드 옵션에서 자막 표시를 예 로 바꿉니다. 처음에는 꺼져 있습니다.

그래픽팩은 원본 게임 파일을 고치지 않고 실행할 때만 바꿔 읽게 하는 방식입니다. 체크를 끄면 바로 영어판으로 돌아갑니다.

## 적용이 안 될 때

그래픽팩 창에 Korean Translation이 보이지 않으면 ZombiU_KR 폴더가 graphicPacks 바로 아래에 있는지, 안에 rules.txt가 있는지 확인합니다. 폴더를 한 번 더 감싼 채로 복사하면 Cemu가 찾지 못합니다. 유럽판과 일본판은 타이틀 ID가 달라서 목록에 나오지 않습니다.

글자가 영어로 나오면 게임 안 언어가 프랑스어·스페인어·포르투갈어로 되어 있는지 확인하고 영어로 바꿉니다. 번역 오류를 알려 주실 때는 어느 미션의 어떤 장면이었는지 적어 주시면 찾기 쉽습니다.

번역·패치: 미지23 글꼴: 나눔바른고딕·나눔스퀘어(OFL) 에뮬레이터: Cemu

패치 파일만 포함하며 원본 게임은 제공하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 추가 적용 안내

Cemu 환경에서 검수했습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

문장과 글꼴 데이터는 content 폴더에 따로 들어 있습니다.
