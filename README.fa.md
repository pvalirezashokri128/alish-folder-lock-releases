<div align="center">

<a href="https://alish128.ir/alish-folder-lock/">
  <img src="docs/images/hero-banner.png" alt="Alish Folder Lock v1.0.0 — رمزگذاری سریع و چندپلتفرمه فولدر" width="100%" />
</a>

<h1>Alish Folder Lock — راهنمای جامع فارسی</h1>

<p><strong>نرم‌افزار اختصاصی، فوق‌سریع و چندپلتفرمه قفل و رمزگذاری فولدر از منوی کلیک راست</strong><br/>طراحی و توسعه انحصاری با زبان <strong>Rust</strong> توسط <strong>علیرضا شکری (alish)</strong> — <a href="https://alish128.ir">www.alish128.ir</a></p>

<p>
  <a href="https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-22C55E?style=flat-square&logo=github" alt="Release v1.0.0" /></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20XP--11%20%7C%20Linux%20%7C%20macOS-2563EB?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/cipher-AES--256--GCM%20%2B%20Argon2id-10B981?style=flat-square" alt="AES-256-GCM + Argon2id" />
  <img src="https://img.shields.io/badge/license-Proprietary%20Freeware-0F172A?style=flat-square" alt="Proprietary Freeware" />
</p>

<p>
  <a href="README.md">🇬🇧 English Guide</a> · <strong>🇮🇷 راهنمای فارسی</strong> · <a href="https://alish128.ir/alish-folder-lock/">🌐 صفحه رسمی و دانلود مستقیم (سرور ایران)</a> · <a href="https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/tag/v1.0.0">📦 دانلود نسخه v1.0.0</a>
</p>

</div>

> **مرکز رسمی انتشار باینری‌ها (بدون سورس کد):** نرم‌افزار **Alish Folder Lock** یک محصول **انحصاری و اختصاصی (Proprietary Freeware)** است؛ کد منبع به‌صورت خصوصی نگهداری می‌شود و تمامی حقوق مادی و معنوی آن متعلق به **علیرضا شکری (`alish` — `www.alish128.ir`)** است. فایل [`LICENSE`](LICENSE) را ببینید.

---

## معرفی کوتاه

یک فایل اجرایی مستقل (~۸۹۰ کیلوبایت) که کل محتوای فولدر — شامل **نام فایل‌ها (حتی فارسی و یونی‌کد)، ساختار پوشه‌ها، تاریخ ویرایش و مجوزهای اجرایی** — را با استاندارد **AES-256-GCM** و **Argon2id** درون یک فایل مستقل و قابل‌حمل **`.flk`** رمزگذاری می‌کند.

- **نصب فوق‌ساده در یک کلیک:** بدون نیاز به دسترسی Administrator یا `sudo`.
- **قابل‌حمل بین تمام سیستم‌عامل‌ها:** فولدری که روی ویندوز قفل می‌شود، با همان فایل `.flk` روی **لینوکس** و **مک** (و برعکس) باز می‌شود.
- **سرعت بسیار بالا روی فایل‌های حجیم:** معماری موازی Zero-Copy با سرعت **۲۳۵ MB/s در قفل** و **۳۰۵ MB/s در بازگشایی** روی NVMe.
- **کاملاً آفلاین و بدون هیچ وابستگی:** بدون `.NET`، پایتون، سرویس پس‌زمینه یا ارسال داده به هیچ سروری.

<p align="center">
  <img src="docs/images/ui-showcase.png" alt="نمای کلی رابط کاربری Alish Folder Lock" width="100%" />
</p>

---

## دانلود رسمی `v1.0.0`

| سیستم‌عامل | نام فایل | حجم | لینک مستقیم (سرور ایران) | GitHub Release |
| --- | --- | ---: | :---: | :---: |
| **ویندوز ۱۰ و ۱۱ (۶۴ بیتی)** | `alish-folder-lock-windows-x64.exe` | 890 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-x64.exe) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-x64.exe) |
| **ویندوز ۱۰ و ۱۱ (۳۲ بیتی)** | `alish-folder-lock-windows-x86.exe` | 829.5 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-x86.exe) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-x86.exe) |
| **ویندوز XP SP3 تا ۱۱ (۳۲ بیتی)** | `alish-folder-lock-windows-xp-to-11-x86.exe` | 857.5 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-xp-to-11-x86.exe) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-xp-to-11-x86.exe) |
| **لینوکس x86_64 (Static `musl`)** | `alish-folder-lock-linux-x86_64.tar.gz` | 396.8 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-linux-x86_64.tar.gz) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-linux-x86_64.tar.gz) |
| **لینوکس ARM64 (Static `musl`)** | `alish-folder-lock-linux-aarch64.tar.gz` | 359.3 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-linux-aarch64.tar.gz) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-linux-aarch64.tar.gz) |
| **مک یونیورسال (Intel + M1–M4)** | `alish-folder-lock-macos-universal.tar.gz` | 603.3 KB | [دانلود مستقیم](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-macos-universal.tar.gz) | [دانلود](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-macos-universal.tar.gz) |

<details>
<summary><strong>بررسی اختیاری اصالت فایل (ویژه کاربران فنی — SHA-256)</strong></summary>

