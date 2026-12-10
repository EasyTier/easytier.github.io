<img align="right" src="/assets/YukariIcon.svg" alt="Yukari" width="120" height="120" style="margin-left: 1rem;">

# Yukari


Yukari 是基于 [EasyTier](https://github.com/EasyTier/EasyTier) 构建的跨平台去中心化组网应用。在保留 EasyTier 完整功能的同时，我们在用户体验设计上进行了优化，以降低组网难度。

- 官方网站与文档：[yukari.simonshiki.top](https://yukari.simonshiki.top)
- 项目地址：[github.com/SimonShiki/yukari](https://github.com/SimonShiki/yukari)
- 下载地址：[GitHub Releases](https://github.com/SimonShiki/yukari/releases)

## 截图

![Yukari](/assets/yukari-overview.webp)

## 功能

- **跨平台支持** 目前支持 Windows、Linux 和 Android，苹果系统的支持在计划当中。
- **作为系统服务运行** 支持以系统服务的方式运行网络，让虚拟网络脱离 App 本身运行。在 Android 上，服务模式依赖 KernelSU 或 Magisk 模块。
- **轻松组网** 跟着提示一步步操作，应用会帮你搭建和管理网络。
- **完整的 EasyTier 功能** 包含了当前 EasyTier 支持的功能，以更友好的方式呈现，同时保持与原有 EasyTier 的兼容性。
- **快速分享** 除了正常的文件导出外，还可以将网络或共享节点以二维码的方式分享给其他人。
- **可选的 AI 相关功能** 提供可选的、带 MCP 支持的 CLI 以及配套的 skills，可以让你喜爱的 Agent 帮你快速组网。

## 安装

我们在 [GitHub Releases](https://github.com/SimonShiki/yukari/releases) 页面发布新版本。
每个 Release 都包含 Yukari GUI 本体、Android 的 KernelSU 模块，以及供 Agent 使用的可选 CLI。如果你不确定该选哪一个，请前往[我们的网站](https://yukari.simonshiki.top)下载！

详细教程请查阅 [Yukari 使用指南](https://yukari.simonshiki.top/zh/guide/getting-started)。

## 许可证与反馈

- Yukari 使用 [AGPL-3.0-only](https://github.com/SimonShiki/yukari/blob/trunk/LICENSE) 进行开源。
- 核心组网功能由 [EasyTier](https://github.com/EasyTier/EasyTier) 提供，Yukari 主要提供其外围系统集成和界面封装。
- 问题反馈：[GitHub Issues](https://github.com/SimonShiki/yukari/issues)。
