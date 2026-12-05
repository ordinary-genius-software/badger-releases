# Badger Engine — Releases

**Badger Engine** is a 2D and 3D game engine with its own editor. Build games visually, with event sheets, blueprints or TypeScript, and export them to Windows, macOS, Linux, Android and the web.

This repository hosts the official installers and updates. The engine's source code is not published here.

## Download

Open the **[latest release](https://github.com/ordinary-genius-software/badger-releases/releases/latest)** and pick the file for your system:

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Badger-Engine-Setup-<version>.exe` |
| macOS — Apple Silicon (M1–M4) | `Badger-Engine-<version>-mac-AppleSilicon.zip` |
| macOS — Intel | `Badger-Engine-<version>-mac-Intel.zip` |
| Ubuntu / Debian / Mint | `badger-engine_<version>_amd64.deb` |
| Other Linux (64-bit) | `Badger-Engine-<version>-linux-x64.tar.gz` |

Everything is included: you do **not** need Node.js, npm or a web browser.

## Install

- **Windows:** run the setup. If "Windows protected your PC" appears, click **More info → Run anyway** (the installer is not code-signed yet). No administrator rights needed.
- **macOS:** unzip, then **right-click "Kur - Install.command" → Open → Open**. If macOS blocks it: System Settings → Privacy & Security → **Open Anyway**.
- **Ubuntu / Debian / Mint:** double-click the `.deb`, or run `sudo apt install ./badger-engine_<version>_amd64.deb`.
- **Other Linux:** extract the `.tar.gz` and run `./install.sh` (no sudo).

The first launch takes 10–60 seconds once while the engine unpacks.

## Updates

The engine checks for updates when it starts and asks before installing. Updates are signed; your projects are always kept.

## Uninstall

- **Windows:** Settings → Apps → Badger Engine → Uninstall
- **macOS:** right-click "Kaldir - Uninstall.command" → Open
- **Linux:** `sudo apt remove badger-engine`, or `./uninstall.sh`

The uninstaller asks whether to delete your projects too. If you answer no, they are kept.

## Feedback

Found a bug? In the editor, open the command palette (**Ctrl+Shift+P**) and choose **Report a problem**. It saves a report with screenshots and logs that you can send to us.

---

## Türkçe

**Badger Engine**, kendi editörü olan bir 2D ve 3D oyun motorudur. Kurulum dosyaları ve güncellemeler bu depodadır.

**İndirme:** [son sürüm](https://github.com/ordinary-genius-software/badger-releases/releases/latest) sayfasından sistemine uygun dosyayı indir (yukarıdaki tablo). Node.js, npm ya da tarayıcı gerekmez.

**Kurulum:** Windows'ta kurucuyu çalıştır ("Ek bilgi → Yine de çalıştır"). macOS'ta zip'i aç, "Kur - Install.command" dosyasına sağ tık → Aç. Linux'ta `.deb` dosyasına çift tıkla ya da `./install.sh` çalıştır.

**Güncelleme:** motor açılışta yeni sürümü denetler ve kurmadan önce sorar. Projelerin her zaman korunur.

**Kaldırma:** Windows'ta Ayarlar → Uygulamalar, macOS'ta "Kaldir - Uninstall.command", Linux'ta `sudo apt remove badger-engine` ya da `./uninstall.sh`. Projelerin silinip silinmeyeceğini sorar.

**Hata bildirimi:** editörde Ctrl+Shift+P (komut paleti) → **Sorun bildir**.

© Ordinary Genius Software
