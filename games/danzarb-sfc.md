# SFC 용기병단 단잘브 (Ryuukihei Dan Danzarb) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/danzarb-sfc-v1.0/Danzarb_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 용기병단 단잘브 (Ryuukihei Dan Danzarb) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/) |
| 실제 파일명 | `Danzarb_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `Danzarb_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 1.03 MiB (1,084,305 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`574f4b551377e5a7fcb88b80132dc06f87b532b88278e5bd146151d5ce0e66f5`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Ryuukihei Dan Danzarubu (J).smc` | 1,048,576 bytes (1.00 MiB) | SHA-256 `44e2554e2927334a1d35298fddef8fd86f1ce4d96ea46e0ecc09c126f3b46d42` |  |

<!-- krpatch-original-files:end -->

## 사용 방법

1. 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html을 브라우저에서 엽니다.
2. 아래의 일본판을 선택하고 한글패치 적용을 누릅니다.
3. 한글판 파일 저장을 눌러 생성된 SFC 파일을 실행합니다.

적용기는 인터넷 연결 없이 작동합니다. 헤더 없는 1,048,576바이트 파일과 512바이트 복사기 헤더가 붙은 파일을 지원합니다. 별도 BPS·IPS 도구를 사용한다면 헤더 없는 원본에 둘 중 하나만 적용하세요.

원본 CRC32 `454D7DCD` · 한글판 4,194,304바이트 · CRC32 `F858BE50` · SHA-256 `3116c4ba65f8b374a7629390c0c9d7554f60201140bf0d5bf3594acc9c59b0d7`

## 변경 내역

2026-12-24 v1.0 최초 배포

- 대사와 메뉴, 아이템·기술·적 이름, 임무 제목, 인물 소개, 저장 화면, 엔딩을 한국어로 옮겼습니다.
- 타이틀의 금속판과 색감을 살려 한글 로고를 새로 그렸습니다.
- 전투 화면 아래 금속 패널의 영문·숫자와 능력치 창의 영문 약자는 원작 표기를 사용합니다.
- 글꼴은 Galmuri11입니다. 라이선스는 동봉된 Galmuri-LICENSE.txt에서 확인할 수 있습니다.

## 확인 및 문제 해결

SNES9x에서 열여섯 임무의 시작 장면, 전투, 메뉴, 저장, 엔딩 마지막 화면을 확인했고 bsnes에서 대사, 전투, 엔딩 대사를 확인했습니다. 임무와 엔딩은 디버그로 해당 구간에 진입해 확인했으며, 처음부터 끝까지 이어서 진행한 것은 아닙니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이미 한글패치가 적용된 파일에는 다시 적용할 필요가 없습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
