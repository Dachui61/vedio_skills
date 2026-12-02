# LICENSES.md

本文件汇总 `vedio_skills` 涉及的各上游项目许可证来源与关键条款。原文副本见 `licenses/` 目录（未作任何修改）。

核验方式：GitHub REST API `GET /repos/{owner}/{repo}/license` 返回的 SPDX 标识 + 上游仓库 LICENSE 原文 + 官方许可文档页面。

核验日期：**2026-12-02**

---

## 1. browser-use/video-use

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/browser-use/video-use |
| SPDX | `MIT` |
| LICENSE 路径 | `LICENSE` |
| 版权声明 | Copyright (c) 2026 Browser Use |
| 原文副本 | `licenses/video-use-LICENSE.txt` |

**关键条款**

- 允许商用、修改、再分发、销售
- 条件：所有副本或实质性子集须保留版权声明与许可声明
- 唯一担保：软件按「原样」提供，不承担任何明示或默示担保

**商用附加条件（非许可证本身，而是运行依赖）**

- 转录使用 **ElevenLabs Scribe API**：音频上传云端 + 按量付费
- 依赖 FFmpeg、yt-dlp（可选）

---

## 2. kajisho5/ffmpeg-skill

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/kajisho5/ffmpeg-skill |
| SPDX | `MIT` |
| LICENSE 路径 | `LICENSE` |
| 版权声明 | Copyright (c) 2026 kajisho5 |
| 原文副本 | `licenses/ffmpeg-skill-LICENSE.txt` |

**关键条款**：标准 MIT，允许商用。

**⚠️ 重要提醒（来自上游 README「License」章节原文）**

> ffmpeg-skill runs your FFmpeg build as a separate executable. FFmpeg has its own license.
> Its LGPL builds can include encoders such as SVT-AV1 or VideoToolbox when available.
> Builds with GPL components such as libx264, libx265 or libvidstab use GPL terms.

即：Skill 自身是 MIT，但它**调用的 FFmpeg 有独立许可**——

| FFmpeg 构建 | 许可 | 商用分发 |
|---|---|---|
| 含 `libx264` / `libx265` / `libvidstab` | GPL | 闭源商业分发受限 |
| 纯 LGPL（可含 SVT-AV1、VideoToolbox） | LGPL | ✅ 可 |

用 `npx ffmpeg-skill doctor --json` 可查看所选可执行文件报告的许可。

---

## 3. remotion-dev/skills

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/remotion-dev/skills |
| SPDX | **无**（仓库根目录无 LICENSE 文件） |
| LICENSE 路径 | 不存在（`LICENSE` / `LICENSE.md` / `LICENSE.txt` / `COPYING` 均返回 404） |
| 来源 | 由 `remotion-dev/remotion` 主仓 `packages/skills` 同步，README 由 `scripts/sync-readme.ts` 生成 |
| 相关许可原文 | `licenses/remotion-LICENSE.md`（Remotion 框架本体许可） |

**关键条款**

- Remotion 官方 FAQ 明确表述：
  > Remotion is source-available software, but it is not open source software according to the Open Source Initiative's Open Source Definition.
- 框架采用专有的 **Remotion License**（两层结构）：

**Free License（免费）— 适用于**
- 个人（个人或商用均可）
- 营利组织但总人数 ≤ 3 人
- 非营利 / 不以盈利为目的的组织
- 评估用途（尚未商用）

**Company License（必购）— 4 人以上营利组织**
- Remotion for Creators：$25/月/席（写 Remotion 代码的人，含通过 AI Agent 写代码的人；只用 Agent 的其他人不需要席）
- Remotion for Automators：$0.01/次渲染，$100/月起（构建自动化视频编辑器、prompt-to-video 应用、嵌入 Remotion Player）
- Enterprise License：$500/月起
- Free License 与 Company License 功能完全一致，差别只在是否满足免费资格

**明确禁止**

- 复制或修改 Remotion 代码用于**销售、出租、授权、再授权 Remotion 衍生品**

**允许的商用形态（FAQ 原文示例）**

- ✅ 允许用户基于你的 Remotion 模板生成并渲染个性化视频
- ❌ 不允许让用户上传自己的 Remotion 项目到你的服务器渲染

**接单代剪的判定（FAQ 原文）**

- 只交付成片文件（如 MP4），客户拿不到项目代码、从不运行 Remotion → 客户人数**不计入**门槛，只看代理商人数
- 客户拥有或运营 Remotion 项目 → 两家公司人数**合并计算** 4 人门槛

**AI 生成代码**

- 允许用 AI 生成 Remotion 代码并渲染，可以对外提供服务，客户无需购买 Company License
- 不允许让用户上传自己的 Remotion 代码到你的服务渲染

**其他**

- Remotion 许可**不包含**编解码器专利（H.264/AVC、HEVC、AAC 等）的授权
- 客户端渲染默认开启不可关闭的遥测；Remotion 5.0 起服务端渲染对 Automator 客户强制遥测

---

