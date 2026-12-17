# AuraHome

A free alternative launcher for **XREAL Aura** (Android XR). The home gesture or a puck tap opens AuraHome instead of Google's launcher, and every app opens at the window size you chose.

**[Download the latest APK](https://github.com/cholamb/aurahome-app/releases/latest)** · [Report a problem](https://github.com/cholamb/aurahome-app/issues) · [한국어](#한국어)

☕ **[Support my Aura apps](https://buymeacoffee.com/auradesk)** (optional, AuraHome stays free) · **[후원하기 — 토스 QR](https://cholamb.github.io/auradesk-app/#ko-support)** (선택, 앱은 계속 무료)

![AuraHome home page](home.png)

<img src="size.png" width="420" alt="Choosing a window size for an app">

## What it does
- **Opens on the home gesture or a puck tap.** Pinch the gesture again to close it and go back to the app you were using.
- **Remembers window sizes per app.** Long-press an app → *Save current window size*, or pick Portrait / Default / Wide, or type numbers (720p, 1080p, 1440p… presets included). It can also remember sizes you change by hand.
- **Your own layout.** Pages with 3–5 × 2–4 apps (portrait) or 4–8 × 1–2 (landscape), and a dock for five favorites.
- **All apps** with search and sorting by name, most used or newest.
- **Button bar** on the left or at the top: home, all apps, recent apps, notifications, tidy windows, quick settings.
- Transparent background, portrait or landscape launcher, English and Korean.

## Install
**1. Install the app.** On the Aura, download the APK in the browser and open it. Updating from an older version? Install it the same way; your layout and saved sizes are kept.

**2. Turn on the home gesture (once, no PC and no commands).** The Aura's Settings app does not list accessibility services from apps you installed yourself, so AuraHome turns it on through the free app [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api). In AuraHome, open *Launcher settings → Turn on with Shizuku* and follow the one button on screen:

1. **① Get Shizuku** opens it in Google Play.
2. **② Open Shizuku and start it.** Tap *Start* under *Start via Wireless debugging*. The first time, tap *Pairing* first and type the code from *Developer options → Wireless debugging → Pair device with pairing code* into Shizuku's notification ([Shizuku guide](https://shizuku.rikka.app/guide/setup/)).
3. Open AuraHome again, tap **Agree and turn on**, and choose *Allow all the time* when Shizuku asks.

It stays on after a restart and keeps any other accessibility app you use. You don't need Shizuku after that. If access ever goes off, the same button turns it back on without Shizuku, and *Turn off access* on that page switches it off.

I tested these steps on an emulator from a fresh install, except for starting Shizuku with wireless debugging. I have not done that part on an Aura yet, so please [tell me](https://github.com/cholamb/aurahome-app/issues) if you get stuck.

**Without step 2** you can still open AuraHome like any other app, arrange your apps and pick a window size by long-pressing an app. The home gesture, the puck tap, *Save current window size* and the system buttons need step 2.

To go back, turn off *Open with home gesture or puck tap* in the launcher settings, or uninstall the app.

## Good to know
- Android XR always opens Google's launcher on the home gesture and has no setting to change that. AuraHome notices it, closes it and opens itself, so you may see Google's launcher for a moment. On my Aura this takes about 0.3 s.
- Full-space apps (AuraDesk, for example) pause while the launcher is open and come back when you close it. Opening takes about 1 s there.
- Saved sizes apply when you open the app from AuraHome.
- Tested on one XREAL Aura. I have not tested Galaxy XR or other devices.

## Privacy
AuraHome uses Android's accessibility service to notice when Google's launcher opens, to press the system buttons for you, and to read the title, app name and size of open windows. It does not store on-screen text or what you type. Turning it on with Shizuku also grants permission to write secure settings, which AuraHome uses only to switch its own accessibility access on or off. The app has **no internet permission**, so nothing leaves the device. [Privacy policy](https://cholamb.github.io/aurahome-app/privacy.html)

Independent project — not affiliated with or endorsed by XREAL or Google.

---

## 한국어
XREAL Aura 용 무료 런처입니다. 홈 제스처를 하거나 퍽을 톡 치면 구글 런처 대신 열리고, 앱마다 정해 둔 창 크기로 엽니다.

- **홈 제스처·퍽 톡으로 열기.** 한 번 더 하면 닫히고 보던 앱으로 돌아갑니다.
- **앱마다 창 크기 저장.** 앱을 길게 눌러 「지금 창 크기로 저장」을 누르거나, 세로·기본·와이드·직접 입력(720p·1080p·1440p 등) 중에 고릅니다. 손으로 바꾼 크기를 자동으로 기억하게 할 수도 있습니다.
- **배열 바꾸기.** 한 페이지 배열, 하단 줄(5개), 앱 보관함 검색·정렬.
- **단추 줄.** 홈, 앱 보관함, 최근 앱, 알림, 창 정리, 빠른 설정. 왼쪽이나 위에 둘 수 있습니다.

**설치**
1. 아우라 브라우저에서 APK 를 받아 엽니다. 예전 버전을 쓰고 계시면 그대로 덮어 설치하면 되고, 배열과 저장한 크기는 남습니다.
2. **홈 제스처 켜기(처음 한 번만, PC·명령어 없이).** 아우라의 설정 앱은 따로 설치한 접근성 앱을 목록에 보여 주지 않습니다. 그래서 무료 앱 Shizuku 로 켭니다. 「런처 설정 → Shizuku로 켜기」를 열고 화면에 나오는 단추를 차례로 누르세요.
   - **① Shizuku 설치하기**
   - **② Shizuku 열어서 시작하기**: 무선 디버깅 칸의 「시작」을 누릅니다. 처음이면 「페어링」을 먼저 합니다(개발자 옵션 → 무선 디버깅 → 페어링 코드로 기기 페어링에 나온 숫자를 Shizuku 알림에 입력).
   - 런처를 다시 열어 **동의하고 켜기**를 누르고, 허용 창에서 항상 허용을 고릅니다.

재부팅해도 유지되고, 켠 뒤에는 Shizuku 가 없어도 됩니다. 이미 켜 둔 다른 접근성 앱도 그대로입니다. 새로 설치한 에뮬레이터에서 이 순서를 확인했고, 아우라에서 Shizuku 를 무선 디버깅으로 시작하는 부분은 아직 직접 해 보지 못했습니다.

2번을 하지 않아도 앱 열기, 배열 바꾸기, 길게 눌러 창 크기 고르기는 됩니다.

알아 두실 것: 구글 런처가 먼저 열리는 것 자체는 막을 수 없어 잠깐 비칠 수 있습니다. 아우라데스크처럼 공간 전체를 쓰는 앱은 런처가 열린 동안 잠시 멈췄다가 닫으면 돌아옵니다. XREAL Aura 한 대에서만 시험했습니다. 인터넷 권한이 없어 어떤 정보도 밖으로 나가지 않습니다.
