[Türkçe](README.md) · **English**

# Burock DoCo

A simple app that downloads **video**, **audio** and **photos** from YouTube, Instagram, Facebook, X and TikTok.

- **Video:** from 144p up to 8K, in whatever qualities the video has. 1080p and below opens everywhere (WhatsApp included).
- **Audio:** MP3, M4A, Opus, OGG and WAV, or the site's original sound. 64–320 kbps for the compressed formats.
- **Photos and posts with several items:** photos are saved in their original quality; in posts with more than one photo
  or video you choose the ones you want.
- **Video editor (computer):** cut, split, join, crop, rotate and change the speed of videos, GIFs and sounds, and add
  music. Save the result as a video, GIF, MP3 or photo, with a target size such as 10 MB if you like. Your original file
  is not touched.
- **Repair files:** fixes a video on your computer that won't open, is out of sync or can't be sent on WhatsApp, and
  converts it if needed. Your original file is not touched.
- **Four ready-made themes** (Amber, Phosphor, Ice, Telex) and your own custom theme. In Turkish and English.

This page is only for downloading; there is no code here.

---

## 💻 Computer (Windows 10 / 11)

### Download

**[⬇ BurockDoCo-Windows.exe](https://github.com/Burak819/BurockDoCo-Download/releases/latest/download/BurockDoCo-Windows.exe)**

This link always downloads the newest version.

> **If Windows shows a warning:** Burock DoCo does not use a paid code signing certificate. That is why Windows shows a
> SmartScreen warning, as it does for new and little-known apps; it is not a virus warning.
> To continue, click **More info › Run anyway**.
> Download the app only from this GitHub page; don't trust copies from anywhere else.

### Installation

1. Download `BurockDoCo-Windows.exe` from the link above.
2. Double-click the downloaded file to open it.
3. Windows may show a blue warning: **"Windows protected your PC"** (SmartScreen).
   This is because the app does not come from a signed publisher ("unknown publisher").
   - Click **More info**,
   - then press the **Run anyway** button that appears.
4. The setup wizard is in Turkish: press **İleri** (Next) → **İleri** (Next) → **Bitir** (Finish).
   - It does not ask for administrator rights; the app is installed only for your user account.
   - A **Burock DoCo** shortcut is added to the desktop and the Start menu.
5. The first time it opens, the app downloads the tools it needs (ffmpeg, ffprobe, deno, gallery-dl) from their official
   sources. This happens once, downloads about **260 MB** and needs an internet connection. The download screen opens by
   itself when it is done.
   - If the connection drops, press **TEKRAR DENE** (**TRY AGAIN**); it continues where it stopped.
6. The app starts in Turkish. To switch to English: **F4 AYARLAR** → **görünüm** → **dil** → **english**.

### Updates

Updates are done inside the app. When a new version is out, the app shows a band at the top; just press
**UPDATE NOW**. Your settings, accounts and download history are kept.

New versions of the tools the app uses are downloaded in the background by themselves.

### Uninstalling

You can remove **Burock DoCo** in Windows **Settings → Apps → Installed apps**.
The files you downloaded are not deleted.

---

## 📱 Phone (Android)

**Android 10 or newer**, only **64-bit (arm64)** phones and tablets.

### Download

**[⬇ BurockDoCo-Android.apk](https://github.com/Burak819/BurockDoCo-Download/releases/download/android-v1.0/BurockDoCo-Android.apk)**

### Installation

1. Open the link above on your phone and download the file. If the browser says that this type of file may be harmful,
   confirm the download.
2. Tap the downloaded `BurockDoCo-Android.apk`.
3. The first time, the phone asks for **permission to install unknown apps**. Tap **Settings**, allow it for the app you
   opened the file with (Chrome or Files, for example) and go back. You can turn it off again after the installation.
4. Tap **Install**.

**If you see a warning:** these warnings appear because the app does not come from Google Play and is new; they do not
mean by themselves that a virus was found. The names of the buttons depend on the phone.

- **Google Play Protect** may say "App scan recommended": it has not seen the app before and wants to send it to Google
  for a check. Tap **Scan app**; the scan takes a little while, then the installation goes on. If you do not want the
  scan, **More details** also has **Install without scanning**.
- **Xiaomi, Redmi and POCO** phones run a security scan of their own before the installation and warn about apps from an
  unknown source. When the scan is done, choose to continue.
- If a warning names a particular **piece of malware**, do not install the app. Make sure that the file came from this page
  and download it again.

Download the app only from this GitHub page; don't trust copies from anywhere else.

### Updates

When a new version is out, the app tells you at the top of the download screen. Press **UPDATE NOW**; the first time, the
phone asks for the same permission for Burock DoCo itself. The app checks that the downloaded file is genuine. Your
settings, accounts and download history are kept.

### Source code

The source code of the Android app is open (GPL-3.0): **[BurockDoCo-Android](https://github.com/Burak819/BurockDoCo-Android)**.
The licenses of the programs it uses are inside the app: **SETTINGS › about › component licenses**.

---

For license information: [LICENSES.md](LICENSES.md#english)

> **Note:** you don't need the "Source code" files on the release page; don't download them.