## 4. digitalsamba/agent-video-toolkit

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/digitalsamba/agent-video-toolkit |
| SPDX | `MIT` |
| LICENSE 路径 | `LICENSE` |
| 版权声明 | Copyright (c) 2024 Digital Samba |
| 原文副本 | `licenses/agent-video-toolkit-LICENSE.txt` |

> **仓库已更名**：原 `digitalsamba/claude-code-video-toolkit` 现重定向至 `digitalsamba/agent-video-toolkit`，许可证仍为 MIT。

**关键条款**：标准 MIT，允许商用。

**⚠️ 依赖模型许可证（真正的授权变量）**

| 模型 | 用途 | 仓库 SPDX | 商用 |
|---|---|---|---|
| Qwen3-TTS | 配音 | Apache-2.0 | ✅ |
| ACE-Step | 音乐生成 | Apache-2.0 | ✅ |
| LTX-2 | AI 视频生成 | **LTX-2 Community License**（见下） | ⚠️ 有营收门槛 |
| FLUX.2 [klein] 4B / 4B Base | 图像生成 | Apache-2.0 | ✅ |
| FLUX.2 [klein] 9B / 9B Base | 图像生成 | FLUX Non-Commercial License | ❌ |
| FLUX.2 [dev]（32B） | 图像生成 | FLUX.2-dev Non-Commercial License | ❌ |

FLUX.2 推理仓库 `black-forest-labs/flux2` 本身是 Apache-2.0，但**模型权重许可另行规定**：4B 系列 Apache-2.0，9B 与 dev 使用非商业许可。商用成片务必选 4B 系列。

另有走付费 API 的 ElevenLabs（配音）、Ideogram 4（图像），适用其各自服务条款。

### ⚠️ LTX-2 的 GitHub SPDX 标识具有误导性

`Lightricks/LTX-2` 仓库的 GitHub API 返回 `Apache-2.0`，但那只是仓库根目录 `LICENSE` 文件的识别结果。仓库实际包含**三份并列许可**：

| 文件 | 实际内容 |
|---|---|
| `LICENSE` | Apache-2.0（推理代码） |
| `LICENSE-2` | **LTX-2 Community License Agreement**（License date: January 5, 2026）——模型权重 |
| `LICENSE-2_x` | 另一版本变体 |

社区许可第 85-96 行原文：

> provided however that Entities with annual revenues of at least **$10,000,000** (the "Commercial Entities") are required to obtain a paid commercial-use license in order to use LTX-2 and Derivatives of LTX-2 … Any commercial use of LTX-2 or Derivatives of LTX-2 by the Commercial Entities not in accordance with this Agreement and/or the Commercial Use Agreement is strictly prohibited and shall be deemed a material breach … plus **liquidated damages … equal to double the amount that would otherwise have been paid** by you for the relevant period of time.

即：营收 ≥$10M 的主体必须购买付费商用授权；未授权使用构成实质违约，需支付双倍许可费作为违约金。

注意区分：旧版 `Lightricks/LTX-Video` 仓库确为 Apache-2.0，不要与 LTX-2 混为一谈。

---

## 5. anthropics/skills — skill-creator

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/anthropics/skills |
| 技能路径 | `skills/skill-creator/` |
| SPDX | 仓库根目录无 LICENSE；`skills/skill-creator/LICENSE.txt` 为 Apache-2.0 |
| 版权声明 | Apache License 2.0 |
| 原文副本 | `licenses/skill-creator-LICENSE.txt` |

**关键条款**

- Apache-2.0 允许商用、修改、再分发
- 条件：保留版权声明、许可声明，**并标注对原作品的修改**
- 附带专利授权条款（Apache-2.0 §3）
- 附带商标条款：不得使用贡献者商标暗示背书

**相关**

- `anthropics/claude-plugins-official` 整个插件仓库同为 **Apache-2.0**（`plugins/skill-creator/LICENSE`）
- 官方 README 表述：「Many skills in this repo are open source (Apache 2.0)」

---

## 附：第三方依赖许可速查

| 依赖 | 许可 | 商用注意 |
|---|---|---|
| FFmpeg | LGPL / GPL（视构建） | 含 `libx264`/`libx265`/`libvidstab` 即为 GPL |
| ElevenLabs（Scribe / TTS） | 商业 API | 按量付费；音频上云 |
| Ideogram 4 | 商业 API | 按 API 条款 |
| Qwen3-TTS | Apache-2.0 | ✅ |
| ACE-Step | Apache-2.0 | ✅ |
| LTX-2 | LTX-2 Community License | ⚠️ 营收 ≥$10M 需付费商用授权（原文见 `licenses/LTX-2-COMMUNITY-LICENSE.txt`） |
| FLUX.2 4B | Apache-2.0 | ✅ |
| FLUX.2 9B / dev | Non-Commercial | ❌ 商用禁用 |

字体、音效、图片、录屏、视频、品牌素材不随任何源码包提供，按各自原许可或授权使用。

---

## 免责说明

本文件为工程实践参考，不构成法律意见。涉及商业分发、规模化渲染服务或客户交付边界的情形，建议以各上游仓库的 LICENSE 原文与官方条款为准，必要时咨询专业法务。
