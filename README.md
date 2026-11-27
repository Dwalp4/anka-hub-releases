<div align="center">

# Anka Hub

**A free, independent War Thunder companion for Windows: hangar tracking, lineups, skins and squadron tools in one place.**

[![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6?logo=windows&logoColor=white)](https://github.com/Dwalp4/anka-hub-releases/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/Dwalp4/anka-hub-releases?label=latest%20release&color=2ea043)](https://github.com/Dwalp4/anka-hub-releases/releases/latest)
[![SHA-256 Verified](https://img.shields.io/badge/SHA--256-verified%20releases-4c1?logo=checkmarx&logoColor=white)](#-verify-your-download)
[![Free & Independent](https://img.shields.io/badge/Free%20%26%20Independent-community%20project-orange)](#-disclaimer)

[**⬇ Download the latest release**](https://github.com/Dwalp4/anka-hub-releases/releases/latest)

</div>

---

## About

Anka Hub is a community project by the **ANK4 Squadron**. It keeps your War Thunder hangar, lineups, skins and squadron battle data organized in a single desktop app, with an English and Turkish interface you can switch between at any time.

This repository is the **official public download and auto-updater channel**. It contains the compiled Windows installers and their SHA-256 checksums. Source code is hosted separately.

## Features

- **Hangar & Vehicle Catalog:** track owned, spaded, researching, favorite and rare vehicles across all nations, plus camouflage unlock progress.
- **BR Lineup Planner:** build and organize balanced Battle Rating presets quickly.
- **UserSkins Center:** manage your local custom skins cleanly.
- **Squadron Battles (SQB) Analytics:** match history, K/D/A leaderboards, weekly BR rotation filters and hangar sync for authorized squadron members.
- **Cloud Sync & Automated Backups:** optional encrypted cloud profile and sync, plus automated daily local backups.
- **One-Click Auto-Updater:** built-in silent updates with mandatory SHA-256 integrity verification.
- **Bilingual Interface:** switch between Turkish and English inside the app.

---

## Installation

1. Open the [latest release](https://github.com/Dwalp4/anka-hub-releases/releases/latest).
2. Download `AnkaHub_Setup_x.x.x.exe` (about 22 MB, Windows x64).
3. Run the installer and follow the dark-themed setup wizard.

| | |
| --- | --- |
| **Administrator rights** | Not required (no UAC prompt) |
| **Install location** | `%LOCALAPPDATA%\Programs\AnkaHub` |
| **Your data and settings** | `%LOCALAPPDATA%\AnkaHub\data`, stored separately and preserved across updates |
| **Uninstall** | Clean uninstaller included, with an optional prompt to keep or remove local cache and data |

> [!NOTE]
> Because your data lives outside the program folder, updating or reinstalling Anka Hub will not touch your hangar.

### Windows SmartScreen notice

Anka Hub is a free, independent, non-commercial project and does not use a paid code-signing certificate. On first launch, Windows SmartScreen may show **"Windows protected your PC"**.

> [!TIP]
> Click **More info → Run anyway**. If you would like to confirm the file first, follow the steps below.

### Verify your download

Every release ships with an official `.sha256` checksum file. To check your installer in PowerShell:

```powershell
Get-FileHash .\AnkaHub_Setup_x.x.x.exe -Algorithm SHA256
```

The output must match the value in the `.sha256` file attached to the same release. The built-in auto-updater performs the same check automatically and will not apply an update that fails it.

---

## Anti-Cheat & Ban Safety

Anka Hub is built to stay entirely outside the game process:

- It **never reads or modifies game memory** (`aces.exe`).
- It **never injects DLLs**.
- It **never hooks DirectX or Vulkan overlays**.
- It **never automates gameplay**.
- Optional live telemetry uses only Gaijin's standard local map endpoint (`127.0.0.1:8111`).
- UserSkins management only touches the skins folder you are permitted to use.

> [!NOTE]
> Gaijin sets and enforces its own rules, and those can change, so no third-party tool can promise how an account is treated. Anka Hub is designed to avoid everything anti-cheat systems look for, and you remain responsible for following the game's terms.

---

## Disclaimer

Anka Hub is an independent community project. It is **not affiliated with, endorsed by, or connected to Gaijin Entertainment**. War Thunder and all related assets are trademarks of Gaijin Entertainment.

---

<details>
<summary><strong>🇹🇷 Türkçe Özet</strong></summary>

<br>

**Anka Hub**, ANK4 Squadron topluluğunun geliştirdiği ücretsiz ve bağımsız bir War Thunder yardımcı uygulamasıdır (Windows x64).

**Özellikler:** Hangar ve araç kataloğu (sahip olunan, geliştirilmiş, araştırılan, favori ve nadir araçlar, kamuflaj takibi), BR hat planlayıcı, UserSkins merkezi, filo savaşları (SQB) istatistikleri, isteğe bağlı şifreli bulut senkronizasyonu, günlük otomatik yedekleme, SHA-256 doğrulamalı tek tıkla güncelleme ve Türkçe/İngilizce arayüz.

**Kurulum:** [Son sürümü](https://github.com/Dwalp4/anka-hub-releases/releases/latest) indirin, `AnkaHub_Setup_x.x.x.exe` dosyasını çalıştırın. Yönetici izni gerekmez; uygulama `%LOCALAPPDATA%\Programs\AnkaHub` klasörüne kurulur, verileriniz `%LOCALAPPDATA%\AnkaHub\data` içinde ayrı tutulur ve güncellemelerde korunur.

**SmartScreen uyarısı:** Ücretli kod imzalama sertifikası kullanılmadığı için ilk açılışta "Windows bilgisayarınızı korudu" uyarısı çıkabilir. **Ek bilgi → Yine de çalıştır** seçeneğini kullanın. Her sürümle birlikte gelen `.sha256` dosyasıyla indirmeyi doğrulayabilirsiniz.

**Güvenlik:** Oyun belleğini okumaz veya değiştirmez, DLL enjekte etmez, DirectX/Vulkan overlay'i kullanmaz, oyunu otomatikleştirmez. İsteğe bağlı canlı veri yalnızca Gaijin'in yerel harita adresini (`127.0.0.1:8111`) kullanır. Kuralları Gaijin belirler; hiçbir üçüncü taraf araç sonuç garantisi veremez.

**Sorumluluk reddi:** Anka Hub, Gaijin Entertainment ile bağlantılı değildir ve onun tarafından onaylanmamıştır. War Thunder ve ilgili tüm varlıklar Gaijin Entertainment'ın ticari markalarıdır.

</details>

---

<sub>Anka Hub was developed with AI-assisted coding and design workflows. We say so openly: the project is built, tested and maintained by the ANK4 Squadron community, and every release is published with a checksum so you can verify it yourself.</sub>
