# PS2 메탈 사가 ~모래먼지의 사슬~ (Metal Saga) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/metalsaga-sajinnokusari-ps2-v1.1/MetalSaga_SajinNoKusari_PS2_KoreanPatch_v1.1.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PS2 메탈 사가 ~모래먼지의 사슬~ (Metal Saga) 한글패치 |
| 버전 | v1.1 |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/10/ps2-metal-saga-sajin-no-kusari-korean.html) |
| 실제 파일명 | `MetalSaga_SajinNoKusari_PS2_KoreanPatch_v1.1.zip` |
| 표시 이름 | `MetalSaga_SajinNoKusari_PS2_한글패치_v1.1.zip` |
| 파일 크기 | 2.49 MiB (2,608,421 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`17c24b972f923ee4d1d37bfc128bc80cbe101df70b912467ee67f95f3d943996`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Metal Saga Sajin no Kusari.iso` | 3,777,003,520 bytes (3.52 GiB) | MD5 `cfff8f1f20e1a84a1a0e51aba5acea7b` | 일본판 ISO |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 디스크 이미지 (SLPM-65868)

배포 파일은 xdelta 패치뿐이고 디스크 이미지는 들어 있지 않습니다.

- 메뉴, 스테이터스·장비 화면, 아이템과 특기 설명, 상점·술집·여관·세이브 화면

## 준비물

- 일본판 메탈 사가 ~모래먼지의 사슬~ 디스크 이미지 (.iso, SLPM-65868)
- 이미지 크기 3,777,003,520바이트, CRC32 9AB88038
- 아래에서 받는 한글패치 압축 파일
- 패치 프로그램: Delta Patcher, xdelta UI 같은 xdelta 패처
- 에뮬레이터: PCSX2 권장

패치 파일에는 게임 데이터가 들어 있지 않습니다. 디스크 이미지는 직접 가지고 계신 디스크에서 만든 것을 쓰셔야 하고, 여기서는 이미지를 올리거나 받는 곳을 안내하지 않습니다.

## PS2 메탈사가 한글패치 적용 방법

1. 아래 버튼으로 압축 파일을 받아서 풉니다.
2. 패처에서 원본 ISO와 압축 파일 안의 .xdelta 파일을 고르고 적용합니다.
3. 만들어진 ISO를 PCSX2에서 실행합니다. 크기는 원본과 같은 약 3.8GB라서 출력 폴더에 그만큼 빈 공간이 필요합니다.

명령줄을 쓰신다면 xdelta3 -d -s 원본.iso 패치파일.xdelta "Metal Saga KR.iso" 로도 됩니다. 결과 ISO의 CRC32는 압축 파일 안의 읽어주세요.txt에 적어 두었습니다.

xdelta 패치 파일, 읽어주세요.txt, 글꼴 라이선스

![안내 화면](https://lh3.googleusercontent.com/d/1Nn8oHTd5mlN5lzZh7ZlFzYcEpdraoO_H)

헌터 오피스의 메모리 센터에서 하는 세이브 화면입니다.

메모리 카드 확인부터 세이브 완료, 덮어쓰기까지 안내 문구가 한글로 나옵니다.

- PCSX2에서 새 게임부터 오프닝, 정크야드 마을(상점·술집·여관·트렁크 룸·차고·헌터 오피스·메모리 센터 세이브), 필드 메뉴 전체, BS 컨트롤러와 도움말, 술집 미니게임, 정크 산에서 첫 차량 버기를 얻는 장면, 전차 스테이터스·장비·승하차, 월드맵 이동과 인간·전차 전투까지 확인했습니다. 나머지 대사는 한 줄 길이와 제어 코드를 자동으로 검사했습니다.

- Play! 에뮬레이터에서는 상태 화면 등 일부 화면이 검게 나옵니다. PCSX2로 하시는 것을 권합니다.

- 메모리 카드 세이브 제목은 영문으로 나옵니다. PS2 본체의 메모리 카드 화면이 한글을 표시하지 못하기 때문입니다.

## 패치가 안 될 때

원본이 다르다고 나올 때 이 패치는 일본판 이미지에만 맞습니다. 크기와 CRC32가 위 준비물과 같은지 먼저 봐 주십시오. 다른 프로그램으로 줄이거나 바꾼 이미지에는 적용되지 않습니다.

글자가 깨져 보일 때 패치하지 않은 이미지에서 만든 세이브 상태(스테이트)를 불러오면 한글이 깨지거나 일본어가 섞여 나옵니다. 메모리 카드 세이브는 그대로 써도 되니, 스테이트는 한글 이미지에서 새로 만들어 주십시오.

배포 ZIP의 동봉 설명서도 확인해 주세요.

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.


## 추가 적용 안내

타이틀의 INSTALL(HDD 설치) 메뉴는 쓰지 마십시오.
