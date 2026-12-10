<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.webp" />
  <img alt="Tim2354 · Blue-Hour Twilight Silk & Liquid Glass" src="./assets/banner-light.webp" width="100%" />
</picture>

<br/>

**[CST Pilot 官网](https://cst-pilot.cstoa.top/) · [电子邮箱](mailto:tim2354@foxmail.com)**

</div>

## 贡献

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-cst-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-cst-light.svg" />
  <img alt="Blue-Hour 3D GitHub Contribution Graph" src="./profile-3d-contrib/profile-cst-light.svg" width="100%" />
</picture>

</div>

| 项目 | 说明 | Stars |
| --- | --- | --- |
| **[SCAU-Computer-Serving-Team/cst-pilot](https://github.com/SCAU-Computer-Serving-Team/cst-pilot)** | 便携式 Windows 现场诊断 Agent 套件（[官网](https://cst-pilot.cstoa.top/)）。Rust 2024 单体多端架构（GPUI / TUI / React 19），安装包 41 MB；内置纯 Rust `$MFT` 并行扫描、`PathGuard`、BitLocker 脱敏 Hook 与双 Ed25519 + WAL 回滚更新器。 | ![Stars](https://img.shields.io/github/stars/SCAU-Computer-Serving-Team/cst-pilot?style=flat-square&label=Stars&labelColor=17181f&color=3b6bf5) |
| **[SCAU-Computer-Serving-Team/cst-pilot-server](https://github.com/SCAU-Computer-Serving-Team/cst-pilot-server)** | CST Pilot 生产遥测与签名版本分发服务端（Go + SQLite + Nginx），提供 Ed25519 防重放安装鉴权与多级限流。 | ![Stars](https://img.shields.io/github/stars/SCAU-Computer-Serving-Team/cst-pilot-server?style=flat-square&label=Stars&labelColor=17181f&color=3b6bf5) |
| **[Here-Tim2354/MinimumAgentLoop](https://github.com/Here-Tim2354/MinimumAgentLoop)** | 从零手写的极简 Python Agent Loop，包含思考链、Bash 工具调度、沙箱隔离与 CLI 权限模式。 | ![Stars](https://img.shields.io/github/stars/Here-Tim2354/MinimumAgentLoop?style=flat-square&label=Stars&labelColor=17181f&color=3b6bf5) |

<details>
<summary>更多开源仓库</summary>

| 项目 | 说明 | Stars |
| --- | --- | --- |
| **[Here-Tim2354/Nice-Obsidian-Template](https://github.com/Here-Tim2354/Nice-Obsidian-Template)** | 个人 Obsidian 知识库与笔记模板。 | ![Stars](https://img.shields.io/github/stars/Here-Tim2354/Nice-Obsidian-Template?style=flat-square&label=Stars&labelColor=17181f&color=484852) |
| **[Here-Tim2354/CodexGuide](https://github.com/Here-Tim2354/CodexGuide)** | 面向开发者与团队的 Codex 实践指南（Fork）。 | ![Stars](https://img.shields.io/github/stars/Here-Tim2354/CodexGuide?style=flat-square&label=Stars&labelColor=17181f&color=484852) |

</details>

## 我对技术的看法

1. **规约先于实现** — 在让 Agent 写代码之前，先把问题边界、接口契约和验收条件写清楚。模型输出速度越快，前置规约、静态边界门禁与独立只读审查的价值越高。
2. **重心在模型之外的 Harness** — 单次模型调用的效果迅速趋同，真正决定系统可靠度的是运行层：上下文组织、缓存命中、工具权限拦截、状态机回退与错误分层。
3. **审美与性能同属工程约束** — 克制的界面依靠纯净灰阶、光学对齐和节制材质，同时必须接受低配实机帧率、便携体积与首包耗时的硬指标检验。
4. **用可核验的线上产物说话** — 持续演进的代码提交、公网可访问的工具本体与真实用户场景里的排障记录，比任何概念堆砌都更有说服力。

---

<sub>Tim2354 · 廖信同 · Guangzhou · <a href="https://cst-pilot.cstoa.top/">cst-pilot.cstoa.top</a> · <a href="mailto:tim2354@foxmail.com">tim2354@foxmail.com</a></sub>
