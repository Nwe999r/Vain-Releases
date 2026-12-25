<p align="center">
  <img src="logo.png" width="128" alt="Vain">
</p>

<h1 align="center">Vain</h1>

<p align="center">
  A lightweight screen recorder for Windows that keeps the whole session and saves instant replays from it.
</p>

<p align="center" dir="rtl">
  مسجّل شاشة خفيف لنظام Windows يحفظ الجلسة كاملة ويستخرج منها لقطات فورية.
</p>

<p align="center">
  <a href="https://github.com/Nwe999r/Vain-Releases/releases/latest"><b>Download / تنزيل</b></a>
  &nbsp;|&nbsp; <a href="#english">English</a> &nbsp;|&nbsp; <a href="#العربية">العربية</a>
</p>

## English

Start recording once and play. When something good happens, press a key: Vain saves the last 60 seconds as a separate clip while the full recording continues without a gap.

### Features

- **Recording and replay together.** The screen is captured and encoded once, so saving a clip does not interrupt the recording. Replay length from 15 seconds to 5 minutes, or your own.
- **Hardware encoding.** H.264 with NVIDIA NVENC, AMD AMF or Intel Quick Sync, and software encoding when there is none. H.265 and AV1 where the graphics card supports them.
- **Several audio sources.** Record more than one output and the microphone, each with its own volume, mute and optional track.
- **Excluded applications.** Keep music or a browser out of the recording while you still hear it.
- **Shortcuts that don't get in the way.** Any key works, even Delete alone. The game still receives it.
- **Auto Optimize.** Tests your computer and recommends settings that suit it.
- **Crash recovery.** An interrupted recording is recovered the next time Vain starts.
- **English and Arabic**, with a right-to-left layout.

### Install

