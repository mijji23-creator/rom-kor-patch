# FC 망량전기 마다라 (Mouryou Senki Madara) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/madara-fc-v1.1/Madara_FC_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | FC 망량전기 마다라 (Mouryou Senki Madara) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/fc-madara-mouryou-senki-madara.html) |
| 실제 파일명 | `Madara_FC_KoreanPatch_v1.1.zip` |
| 표시 이름 | `Madara_FC_한글패치_v1.1.zip` |
| 파일 크기 | 132.00 KiB (135,167 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`c5dbeb05a29d4c206dc15586df6cb8fc02f145de6e0141b7aca40c8485a3c648`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Mouryou Senki Madara (J).nes` | 524,304 bytes (512.02 KiB) | CRC32 `8CF5A006` | iNES 헤더 16바이트 포함 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 원본 NES 파일 · CRC32 8CF5A006

## 준비물과 적용 방법

일본판 망량전기 마다라 원본 NES 파일과 아래의 한글 패치 ZIP이 필요합니다. 대상 파일은 iNES 헤더를 포함해 524,304바이트이며 CRC32는 8CF5A006 입니다. 원본 파일은 ZIP에 들어 있지 않습니다.

1. 한글 패치 ZIP을 내려받아 압축을 풉니다.
2. 한글패치 적용기.html 을 크롬, 엣지, 파이어폭스 같은 브라우저로 엽니다.
3. 일본판 NES 파일을 고릅니다. NES 파일 하나만 든 ZIP을 그대로 골라도 됩니다.
4. 패치 적용 및 저장 을 누르면 한국어판 NES 파일이 저장됩니다.
5. 저장된 파일을 Mesen에서 엽니다.

적용기는 브라우저 안에서만 동작해서 인터넷 연결이 없어도 됩니다. 고른 원본 파일은 바뀌지 않고 새 파일이 따로 만들어집니다. 다른 패치 도구를 쓴다면 ZIP 안의 BPS나 IPS 파일을 일본판 원본에 적용합니다. Python 3이 있으면 python3 패치하기.py 원본.nes 출력.nes 로도 적용됩니다.

설치 없이 브라우저로 여는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1Q06aGFbg8qdWUteaWOuovkv46yL9pNae)

한글 표시를 위해 화면 줄마다 글꼴 뱅크를 바꾸는 타이밍을 Mesen 기준으로 맞췄습니다.

다른 에뮬레이터에서는 글자 윗부분이 한 줄씩 어긋나 보일 수 있습니다.

원본 CRC32가 다르다고 나오면 다른 판이거나 이미 패치한 파일일 수 있습니다.

일본판에서 만든 에뮬레이터 순간 저장(세이브 스테이트)은 한국어판과 내부 구조가 달라서 쓸 수 없습니다.

에뮬레이터 설정에서 오버스캔으로 위·아래 8줄을 자르면 깔끔하게 보입니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

확장 음원 VRC6(매퍼 26번)을 제대로 지원하는 Mesen에서 실행하는 것을 권합니다.

한글 글꼴은 Galmuri14를 바탕으로 다시 그렸으며 글꼴 이용 조건은 패치 ZIP에 들어 있습니다.
