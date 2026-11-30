[README (1).md](https://github.com/user-attachments/files/35644433/README.1.md)
<div align="center">

# 🐎 TULPAR

**Free, independent War Thunder companion for Windows: hangar, squadron intel, live match tracking and tactical tools in one app.**

*In ancient Turkic mythology, the Tulpar is a winged war horse — a symbol of power on both land and air, just like the fight you play every day.*

[![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6?logo=windows&logoColor=white)](https://github.com/Dwalp4/anka-hub-releases/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/Dwalp4/anka-hub-releases?label=latest%20release&color=2ea043)](https://github.com/Dwalp4/anka-hub-releases/releases/latest)
[![SHA-256 Verified](https://img.shields.io/badge/SHA--256-verified%20releases-4c1?logo=checkmarx&logoColor=white)](#verify-your-download)
[![Anti-Cheat Safe by Design](https://img.shields.io/badge/Anti--Cheat-outside%20the%20game%20process-8957e5)](#anti-cheat--ban-safety)
[![Free & Independent](https://img.shields.io/badge/Free%20%26%20Independent-community%20project-orange)](#disclaimer)

[**⬇ Download the latest release**](https://github.com/Dwalp4/anka-hub-releases/releases/latest)

</div>

---

## About

**TULPAR v2.0.0** is a community project by the **ANK4 Squadron**. It brings your hangar, squadron battle statistics, opponent scouting, live match tracking and tactical references into a single desktop app, with an English and Turkish interface you can switch between instantly.

This repository is the **official public download and auto-updater channel**. It contains the compiled Windows installers and their SHA-256 checksums. Source code is hosted separately.

> [!NOTE]
> **Formerly Anka Hub — seamless upgrade, your hangar and data stay intact.**
> To keep automatic updates working from older versions, the installer name (`AnkaHub_Setup_x.x.x.exe`), install folder (`%LOCALAPPDATA%\Programs\AnkaHub`) and data folder (`%LOCALAPPDATA%\AnkaHub\data`) are unchanged. Just update and carry on.

---

## Features

| | Module | What it does |
| :-: | --- | --- |
| 🛩️ | **Hangar & Vehicle Catalog** | Track owned, spaded, researching, favorite and rare vehicles across all nations. |
| 🔎 | **Squadron Scout** | See opposing 8v8 team clusters for the active BR week, with identical vehicles grouped in one list, a ±3.0 BR backup-lineup filter, Meta BR tier color highlights and one-click copy to Discord. |
| 📊 | **SQB [ANK4] Stats & Score Hub** | MVP leaderboard cards, a sortable visual K/D/A table, friendly-fire (`TK`) tracking, a past-season archive selector and an opponent H2H summary. Click any match for a detailed 16-player scoreboard (MVP badge, duration, one-click Scout of the opponent). Includes the VDS automatic seasonal BR calendar, a Squadron Readiness Matrix and one-click SQB → Hangar vehicle transfer. |
| 📡 | **Live Match** | Live air and ground telemetry through Gaijin's local `127.0.0.1:8111` map endpoint (no chat or memory reading), verified per-vehicle automatic K/D/A and assist tracking, and a K/D trend chart. |
| 🎯 | **Tactical Tools** | Air-to-air missile guide, base bombing load calculator and an ordnance catalog. |
| ⚖️ | **BR Lineup Planner** | Build and manage balanced Battle Rating lineups. |
| ☁️ | **Cloud Profile, Backup & System** | Optional encrypted cloud profile and sync, Discord Rich Presence, automated daily local backups, a one-click auto-updater with mandatory SHA-256 verification, and instant Turkish / English switching. |

---

## Installation

1. Open the [latest release](https://github.com/Dwalp4/anka-hub-releases/releases/latest).
2. Download `AnkaHub_Setup_x.x.x.exe` (Windows x64).
3. Run the installer and follow the setup wizard.

| | |
| --- | --- |
| **Administrator rights** | Not required (no UAC prompt) |
| **Install location** | `%LOCALAPPDATA%\Programs\AnkaHub` |
| **Your data and settings** | `%LOCALAPPDATA%\AnkaHub\data`, stored separately and preserved across updates |
| **Uninstall** | Clean uninstaller included, with an optional prompt to keep or remove local cache and data |

### Windows SmartScreen notice

TULPAR is a free, independent, non-commercial project and does not use a paid code-signing certificate. On first launch, Windows SmartScreen may show **"Windows protected your PC"**.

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

TULPAR is built to stay entirely outside the game process:

- It **never reads or modifies game memory** (`aces.exe`).
- It **never injects DLLs**.
- It **never hooks DirectX or Vulkan overlays**.
- It **never automates gameplay**.
- Live telemetry uses only Gaijin's standard local map endpoint (`127.0.0.1:8111`).

> [!IMPORTANT]
> Gaijin sets and enforces its own rules, and those can change, so no third-party tool can promise how an account is treated. TULPAR is designed to avoid everything anti-cheat systems look for, and you remain responsible for following the game's terms.

---

## Disclaimer

TULPAR (formerly Anka Hub) is an independent community project. It is **not affiliated with, endorsed by, or connected to Gaijin Entertainment**. War Thunder and all related assets are trademarks of Gaijin Entertainment.

---

<details>
<summary><strong>🇹🇷 Türkçe Özet</strong></summary>

<br>

**TULPAR v2.0.0** (eski adıyla Anka Hub), ANK4 Squadron topluluğunun geliştirdiği ücretsiz ve bağımsız bir War Thunder yardımcı uygulamasıdır (Windows x64). Eski Türk mitolojisindeki kanatlı savaş atı Tulpar, kara ve hava gücünün birleşimini simgeler.

**Özellikler:**
- **Hangar & Araç Kataloğu:** Tüm ülkelerde sahip olunan, fullenmiş, araştırılan, favori ve nadir araç takibi.
- **Rakip Filo Scout:** Aktif BR haftasındaki rakip 8v8 takım kümeleri, aynı araçları gruplayan liste, ±3.0 BR yedek lineup filtresi, Meta BR tier renk vurguları ve tek tıkla Discord'a kopyalama.
- **SQB [ANK4] İstatistik & Puan Merkezi:** MVP liderlik kartları, sıralanabilir görsel K/D/A tablosu, dost ateşi (`TK`) takibi, geçmiş sezon arşivi, Rakip H2H özeti, maça tıklayınca açılan 16 oyunculu detaylı skor tablosu (MVP rozeti, süre, rakibe tek tıkla Scout), VDS otomatik sezonluk BR takvimi, Filo Hazırlık Matrisi ve tek tıkla SQB → Hangar araç aktarımı.
- **Canlı Maç:** Gaijin'in yerel `127.0.0.1:8111` harita/telemetri portu üzerinden (sohbet veya bellek okumadan) canlı uçuş/kara telemetrisi, doğrulanmış araç bazlı otomatik K/D/A ve asist takibi, K/D trend grafiği.
- **Araçlar:** Hava füzeleri rehberi, bombalama yükü hesaplayıcı ve mühimmat kataloğu.
- **BR Lineup Planlayıcı:** Dengeli BR dizilimleri oluşturma ve yönetme.
- **Bulut Profil, Yedekleme & Sistem:** İsteğe bağlı şifreli bulut profili ve senkronizasyon, Discord Rich Presence, günlük otomatik yerel yedekleme, SHA-256 doğrulamalı tek tıkla otomatik güncelleyici ve anlık Türkçe / İngilizce dil desteği.

**Kurulum:** [Son sürümü](https://github.com/Dwalp4/anka-hub-releases/releases/latest) indirin, `AnkaHub_Setup_x.x.x.exe` dosyasını çalıştırın. Yönetici izni gerekmez. Eski sürümlerden sorunsuz güncelleme için kurulum dizini `%LOCALAPPDATA%\Programs\AnkaHub`, veri dizini `%LOCALAPPDATA%\AnkaHub\data` olarak korunmuştur; hangarınız ve verileriniz güncellemede olduğu gibi kalır.

**SmartScreen uyarısı:** Ücretli kod imzalama sertifikası kullanılmadığı için ilk açılışta "Windows bilgisayarınızı korudu" uyarısı çıkabilir. **Ek bilgi → Yine de çalıştır** seçeneğini kullanın. Her sürümle birlikte gelen `.sha256` dosyasıyla indirmeyi `Get-FileHash .\AnkaHub_Setup_x.x.x.exe -Algorithm SHA256` komutuyla doğrulayabilirsiniz.

**Güvenlik:** Oyun belleğini (`aces.exe`) okumaz veya değiştirmez, DLL enjekte etmez, DirectX/Vulkan overlay'i kancalamaz, oyunu otomatikleştirmez. Canlı veri yalnızca Gaijin'in yerel harita adresini (`127.0.0.1:8111`) kullanır. Kuralları Gaijin belirler ve değişebilir; hiçbir üçüncü taraf araç hesap güvenliği garantisi veremez.

**Sorumluluk reddi:** TULPAR, Gaijin Entertainment ile bağlantılı değildir ve onun tarafından onaylanmamıştır. War Thunder ve ilgili tüm varlıklar Gaijin Entertainment'ın ticari markalarıdır.

</details>

---

<sub>TULPAR was developed with AI-assisted coding and design workflows. We say so openly: the project is built, tested and maintained by the ANK4 Squadron community, and every release is published with a checksum so you can verify it yourself.</sub>
