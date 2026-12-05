> [!CAUTION]
> **中国大陆下载与传播限制**
>
> **禁止在中国大陆地区下载、复制、分享、传播本软件及通过本软件获取的相关资源；不得提供相关下载链接或传播服务。**
>
> 本条亦适用于相关安装包、更新包、镜像与转发。若不符合本条要求，请停止获取、传播本应用并退出。

<div align="center">

<br />

<img src="hghubx.svg" alt="HGhubX 应用图标" width="96" height="96" />

# HGhubX

跨平台纯壳视频客户端，不内置任何视频源，按需接入第三方插件与站点订阅。

`v3.4.1` · `TV v3.4.0` · `Rust + Tauri 2` · [`PolyForm Noncommercial 1.0.0`](LICENSE)

[**前往 Releases 下载**](https://github.com/zxsos/HGhubX/releases) · [全平台安装包](#下载与安装) · [三步上手](#三步开始使用) · [使用须知](#使用须知与免责声明) · [插件与工程](#插件开发与工程入口) · [TG 反馈群](https://t.me/HGhubX)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-overview-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-overview-light.webp" />
  <img src="docs/assets/hero-overview-dark.webp" alt="HGhubX 全平台界面概览，包含桌面端、手机端、iPhone Duo 折叠屏与 Android TV" width="100%" />
</picture>

<sub>覆盖 Windows、macOS、Linux、Android、Android TV、iOS 与 HarmonyOS；全端支持深浅双主题，TV 版保持深色大屏体验。</sub>

</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-dark.svg" alt="" width="100%" />
</picture>

## 多端形态与观影体验

### 桌面端与播放体验

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/scene-desktop-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/scene-desktop-light.webp" />
  <img src="docs/assets/scene-desktop-dark.webp" alt="HGhubX 桌面端播放界面，呈现影院模式、流体右侧面板与画质播控功能" width="100%" />
</picture>

- **画质、听感与追剧体验**：支持 HLS 与 MP4 直链播放，高清画质在不支持硬件解码的设备上自动平滑回退标准流（HEVC 自动回退）；提供三档「画面增强」（标准／强／极强）、边缘「微光效果」与「平衡音量」；支持全端统一 `0.5×–3×` 倍速、自定义跳过片头片尾（片尾 5 秒可取消倒计时连播）、下集预热、全入口自动续播与一键「继续观看」、播放锁定、画中画保活及闲置时自动淡化隐藏控件。
- **宽屏桌面效率**：按 `T` 进入「影院模式」收起侧栏专注画面；右侧流体停靠面板一键切换「详情」「选集」「评论」，超过 50 集自动分段选集并支持倒序；按 `?` 随时查看完整快捷键清单，支持滚轮切集、列表页 `/` 页内检索与 `hghubx://` 深链唤起；宽屏主从分栏设置支持 `/` 或 `Ctrl/⌘+F` 即时搜索，并直接内嵌视频源管理。

### 移动端与 iPhone Duo 折叠屏

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/scene-mobile-duo-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/scene-mobile-duo-light.webp" />
  <img src="docs/assets/scene-mobile-duo-dark.webp" alt="iOS 竖屏播放、iPhone Duo 展开内屏分栏与 Android／鸿蒙搜索界面预览" width="100%" />
</picture>

- **直觉触控与可定制画面**：长按画面即可倍速播放，左右滑调档、单手上滑锁速；支持左／中／右三区双击（快退 10 秒／播放暂停／快进 10 秒）、双指捏合缩放与底部加粗高亮进度轨；在「设置」→「播放控件」可独立开关 9 项画面按钮或一键启用「极简画面」，常驻「更多」面板收纳常用控制；支持可横向滑动切页的液态玻璃底栏、左缘右滑预览返回，在 Android／iOS／HarmonyOS 上接入原生触觉反馈、全屏沉浸隐藏系统栏与方向控制，另可选开启「OLED 防烧屏」。
- **iPhone Duo 四形态自适应**：自动识别 5.36" 外屏、7.58" 展开内屏、书本半折与坐姿半折形态；内屏展开时「详情」「选集」「评论」停靠侧栏，书本半折自动对齐中折痕分栏，坐姿半折切为上屏观影、下屏深色播控台，开合切换全程不断流。

### Android TV 独立大屏版

<p align="center">
  <img src="docs/assets/scene-tv-dark.webp" alt="HGhubX TV 独立大屏版界面预览，呈现深色遥控器焦点导航、首页展示区与本机拼音首字母检索" width="100%" />
  <br />
  <sub>HGhubX TV（<code>com.hghubx.tv</code>）以 <code>tv-v*</code> 独立渠道发布，专为深色大屏与遥控器焦点导航设计。</sub>
</p>

- **遥控器优先与免打字检索**：针对方向键、确认键、返回键与频道键设计焦点导航与首页焦点展示区，长按或右键「首页」即可快捷切源；内置本机片库索引与**拼音首字母快搜**，遥控器点按字母即可搜索中文片名。
- **客厅守护与广泛兼容**：提供 4 位启动解锁 PIN 锁、电视过扫画面边距校准、「OLED 防烧屏」（任意遥控键即刻唤醒）、「画面增强」、跳过片头片尾与应用内一键下载校验更新；底层兼容低至 Chromium 60 WebView 的老款电视与电视盒子。

### 纯壳生态、内容发现与安全防线

- **纯壳视频源全生命周期管理**：不内置任何在线源；支持 HGhubX v1 源包（QuickJS 沙箱隔离、清单校验与 Ed25519 验签）与 MacCMS／TVBox 站点订阅（不运行 TVBox JAR，不抓取网页详情）；提供源置顶、分组、备注、一键批量健康检查与「清理未通过」、自动检查更新与上一版本回滚、单源导出 `hghubx-src://` 分享口令，以及全端快捷切源（`Ctrl/⌘+Shift+S`／长按「首页」）与播放报错页就地切线、切源、改代理。
- **内容发现与个人片库**：支持置顶最多 24 个标签定制随机首页，屏蔽最多 200 个标签并可选隐藏无标签内容（在加载播放前拦截）；支持图文帖子、创作者目录与主页及频道／标签按指标排序；「我的收藏」支持本地快照秒开与「观看状态 × 连载状态」双轴组合筛选，游客数据按视频源隔离并坚持「未知不是空」。
- **官方 v2 多语言体系**：内置简体中文、繁體中文、English 三语（离线秒切、不可卸载），支持在「设置」→「语言」或底部快捷语言浮岛按需下载并校验官方社区语言包（不开放第三方任意导入），译者可使用零 Rust 命令行工具贡献翻译（见 [`i18n/README.md`](i18n/README.md)）。
- **严格安全模式与可验证交付**：默认开启「严格安全模式」（防内网穿透、DNS 固定、禁止 HTTPS 降级、逐跳重定向校验）；支持「跟随系统」「自定义（HTTP／HTTPS／SOCKS）」「直连」三模式代理与保存前草稿探测，以及一键复制脱敏网络诊断报告；支持桌面 Minisign 公钥验签与 Android／TV SHA-256 校验的应用内更新，正式发布均附带 `SHA256SUMS.txt` 与 SLSA 构建溯源证明。

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-dark.svg" alt="" width="100%" />
</picture>

## 下载与安装

官方唯一发布渠道为 [GitHub Releases](https://github.com/zxsos/HGhubX/releases)，分为**标准版**（`v*`，当前 `v3.4.1`）与 **Android TV 独立版**（`tv-v*`，当前 `tv-v3.4.0`）两条渠道。正式发布均附带 `SHA256SUMS.txt` 与 SLSA 构建溯源证明。

| 平台 | 发布渠道 | 安装包与说明 |
| --- | --- | --- |
| **Windows** | 标准版（`v*`） | `x64-setup.exe`（安装版，支持应用内验签更新）、`x64_portable.zip`（便携版） |
| **macOS** | 标准版（`v*`） | `universal.dmg`（Apple Silicon／Intel 通用，支持应用内验签更新） |
| **Linux** | 标准版（`v*`） | `amd64.deb`、`x86_64.rpm`（支持应用内验签更新；WebKitGTK 环境不启用「画面增强」「微光效果」与「平衡音量」） |
| **Android（手机／平板）** | 标准版（`v*`） | 按设备架构选择 `arm64.apk`、`arm.apk` 或 `x86_64.apk`（应用标识 `com.hghubx.app`，支持应用内校验更新） |
| **Android TV（电视／盒子）** | TV 独立版（`tv-v*`） | 按设备架构选择 `HGhubX-TV_*_arm64.apk`、`arm.apk` 或 `x86_64.apk`（如 `HGhubX-TV_3.4.0_arm64.apk`；应用标识 `com.hghubx.tv`，面向遥控器焦点导航，**请勿在电视上安装手机版**） |
| **iOS** | 标准版（`v*`） | `ios.ipa`（未签名，需自行签名安装；含 iPhone Duo 折叠屏适配，受原生音频链路限制不含「平衡音量」） |
| **HarmonyOS** | 标准版（`v*`） | `ohos_arm64_unsigned.hap`（未签名，需自行签名安装） |

同签名、同应用标识覆盖安装会保留本地视频源、收藏、观看记录、偏好与已下载语言包（TV 版同时保留本机片库与启动 PIN）。问题反馈请优先提交 [GitHub Issues](https://github.com/zxsos/HGhubX/issues)，安全漏洞请按 [`SECURITY.md`](SECURITY.md) 私密报告，也可加入 [TG 反馈群](https://t.me/HGhubX) 交流与获取发布动态。

## 三步开始使用

安装完成后，按以下三步导入视频源即可开始使用：

1. **试用离线示例源**
   首次启动时，在「导入视频源」页点击「试用离线示例源」即可体验完整界面与操作；了解后随时可点击「移除示例源」。

2. **导入源包或站点订阅**
   在首次启动的「导入视频源」页，或「设置」→「视频源」提交视频源：
   - **HGhubX v1 视频源包**：导入 `.json`／`.hgsrc` 文件、`hghubx-src://` 分享口令或 HTTPS 链接；桌面全平台与 iOS／Android 均可直接从系统文件管理器或分享面板打开源文件。
   - **MacCMS 站点订阅**：兼容 MoonTV／LunaTV 的 `api_site` 清单与 TVBox 的 `sites` 清单，导入前可并发检测播放连通性，在「订阅清单」中勾选后点击「导入所选」。支持裸 JSON、Base64、Base64URL 与 Base58，仅选取 `type: 1` 或接口含 `/provide/vod` 的 HTTPS MacCMS v10 JSON 接口；不运行 TVBox JAR，也不读取 `api_site.*.detail` 抓取网页详情。

3. **局域网推源／扫码双向同步 TV**
   Android TV 支持局域网直接推送单个 v1 源包或分享口令。若使用站点订阅或希望跨端同步片库，先在手机端导入并启用需要同步的站点，确保手机与电视处于同一局域网：电视端打开首次启动的「导入视频源」或「设置」→「手机同步」，手机端打开「设置」→「视频源」→「连接 TV」（移动端也可在「我的」直接打开），扫码或输入配对码并点击「配对并同步」；已配对设备后续可直接使用「双向同步」，同步内容涵盖**当前启用的视频源、视频与图文收藏、观看记录、屏蔽标签以及清晰度与线路偏好**。

订阅识别规则、网页详情限制与局域网推源细节见 [站点订阅兼容](docs/source-plugins/README.md#站点订阅兼容)。

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-dark.svg" alt="" width="100%" />
</picture>

## 使用须知与免责声明

- **项目定位**：本项目仅供**学习与技术交流**，不内置视频源，也不提供、存储或分发任何音视频内容，与任何内容提供方无关联，作者不参与内容的制作、上传与分发。
- **内容归属**：所有内容均来自使用者自行导入的第三方视频源或上游站点，版权归原作者与上游站点所有。
- **官方渠道与合规责任**：官方唯一发布渠道为 [GitHub Releases](https://github.com/zxsos/HGhubX/releases)，任何第三方修改版均与作者无关，请自行甄别。使用者应自行遵守所在地法律法规，因使用本项目产生的任何后果由使用者自行承担。
- **权益联系与下架配合**：如版权方、上游站点、平台或有关机构认为本仓库或官方发布渠道的内容涉及权益，请通过 [GitHub Issues](https://github.com/zxsos/HGhubX/issues) 联系；维护者会尽快核实并配合处理，包括修改或移除内容、暂停功能、停止维护、归档或调整仓库可见性。

使用本项目时，须遵守**非商业使用、不给上游增压、不二次分发、不公开传播接口与直链、24 小时内删除相关资源及遵守当地法律**等核心边界。

<details>
<summary>完整使用须知（7 项行为边界）</summary>

- **以访客身份正常使用**：像普通访客一样浏览，请勿滥用本项目。
- **不要给上游增加压力**：本项目本身不提供下载功能，请勿改动代码做批量下载／批量抓取，勿高频轮询、并发轰炸接口或挂机刷播放量；勿改小或关闭内置封面与播放列表缓存。
- **尊重上游版权**：不去除水印与站点标识，不将剧集搬运、转码、修改后二次分发到网盘、资源站或其他 App 等，更不得改完出售。
- **不要公开传播接口与直链**：接口地址、播放直链、解密方式请勿公开张贴或打包成「资源站」。
- **不要商业化**：禁止打包出售、接入广告／会员／付费点播，或作为收费服务的一部分分发（详见 [许可证](#许可证)）。
- **合理使用**：仅供个人学习、研究与自用；请在 24 小时内删除相关资源，并支持正版。
- **遵守当地法律**：使用者应自行判断并承担合规责任。

</details>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-dark.svg" alt="" width="100%" />
</picture>

## 插件开发与工程入口

### 视频源插件与多语言贡献

- **HGhubX v1 视频源插件**：从 [视频源插件开发指南](docs/source-plugins/README.md) 起步，查阅 [插件方法参考](docs/source-plugins/methods.md)、[包格式与宿主接口](docs/source-plugins/host.md)、[源契约 RFC](docs/rfc/0001-source-contract.md)、[v1 类型声明](sdk/source-plugin/v1/index.d.ts) 与可复制的 [离线示例源](examples/sources/demo-offline/)。
- **社区语言包翻译**：无需安装 Rust，按 [`i18n/README.md`](i18n/README.md)（[English](i18n/README.en.md)）使用本地预览工具或直接提交 PR 即可贡献新语言。

### 工程贡献与 Agent 入口

开源贡献流程见 [`CONTRIBUTING.md`](CONTRIBUTING.md)，安全策略与私密漏洞报告见 [`SECURITY.md`](SECURITY.md)。开发者与 coding agent 请先读 [`AGENTS.md`](AGENTS.md)，再通过 [`docs/subsystems/README.md`](docs/subsystems/README.md) 定位目标子系统，配套查阅 [`docs/architecture.md`](docs/architecture.md)、[`docs/code-standards.md`](docs/code-standards.md) 与 [`docs/lessons.md`](docs/lessons.md)。本地统一检查入口为 `make check`，合并门禁与验证记录以 GitHub Actions 为准。

<details>
<summary>仓库目录结构</summary>

| 目录 | 内容 |
| --- | --- |
| `src/app/` | 应用装配、页面栈、窗口壳与启动门 |
| `src/features/` | 首页与 Feed、播放、账号、分类、发现、图文、搜索、设置 |
| `src/tv/` | 独立 Android TV 版界面、遥控器焦点与本地搜索片库 |
| `src/shared/` | IPC、共享状态、存储、自动选线、诊断与跨功能 UI |
| `src/styles/`、`src/index.css` | 统一样式入口与样式文件 |
| `i18n/` | 多语言基准词条、官方语言包与零 Rust 翻译工具链 |
| `src-tauri/src/` | Rust 的 API、网络、媒体、线路、视频源沙箱与平台实现 |
| `sdk/`、`examples/sources/` | 视频源插件 v1 类型声明与离线示例源 |

</details>

<details>
<summary>升级与环境变量兼容</summary>

- **存储键迁移**：本地收藏、观看记录、偏好、切集迁移标记与主题统一使用 `hghubx_*`。首次启动时自动从同存储空间的旧 `hghub_*`／`hg.autoLine` 迁移，已有新数据优先，写入新键成功后才清理对应旧键；写入失败则保留并继续读取旧数据，下次启动重试（不跨应用标识或跨浏览器配置目录读取其他安装的数据）。
- **环境变量**：统一使用 `HGHUBX_PROXY`、`HGHUBX_STRICT`、`HGHUBX_TEST_COVER_URL`、`HGHUBX_TEST_MEDIA_URL` 与 `HGHUBX_TEST_MEDIA_OUTPUT`。新变量未设置时兼容回退旧 `HGHUB_*`；显式设置的新值（含空值）优先；安全模式命令行参数仍优先于环境变量。
- **网络诊断脱敏**：网络诊断中的显式代理字段统一为 `HGHUBX_PROXY`，展示兼容读取后的有效值并保持脱敏。

</details>

## 许可证

本项目自 `v1.1.0` 起采用 [PolyForm Noncommercial License 1.0.0](LICENSE) —— **仅限非商业用途**。

- **允许**：个人学习、研究、自用、爱好项目及在非营利组织内部使用；允许自由修改、二次开发。
- **禁止**：任何商业用途，包括但不限于打包出售、接入付费／会员／广告变现、作为收费服务或商业产品的一部分分发。
- **保留声明**：分发本项目或其修改版时，必须附带许可证全文（或 [LICENSE](LICENSE) 链接）以及下方的 `Required Notice` 声明行：

```text
Required Notice: Copyright (c) 2026 HGhubX contributors (https://github.com/zxsos/HGhubX)
```
