# SFC 레너스 2 ~봉인의 사도~ (Lennus II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/lennus2-sfc-v1.2/Lennus2_SFC_KoreanPatch_v1.2.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 레너스 2 ~봉인의 사도~ (Lennus II) 한글패치 |
| 버전 | v1.2 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-lennus-2-fuuin-no-shito-korean-patch.html) |
| 실제 파일명 | `Lennus2_SFC_KoreanPatch_v1.2.zip` |
| 표시 이름 | `Lennus2_SFC_한글패치_v1.2.zip` |
| 파일 크기 | 651.47 KiB (667,103 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`c968889687cbde1d6b45b81b9c3b309341f810d032e7ebe909f78d17fc1ed010`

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

### 수정 사항

- 도입부 한글의 획이 붙어 보이던 효과를 조정하고, 흰 배경에서도 또렷하게 읽히도록 대비를 보완했습니다.
- 보물상자 아이템 이름의 한글 변환과 이름 안 띄어쓰기를 수정했습니다.
- 장비 해제 확인창의 빈 장비 칸에도 한글 부위명을 다시 표시합니다.

기존 일반 세이브는 보관하고 새 패치본에서 불러오십시오. 오류가 난 강제 저장 상태 대신 일반 세이브를 사용해 주십시오.

도입부 파도 배경의 한글 표시

흰 배경에서 획과 간격을 확인한 도입부 화면

- 패치 대상 | 일본판 Lennus II 롬 (헤더 없는 롬·헤더 있는 롬용 패치가 모두 들어 있음)

## 준비물

- 일본판 레너스 II 롬 파일 (헤더 없는 4MB, CRC32 C68BE22A )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 올리거나 받는 곳을 안내하지 않습니다.

## SFC 레너스 2 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기를 봅니다. 4,194,304바이트면 헤더 없는 롬이고, 4,194,816바이트면 앞에 512바이트 헤더가 붙은 롬입니다.
3. 헤더 없는 롬에는 Lennus2_SFC_한글.bps 를, 헤더 있는 롬에는 Lennus2_SFC_한글_헤더있는롬용.ips 를 적용합니다. 헤더 있는 롬에 Lennus2_SFC_한글.bps 를 그대로 적용하면 내용이 512바이트 밀려서 검은 화면만 나옵니다.
4. 한글 글꼴과 대사를 넣느라 패치한 롬은 6MB가 됩니다.

RetroArch처럼 자동 패치를 지원하는 에뮬레이터라면 롬을 고치지 않아도 됩니다. 롬과 같은 폴더에 롬과 같은 이름으로 패치 파일을 두면 됩니다. Lennus2.sfc 옆에 Lennus2.bps 를 두는 식입니다.

Lennus2_SFC_한글.bps, Lennus2_SFC_한글.ips, Lennus2_SFC_한글_헤더있는롬용.ips, 읽어주세요.txt, 글꼴 라이선스

패치한 롬은 6MB입니다. ZSNES처럼 오래된 에뮬레이터는 이 크기의 롬을 못 읽을 수 있습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 정해진 롬에만 맞습니다. 헤더 없는 롬은 CRC32가 C68BE22A 여야 합니다. 헤더가 붙은 롬은 덤프마다 헤더 내용이 달라서 파일 전체 CRC32가 제각각입니다. 헤더를 뺀 부분이 C68BE22A 면 맞는 원본이니 헤더 있는 롬용 IPS를 쓰시면 됩니다. Rom Patcher JS는 헤더를 저절로 떼 주지 않습니다. 이 도구로 BPS를 쓰려면 Remove SNES copier header 를 체크한 뒤 적용해야 하고, 원본이 다르다는 빨간 표시가 남은 채로 적용하면 파일은 만들어져도 검은 화면이 나옵니다.

예전 저장 파일 원판에서 만든 저장 파일은 이름이 일본어 코드로 남아 있어서 한글 롬에서 새로 시작하시는 것을 권합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
