<div align="center">

<img src="docs/img/hero.png" alt="Pixel Pal" width="100%">

# PIXEL PAL

**A pixel-art desktop companion for Windows and Mac.**
Little human characters walk on your taskbar, chat with you in Egyptian Arabic or English, remind you of things, and play games with you.

*رفقاء بكسل صغيرة بتتمشى على سطح المكتب، بتتكلم معاك بالمصري أو الإنجليزي، وبتفكّرك وبتلعب معاك.*

### Created by **Ahmed Hallawa**

<br>

<a href="https://github.com/pikachu8240/PixelPal/releases/latest/download/PixelPal_Setup.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20Download%20for%20Windows-0b5fff?style=for-the-badge" alt="Download for Windows" height="52"></a>
&nbsp;
<a href="https://github.com/pikachu8240/PixelPal/releases/latest/download/PixelPal-mac-apple-silicon.dmg"><img src="https://img.shields.io/badge/%E2%AC%87%20Download%20for%20Mac%20(Apple%20chip)-111827?style=for-the-badge" alt="Download for Mac Apple chip" height="52"></a>
&nbsp;
<a href="https://github.com/pikachu8240/PixelPal/releases/latest/download/PixelPal-mac-intel.dmg"><img src="https://img.shields.io/badge/%E2%AC%87%20Download%20for%20Mac%20(Intel)-374151?style=for-the-badge" alt="Download for Mac Intel" height="52"></a>

Windows 10 and 11 · macOS (Apple chip and Intel) · free · no admin rights needed
*ويندوز 10 و11 وماك (معالج Apple وIntel) · مجاني · من غير صلاحيات أدمن*

Not sure which Mac you have? Apple menu → **About This Mac**. "Chip: Apple …" = **Apple chip**. "Processor: Intel" = **Intel**.
*مش عارف نوع الماك؟ قايمة Apple ← About This Mac. لو مكتوب Chip: Apple اختار Apple chip، ولو Intel اختار Intel.*

