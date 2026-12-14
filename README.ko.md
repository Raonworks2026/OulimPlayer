# Oulim Player

**내 영상을 모든 기기에서.**

휴대폰 속 영상, NAS에 있는 영화, PC에 모아 둔 시리즈까지. 휴대폰 · 태블릿 · TV · 데스크탑에서 앱 하나로 재생해요.

이 저장소는 Oulim Player의 **Windows · macOS 설치 파일**과 **NAS용 compose 파일**을 내려받는 곳이에요. 소스 코드는 없어요.

🌐 [홈페이지](https://oulim.app/ko/) &nbsp;·&nbsp; [English](README.md)

## 내려받기

| 플랫폼 | 파일 · 스토어 | |
|---|---|---|
| Windows 10 / 11 (64비트) | `OulimPlayer-windows-x64.msi` | [최신 판 받기](https://github.com/Raonworks2026/OulimPlayer/releases/latest/download/OulimPlayer-windows-x64.msi) |
| macOS | `OulimPlayer-macos.dmg` | [최신 판 받기](https://github.com/Raonworks2026/OulimPlayer/releases/latest/download/OulimPlayer-macos.dmg) |
| NAS (Docker · x64 · ARM64) | `nas/compose.yaml` | [받기](nas/compose.yaml) |
| Android 휴대폰 · 태블릿 | Google Play | [Google Play에서 받기](https://oulim.app/dl/android) |
| iPhone · iPad · Apple TV | App Store | [App Store에서 받기](https://oulim.app/dl/ios/kr) |
| Android TV | Google Play | 곧 출시 |

모든 판과 바뀐 점은 [Releases](https://github.com/Raonworks2026/OulimPlayer/releases)에서 볼 수 있어요.

## 이런 걸 해요

- **거의 모든 형식 재생** — 먼저 기기에 내장된 디코더로 재생하고, 안 되면 FFmpeg로 자동 전환해 보던 장면부터 이어서 보여 줘요.
- **라이브러리를 한곳에** — 이 PC · NAS · 다른 PC에 있는 영상을 영화 · 시리즈 · 음악으로 정리하고, 포스터와 이어보기까지 보여 줘요.
- **NAS 바로 재생** — SMB · SFTP · WebDAV · DLNA로 연결해, 다운로드나 변환 없이 바로 재생해요.
- **PC를 NAS처럼** — Oulim Player를 켜 두면 휴대폰 · TV에서 이 PC의 영상을 볼 수 있어요. 집 밖에서도 중계 서버 없이 연결돼요.
- **NAS에 직접 설치** — Docker가 되는 NAS에 Oulim Player NAS를 설치하면, PC를 켜 두지 않아도 NAS가 영상을 정리하고 휴대폰 · TV로 보내 줘요.
- **기록은 내 기기에만** — 시청 기록 · 이어보기 위치 · NAS 비밀번호는 이 기기에만 남아요. 계정도 클라우드도 사용 통계도 없어요.

## 설치

### Windows

1. `OulimPlayer-windows-x64.msi`를 받아 실행해요.
2. **'Windows의 PC 보호'** 창이 뜨면 **추가 정보 → 실행**을 눌러요.
   아직 코드 서명을 하지 않은 설치 파일이라 SmartScreen이 알아보지 못해서 그래요.
3. 처음 켜면 라이브러리에 넣을 폴더를 골라요. 휴대폰 · TV에서 이 PC의 영상을 보려면 미디어 서버를 켜고, Windows 방화벽 창이 뜨면 **개인 네트워크**를 허용해요.

### macOS

1. `OulimPlayer-macos.dmg` 를 받아 열어요.
2. **Oulim Player** 를 **응용 프로그램** 폴더로 끌어다 놓고, 거기서 열어요. Apple 공증을 받은 앱이에요.
3. 처음 켜면 라이브러리에 넣을 폴더를 골라요. 휴대폰 · TV 에서 이 Mac 의 영상을 보려면 미디어 서버를 켜고, macOS 가 들어오는 연결이나 로컬 네트워크 허용을 물으면 허용해요.

### NAS (Docker)

`nas/compose.yaml` 을 받아 표시된 두 줄(NAS 사용자 번호 · 영상 저장 장치)만 고친 뒤 Container Manager · Container Station · `docker compose` 로 실행해요.
여러 NAS 기종에서 쓸 수 있게 계속 넓혀 가고 있어요 — 내 NAS에서 잘 안 되면 관리 화면의 **문제 신고**로 알려 주세요.
설치 방법은 홈페이지 설명서 [NAS에 Oulim 설치하기](https://oulim.app/ko/guides/nas/)에 있어요. 컨테이너가 폴더를 읽지 못하면 [NAS Docker 권한 문제 해결](https://oulim.app/ko/guides/nas-permissions/)을 봐 주세요.

영상을 보려면 휴대폰 · 태블릿 · TV에 Oulim Player를 설치하고([Google Play](https://oulim.app/dl/android) · [App Store](https://oulim.app/dl/ios/kr)), 앱에서 NAS에 등록해요.
더 보기: [홈페이지](https://oulim.app/ko/) · [설명서 전체](https://oulim.app/ko/guides/)

### 업데이트

데스크탑용 Oulim Player는 하루에 한 번 최신 버전 번호만 확인해요. 기기 정보는 보내지 않아요. 새 판이 있으면 **알림**에 카드로 알려 주고, **업데이트**를 고르면 여기 Release 에서 설치 파일을 받아 서명을 확인한 뒤 설치하고 다시 켜요. 설정 · 등록한 기기 · 라이브러리는 그대로예요. 고르지 않으면 스스로 업데이트하지 않고, **설정 › 개인정보 · 잠금 › 새 버전 자동 확인**에서 확인을 끌 수 있어요.

NAS용 Oulim Player NAS도 스스로 업데이트하지 않아요. 새 판이 나오면 관리 화면에 알리고, NAS마다 업데이트하는 방법을 보여 줘요.

## 설명서

그림과 함께 따라 하는 설명서는 홈페이지에 있어요 — [설명서 전체](https://oulim.app/ko/guides/).

- [시작하기](https://oulim.app/ko/guides/start/)
- [PC를 NAS처럼 사용하기](https://oulim.app/ko/guides/pc-nas/)
- [NAS · 네트워크 연결](https://oulim.app/ko/guides/network/)
- [NAS에 Oulim 설치하기](https://oulim.app/ko/guides/nas/)
- [기기 간 파일 · 설정 전송](https://oulim.app/ko/guides/transfer/)
- [재생 화면 조작](https://oulim.app/ko/guides/playback/)

## 무료 · Pro

Oulim Player는 무료로 쓸 수 있어요. Pro에 들어 있는 기능은 홈페이지에서 볼 수 있어요.
Pro는 플랫폼마다 따로 구매해요. PC에 등록한 휴대폰 · 태블릿 · TV가 Pro라면 그 PC에서도 Pro를 이어받을 수 있어요.

## 문의 · 문제 신고

- **문제가 생겼나요?** 앱에서 **설정 › 정보 · Pro › 도움말 › 문제 신고**를 열어요. NAS는 관리 화면 왼쪽 아래 **문제 신고**예요. '보내기'를 누를 때만 보내고, 주소 · 경로처럼 개인적인 내용은 가려서 보내요.
- **사용법 문의 · 기능 제안:** 이 저장소에 이슈로 남겨 주세요 — [이슈 남기기](https://github.com/Raonworks2026/OulimPlayer/issues/new/choose) (버그 신고 · 기능 요청). 앱 오류는 로그가 함께 전송되는 앱의 **문제 신고**가 더 빨라요.

## 오픈소스

Oulim Player는 LGPL v2.1로 [FFmpeg](https://ffmpeg.org)를 써요. 판마다 Release에 `ffmpeg-<판>-source.tar.xz`(우리가 쓴 FFmpeg 소스와 빌드 설정)를 함께 올려요. 전체 오픈소스 라이선스는 앱의 **설정 › 정보 · Pro › 오픈소스 라이선스**에서 볼 수 있어요.

---

© 2026 Raonworks
