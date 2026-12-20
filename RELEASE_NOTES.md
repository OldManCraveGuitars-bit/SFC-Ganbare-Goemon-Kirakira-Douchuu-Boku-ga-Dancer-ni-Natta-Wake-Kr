<p align="center">
  <a href="https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/tag/v0.8"><img src="https://raw.githubusercontent.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/v0.8/docs/screenshots/title.png" width="512" alt="힘내라 고에몽 반짝반짝 여행 한글판 타이틀 화면"></a>
</p>

## 힘내라 고에몽 반짝반짝 여행 ~내가 댄서가 된 이유~

**슈퍼 패미컴 일본판 Rev 2용 한글패치 v0.8**　·　한글화 **기타 깎는 노인**

[오프라인 패처 ZIP 받기](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/download/v0.8/Goemon4-KR-v0.8.zip)　·　[IPS만 받기](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/download/v0.8/Goemon4-KR-v0.8.ips)　·　[게임 화면과 설명](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/tree/v0.8#게임-화면)

타이틀과 음향 설정, 네 행성의 지도와 마을 간판, 대사와 여행 일기, 놀이터의 조작 설명과 결과 화면을 한글로 옮겼습니다.

## 패치 적용 방법

직접 준비한 **슈퍼 패미컴 일본판 Rev 2**가 필요합니다. 배포 파일에는 게임 ROM이 들어 있지 않습니다.

1. [오프라인 패처 ZIP](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/download/v0.8/Goemon4-KR-v0.8.zip)을 내려받아 압축을 풉니다.
2. `Goemon4-KR-v0.8.html`을 Chrome 또는 Edge에서 열고 **원본 ROM 선택**을 누릅니다.
3. 512바이트 복사기 헤더가 없는 **3,145,728바이트** 원본을 선택합니다. 패처가 원본과 패치, 적용 결과의 SHA-256을 차례로 확인합니다.
4. **한글판 저장**을 누르고 새로 저장한 `Goemon4-KR-v0.8.sfc`를 에뮬레이터에서 실행합니다.

패처는 인터넷 없이 브라우저 안에서 작동합니다. 원본은 그대로 유지됩니다. 기존 IPS 패처를 쓰려면 [IPS 파일](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/download/v0.8/Goemon4-KR-v0.8.ips)만 받아 원본의 복사본에 한 번 적용하세요. 두 방법 중 하나만 사용하면 됩니다.

## 패치 전후 해시

대상 파일은 `Ganbare Goemon Kirakira Douchuu - Boku ga Dancer ni Natta Wake (Japan) (Rev 2).sfc`입니다. 파일 이름이 달라도 원본 SHA-256이 같으면 사용할 수 있습니다.

| 항목 | 일본판 Rev 2 원본 | 한글판 v0.8 |
| --- | --- | --- |
| 크기 | 3,145,728바이트 | 4,194,304바이트 |
| CRC32 | `C20720C2` | `CDF51092` |
| MD5 | `19da7f2058c6a96e3471ca8a65234095` | `0bf726f310abb0cc74662551dee7dffb` |

**일본판 Rev 2 원본**

```text
SHA-1    a12c8c8d9056d3096bbb82a0b9e6492ec453da0a
SHA-256  cd705029215592641c2fc0ca0ed55e4fe0fbb44c4ff86a4b7f35c4629c8712c5
```

**한글판 v0.8**

```text
SHA-1    13c15b27ad632743c18dbd15ae0c9f27e7a59c29
SHA-256  7c2d72baaa48ca7caa26222515f19172e94df323812443ff42ac3a5f0aa61406
```

**배포 파일 SHA-256**　[SHA256SUMS.txt 받기](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/releases/download/v0.8/SHA256SUMS.txt)

```text
d1511de797901805129d0742ad62e41de0a442cb34ed0b2788c8d889c1502e7d  Goemon4-KR-v0.8.zip
c527153eeb957fb250a6be93fd937616d4ff8ace4db5648820321f9ffea0526b  Goemon4-KR-v0.8.ips
```

## 검수 범위와 제보

v0.8에서는 대사·선택지·장면 904개와 메뉴·간판·조작법 등 372개, 총 **1,276개 문구**를 검토했습니다. Snes9x에서 49개 입력 경로를 재생해 화면 494장을 확인했습니다.

처음부터 엔딩까지 이어서 진행하는 검수는 남아 있습니다. 여관 달력과 작은 점괘, 쿠바사성 상단 간판은 원문 판독이 끝나지 않아 일본어가 남아 있을 수 있습니다.

오역이나 화면 이상은 [GitHub 이슈](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-Kirakira-Douchuu-Boku-ga-Dancer-ni-Natta-Wake-Kr/issues/new)에 **장소, 직전 행동, 에뮬레이터 이름과 버전, 화면 사진**을 함께 남겨 주세요. ROM 파일은 첨부하지 마세요.
