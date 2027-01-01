# Changelog

All notable changes to BlackBullet2 desktop releases are documented in this file.

## [2.0.10] — 2027-01-01

### Remote Configs, Encrypted Vault & Protected Config Hardening
- **OpenBullet2 Remote Configs:** Added OpenBullet2 remote config support with `ConfigPage` column synchronization and opaque `.bbr` remote bundle packaging.
- **Encrypted Credential Vault:** Protected stored credentials at rest with streaming vault storage and safe export.
- **Author-Locked `.opk` Hardening:** Hardened and optimized author-locked `.opk` and remote config execution while keeping UI and error messages strictly user-facing.

### Proxied CPM, ProxyPool & 5-Engine Optimization
- **Exclude Bad Proxies on Reload:** Added the **Exclude bad proxies on reload** option across `ProxyPool` and `JobOptions`.
- **ProxyPool Scheduling & In-Flight Safety:** Prevented `ProxyPool` reloads while busy proxies remain in flight, eliminated wave-tail stalls, scaled async dispatch, and bypassed the Qt SOCKS5 relay when direct handling applies.
- **Cumulative Proxy Timeout & Deadline Enforcement:** Enforced cumulative proxy `connectTimeout` across proxy handshake phases and tightened proxied request deadlines across `SystemNet`, `Native`, `Rustls FFI`, `Curl`, and `AzureTLS`.
- **5-Engine Proxied Throughput & Race Fixes:** Cached the Rustls platform certificate verifier, bounded Rust TLS handshakes, optimized async C# scripts, added DNS caching and Curl proxy classification, drained `SystemNet` lanes cleanly, and resolved async bridge races across core, proxy pool, live view, and HTTP hot paths.

### ConfigStacker Settings, OB2 Import & Jobs UI
- **Custom Inputs & Resources:** Fixed and expanded **ConfigStacker → Settings → Custom Inputs** and **Resources** validation, serialization, runtime behavior, and editor UI.
- **OB2 Import & Script Prewarm:** Fixed OpenBullet 2 `MaximumCPM` import and added single-flight C# Script prewarm.
- **JobOptions Wrapping:** Wrapped long pending retry indices and labels inside `JobOptionsDialog`.

### BlackBullet2 Hub Previews & 5,000+ Item Scaling
- **Capture Example Previews:** Added Hub config card and drawer `capture_example` previews and removed duplicate capture boxes when markdown already displays examples.
- **Large Catalog Performance & Fixes:** Fixed Hub C++/QML audit issues and scaled Hub catalog browsing for 5,000+ items per channel.

## [2.0.9] — 2026-12-26

### 🧩 Native Plugin ABI v2, 8-Lane Async Runtime & Host API

- **Native Plugin ABI v2 (`blackbullet2_plugin_v2.hpp`):** Added opt-in C/C++23 ABI v2 (`BlockInfoV2`, `BB2Value[]`, `BB2OutputSink`) with zero per-call JSON overhead and zero-Base64 `BB2_VAL_BYTES`, while preserving 100% ABI v1 compatibility.
- **Host Block & Plugin Reuse (`BB2HostApi`):** Exposed O(1) cached host handles (`HttpRequest`, `TlsApiForwarder`, `Parse`, `Crypto*`, `Tcp*`, `Udp*`, `Dns*`, `Ws*`, `Ftp*`, `Imap*`, `Pop3*`, `Smtp*`, `Ssh*`, `Delay`, utilities) and generation-aware `bb2::cachedPlugin` cross-plugin calls inheriting proxy, cookies, HTTP engine, logger, and cancellation with cycle/depth/trust-tier enforcement.
- **3 Multi-Run Execution Lanes & Hardenings:** Added `FAST_INLINE` (zero-hop inline CPU), default sync ABI v2, and 8-lane `QCoro::Task` `ASYNC` execution (`~8x` lower async bot RAM via 2 KiB inline arenas), RCU catalog snapshots, L1/L2 `PreparedPluginPlan` caching, strict host/slot validation, rich ABI v1/v2 input types, lazy options drawer, `Plugins/<Subgroup>` categorization in **Add Block**, and fixed **Plugins** table interactive column resizing.

### 🛒 BlackBullet2 Hub: Tools, Themes & App Auto-Updates

