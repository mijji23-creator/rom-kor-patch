# SFC 마이트 앤 매직 2 (Might and Magic II) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/mightandmagic2-sfc-v1.0/MightAndMagic2_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 마이트 앤 매직 2 (Might and Magic II) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/) |
| 실제 파일명 | `MightAndMagic2_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `MightAndMagic2_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 208.65 KiB (213,654 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`4bf380ba7e67da74b1e76182f72b3711fbf93fe3dacf87ff724c3d429f27fc4d`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Might and Magic II - Gates to Another World (J).smc` | 1,048,576 bytes (1.00 MiB) | SHA-256 `8d63d6ac3bbe8e7a63080fb4a26a51af71de874f7d372e90d912ff5a4893274b` |  |

<!-- krpatch-original-files:end -->

## 사용 방법

1. 내려받은 ZIP의 압축을 풀고 한글패치 적용기.html을 브라우저에서 엽니다.
2. 아래의 일본판을 선택하고 한글패치 적용을 누릅니다.
3. 한글판 파일 저장을 눌러 생성된 SFC 파일을 실행합니다.

적용기는 인터넷 연결 없이 작동합니다. 헤더 없는 1,048,576바이트 파일과 512바이트 복사기 헤더가 붙은 파일을 지원합니다. 별도 BPS·IPS 도구를 사용한다면 헤더 없는 원본에 둘 중 하나만 적용하세요.

원본 CRC32 `E60EB6C0` · 한글판 2,097,152바이트 · CRC32 `F2667D02` · SHA-256 `87b204ebe5f193c75c0a0c584baa87cff9addb074a2cd9c3f5152d63864da4d6`

## 변경 내역

2026-12-26 v1.0 최초 배포

- 대사와 안내문, 메뉴, 지명, 아이템·주문·몬스터 이름, 전투 메시지, 엔딩을 한국어로 옮겼습니다.
- 타이틀 로고를 원작의 금색 질감으로 새로 그렸습니다.
- 이름 입력은 영문 대문자·소문자·숫자·기호를 사용합니다.
- 제작진 이름과 HP, SP, LV, OK 같은 약어는 원작 표기를 사용합니다.
- 글꼴은 Galmuri입니다. 라이선스는 동봉된 파일에서 확인할 수 있습니다.

## 확인 및 문제 해결

SNES9x에서 마을 시설, 저장과 이어하기, 동료 교체, 아이템·주문·상태 화면, 야외와 동굴, 전투, 마지막 결전과 엔딩, 제작진 소개 마지막 화면을 확인했고 bsnes에서 타이틀과 첫 마을을 확인했습니다. 각 장면은 디버그로 진입해 확인했으며, 처음부터 끝까지 이어서 진행한 것은 아닙니다.

원본이 일치하지 않는다는 안내가 뜨면 압축을 풀고 위의 원본 크기와 CRC32를 확인하세요. 이미 한글패치가 적용된 파일에는 다시 적용할 필요가 없습니다.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
