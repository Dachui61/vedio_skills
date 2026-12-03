# vedio_skills

做视频必备的 5 个 Agent Skill —— 授权与商用可行性分析。

> 核验日期：2026-12-02。所有许可证结论均以 GitHub API 返回的 SPDX 字段、上游仓库 LICENSE 原文、以及官方许可页面为准。

---

## 🚧 进行中：`asset-overlay` 技能库

本仓库正在规划一个新技能：**自动拉取线上真实视频素材 → 授权合规校验 → FFmpeg 叠加到 motion-showreel 生成的动效画面之上**。

wayfinder map 已于 2026-12-03 收敛，交付物是一份可直接交给实现阶段的规格文档：

### → **[`docs/spec/SKILL-SPEC.md`](docs/spec/SKILL-SPEC.md)**

| 章节 | 内容 |
|---|---|
| §2 | 总体架构：三层模型、产物链、**落盘顺序铁律**（检索→过滤→下载→落盘→门禁→渲染） |
| §3 | 数据结构：`RESERVED` 预留位声明、素材 sidecar、`SOURCES.json` 汇总索引 |
| §4 | CLI 命令模板：`search / pick / fetch / gate / overlay / label / report / pipeline` |
| §5 | 素材来源适配器：Pixabay / Coverr / Commons-PD-CC0 白名单，**不爬网页**的硬边界 |
| §6 | 授权与合规门禁：G1–G12 硬阻断 + `--force` 逃生舱（必须留痕） |
| §7 | AIGC 标识落地：显式角标（起始画面）、隐式 metadata、受限类目 `--category` |
| §8 | 合成实现：坐标换算、ffmpeg 命令模板、**踩坑清单** |
| §11 | 验收标准：E1–E10 功能验收 + C1–C12 合规验收 |

