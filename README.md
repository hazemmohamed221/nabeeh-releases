<p align="center">
  <img src="assets/logo.png" width="112" alt="Nabeeh logo">
</p>

<h1 align="center">Nabeeh · نبيه</h1>

<p align="center">
  <b>Your tasks and reminders, right next to the clock.</b><br>
  A calm, private to-do and reminder app for Windows that understands plain English <i>and</i> Arabic.
</p>

<p align="center">
  <a href="https://github.com/hazemmohamed221/nabeeh-releases/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%2010%20%7C%2011-2F7DFF?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Latest version" src="https://img.shields.io/github/v/release/hazemmohamed221/nabeeh-releases?label=latest&color=2F7DFF">
  <img alt="No account" src="https://img.shields.io/badge/account-not%20needed-FFA51F">
  <img alt="Data stays on your PC" src="https://img.shields.io/badge/your%20data-stays%20on%20your%20PC-FFA51F">
  <img alt="English and Arabic" src="https://img.shields.io/badge/language-English%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-62C98F">
</p>

<p align="center">
  <img src="assets/dark-today.png" width="860" alt="Nabeeh, the Today view">
</p>

<p align="center"><a href="#بالعربي">العربية ↓</a></p>

---

## Type it the way you'd say it

No forms, no date pickers. Write one line and press Enter:

| You type | Nabeeh understands |
|---|---|
| `Pay rent tomorrow 9am !high` | A task for tomorrow, a reminder at 9:00, high priority |
| `Meeting 3pm 10m before` | A meeting at 15:00, and a heads-up at 14:50 |
| `Gym every monday 7pm #health` | Every Monday at 19:00, tagged *health* |
| `Tax return from 1/12 due 15/12` | Out of sight until 1 December, due on the 15th |
| `Payroll every 2 weeks friday` | Every other Friday |
| `كلم ماما بكره الساعة 6 م` | Tomorrow at 18:00, in Egyptian Arabic |
| `قوم اتحرك بعد نص ساعة` | Thirty minutes from now |

Before you press Enter, Nabeeh shows how it read your sentence, so nothing is guessed behind your back.

## What it does

- **⏰ Reminders that actually reach you.** Native Windows notifications, with Snooze and *Mark done* right on the notification. Reminders fire exactly once, even after a restart.
- **✅ A real task manager.** Today, Upcoming, a week board you can drag tasks around on, lists with an Inbox, `#tags`, checklists inside tasks, and saved searches.
- **📈 See what you got done.** The Progress page shows the last 7 days against the week before, your streak, a day-by-day chart and the tags you finish most.
- **☀️ A morning summary.** One notification a day, at the time you pick: what's on today, what's overdue, the next reminder. Nothing on days with nothing on.
- **🔁 Repeats the way you mean them.** Every day, weekdays, every Monday, monthly, and intervals: *every 3 days*, *every other week*, *every 2 months*.
- **⚡ Add from anywhere.** Press **Ctrl+Alt+N** in any app, type, press Enter. Nabeeh can stay hidden in the tray.
- **🌍 Fully Arabic, or fully English.** One click switches the whole app, right to left, without restarting. It speaks Egyptian Arabic and Modern Standard Arabic, and Arabic-Indic digits.
- **↩️ Undo instead of "Are you sure?".** Delete, complete or move anything, even many tasks at once, and one click brings it back.
- **🎨 Made for Windows 11.** Dark and light themes, keyboard-first, and a sidebar that stays out of your way.
- **⚙️ Settings, and your data in a file.** Theme, language, first day of the week, the morning summary and updates in one window. Export everything to a JSON file and import it on another PC.
- **🔄 Updates itself.** Once a day it checks for a new version. Click **Update** and it installs in the background, then reopens.

<table>
  <tr>
    <td><img src="assets/dark-week.png" alt="Week board"></td>
    <td><img src="assets/dark-details.png" alt="Task details with a checklist"></td>
  </tr>
  <tr>
    <td align="center"><b>Drag tasks across the week</b></td>
    <td align="center"><b>Details, checklists, tags, lists</b></td>
  </tr>
  <tr>
    <td><img src="assets/dark-smart.png" alt="A smart list"></td>
    <td><img src="assets/light-today.png" alt="Light theme"></td>
  </tr>
  <tr>
    <td align="center"><b>Smart lists: saved searches like <code>#client !high</code></b></td>
    <td align="center"><b>Light theme</b></td>
  </tr>
  <tr>
    <td><img src="assets/dark-progress.png" alt="The Progress page"></td>
    <td><img src="assets/dark-settings.png" alt="Settings"></td>
  </tr>
  <tr>
    <td align="center"><b>Progress: what you got done this week</b></td>
    <td align="center"><b>Settings, export and import</b></td>
  </tr>
</table>

