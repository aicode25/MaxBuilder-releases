<div align="center">

<img src="banner.png" alt="Max builder" width="100%">

<br>

### Build Android apps, AABs and ESP8266 firmware — right from your phone

<br>

[![Download](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20latest%20APK-6C63FF?style=for-the-badge)](../../releases/latest)
&nbsp;
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[Quick start](#-quick-start) · [Settings guide](#-settings-guide) · [Google Play](#-publish-on-google-play) · [ESP8266](#-esp8266--esp32-firmware) · [Updates](#-updates) · [Help](#-help) · [বাংলা](#-বাংলা-গাইড)

</div>

---

## ✨ What is Max builder?

Max builder turns your phone into a build machine. You pick a project ZIP; the app sends it to **your own GitHub account**, builds it there with GitHub Actions, and downloads the finished file back to your phone. No computer, no Android Studio.

| You give it | You get back |
|---|---|
| Android project (Gradle, Kotlin, Java, Compose, NDK) | `.apk` or `.aab` |
| Flutter, React Native, Expo, Capacitor / Ionic, Cordova | `.apk` or `.aab` |
| PlatformIO project or Arduino sketch (`.ino`) | `.bin` firmware for ESP8266 / ESP32 |

> **Not supported:** iOS (needs a Mac), Unity, Godot, Unreal, .NET MAUI / Xamarin, Kivy, NativeScript. Max builder tells you when a ZIP is one of these.

---

## 🚀 Quick start

<table>
<tr>
<td width="56" align="center"><h2>1</h2></td>
<td>

**Install the app**<br>
Download the APK from the [latest release](../../releases/latest) and open it. If Android asks, allow *Install unknown apps* for your browser or file manager.

</td>
</tr>
<tr>
<td align="center"><h2>2</h2></td>
<td>

**Create a GitHub account** (free)<br>
Go to [github.com](https://github.com) and sign up, if you do not have one yet.

</td>
</tr>
<tr>
<td align="center"><h2>3</h2></td>
<td>

**Make an access token**<br>
GitHub → your photo → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.<br>
Tick **`repo`** and **`workflow`**, create it and copy the token.

</td>
</tr>
<tr>
<td align="center"><h2>4</h2></td>
<td>

**Connect the app**<br>
Max builder → ⚙️ **Settings** → **GitHub** → paste the token → **Save & verify**. You should see *Verified · GitHub user: @yourname*.

</td>
</tr>
<tr>
<td align="center"><h2>5</h2></td>
<td>

**Import your project**<br>
On the home screen tap **Import Project ZIP** and choose the ZIP of your project. The app detects the type (Android, Flutter, React Native, …) by itself.

</td>
</tr>
<tr>
<td align="center"><h2>6</h2></td>
<td>

**Build**<br>
Tap **Build APK**. Watch the progress, or leave the app — the build keeps running. You can **Cancel** a build, and **Pause / Resume** the download.

</td>
</tr>
<tr>
<td align="center"><h2>7</h2></td>
<td>

**Install or share**<br>
When it says **APK Ready**, tap **Install APK**, **Share APK** or **Open Location**.

</td>
</tr>
</table>

> 💡 **Tip:** use a repository that is only for builds. Max builder creates it for you (private by default) and puts your project files in it, so keep it **Private**.

---

## ⚙️ Settings guide

| Setting | What it does |
|---|---|
| **GitHub** | Your token. It is stored encrypted on your phone with the Android Keystore and is never logged. |
| **Build repository** | The GitHub repository that receives your project for each build. It is created automatically. Choose **Private** (recommended) or **Public** for a new one. |
| **JDK version** | The Java version used on the build server. Pick the one your project needs; Max builder raises it automatically when a project requires more. |
| **Output format** | **APK** (installable file) or **AAB** (the bundle Google Play needs). |
| **Build type** | **Debug** for testing, **Release** for the real app. |
| **Gradle task** | Leave empty. Only for projects that need a special task. |
| **Microcontroller board** | The board for Arduino sketches (NodeMCU, Wemos D1 mini, ESP-01, ESP-12E, ESP32). |
| **App signing key** | Which key signs your apps. See below. |
| **Publish releases** | Put the finished file on GitHub Releases. See below. |
| **Download location** | Where finished files are saved on your phone. |
| **History** | Past builds. Press and hold a build to remove it. |

### 🔑 App signing key

Android only installs a new version over an old one if **both are signed with the same key**.

* **Max builder key** (default) – built in, same for every Max builder user. Good for testing. Updates install over each other.
* **My own key** – for apps you publish. Choose **Create new key** (give an alias, a password of 6+ characters and a validity of 25+ years) or **Import key** (`.jks`, `.keystore`, `.p12`).
  * The key is encrypted on your phone and sent to your GitHub repository as an encrypted *Actions secret*. It is never written into your files, so it also works with public repositories.
  * Use **Export key** to back it up, and write the password down.

> ⚠️ **If you lose your own key and its password you can never update that app on Google Play.** Back it up in two places.

Switching from the built-in key to your own key (or back) changes the signature, so Android asks you to **uninstall the old version once**. Updates after that install normally.

### 📤 Publish releases

Turn on the **Publish releases** switch to share a finished app as a GitHub Release **without publishing your source code**.

1. Switch **Publish releases** on and type a repository name, for example `MyApp-releases`. It must be a **different** repository than the build repository.
2. Choose **Public** (anyone can download) or **Private**, then tap **Save & use**.
3. After a build, tap **Publish to GitHub Releases** — or switch on **Publish automatically after every Release build**.

Only the file (and a short note with name, version and checksum) is uploaded. GitHub itself adds two extra links, *Source code (zip)* and *Source code (tar.gz)*, to every release. They contain only what is in that repository, normally just a README. People who only want the app download the `.apk` file.

---

## 🛒 Publish on Google Play

1. **Settings → App signing key → My own key → Create new key.** Back it up with **Export key**.
2. **Settings → Output format → AAB (Google Play).** An AAB is always a *Release* build and is signed with your own key.
3. Build. The result is a `.aab` file in your Max builder folder.
4. In the [Google Play Console](https://play.google.com/console) create the app and upload the `.aab` under **Release → Create new release**.
5. For every update: raise `versionCode` in your project, build again with the **same key** and upload.

An `.aab` cannot be installed on a phone; it is only for Google Play. Google Play does not accept *debuggable* (Debug) builds.

---

## 🔌 ESP8266 / ESP32 firmware

Max builder builds microcontroller firmware too.

* **PlatformIO project** – zip the folder that contains `platformio.ini`.
* **Arduino sketch** – zip the folder with your `.ino` file. The chip (ESP8266 or ESP32) is read from your code. If it is not clear, the board from **Settings → Microcontroller board** is used.
* **Libraries** are found from your `#include` lines (ArduinoJson, PubSubClient, DHT, WiFiManager, Adafruit libraries and many more). For anything else add a `libraries.txt` next to your sketch with one library per line.

The result is a `.bin` file (**Firmware Ready**). Tap **Share file** and flash it to your board, for example with `esptool`:

```
esptool.py --port COM3 write_flash 0x0 firmware.bin     # ESP8266
```

You can also use NodeMCU PyFlasher, the Espressif Flash Download Tool, or OTA update if your sketch supports it.

---

## 🔔 Updates

* Max builder looks for a new version every **10 minutes** while it is open. When one exists, the 🔔 bell on the home screen lights up.
* An update is installed only if it is the same app, newer, and signed with the same key.
* When a new version is available the app asks you to **update before you can keep using it**.

---

## 🛡️ Privacy and security

* Max builder has **no server of its own**. Your project goes only to **your** GitHub repository, and your token stays on your phone, encrypted.
* The app refuses to run if it was modified or re-signed by someone else. Always download it from the **Releases** page of this repository.
* Your own signing key never leaves your phone unencrypted.

---

## 🆘 Help

<details>
<summary><b>The build failed</b></summary>

On the failed build card tap **Copy error** (or **Copy error log** on a build in **History**). The last lines show the cause, for example a missing library or a wrong JDK. Fix it and build again.

</details>

<details>
<summary><b>"Install blocked" or "App not installed"</b></summary>

Allow *Install unknown apps* for the app you used to open the APK. If you changed the signing key, uninstall the old version first. A new version must also have a higher `versionCode`.

</details>

<details>
<summary><b>The internet disconnected during a build</b></summary>

Max builder waits up to 15 minutes, reconnects and continues from where it stopped. The APK download continues from the part already downloaded.

</details>

<details>
<summary><b>Token problems</b></summary>

Create a **classic** token with the `repo` and `workflow` scopes and paste it again in **Settings → GitHub → Save & verify**.

</details>

<details>
<summary><b>"App is block, modify it"</b></summary>

This copy of the app was changed. Uninstall it and install the original from the [Releases](../../releases/latest) page.

</details>

---

## 🇧🇩 বাংলা গাইড

<details>
<summary><b>বাংলায় সংক্ষিপ্ত গাইড (ক্লিক করুন)</b></summary>

**Max builder কী?** ফোন থেকেই Android অ্যাপ (APK/AAB) এবং ESP8266 ফার্মওয়্যার (.bin) বানানোর অ্যাপ। কম্পিউটার লাগে না। প্রজেক্ট আপনার নিজের GitHub অ্যাকাউন্টে গিয়ে সেখানে বিল্ড হয়, তারপর তৈরি ফাইল ফোনে নেমে আসে।

**শুরু করার ধাপ**

1. [Releases](../../releases/latest) পেজ থেকে APK নামিয়ে ইনস্টল করুন। দরকার হলে *Install unknown apps* চালু করুন।
2. GitHub অ্যাকাউন্ট খুলুন (ফ্রি)।
3. GitHub → Settings → Developer settings → Personal access tokens → **Tokens (classic)** থেকে নতুন টোকেন বানান। **`repo`** ও **`workflow`** টিক দিন। টোকেন কপি করুন।
4. অ্যাপে ⚙️ **Settings → GitHub**-এ টোকেন পেস্ট করে **Save & verify** চাপুন।
5. হোমে **Import Project ZIP** চেপে প্রজেক্টের ZIP দিন। অ্যাপ নিজেই প্রজেক্টের ধরন চিনে নেয়।
6. **Build APK** চাপুন। বিল্ড চলার সময় অ্যাপ ছেড়ে দিলেও চলতে থাকে।
7. **APK Ready** এলে **Install APK** চাপুন।

**সাইনিং কী:** টেস্টের জন্য Max builder-এর নিজস্ব কী ঠিক আছে। Google Play-র জন্য **My own key** বেছে নতুন কী বানান এবং **Export key** দিয়ে ব্যাকআপ রাখুন। কী ও পাসওয়ার্ড হারালে ওই অ্যাপ আর কখনো আপডেট করা যাবে না।

**Google Play-র জন্য:** Output format-এ **AAB (Google Play)** বেছে নিজের কী দিয়ে বিল্ড করুন। `.aab` ফাইলটা Play Console-এ আপলোড করুন।

**ESP8266:** `platformio.ini` সহ ফোল্ডার বা `.ino` স্কেচের ফোল্ডার ZIP করে দিন। ফল `.bin` ফাইল, যা `esptool` বা NodeMCU PyFlasher দিয়ে বোর্ডে ফ্ল্যাশ করুন।

**রিলিজ প্রকাশ:** Settings-এ **Publish releases** চালু করে আলাদা একটা রিপোজিটরির নাম দিন। শুধু তৈরি ফাইলটা GitHub Releases-এ যাবে, সোর্স কোড যাবে না।

**আপডেট:** অ্যাপ প্রতি ১০ মিনিটে নতুন ভার্সন খোঁজে। নতুন ভার্সন এলে আপডেট না করে অ্যাপ ব্যবহার করা যায় না।

</details>

---

<div align="center">

<img src="logo.png" alt="Max builder logo" width="96">

**Max builder** · built with ❤️ for makers who work from their phone

[⬇️ Download the latest version](../../releases/latest)

</div>
