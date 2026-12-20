# Changelog

All notable changes to BlackBullet2 desktop releases are documented in this file.

## [2.0.7] — 2026-12-20

### HTTP engines, concurrency, and memory optimization

- Eliminated **Multi-Run retry RAM spikes** and stabilized steady-state memory across **AzureTLS**, **Rustls**, **CurlImpersonate**, **QtNetwork**, and **Native (`SystemNet`)** by fixing retry key tracking, CPM thread contention, AzureTLS HTTPS connection/GOAWAY session cleanup, HTTP/2 frame scratch buffers, TLS handshake state release, `GOGC` tuning, and idle buffer reclamation.
- Reduced CPU time and OS thread creation across all 5 HTTP engines and channel pipelines.
- Enabled bundled **`curl-impersonate`** in CMake and native deployment, fixed empty managed error reasons, and surfaced Curl **`profileRotation`** controls first in the HTTP engine settings editor.

### Blocks, Requests → Udp, and ConfigStacker

- Replaced legacy convenience cards under **Requests → Other** (`TcpRequest`, `WebSocket`, `FtpRequest`, `ImapRequest`, `PopRequest`, `SmtpRequest`, `SshRequest`, `UdpRequest`, `Webhook`) and the **Other** subgroup with the dedicated **Requests → Udp** block suite (`UdpConnect`, `UdpBind`, `UdpSend`, `UdpSendBytes`, `UdpRead`, `UdpReadBytes`, `UdpSendRead`, `UdpSendReadBytes`, `UdpDisconnect` alongside backward-compatible `UdpRequest`), preserving execution support for existing `.opk` configs.
- Added **5-mode input support** (`T` / `</>` / `HEX` / `B64` / `(x)`) for **`ByteArrayParameter`** fields across block inspectors, pipeline serialization, and LoliCode parsing.
- Completed protocol, encoding, and pro-setting upgrades across ByteArray/Conversion, Crypto & List functions, File I/O / Shell / cancellable Delay / `Parse` (trim, URL/HTML decode, regex flags, default value), HTTP/Mail/FTP/SSH/TCP request blocks, and CDP Browser / Captcha blocks; exposed `JwtEncode`, `JwtDecode`, `Compute`, `SolveAtbCaptcha`, `SolveTencentCaptcha`, and `SolveRecaptchaMobile` in **Add Block** and added a **Clear** button for Recent Blocks.
- Added **Export Locked Config** in **ConfigStacker** so author-locked `.opk` archives run in **Multi-Run Jobs** only while blocking opening, editing, debugging, or re-authoring.

### Jobs, Proxies, Plugins, and dialogs

- Redesigned the **Select Config** dialog (`JobOptionsDialog`) with search by name/author/category, category and sort filters, rich config cards with metadata/block badges, and a details preview card.
- Added **visual job groups** on **JobPage** (`Group` / `Ctrl+G`, collapse/expand all, group colors, aggregated status/CPM counters, and context menu actions).
- Added SQLite-backed ascending/descending sorting across all **Proxies** table columns and added interactive color preview swatches and color pickers to the **Plugins** block table.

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