[![Latest release](https://img.shields.io/github/v/release/pikachu8240/PixelPal?label=version)](https://github.com/pikachu8240/PixelPal/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Price](https://img.shields.io/badge/price-free-brightgreen)

<br>

![Pixel Pal tour](docs/demo.gif)

**[▶ Watch the video with voice-over (MP4)](docs/demo.mp4)**

</div>

---

## Contents
[Install on Windows](#install-on-windows) · [Install on Mac](#install-on-mac) · [Features](#tour-of-the-app) · [Your data](#your-data-and-uninstalling) · [Windows vs Mac](#what-works-on-windows-and-on-mac) · [FAQ](#faq) · [License](#license)

---

## Install on Windows

1. Click **Download for Windows** above. The file is `PixelPal_Setup.exe`.
2. Double-click it.
3. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This message appears because the installer is not signed with a paid certificate. It is normal for small independent apps.
4. Choose whether to add a **desktop shortcut** and whether Pixel Pal should **open when Windows starts** (off by default).
5. Click **Install**, then **Finish**. Your character appears on the taskbar and the studio window opens.

> **عربي:** حمّل `PixelPal_Setup.exe` من الزرار الأزرق، واضغط عليه مرتين. لو ويندوز قال "protected your PC" اضغط **More info** ثم **Run anyway** (الرسالة دي طبيعية لأن البرنامج مش موقّع بشهادة مدفوعة). اختار اختصار سطح المكتب لو عايز، واضغط **Install**.

**Update:** download the newer `PixelPal_Setup.exe` and run it. It installs over the old version and **keeps all your data**. The version number is shown in **Settings → About**.
*التحديث: نزّل النسخة الجديدة وشغّلها، بتتثبّت فوق القديمة وبياناتك بتفضل زي ما هي.*

## Install on Mac

**Step by step**

1. Click **Download for Mac** above. Pick the button that matches your Mac: **Apple chip** (M1, M2, M3, M4 and newer) or **Intel**. You get a `.dmg` file.
2. Open the downloaded `.dmg` file (double-click it in Downloads).
3. In the window that opens, drag **PixelPal** onto the **Applications** folder.
4. Open **Applications**, then **right-click PixelPal → Open → Open**. Do this the first time only. The app is not signed with a paid Apple certificate, so a normal double-click is blocked by macOS.
5. If macOS says the app is **"damaged" or "can't be opened"**, open **Terminal** (Spotlight → "Terminal") and run this once, then open the app again:
   `xattr -cr /Applications/PixelPal.app`
   Or: **System Settings → Privacy & Security → scroll down → Open Anyway**.
6. Your characters appear and the studio window opens. On a Mac they walk **above the Dock**, which is normal.
7. Optional: **Settings → "Open when I log in"** starts Pixel Pal every time you sign in.

> **عربي:** نزّل الملف المناسب لجهازك (Apple chip أو Intel). افتح الـ `.dmg` واسحب **PixelPal** لمجلد **Applications**. أول مرة بس: كليك يمين على البرنامج ← **Open** ← **Open** (لأن البرنامج مش موقّع بشهادة Apple المدفوعة). لو قال "damaged" شغّل الأمر `xattr -cr /Applications/PixelPal.app` في Terminal مرة واحدة. لتشغيله مع كل دخول: الإعدادات ← "يفتح لوحده لما أسجّل دخول".

**Update on Mac:** download the newer `.dmg`, drag PixelPal into Applications and choose **Replace**. Your data is kept.
**Uninstall on Mac:** drag PixelPal to the Trash (see [Your data](#your-data-and-uninstalling) to also remove its data).

**Tested on:** built on macOS 15 for both chips; the automatic self-test passed 30 of 30 checks with 0 failures on each. Older macOS versions have not been tested. Six checks need a person at the mouse and keyboard (drag, typing, parachute, transparency over a wallpaper) and are still marked as not yet tested on a real Mac.
*اتجرّب على macOS 15 والاختبار الآلي عدّى 30 من 30 على النوعين. النسخ الأقدم من macOS ما اتجرّبتش.*

---

## Tour of the app

The studio window has a sidebar on the left. Everything also works in **Arabic (right-to-left)**: switch with the **عربي / English** button at the top.
*كل شاشة تشتغل بالعربي (من اليمين لليسار) والإنجليزي، والزرار فوق.*

### Home
Your characters on a small preview desktop, what they think you are doing ("Working", "Calm", …), and quick actions: focus timer, say hi, dance party, tic-tac-toe and more.
*الرئيسية: شخصياتك، وإيه اللي بيفتكروا إنك بتعمله، وأزرار سريعة.*

![Home](docs/img/home.png)

### Characters
Add as many characters as you like. Change hair, beard, top, bottom, accessories, shoes and age, and use **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`) if you click something by mistake. Save outfits, duplicate, rename, export, import, or build a character from a photo.
*الشخصيات: عدّل الشعر والدقن والهدوم والإكسسوار، ولو غلطت اعمل تراجع (Ctrl+Z).*

![Characters](docs/img/chars.png)

### Gallery: 200 ready-made characters
Jobs, sport, fantasy and heroes, kids, young, grown-ups and elders. Click one to see it big, then **Add to my characters** or **Dress "Me" like this**.
*المعرض: 200 شخصية جاهزة، اضغط على أي واحدة وضيفها.*

![Gallery](docs/img/chars_gallery.png)

### Moods
Characters react to what you are doing: working, coding, studying, designing, gaming, watching videos, listening to music, late at night and more. You can edit each mood or add your own. Only the *number* of key presses is used, never which keys.
*المزاج: الشخصيات بتتفاعل مع اللي بتعمله، وتقدر تعدّل أو تضيف مزاج.*

![Moods](docs/img/moods.png)

### Chat and speech
Teach the characters questions, replies, yes/no questions and things they say on their own. Out of the box they know 147+ topics in Egyptian Arabic and English.
*الشات: علّم الشخصيات أسئلة وردود. بتعرف 147 موضوع بالمصري والإنجليزي.*

### Reminders
Water, stretch, eye rest, prayer times, Pomodoro, your own reminders and alarms.
*التذكيرات: مية، حركة، راحة للعين، مواعيد الصلاة، بومودورو، وتذكيراتك.*

![Reminders](docs/img/rem.png)

### Calendar and birthday
Gregorian and Hijri dates, holidays and your own events. On your **birthday** the characters wear a party hat and blow a party horn (set it in Settings; there is a *Try* button).
*التقويم: ميلادي وهجري ومناسباتك. في عيد ميلادك الشخصيات بتلبس طرطور وتنفخ في الزمارة.*

![Calendar](docs/img/cal.png)

### Games
Quizzes and mini-games with scores and badges.
*ألعاب وكويزات مع نقاط وشارات.*

![Games](docs/img/games.png)

### Models (optional AI)
Paste **one API key** (Gemini, Claude, OpenAI, OpenRouter, Groq, xAI, DeepSeek, or a local server) and Pixel Pal finds the provider. It shows the active model, requests, tokens and the money spent per model, and you can add or remove models. Pixel Pal works fully without it.
*الموديلز (اختياري): حط مفتاح API واحد، والبرنامج يعرف المزوّد ويورّيك الموديل والتوكنز والتكلفة.*

![Models](docs/img/models.png)

### Settings
Language, open with your computer, movement, sound, size, focus timers, daily backups, moving your settings to another computer (export / import), and your birthday.
*الإعدادات: اللغة، التشغيل مع الجهاز، النسخ الاحتياطي، ونقل إعداداتك لجهاز تاني.*

![Settings](docs/img/settings.png)

### Dark mode
![Dark](docs/img/dark_home.png)

### Keyboard
| Keys | Action |
|---|---|
| `Ctrl+Alt+P` | Hide or show the characters from anywhere |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo in the character editor |

Click a character to chat, double-click to make it jump, right-click for its menu, and drop a file on it to hear what it thinks (Windows).

---

## Your data and uninstalling

| System | Where your data lives |
|---|---|
| Windows | `%APPDATA%\PixelPal` (paste it in the File Explorer address bar) |
| Mac | `~/Library/Application Support/PixelPal` |

Updating or reinstalling keeps it. Inside: `pet_data.json` (settings and characters), `pet_backups` (daily backups), `pet_error.log` (only if something went wrong). A safe copy without API keys is also kept in `Documents/PixelPal_Backup`.

**Uninstall on Windows:** Settings → Apps → Installed apps → Pixel Pal → Uninstall. At the end it asks whether to delete your saved data; **No** is the default.
**Uninstall on Mac:** drag PixelPal to the Trash. To also delete the data, remove the folder above.

| If you uninstalled by mistake | What happens when you install again |
|---|---|
| You chose **No** (keep my data) | Everything comes back: characters, settings, stats, badges, backups. |
| You chose **Yes** (delete my data) | The safe copy in `Documents/PixelPal_Backup` is restored on the first start. |

API keys are never saved in the safe copy or in exported files, so enter them again on the **Models** page.

> **عربي:** بياناتك محفوظة برّه البرنامج، فالتحديث وإعادة التثبيت مبيمسحوش حاجة. لو مسحت البرنامج واخترت "لا" عند سؤال مسح البيانات، كل حاجة ترجع لما تنزّله تاني. ولو اخترت "نعم" فيه نسخة أمان في `Documents/PixelPal_Backup` بترجّع الشخصيات والإعدادات (من غير مفاتيح API).

---

## What works on Windows and on Mac

Both versions come from the same program and show the same studio, characters, chat, games, calendar, gallery, Models page, themes and backups. Some features need Windows features that Mac does not offer to this kind of app:

| Feature | Windows | Mac |
|---|---|---|
| Characters, editor, gallery, chat, games, calendar, reminders | ✅ | ✅ |
| Models page (API keys, tokens, cost) | ✅ | ✅ |
| Open automatically when you sign in | ✅ | ✅ |
| Daily backups and safe copy | ✅ | ✅ |
| Birthday event, themes, Arabic and English | ✅ | ✅ |
| Music detection (characters dance to sound) | ✅ | ❌ |
| Typing-speed detection | ✅ | ❌ |
| Characters sitting on other windows | ✅ | ❌ |
| System tray icon | ✅ | ❌ |
| Laptop lid open / close and sleep / lock events | ✅ | ❌ |
| Drop a file on a character | ✅ | ❌ |
| Characters walk on | taskbar | above the Dock |

*اللي مش شغال على الماك: اكتشاف الموسيقى، اكتشاف سرعة الكتابة، قعاد الشخصيات على النوافذ، أيقونة الـ tray، أحداث غطا اللابتوب، وسحب الملفات على الشخصية. الباقي كله شغال.*

---

## FAQ

**Is it safe?** It runs on your computer. Your data stays in your data folder. It only goes online for the weather, Wikipedia answers, and the AI model if you add one yourself. See the [license](LICENSE) for details.
**Does it slow my computer?** It is light. Press `Ctrl+Alt+P` to hide the characters at any time.
**I cannot see the characters.** Press `Ctrl+Alt+P` to show them again.
**Windows says the file is unrecognized.** See step 3 of [Install on Windows](#install-on-windows).

*أسئلة: البرنامج بيشتغل على جهازك وبياناتك مبتخرجش منه. لو مش شايف الشخصيات اضغط Ctrl+Alt+P.*

---

## License

**Pixel Pal** is created by **Ahmed Hallawa**. Free for personal use. You may not sell, redistribute or modify it without written permission. Read the full [license agreement](LICENSE) and the [third-party notices](THIRD_PARTY_NOTICES.md).

*البرنامج من تأليف وتصميم أحمد حلاوة. مجاني للاستخدام الشخصي، ومينفعش بيعه أو إعادة نشره أو تعديله من غير إذن مكتوب.*

© 2026 Ahmed Hallawa. All rights reserved.
