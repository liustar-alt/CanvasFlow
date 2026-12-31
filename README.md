<div align="center">

# CanvasFlow 画布流

**安卓手机上的 AI 节点画布：生图、生视频，一块画布搞定**
**Node-based AI image & video canvas for Android**

[![Android](https://img.shields.io/badge/platform-Android%20only-brightgreen)](#下载)
[![Version](https://img.shields.io/badge/version-2.4.9-blue)](#下载)
[![License](https://img.shields.io/badge/license-MIT-orange)](LICENSE)

免费开源 · 模型自己配 · 密钥只存手机本地
**仅支持安卓，不支持 iOS。Android only, no iOS version.**

[下载](#下载) · [截图](#截图) · [功能](#功能) · [怎么用](#怎么用) · [English](README.en.md)

</div>

写提示词生图，把图片连到视频节点就能图生视频。不用在几个软件之间来回切。

软件不带模型和密钥。去免费平台注册、创建密钥，填进来就能用，也可接任意 OpenAI 兼容接口。

## 截图

<table>
<tr>
<td align="center"><img src="canvas-home.png" width="200" alt="画布界面"><br><b>画布界面</b></td>
<td align="center"><img src="canvas.png" width="200" alt="画布里面"><br><b>画布里面</b></td>
<td align="center"><img src="ai-assistant.png" width="200" alt="AI助手窗口"><br><b>AI 助手窗口</b></td>
</tr>
<tr>
<td align="center"><img src="drag-create.png" width="200" alt="拉线建节点"><br><b>拉线建节点</b></td>
<td align="center"><img src="white-canvas.png" width="200" alt="黑白背景"><br><b>黑 / 白背景</b></td>
<td align="center"><img src="guide-downloads.png" width="200" alt="使用说明"><br><b>使用说明</b></td>
</tr>
<tr>
<td align="center"><img src="add-model.png" width="200" alt="添加模型"><br><b>导入模型代码</b></td>
<td align="center"><img src="settings.png" width="200" alt="模型设置"><br><b>模型设置</b></td>
<td align="center"><img src="temp-mail.png" width="200" alt="临时邮箱"><br><b>临时邮箱</b></td>
</tr>
<tr>
<td align="center"><img src="image-editor.png" width="200" alt="图片编辑"><br><b>图片编辑</b></td>
</tr>
</table>

## 功能

- **节点画布**：文本 / 图片 / 视频 / 脚本 / 视频合并节点，拉线到空白处松手建节点，`@` 引用参考图；多个视频连到合并节点调顺序一键拼接（同规格直拼不重编码）；每个节点左上角有名字（图片1、视频1…）可重命名，AI 助手建节点自动找空位不重叠，还能按名字删节点（二次确认）和整理某一类节点
- **下载到相册**：图片/视频直接存进相册 Pictures/Movies 的 CanvasFlow 文件夹，底部提示路径
- **模型自己配**：文本填地址+密钥；图片/视频导入 TS 代码，只填自己的密钥
- **内置无密钥代码**：魔搭、Agnes、硅基流动，使用说明里直接下载
- **AI 助手**：写提示词和脚本、查节点、帮配模型，可上传参考图和文件；明确说建什么节点，它自动建好连好线写好提示词，停下等你确认
- **生成不丢**：平台生成好了自动抓回显示，失败原因保留，退出重进可恢复
- **更新提醒**：有新版自动弹窗，一个按钮选最快线路下载，覆盖安装不丢数据
- **附带工具**：临时邮箱、图片压缩、记账、二维码等，还有几个小游戏

## 下载

- GitHub：https://github.com/liustar-alt/CanvasFlow/releases
- Gitee：https://gitee.com/bolds/CanvasFlow/releases

下载最新 `CanvasFlow-x.y.z.apk` 安装。**更新直接覆盖安装，不要卸载**，卸载会删画布数据；生成中不要更新。

## 怎么用

1. 打开软件进画布页，新建画布。
2. 点右上角设置配模型：图片/视频在「使用说明」下载代码，导入后填自己的密钥。
3. 添加节点生成；图片节点拉线到空白处，选视频节点，即可图生视频。
4. 不会配就点画布里的 AI 助手问它。

## 支持的平台

| 平台 | 能做什么 | 说明 |
|---|---|---|
| [魔搭 ModelScope](https://modelscope.cn) | 生图 + 生视频 | 每日送魔粒，绑定阿里云更多 |
| [Agnes](https://platform.agnes-ai.cn) | 生图 + 生视频 | 免费，队列满要等 |
| [硅基流动 SiliconFlow](https://cloud.siliconflow.cn) | 生图 | 按余额扣费 |
| 其他 OpenAI 兼容接口 | 文本 / 图片 / 视频 | 文本填地址+密钥，图片/视频用 TS 适配 |

注册后在平台创建密钥，复制粘进 CanvasFlow。**密钥不要发给别人。**

## 常见问题

**苹果能用吗？** 不能，只有安卓版。

**带模型吗？** 不带，自己配免费平台的密钥。

**要花钱吗？** 软件免费。魔搭每日送额度、Agnes 免费排队，日常够用。

**密钥安全吗？** 只存手机本地，没有作者服务器。

**更新丢数据吗？** 覆盖安装不丢；卸载会删数据。

## 反馈

作者 Andi (liustar) · andi1@vip.qq.com

有问题、想推荐免费平台或好用工具，欢迎发邮件或提 Issue。

## 许可证

[MIT](LICENSE) © Andi (liustar)

---

安卓AI软件 · AI画布 · 节点画布 · AI生图 · AI生视频 · 文生图 · 图生视频 · 免费AI工具 · Android AI app · node canvas · text-to-image · image-to-video · BYOK