1. Open the [latest release](https://github.com/Nwe999r/Vain-Releases/releases/latest).
2. Download **`Vain-Setup-….exe`** and run it. Administrator rights are not needed.

If you prefer not to install anything, download **`Vain-…-Portable.zip`**, unpack it and start `Vain.exe`.

> **Windows may show a warning.** Vain has no code-signing certificate, so SmartScreen can say that the publisher is unknown. Download it only from this page. You can compare the file with `SHA256SUMS.txt`:
> ```powershell
> Get-FileHash .\Vain-Setup-*.exe
> ```

| Key | Action |
|---|---|
| F9 | Start or stop recording |
| F8 | Save a replay |
| F7 | Mute or unmute the microphone |
| F6 | Mute or unmute desktop audio |
| F10 | Show or hide Vain |

All shortcuts can be changed. Videos are saved in `Videos\Vain`.

### Updates

Vain looks for a new version when it starts and every 12 hours, and asks before it installs one. It never checks, downloads or installs while you record. Every update carries a digital signature that Vain checks before opening it. If an update fails, the previous version comes back. Automatic checks can be turned off in Settings.

Version 1.1.0 and older can't update themselves. Install the current version once by hand; your settings and videos stay.

### Requirements

- Windows 10 (version 2004 or later) or Windows 11, 64-bit
- A graphics card with a hardware encoder is recommended

Tested on Windows 11 with an NVIDIA graphics card. AMD, Intel and Windows 10 are supported but have not been tested yet.

### Privacy

Recordings stay on your computer. There is no account, no cloud and no telemetry. The internet is used only to look for and download updates.

### Known limits

- A minimized window can't be recorded.
- HDR screens are recorded as SDR.
- Some old games in exclusive fullscreen need borderless mode.
- Turning the recording into an MP4 briefly needs as much free space again as the recording.

---

<div dir="rtl">

## العربية

ابدأ التسجيل مرة واحدة والعب. عندما تحدث لقطة جميلة اضغط زرًا واحدًا، فيحفظ Vain آخر 60 ثانية في مقطع منفصل ويستمر التسجيل الكامل دون انقطاع.

### المميزات

- **تسجيل كامل ولقطات فورية معًا.** تُلتقط الشاشة وتُرمَّز مرة واحدة، لذلك لا يقطع حفظ المقطع التسجيل. مدة اللقطة من 15 ثانية إلى 5 دقائق، أو مدة تختارها.
- **ترميز بكرت الشاشة.** يدعم H.264 عبر NVIDIA NVENC وAMD AMF وIntel Quick Sync، ويستخدم المعالج عند عدم توفرها. ويدعم H.265 وAV1 إذا كان كرت الشاشة يدعمهما.
- **عدة مصادر صوت.** سجّل أكثر من مخرج صوت مع الميكروفون، ولكل مصدر مستوى صوت وكتم ومسار مستقل اختياري.
- **استبعاد البرامج.** أبعد الموسيقى أو المتصفح عن التسجيل مع استمرار سماعهما.
- **اختصارات لا تزعجك.** يمكنك اختيار أي زر، حتى Delete وحده، ويبقى الزر يعمل في اللعبة كالمعتاد.
- **تحسين تلقائي.** يختبر جهازك ويقترح الإعدادات المناسبة له.
- **استعادة التسجيل.** إذا انقطع التسجيل فجأة يستعيده Vain عند التشغيل التالي.
- **العربية والإنجليزية** مع واجهة من اليمين إلى اليسار.

### التثبيت

1. افتح صفحة [أحدث إصدار](https://github.com/Nwe999r/Vain-Releases/releases/latest).
2. نزّل ملف **Vain-Setup** وشغّله. لا يحتاج إلى صلاحيات المسؤول.

إذا كنت لا تريد التثبيت فنزّل ملف **Portable**، وفك ضغطه، ثم شغّل `Vain.exe`.

> **قد يظهر تحذير من Windows.** لا يملك Vain شهادة توقيع رقمية، لذلك قد يقول SmartScreen إن الناشر غير معروف. نزّل البرنامج من هذه الصفحة فقط، ويمكنك مقارنة الملف بما في `SHA256SUMS.txt`.

| الزر | الوظيفة |
|---|---|
| F9 | بدء التسجيل أو إيقافه |
| F8 | حفظ لقطة فورية |
| F7 | كتم الميكروفون أو تشغيله |
| F6 | كتم صوت الجهاز أو تشغيله |
| F10 | إظهار Vain أو إخفاؤه |

يمكن تغيير كل الاختصارات. تُحفظ المقاطع في مجلد `Videos\Vain`.

### التحديثات

يبحث Vain عن إصدار جديد عند تشغيله وكل 12 ساعة، ويسألك قبل التثبيت. لا يبحث ولا ينزّل ولا يثبّت أي شيء أثناء التسجيل. يتحقق من التوقيع الرقمي لكل تحديث قبل فتحه، وإذا فشل التحديث يعود الإصدار السابق. يمكنك إيقاف البحث التلقائي من الإعدادات.

الإصدار 1.1.0 وما قبله لا يحدّث نفسه. ثبّت الإصدار الحالي يدويًا مرة واحدة، وستبقى إعداداتك ومقاطعك.

### المتطلبات

- نظام Windows 10 (إصدار 2004 أو أحدث) أو Windows 11، بمعمارية 64 بت
- يُفضّل كرت شاشة يدعم الترميز

جُرّب البرنامج على Windows 11 مع كرت NVIDIA. كروت AMD وIntel ونظام Windows 10 مدعومة لكنها لم تُجرَّب بعد.

### الخصوصية

تبقى تسجيلاتك على جهازك. لا حساب ولا تخزين سحابي ولا جمع بيانات. يُستخدم الإنترنت للبحث عن التحديثات وتنزيلها فقط.

### حدود معروفة

- لا يمكن تسجيل نافذة مصغّرة.
- تُسجَّل شاشات HDR بجودة SDR.
- بعض الألعاب القديمة بملء الشاشة الحصري تحتاج إلى وضع النافذة بلا حدود.
- يحتاج تحويل التسجيل إلى MP4 مؤقتًا إلى مساحة فارغة بحجم التسجيل نفسه.

</div>

---

This repository contains only the finished downloads. Vain uses Qt (LGPL-3.0), FFmpeg (LGPL) and other components; their licenses and sources are listed in the `licenses` folder of every package.
