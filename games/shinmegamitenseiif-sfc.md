# SFC 진 여신전생 if... (Shin Megami Tensei if...) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/shinmegamitenseiif-sfc-v1.0/ShinMegamiTenseiIf_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 진 여신전생 if... (Shin Megami Tensei if...) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/sfc-if-if-shin-megami-tensei-if.html) |
| 실제 파일명 | `ShinMegamiTenseiIf_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `ShinMegamiTenseiIf_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 353.58 KiB (362,064 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`0165e199b93df95d3b1015903ad0bda8f06260c810a8304e60b9b1323c9eb914`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Shin Megami Tensei if... (J).smc` | 2,097,152 bytes (2.00 MiB) | CRC32 `4DD73CBA` | No-Intro 검색명: Shin Megami Tensei if... (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Shin Megami Tensei if... (Japan), 2MB 롬

일본판 롬에 덮어 씌우는 패치라서 롬은 직접 준비하셔야 합니다.

## 준비물

- 일본판 진 여신전생 if... 롬 파일 (헤더 없는 2MB, CRC32 4DD73CBA )
- 아래에서 받는 한글패치 압축 파일
- 크롬, 엣지, 파이어폭스 같은 웹 브라우저

패치 파일에는 게임 데이터가 들어 있지 않습니다. 롬은 직접 가지고 계신 것을 쓰셔야 하고, 여기서는 롬을 받는 곳을 안내하지 않습니다.

## SFC 진 여신전생 if 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 한글패치 적용기.html 을 브라우저로 엽니다.
3. 일본판 롬 파일을 고르고 적용 버튼을 누릅니다. 앞에 512바이트 헤더가 붙은 .smc 파일이어도 적용기가 알아서 떼고 적용합니다.
4. 만들어진 한글판 롬(4MB)을 저장해서 에뮬레이터로 엽니다.

적용기는 브라우저 안에서만 돌아가서 인터넷이 끊겨 있어도 됩니다. 고른 원본 파일은 바뀌지 않고 새 파일이 따로 만들어집니다. 다른 패치 도구를 쓰신다면 ZIP 안의 BPS 파일을 헤더 없는 원본에 적용하시면 됩니다.

설치 없이 브라우저로 여는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1rtvScYxD3aEBfSmWHmZBIHabNrraktFa)

## 패치가 안 될 때

원본이 다르다고 나올 때 일본판 Rev 0 원본(헤더를 뗀 CRC32 4DD73CBA )에만 맞습니다. 다른 판이나 이미 다른 패치를 씌운 롬이면 적용되지 않습니다.

화면이 하얗거나 멈출 때 한글 글꼴과 문장을 넣느라 롬이 4MB로 늘어납니다. 4MB 롬을 읽지 못하는 오래된 에뮬레이터라면 Mesen이나 snes9x 최신판을 써 주십시오.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
