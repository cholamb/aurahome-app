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
- **Top buttons:** recent apps, notifications, tidy windows, quick settings.
- Transparent background, portrait or landscape launcher, English and Korean.

## Install
1. Turn on *Developer options → Wireless debugging* (or USB debugging) on the puck and connect with adb.
2. `adb install -r AuraHome-0.3.2.apk`
3. Open **AuraHome** from Google's launcher, tap *Turn on access*, read the notice and tap *Agree and open settings*.
4. In Accessibility settings, turn on **AuraHome**. If the switch is grayed out or says "Restricted setting", open *App info → ⋮ → Allow restricted settings*, then try again.

To go back, turn off *Open with home gesture or puck tap* in the launcher settings, or uninstall the app.

## Good to know
- Android XR always opens Google's launcher on the home gesture and has no setting to change that. AuraHome notices it, closes it and opens itself, so you may see Google's launcher for a moment. On my Aura this takes about 0.3 s.
- Full-space apps (AuraDesk, for example) pause while the launcher is open and come back when you close it. Opening takes about 1 s there.
- Saved sizes apply when you open the app from AuraHome.
- Tested on one XREAL Aura. I have not tested Galaxy XR or other devices.

## Privacy
AuraHome uses Android's accessibility service to notice when Google's launcher opens, to press the system buttons for you, and to read the title, app name and size of open windows. It does not store on-screen text or what you type. The app has **no internet permission**, so nothing leaves the device. [Privacy policy](https://cholamb.github.io/aurahome-app/privacy.html)

Independent project — not affiliated with or endorsed by XREAL or Google.

---

## 한국어
XREAL Aura 용 무료 런처입니다. 홈 제스처를 하거나 퍽을 톡 치면 구글 런처 대신 열리고, 앱마다 정해 둔 창 크기로 엽니다.

- **홈 제스처·퍽 톡으로 열기.** 한 번 더 하면 닫히고 보던 앱으로 돌아갑니다.
- **앱마다 창 크기 저장.** 앱을 길게 눌러 「지금 창 크기로 저장」을 누르거나, 세로·기본·와이드·직접 입력(720p·1080p·1440p 등) 중에 고릅니다. 손으로 바꾼 크기를 자동으로 기억하게 할 수도 있습니다.
- **배열 바꾸기.** 한 페이지 배열, 하단 줄(5개), 앱 보관함 검색·정렬.
- **위쪽 단추.** 최근 앱, 알림, 창 정리, 빠른 설정.

설치: `adb install -r AuraHome-0.3.2.apk` → 구글 런처에서 「Aura 홈」 실행 → 「권한 켜러 가기」 → 안내를 읽고 「동의하고 설정 열기」 → 접근성에서 「Aura 홈」 켜기. 스위치가 회색이면 앱 정보 → ⋮ → 「제한된 설정 허용」을 누른 뒤 다시 켜세요.

알아 두실 것: 구글 런처가 먼저 열리는 것 자체는 막을 수 없어 잠깐 비칠 수 있습니다. 아우라데스크처럼 공간 전체를 쓰는 앱은 런처가 열린 동안 잠시 멈췄다가 닫으면 돌아옵니다. XREAL Aura 한 대에서만 시험했습니다. 인터넷 권한이 없어 어떤 정보도 밖으로 나가지 않습니다.
