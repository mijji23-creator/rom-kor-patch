# SFC 레너스 2 ~봉인의 사도~ (Lennus II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/lennus2-sfc-v1.3/Lennus2_SFC_KoreanPatch_v1.3.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 레너스 2 ~봉인의 사도~ (Lennus II) 한글패치 |
| 버전 | v1.3 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-lennus-2-fuuin-no-shito-korean-patch.html) |
| 실제 파일명 | `Lennus2_SFC_KoreanPatch_v1.3.zip` |
| 표시 이름 | `Lennus2_SFC_한글패치_v1.3.zip` |
| 파일 크기 | 656.63 KiB (672,393 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`9b21aded1a8ebdbbc3e41d8a1abb855d6e577ab94176184b7f3dd53c311cea5a`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Lennus II - Fuuin no Shito (Japan).sfc` | 4,194,304 bytes (4.00 MiB) | CRC32 `C68BE22A` | 실제 작업 파일명: lennus2.sfc. 작업 파일명. CRC32 9522DC9E 배드덤프 제외. |

<!-- krpatch-original-files:end -->

## 패치 안내

일본판 레너스 II ~봉인의 사도~의 대사, 메뉴, 전투, 상점, 이름과 설명을 한글로 바꾸는 패치입니다.

## 준비물

- 일본판 Lennus II 롬 (헤더 없는 4,194,304바이트, CRC32 C68BE22A). 512바이트 헤더가 붙은 롬도 전용 IPS로 적용할 수 있습니다.
- Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

## 적용 방법

1. ZIP의 압축을 풉니다.
2. 헤더 없는 롬에는 `Lennus2_SFC_한글.bps`(또는 `.ips`), 헤더가 붙은 롬에는 `Lennus2_SFC_한글_헤더있는롬용.ips`를 적용합니다.
3. 결과 롬은 6,291,456바이트이고 CRC32는 0588D6F5입니다. 6MB ExHiROM을 지원하는 에뮬레이터에서 실행합니다.

기존 한글판의 일반 세이브(.srm)는 그대로 이어서 쓸 수 있습니다. 강제 저장 상태 대신 일반 세이브를 불러오십시오.

## 수정 내역

2026-12-26 · v1.3 · 전투 중 뜨는 능력 상승·하락, 보조 해제, 정지, 최대 HP 상승 문구가 일본어로 나오던 것을 한글로 바꿨습니다.
2026-12-26 · v1.3 · 정령 속성 표시의 한자를 한글(땅·천·물·불·허·풍·쇠·빛)로 바꿨습니다.
2026-12-26 · v1.3 · 비졸드의 둥지 문에서 누른 버튼 색이 한자로 나오던 것을 한글로 바꿨습니다.
2026-12-26 · v1.3 · 정령 교환소와 보틀 화면의 숫자 자리를 바로잡았습니다.
2026-12-26 · v1.3 · 바르간의 금고 번호 대사를 위·아래·왼쪽·오른쪽으로 알아보기 쉽게 고쳤습니다.
2026-12-26 · v1.3 · 같은 물건과 장소가 대사와 메뉴에서 다르게 나오던 이름을 하나로 맞췄습니다.
2026-12-26 · v1.3 · 어색하거나 뜻이 어긋난 대사와 설명 190여 곳을 다듬었습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
