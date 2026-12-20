# ⚡️ BlackBullet2

> **Pure Native C++23 & Qt 6.12 Desktop Suite** — Engineered from the ground up for speed, low memory footprint, modern TLS fingerprinting, and native extensibility.
>
> *Official public distribution repository — compiled installers, portable packages, and checksums only (source code is kept private).*

---

## 📊 BlackBullet2 vs OpenBullet2 — At a Glance

### Performance Highlights *(project benchmarks)*
- ⚡ **82% less CPU time** than OpenBullet2
- 💾 **Over 2x less RAM** — **~35 MB idle RAM**
- 🚀 **3x faster** overall execution speed
- ⏱️ **1,000,000-line non-request wordlist check in ~2 seconds** with just **8 bots**
- 🖥️ **Pure C++23 & Qt 6.12 Widgets** — zero .NET desktop UI overhead

### Key Capabilities
- 🌐 **5 HTTP/TLS engines** + **900 verified human profiles**
- 🧱 **300+ native blocks** (Protobuf, JSON, full UDP suite, TOTP, Modern Crypto, Cookies)
- 🔍 **Integrated 5-mode Path Finder** (LR, CSS, XPath, JSON, Regex) & **5-mode ByteArray inputs** (`T` / `</>` / `HEX` / `B64` / `(x)`)
- 🧪 **Config Test Cases** & live **Problems** validation
- 🗂️ **Multi-select, visual block & job groups**, redesigned **Select Config**, & smart **KeyCheck Priority**
- 🔒 **Author-locked `.opk` export** (run in Multi-Run Jobs only, blocking viewing/editing)
- 🏎️ **Compiled C++ Pipeline Mode** + inline **Stack `Cpp` block**
- 🐍 **Bundled Python (Native)** + pooled **C# / Node.js / Python** workers
- 🧩 **Signed Native C++ Plugin SDK (ABI v1)** with pre-load security
- 🌍 **9 UI languages** + Dark & Light theme studio

---

## 📥 Latest Release — `v2.0.7` (2026-12-20)

