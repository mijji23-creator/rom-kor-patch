# SFC 리틀 마스터 ~무지개색의 마석~ (Little Master) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/littlemaster-sfc-v1.0/LittleMaster_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 리틀 마스터 ~무지개색의 마석~ (Little Master) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/sfc-little-master.html) |
| 실제 파일명 | `LittleMaster_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `LittleMaster_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 1003.86 KiB (1,027,956 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`6d07eb19ea3705e2ecd9e0f4d3e8be26663c8e546b5443c5bce15a62ac8e0cbe`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Little Master - Nijiiro no Maseki (J).smc` | 2,097,152 bytes (2.00 MiB) | CRC32 `B916334C` | No-Intro 검색명: Little Master - Nijiiro no Maseki (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 Little Master - Nijiiro no Maseki (Japan), 2,097,152바이트, CRC32 B916334C

파일 선택 화면

![안내 화면](https://lh3.googleusercontent.com/d/1dug1mKYT_qvs2ufnzJgElZXyQDl-NUmD)

일본판 원본 파일이 필요합니다. 영어 패치를 적용한 파일에는 맞지 않습니다.

- 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html 을 브라우저로 엽니다.

- 원본 파일 선택 에서 일본판 .sfc 또는 .smc 파일을 고릅니다.

- 한글패치 적용 을 누릅니다.

- 적용이 끝났다는 글이 나오면 한글판 파일 저장 을 누르고, 저장한 파일을 에뮬레이터에서 엽니다.

원본 파일은 어디로도 전송되지 않고 브라우저 안에서만 처리됩니다. 앞에 512바이트 헤더가 붙은 파일은 적용기가 알아서 떼어 냅니다.

적용기 화면

![안내 화면](https://lh3.googleusercontent.com/d/1prUU4xGpZyPV_vB5unBLVLDAH1WMRuqZ)

Snes9x에서 오프닝과 파일 선택, 시나리오 소개, 전투와 레벨업, 상점·병원·합체, 퀴즈와 시소, 일곱 마석 배치, 패배 처리, 엔딩 대사와 제작진 명단의 THE END 화면까지 확인했습니다.

일본판으로 만든 저장 파일은 그대로 이어서 쓸 수 있지만, 에뮬레이터 상태 저장은 일본판 화면을 함께 불러오므로 쓰지 않는 편이 좋습니다.

## 패치가 안 될 때

대상 원본과 일치하지 않는다고 나올 때 영어 패치를 씌운 파일이나 다른 덤프일 때 나오는 글입니다. 파일 크기가 2,097,152바이트(헤더 포함 시 2,097,664바이트)이고 CRC32가 B916334C인지 확인해 주십시오. ZIP으로 묶인 원본은 먼저 압축을 풀어야 합니다.

적용기를 쓰지 않을 때 ZIP에 BPS와 IPS 파일이 함께 들어 있습니다. 헤더 없는 원본에 둘 중 하나만 적용하면 됩니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
