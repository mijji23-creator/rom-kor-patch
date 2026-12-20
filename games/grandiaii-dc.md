# DC 그란디아 2 (Grandia II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/grandiaii-dc-v1.2/GrandiaII_DC_KoreanPatch_v1.2.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | DC 그란디아 2 (Grandia II) 한글패치 |
| 버전 | v1.2 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/dc-22-grandia-ii.html) |
| 실제 파일명 | `GrandiaII_DC_KoreanPatch_v1.2.zip` |
| 표시 이름 | `GrandiaII_DC_한글패치_v1.2.zip` |
| 파일 크기 | 60.18 MiB (63,104,151 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`87858cdb7145a704de1dd544d54ca3c540186f24964dfd4b9a2b3a5a94854c3c`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Grandia II (Japan).chd` | 871,784,911 bytes (831.40 MiB) | SHA-256 `09ecbf3242a2357da0819d4d5230029f5dabcfcd773c59949ff4c1b5dac76538` | 일본판 CHD |
| `grandia203.bin` | 1,185,760,800 bytes (1.10 GiB) | SHA-1 `86266f9d8895db524b4c0434813491e34c654922` | CHD 추출 GDI 트랙 3, 작업 당시 이름. 오프라인 적용기 입력 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 드림캐스트 일본판 T-4503M V1.001 · Grandia II (Japan) CHD/GDI

이벤트 대사와 선택지, 메뉴와 아이템·마법·스킬 설명, 전투 화면의 명령과 작전, 세이브 화면, 엔딩 스태프롤까지 한국어로 바꾸었고, 타이틀의 가타카나 로고와 오프닝 영상의 제작진 자막도 한글 그림으로 새로 그렸습니다.

일본판 드림캐스트 GD-ROM 이미지(CHD·GDI)에 적용합니다.

255개 맵의 이벤트 대사와 선택지, 인물 이름표, 아이템·장비·마나 에그·마법·스킬의 이름과 설명, 적 이름과 기술 이름, 전투 튜토리얼, 필드 메뉴와 상점, 세이브·로드와 비주얼 메모리 안내, 엔딩 스태프롤을 번역했습니다.

## 준비물

드림캐스트 일본판 그란디아 2의 GD-ROM 이미지가 필요합니다. CHD 한 파일이나 트랙 세 개로 된 GDI 모두 쓸 수 있습니다. 패치에는 원본 게임이 들어 있지 않습니다. 적용에 쓰는 chdman과 xdelta3는 압축 파일 안에 함께 넣었습니다.

원본 파일은 바뀌지 않고 같은 폴더에 한글판 CHD가 새로 만들어집니다. 작업 중에 원본 크기의 두 배 정도 빈 공간이 필요합니다.

## 적용 방법

1. 다운로드한 ZIP을 새 폴더에 풉니다.
2. 일본판 Grandia II (Japan).chd 를 같은 폴더에 넣습니다. GDI를 가지고 있다면 .gdi 파일을 한글패치_적용.bat 위로 끌어다 놓습니다.
3. 한글패치_적용.bat 을 더블클릭합니다.
4. 몇 분 뒤 Grandia II (Korean - 미지23).chd 가 만들어집니다.
5. 만들어진 CHD를 Flycast·Redream 등 드림캐스트 에뮬레이터에서 실행합니다.

CHD를 넣고 실행하는 한글패치 적용기 사용 순서

![안내 화면](https://lh3.googleusercontent.com/d/138XRLJ007sdbwM4wb3_icbkN_1QC1cTe)

## 적용이 되지 않을 때

원본이 맞지 않는다는 안내가 나옵니다. 일본판 Grandia II (Japan) 정상 덤프인지 확인하십시오. 북미판이나 이미 다른 패치가 적용된 파일은 적용되지 않습니다. 압축 파일 안에서 바로 실행하지 말고 먼저 압축을 푼 뒤 실행하십시오.

창이 바로 닫힙니다. 폴더 경로가 너무 길거나 쓰기 권한이 없는 곳일 수 있습니다. 바탕화면의 짧은 이름 폴더에서 다시 실행하십시오. 빈 공간이 부족해도 중간에 멈춥니다.

번역·한글패치: 미지23 글꼴: 나눔바른고딕·나눔고딕 · SIL Open Font License 동봉 도구: chdman(MAME, GPL-2.0) · xdelta3 원작: GAME ARTS

배포 파일은 한국어 표시를 위한 차분 패치와 적용 도구, 안내문으로 구성되어 있으며 원본 게임은 포함하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

북미판·유럽판이나 PS2판, PC판(애니버서리 에디션)에는 적용되지 않습니다.

GDEMU 같은 실기 장치에서 쓰려면 만들어진 CHD를 chdman으로 GDI로 풀어서 사용하십시오.
