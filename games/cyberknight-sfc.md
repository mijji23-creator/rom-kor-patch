# SFC 사이버 나이트 (Cyber Knight) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/cyberknight-sfc-v1.0/CyberKnight_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 사이버 나이트 (Cyber Knight) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/sfc-cyber-knight-korean-patch.html) |
| 실제 파일명 | `CyberKnight_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `CyberKnight_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 178.45 KiB (182,731 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`714f14f661230b10b989576aff5edc2449e22da25cc7ed97435e6e7729e283a1`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Cyber Knight (Japan).sfc` | 1,048,576 bytes (1.00 MiB) | CRC32 `64034B07` | 실제 작업 파일명: ck.sfc. 작업 파일명. 최초 원본 사이버 나이츠1(J).smc는 512바이트 헤더 포함. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Cyber Knight 롬 (헤더 없는 롬·헤더 있는 롬용 패치가 모두 들어 있음)

엔진이 부서져 도망칠 수 없게 되자 사령관은 위험을 알고도 점프 드라이브를 씁니다.

## 준비물

- 일본판 사이버 나이트 롬 파일 (헤더 없는 1MB, CRC32 64034B07 )
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Floating IPS(Flips) 또는 웹에서 쓰는 Rom Patcher JS

압축 파일 안에는 패치만 들어 있습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 롬을 구하는 곳은 여기서 다루지 않습니다.

## SFC 사이버 나이트 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 롬 크기를 봅니다. 1,048,576바이트면 헤더 없는 롬이고, 1,049,088바이트면 앞에 512바이트 헤더가 붙은 롬입니다.
3. 헤더 없는 롬에는 CyberKnight_SFC_한글.bps 를, 헤더 있는 롬에는 CyberKnight_SFC_한글_헤더있는롬용.ips 를 적용합니다. 헤더 있는 롬에 CyberKnight_SFC_한글.bps 를 그대로 적용하면 내용이 512바이트 밀려서 검은 화면만 나옵니다.
4. 한글 글꼴과 대사를 넣느라 패치한 롬은 2MB가 됩니다.

RetroArch처럼 자동 패치를 지원하는 에뮬레이터라면 롬을 고치지 않아도 됩니다. 롬과 같은 폴더에 같은 이름으로 패치 파일을 두면 됩니다. CyberKnight.sfc 옆에 CyberKnight.bps 를 두는 식입니다.

CyberKnight_SFC_한글.bps, CyberKnight_SFC_한글.ips, CyberKnight_SFC_한글_헤더있는롬용.ips, 읽어주세요.txt, 글꼴 라이선스

패치한 롬은 2MB입니다. 아주 오래된 에뮬레이터는 이 크기를 못 읽을 수 있습니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 BPS 파일은 정해진 롬에만 맞습니다. 헤더 없는 롬은 CRC32가 64034B07 여야 합니다. 헤더가 붙은 롬은 덤프마다 헤더 내용이 달라서 파일 전체 CRC32가 제각각입니다. 헤더를 뺀 부분이 64034B07 면 맞는 원본이니 헤더 있는 롬용 IPS를 쓰시면 됩니다. Rom Patcher JS는 헤더를 저절로 떼 주지 않습니다. 이 도구로 BPS를 쓰려면 Remove SNES copier header 를 체크한 뒤 적용해야 하고, 원본이 다르다는 빨간 표시가 남은 채로 적용하면 파일은 만들어져도 검은 화면이 나옵니다.

예전 저장 파일 원판에서 만든 저장 파일은 이름이 깨져 보입니다. 한글 롬에서 새로 시작하시는 것을 권합니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
