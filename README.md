<div align="center">

# CanvasFlow 画布流

### 在手机上，用节点画布生成图片和视频
### A node-based AI canvas for image & video generation, on your Android phone

[![Platform](https://img.shields.io/badge/platform-Android%20only-brightgreen)](#下载-download)
[![Version](https://img.shields.io/badge/version-2.1.6-blue)](#下载-download)
[![License](https://img.shields.io/badge/license-MIT-orange)](LICENSE)
[![BYOK](https://img.shields.io/badge/models-bring%20your%20own%20key-purple)](#支持的平台-supported-platforms)

**免费 · 开源 · 模型自己配 · 密钥只存在自己手机里**
**Free · Open source · Bring your own models · Keys never leave your phone**

[下载 Download](#下载-download) · [截图 Screenshots](#截图-screenshots) · [功能 Features](#功能-features) · [安装 Install](#安装-install) · [使用 Usage](#使用-usage) · [平台 Platforms](#支持的平台-supported-platforms) · [FAQ](#常见问题-faq) · [反馈 Feedback](#反馈-feedback)

</div>

> ⚠️ **仅支持安卓手机（APK），不支持苹果 iOS / iPhone / iPad，没有 iOS 版本。**
> ⚠️ **Android phones only (APK). iOS / iPhone / iPad is NOT supported — there is no iOS version.**

CanvasFlow 是一款安卓手机 AI 创作工具：把**文本、图片、视频、脚本**做成节点，连上线就能一步步生成。先写提示词生图，再把图片连到视频节点图生视频，整个过程在一块画布上完成，不用在几个软件之间来回切。

CanvasFlow is an Android AI creation app built around a **node canvas**: connect **text, image, video and script** nodes and generate step by step — write a prompt, generate an image, wire it into a video node, and turn it into a video, all on one canvas.

软件本身**不带任何模型和密钥**，出厂是空的。你用自己的账号在免费平台注册、创建密钥，填进软件就能用；也可以接任何 OpenAI 兼容接口。密钥只保存在你的手机本地，本软件没有作者服务器。

The app ships with **no models and no keys**. Register on a free platform, create your own API key, paste it in — or connect any OpenAI-compatible API. Keys stay on your phone; there is no author server.

---

## 截图 Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/canvas.png" width="220" alt="节点画布"><br><b>节点画布</b><br>Node canvas</td>
    <td align="center"><img src="docs/screenshots/ai-assistant.png" width="220" alt="画布 AI 助手"><br><b>画布 AI 助手</b><br>Canvas AI assistant</td>
    <td align="center"><img src="docs/screenshots/drag-create.png" width="220" alt="拉线建节点"><br><b>拉线松手建节点</b><br>Drag a wire to create</td>
    <td align="center"><img src="docs/screenshots/white-canvas.png" width="220" alt="白色画布"><br><b>黑 / 白背景</b><br>Black / white theme</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/guide-downloads.png" width="220" alt="使用说明下载代码"><br><b>使用说明 · 下载模型代码</b><br>Guide & adapter downloads</td>
    <td align="center"><img src="docs/screenshots/add-model.png" width="220" alt="添加模型"><br><b>导入 TS 添加模型</b><br>Import TS adapters</td>
    <td align="center"><img src="docs/screenshots/settings.png" width="220" alt="模型设置"><br><b>模型设置</b><br>Model settings</td>
    <td align="center"><img src="docs/screenshots/temp-mail.png" width="220" alt="临时邮箱"><br><b>临时邮箱</b><br>Temp mail</td>
  </tr>
</table>

---

## 功能 Features

| 功能 Feature | 说明 Description |
|---|---|
| 🧩 节点画布 Node canvas | 文本 / 图片 / 视频 / 脚本节点；拉线到空白处松手直接建节点并自动连线；`@` 引用参考图，顺序按 @ 位置。Text / image / video / script nodes; drag a wire into empty space to create & auto-connect; `@` reference images. |
| 🔑 模型自己配 BYOK | 文本模型填地址+密钥；图片/视频优先导入 TS 代码，导入后只填自己的密钥。出厂不带平台和密钥。Text by URL + key; image/video via TS adapters; nothing bundled. |
| 📦 内置无密钥代码 Keyless adapters | 使用说明里可下载魔搭、Agnes、硅基流动的图片/视频模型代码（也在 [`examples/ts-no-key/`](examples/ts-no-key/)），下载导入填密钥即可。Download ready-made adapters in-app or from `examples/ts-no-key/`. |
| 🤖 画布 AI 助手 AI assistant | 写提示词、脚本，查画布节点，帮你配置模型或生成 TS 代码；可上传参考图和脚本文件分析。Prompts, scripts, node inspection, model setup help; upload images & script files. |
| 💰 余额查询 Balance | 只显示能查准的平台额度，不显示假数。Only platforms with accurate balance APIs are shown. |
| 🛟 生成不丢 Reliable results | 平台已生成但返回慢时自动救援显示；失败原因保留，退出重进还在；生成中退出重进可恢复。Auto-recovers slow results; failure reasons persist; resume after restart. |
| 🎨 画布体验 Canvas UX | 黑/白背景切换（连线颜色跟随）、锁定画布防误触、丝滑抽屉、生成自动关窗、视频封面、失败提示。Themes, lock, smooth drawers, auto-close on generate, video covers. |
| 📧 临时邮箱 Temp mail | 多线路后缀下拉选择（含 Mail.td，填个人 Token 后可用）。Multiple disposable-mail domains in one dropdown. |
| 🧰 工具与游戏 Tools & games | 图片压缩、记账、密码、二维码、单位换算等工具，内置几个小游戏。Compression, bookkeeping, password, QR tools and mini games. |
| ⬆️ 检查更新 Updates | 有新版本弹窗提示，一个按钮自动选最快镜像下载；不静默安装（安卓系统限制），覆盖安装保留数据。Update prompt with auto-picked mirror; install always needs your tap; data is kept. |

---

## 下载 Download

- **GitHub Releases**：https://github.com/liustar-alt/CanvasFlow/releases
- **Gitee 发行版**：https://gitee.com/bolds/CanvasFlow/releases

下载最新 `CanvasFlow-x.y.z.apk` 即可。**仅安卓，无 iOS 版。Android only, no iOS version.**

## 安装 Install

1. 下载 APK，点开安装（系统提示未知来源时，允许浏览器/文件管理器安装即可）。
2. **更新时直接覆盖安装，不要先卸载**——卸载会删掉画布数据；覆盖安装保留画布、模型和密钥。
3. 生成图片/视频的过程中不要更新，会中断正在生成的任务。

1. Download the APK and install it (allow installs from your browser/file manager if asked).
2. **Update by installing over the old version — do not uninstall first**, or canvas data is deleted. Overwrite installs keep canvases, models and keys.
3. Don't update while a generation is running; it will be interrupted.

---

## 使用 Usage

1. 打开软件默认进**画布**页，点新建画布。
2. 进入画布后点右上角**设置（齿轮）**配置模型：
   - **文本模型**：添加自定义平台，填接口地址 + 密钥，获取模型列表后保存。
   - **图片 / 视频模型**：优先用 **TS 代码导入**——在使用说明里下载现成代码，导入后只填自己的密钥。
3. 回到画布添加节点：文本节点写提示词，图片节点选模型点生成；把图片节点拉线到空白处松手，选视频节点，自动连好就能图生视频。
4. 不会配模型？点画布右下角的 **AI 助手**，告诉它平台名字，它可以帮你配置或生成 TS 代码；也可以拿代码去问 DeepSeek、豆包等 AI 生成，再导入填密钥。

1. The app opens on the **Canvas** tab — create a canvas.
2. Tap **Settings (gear, top-right)** to configure models: text models by URL + key; image/video models by importing a TS adapter, then pasting your key.
3. Add nodes and generate. Drag a wire from an image node into empty space and pick a video node to go image-to-video.
4. Stuck? Ask the in-canvas **AI assistant** to help configure a platform or write an adapter.

---

## 支持的平台 Supported platforms

软件不绑定任何一家，下面是作者在用的免费平台，注册后创建密钥即可。代码已内置在软件使用说明里，也在 [`examples/ts-no-key/`](examples/ts-no-key/)。

The app is not tied to any provider. These free platforms are what the author uses; adapters are built into the in-app guide and in `examples/ts-no-key/`.

| 平台 Platform | 地址 Website | 能做什么 What | 说明 Notes |
|---|---|---|---|
| 魔搭 ModelScope | modelscope.cn | 生图 + 生视频 Image & video | 每日登录送魔粒（绑定阿里云更多），生图约 1–2 粒/张，LTX 视频约 17 粒/3 秒。Daily free credits. |
| Agnes | platform.agnes-ai.cn | 生图 + 生视频 Image & video | 免费，队列满时要等一会。Free; queue can be busy. 国内/国际账号不通用。 |
| 硅基流动 SiliconFlow | cloud.siliconflow.cn | 生图 Image | 余额是人民币，生成扣余额。Pay-as-you-go balance. |
| 其他 OpenAI 兼容接口 Any OpenAI-compatible API | — | 文本 / 图片 / 视频 | 文本填地址+密钥；图片/视频用 TS 代码适配。 |

**注册创建密钥（手机端）Register & create a key (on your phone):**

- **魔搭**：手机浏览器打开 modelscope.cn → 注册登录 → 绑定阿里云实名 → 头像 → 个人中心 → 访问令牌 → 创建令牌 → 复制。
- **Agnes**：打开 platform.agnes-ai.cn → 注册登录 → 控制台 → API 密钥 → 创建密钥 → 复制。
- **硅基流动**：打开 cloud.siliconflow.cn → 注册登录 → API 密钥 → 新建 → 复制。

然后在 CanvasFlow 里导入对应代码，把密钥粘进去保存。魔搭图片和视频填同一个令牌，Agnes 同理。**密钥不要发给别人**，别人用了扣你的额度。

---

## 常见问题 FAQ

**Q：苹果手机能用吗？**
A：不能。CanvasFlow 是安卓 APK，没有 iOS 版本。

**Q：软件里带模型吗？下载就能生成吗？**
A：不带。软件只是工具，模型要自己配置：去免费平台注册创建密钥，导入代码填密钥后才能生成。这样额度是你的、密钥只在你手机里。

**Q：要花钱吗？**
A：软件免费开源。生成是否花钱取决于你接的平台——魔搭每日送魔粒、Agnes 免费排队，日常够用。

**Q：密钥安全吗？会上传吗？**
A：密钥只保存在你手机本地，软件没有作者服务器。内置的 TS 代码都是无密钥版，导入后填你自己的。

**Q：更新会丢数据吗？**
A：覆盖安装不丢画布、模型和密钥。不要卸载重装，卸载会删数据。

**Q：生成一直转圈 / 平台后台好了节点没显示？**
A：软件会自动救援：平台已生成会抓回结果显示；失败会保留原因提示，退出重进还在。如果还不行，把节点诊断复制出来反馈。

**Q：图片尺寸选 1K 生成不了？**
A：有些平台只支持 `1024x1024` 这类数字尺寸。软件会按模型代码声明显示可用尺寸，选列表里的就行。

**Q：Can I use it on iPhone?**
A：No — Android only, no iOS version.

**Q：Does it include models or credits?**
A：No. Bring your own API key from a free platform (ModelScope, Agnes, SiliconFlow…) or any OpenAI-compatible API.

---

## 自己编译 Build from source

需要 Android SDK（build-tools 34.0.0、platform android-34）、JDK 和你自己的签名 keystore（仓库不含作者签名钥匙）。

Requires Android SDK (build-tools 34.0.0, platform android-34), JDK, and your own signing keystore (the author's is not in this repo).

```bash
export KS_PATH=/path/to/your.keystore
export KS_PASS=your-keystore-password
export KS_ALIAS=canvasflow
bash build.sh
```

## 说明 Notes

- 应用显示名 CanvasFlow，包名 `com.star.tools`（保持不变，覆盖安装保留数据）。
- 生成效果、速度和额度取决于你自己配置的平台。
- Display name is CanvasFlow; package name stays `com.star.tools` for overwrite installs with data kept.

## 反馈 Feedback

作者 Author: **Andi (liustar)** · 邮箱 Email: **andi1@vip.qq.com**

CanvasFlow 作者。有问题、想推荐其他免费模型平台或好用的工具，都欢迎发邮件或提 Issue，合适的话会升级加进去。

Author of CanvasFlow. Bug reports, free-platform and tool recommendations are welcome by email or issue.

## 许可证 License

[MIT](LICENSE) © Andi (liustar)

---

**Keywords:** Android AI app, AI canvas, node canvas, AI image generation, AI video generation, text-to-image, image-to-video, text-to-video, AI workflow, prompt canvas, bring your own API key, BYOK, ModelScope, Agnes AI, SiliconFlow, free AI tools, mobile AI studio, 安卓AI软件, AI画布, 节点画布, AI生图, AI生视频, 文生图, 图生视频, 文生视频, 免费AI工具, 手机AI创作, 魔搭, 硅基流动

**Topics:** `android` `ai` `canvas` `image-generation` `video-generation` `text-to-image` `image-to-video` `node-editor` `ai-workflow` `byok` `open-source` `mobile-app` `modelscope` `siliconflow` `prompt-engineering`
