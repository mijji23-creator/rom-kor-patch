# DC 그란디아 2 (Grandia II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/grandiaii-dc-v1.3/GrandiaII_DC_KoreanPatch_v1.3.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | DC 그란디아 2 (Grandia II) 한글패치 |
| 버전 | v1.3 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/dc-22-grandia-ii.html) |
| 실제 파일명 | `GrandiaII_DC_KoreanPatch_v1.3.zip` |
| 표시 이름 | `GrandiaII_DC_한글패치_v1.3.zip` |
| 파일 크기 | 5.73 MiB (6,008,393 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`88126d0d2aa1ce81aa7e360b1dc2cd9e8d43b3272c3f276e89dda17a297531fa`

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

드림캐스트 일본판 그란디아 2(Grandia II, T-4503M V1.001)용 한국어 패치입니다. 255개 맵의 이벤트 대사와 선택지, 인물 이름, 아이템·장비·마법·스킬 이름과 설명, 전투 안내, 필드 메뉴와 상점, 세이브·로드, 엔딩 스태프롤을 한글화했습니다. 타이틀 로고와 오프닝 제작진 자막에도 한국어를 적용했습니다.

## 적용 방법

### GDI (오프라인 HTML 적용기)

1. ZIP 압축을 풀고 원본 GDI와 트랙 파일들을 작업할 폴더에 복사합니다.
2. `한글패치 적용기.html`을 최신 브라우저로 엽니다.
3. 일본판 트랙 3 BIN을 선택한 뒤 적용을 누릅니다.
4. 저장한 BIN을 복사한 GDI의 트랙 3과 같은 이름으로 교체한 뒤 GDI를 실행합니다.

적용기 크기는 약 2.9MB이며, 원본 확인과 적용에 Chrome 기준 1분 안팎이 걸립니다.

### CHD (Windows)

1. ZIP을 풀고 `Grandia II (Japan).chd`를 압축을 푼 폴더에 넣습니다. CHD 또는 GDI를 `한글패치_적용.bat`에 끌어다 놓아도 됩니다.
2. `한글패치_적용.bat`를 실행합니다. 동봉된 chdman, xdelta3, g2fix가 사용됩니다.
3. `Grandia II (Korean - 미지23).chd`가 생성될 때까지 기다립니다. Linux/macOS에서는 chdman, xdelta3, C 컴파일러(cc) 설치 후 `apply.sh`를 이용할 수 있습니다.

작업 공간은 약 2.4GB 이상 필요합니다. 북미판·유럽판·PS2판 및 PC판은 지원 대상이 아닙니다. 일본판 정상 덤프를 확인하십시오. 결과 트랙 3 SHA-256은 `cdd85955c8964c8e5535216858dcdaffb4cd9af1ec4008ed432acb7a3025e771`입니다.

패치에는 원본 게임과 BIOS가 들어 있지 않으며 원본 대비 바뀐 부분만 담았습니다. 대사 데이터는 적용할 때 원본에서 풀어 한글 차분을 더한 뒤 다시 압축합니다.

## 이전 수정 내역

- 2026-12-10 · v1.2 · 말풍선 및 선택 창 폭 자동 조정, 대사·아이템 번역 재검수
- 2026-12-08 · v1.1 · 시레네 대사 줄바꿈 표시 오류, 류드 악몽 등 어색한 대사 및 누락 글리프 수정, GDI용 HTML 적용기 추가

번역·한글패치 제작은 미지23입니다. 원작의 권리는 GAME ARTS에 있습니다. 동봉 도구는 chdman(MAME, GPL-2.0), xdelta3(Apache-2.0/GPL), g2fix(대사 재압축 도구, 소스 동봉)이며 한글 글꼴은 나눔바른고딕·나눔고딕(SIL OFL)을 사용했습니다.

## 수정 내역

2026-12-20 · v1.3 · 스킬 장비 화면의 최대 HP·MP·SP 표기와 수치가 겹치는 문제 및 상태창의 다음 레벨 표시 간격을 수정했습니다.
2026-12-20 · v1.3 · 장로의 대사를 “살아가기 위해 도움을 구하는 자들은”으로 고치고 유사한 직역투 대사와 그라나스 대신전 지명 표시를 수정했습니다.
2026-12-20 · v1.3 · 아이템·장비·마법·스킬 38종의 이름과 설명을 다듬고 잘못된 효과 설명과 용어를 수정했습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
