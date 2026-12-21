# Third-party components and licenses

> English | [简体中文](third-party-notices.md)

DownVid calls or bundles a number of third-party programs. Each component is copyrighted by its authors and governed by its own license; the DownVid license does not replace those open-source licenses.

## Official documents

| File or link | Description |
|---|---|
| [Third-party notices (English)](THIRD_PARTY_NOTICES_en.txt) | Bundled components, versions, licenses and source links |
| [Complete license bundle](https://downvid.cn/static/licenses.zip) | 665 KB; full license texts, Python package list, Node.js and npm dependency licenses (`licenses/node_pot`) |
| [licenses repository Releases](https://github.com/wen18a-sys/licenses/releases) | Archive of previous open-source license and source releases |

## Main bundled components

| Component | Version | License | Purpose |
|---|---|---|---|
| Python | 3.12.9 | PSF License | Embedded runtime |
| QuickJS | 2024-01-13 | MIT | Executing site signature scripts (`downvid_js.exe`) |
| Node.js | 22.23.4 | MIT | Runs `mint_pot.js` for YouTube poToken minting |
| Bundled npm packages | 30 packages (jsdom, bgutils-js and others) | MIT / ISC / BSD / Apache-2.0 etc. | The Node.js minting environment above |
| libtorrent | 2.1.1 | BSD-3-Clause | BT / magnet downloads (loaded on demand) |
| meriyah | 6.1.4 | ISC | Parsing JavaScript used in site signature scripts |
| astring | 1.9.0 (generator portion inlined) | MIT | Regenerating code from the syntax tree |
| Pillow | 12.3.0 | HPND | Image dependency |
| pystray | 0.19.5 | LGPL-3.0 | System tray |
| ip2region | — | Apache-2.0 | Offline IP-region lookup |
| china-operator-ip | — | MIT | Chinese ISP IP ranges |
| Microsoft Visual C++ Runtime | — | Microsoft redistributable terms | Embedded runtime libraries |

> This table is a summary. For the complete list, versions, copyright notices and license texts, refer to the [Third-party notices](THIRD_PARTY_NOTICES_en.txt) and the [complete license bundle](https://downvid.cn/static/licenses.zip).

## DRM notice

This distribution does **not** include pywidevine and does not provide DRM decryption, license-key extraction or protected-content decryption components. Please respect copyright, platform terms of service and your local laws.