<p align="center">
  <img src="assets/dark-popup.png" width="620" alt="Quick add from any app with Ctrl+Alt+N"><br>
  <b>Ctrl+Alt+N</b>, from any app
</p>

## Install

1. Download **`Nabeeh-Setup-x.y.z.exe`** from the [latest release](https://github.com/hazemmohamed221/nabeeh-releases/releases/latest).
2. Run it. **No administrator rights** are needed: Nabeeh installs just for you.
3. Nabeeh opens and lives in the tray, next to the clock. Close the window and it keeps reminding you. Turn on **Start with Windows** in the sidebar so reminders keep working after a restart.

> **"Windows protected your PC"?** The installer isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info → Run anyway**. Every file published here has a SHA-256 checksum in `SHA256SUMS.txt` next to it, so you can verify you got exactly what was released:
>
> ```powershell
> Get-FileHash .\Nabeeh-Setup-0.11.0.exe -Algorithm SHA256
> ```

**Requirements:** Windows 10 or 11 (64-bit). About 100 MB of disk space.

## Your data is yours

- **No account, no sign-in, no cloud.** Tasks and reminders are kept in a small database on your PC, in `%LOCALAPPDATA%\Nabeeh`.
- **No tracking.** Nabeeh sends nothing about you anywhere. The only thing it ever asks the internet is "what's the latest version?", once a day, from this page. You can turn that off.
- **Daily backups.** It keeps the last 7 days of backups, plus one before every upgrade. To restore one, use **Restore from backup…** in the tray menu.

## Updates

Installed copies check this page once a day. When a new version is out you'll see *"Nabeeh x.y.z is available"* with an **Update** button. Nothing installs until you click it. The download must match its published SHA-256 checksum before it runs; then the installer replaces Nabeeh quietly and reopens it.

To turn checking off, open **Settings** (the ⚙ in the sidebar, or Ctrl+,) and untick **Check for updates every day**.

## Uninstall

**Settings → Apps → Installed apps → Nabeeh → Uninstall.** You'll be asked whether to delete your tasks too. The answer is **No** by default, so reinstalling brings everything back.

## Questions

<details>
<summary><b>Where is the source code?</b></summary>

Nabeeh is developed in a private repository. This page only publishes the installers, their checksums and release notes.
</details>

<details>
<summary><b>Does it work offline?</b></summary>

Completely. Everything, including the reminders, works without internet. The connection is only used to check for updates.
</details>

<details>
<summary><b>Can I use it on two PCs?</b></summary>

Not synced yet: each PC keeps its own tasks. To move them, use **Settings → Export** on one PC and **Import** on the other. Import adds to what's there and takes a backup first.
</details>

<details>
<summary><b>How do I report a bug or ask for a feature?</b></summary>

Open an <a href="https://github.com/hazemmohamed221/nabeeh-releases/issues">issue</a> on this page. Please say which version you have (see <i>Apps → Installed apps</i>), and never paste personal information or your tasks.
</details>

---

<div dir="rtl">

## بالعربي

<p align="center">
  <img src="assets/ar-dark-today.png" width="860" alt="نبيه بالعربي">
</p>

**نبيه** برنامج مهام وتذكيرات لويندوز، **على جهازك بس**: من غير حساب، ومن غير إنترنت، ومن غير سيرفر. بيقعد جنب الساعة، ويفكّرك في الوقت الصح بإشعار من ويندوز نفسه.

### اكتب زي ما بتتكلم

| تكتب | نبيه يفهم |
|---|---|
| `كلم ماما بكره الساعة 6 م` | مهمة بكره وتذكير الساعة 6 المسا |
| `اجتماع بكره الساعة 9 قبلها بربع ساعة` | ينبّهك 8:45 عن اجتماع 9 |
| `الجيم كل اتنين 7 م #صحة` | كل يوم اتنين الساعة 7 المسا، بوسم «صحة» |
| `سقي الزرع كل يومين` | كل يومين، و`كل أسبوعين` و`كل 3 شهور` كمان |
| `جهّز الإقرار من 1/12 لحد 15/12 !مهم` | مستخبية لحد 1 ديسمبر، آخر ميعاد 15، أولوية عالية |
| `قوم اتحرك بعد نص ساعة` | بعد نص ساعة من دلوقتي |

وقبل ما تدوس Enter بيوريك هو فهم كلامك إزاي.

### المميزات

- **تذكيرات بتوصلك فعلاً:** إشعارات ويندوز، فيها «تأجيل» و«تمت» من الإشعار نفسه، وكل تذكير بيرن مرة واحدة بس حتى بعد ما تعيد تشغيل الجهاز.
- **منظّم مهام بجد:** اليوم، والقادم، وعرض للأسبوع تسحب فيه المهام بين الأيام، وقوايم و«الوارد»، و`#وسوم`، وخطوات جوه المهمة، وقوايم ذكية.
- **إنجازك:** صفحة بتوريك خلّصت كام في آخر 7 أيام مقارنةً بالأسبوع اللي قبله، وكام يوم ورا بعض أنجزت فيهم حاجة، ورسم يوم بيوم، وأكتر الوسوم اللي بتخلّصها.
- **ملخص الصبح:** إشعار واحد في اليوم في الميعاد اللي تختاره: عندك إيه النهارده، وإيه المتأخر، وأول تذكير. وفي اليوم الفاضي مبيبعتش حاجة.
- **إضافة من أي مكان:** دوس **Ctrl+Alt+N** وانت في أي برنامج، اكتب، وEnter.
- **عربي بالكامل:** دوسة واحدة على **ع** والبرنامج كله يقلب عربي من اليمين للشمال في نفس اللحظة. ولو ويندوز عندك بالعربي، بيبدأ عربي لوحده.
- **تراجع بدل «متأكد؟»:** امسح أو خلّص أو انقل أي حاجة، حتى كذا مهمة مرة واحدة، ودوسة واحدة ترجّع كل حاجة.
- **الإعدادات وبياناتك في ملف:** المظهر واللغة وأول يوم في الأسبوع وملخص الصبح والتحديثات في نافذة واحدة، و**تصدير** كل حاجة لملف JSON و**استيراده** على جهاز تاني.
- **بيحدّث نفسه:** مرة في اليوم بيشوف فيه نسخة جديدة ولا لأ. تدوس «تحديث»، وهو يتثبّت في الهدوء ويفتح تاني.

<table>
  <tr>
    <td><img src="assets/ar-light-week.png" alt="عرض الأسبوع"></td>
    <td><img src="assets/ar-light-start.png" alt="تاريخ البداية"></td>
  </tr>
  <tr>
    <td align="center"><b>الأسبوع بيبدأ بالسبت، واسحب المهمة ليوم تاني</b></td>
    <td align="center"><b>«من 1/12»: مستخبية لحد ميعادها</b></td>
  </tr>
  <tr>
    <td><img src="assets/ar-light-progress.png" alt="إنجازك"></td>
    <td><img src="assets/ar-light-settings.png" alt="الإعدادات"></td>
  </tr>
  <tr>
    <td align="center"><b>إنجازك: خلّصت إيه الأسبوع ده</b></td>
    <td align="center"><b>الإعدادات، والتصدير والاستيراد</b></td>
  </tr>
</table>

<p align="center">
  <img src="assets/ar-light-popup.png" width="620" alt="إضافة من أي برنامج"><br>
  <b>Ctrl+Alt+N</b> من أي برنامج
</p>

### التثبيت

1. نزّل **`Nabeeh-Setup-x.y.z.exe`** من [آخر إصدار](https://github.com/hazemmohamed221/nabeeh-releases/releases/latest).
2. شغّله. **مش محتاج صلاحيات مدير**، بيتثبّت ليك انت بس.
3. نبيه بيفتح ويقعد جنب الساعة. لو قفلت النافذة بيفضل يفكّرك. شغّل **«التشغيل مع Windows»** من الشريط الجانبي عشان التذكيرات تفضل شغالة بعد إعادة التشغيل.

> **لو ظهرت رسالة «Windows protected your PC»:** البرنامج لسه مش موقّع رقمياً، فـ SmartScreen ممكن يحذّر أول مرة. دوس **More info ← Run anyway**. وجنب كل ملف هنا فيه بصمته في `SHA256SUMS.txt` لو حابب تتأكد إن الملف هو هو اللي اتنشر.

### بياناتك ملكك

- **من غير حساب ولا تسجيل دخول ولا cloud.** المهام والتذكيرات في ملف صغير على جهازك في `%LOCALAPPDATA%\Nabeeh`.
- **من غير تتبّع.** نبيه مش بيبعت أي حاجة عنك. الحاجة الوحيدة اللي بيسألها للإنترنت هي «إيه آخر نسخة؟» مرة في اليوم، وتقدر تقفلها من الإعدادات.
- **نسخة احتياطية كل يوم** (آخر 7 أيام) ونسخة قبل كل تحديث، وتقدر ترجّع أي واحدة من قايمة الـ tray.

### إلغاء التثبيت

**الإعدادات ← التطبيقات ← نبيه ← إلغاء التثبيت.** هيسألك تمسح مهامك ولا لأ، والإجابة الافتراضية «لا»، فلو ثبّتّه تاني بترجع كل حاجة.

### مشكلة أو اقتراح؟

افتح [issue](https://github.com/hazemmohamed221/nabeeh-releases/issues) هنا، واكتب رقم النسخة اللي عندك، ومن فضلك متكتبش أي بيانات شخصية أو مهامك.

</div>
