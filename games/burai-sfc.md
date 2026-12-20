# SFC 브라이 팔옥의 용사전설 (Burai) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/burai-sfc-v1.0/Burai_SFC_KoreanPatch_v1.0.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | SFC 브라이 팔옥의 용사전설 (Burai) 한글패치 |
| 버전 | v1.0 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/sfc-burai-burai.html) |
| 실제 파일명 | `Burai_SFC_KoreanPatch_v1.0.zip` |
| 표시 이름 | `Burai_SFC_한글패치_v1.0.zip` |
| 파일 크기 | 275.57 KiB (282,187 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`5e410b8a124a5935291c5585c34b19c097c811d366c1b50178af1e370f0dd597`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Burai - Hachigyoku no Yuushi Densetsu (J).smc` | 1,048,576 bytes (1.00 MiB) | CRC32 `8005054D` | No-Intro 검색명: Burai - Hachigyoku no Yuushi Densetsu (Japan).sfc. |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 SHVC-BI, 1,048,576바이트, CRC32 8005054D

마신 다르의 부활을 막기 위해 여덟 개의 구슬을 지닌 용사들이 모이는 이야기이며, 적용하려면 본인이 가진 일본판 슈퍼패미컴 롬 파일이 있어야 합니다.

## 패치 적용

일본판 롬 파일을 준비합니다. 헤더 없는 파일 기준 크기는 1,048,576바이트, CRC32는 8005054D 입니다. 앞에 512바이트 복사기 헤더가 붙은 파일도 적용기가 알아서 떼어 냅니다.

1. 한글 패치 ZIP을 새 폴더에 풉니다.
2. Chrome이나 Edge에서 한글패치 적용기.html 을 엽니다.
3. 일본판 롬 파일을 고르고 한글패치 적용 을 누릅니다.
4. 한글판 파일 저장 을 눌러 저장한 .sfc 파일을 에뮬레이터에서 실행합니다.

오프라인 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1gXmQKk-WvW239B2vZ4x2x1T9JtXRQ-w_)

파일은 내 PC 안에서만 처리되고 인터넷에 올라가지 않습니다. 다른 도구를 쓰고 싶다면 같이 들어 있는 BPS나 IPS 파일을 헤더 없는 일본판에 적용하면 됩니다.

한글판은 글꼴과 대사를 넣느라 롬 크기가 2MB로 늘어납니다. 세이브 데이터(.srm) 구조는 바꾸지 않았으므로 일본판으로 하던 세이브 파일 이름을 한글판 파일 이름에 맞춰 바꾸면 이어서 할 수 있습니다.

## 적용이 안 될 때

대상 원본과 일치하지 않는다고 나오면 롬 파일의 CRC32를 확인합니다. 이미 다른 패치를 씌운 파일이나 압축 파일 그대로는 적용되지 않으니, ZIP은 먼저 풀고 .sfc나 .smc 파일을 고릅니다. 이미 한글패치가 적용된 파일이라고 나오면 그 파일을 그대로 실행하면 됩니다.

번역이나 화면 문제를 알려 주실 때는 몇 장인지와 장소, 문제가 나오기 직전에 한 조작을 같이 적어 주시면 같은 장면을 찾기 쉽습니다.

배포 파일에는 패치와 적용기만 들어 있습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
