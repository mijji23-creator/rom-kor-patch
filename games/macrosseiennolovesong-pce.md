# PCE 초시공요새 마크로스 영원의 러브송 (Choujikuu Yousai Macross Eien no Love Song) 한글패치

<!-- krpatch-release-info:start -->

## 배포 자료

**[📥 한글 패치 ZIP 내려받기](https://github.com/mijji23-creator/rom-kor-patch/releases/download/macrosseiennolovesong-pce-final/MacrossEienNoLoveSong_PCE_KoreanPatch_Final.zip)**

| 항목 | 내용 |
| --- | --- |
| 게임 | PCE 초시공요새 마크로스 영원의 러브송 (Choujikuu Yousai Macross Eien no Love Song) 한글패치 |
| 버전 | Final |
| 제작·번역 | 미지23 |
| 게임 소개 | [블로그 글 보기](https://rom-kor-patch.blogspot.com/2026/12/pce-choujikuu-yousai-macross-eien-no.html) |
| 실제 파일명 | `MacrossEienNoLoveSong_PCE_KoreanPatch_Final.zip` |
| 표시 이름 | `MacrossEienNoLoveSong_PCE_한글패치_Final.zip` |
| 파일 크기 | 202.09 KiB (206,942 bytes) |

<details>
<summary>파일 무결성 확인 · SHA-256</summary>

`39c8d7327ee73e4b9c5ba658220938a1ef900ba1be0a1f1df3e9e6797a4e7284`

</details>

<!-- krpatch-release-info:end -->

<!-- krpatch-original-files:start -->

## 지원 원본 파일

패치 제작에 사용했거나 지원을 확인한 기준 파일입니다. 이름과 크기, 기재된 체크섬을 대조해 판본을 확인하십시오.

| 파일 이름 | 정확한 크기 | 원본 식별 정보 | 비고 |
| --- | ---: | --- | --- |
| `Choujikuu_Yousai_Macross-Eien_no_Love_Song_JAP.bin` | 593,289,120 bytes (565.80 MiB) |  | 일본판 단일 BIN. 원본 데이터 트랙2의 CRC32 1EEEAB6F, 2048바이트 섹터 기반 파일 |
| `Choujikuu_Yousai_Macross-Eien_no_Love_Song_JAP.cue` | 1,904 bytes (1.86 KiB) |  | 디스크 구성 정보 |
| 트랙별 BIN을 하나로 합친 BIN | 594,884,304 bytes (567.33 MiB) | 데이터 트랙2 CRC32 `1EEEAB6F` | 2번·3번 트랙 앞 빈 구간(5초)이 포함된 이미지. 파일 이름은 무관 |
| 데이터 트랙이 2352바이트 형식인 단일 BIN | 594,002,304 bytes (566.48 MiB) | 데이터 트랙2 CRC32 `1EEEAB6F` | 파일 이름은 무관 |

<!-- krpatch-original-files:end -->

## 패치 안내

- 패치 대상 | 일본판 단일 BIN/CUE (데이터 트랙 CRC32 1EEEAB6F)

미션 브리핑과 전투 중 대사, 메뉴, 타이틀 로고에 더해 음성으로만 나오던 오프닝·미션 영상·엔딩에도 한국어 자막을 넣었고, 일본판 원본 BIN에 적용기로 덮어 씁니다.

## 준비물과 적용 방법

일본판 초시공요새 마크로스 영원의 러브송 BIN/CUE가 필요합니다. 하나의 BIN으로 된 이미지에 적용하며, 데이터 트랙이 2048바이트로 저장된 형식과 표준 2352바이트 형식을 모두 알아서 구분합니다. 트랙이 여러 파일로 나뉜 이미지는 CDMage 등으로 하나의 BIN으로 합친 뒤 사용합니다. 합친 BIN은 594,884,304바이트이며 그대로 적용됩니다. SUPER CD-ROM² 게임을 실행할 수 있는 환경이 필요합니다.

1. 아래 파일을 받아 새 폴더에 압축을 풉니다.
2. 한글패치 적용기.html 을 Chrome이나 Edge에서 엽니다.
3. 일본판 원본 BIN을 고르고 한글패치 적용 을 누릅니다.
4. 완성된 BIN 저장 과 CUE 저장 을 눌러 같은 폴더에 저장합니다.
5. 저장한 CUE를 에뮬레이터에서 엽니다.

원본 BIN을 고르는 한글패치 적용기

![안내 화면](https://lh3.googleusercontent.com/d/1fENx6aUnyc-XkUSsYn3Fko0qtBH_bv7A)

적용기는 파일을 인터넷으로 보내지 않고 PC 안에서 처리합니다. 원본 파일은 바뀌지 않으며, 이미 한글패치가 된 파일을 고르면 그렇다고 알려 줍니다. 자막 데이터는 디스크 끝에 덧붙인 데이터 트랙에 들어 있어서 완성된 BIN이 원본보다 조금 커지고, 적용기가 함께 만들어 주는 CUE로 실행해야 자막이 나옵니다.

에뮬레이터를 정상적으로 종료해야 저장 파일이 남아 다음 실행 때 타이틀의 CONTINUE에서 불러올 수 있습니다.

## 적용이 안 될 때

데이터 트랙이 원본과 다르다는 안내가 나오면 CUE가 아니라 BIN을 골랐는지, 일본판이 맞는지 확인합니다. 파일 크기가 맞지 않는다는 안내가 나오면 적용기를 최신 배포본으로 다시 받고, 트랙이 여러 파일로 나뉜 이미지인지 확인합니다. 원래대로 돌아가려면 보관해 둔 일본판 CUE를 실행하면 됩니다.

번역 오류나 화면 문제를 알려 주실 때는 몇 번째 미션의 어느 장면인지 적어 주시면 찾기 쉽습니다.

배포 ZIP의 동봉 설명서도 확인해 주세요.


## 추가 적용 안내

- 기종·장르 | PC엔진 SUPER CD-ROM²(PCE) / 턴제 전략 시뮬레이션

PC엔진 SUPER CD-ROM²로 나온 초시공요새 마크로스 영원의 러브송(超時空要塞マクロス 永遠のラヴソング, Choujikuu Yousai Macross: Eien no Love Song)의 한글패치입니다.

## 수정 내역

2026-12-25 · Final · 트랙별로 나뉜 이미지를 하나로 합쳤을 때 패치가 적용되지 않던 문제 수정 (게임 내용은 이전과 같음)

## 오류 제보

게임명, 문제 상황, 사용 버전을 jby5114@gmail.com으로 보내 주세요.
