# 第三方组件与许可

> 简体中文 | [English](third-party-notices.en.md)

清夜视频下载助手会独立调用或随安装包分发若干第三方软件。各组件的版权归其作者所有，并分别受其许可证约束；本软件的许可协议不替代这些开源许可证。

## 官方文件

| 文件或入口 | 说明 |
|---|---|
| [第三方软件声明（中文）](THIRD_PARTY_NOTICES.txt) | 随包第三方组件清单、版本、许可与获取方式 |
| [完整许可证包](https://downvid.cn/static/licenses.zip) | 665 KB；各组件许可证原文、Python 依赖清单、Node.js 与 npm 依赖许可证（`licenses/node_pot`） |
| [licenses 仓库 Releases](https://github.com/wen18a-sys/licenses/releases) | 历史开源许可与对应源码发布记录 |

## 主要随包组件

| 组件 | 版本 | 许可证 | 用途 |
|---|---|---|---|
| Python | 3.12.9 | PSF License | 内嵌运行时 |
| QuickJS | 2024-01-13 | MIT | 站点签名脚本执行（`downvid_js.exe`） |
| Node.js | 22.23.4 | MIT | YouTube poToken 铸造时执行 `mint_pot.js` |
| 随包 npm 依赖 | 30 个包（含 jsdom、bgutils-js 等） | MIT / ISC / BSD / Apache-2.0 等 | 上述 Node.js 铸造环境 |
| libtorrent | 2.1.1 | BSD-3-Clause | BT / 磁力下载（按需加载） |
| meriyah | 6.1.4 | ISC | 解析站点签名脚本用 JavaScript |
| astring | 1.9.0（生成器部分内置） | MIT | 语法树重新生成代码 |
| Pillow | 12.3.0 | HPND | 图像处理依赖 |
| pystray | 0.19.5 | LGPL-3.0 | 系统托盘 |
| ip2region | — | Apache-2.0 | 离线 IP 归属地查询 |
| china-operator-ip | — | MIT | 中国运营商 IP 段数据 |
| Microsoft Visual C++ 运行库 | — | Microsoft 可再发行组件条款 | 内嵌运行库 |

> 上表为摘要，完整名单、版本、版权与许可证原文以 [第三方软件声明](THIRD_PARTY_NOTICES.txt) 和 [完整许可证包](https://downvid.cn/static/licenses.zip) 为准。

## DRM 声明

本发行版**不包含** pywidevine，也不提供 DRM 解密、许可证密钥提取或受保护内容解密组件。请遵守内容版权、平台服务条款和所在地法律法规。