برای استفاده عادی کافی است فایل را مستقیم از `alish128.ir` یا صفحه Release دریافت و اجرا کنید. فایل [`SHA256SUMS.txt`](https://alish128.ir/downloads/alish-folder-lock/SHA256SUMS.txt) برای مدیران سیستم در دسترس است:

| فایل | SHA-256 |
| --- | --- |
| `alish-folder-lock-windows-x64.exe` | `bd96b571fab1f24e0ee63185b8b0372d5d5c40bd4915162fef6b32ed9d042b22` |
| `alish-folder-lock-windows-x86.exe` | `efe3a3ac05803b72a4779aab661bd17fd078d03a986e1e138d46b80d2861a1cf` |
| `alish-folder-lock-windows-xp-to-11-x86.exe` | `e94f38a0598ab90e7b7204a538dc7e142ba166f137894c20b4aea46f806e2b11` |
| `alish-folder-lock-linux-x86_64.tar.gz` | `e48a214cd3168c43312169000828deade900300b036c71c215913843e3f9c9f5` |
| `alish-folder-lock-linux-aarch64.tar.gz` | `b9f73dd3fedbdc7a6c1a712eea8fc8cdc999587b9353d1176d34c4dd43b04e0e` |
| `alish-folder-lock-macos-universal.tar.gz` | `c21c6f226754225fd1576be99ab923c19b05fd766dbe9beac4a7033ee551d318` |

</details>

---

## آیکون‌های اختصاصی

<p align="center">
  <img src="docs/images/icons-dark.png" alt="آیکون اختصاصی نرم‌افزار و فایل .flk" width="90%" />
</p>

## راهنمای تصویری ویندوز

1. **نصب یک‌باره بدون ادمین:** فایل `.exe` را باز کرده و **`Install`** را بزنید. حذف نرم‌افزار هرگز فایل‌های `.flk` را پاک نمی‌کند.
   <p align="center"><img src="docs/images/setup.png" alt="پنجره نصب" width="540" /></p>
2. **قفل کردن فولدر:** کلیک راست روی پوشه ← **`Lock Folder`**، وارد کردن پسورد یا پین و تایید.
   <p align="center"><img src="docs/images/lock.png" alt="پنجره Lock Folder" width="500" /></p>
3. **بازگشایی `.flk`:** دابل‌کلیک روی فایل `.flk` (یا کلیک راست ← **`Unlock Folder`**). در صورت اشتباه بودن رمز، پنجره بلافاصله می‌لرزد و چیزی روی دیسک نوشته نمی‌شود.
   <p align="center"><img src="docs/images/unlock.png" alt="پنجره Unlock Folder" width="500" /></p>
4. **حالت پرتابل (USB):** فایل `.exe` را کنار فایل `.flk` روی فلش نگه دارید و پوشه یا فایل `.flk` را با Drag & Drop روی آن بکشید.

## راهنمای لینوکس و مک

**لینوکس (تمامی توزیع‌ها — Static `musl`):**
```sh
tar -xzf alish-folder-lock-linux-x86_64.tar.gz
chmod +x alish-folder-lock-linux-x86_64
./alish-folder-lock-linux-x86_64 install
```
پشتیبانی از **Nautilus**، **Caja**، **Nemo** و **Dolphin (KDE 5/6)** به‌همراه `zenity` / `kdialog` و حالت SSH ترمینال (`stty -echo`).

**مک (macOS Universal: Intel + Apple Silicon M1–M4):**
```sh
tar -xzf alish-folder-lock-macos-universal.tar.gz
chmod +x alish-folder-lock-macos-universal
xattr -d com.apple.quarantine alish-folder-lock-macos-universal
./alish-folder-lock-macos-universal install
```

---

## معماری امنیتی و بنچمارک سرعت

<p align="center">
  <img src="docs/images/architecture.png" alt="نمودار معماری ALISHFLK v1" width="100%" />
</p>

| سناریو (i5-7300U + NVMe SSD) | زمان Argon2id | سرعت قفل | سرعت بازگشایی |
| --- | ---: | ---: | ---: |
| **فایل ۵۱۲ مگابایتی (`4 MiB` Zero-Copy)** | ~174 ms | **235 MB/s** (`2.176 s`) | **305 MB/s** (`1.678 s`) |
| **فولدر ترکیبی ۱۲۸.۸ مگابایتی** | 173.9 ms | **138 MB/s** | **127 MB/s** |

<details>
<summary><strong>نکات فنی نصب و سازگاری</strong></summary>

- در اولین اجرا روی ویندوز، تا زمان افزودن گواهی تجاری Code Signing، ممکن است ویندوز پیام *More info → Run anyway* نمایش دهد.
- نسخه `windows-xp-to-11-x86` با زیرسیستم بومی `PE 5.01` ساخته شده و روی ویندوز ۱۰ تست شده است؛ برای سیستم‌های قدیمی XP/7 واقعی تست اولیه روی ماشین مجازی توصیه می‌شود.
- هیچ در پشتی یا کلید بازیابی وجود ندارد؛ در صورت فراموشی رمز، فایل `.flk` قابل بازیابی نیست.

</details>

---

## لینک‌های رسمی

- 🌐 **صفحه رسمی و دانلود مستقیم (ایران):** [https://alish128.ir/alish-folder-lock/](https://alish128.ir/alish-folder-lock/) (`www.alish128.ir`)
- 🇬🇧 **English Guide:** [README.md](README.md)
- 🐛 **گزارش باگ و پیشنهاد:** [Issues](https://github.com/pvalirezashokri128/alish-folder-lock-releases/issues)
- © **۲۰۲۶–۲۰۲۷ علیرضا شکری (`alish`) — تمامی حقوق محفوظ است** (`info@alish128.ir`)
