# DC 가이아 마스터 결전! 세기왕 전설 (Gaia Master) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/gaiamaster-dc-v1.0/GaiaMaster_DC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | DC 가이아 마스터 결전! 세기왕 전설 (Gaia Master) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/dc-gaia-master.html) |
| 실제 파일명 | `GaiaMaster_DC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `GaiaMaster_DC_한글패치_v1.0.zip` |
| 파일 크기 | 4.91 MiB (5,149,920 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`99d7ff1c2b0fe404e911262bfc4dcb239c5217dadcfbe15ead80f06143cdcdeb`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Gaia Master Kessen! Seikiou Densetsu (JAP).chd` | 288,955,750 bytes (275.57 MiB) | SHA-256 `3933801dbedf6f2ea60fe8bb6332d4c0832d7fd757e1f1b7e4c4b0b25c02c72c` | 일본판 CHD |
| `gaia03.bin` | 1,185,760,800 bytes (1.10 GiB) | SHA-1 `e551c26058ef1ad290ca4fe09c8e9e2ecdb9980d` | CHD 추출 GDI 트랙 3, 작업 당시 이름. GDI 사용 시 해당 트랙 내용 확인 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 드림캐스트 일본판 T-1212M V1.002 · Gaia Master Kessen! Seikiou Densetsu (Japan) CHD/GDI

스토리 모드의 대사와 스테이지 소개, 칸과 구역 이름, 카드 이름과 설명, 메뉴와 옵션, 세이브·로드 안내, 엔딩 스태프롤까지 한국어로 바꾸었고, 타이틀 로고와 모드 선택 화면, 버튼과 이름표, 카드 그림 글자, 인트로 영상의 자막도 한글로 새로 그렸습니다.

일본판 드림캐스트 GD-ROM 이미지(CHD·GDI)에 적용합니다.

스토리 대사와 무대 소개, 승리·패배 조건, 칸과 구역 이름, 캐릭터별 대사, 무기 카드 66종과 이벤트 카드 50종의 이름과 설명, 미니게임과 상점 안내, 옵션과 세이브·로드 화면, 엔딩 스태프롤을 번역했습니다.

## 준비물

드림캐스트 일본판 가이아 마스터 결전! 세기왕 전설의 GD-ROM 이미지가 필요합니다. CHD 한 파일이나 트랙 세 개로 된 GDI 모두 쓸 수 있습니다. 패치에는 원본 게임이 들어 있지 않으며, 적용에 쓰는 chdman과 xdelta3는 압축 파일 안에 함께 넣었습니다.

원본 파일은 바뀌지 않고 같은 폴더에 한글판 CHD가 새로 만들어집니다. 작업 중에 원본 크기의 두 배 정도 빈 공간이 필요합니다.

## 적용 방법

1. 다운로드한 ZIP을 새 폴더에 풉니다.
2. 일본판 CHD 파일을 같은 폴더에 넣습니다. GDI를 가지고 있다면 .gdi 파일을 한글패치_적용.bat 위로 끌어다 놓습니다.
3. 한글패치_적용.bat 을 더블클릭합니다.
4. 몇 분 뒤 Gaia Master Kessen Seikiou Densetsu (Korean - 미지23).chd 가 만들어집니다.
5. 만들어진 CHD를 Flycast·Redream 등 드림캐스트 에뮬레이터에서 실행합니다.

Linux나 macOS에서는 chdman과 xdelta3를 설치한 뒤 압축 안의 apply.sh에 원본 CHD를 넘겨 실행하면 같은 결과가 나옵니다.

CHD를 넣고 실행하는 한글패치 적용기 사용 순서

![안내 화면](https://lh3.googleusercontent.com/d/1_YZMJwFFq4BnxZi4AAlryfPZxoXLxP0R)

## 적용이 되지 않을 때

원본이 맞지 않는다는 안내가 나옵니다. 일본판 T-1212M V1.002 정상 덤프인지 확인하십시오. 다른 판이나 이미 다른 패치가 적용된 파일에는 적용되지 않습니다. 압축 파일 안에서 바로 실행하지 말고 먼저 압축을 푼 뒤 실행하십시오.

창이 바로 닫힙니다. 폴더 경로가 너무 길거나 쓰기 권한이 없는 곳일 수 있습니다. 바탕화면의 짧은 이름 폴더에서 다시 실행하십시오. 빈 공간이 부족해도 중간에 멈춥니다.

번역·한글패치: 미지23 글꼴: 나눔바른고딕·나눔스퀘어 · SIL Open Font License 동봉 도구: chdman(MAME, GPL-2.0) · xdelta3 원작: CAPCOM

배포 파일은 한국어 표시를 위한 차분 패치와 적용 도구, 안내문으로 구성되어 있으며 원본 게임은 포함하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

플레이스테이션으로 먼저 나온 「가이아 마스터 ~신들의 보드 게임~」이나 게임보이 컬러판에는 적용되지 않습니다.

GDEMU 같은 실기 장치에서 쓰려면 만들어진 CHD를 chdman으로 GDI로 풀어서 사용하십시오.
