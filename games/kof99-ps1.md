# PS1 더 킹 오브 파이터즈 '99 (The King of Fighters '99) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/kof99-ps1-v1.0/KOF99_PS1_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS1 더 킹 오브 파이터즈 '99 (The King of Fighters '99) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/ps1-99-king-of-fighters-99.html) |
| 실제 파일명 | `KOF99_PS1_KoreanPatch_v1.0.zip` |
| 표시 이름 | `KOF99_PS1_한글패치_v1.0.zip` |
| 파일 크기 | 164.93 KiB (168,888 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`5580c6b099a66ad73fb56615dabbcc601416cd9637051054b1c28776bcc5910d`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `King of Fighters '99, The (Japan) (Track 1).bin` | 248,928,624 bytes (237.40 MiB) | CRC32 `B1904AA4` | 데이터 트랙 |
| `King of Fighters '99, The (Japan) (Track 2).bin` | 32,104,800 bytes (30.62 MiB) | CRC32 `9B94EA54` | 원본 오디오 트랙 보존 |
| `King of Fighters '99, The (Japan).cue` | 236 bytes (236 B) | CRC32 `4E3CEFAF` | 디스크 구성 정보 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 SLPM-86462

BIN으로 풀어 둔 경우 두 파일을 한꺼번에 선택합니다.

- 한글패치 적용기.html 을 브라우저로 엽니다.

- 일본판 원본 ZIP 또는 두 BIN을 선택하고 한글패치 적용 을 누릅니다.

- 패치 결과 ZIP 저장 을 누릅니다. 저장한 결과 ZIP에서 두 BIN과 CUE를 같은 폴더에 풉니다.

- 에뮬레이터에서 결과 CUE를 엽니다.

적용기가 원본의 종류를 확인하고 해당 일본판에만 패치를 적용합니다.

한글패치 적용기 화면

![안내 화면](https://lh3.googleusercontent.com/d/1k_4PyCvkA9UmTzJZJnIWyk2QDRQ7exaV)

적용기는 두 트랙의 해시를 확인합니다.

진행 중 문제가 생기면 어느 팀으로 어떤 화면에서 발생했는지와 사용한 에뮬레이터를 함께 알려 주시면 같은 지점에서 재현하는 데 도움이 됩니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 추가 적용 안내

원본을 고르라는 안내가 나오면 이미 패치한 결과나 다른 지역판을 선택했는지 확인하십시오.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

원본이 ZIP이라면 안에 Track 1과 Track 2가 모두 들어 있는지 확인합니다. Track 1은 게임 데이터이고 Track 2는 CD 오디오이므로 서로 다른 판본에서 가져온 트랙을 섞으면 적용할 수 없습니다.

한글패치 ZIP을 새 폴더에 풉니다.

확인과 적용, 저장까지 브라우저 안에서 진행합니다.

일본판 Track 1의 CRC32는 B1904AA4 , Track 2의 CRC32는 9B94EA54 입니다.

두 BIN과 CUE를 함께 두면 데이터 트랙과 오디오 트랙을 모두 읽습니다. BIN만 열어서 음악이 나오지 않는다면 CUE로 실행합니다.
