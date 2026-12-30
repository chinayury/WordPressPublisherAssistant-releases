# WordPress 发布助手 · 程序包发布仓库

WordPress 内容发布工作台：通过 WordPress REST API 直连发布，支持 Markdown 编辑预览、批量发布、文章更新、查询去重、媒体库、图床上传与 AI 协同改写。

> 本仓库仅提供编译好的 Windows 程序包与校验和，**源码不公开**。

## 最新版本

| 版本 | 日期 | 程序包 | 校验和 |
| --- | --- | --- | --- |
| v0.2.2 | 2026-12-30 | [WordPressPublisherAssistant-0.2.2-Windows-x64.zip](https://github.com/chinayury/WordPressPublisherAssistant-releases/releases/download/v0.2.2/WordPressPublisherAssistant-0.2.2-Windows-x64.zip) | [.sha256](https://github.com/chinayury/WordPressPublisherAssistant-releases/releases/download/v0.2.2/WordPressPublisherAssistant-0.2.2-Windows-x64.zip.sha256) |

历史版本见 [Releases](https://github.com/chinayury/WordPressPublisherAssistant-releases/releases) 与 [CHANGELOG.md](CHANGELOG.md)。

## 安装与启动

1. 从 [Releases](https://github.com/chinayury/WordPressPublisherAssistant-releases/releases) 下载 `WordPressPublisherAssistant-<版本>-Windows-x64.zip` 与同名 `.sha256`；
2. 核对校验和（可选，PowerShell）：`Get-FileHash .\WordPressPublisherAssistant-0.2.2-Windows-x64.zip -Algorithm SHA256`，结果应与 `.sha256` 文件中的摘要一致；
3. 解压到任意目录（程序免安装，不写系统目录）；
4. 双击 `启动发布助手.bat`，或直接运行 `WordPress发布助手.exe`；
5. 首次启动后进入「设置」页，填写站点 URL、用户名与 WordPress 应用密码，保存后即可使用。

程序没有代码签名，首次运行时 Windows SmartScreen 可能提示「Windows 已保护你的电脑」，点「更多信息 → 仍要运行」即可。

## 系统要求

- Windows 10 / 11（x64）
- 目标机器无需安装 Python 或其他运行时
- 配置与凭据保存在程序目录的 `wp_publisher.db`（Windows DPAPI 加密，仅本机本用户可解密，请勿拷贝到其他机器）

## 许可协议

许可协议：AGPL-3.0-or-later（程序包）。本程序是自由软件：你可以遵照 GNU Affero 通用公共许可证第 3 版或后续版本的规定，重新分发和/或修改它；详见 [LICENSE](LICENSE)。本页仅提供程序包，源码不公开；第三方组件许可见 [NOTICE](NOTICE)。

开发者：智维ITMSKY ｜ 版权：Copyright (C) 2026 智维ITMSKY ｜ 官网：http://www.itmsky.com

## 问题反馈

使用中遇到问题或有功能建议，请在本仓库 [Issues](https://github.com/chinayury/WordPressPublisherAssistant-releases/issues) 提出（请勿附带站点密码等敏感信息）。