- **External Tools & Themes Marketplaces:** Added **External Tools** (SHA-256 + `tool.json` verification, dependency bundling modal, additive `Environment.ini` merge with deduplication/conflict warnings) and **Themes** channels alongside **Configs** and **Plugins** inside a unified **Installed** manager with sorting and favorites.
- **Plugin Builder Helpers & Avatars:** Added **Templates…** (including ABI v2 starter templates and real WinHTTP requests), **JSON Helper**, **Optimize Guide** advisor, **Release ZIP** packager, ABI v1/v2 & Execution Lane selectors, `bytes` fields, `author_logo_url` + `telegram_channel` plugin cards, and memory-bounded asynchronous `HubAvatarProvider` logo caching; removed the Hub bottom status bar, fixed icon dialog clipping, optimized Hub for large catalogs (2,000 configs / 100 themes / 500 plugins), and hid the experimental AI / MCP Settings card for this release.
- **Pinned GitHub App Updates:** Added deferred update checking, push notifications, and SHA-256-verified streaming installer/portable downloading pinned to official BlackBullet2 GitHub releases in both `BlackBullet2` and `BlackBullet2 Hub`.

### 🌐 CDP Browser Pool, Async Protocols, `TlsApiForwarder` & `ImageToBase64`

- **Worker-Slot Browser Reuse Pool & Async CDP:** Added pooled headless Chromium reuse (`Target.createBrowserContext`) across Multi-Run jobs with flattened CDP sessions, lean browser flags, batched mouse/key input events, `QCoro` non-blocking automation lanes, zero-thread loopback `LocalWs`, and elimination of WebSocket reader threads and blocking launches.
- **Async Request Protocol Families:** Migrated non-HTTP Request protocol blocks (`Tcp*`, `Udp*`, `Ws*`, `Ftp*`, `Imap*`, `Pop3*`, `Smtp*`, `Ssh*`, `Dns*`) onto `QCoro::Task` awaitables and hardened Multi-Run execution.
- **New `ImageToBase64` Block & `TlsApiForwarder` Rename:** Added `ImageToBase64` under **Functions → Conversion** (`http(s)://`, `file://`, `data:`, local file input, magic-byte format detection, and working-directory save toggle, optimized with SSSE3 encoding, HTTP keep-alive reuse, and parallel disk saves); renamed `ExternalTlsRequest` cleanly to **TLS API Forwarder** (`TlsApiForwarder`).
- **Proxy Pipeline, Compatibility & UI Theme Polish:** Fixed and optimized the proxy pipeline across GUI, core, connectors, and all 5 HTTP engines; improved Data Rules validation and legacy/OB2 `.opk` import bindings (with on-demand C# shims) and script dependency loading across C#, Python, and Node.js; added custom accent rails to KeyCheck (`Plum/Purple` default for `BAN`); and unified semantic theme roles across Create Config, `JobOptionsDialog`, and sibling dialogs.

---

## [2.0.8] — 2026-12-23

### 🧩 BlackBullet2 Hub Companion App (`BlackBullet2Hub`)

- **Standalone Hub App & Start Menu Integration:** Added **BlackBullet2 Hub** (`BlackBullet2Hub.exe`), a Qt Quick companion app packaged in the installer/portable builds alongside a streamlined minimal **Plugins** page in the main desktop app.
- **Configs & Plugins Marketplace:** Browse and download community configs and signed plugins with 3-column paginated cards, theme-aware Markdown descriptions, author logos and badges, Telegram channel tags, forum links, `Free` pills, and a publish CTA.
- **Interactive C++ Plugin Builder:** Authored native C++ plugins with a live C++/CMake syntax-highlighted editor and IntelliSense, category selector, color picker, editable `blackbullet2_obf.h` (`BB2_OBF_KEY` / `BB2_OBF_SEED`), multiline/structured `EditorBox` parameters, cached toolchain discovery, and one-click builds.
- **Native Theme/Language Sync & ~69% Lower Hub RAM:** Added native Windows DWM titlebar theming, live 9-language & theme synchronization, vector icons, crisp HiDPI branding, `About & Support` tab, and cut Hub memory usage by **~69%** via the 2D Software renderer default, lazy-loaded tabs, bounded 4 MB pixmap / 8 MB image caches, and deferred `HeapCompact`.

### 🌐 HTTP/TLS Profiles, `ExternalTlsRequest` & ConfigStacker Performance

- **1,000 Wire-Unique Verified Human Profiles:** Upgraded **AzureTLS**, **Rustls**, **CurlImpersonate**, **QtNetwork**, and **Native** engines and expanded the bundled profile pool (`VerifiedProfilePool`) to **1,000 wire-unique profiles**, while preserving HTTP/TLS hot-path optimizations.
- **New `ExternalTlsRequest` Block (`Requests`):** Added a dedicated external TLS API forwarder block featuring a flexible JSON schema engine (filters, conditionals, variables, arrays, fallback paths), full-width structured inspector tabs, 52 variable-mode toggleable inputs, default/array headers, cookie/proxy template forwarding, empty Basic auth support, and debugger logging.
- **ConfigStacker Latency & RAM Optimization:** Reduced RAM usage and inspector/debugger UI latency across HTTP engine resolved-profile lookups, `DebugLogFormatter`, and `PathFinder`.

### 🔁 Multi-Run Checkpoint/Resume, Memory & SQLite Compaction

- **Gap-Free Checkpoint/Resume & Abort Result Delivery:** Implemented gap-free Multi-Run job checkpointing and resume with reliable in-flight result delivery on pause or abort, plus hardened hit persistence, `ProxyCheckJob` flushes, `DataPools`, and `Monitor` UUIDs.
- **Status & Proxy Pool Leak/Stall Fixes:** Eliminated Multi-Run status memory leaks (`ProxyPool` queue, `Hit` proxy pinning, DB writer, `SystemNet`), fixed proxy pool stalls and reload counter corruption, fixed live bot empty-proxy flashes, fixed the `JobPage` `ToCheck` filter, and hardened `FileSystemHitOutput` guards.
- **Automatic SQLite Compaction:** Added automatic SQLite freelist (`PRAGMA auto_vacuum` / vacuum/compaction) and WAL checkpointing on startup, shutdown, and bulk deletes.

### 💻 LoliCode Interpolation, Script Auto-Sync & Compatibility

- **LoliCode `$...` String Interpolation:** Added support for `$...` interpolated strings across `LOG`, `CLOG`, `SET`, `IF`, list, and dictionary statements.
- **Mixed LoliCode / C# Splitting & Import Warnings:** Automatically split mixed LoliCode directives and C# statements into separate Stack blocks on legacy `.opk` import, **Apply to Stack**, **Run LoliCode**, and save; persisted dismissed legacy import warnings across saves without re-running the importer.
- **Script Auto-Sync Helpers & Capture Wiring:** Added opt-in optimized Script auto-sync variables and `GetVar` / `SetVar` / `Capture` helpers across Script runtimes; fixed `Parse` and `Script` capture flags, settings/block capture key mismatches, `BlockInspectors` fallback keys, and added `WaitForElement` detached state handling.
- **Native RDP Plugin Example (`Rdp.Connect` / `Rdp.Inspect`):** Added a multi-run-optimized native C++ RDP example plugin with CredSSP/NLA v6, raw NTLM, X.509 certificate handling, and proxy support.

---

## [2.0.7] — 2026-12-20

### 🔒 Author-Locked Configs, Jobs, and UI Redesign

- **Export Locked Config (`.opk`):** Added author-locked config export directly in **ConfigStacker**. Locked `.opk` archives execute inside **Multi-Run Jobs** only while blocking opening, inspecting, editing, debugging, or re-authoring in **Configs** and **ConfigStacker**.
- **Redesigned Select Config Dialog:** Rebuilt `JobOptionsDialog` with live search by config name/author/category, category and sort filters, clean config cards with metadata/block badges, and a right-hand details preview panel.
- **Visual Job Groups on JobPage:** Added collapsible colored job groups (`Group` / `Ctrl+G`, **Collapse/Expand All**, custom group colors, aggregated Running/Paused/Hits/Fails/Custom/ToCheck/CPM/Errors counters, and group context actions).
- **Proxy Table Sorting & Plugin Block Swatches:** Added SQLite-backed ASC/DESC sorting across all **Proxies** table columns and added interactive color preview swatches and color pickers to the **Plugins** block table.

### ⚡ HTTP Engines: CPU, RAM & Thread Optimization (All 5 Engines)

- **Multi-Run Retry Spike Elimination:** Fixed retry key allocations, CPM/thread storms, AzureTLS HTTPS connection/GOAWAY session leaks, HTTP/2 frame scratch buffers, TLS handshake state retention (`uTLS` `UConn` release), `GOGC=25` / `GOMAXPROCS` caps, zstd concurrency, and async double-copy overhead.
- **Engine-Wide Efficiency:** Optimized channel/buffer sizing, pooled worker lanes (`SystemNet`, `RuriLibHttp`, `CurlImpersonate`, `Rustls`, `AzureTLS`), shared OpenSSL `SSL_CTX`, and rapid post-stop/idle buffer & `curl` multi-handle reclamation.
- **Bundled `curl-impersonate` & Profile Rotation:** Enabled bundled `curl-impersonate` in CMake and native deployment, fixed empty managed error reasons, and surfaced Curl **`profileRotation`** controls first in HTTP engine settings.

#### Measured 100-Bot RAM & Speed Report (`v2.0.6` → `v2.0.7`)

| Engine | Peak RAM Before | Peak RAM Now | RAM Dropped | Idle RAM After Stop | Speed / Binary Bonus |
| --- | ---: | ---: | ---: | ---: | --- |
| AzureTLS | `~77–108 MiB` → `38.6 MiB` (mid-pass) | `26.3–27.4 MiB` | `−50` to `−80 MiB` (`−11.4 MiB` final pass) | `~15–18 MiB` (Go heap `~0–1 MiB`) | `3–4×` faster (`12.1s → 3.0s`), DLL `−2.0 MiB` |
| RuriLibHttp (Native) | `25.3–32.2 MiB` | `20.1–26.2 MiB` | `−4.3` to `−6.4 MiB` (up to `−9.5 MiB` on churn) | `~14–19 MiB` | `2–3×` faster (`21.5s → 7.0s`), shared OpenSSL `SSL_CTX` |
| CurlImpersonate | `23.2–27.2 MiB` | `23.6–24.6 MiB` | `−1.9` to `−3.6 MiB` (`−5.2 MiB` in 100-handle probe) | `~18–21 MiB` (frees idle `multi` after `250 ms`) | `2–3×` faster (`6.2s → 2.0–2.3s`) |
| Rustls | `17.8–19.1 MiB` | `18.3–19.1 MiB` (lowest peak) | `~0` to `−1 MiB` peak (`−1` to `−3.5 MiB` Private Commit) | `~13–17 MiB` | `7×` faster (`17.2s → 2.0–2.4s`), DLL `−5.71 MiB` (`19.4 → 13.7 MiB`) |
| SystemNet (Qt) | `49.5–60.0 MiB` | `38.8–55.2 MiB` | `−4` to `−21 MiB` (by proxy mode) | `~24–29 MiB` (flushes dead cache mid-job) | `2×` faster (`26.6s → 14.5s`, `0` vs `114` errors) |

#### Measured CPU, Thread & Latency Report (100-Bot Benchmark)

| Engine | Mode | Wall (ms) | Total CPU (ms) | CPU / req (ms) | Threads Created (Peak) | Peak Priv / PrivWS (MiB) | Errors |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SystemNet | `mu=0` | `26,055` → `3,116` (`8.4×`) | `93,438` → `2,594` (`−97.2%`) | `43.40` → `0.92` | `95 (29)` → `36 (28)` (`−62%`) | `64.7` → `29.6` Peak Priv | `0` → `0` |
| SystemNet | `mu=1` | `18,101` → `2,110` (`8.6×`) | `15,031` → `2,797` (`−81.4%`) | `8.80` → `0.99` | `139 (30)` → `38 (30)` (`−73%`) | `64.8` → `36.0` Peak Priv | `828` → `0` |
| AzureTLS | `mu=0` | `4,482` → `2,736` (`1.64×`) | `18,797` → `7,813` (`−58.4%`) | `7.36` → `2.91` | `30 (15 Go)` → `26 (11 Go)` | `19.8` → `18.6` PrivWS | `0` → `0` |
| AzureTLS | `mu=1` | `10,266` → `2,219` (`4.6×`) | `8,297` → `7,688` (`−7.3%`) | `3.35` → `2.88` | `35 (27)` → `30 (30)` | `19.0` → `19.5` PrivWS | `32` → `0` |
| RuriLibHttp | `mu=0` | `11,845` → `3,991–5,350` (`2.2–3.0×`) | `23,422` → `4,828–13,234` (`−43%` to `−79%`) | `9.15` → `1.89–5.22` | `15 (15)` → `15 (15)` | `26.8` → `25.3` Peak Priv | `0` → `0` |
| RuriLibHttp | `mu=1` | `14,771` → `3,388–9,002` | `6,172` → `4,500–6,484` | `2.43` → `1.73–2.59` | `21 (17)` → `17 (17)` | `31.3` → `30.9` Peak Priv | `2` → `0` |
| Rustls (H1) | `mu=0` | `7,204` → `3,849` (`1.87×`) | `11,172` → `7,578–8,953` (`−20%` to `−32%`) | `4.39` → `2.95–3.28` | `15 (15)` → `15 (15)` | `1.90` → `0.82` PrivWS | `0` → `0` |
| Rustls (H1) | `mu=1` | `4,925` → `7,754` | `6,984` → `5,172` (`−26.0%`) | `2.77` → `2.03` | `16 (16)` → `17 (16)` | `0.82` → `0.89` PrivWS | `0` → `5` |
| Rustls (H2 DLL) | `mu=0` | `305` → `386` | `406` → `391` (User `219 → 141`) | `0.16` → `0.156` | `7 (2 Tokio)` → `7 (2 Tokio)` | `15.7` Peak Priv | `0` → `0` |
| CurlImpersonate | `mu=0` | `3,686` → `2,728–3,624` | `8,391` → `5,844` clean (`9,078` at `tw=3167`) | `3.25` → `2.02` clean | `15 (15)` → `15 (15)`, balanced `8` lanes | `27.1` → `27.9` Peak Priv | `0` → `0` |

### 🧱 Blocks, `Requests → Udp`, and ConfigStacker

- **Full `Requests → Udp` Suite:** Replaced legacy convenience cards under **Requests → Other** (`TcpRequest`, `WebSocket`, `FtpRequest`, `ImapRequest`, `PopRequest`, `SmtpRequest`, `SshRequest`, `UdpRequest`, `Webhook`) and removed the **Other** subgroup in favor of **Requests → Udp** (`UdpConnect`, `UdpBind`, `UdpSend`, `UdpSendBytes`, `UdpRead`, `UdpReadBytes`, `UdpSendRead`, `UdpSendReadBytes`, `UdpDisconnect` alongside backward-compatible `UdpRequest`), preserving runtime execution for existing `.opk` configs.
- **5-Mode Binary Inputs (`ByteArrayParameter`):** Added `T` / `</>` / `HEX` / `B64` / `(x)` input-mode switching across block inspectors, pipeline serialization, and LoliCode parsing.
- **Pro-Setting & Reliability Upgrades:** Completed Tier 0 / pro-setting upgrades across ByteArray/Conversion/Encoding, Crypto & List functions, File I/O / Shell / cancellable Delay / `Parse` (trim, URL/HTML decode, regex flags, default value), HTTP/Mail/FTP/SSH/TCP request blocks, and CDP Browser / Captcha blocks; exposed `JwtEncode`, `JwtDecode`, `Compute`, `SolveAtbCaptcha`, `SolveTencentCaptcha`, and `SolveRecaptchaMobile` in **Add Block** alongside a Recent Blocks **Clear** button.

---

## [2.0.6] — 2026-12-16

### HTTP, TLS, and fingerprint profiles

- Added the bundled **900-profile Verified Human Profile Pool** (`VerifiedProfilePool`) locking TLS, HTTP/2, and HTTP/3 engine targets to matching OS, device, browser version, Client Hints, locale, and native browser header ordering across **AzureTLS**, **Rustls**, and **Curl**, with `Random*` / `pool:<id>` selectors, `bot` / `request` profile rotation, `applyProfileHeaders`, and custom profile overrides via `UserData/Profiles/custom_profiles.json`.
- Upgraded **AzureTLS**, **Rustls**, and **Curl** TLS engines with modern browser profiles, JA3/JA4 fingerprint controls and diagnostics, post-quantum (PQ) key exchange, ECH (`echConfigList` / `echGrease`), custom cipher suites, GREASE, extension permutation, custom SNI, and ClientHello fragmentation (`tcp`, `sni`, `tls_record`, `both`).
- Fixed Curl native CA trust, AzureTLS Apple TLS 1.3 handshake transcript handling, and Rustls `br` / `zstd` response decoding; deduplicated inherited dropdown options in the HTTP engine settings editor.

### ConfigStacker, blocks, Protobuf, and script runtimes

- Added built-in **Protobuf Serializer** and **Protobuf Deserializer** blocks under **Serialization** (schema imports, inheritance, Well-Known Types, raw wire decode, auto-formatting, and RSA encryption), alongside the example Protobuf plugin and full-width multiline plugin editors.
- Added an inline **Stack C++ (`Cpp`)** block backed by a **pooled resident C++ worker runtime** (`CppRuntime`) with cached universal OS tool and Qt SDK discovery (`ToolDiscovery`), prewarmed worker steps, runnable default C++ Code configs, automatic export template conversion, and live C++ Code preview synchronization.
- Added a **bounded resident worker pool** (`ScriptWorkerPool`) for **NodeJS** and external **Python** Script blocks and fixed `abi3t` (`python3t.dll`), `.pth`, ESM, and fallback dependency loading across C#, NodeJS, Python (Native), and external Python Script runtimes.
- Added new native blocks across **String Functions** (`RegexReplace`, `PadLeft`, `PadRight`, `CapitaliseEachWord`, `CharAt`, `Unescape`, `SwapChars`, `Contains`, `StartsWith`, `EndsWith`, `Equals`, `IsMatch`, `RegexSplit`, `RegexExtractAll`, `RegexMatchCount`, `BuildQueryString`, `ParseQueryString`, `Slugify`, `StripHtmlTags`, `TrimStart`, `TrimEnd`, `SubstringBetween`, `MaskSensitive`, `FormatNumber`), **List Functions** (`ListIndexOf`, `RemoveAllFromList`, `CreateListOfNumbers`, `ConcatLists`, `ZipLists`, `ListToDictionary`, `MapLists`), **Crypto** (`RSAEncrypt`, `RSADecrypt`, `RSAPkcs1Pad2`, `PBKDF2PKCS5`, `ScryptString`, `ScryptDeriveKey`, `AWS4Signature`, `NTLMHash`, `XOR`, `XORStrings`, `GenerateTOTP`, `TOTPSecondsRemaining`, `AESEncryptGCM`, `AESDecryptGCM`, `HKDF`, `CryptoRandomBytes`, `X25519PublicKey`, `X25519SharedSecret`), **Conversion** (`MergeByteArrays`, `GzipCompress`, `GzipDecompress`, `DeflateCompress`, `DeflateDecompress`), **JSON** (`JsonGet`, `JsonSet`, `JsonRemove`, `JsonMerge`, `JsonMinify`, `JsonPrettify`, `JsonKeys`, `JsonLength`), **Numbers** (`RandomInteger`, `RandomFloat`), and **Utility** (`GetCookie`, `SetCookie`, `DeleteCookie`, `ExportCookies`, `GetHWID`), localized across all 8 languages.
- Organized **Functions → Fake Data** (moving `Random*Data`, `Random Text`, and `Phone Country` there and sorting Functions subgroups A–Z), adapted mode buttons/inputs to the active theme, added **Add / Move to Group**, honored `RestrictBlocksToCWD` with OS I/O error reporting, decoded escape sequences in file write and append blocks, and fixed ConfigStacker header corner alignment and inspector editing lag.

### Native plugin security, obfuscation, and performance

- Enforced **pre-load RSA-PSS-SHA256 plugin signing** (`plugin.sig` signed by Main Developer MrRoot) with lock/path validation hardening and security warning dialogs (`PluginSecurityUi`) so unsigned or tampered DLLs are blocked before `DllMain` executes.
- Added a **DPAPI Local Dev plugin tier** (`plugin.dev.seal` bound to CurrentUser and MachineGuid) for plugins built locally in **Plugins → Build**, enabling same-PC testing in both **ConfigStacker Debugger** and **MultiRun** jobs while keeping **Import DLL…** and distribution restricted to MrRoot-signed plugins.
- Upgraded `blackbullet2_obf.h` with ARX chaining, byte shuffling, per-build seed, and Win32 IAT hashing (`BB2_STACK_STR`, `BB2_STR`, `BB2_STATIC_CSTR`, `BB2_IMPORT` / `BB2_IMPORT_AS`), auto-stripped Release plugin builds, fixed Plugins table column widths and horizontal scroll lag, and optimized native plugin caching, concurrency, and async offloading.

### Hits, Wordlists, Proxies, Settings, and UI memory

- Fixed MultiRun hit persistence, excluded bad hit statuses (`FAIL`, `FAILS`, `INVALID`, `RETRY`, `RETRIES`, `BAN`, `ERROR`, `ERRORS`), expanded **Hits** table columns (**Data**, **Capture**, **Proxy**, **Status**, **Config**, **Date**) and multi-field search, and added full context menus (copy formats, move/deduplicate, export, and debugger actions) to **Hits** and **Proxies**.
- Fixed **Wordlists** multi-dot filename naming, dialog theming, added an **`Environment.ini` wordlist type editor**, and added a full Wordlists context menu.
- Renamed `UserData/OpenBulletSettings.json` to **`UserData/BlackBulletSettings.json`** with automatic migration.
- Lowered idle GUI and storage memory without lazy UI deferral (consolidated fonts, `RichFreeLabel` lightweight labels, reduced page/config/storage allocations), compacted **Debug Variables** (user-only variable counts, neutral uncaptured names, expand/collapse SVG toggles on truncated values), adjusted default ConfigStacker/Job Viewer splits (`43%` debugger, `55/45` Job Viewer with persisted **Layout & Panels** width settings), and normalized **Paths & Storage** displays to forward slashes.

---

## [2.0.5] — 2026-12-13

### ConfigStacker, blocks, and scripting

- Added **block multi-select** and **collapsible visual block groups** in ConfigStacker with round-trip `.opk` persistence.
- Added the multi-mode **Path finder** tab (**LR**, **CSS**, **XPath**, **JSON**, **Regex**) to the ConfigStacker debugger panel with automatic input-source detection, target Parse block application, and optimized HTML/DOM parsing and search caching.
- Added per-keychain **Priority** (`General`, `Continue`, `Jump` with target block and delay, `Stop`) to KeyCheck with custom `Environment.ini` status support; fixed KeyCheck quoted cookie/header/dictionary lookups and inspector add/remove crashes.
- Reorganized block palette categories: aligned **If / Else** and **Case / Switch** group colors, moved date/time blocks to **Time Functions**, moved **Generate GUID** and **Phone Country** to **String Functions**, added **Utility → Files** for file/path blocks, and removed unused `Group`, `ForEachLoop`, and `RepeatLoop` from **Utility**.
- Pooled compiled C# script execution via reusable worker `AssemblyLoadContext` instances to eliminate repeated process/RAM spikes; removed QuickJS/Jint and IronPython from the Script block.
- Simplified the generated native C++ plugin template with step-by-step comments and improved plugin error diagnostics.

### Jobs, proxies, and captcha

- Fixed Multi Run CPM calculation accuracy and uncaught block/HTTP exception handling.
- Fixed Multi Run rotating-proxy wait contention with single-flight reload and a concurrent-proxy warning.
- Enabled all proxy types by default in ConfigStacker and when loading legacy `.opk` configs; automatically deduplicated imported proxy lines across file, paste, and API sources.
- Fixed **CustomTwoCaptcha** (including XEvil) handling and added an API key show/hide eye toggle in Captcha settings.
- Compacted and fixed the Job Viewer top panel height so **Run details** stays visible without manual dragging.

### Themes, localization, and UI performance

- Added **App Language** selection with 8 native localizations (Russian, Italian, French, Spanish, Dutch, German, Simplified Chinese, Hindi) covering pages, dialogs, blocks, descriptions, and descriptors.
- Added **Daylight**, **Paper**, and **Mint** light theme templates; themed native Windows titlebars/frames, the IntelliSense popup, KeyCheck controls, and a configurable **Log panel background** with perceptual text contrast.
- Reduced idle memory (~45 MiB) and eliminated tab-switch ghosting by replacing per-widget QSS with native `ThemeProxyStyle` painting and fixing `BrandedPages` transition rendering.
- Fixed blurry background logo scaling (native HiDPI decode, `55%` default opacity) and added a live **Opacity** slider and custom logo file browser in **Settings → View**.
- Populated **Settings → Layout & Panels** with persisted window, startup page, Config Stacker, and Job Viewer panel controls (hiding unused Job Viewer panels skips their live UI updates to reduce CPU usage).
- Redesigned the **About** page with a Beta & OB2 compatibility notice, Ruri credits, Developer/Official Telegram/Tester links, and copyable crypto support addresses with vector icons; removed installed/system diagnostics panels and temporarily hid the top-bar Site Inspector button.

---

## [2.0.4] — 2026-12-05

### Scripting, blocks, and browsers

- Added the **Python (Native)** Script interpreter with a bundled Windows x64 Python runtime and support across native pipeline execution modes.
- Corrected block export mappings and settings conversion for generated LoliCode and C++ pipelines.
- Removed polling delays from browser startup and CDP commands, and fixed isolation between browser sessions.
- Corrected the RandomUserAgent platform database and resolved HTTP profile values shown by the engine editor.

### Jobs, proxies, and resource use

- Reduced redundant worker wakeups, shared timestamp contention, and scheduling overhead in Multi Run and Proxy Check jobs; fixed a race when the final input source completes.
- Fixed proxy reload spinning, proxy channel capacity and cache lifetime, and retained job resources. Improved result scaling and released data held by closed job viewers.
- Added configuration CPM defaults and per-job overrides, with clearer controls for inherited limits and unlimited execution.

### ConfigStacker and configuration previews

- Fixed Add Block search lag and alignment. Recent Blocks now records actual user selections, and an opt-in preference remembers the selected subgroup.
- Expanded block inspectors and adjusted multiline parameter editors to fit their contents. Pasting browser-style HTTP headers now formats them automatically.
- Fixed Markdown rendering and linked image previews in configuration documentation and config list previews.

### Desktop, settings, and storage

- Reduced duplicate widget stylesheets and deferred unused watermark work. Prepared page canvases at startup so tabs are ready when opened.
- Fixed Settings view-switch path resets, unnecessary sibling reloads, and development build paths appearing in settings.
- Improved page spacing and responsive dialog layouts. Moved application and Qt version information into the window title and removed the bottom status bar.
- Renamed the application database to **BlackBullet2.db**, with migration of existing **OpenBullet.db** files and checks for open databases and conflicting destinations.

---

## [2.0.3] — 2026-11-30

### ConfigStacker, blocks, and editor
- **150 separated operation blocks**: Expanded 14 operation-switching block families (`StringFunction`, `ListFunction`, `CryptoFunction`, `ConversionFunction`, `ByteArray`, `Dictionary`, `IntegerFunction`, `FloatFunction`, `DateFunction`, `TimeFunction`, `FileSystem`, `RandomData`, `JwtToken`, `Loop`) into 150 individual native blocks with descriptive input/parameter labels and block-specific `…Output` defaults (`Script` uses `scriptOutput`), while keeping legacy composite blocks editable and preserving saved settings and custom labels.
- **Block palette & inspector polish**: Compacted block cards to uniform `180 × 56` tiles with responsive column layout, fixed acronym spacing (`MD5`, `SHA1`, `SHA256`, `CRC32`), replaced the yellow block note with theme-matched information card **A**, aligned input/output fields, and shrunk variable-mode squares to `28 × 28`.
- **HTTP engine synchronization**: Kept HTTP engine selection synchronized across Stack, LoliCode, and C++ views and refreshed unvisited code previews before saving.
- **Debugger provider & codec fixes**: Wired `RuriLibSettingsService("UserData")` into `Providers` for Debug step and pipeline runs so saved captcha and external tool settings apply in ConfigStacker Debug; set explicit `BrowserOpen` defaults (`Headed`); preserved `_input_modes` and canonical settings when stale legacy aliases (such as `full_page`) are present.

### Debugger and diagnostics
- **Debug Variables redesign**: Pinned execution `STATUS` outside the scrolling variable table using shared Keycheck badge/environment colors, highlighted captured variables with red text across the row without changing card background, and collapsed `data` and `input` runtime groups by default while keeping filtering and full-value copy working.
- **Opt-in job & ConfigStacker diagnostics**: Added `Settings → Diagnostics` (all capture options **off by default**) for process CPU/RAM/I/O/thread/handle sampling, job lifecycle and Qt warning logging, ConfigStacker error capture (Script/HTTP/LoliCode/C++/compiler/validation/editor errors), sensitive-value redaction, and bounded asynchronous rotating JSONL logs under `UserData/Logs/Diagnostics`.

### Jobs, scheduler, and UI/Settings
- **Multi Run lifecycle & results menu**: Fixed Multi Run live activity updates and proxy cancellation lifecycle; replaced the Multi Run result Actions button with a context menu.
- **Opt-in Pulse scheduler**: Added an opt-in Pulse scheduler preview with bounded job budgets and optimized batching/throughput.
- **View settings, themes, and responsiveness**: Added customizable native `View` settings (`Display & Fonts`, `Layout & Panels`, theme presets), live-applying theme cards, custom appearance template saving, visual block appearance catalog (including raw LoliCode), responsive shared controls and layouts, faster Settings startup and template switching, a **Wordlists → Environment** shortcut, and automatic local build-tool discovery under `Settings → Paths & Storage`.

### Companion Guide and packaging
- **BlackBullet Guide**: Added the standalone offline Qt Quick companion app (`guide/`) with searchable **Manual**, **Blocks**, **Changelog**, **LoliCode**, and **Plugins** sections, worked debug transcripts, and embedded media walkthroughs.
- **Installers & Linux packaging**: Fixed the Windows MSI OS build check (`BLACKBULLETWINDOWSBUILD >= 17763`), enforced `wix msi validate` before publishing checksums, and added Linux/CachyOS portable tarball and `blackbullet2-bin` Arch pacman packaging (`installer/Build-Release-Linux.sh`, `installer/Build-Arch-Package.sh`, `.github/workflows/linux-release.yml`).

---

## [2.0.2] — 2026-11-28

### C# scripts and legacy imports
- Reused compiled C# scripts from `UserData/CSharp/Cache` until code or dependencies change.
- Loaded compatible library DLLs and supporting files from `UserData/CSharp/Dependencies` (.NET SDK 11+ for automatic references), with both folders accessible from **Paths & Storage**.
- Fixed converted C# helper scopes, explicit library references, and repeated `using` directives; converted supported legacy inline C# to `Script` blocks and emitted non-blocking warnings for omitted managed plugin blocks.

### Proxies and jobs
- Fixed proxy type parsing and imports; added proxy loading from an API and selectable HTTP engines for Proxy Check jobs.
- Fixed Multi Run proxy-source dialog crashes and saved options; compacted job dialogs to prevent horizontal overflow; corrected proxy lease accounting and early remaining-time estimates.

### HTTP engines, editor, and About
- Expanded HTTP engine controls, showed resolved profile values, and distinguished runtime-generated values; fixed overlapping HTTP settings and tab-switching delays.
- Added AzureTLS session/ticket controls, independent header ordering, and diagnostics; updated `rustls` to `0.23.46` and fixed ALPN/protocol selection.
- Added global Puppeteer/Selenium browser paths and typing-triggered IntelliSense suggestions.
- Added a read-only, copyable **What's new in this build** changelog to the **About** page and aligned `SystemController` version reporting with `application_info::version()`.

---

## [2.0.1] — 2026-11-21

- Initial Windows x64 per-user MSI installer (`WixUI_FeatureTree` with custom install directory and optional desktop shortcut) and portable ZIP distribution with SHA-256 checksums.
- Added **About** page system/build diagnostics and copyable bug-report template.
