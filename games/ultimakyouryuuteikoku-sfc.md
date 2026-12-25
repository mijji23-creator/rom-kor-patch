# SFC 울티마 공룡제국 (Ultima: The Savage Empire) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/ultimakyouryuuteikoku-sfc-v1.0/UltimaKyouryuuTeikoku_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 울티마 공룡제국 (Ultima: The Savage Empire) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/) |
| 실제 파일명 | `UltimaKyouryuuTeikoku_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `UltimaKyouryuuTeikoku_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 409.05 KiB (418,872 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`4ed2d1e6175895d60ee594b4a40706bb7803c76c7c0f1f0ad879f73027e31b89`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Ultima - Kyouryuu Teikoku (J).smc` | 1,572,864 bytes (1.50 MiB) | SHA-256 `cea2d5912f4167f115788abdd6bec4b5306bb202a52a1c681496e11cc6278eed` |  |

<!-- krpatch-original-files:end -->

## 사용 방법

1. 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html을 브라우저에서 엽니다.
2. 아래의 일본판을 선택하고 한글패치 적용을 누릅니다.
3. 한글판 파일 저장을 눌러 생성된 SFC 파일을 실행합니다.

적용기는 인터넷 연결 없이 작동합니다. 헤더 없는 1,572,864바이트 파일과 512바이트 복사기 헤더가 붙은 파일을 지원합니다. 별도 BPS·IPS 도구를 사용한다면 헤더 없는 원본에 둘 중 하나만 적용하세요.

원본 CRC32 `DDDB20AD` · 한글판 4,194,304바이트 · CRC32 `E4E0B745` · SHA-256 `127b1ebd2f38fef30d365b99daf31ae7654ae22319c22b6830c7a9caa1374cf0`

## 변경 내역

2026-12-26 v1.0 최초 배포

- 대화와 선택지, 스토리, 아이템·주술·부족·인물 이름, 상점, 저장 화면, 엔딩 대화를 한국어로 옮겼습니다.
- 타이틀 배경과 Ultima 로고는 그대로 두고 공룡제국 글자를 같은 색감으로 새로 그렸습니다.
- 돌무늬 창에서 글자가 잘 보이도록 검은 그림자를 넣었습니다.
- 회사 표시와 제작진 자막, 상태창의 EXP·LEVEL은 원작의 영문 표기입니다.
- 글꼴은 Galmuri14입니다. 라이선스는 동봉된 Galmuri-LICENSE.txt에서 확인할 수 있습니다.

## 확인 및 문제 해결

SNES9x에서 타이틀, 대화, 상점, 아이템, 전투, 저장과 이어서 하기, 뗏목, 주술, 엔딩 마지막 화면을 확인했고 bsnes에서 첫 대화와 상태창을 확인했습니다. 전투와 엔딩 등은 디버그로 해당 구간에 진입해 확인했으며, 처음부터 끝까지 이어서 진행한 것은 아닙니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이미 한글패치가 적용된 파일에는 다시 적용할 필요가 없습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
