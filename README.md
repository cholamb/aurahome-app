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
**1. Install the app.** On the Aura, download the APK in the browser and open it. Or use a PC: `adb install -r AuraHome-0.3.2.apk`.

**2. Turn on the home gesture (once, no PC needed).** The Aura's Settings app does not list accessibility services from apps you installed yourself, so there is no switch for AuraHome there. I missed this because I had turned mine on over adb while developing. Use Shizuku instead:

1. Install **[Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)** and **[aShell](https://play.google.com/store/apps/details?id=in.sunilpaulmathew.ashell)** from Google Play.
2. Open Shizuku and start it via wireless debugging. The first time, you pair it once from *Developer options → Wireless debugging* ([Shizuku guide](https://shizuku.rikka.app/guide/setup/)).
3. Open aShell, tap *Request Permission*, choose *Allow all the time*, then *Start*.
4. Paste this line into the command box and run it:

```
appops set dev.aurahome ACCESS_RESTRICTED_SETTINGS allow; S=$(settings get secure enabled_accessibility_services); [ "$S" = null ] && S=; settings put secure enabled_accessibility_services "${S:+$S:}dev.aurahome/dev.aurahome.HomeService"
```

It turns on right away, stays on after a restart and keeps any other accessibility app you use. You don't need Shizuku running after that. You can ignore the *Agree and open settings* step inside the app for now; a later version will fix that guide.

I checked the command on an emulator. I have not started Shizuku on an Aura myself, so please [tell me](https://github.com/cholamb/aurahome-app/issues) if you get stuck.

<details><summary>With a PC and adb instead</summary>

```
adb shell appops set dev.aurahome ACCESS_RESTRICTED_SETTINGS allow
adb shell settings put secure enabled_accessibility_services dev.aurahome/dev.aurahome.HomeService
```

The second command replaces the whole list, so it turns off other accessibility apps such as Aura Window Manager.
</details>

**Without step 2** you can still open AuraHome like any other app, arrange your apps and pick a window size by long-pressing an app. The home gesture, the puck tap, *Save current window size* and the system buttons need step 2.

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

**설치**
1. 아우라 브라우저에서 APK 를 받아 열거나, PC 에서 `adb install -r AuraHome-0.3.2.apk` 로 설치합니다.
2. **홈 제스처 켜기(처음 한 번만, PC 없이).** 아우라의 설정 앱은 따로 설치한 접근성 앱을 목록에 보여 주지 않아 설정 화면에서는 켤 수 없습니다(저는 개발하면서 adb 로 강제로 켜 두어 몰랐습니다). Shizuku 로 켜세요.
   1. 플레이 스토어에서 **Shizuku** 와 **aShell** 을 설치합니다.
   2. Shizuku 를 열어 무선 디버깅으로 시작합니다. 처음에는 개발자 옵션의 무선 디버깅에서 페어링을 한 번 합니다.
   3. aShell 에서 *Request Permission* → 항상 허용 → *Start* 를 누릅니다.
   4. 명령 칸에 아래 한 줄을 붙여 넣고 실행합니다.

```
appops set dev.aurahome ACCESS_RESTRICTED_SETTINGS allow; S=$(settings get secure enabled_accessibility_services); [ "$S" = null ] && S=; settings put secure enabled_accessibility_services "${S:+$S:}dev.aurahome/dev.aurahome.HomeService"
```

바로 켜지고 재부팅해도 유지되며, 이미 켜 둔 다른 접근성 앱도 그대로입니다. 그 뒤로는 Shizuku 를 켜 두지 않아도 됩니다. 명령은 에뮬레이터에서 확인했고, 아우라에서 Shizuku 를 시작하는 부분은 직접 해 보지 못했습니다. 앱 안의 「동의하고 설정 열기」 안내는 아우라에서는 맞지 않습니다(다음 버전에서 고칩니다).

2번을 하지 않아도 앱 열기, 배열 바꾸기, 길게 눌러 창 크기 고르기는 됩니다.

알아 두실 것: 구글 런처가 먼저 열리는 것 자체는 막을 수 없어 잠깐 비칠 수 있습니다. 아우라데스크처럼 공간 전체를 쓰는 앱은 런처가 열린 동안 잠시 멈췄다가 닫으면 돌아옵니다. XREAL Aura 한 대에서만 시험했습니다. 인터넷 권한이 없어 어떤 정보도 밖으로 나가지 않습니다.
