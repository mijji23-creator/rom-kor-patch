# PS1 페르소나 2 죄 (Innocent (Sin Persona 2 Tsumi) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/persona2-tsumi-ps1-v1.2/Persona2_Tsumi_PS1_KoreanPatch_v1.2.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 페르소나 2 죄 (Innocent (Sin Persona 2 Tsumi) 한글패치 |
| 버전 | v1.2 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/ps1-2-innocent-sin-persona-2-tsumi.html) |
| 실제 파일명 | `Persona2_Tsumi_PS1_KoreanPatch_v1.2.zip` |
| 표시 이름 | `Persona2_Tsumi_PS1_한글패치_v1.2.zip` |
| 파일 크기 | 24.55 MiB (25,747,405 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`98e4f859dcb44b6631a904c67186e94fa33ceaee2a1c43b94759facc68f194f8`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).bin` | 691,328,064 bytes (659.30 MiB) | CRC32 `9293194D` | 일본판 Rev 1 SLPS-02100 |
| `Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).cue` | 114 bytes (114 B) |  | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1), 단일 트랙 BIN/CUE

## 준비물과 적용 방법

일본판 Rev 1의 BIN 파일이 필요합니다. 한 트랙으로 된 BIN/CUE 구성이고 CRC32는 9293194D입니다. 다른 판본과 이미 패치한 파일에는 적용되지 않습니다. 적용기가 파일 이름 대신 내용을 검사해서 맞지 않으면 안내 문구를 띄웁니다.

1. 아래 파일을 받아 새 폴더에 압축을 풉니다.
2. 한글패치 적용기.html 을 PC의 Chrome이나 Edge에서 엽니다.
3. 일본판 원본 BIN을 고르고 한글 패치 적용 을 누릅니다.
4. 완성된 BIN 저장 과 실행용 CUE 저장 을 눌러 같은 폴더에 저장합니다. 파일 이름은 바꾸지 않습니다.
5. 저장한 CUE를 에뮬레이터에서 엽니다.

원본 BIN을 고르고 적용을 마친 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1nlRf8f74Vufuk51ZQCXobo9rjIDOybms=s0)

적용기는 파일을 인터넷으로 보내지 않고 원본도 덮어쓰지 않습니다. 브라우저 메모리가 부족하면 다른 프로그램을 닫고 다시 시도하거나 압축 파일에 든 apply_patch.py를 쓰면 됩니다. 이 방법에는 Python 3.11 이상과 xdelta3가 따로 필요합니다.

에뮬레이터의 강제 저장 파일도 패치 전에 만든 것은 쓰지 않습니다.

## 적용이 안 될 때

판본이 맞지 않는다는 안내가 나오면 CUE가 아니라 BIN을 골랐는지, 일본판 Rev 1이 맞는지 봅니다. 압축 파일 안의 읽어주세요.txt에 원본과 결과 파일의 해시가 적혀 있습니다. 원래대로 돌아가려면 보관해 둔 일본판 CUE를 실행하면 됩니다.

번역·패치: 미지23 글꼴: Galmuri(OFL) 적용기: RomPatcher.js · Marc Robledo

패치 파일만 포함하며 원본 게임은 제공하지 않습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

이 글의 PS1 페르소나 2 죄 한글패치는 이벤트와 교섭 대사, 메뉴와 전투, 타이틀 로고와 영상 자막, 전투 음성 자막까지 한국어로 바꾼 것이고 일본판(Rev 1) BIN에 적용합니다.

## 수정 내역

2026-12-20 · v1.2 · 도시 지도에서 혼마루 공원·사카가미 빌딩 등 일부 장소 이름이 보이지 않던 문제와 AREA 지역 이름이 칸에 붙던 문제를 고쳤습니다.
2026-12-20 · v1.2 · 마야를 비롯한 동료들의 전투 시작 대사가 얼굴 그림이 있는 대사 창으로 나오도록 고치고, 빠져 있던 승리 대사 자막을 넣었습니다.
2026-12-20 · v1.2 · 벨벳 룸 페르소나 귀환 화면의 일본어 메뉴와 이고르 대사를 번역했습니다.
2026-12-20 · v1.2 · 빠진 아이템 이름을 채우고 일부 아이템·인물 표기를 통일했으며, 문장 중간에서 넘어가던 대사의 쪽 나눔을 정리했습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
