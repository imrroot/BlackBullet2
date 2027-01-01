# ⚡️ BlackBullet2 — Native C++23 & Qt 6.12 OpenBullet 2 Alternative

[![Latest Release](https://img.shields.io/github/v/release/imrroot/BlackBullet2?label=Latest%20Release&color=00b894&style=flat-square)](https://github.com/imrroot/BlackBullet2/releases/latest) [![Downloads](https://img.shields.io/github/downloads/imrroot/BlackBullet2/total?label=Total%20Downloads&color=0984e3&style=flat-square)](https://github.com/imrroot/BlackBullet2/releases) [![Windows x64](https://img.shields.io/badge/Platform-Windows%20x64%20(MSI%20%26%20Portable)-0078d4?style=flat-square)](#download-v2010) [![C++23 + Qt 6.12](https://img.shields.io/badge/Built%20With-C%2B%2B23%20%2B%20Qt%206.12-6c5ce7?style=flat-square)](#vs-openbullet2) [![Telegram](https://img.shields.io/badge/Telegram-@BlackBullet2-26a5e4?style=flat-square&logo=telegram)](https://t.me/BlackBullet2)

**BlackBullet2** is a high-speed, low-memory **native C++23 and Qt 6.12 desktop HTTP/TLS testing, headless browser automation, and `.opk` config execution suite** inspired by **OpenBullet 2 (OB2)**. Built natively with zero .NET desktop UI overhead, it runs at **~35 MB idle RAM**, uses up to **82% less CPU time**, and bundles **5 selectable HTTP/TLS engines** (`AzureTLS`, `Rustls`, `curl-impersonate`, `QtNetwork`, `Native`), **1,000 Verified Human TLS Profiles** (JA3/JA4, Post-Quantum TLS, ECH, HTTP/2 & HTTP/3), a **Worker-Slot headless Chrome/CDP reuse pool**, **300+ native blocks**, **OpenBullet 2 remote configs with an encrypted-at-rest credential vault**, **LoliCode & compiled C++ pipelines**, **bundled Python / Node.js / C# script workers**, and the **BlackBullet2 Hub** companion app for configs, plugins, external tools, themes, and **C++ Plugin ABI v1/v2** development.

> *Official public distribution repository — compiled Windows x64 MSI installers, portable ZIP packages, and SHA-256 checksums only (source code is kept private).*

**Quick Navigation:** [📥 Download v2.0.10](#download-v2010) · [📸 Screenshots (39)](#feature-showcase) · [⚡ What's New in v2.0.10](#whats-new-v2010) · [🤖 Browser Speed Report](#browser-speed-v209) · [📊 BlackBullet2 vs OpenBullet 2](#vs-openbullet2) · [🔥 Full Feature Breakdown](#feature-deep-dive) · [❓ FAQ](#faq) · [💬 Community](#community)

---

<a id="feature-showcase"></a>
## 📸 Feature Showcase *(Scroll Horizontally →)*

> 💡 **Tip:** Scroll each strip left ↔ right to browse all **39 live Qt 6.12 screenshots**, or click any image to view full HD.

### 1. 🧩 BlackBullet2 Hub Companion App *(6 slides →)*

<table>
  <thead>
    <tr>
      <th align="center">🛒&nbsp;Plugin&nbsp;&amp;&nbsp;Configs&nbsp;Marketplace&nbsp;(Live&nbsp;Signed&nbsp;RDP)</th>
      <th align="center">✅&nbsp;Installed&nbsp;&amp;&nbsp;Blocked&nbsp;Plugins&nbsp;(RSA&nbsp;Verified)</th>
      <th align="center">🧱&nbsp;Interactive&nbsp;C++&nbsp;Plugin&nbsp;Builder&nbsp;(ABI&nbsp;v1&nbsp;/&nbsp;v2)</th>
      <th align="center">💻&nbsp;C++/CMake&nbsp;Editor,&nbsp;IntelliSense&nbsp;&amp;&nbsp;Build&nbsp;Console</th>
      <th align="center">⚙️&nbsp;Hub&nbsp;Settings,&nbsp;Feeds&nbsp;&amp;&nbsp;Low-RAM&nbsp;Renderer</th>
      <th align="center">ℹ️&nbsp;About&nbsp;BlackBullet2&nbsp;Hub</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/29_hub_marketplace.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/29_hub_marketplace.png" width="520" alt="BlackBullet2 Hub Plugin Marketplace">
        </a>
        <br><sub>Paginated 3-column Marketplace cards across Configs, Plugins, External Tools &amp; Themes</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/30_hub_installed.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/30_hub_installed.png" width="520" alt="BlackBullet2 Hub Installed Verified Plugins">
        </a>
        <br><sub>Pre-load RSA-PSS-SHA256 verification status (Verified, Local Dev &amp; blocked DLLs) + instant reload</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/31_hub_plugin_builder.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/31_hub_plugin_builder.png" width="520" alt="BlackBullet2 Hub Native C++ Plugin Builder">
        </a>
        <br><sub>Author ABI v1/v2 plugins visually with templates, JSON Helper, Optimize Guide &amp; one-click Build</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/32_hub_code_editor.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/32_hub_code_editor.png" width="520" alt="BlackBullet2 Hub C++ and CMake Code Editor">
        </a>
        <br><sub>Syntax-highlighted plugin.cpp, CMakeLists.txt, ABI header &amp; editable blackbullet2_obf.h + IntelliSense</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/33_hub_settings.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/33_hub_settings.png" width="520" alt="BlackBullet2 Hub Settings and Live Sync">
        </a>
        <br><sub>Live theme &amp; 9-language sync with BlackBullet2.exe, feed URLs &amp; ~69% lower-RAM Software renderer</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/34_hub_about.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/34_hub_about.png" width="520" alt="About BlackBullet2 Hub">
        </a>
        <br><sub>Standalone Qt Quick companion bundled in the installer &amp; Start Menu shortcut</sub>
      </td>
    </tr>
  </tbody>
</table>

### 2. 🌐 HTTP / TLS Engines, `TLS API Forwarder` (`TlsApiForwarder`), ConfigStacker & Debugging *(11 slides →)*

<table>
  <thead>
    <tr>
      <th align="center">🌐&nbsp;5&nbsp;HTTP/TLS&nbsp;Engines&nbsp;&amp;&nbsp;1,000&nbsp;Verified&nbsp;Human&nbsp;Profiles</th>
      <th align="center">🛡️&nbsp;Modern&nbsp;TLS,&nbsp;HTTP/2&nbsp;&amp;&nbsp;Session&nbsp;Controls</th>
      <th align="center">🔌&nbsp;TLS&nbsp;API&nbsp;Forwarder&nbsp;(52&nbsp;Var&nbsp;Toggles)</th>
      <th align="center">🧩&nbsp;TLS&nbsp;API&nbsp;Forwarder&nbsp;JSON&nbsp;Schema&nbsp;Builder</th>
      <th align="center">📜&nbsp;TLS&nbsp;API&nbsp;Forwarder&nbsp;Live&nbsp;Debugger&nbsp;&amp;&nbsp;Parse&nbsp;Chain</th>
      <th align="center">🔍&nbsp;Visual&nbsp;Block&nbsp;Groups&nbsp;&amp;&nbsp;5-Mode&nbsp;Path&nbsp;Finder</th>
      <th align="center">🎯&nbsp;Smart&nbsp;KeyCheck&nbsp;Priority&nbsp;&amp;&nbsp;Debug&nbsp;Variables</th>
      <th align="center">⚡&nbsp;Multi-Select&nbsp;&amp;&nbsp;Block&nbsp;Right-Click&nbsp;Context&nbsp;Menu</th>
      <th align="center">💻&nbsp;Live&nbsp;Synced&nbsp;Syntax-Highlighted&nbsp;LoliCode</th>
      <th align="center">🏎️&nbsp;Compiled&nbsp;C++&nbsp;Pipeline&nbsp;Mode&nbsp;&amp;&nbsp;Live&nbsp;Sync</th>
      <th align="center">🧪&nbsp;Automated&nbsp;Config&nbsp;Test&nbsp;Cases&nbsp;(3&nbsp;/&nbsp;3&nbsp;PASS)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/02_http_tls_profiles.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/02_http_tls_profiles.png" width="520" alt="5 HTTP/TLS Engines and 1,000 Verified Human Profiles">
        </a>
        <br><sub>AzureTLS, Rustls, Curl-Impersonate, QtNetwork &amp; Native with sticky per-bot persona rotation</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/03_http_tls_engine_settings.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/03_http_tls_engine_settings.png" width="520" alt="Modern TLS and HTTP Engine Controls">
        </a>
        <br><sub>HTTP/2 &amp; HTTP/3, Post-Quantum (PQ), ECH, JA3/JA4, session tickets &amp; ClientHello fragmentation</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/35_external_tls_request.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/35_external_tls_request.png" width="520" alt="TLS API Forwarder Request Inspector">
        </a>
        <br><sub>Forward HTTP through external TLS APIs (renamed from ExternalTlsRequest to <b>TlsApiForwarder</b> in v2.0.9)</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/36_external_tls_schema.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/36_external_tls_schema.png" width="520" alt="TLS API Forwarder JSON Schema Builder">
        </a>
        <br><sub>Flexible JSON schema engine with filters, conditionals, arrays, fallback paths &amp; live validation</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/37_external_tls_debugger.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/37_external_tls_debugger.png" width="520" alt="TLS API Forwarder Live Debugger Log">
        </a>
        <br><sub>Full request/response log, h2 protocol &amp; session ID capture flowing into KeyCheck &amp; Parse</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/04_block_groups_and_path_finder.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/04_block_groups_and_path_finder.png" width="520" alt="Visual Block Groups and 5-Mode Path Finder">
        </a>
        <br><sub>Colored collapsible Block Groups + live LR / CSS / XPath / JSON / Regex Path Finder</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/05_keycheck_priority_and_variables.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/05_keycheck_priority_and_variables.png" width="520" alt="Smart KeyCheck Priority and Debug Variables">
        </a>
        <br><sub>Per-keychain General / Continue / Jump + delay / Stop priority &amp; pinned STATUS variables</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/20_stacker_block_context_menu.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/20_stacker_block_context_menu.png" width="520" alt="ConfigStacker Multi-Select and Context Menu">
        </a>
        <br><sub>Ctrl+G grouping, Add / Move to Group, bulk enable/disable, clone (Ctrl+D) &amp; breakpoints (F9)</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/27_lolicode_editor.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/27_lolicode_editor.png" width="520" alt="Live Synced LoliCode Editor">
        </a>
        <br><sub>$... interpolation, mixed LoliCode/C# block splitting, Find/Replace &amp; direct Run LoliCode</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/10_cpp_pipeline_mode.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/10_cpp_pipeline_mode.png" width="520" alt="Compiled C++ Pipeline Mode">
        </a>
        <br><sub>Live C++ pipeline generation, Compile only check &amp; inline Stack C++ block execution</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/11_config_test_cases.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/11_config_test_cases.png" width="520" alt="Automated Config Test Cases">
        </a>
        <br><sub>Save repeatable inputs with expected status, variables &amp; captures across Debug and Multi-Run</sub>
      </td>
    </tr>
  </tbody>
</table>

### 3. 🧱 300+ Native Blocks, Protobuf, Binary Inputs & Runtime *(6 slides →)*

<table>
  <thead>
    <tr>
      <th align="center">🧱&nbsp;300+&nbsp;Native&nbsp;Block&nbsp;Palette&nbsp;&amp;&nbsp;Recent&nbsp;Blocks</th>
      <th align="center">📡&nbsp;Requests&nbsp;→&nbsp;Udp&nbsp;Block&nbsp;Suite</th>
      <th align="center">🔐&nbsp;Modern&nbsp;Crypto&nbsp;&amp;&nbsp;2FA&nbsp;TOTP&nbsp;Block&nbsp;Library</th>
      <th align="center">📦&nbsp;Built-in&nbsp;Protobuf&nbsp;Serializer&nbsp;&amp;&nbsp;Deserializer</th>
      <th align="center">🧩&nbsp;5-Mode&nbsp;Binary&nbsp;Inputs&nbsp;(T&nbsp;/&nbsp;&lt;/&gt;&nbsp;/&nbsp;HEX&nbsp;/&nbsp;B64&nbsp;/&nbsp;(x))</th>
      <th align="center">🐍&nbsp;Zero-Setup&nbsp;Bundled&nbsp;Python&nbsp;3&nbsp;(Native)&nbsp;Runtime</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/08_add_block_palette.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/08_add_block_palette.png" width="520" alt="300+ Native Block Palette">
        </a>
        <br><sub>Fast searchable 180×56 cards with Recent Blocks history &amp; subgroup memory</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/09_udp_block_suite.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/09_udp_block_suite.png" width="520" alt="Full Requests to Udp Block Suite">
        </a>
        <br><sub>Connect, Bind, Send / Read (Text &amp; Bytes), Send &amp; Read, and Disconnect UDP blocks</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/09b_modern_crypto_blocks.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/09b_modern_crypto_blocks.png" width="520" alt="Modern Crypto and 2FA Blocks">
        </a>
        <br><sub>AES-GCM, TOTP 2FA, HKDF, X25519, AWS4 Signature, BCrypt, JWT, PBKDF2, RSA &amp; Scrypt</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/06_protobuf_serializer.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/06_protobuf_serializer.png" width="520" alt="Built-in Protobuf Serializer">
        </a>
        <br><sub>.proto2 / .proto3 &amp; C# [ProtoContract] schemas, raw wire decode &amp; optional encryption</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/07_binary_5mode_inputs.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/07_binary_5mode_inputs.png" width="520" alt="5-Mode Binary Inputs on AES-256-GCM">
        </a>
        <br><sub>Mix Text, Interpolated, HEX, Base64 &amp; Variable inputs directly on binary blocks (&lt;1 ms)</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/10b_python_native_script.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/10b_python_native_script.png" width="520" alt="Bundled Python 3 Native Script Block">
        </a>
        <br><sub>Embedded Windows x64 Python + opt-in auto-sync GetVar/SetVar/Capture &amp; pooled C# / Node.js</sub>
      </td>
    </tr>
  </tbody>
</table>

### 4. 🖱️ Visual Job Groups, Select Config, Context Menus & Automation *(8 slides →)*

<table>
  <thead>
    <tr>
      <th align="center">🗂️&nbsp;Collapsible&nbsp;Visual&nbsp;Job&nbsp;Groups&nbsp;(Ctrl+G)</th>
      <th align="center">📦&nbsp;Redesigned&nbsp;Select&nbsp;Config&nbsp;Dialog</th>
      <th align="center">🏆&nbsp;Hits&nbsp;Manager&nbsp;+&nbsp;Copy&nbsp;Special&nbsp;Context&nbsp;Menu</th>
      <th align="center">🌍&nbsp;Proxies&nbsp;SQLite&nbsp;Sorting&nbsp;+&nbsp;Context&nbsp;Menu</th>
      <th align="center">🔗&nbsp;Proxy&nbsp;Import:&nbsp;Paste,&nbsp;File&nbsp;&amp;&nbsp;Live&nbsp;API&nbsp;URL</th>
      <th align="center">📂&nbsp;Wordlists&nbsp;Context&nbsp;Menu&nbsp;&amp;&nbsp;Type&nbsp;Switcher</th>
      <th align="center">🚀&nbsp;Full&nbsp;Multi-Run&nbsp;Job&nbsp;Creation&nbsp;&amp;&nbsp;Data&nbsp;Pools</th>
      <th align="center">🤖&nbsp;Job&nbsp;Monitor&nbsp;&amp;&nbsp;Triggered&nbsp;Actions&nbsp;Automation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/38_job_visual_groups.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/38_job_visual_groups.png" width="520" alt="Collapsible Visual Job Groups on JobPage">
        </a>
        <br><sub>Colored collapsible Multi-Run job groups with live aggregated Hits/Fails/CPM/Errors counters</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/01_select_config_dialog.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/01_select_config_dialog.png" width="520" alt="Redesigned Select Config Dialog">
        </a>
        <br><sub>Live search by name/author/category, filters, Author-Locked badges &amp; active snapshot</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/16_hits_context_menu.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/16_hits_context_menu.png" width="520" alt="Hits Manager Context Menu">
        </a>
        <br><sub>Send to Debugger, Copy Special (CSV/JSON/Custom Format), filter, export &amp; deduplicate</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/17_proxies_context_menu_and_sort.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/17_proxies_context_menu_and_sort.png" width="520" alt="Proxies SQLite Sorting and Context Menu">
        </a>
        <br><sub>SQLite ASC/DESC sorting across all columns, Send to Debugger, Move to Group &amp; Copy Special</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/18_proxy_import_api_dialog.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/18_proxy_import_api_dialog.png" width="520" alt="Proxy Import API Dialog">
        </a>
        <br><sub>Fetch plain text or JSON lists from API URLs with custom headers &amp; auto-deduplication</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/19_wordlists_context_menu.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/19_wordlists_context_menu.png" width="520" alt="Wordlists Context Menu">
        </a>
        <br><sub>Change Wordlist Type with live slice preview, Recount Lines &amp; Open File Location</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/21_new_job_options_dialog.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/21_new_job_options_dialog.png" width="520" alt="Create Multi Run Job Dialog">
        </a>
        <br><sub>Scheduled start conditions, 5 Data Pools, per-job CPM override &amp; Telegram/Discord outputs</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/22_triggered_actions_editor.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/22_triggered_actions_editor.png" width="520" alt="Triggered Actions Automation Editor">
        </a>
        <br><sub>Trigger on Hits, CPM or Alive Proxies → auto-reload proxies &amp; send Telegram/Discord alerts</sub>
      </td>
    </tr>
  </tbody>
</table>

### 5. 🎨 Theme Studio, 9 Native Languages & Pro Settings *(8 slides →)*

<table>
  <thead>
    <tr>
      <th align="center">🎨&nbsp;Theme&nbsp;Studio&nbsp;(9&nbsp;Presets)&nbsp;&amp;&nbsp;9&nbsp;Languages</th>
      <th align="center">🌍&nbsp;Full&nbsp;9-Language&nbsp;Native&nbsp;UI&nbsp;(Example:&nbsp;Русский)</th>
      <th align="center">🌈&nbsp;Visual&nbsp;Block&nbsp;Appearance&nbsp;Studio&nbsp;&amp;&nbsp;Picker</th>
      <th align="center">⚡&nbsp;High-Speed&nbsp;Runner&nbsp;&amp;&nbsp;Pulse&nbsp;Scheduler</th>
      <th align="center">📐&nbsp;Layout&nbsp;&amp;&nbsp;Panels&nbsp;(Job&nbsp;Viewer&nbsp;CPU&nbsp;Saver)</th>
      <th align="center">🛠️&nbsp;Visual&nbsp;Environment.ini&nbsp;Wordlist&nbsp;Editor</th>
      <th align="center">📊&nbsp;Opt-in&nbsp;Diagnostics&nbsp;&amp;&nbsp;Privacy&nbsp;Redaction</th>
      <th align="center">🛡️&nbsp;Multi-Provider&nbsp;Captcha&nbsp;Hub&nbsp;(incl.&nbsp;XEvil)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/12_theme_studio_and_languages.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/12_theme_studio_and_languages.png" width="520" alt="Theme Studio and 9 Languages">
        </a>
        <br><sub>6 Dark + 3 Light live presets (Daylight, Paper, Mint), logo opacity slider &amp; custom templates</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/28_multilanguage_russian_ui.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/28_multilanguage_russian_ui.png" width="520" alt="Native Russian UI Localization">
        </a>
        <br><sub>Pages, dialogs, settings &amp; all 300+ blocks translated in EN, RU, IT, FR, ES, NL, DE, ZH &amp; HI</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/23_block_appearance_studio.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/23_block_appearance_studio.png" width="520" alt="Visual Block Appearance Studio">
        </a>
        <br><sub>Interactive RGB spectrum color picker, custom block groups &amp; drag-and-drop card ordering</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/14_runner_pulse_scheduler.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/14_runner_pulse_scheduler.png" width="520" alt="High-Speed Runner and Pulse Scheduler">
        </a>
        <br><sub>Task pool, Dedicated threads &amp; Pulse scheduler with Eco / Balanced / Throughput budgets</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/24_layout_and_panels_settings.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/24_layout_and_panels_settings.png" width="520" alt="Layout and Panels Settings">
        </a>
        <br><sub>Persisted splits &amp; panel toggles — hiding unused Job Viewer panels skips UI redraws</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/15_environment_ini_editor.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/15_environment_ini_editor.png" width="520" alt="Visual Environment.ini Editor">
        </a>
        <br><sub>Manage Wordlist Types, regex validation, slices, Custom Statuses &amp; Export Formats visually</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/25_diagnostics_settings.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/25_diagnostics_settings.png" width="520" alt="Opt-in Diagnostics Settings">
        </a>
        <br><sub>Off by default — opt-in CPU/RAM/I/O sampling, structured errors &amp; sensitive-value redaction</sub>
      </td>
      <td align="center" valign="top">
        <a href="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/26_captcha_settings.png">
          <img src="https://raw.githubusercontent.com/imrroot/BlackBullet2/media/26_captcha_settings.png" width="520" alt="Multi-Provider Captcha Settings">
        </a>
        <br><sub>2Captcha, AntiCaptcha, CapMonster, CustomTwoCaptcha (XEvil), eye toggle &amp; balance check</sub>
      </td>
    </tr>
  </tbody>
</table>

---

<a id="vs-openbullet2"></a>
## 📊 BlackBullet2 vs OpenBullet2 — At a Glance

### Headline Highlights
- 🧩 **Native Plugin ABI v2 & `BB2HostApi` (New in v2.0.9):** Opt-in typed binary slots (`BB2Value[]`, zero-Base64 `BB2_VAL_BYTES`), O(1) host reuse of built-in blocks & loaded plugins, RCU catalog snapshots, and **FAST_INLINE / Sync / 8-lane `QCoro::Task` Async** lanes (**~8x lower async bot RAM** via 2 KiB inline arenas) with 100% ABI v1 compatibility.
- 🛒 **BlackBullet2 Hub Companion App (`BlackBullet2Hub.exe`):** Standalone Qt Quick companion with **Configs, Plugins, External Tools & Themes Marketplaces**, interactive **C++ Plugin Builder** (ABI v1/v2, **Templates…**, **JSON Helper**, **Optimize Guide**, **Release ZIP**, `HubAvatarProvider` logo cache), pinned GitHub SHA-256 app updates, live theme/language sync, and **~69% lower Hub RAM**.
- 🤖 **Worker-Slot CDP Browser Pool & Async Protocol Lanes:** Headless Chromium reuse (`Target.createBrowserContext`), zero-thread `LocalWs` loopback CDP, and non-blocking `QCoro::Task` Request protocol blocks.
- 🔒 **Author-Locked `.opk` Configs:** Export author-locked configs directly from **ConfigStacker** so recipients can run them in **Multi-Run Jobs** only while blocking opening, inspecting, editing, debugging, or re-authoring.
- ⚡ **82% less CPU time** than OpenBullet2 *(plus up to **−97.2% CPU** in `SystemNet`, **−58.4%** in `AzureTLS`, and **−43% to −79%** in `RuriLibHttp` across 100-bot HTTP runs)*
- 💾 **Over 2x less RAM** — **~35 MB idle RAM** *(plus **−50 to −80 MiB** AzureTLS 100-bot peak RAM drop to **26.3–27.4 MiB**, **~13–29 MiB** post-stop idle RAM, and automatic SQLite compaction)*
- 🚀 **3x–8.6x faster execution** *(1.6x–8.6x faster across 100-bot HTTP engines + **1,000,000-line** non-request wordlist check in **~2 seconds** with **8 bots**)*
- 🖥️ **Pure C++23 & Qt 6.12 Widgets** — zero .NET desktop UI overhead

### Key Capabilities
- 🧩 **Native Plugin ABI v2 + Signed ABI v1 SDK** — typed slots, `BB2HostApi` reuse, 8-lane async runtime, pre-load security (+ **RDP** & **WinHTTP** templates)
- 🛒 **BlackBullet2 Hub** — **Configs, Plugins, External Tools & Themes Marketplaces**, unified Installed manager, C++ Plugin Builder, and pinned SHA-256 GitHub update checks
- 🔒 **Author-Locked `.opk` Export** — protect configs for **Multi-Run Jobs** execution only
- 🌐 **5 Optimized HTTP/TLS Engines** (`AzureTLS`, `Rustls`, `CurlImpersonate`, `QtNetwork`, `RuriLibHttp`), **`TlsApiForwarder`**, proxy pipeline optimization, & **1,000 wire-unique verified human profiles**
- 🤖 **Pooled CDP Browser & Async Protocols** — `Target.createBrowserContext` worker-slot reuse + async `QCoro::Task` TCP/UDP/WebSocket/Mail/FTP/SSH/DNS blocks
- 🔁 **Gap-Free Multi-Run Checkpoint/Resume** — reliable abort result delivery & hardened hit/proxy persistence
- 🧱 **300+ native blocks** (Protobuf, JSON, `ImageToBase64`, full **Requests → Udp** suite, `TlsApiForwarder`, TOTP, Modern Crypto, Cookies)
- 🔍 **Integrated 5-mode Path Finder** (LR, CSS, XPath, JSON, Regex) & **5-mode ByteArray inputs** (`T` / `</>` / `HEX` / `B64` / `(x)`)
- 💻 **LoliCode `$...` Interpolation**, mixed LoliCode/C# block splitting, legacy OB2 C# shims, & opt-in **Script auto-sync** (`GetVar`/`SetVar`/`Capture`)
- 🗂️ **Visual Job Groups (`Ctrl+G`)**, redesigned **Select Config** dialog, **Block Groups**, smart **KeyCheck Priority** & custom accent rails
- 🧪 **Config Test Cases** & live **Problems** validation
- 🏎️ **Compiled C++ Pipeline Mode** + inline **Stack `Cpp` block**
- 🐍 **Bundled Python (Native)** + pooled **C# / Node.js / Python** workers with auto dependency resolution
- 🌍 **9 UI languages** + Dark & Light theme studio

---

<a id="whats-new-v2010"></a>
## ⚡ What's New in `v2.0.10` (2027-01-01)

| Area | Improvement in `v2.0.10` |
| --- | --- |
| 🔐 **Remote Configs, Encrypted Vault & `.opk` Hardening** | Added **OpenBullet2 remote config** support with `ConfigPage` column sync, opaque `.bbr` remote bundle packaging, encrypted-at-rest credential vault with streaming import/export, and hardened author-locked `.opk` handling with clean user-facing errors |
| 🚀 **Proxied CPM, `ProxyPool` & 5-Engine Optimization** | Added **Exclude bad proxies on reload** (`ProxyPool` + `JobOptions`), prevented reloads while busy proxies remain in flight, eliminated wave-tail stalls, scaled async dispatch, enforced cumulative proxy `connectTimeout`, bypassed Qt SOCKS5 relay where direct handling applies, cached the Rustls platform verifier, added DNS caching & Curl proxy classification, drained `SystemNet` lanes cleanly, and resolved async bridge races across all 5 engines |
| 🧩 **ConfigStacker Settings, OB2 Import & Jobs UI** | Fixed and expanded **ConfigStacker → Settings → Custom Inputs** and **Resources** validation, serialization, runtime wiring, and editor UI; fixed OB2 `MaximumCPM` import & single-flight C# Script prewarm; wrapped long retry lists in `JobOptionsDialog` |
| 🛒 **BlackBullet2 Hub Previews & 5,000+ Item Scaling** | Added Hub config card & drawer `capture_example` previews (suppressing duplicate capture boxes when markdown renders examples), fixed C++/QML issues, and scaled Hub catalog browsing for **5,000+ items** per channel |

---

<a id="whats-new-v209"></a>
## ⚡ Highlights from `v2.0.9` (2026-12-26)

| Area | Improvement in `v2.0.9` |
| --- | --- |
| 🧩 **Native Plugin ABI v2 (`blackbullet2_plugin_v2.hpp`)** | Added opt-in C/C++23 ABI v2 (`BlockInfoV2`, `BB2Value[]`, `BB2OutputSink`, zero-Base64 `BB2_VAL_BYTES`) alongside 100% ABI v1 compatibility, plus `BB2HostApi` O(1) reuse of built-in blocks & generation-aware `bb2::cachedPlugin` calls, RCU catalog snapshots, lazy options drawers, `Plugins/<Subgroup>` categorization, and **`FAST_INLINE` / Sync / 8-lane `QCoro::Task` `ASYNC`** execution (`~8x` lower async bot RAM via 2 KiB inline arenas) |
| 🛒 **Hub External Tools & Themes Marketplaces** | Added **External Tools** (SHA-256 + `tool.json`, dependency bundling modal, additive `Environment.ini` merge with deduplication/conflict warnings) and **Themes** channels + pro `HubTheme`/Settings sync inside a unified **Installed** manager with sorting & favorites, optimized for large catalogs |
| 🎨 **Hub Builder Tools & `HubAvatarProvider`** | Added Builder **Templates…** (ABI v2 & real WinHTTP starters), **JSON Helper**, **Optimize Guide**, **Release ZIP** packager, `author_logo_url` + `telegram_channel` plugin cards, memory-bounded async logo decoding (`HubAvatarProvider` RGB32 + 512 KB LRU + 4 MB disk cache), removed Hub bottom status bar, fixed icon dialog clipping, and hid the experimental AI / MCP Settings card |
| 🔔 **Pinned SHA-256 App Updates** | Added deferred GitHub Releases update checking, push notifications, and SHA-256-verified streaming installer/portable downloading in both **BlackBullet2** and **BlackBullet2 Hub** |
| 🤖 **Browser Reuse Pool & Async CDP** | Added Worker-Slot Browser Reuse Pool (`Target.createBrowserContext`) with flattened CDP sessions, lean Chrome flags, batched input events, non-blocking `QCoro` automation, zero-thread `LocalWs` loopback CDP, and elimination of WebSocket reader threads & blocking launches |
| 🌐 **Async Request Protocols & Proxy Pipeline** | Migrated non-HTTP Request protocol blocks (`Tcp*`, `Udp*`, `Ws*`, `Ftp*`, `Imap*`, `Pop3*`, `Smtp*`, `Ssh*`, `Dns*`) to `QCoro::Task` awaitables and fixed/optimized the proxy pipeline across GUI, core, connectors, and all 5 HTTP engines |
| 🖼️ **`ImageToBase64`, `TlsApiForwarder` & Polish** | Added `ImageToBase64` (**Functions → Conversion**, URL/URI/file input, SSSE3 encoding, HTTP keep-alive, parallel working-dir save); renamed `ExternalTlsRequest` to **TLS API Forwarder** (`TlsApiForwarder`); upgraded Data Rules, OB2/legacy C# shims & script dependency loading; added KeyCheck accent rails (`Plum/Purple` default for `BAN`); and aligned semantic theme roles across dialogs |

<a id="browser-speed-v209"></a>
### 🤖 v2.0.9 Browser Blocks Speed & Resource Report (`v2.0.8` → `v2.0.9`)

*Measured locally on Windows x64 against a loopback HTML login fixture using headless Chrome (`BrowserOpen → BrowserNavigateTo → BrowserTypeElement → BrowserClick → BrowserExecuteJs → BrowserClose`) in Release builds:*

| Workload | Mode | Speedup | Wall Time (`v2.0.8` → `v2.0.9`) | Throughput (CPM) | Host CPU | Peak Chrome RAM |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Multi-Run (`4` bots × `12` combos) | `TaskBased` (Default) | **10.1× faster** | `12,270 ms` → `1,211 ms` | `58` → **`594 CPM`** | `2,796` → `703 ms` (**−75%**) | `1,219.4` → **`381.5 MiB`** (**−69%**) |
| Multi-Run (`4` bots × `12` combos) | `Pulse Async` (`QCoro`) | **30.2× faster** | `42,562 ms` → `1,411 ms` | `16` → **`510 CPM`** | `5,609` → `875 ms` (**−84%**) | `264.6` → `365.3 MiB` *(pooled slots)* |
| DOM Action Burst (`1` bot × `100` Click + JS) | `Pulse Async` (`QCoro`) | **14.2× faster** | `7,812 ms` → `549 ms` | `15` → **`218 CPM`** | `1,109` → `125 ms` (**−89%**) | `285.2` → **`86.4 MiB`** (**−70%**) |

> *Powered by Worker-Slot `Target.createBrowserContext` pooling, flattened CDP sessions, batched mouse/key input events, `QCoro::Task` async lanes, and zero-thread loopback `LocalWs` (`1,191 ms` TaskBased / `1,326 ms` Pulse / `545 ms` DOM burst in repeat `v2.0.9` trials with `0` errors).*

<details>
<summary>📊 <b>Baseline 100-Bot HTTP Engine RAM &amp; CPU Benchmarks</b> <i>(measured v2.0.6 → v2.0.7; hot-path optimizations preserved and extended through v2.0.10)</i></summary>

### 100-Bot Peak RAM, Idle Return & Binary Footprint

| Engine | Peak RAM Before | Peak RAM Now | RAM Dropped | Idle RAM After Stop | Speed / Binary Bonus |
| --- | ---: | ---: | ---: | ---: | --- |
| AzureTLS | `~77–108 MiB` → `38.6 MiB` (mid-pass) | `26.3–27.4 MiB` | `−50` to `−80 MiB` (`−11.4 MiB` final pass) | `~15–18 MiB` (Go heap `~0–1 MiB`) | `3–4×` faster (`12.1s → 3.0s`), DLL `−2.0 MiB` |
| RuriLibHttp | `25.3–32.2 MiB` | `20.1–26.2 MiB` | `−4.3` to `−6.4 MiB` (up to `−9.5 MiB` on churn) | `~14–19 MiB` | `2–3×` faster (`21.5s → 7.0s`), shared OpenSSL `SSL_CTX` |
| CurlImpersonate | `23.2–27.2 MiB` | `23.6–24.6 MiB` | `−1.9` to `−3.6 MiB` (`−5.2 MiB` in 100-handle probe) | `~18–21 MiB` (frees idle `multi` after `250 ms`) | `2–3×` faster (`6.2s → 2.0–2.3s`) |
| Rustls | `17.8–19.1 MiB` | `18.3–19.1 MiB` (lowest peak) | `~0` to `−1 MiB` peak (`−1` to `−3.5 MiB` Private Commit) | `~13–17 MiB` | `7×` faster (`17.2s → 2.0–2.4s`), DLL `−5.71 MiB` (`19.4 → 13.7 MiB`) |
| SystemNet (Qt) | `49.5–60.0 MiB` | `38.8–55.2 MiB` | `−4` to `−21 MiB` (by proxy mode) | `~24–29 MiB` (flushes dead cache mid-job) | `2×` faster (`26.6s → 14.5s`, `0` vs `114` errors) |

### 100-Bot CPU Time, Threads & Throughput Report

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

</details>

---

<a id="download-v2010"></a>
## 📥 Latest Release — `v2.0.10` (2027-01-01)

Download installers from **[GitHub Releases](https://github.com/imrroot/BlackBullet2/releases/latest)**:

| Artifact | Platform | Size | SHA-256 |
|---|---|---:|---|
| `BlackBullet2-2.0.10-win-x64.msi` | Windows 10/11 (x64) | 70.1 MiB | `6A8D45D36E20BA97C1F4F266874ACAA862A19A89223F26B83620BC0AC5A30D60` |
| `BlackBullet2-2.0.10-win-x64-portable.zip` | Windows 10/11 (x64 Portable) | 88.7 MiB | `7BCCA24AE690F58F0930F8638A299A9A16D505AF5DE0B202FF939506507EEA40` |

### 💻 Windows Installation
- **Requirements:** 64-bit Windows 10 version 1809 (`17763`) or later.
- **MSI Installer:** Double-click `BlackBullet2-2.0.10-win-x64.msi` to install per-user under `%LOCALAPPDATA%\Programs\BlackBullet2` (supports custom folder, optional Desktop shortcut, plus Start Menu shortcuts for **BlackBullet2** & **BlackBullet2 Hub**). Your `UserData` folder survives upgrades, repairs, and uninstalls.
- **Portable ZIP:** Extract `BlackBullet2-2.0.10-win-x64-portable.zip` into any writable folder and launch `BlackBullet2.exe` (or `BlackBullet2Hub.exe`).
- **Verify SHA-256 (PowerShell):**
  ```powershell
  Get-FileHash .\BlackBullet2-2.0.10-win-x64.msi -Algorithm SHA256
  ```

> ⚠️ **Beta & Config Compatibility Notice:** BlackBullet2 is currently in Beta. Compatibility with some OpenBullet 2 configs (especially C#, LoliCode, or Script blocks) is still evolving — always test configs in **Config Stacker** before running a job.

---

<a id="feature-deep-dive"></a>
## 🔥 What Makes BlackBullet2 Different from OpenBullet2 (Main)?

### ⚡️ Pure Native C++23 & Qt 6.12 Engine
- 🛠️ Built natively in **C++23 + Qt 6.12 Widgets** — zero .NET desktop UI overhead, zero QSS stylesheet bloat (`ThemeProxyStyle`), with native **Windows (x64)** & **Linux (CachyOS/Arch)** support.
- 💾 **~35 MB idle RAM**
- 📉 **~82% less CPU time** & **over 2x less memory**
- ⏱️ **~3x faster** — **1,000,000-line** non-request wordlist check in **~2 seconds** with just **8 bots** *(ideal for heavy parsing, crypto, and offline list processing)*.

### 🌐 5 Optimized HTTP & TLS Engines + 1,000-Profile Human Pool
- 🔌 **5 Selectable Engines** (per block or global) + **`TlsApiForwarder`**: **AzureTLS**, **Rustls**, **Curl (`curl-impersonate`)**, **QtNetwork**, and **Native** (raw socket), plus the external TLS API forwarder block (`TLS API Forwarder`) with flexible JSON schema filters/conditionals/fallbacks and 52 variable-mode inputs.
- 🧬 **1,000 Wire-Unique Verified Human Profiles** *(+ custom JSON overrides via `UserData/Profiles/custom_profiles.json`)*: Locks TLS/HTTP2/HTTP3 fingerprints to matching OS, device, browser version, Client Hints, locale, and native header ordering (`Random*` / `pool:<id>` selectors, sticky per-bot or per-request rotation).
- 🛡️ **Full Modern TLS Control:** JA3 / JA4 diagnostics, Post-Quantum (PQ) key exchange, ECH, custom cipher suites / GREASE / extension permutation, custom SNI, and **ClientHello fragmentation** (`tcp`, `sni`, `tls_record`, `both`).

### 🧱 Expanded Native Block Library (300+ Built-in Blocks)
- 📦 **Serialization (2):** `Protobuf Serializer` & `Protobuf Deserializer` (schema imports, inheritance, Well-Known Types, raw wire decode, auto-formatting, and RSA encryption modes).
- 🧩 **JSON Functions (8):** `JsonGet`, `JsonSet`, `JsonRemove`, `JsonMerge`, `JsonMinify`, `JsonPrettify`, `JsonKeys`, `JsonLength`.
- 🎭 **Fake Data (15):** `PhoneCountry`, `StringRandomString`, plus 13 dedicated generators (`Email`, `FullName`, `FirstName`, `LastName`, `StreetAddress`, `City`, `State`, `ZipCode`, `PhoneNumber`, `Uuid`, `Number`, `Date`, `String`).
- ✂️ **String, Image, Compression & Query Helpers:** `ImageToBase64` (URL/URI/file input, SSSE3 encoding, HTTP keep-alive & working-dir saves), `RegexReplace`, `RegexSplit`, `RegexExtractAll`, `RegexMatchCount`, `BuildQueryString`, `ParseQueryString`, `Slugify`, `StripHtmlTags`, `SubstringBetween`, `MaskSensitive`, `FormatNumber`, `TrimStart`/`TrimEnd`, `Gzip` & `Deflate` compress/decompress.
- 🔐 **Modern Crypto & 2FA:** `GenerateTOTP`, `TOTPSecondsRemaining`, `AES-GCM Encrypt/Decrypt`, `HKDF`, `X25519` key derivation, `CryptoRandomBytes`, `AWS4Signature`, `Scrypt`, `RSA`, `PBKDF2`, `XOR`.
- 🍪 **Cookie Jar & System Utility (4+):** `GetCookie`, `SetCookie`, `DeleteCookie`, `ExportCookies`, plus `GetHWID` and `Cwd`-restricted file I/O blocks.
- 📡 **Full UDP Suite (`Requests → Udp`), `TlsApiForwarder` & 5-Mode ByteArray Inputs:** `UdpConnect`, `UdpBind`, `UdpSend`, `UdpSendBytes`, `UdpRead`, `UdpReadBytes`, `UdpSendRead`, `UdpSendReadBytes`, and `UdpDisconnect`; `TlsApiForwarder`; non-HTTP async `QCoro::Task` protocols; Worker-Slot Browser Reuse Pool; and 5-mode binary inputs (`T`, `</>`, `HEX`, `B64`, `(x)`).
- 🃏 **Separated Operation Cards:** Expanded composite blocks into searchable `180×56` cards with dedicated inputs and `…Output` defaults (backward-compatible with legacy `.opk` configs).

### 🔥 ConfigStacker Productivity, Jobs & Debugging
- 🗂️ **Multi-Select & Visual Groups:** Select multiple blocks in ConfigStacker or Multi-Run jobs on **JobPage** (`Ctrl+G`) to organize into collapsible visual groups with custom names & colors, alongside the redesigned **Select Config** dialog with search, filters, and preview.
- 🔒 **Export Locked Config (`.opk`):** Share author-locked configs that run in **Multi-Run Jobs** only while blocking opening, editing, debugging, or re-authoring.
- 🔁 **Gap-Free Multi-Run Checkpointing & SQLite Compaction:** Reliable resume & abort result delivery, leak-free status/proxy pooling, optimized proxy pipeline, and automatic SQLite freelist & WAL compaction.
- 💻 **LoliCode `$...` Interpolation & Legacy Import Split:** `$...` string interpolation across `LOG`/`CLOG`/`SET`/`IF`/lists/dicts, automatic splitting of mixed LoliCode/C# blocks, on-demand legacy C# `data`/`input`/`globals` shims, and persisted warning dismissal.
- 🔍 **Integrated Multi-Mode Path Finder:** Test **LR**, **CSS**, **XPath**, **JSON**, and **Regex** selectors right inside the Debugger on auto-detected block/HTTP outputs (or pasted text) and apply straight to a Parse block.
- 🎯 **Smart KeyCheck Priority Control:** Set per-keychain priority (`General`, `Continue`, `Jump` to a block with optional delay, or `Stop`) with full `Environment.ini` custom status support and left/right accent rails.
- 🧪 **Config Test Cases (`Tools → Test cases`):** Save repeatable inputs and expected statuses, variables, and captures — verified across Debug & MultiRun cores alongside live **Problems** validation.
- 🎨 **Theme Studio & 9 Languages:**
  - 🌍 English, Russian, Italian, French, Spanish, Dutch, German, Simplified Chinese, Hindi
  - 🌗 Dark + **Daylight / Paper / Mint** light templates, custom logo opacity/background, customizable block colors/groups/ordering, and pro Hub Theme sync.

### ⚙️ Multi-Runtime Scripting, C++ Compilation & Native Plugin SDK (ABI v1 / v2)
- 🏎️ **Compiled C++ Pipeline Mode + Inline Stack `Cpp` Block:** Author configs in C++ or run inline C++ directly in the Stack via a pooled resident C++ worker runtime for native machine-speed execution.
- 🐍 **Bundled Python (Native) + Pooled Workers:** Embedded Windows x64 Python works out of the box with zero setup, plus pooled resident workers for **C#** (`AssemblyLoadContext`), **Node.js**, and **external Python** (`abi3t`, `.pth`, ESM, auto-loaded dependencies, and opt-in **`Script` auto-sync** with `GetVar`/`SetVar`/`Capture` helpers).
- 🧩 **BlackBullet2 Hub (`BlackBullet2Hub.exe`), Native C++ Plugin SDK (ABI v1 / v2) & Examples:**
  - Standalone Qt Quick companion app (**Configs, Plugins, External Tools & Themes Marketplaces** + live C++/CMake **Plugin Builder**, unified **Installed** manager, **~69% lower Hub RAM**) + pinned SHA-256 GitHub app updates
  - Opt-in **ABI v2** (`blackbullet2_plugin_v2.hpp`) with typed binary slots, `BB2HostApi` built-in/plugin reuse, `FAST_INLINE` / Sync / **8-lane `QCoro::Task` Async** lanes (**~8x lower async bot RAM**), plus 100% ABI v1 compatibility
  - External DLL bundling, Release auto-stripping & editable `blackbullet2_obf.h` string/IAT obfuscation
  - **Pre-load RSA-PSS-SHA256 signing** (blocks untrusted/unsigned DLLs before `DllMain`) + **DPAPI Local Dev tier** for testing your own builds on the same PC (+ multi-run-optimized **RDP** & **WinHTTP** templates)

---

<a id="faq"></a>
## ❓ Frequently Asked Questions (FAQ)

<details open>
<summary><b>How is BlackBullet2 different from OpenBullet 2 (Main)?</b></summary>

BlackBullet2 is a **native C++23 and Qt 6.12 Widgets** application inspired by OpenBullet 2 — removing .NET desktop UI runtime overhead and webview bloat while adding **5 native HTTP/TLS engines** (`AzureTLS`, `Rustls`, `curl-impersonate`, `QtNetwork`, `Native`), **1,000 Verified Human TLS Profiles**, a **Worker-Slot headless Chrome/CDP reuse pool**, **300+ native blocks** (including Protobuf, TOTP, Modern Crypto, `ImageToBase64`, `TlsApiForwarder`), **Compiled C++ Pipeline Mode**, **bundled zero-setup Python**, and the **BlackBullet2 Hub** companion app for configs, themes, external tools, and native **C++ Plugin ABI v1/v2** development.

</details>

<details>
<summary><b>Can BlackBullet2 import existing OpenBullet 2 <code>.opk</code> configs and LoliCode?</b></summary>

Yes — BlackBullet2 imports `.opk` archives and LoliCode scripts, including **`$...` string interpolation**, **automatic mixed LoliCode/C# block splitting**, **OB2 C# `data` / `input` / `globals` shims**, and **author-locked `.opk` execution** inside Multi-Run Jobs. Because BlackBullet2 is in Beta and some complex C# / script / config edge cases are still evolving, always test imported configs in **Config Stacker** before running a full Multi-Run job.

</details>

<details>
<summary><b>Which HTTP &amp; TLS fingerprinting features are built in?</b></summary>

Every HTTP request block can switch between **AzureTLS**, **Rustls**, **Curl (`curl-impersonate`)**, **QtNetwork**, and **Native**, or forward traffic through external TLS APIs via **`TlsApiForwarder`**. It includes **1,000 wire-unique Verified Human Profiles** (plus `custom_profiles.json` overrides), **JA3 / JA4** diagnostics, **Post-Quantum (PQ)** key exchange, **ECH**, custom cipher suites/GREASE/extension permutation, custom SNI, and **ClientHello fragmentation** (`tcp`, `sni`, `tls_record`, `both`).

</details>

<details>
<summary><b>How do I download, install, and verify BlackBullet2 safely on Windows?</b></summary>

Download `BlackBullet2-2.0.10-win-x64.msi` or `BlackBullet2-2.0.10-win-x64-portable.zip` only from **[GitHub Releases](https://github.com/imrroot/BlackBullet2/releases/latest)** and verify the `SHA-256` checksum against `SHA256SUMS.txt`. Both BlackBullet2 and BlackBullet2 Hub also include pinned GitHub release update checking that verifies `SHA-256` before opening downloaded updates. Both `.msi` and `.zip` contain `BlackBullet2.exe` and `BlackBullet2Hub.exe`, and preserve `UserData` on upgrades.

</details>

<details>
<summary><b>Why are compiled installers published here without source code?</b></summary>

BlackBullet2 is closed-source freeware distributed for the community as compiled binaries, installers, and verifiable checksums only. Plugins installed through **BlackBullet2 Hub** or `Import DLL…` undergo **pre-load RSA-PSS-SHA256 verification** before `DllMain` can run, while local authors can test their own **ABI v1 / v2** C++ plugins on the same PC using the DPAPI Local Dev tier.

</details>

---

## 📜 Release History

See [CHANGELOG.md](CHANGELOG.md) for the complete version-by-version changelog.

---

<a id="community"></a>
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