**关键结论**：技术路线已**端到端实测跑通**（真实底片 + 真实素材 → 成片，换素材重跑仅 0.4 秒）。调研与原型验证报告见 [`docs/research/`](docs/research/)；决策记录见 GitHub Issues [#1](https://github.com/Dachui61/vedio_skills/issues/1)。

---

## 5 个现成 Skill 的授权分析

**4 个可以直接商用，1 个（Remotion）需要额外注意授权成本。**

个人创作者与 3 人以下团队：这 5 个工具在授权层面完全可用，直接上即可。

## 速查表

| # | Skill | 仓库 | 许可证 | 商用 |
|---|-------|------|--------|------|
| 1 | video-use | [browser-use/video-use](https://github.com/browser-use/video-use) | MIT | ✅ |
| 2 | ffmpeg-skill | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | MIT | ✅ |
| 3 | Remotion 官方 Skill | [remotion-dev/skills](https://github.com/remotion-dev/skills) | ⚠️ 仓库无 LICENSE，源自 Remotion 主仓 | ⚠️ Skill 可用，框架收费 |
| 4 | claude-code-video-toolkit | [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) | MIT | ✅（依赖模型各有条款） |
| 5 | skill-creator | [anthropics/skills/skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Apache-2.0 | ✅ |

## 逐项说明

### 1. video-use — MIT ✅

用自然语言驱动编码 Agent 剪视频：自动去口误、字幕、调色、渲染自检。

核心设计是「不真去看视频」——转录成约 12KB 文本 + 少量关键帧 PNG，替代逐帧喂给模型。

- **许可证**：MIT（`LICENSE`，Copyright (c) 2026 Browser Use）
- **商用**：允许商用、修改、再分发，需保留版权与许可声明
- **⚠️ 附加成本**：转录走 ElevenLabs Scribe API
  - 音频上传云端 → 商用涉及隐私与数据合规
  - API 按量付费，需自备 Key
- **依赖**：FFmpeg、yt-dlp（可选）

### 2. ffmpeg-skill — MIT ✅

给编码 Agent 一套本地 FFmpeg 视频编辑工具（42 个工具），兼作 MCP server。

- **许可证**：MIT（`LICENSE`，Copyright (c) 2026 kajisho5）
- **商用**：允许
- **⚠️ 关键注意**：Skill 只是封装调用，实际执行的是你机器上的 FFmpeg，而 **FFmpeg 有独立许可**：
  - 含 `libx264` / `libx265` / `libvidstab` 等组件的构建 → **GPL**
  - 纯 LGPL 构建 → 可商用闭源分发
  - 商用前务必用 `doctor --json` 确认你用的 FFmpeg 构建属性
- 上游 README 自己就提示了这一点

### 3. Remotion 官方 Skill — ⚠️ 唯一有真金白银风险

分两层看，结论不同：

**Skill 文件本身**
- `remotion-dev/skills` 仓库 **没有 LICENSE 文件**（LICENSE / LICENSE.md / LICENSE.txt / COPYING 全部 404）
- 内容由 Remotion 主仓 `packages/skills` 通过脚本同步而来
- 官方明确声明：**Remotion 是 source-available，不是 OSI 定义的开源软件**

**Remotion 框架本体**（专有 Remotion License）

| 主体 | 授权 |
|------|------|
| 个人 | 免费，允许商用 |
| ≤3 人公司 | 免费，允许商用 |
| 非营利组织 | 免费（部分机构需书面许可） |
| **4 人以上营利公司** | **必须购买 Company License** |

- Remotion for Creators：$25/月/人（写代码的、含用 Agent 的人）
- Remotion for Automators：$0.01/次渲染，$100/月起（做批量渲染、视频产品、嵌入 Player 的算自动化）
- **禁止**销售 Remotion 衍生品
- Agent 本身不计 Seat，只有用 Agent 的人需要

> 做接单代剪：若**只交付成片文件**、客户拿不到 Remotion 项目代码，客户人数不计入你的门槛，只看你自己团队人数。

### 4. claude-code-video-toolkit — MIT ✅（模型各有条款）

一套把「想法 → 成片 MP4」串起来的 Agent Skills + 斜杠命令 + 模板。

> 仓库已从 `digitalsamba/claude-code-video-toolkit` 更名为 `digitalsamba/agent-video-toolkit`，LICENSE 仍是 MIT（Copyright (c) 2024 Digital Samba）。

- **许可证**：MIT
- **商用**：允许
- **⚠️ 真正的授权变量在它调用的模型上**：

| 模型 | 用途 | 许可证 |
|------|------|--------|
| Qwen3-TTS | 配音 | Apache-2.0 ✅ |
| ACE-Step | 音乐 | Apache-2.0 ✅ |
| LTX-2 | 视频生成 | ⚠️ 社区许可，营收 ≥$10M 需付费授权 |
| **FLUX.2 [klein] 4B** | 图像生成 | Apache-2.0 ✅ |
| **FLUX.2 [klein] 9B** | 图像生成 | **FLUX Non-Commercial License** ❌ |
| **FLUX.2 [dev]** | 图像生成 | **FLUX.2-dev Non-Commercial License** ❌ |

**做商用成片务必避开 9B 与 dev 版本，选 4B 系列。**

另有走付费 API 的 ElevenLabs、Ideogram 4，适用各自服务条款。

### 5. skill-creator — Apache-2.0 ✅

把你的习惯写成自己的 Skill：起草技能、跑评估、改写并优化触发描述。

- **许可证**：Apache-2.0（`skills/skill-creator/LICENSE.txt` 目录内自带）
- **商用**：允许，**需保留版权与许可声明**、标注修改
- 官方插件渠道 `anthropics/claude-plugins-official` 整个仓库同为 Apache-2.0

## 安装

```bash
# 1. video-use —— 克隆 + 注册到 Agent 的 skills 目录
git clone https://github.com/browser-use/video-use
# 再把仓库软链到 ~/.claude/skills/ 或 ~/.codex/skills/
# 需要自备 ELEVENLABS_API_KEY

# 2. ffmpeg-skill
npx ffmpeg-skill setup          # 所有检测到的 Agent
npx ffmpeg-skill --codex        # 仅 Codex
npx ffmpeg-skill doctor         # 检查 FFmpeg 与组件

# 3. Remotion 官方 Skill（在 Remotion 项目内）
npx remotion skills add
# 非 Remotion 项目：
npx skills add remotion-dev/skills
gh skill install remotion-dev/skills

# 4. agent-video-toolkit
git clone https://github.com/digitalsamba/agent-video-toolkit.git
cd agent-video-toolkit && uv sync
# 然后在 Claude Code 里运行 /setup，再 /video

# 5. skill-creator
npx skills add anthropics/skills --skill skill-creator
```

## 商用前检查清单

- [ ] **FFmpeg 构建属性**：确认是 LGPL 还是含 GPL 组件（`npx ffmpeg-skill doctor`）
- [ ] **团队人数**：公司/团队 ≥4 人且为营利性质 → 需购买 Remotion Company License
- [ ] **FLUX.2 版本**：只用 4B 系列，避开 9B / dev
- [ ] **LTX-2 营收门槛**：营收 ≥$10M 须购买付费商用授权（GitHub 显示的 Apache-2.0 只是代码许可，权重是社区许可）
- [ ] **保留声明**：MIT 与 Apache-2.0 都要求保留上游版权与许可声明
- [ ] **数据流向**：video-use 的音频会传 ElevenLabs；确认素材隐私要求
- [ ] **第三方素材**：字体、音效、图片、录屏、BGM 各自按原许可走，不随源码包提供

## 目录结构

```
vedio_skills/
├── README.md              # 本文件
├── LICENSES.md            # 各上游许可证来源与关键条款摘要
├── GLOSSARY.md            # 术语表
├── docs/
│   ├── spec/SKILL-SPEC.md # asset-overlay 技能规格文档（wayfinder map 交付物）
│   ├── research/          # 4 份调研与原型验证报告
│   └── agents/            # GitHub tracker 规范
├── skills/                # 实现阶段产物（规格已定，待实现）
│   └── asset-overlay/
└── licenses/              # 上游许可证原文副本（未修改）
    ├── video-use-LICENSE.txt
    ├── ffmpeg-skill-LICENSE.txt
    ├── agent-video-toolkit-LICENSE.txt
    ├── skill-creator-LICENSE.txt
    ├── remotion-LICENSE.md
    └── LTX-2-COMMUNITY-LICENSE.txt
```

## 一点判断

视频标题说「5 个免费的 Skill」——Skill 代码确实免费，但真正的门槛不在这里：

- 授权层面：4 个 MIT/Apache-2.0 + 1 个看规模，个人和团队完全够用
- 成本层面：ElevenLabs API 按量付费、Remotion 按人头收费、FLUX.2 版本选错直接不可商用
- 价值层面：视频自己也说了「16 个 Skill 实测，不装也能合格」——真正拉开差距的是**把审美写进自己的 Skill**，也就是第 5 个 skill-creator 的用途

## 引用来源

- [browser-use/video-use](https://github.com/browser-use/video-use) · [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) · [anthropics/skills](https://github.com/anthropics/skills) · [remotion-dev/skills](https://github.com/remotion-dev/skills)
- [Remotion License & Pricing](https://www.remotion.dev/docs/license/pricing) · [Remotion License FAQ](https://www.remotion.dev/docs/license/faq)
- [Remotion Agent Skills](https://www.remotion.dev/docs/agents/skills)
- [FFmpeg Legal](https://ffmpeg.org/legal.html)
- [FLUX.2 model licenses](https://github.com/black-forest-labs/flux2#model-licenses-and-availability)
- 原视频：[FredTalk 第 111 集 · 做视频必备的5个Skill，装对了才有用](https://www.douyin.com/video/7714122831172308267)

---

本仓库的原创内容（README、LICENSES.md）采用 MIT License，见 [LICENSE](LICENSE)。
`licenses/` 目录内为各上游项目的许可证原文副本，版权归原作者所有，按各自原许可条款使用。