Download installers from **[GitHub Releases](https://github.com/imrroot/BlackBullet2/releases/latest)**:

| Artifact | Platform | Size | SHA-256 |
|---|---|---:|---|
| `BlackBullet2-2.0.7-win-x64.msi` | Windows 10/11 (x64) | 57.3 MiB | `7C8C0815CB7F5CEC0B3E38EE06FC160710027847713507FD16A1263A48451299` |
| `BlackBullet2-2.0.7-win-x64-portable.zip` | Windows 10/11 (x64 Portable) | 72.9 MiB | `DF1D0410E4163981F57D92D28EA66DAC421F18A53711D59CC44068FEBEE08FE3` |

### 💻 Windows Installation
- **Requirements:** 64-bit Windows 10 version 1809 (`17763`) or later.
- **MSI Installer:** Double-click `BlackBullet2-2.0.7-win-x64.msi` to install per-user under `%LOCALAPPDATA%\Programs\BlackBullet2` (supports custom folder + optional Desktop shortcut). Your `UserData` folder survives upgrades, repairs, and uninstalls.
- **Portable ZIP:** Extract `BlackBullet2-2.0.7-win-x64-portable.zip` into any writable folder and launch `BlackBullet2.exe`.
- **Verify SHA-256 (PowerShell):**
  ```powershell
  Get-FileHash .\BlackBullet2-2.0.7-win-x64.msi -Algorithm SHA256
  ```

> ⚠️ **Beta & Config Compatibility Notice:** BlackBullet2 is currently in Beta. Compatibility with some OpenBullet 2 configs (especially C#, LoliCode, or Script blocks) is still evolving — always test configs in **Config Stacker** before running a job.

---

## 🔥 What Makes BlackBullet2 Different from OpenBullet2 (Main)?

### ⚡️ Pure Native C++23 & Qt 6.12 Engine
- 🛠️ Built natively in **C++23 + Qt 6.12 Widgets** — zero .NET desktop UI overhead, zero QSS stylesheet bloat (`ThemeProxyStyle`), with native **Windows (x64)** & **Linux (CachyOS/Arch)** support.
- 💾 **~35 MB idle RAM**
- 📉 **~82% less CPU time** & **over 2x less memory**
- ⏱️ **~3x faster** — **1,000,000-line** non-request wordlist check in **~2 seconds** with just **8 bots** *(ideal for heavy parsing, crypto, and offline list processing)*.

### 🌐 5 Optimized HTTP & TLS Engines + 900-Profile Human Pool
- 🔌 **5 Selectable Engines** (per block or global): **AzureTLS**, **Rustls**, **Curl (`curl-impersonate`)**, **QtNetwork**, and **Native** (raw socket).
- 🧬 **900 Verified Human Profiles** *(+ custom JSON overrides via `UserData/Profiles/custom_profiles.json`)*: Locks TLS/HTTP2/HTTP3 fingerprints to matching OS, device, browser version, Client Hints, locale, and native header ordering (`Random*` / `pool:<id>` selectors, sticky per-bot or per-request rotation).
- 🛡️ **Full Modern TLS Control:** JA3 / JA4 diagnostics, Post-Quantum (PQ) key exchange, ECH, custom cipher suites / GREASE / extension permutation, custom SNI, and **ClientHello fragmentation** (`tcp`, `sni`, `tls_record`, `both`).

### 🧱 Expanded Native Block Library (300+ Built-in Blocks)
- 📦 **Serialization (2):** `Protobuf Serializer` & `Protobuf Deserializer` (schema imports, inheritance, Well-Known Types, raw wire decode, auto-formatting, and RSA encryption modes).
- 🧩 **JSON Functions (8):** `JsonGet`, `JsonSet`, `JsonRemove`, `JsonMerge`, `JsonMinify`, `JsonPrettify`, `JsonKeys`, `JsonLength`.
- 🎭 **Fake Data (15):** `PhoneCountry`, `StringRandomString`, plus 13 dedicated generators (`Email`, `FullName`, `FirstName`, `LastName`, `StreetAddress`, `City`, `State`, `ZipCode`, `PhoneNumber`, `Uuid`, `Number`, `Date`, `String`).
- ✂️ **String, Compression & Query Helpers:** `RegexReplace`, `RegexSplit`, `RegexExtractAll`, `RegexMatchCount`, `BuildQueryString`, `ParseQueryString`, `Slugify`, `StripHtmlTags`, `SubstringBetween`, `MaskSensitive`, `FormatNumber`, `TrimStart`/`TrimEnd`, `Gzip` & `Deflate` compress/decompress.
- 🔐 **Modern Crypto & 2FA:** `GenerateTOTP`, `TOTPSecondsRemaining`, `AES-GCM Encrypt/Decrypt`, `HKDF`, `X25519` key derivation, `CryptoRandomBytes`, `AWS4Signature`, `Scrypt`, `RSA`, `PBKDF2`, `XOR`.
- 🍪 **Cookie Jar & System Utility (4+):** `GetCookie`, `SetCookie`, `DeleteCookie`, `ExportCookies`, plus `GetHWID` and `Cwd`-restricted file I/O blocks.
- 📡 **Full UDP Suite (`Requests → Udp`) & 5-Mode ByteArray Inputs:** `UdpConnect`, `UdpBind`, `UdpSend`, `UdpSendBytes`, `UdpRead`, `UdpReadBytes`, `UdpSendRead`, `UdpSendReadBytes`, and `UdpDisconnect`, alongside 5-mode binary inputs (`T`, `</>`, `HEX`, `B64`, `(x)`).
- 🃏 **Separated Operation Cards:** Expanded composite blocks into searchable `180×56` cards with dedicated inputs and `…Output` defaults (backward-compatible with legacy `.opk` configs).

### 🔥 ConfigStacker Productivity, Jobs & Debugging
- 🗂️ **Multi-Select & Visual Groups:** Select multiple blocks in ConfigStacker or Multi-Run jobs on **JobPage** (`Ctrl+G`) to organize into collapsible visual groups with custom names & colors, alongside the redesigned **Select Config** dialog with search, filters, and preview.
- 🔒 **Export Locked Config (`.opk`):** Share author-locked configs that run in **Multi-Run Jobs** only while blocking opening, editing, debugging, or re-authoring.
- 🔍 **Integrated Multi-Mode Path Finder:** Test **LR**, **CSS**, **XPath**, **JSON**, and **Regex** selectors right inside the Debugger on auto-detected block/HTTP outputs (or pasted text) and apply straight to a Parse block.
- 🎯 **Smart KeyCheck Priority Control:** Set per-keychain priority (`General`, `Continue`, `Jump` to a block with optional delay, or `Stop`) with full `Environment.ini` custom status support.
- 🧪 **Config Test Cases (`Tools → Test cases`):** Save repeatable inputs and expected statuses, variables, and captures — verified across Debug & MultiRun cores alongside live **Problems** validation.
- 🎨 **Theme Studio & 9 Languages:**
  - 🌍 English, Russian, Italian, French, Spanish, Dutch, German, Simplified Chinese, Hindi
  - 🌗 Dark + **Daylight / Paper / Mint** light templates, custom logo opacity/background, and customizable block colors, groups & ordering.

### ⚙️ Multi-Runtime Scripting, C++ Compilation & Native Plugin SDK
- 🏎️ **Compiled C++ Pipeline Mode + Inline Stack `Cpp` Block:** Author configs in C++ or run inline C++ directly in the Stack via a pooled resident C++ worker runtime for native machine-speed execution.
- 🐍 **Bundled Python (Native) + Pooled Workers:** Embedded Windows x64 Python works out of the box with zero setup, plus pooled resident workers for **C#** (`AssemblyLoadContext`), **Node.js**, and **external Python** (`abi3t`, `.pth`, ESM, and auto-loaded dependencies).
- 🧩 **Native C++ Plugin SDK (ABI v1) & Pre-Load Security:**
  - Built-in project generator, CMake build & external DLL bundling
  - Release auto-stripping & `blackbullet2_obf.h` string/IAT obfuscation
  - **Pre-load RSA-PSS-SHA256 signing** (blocks untrusted/unsigned DLLs before `DllMain`) + **DPAPI Local Dev tier** for testing your own builds on the same PC

---

## 📜 Release History

See [CHANGELOG.md](CHANGELOG.md) for the complete version-by-version changelog.

---

## 💬 Community & Credits

- ❤️ **All Respect to Ruri** — Developer of OpenBullet 2, whose pioneering work inspired BlackBullet2.
- 👨‍💻 **Main Developer:** [@MrRooot](https://t.me/MrRooot)
- 📢 **Official Channel:** [t.me/BlackBullet2](https://t.me/BlackBullet2)
- 👥 **Community Group:** [t.me/blackbulletgroup](https://t.me/blackbulletgroup)
- 🧪 **Special Thanks — Testing:** [@stush80](https://t.me/stush80) · [@DrHex8](https://t.me/DrHex8) · [@KZ9009](https://t.me/KZ9009)

---

## ☕ Support BlackBullet2

BlackBullet2 is developed and maintained independently for the community:

- **ETH (Ethereum):** `0x405Ac3ECAbfF883c6e5e03913Eb48e5a72603452`
- **LTC (Litecoin):** `ltc1qhsa469ug6zqhx3xqgutjhpdrmlg28fn9dx858f`
- **TON (Toncoin):** `UQBV_3pzOGnpeVqAnNMgcAmmXFdrkNmlogsJ_1qnI_n7VeXy`
- **BNB (BNB Chain):** `bnb1l5xaekqs7g7txvwt57grhpeaq9qewv0pvfesek`
- **USDT (ERC-20):** `0x405Ac3ECAbfF883c6e5e03913Eb48e5a72603452`
- **USDT (TRC-20):** `TENHrpXoe6w1u5V56stvaU9kiTUkTWBYD2`
