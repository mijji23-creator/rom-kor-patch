# SFC 울티마 공룡제국 (Ultima: The Savage Empire) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/ultimakyouryuuteikoku-sfc-v1.0/UltimaKyouryuuTeikoku_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 울티마 공룡제국 (Ultima: The Savage Empire) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://www.hanretro.com/) |
| 실제 파일명 | `UltimaKyouryuuTeikoku_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `UltimaKyouryuuTeikoku_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 915.89 KiB (937,874 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`6d46e1927d287ca5b936b1477282f7b196d8431579786de9e3d4f571541cbb3b`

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

원본 CRC32 `DDDB20AD` · 한글판 4,194,304바이트 · CRC32 `C4331942` · SHA-256 `9f9b67049ce7eacfa00dd91180e46dbf85c523988f3ce619056c1af5a80361ff`

## 변경 내역

2026-12-29 v1.0 수정본

- 인타냐와 래프킨의 첫 대화를 비롯해 인물별 말투, 조사, 어색한 문장과 줄바꿈을 다듬었습니다.
- 대화의 단어 사이 공백을 8픽셀에서 4픽셀로, 선택지 사이 간격을 16픽셀에서 8픽셀로 줄였습니다.
- 짧은 선택지 목록은 두 열로 정렬했습니다. 래프킨과 이야기할 때는 ‘지미는?’, ‘아이엘라는?’, ‘이름은?’, ‘직업은?’, ‘부족은?’, ‘대화 종료’가 각각 독립된 항목으로 표시됩니다.
- 주술창에서 L과 R을 같은 열에 맞췄습니다.
- 상점의 가격과 수량 표기를 좁히고 ‘100개에 팔겠소!’ 같은 매입·판매·교환 문구를 한 줄에 표시했습니다.

2026-12-26 v1.0 최초 배포

- 대화와 선택지, 스토리, 아이템·주술·부족·인물 이름, 상점, 저장 화면, 엔딩 대화를 한국어로 옮겼습니다.
- 타이틀 배경과 Ultima 로고는 그대로 두고 공룡제국 글자를 같은 색감으로 새로 그렸습니다.
- 돌무늬 창에서 글자가 잘 보이도록 검은 그림자를 넣었습니다.
- 회사 표시와 제작진 자막, 상태창의 EXP·LEVEL은 원작의 영문 표기입니다.
- 글꼴은 Galmuri14입니다. 라이선스는 동봉된 Galmuri-LICENSE.txt에서 확인할 수 있습니다.

## 확인 및 문제 해결

수정본은 SNES9x에서 첫 대화와 주술창, 상인 3명의 거래 화면을, bsnes에서 새 게임의 첫 대화를 확인했습니다.

최초 배포본은 SNES9x에서 타이틀, 대화, 상점, 아이템, 전투, 저장과 이어서 하기, 뗏목, 주술, 엔딩 마지막 화면을 확인했고 bsnes에서 첫 대화와 상태창을 확인했습니다. 전투와 엔딩 등은 디버그로 해당 구간에 진입해 확인했으며, 처음부터 끝까지 이어서 진행한 것은 아닙니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이전 v1.0을 사용했다면 일본판 원본에 이번 패치를 새로 적용하세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.

## 적용 화면

![적용기 화면](https://lh3.googleusercontent.com/d/1mdloxZQiMPxnu5PdWejryR1TlC4VOUuq)
