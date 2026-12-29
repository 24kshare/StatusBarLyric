# 状态栏歌词（StatusBarLyric）API 29 分支（Android 10）· 非官方 fork

> 本分支是 [Block-Network/StatusBarLyric](https://github.com/Block-Network/StatusBarLyric) 的**非官方修改分支**，与原作者无关，不收费、不商用。
> 上游默认分支保持原样（含原 `README.md`、`LICENSE` 与 `EULA`）；本分支所有改动以 `patches/statusbarlyric-api29.patch` 提供，由手动触发的 Actions 应用后构建。
> 本 `api29` 分支在 `patch` 分支基础上把 `minSdk` 从 30 降到 29，用于支持 Android 10（API 29），属于**实验性支持**；Android 11+ 用户请使用 `patch` 分支。

## 分支与同步策略

- **不自动同步上游**：避免上游改动删减或覆盖本分支功能；需要同步时手动评估并重新生成 patch。
- **原项目分支**：沿用上游代码与 `README.md`，不作改动。
- **本 `api29` 分支**：基于 `patch` 分支，仅增加 `patches/`、`README-Patch.md`、`.github/workflows/build-patch.yml`；构建时由 workflow 检出当前分支并执行 `git apply patches/statusbarlyric-api29.patch`。
- **Actions 仅 `workflow_dispatch`**：push 不会触发任何构建，需手动点击运行。

## 本分支新增 / 修改的功能

- **迁移 SuperLyricApi 4.0**：`SystemUILyric` 改用 `SuperLyric` / `LyricListener` / `LyricView` 订阅歌词，替代旧版 `ISuperLyric.Stub()` / `SuperLyricTool`；移除 `base64Icon` 数据流，保留「全局自定义图标 > 按包名内置图标」兜底；R8 保留 `com.hchen.superlyricapi.**` 构造与隐藏 API 规则。
- **模块结构重构**：新增 `ModuleApp`、`ModuleContext`、`ConfigBridge`、`AboutPage`，删除 `assets/xposed_init` 与 `hook/module/Self.kt`，改用 `resources/META-INF/xposed/java_init.list` 初始化。
- **MIUI 与设置页修复**：`XiaomiHooks`、`FocusNotifyController`、`ConfigTools`、多语言文案与更新日志补充。

## Android 10（API 29）适配

- `app/build.gradle.kts` 的 `minSdk` 由 30 调整为 29，其余依赖最低 SDK 均 ≤26（libxposed 26、SuperLyricApi 26、MIUIX 0.4.3 26、Compose 21）。
- Android 10 上核心挂载仍依赖内置视图选择器：首次使用需在应用内选择时钟 `TextView`；`CentralSurfacesImpl` 为 Android 12+ 类，在 Android 10 上会被跳过，依赖它的自动隐藏 / 状态栏模式功能不可用；隐藏通知图标、MIUI 相关开关在 Android 10 / MIUI 11~12 上可能与预期不同。未在 Android 10 真机全量验证，欢迎反馈日志。

**基线**：上游 commit `bd2ec998c4a4`（`7.2.0`）。`api29` 分支 patch 共 36 个文件，约 +1208 / -262 行（含 `patch` 分支原有改动与 API 29 适配）。

## 项目引用与开源协议

| 项目 | 许可 | 用途 |
|---|---|---|
| [Block-Network/StatusBarLyric](https://github.com/Block-Network/StatusBarLyric) | GPL-3.0（仓库 `LICENSE`）及 `doc/EULA.md` | 上游主体，保留原版权、许可与上游 README。上游作者已在 TG 声明停止维护、不再精力更新，允许任何人接手；本分支仍按 GPLv3 §5(a)/§5(c) 显著标注修改并整体以 GPLv3 提供 |
| [HChenX/SuperLyricApi](https://github.com/HChenX/SuperLyricApi) | LGPL-2.1 | `com.github.HChenX:SuperLyricApi:4.0`（JitPack 依赖），按 LGPL §6 声明并允许重链接 |

本分支整体以 **GPL-3.0** 提供，保留上游全部版权与许可声明；按 GPLv3 §6，发布二进制时随附对应版本完整源码（本仓库即对应源码，Release 打 tag 归档）。EULA 中与 GPLv3 冲突的附加限制按 GPLv3 §7 视为可移除的 further restriction；本分支不商用、不收费、不冒充官方发布。

## 构建环境与手动构建

- **JDK 21**（Temurin / Zulu 均可），Gradle Wrapper 沿用上游版本。
- 在仓库 **Settings → Secrets and variables → Actions** 创建 4 个 Repository secrets：

| Secret | 内容 |
|---|---|
| `KEY_STORE` | JKS keystore 文件的 **Base64 文本**（`base64 -w0 key.jks`） |
| `KEY_STORE_PASSWORD` | keystore 密码 |
| `ALIAS` | 签名 key alias |
| `KEY_PASSWORD` | 签名 key 密码 |

- 进入 **Actions → Build Patch (Manual) → Run workflow**，选择 `api29` 分支；`patch_file` 留空使用 `patches/statusbarlyric-api29.patch`。
- 构建成功后在 **Artifacts** 下载 `StatusBarLyric-api29-release`；`key.jks` 与 `local.properties` 在构建结束后自动清理。

## 免责声明

仅供个人学习与研究使用；与上游作者、音乐平台及任何第三方无关联。使用本模块产生的后果由使用者自行承担，不得商用或牟利。
