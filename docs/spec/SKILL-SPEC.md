# 规格文档：`asset-overlay` Skill

> **状态**：定稿，可交实现阶段
> **上游 map**：[vedio_skills#1](https://github.com/Dachui61/vedio_skills/issues/1) · **仓库**：[Dachui61/vedio_skills](https://github.com/Dachui61/vedio_skills)
> **定稿日期**：2026-12-03 · **wayfinder 终点**：本文件（Q5）
> **术语**：所有专有名词以仓库根目录 [`GLOSSARY.md`](../../GLOSSARY.md) 为准，本文不重复定义。
> **验证依据**：本文所有 ffmpeg 命令、坐标换算、性能数字均来自真实实测，见 [`docs/research/prototype-overlay-validation.md`](../research/prototype-overlay-validation.md)。

---

## 0. 文档说明

### 0.1 本文档是什么

本仓库的 wayfinder map 只做决策，不做实现。本文档是 map 的**全部决策的收敛产物** —— 实现阶段照着本文写代码即可，不需要回头翻 GitHub Issues。

### 0.2 决策来源索引

| 领域 | 决策 | 来源票 | 状态 |
|---|---|---|---|
| 技能库形态 | 独立编排型 skill，不 fork motion-showreel | Q1 | 已定 |
| 画面类型 | 方案二：完整动效视频 + 局部留白 + FFmpeg 叠加原始素材 | Q2 | 已定 |
| 自主权 | 先 B（候选清单确认），后逐步迁 A（全自动） | Q3 | 已定 |
| 发布与变现 | 公开发布且可能变现 → 素材须商用安全 | Q4 | 已定 |
| 终点形态 | 规格文档（本文件） | Q5 | 已定 |
| 素材源与授权矩阵 | Pixabay / Coverr / Commons-PD-CC0 三源白名单 | #2 | 已关闭 |
| FFmpeg 叠加实现 | 单 `filter_complex` 串联；`scale=-2:H,setsar=1,crop=W:H`；`-r` 跟随底片 | #3 | 已关闭 |
| 预览显示素材 | 降级为可选增强，**不阻塞** | #4 | 开放（可选） |
| AI 视频生成 API | Runway 抽象层 + 火山 Seedance 主通道 | #5 | 已关闭 |
| 授权归档机制 | sidecar + 汇总索引；原始条款 + 四布尔；硬阻断 + `--force` | #6 | 已关闭 |
| 工具链 | ffmpeg 9.1 ✅ / Node v26.13.0 ✅ / Playwright 1.63 ✅ | #7 | 已关闭 |
| 抓取方式边界 | 只走官方 API，不爬网页 | #8 | 已关闭 |
| 预留位机制 | `timeline.js` 注入 `RESERVED` 到项目副本；设计坐标；可见占位框 | #9 | 已关闭 |
| AIGC 标识落地 | 显式(起始画面) + 页面侧标记 + 无 AI 图不烧 + `--category` | #10 | 已关闭 |

### 0.3 本文档不覆盖

- motion-showreel 自身的渲染实现（那是上游的事，本 skill 只调用、不改、不 fork）
- AI 视频生成模型的接入细节（属 #5 范围，是**底片来源**之一，不是本 skill 的职责）
- 具体素材剪辑手法（用户自备素材的入出点由用户/Agent 指定，见 §10）

---

## 1. 目标与非目标

### 1.1 目标

构建一个 Agent Skill（`asset-overlay`），实现以下完整链路：

```
① motion-showreel 生成完整动效视频（含局部留白占位框）
                ↓
② 自动检索线上真实视频素材（官方 API 白名单）
                ↓
③ 授权合规校验 + 来源归档
                ↓
④ FFmpeg 把真实素材叠加到留白区域
                ↓
⑤ 成片 = 最终交付物（叠加后的 out/final.mp4）
```

**核心价值**：让 motion-showreel 从「纯代码动效」升级为「代码动效 + 真实素材」的可发布成片，且每一条素材的授权可追溯。

### 1.2 非目标（明确排除）

| 排除项 | 理由 |
|---|---|
| 抠像 / 绿幕键控 / `chromakey` / RVM / rembg | Q2 路线用原始素材直接叠加，不需要抠像 |
| 浏览器内合成（`<video>` seek + `drawImage`） | 已定 FFmpeg 后处理路线；相关 Range 支持改造随之排除 |
| 素材代理文件生成 | 不为 seek 性能考虑，素材直接进 ffmpeg |
| ToS 合规自动检查器 | 条款无法可靠自动化；改用**白名单机制**（§5.1） |
| 网页抓取 / HTML 解析 / 逆向接口 | **刻意边界**，见 §5.4 |
| 随 skill 分发 FFmpeg 二进制 | 会触发 GPL 分发义务；只调用系统已装的 ffmpeg（§8.7） |
| 人脸自动检测 | 误报率过高；改为 Agent 判断 + 人工确认（G7） |
| 自动剪辑决策（选哪一段） | 素材入出点由用户/Agent 指定，本 skill 只做检索、过滤、叠加 |

### 1.3 与 motion-showreel 的边界重写

上游有两处边界需在新形态下重写（对应 map「Not yet specified」条目）：

| 上游原文 | 位置 | 新形态下的处理 |
|---|---|---|
| 「剪辑已有素材」被列为**不做**范围 | `SKILL.md:31` | 本 skill 就是补这一段。**不改上游**，在新 skill 的 `SKILL.md` 里声明：本 skill 在 motion-showreel 之后追加素材叠加阶段，不修改上游职责划分。 |
| 「不要热链」 | `references/stack.md:138` | 素材全部**下载到本地**再叠加，不热链 → 上游规则天然满足，无需修改。 |
| 「只用自己有权使用的素材，交付时把来源和授权写清楚」 | `references/stack.md:141` | 本 skill 的授权清单（§6）是这条规则的**机器可执行版本** → 落进既有约定，不是新规矩。 |

**结论：上游仓库零改动。** 所有注入只作用于**项目副本**（§3.1）。

---

## 2. 总体架构

### 2.1 三层模型

```
┌─────────────────────────────────────────────────┐
│  第 3 层：编排层（asset-overlay）                │  ← 本 skill 全新实现
│  决策 + 调度：检索 / 过滤 / 下载 / 校验 / 合成    │
├─────────────────────────────────────────────────┤
│  第 2 层：渲染层（motion-showreel，上游）        │  ← 调用，不修改，不 fork
│  逐帧渲染：Canvas/SVG 动效 → Playwright 截图 → MP4 │
├─────────────────────────────────────────────────┤
│  第 3 层（底层）：合成层（系统 ffmpeg）           │  ← 只调用，不分发
│  overlay 叠加 / 缩放裁切 / 角标 / 编码           │
└─────────────────────────────────────────────────┘
```

**为什么分三层而不是两个**：合成层不需要新写代码（ffmpeg 现成），但**必须在编排层调度**，因为它涉及坐标换算、时长预检、帧率跟随、门禁联动 —— 这些是业务逻辑，不是 ffmpeg 参数。

### 2.2 产物链

```
scaffold.sh → 项目目录（timeline.js / index.html / motion.js 副本）
    ↓ 注入 RESERVED + AI_LAYERS + loadImage hook（只改副本）
render.mjs → out/base.mp4          ← 底片，必须保留（可复用）
    ↓ aov overlay（亚秒级）
           out/final.mp4           ← 成片 = 最终交付物
    ↓ inspect.mjs qa
           交付 + 审计报告
```

**底片必须保留**：换素材只重跑 overlay，实测 **0.4 秒** vs 重新渲染分钟级。这是本设计最大的性能杠杆。

### 2.3 落盘顺序铁律（硬要求）

```
检索 → 过滤 → 下载 → 落盘 → 门禁 → 渲染
```

| 阶段 | 动作 | 铁律 |
|---|---|---|
| 检索 | 调官方 API，产出候选清单 | 不下载任何文件 |
| **过滤** | 按许可/时长/分辨率筛掉不合格候选 | **下载前过滤，不得先下后弃**（避免把不可商用的素材落到磁盘上） |
| 下载 | 只下载 `eligible: true` 的候选 | 白名单以外来源一律不下载 |
| 落盘 | 写素材文件 + **sidecar 清单** | 素材与清单**同一时刻落盘**，杜绝有素材无清单 |
| 门禁 | 跑 §6.2 全部门禁 | 硬阻断优先于一切后续动作 |
| 渲染 | 先出底片，再叠加 | 门禁未过不得进入渲染 |

**为什么过滤必须在下载前**：素材一旦落到磁盘，它就存在于用户的文件系统中 —— 即使用户最终没用它，删除前的存在本身就已构成风险敞口。「先下后弃」是把风险留在盘上。

### 2.4 目录结构

**仓库结构**（本仓库 = Skill 库）：

```
vedio_skills/
├── README.md                    # 库入口
├── LICENSE                      # MIT
├── LICENSES.md                  # 上游许可证清单与分发义务
├── GLOSSARY.md                  # 术语表
├── docs/
│   ├── spec/
│   │   └── SKILL-SPEC.md        # ← 本文件
│   ├── research/                # 4 份调研与原型验证报告
│   └── agents/
│       └── issue-tracker.md     # GitHub tracker 规范
├── licenses/                    # 上游许可证原文副本
└── skills/
    └── asset-overlay/
        ├── SKILL.md              # 入口：何时用、怎么用、边界
        ├── package.json
        ├── references/
        │   ├── sources.md        # 三个 API 适配器的契约与字段
        │   ├── licensing.md      # 归一化布尔定义 + 门禁矩阵
        │   ├── overlay.md        # ffmpeg 合成细节与踩坑清单
        │   └── compliance.md     # AIGC 标识实现
        ├── scripts/
        │   ├── aov.mjs           # CLI 入口
        │   └── lib/
        │       ├── sources/
        │       │   ├── pixabay.mjs
        │       │   ├── coverr.mjs
        │       │   └── commons.mjs
        │       ├── manifest.mjs  # sidecar / SOURCES.json 读写
        │       ├── license.mjs   # 归一化布尔与来源映射
        │       ├── gate.mjs      # 门禁引擎
        │       ├── overlay.mjs   # ffmpeg 合成与坐标换算
        │       ├── badge.mjs     # AIGC 角标 PNG 生成
        │       ├── aigc.mjs      # AIGC 判定
        │       └── report.mjs    # JSON + Markdown 审计
        └── templates/
            ├── reserved.js       # RESERVED / AI_LAYERS 注入模板
            └── license-sidecar.json
```

**项目内产物结构**（由 skill 在用户的 motion-showreel 项目里生成）：

```
<project>/
├── assets/                              # 沿用上游既有约定
│   ├── media/                           # 下载的真实素材
│   │   ├── slot-a-12345678.mp4
│   │   └── slot-a-12345678.license.json # ← sidecar，与素材同刻落盘
│   ├── ai/                              # AI 生成图像图层（AIGC 判定的物理依据）
│   │   └── hero-illustration.png
│   ├── .candidates/                     # 候选清单（中间产物）
│   │   └── slot-a.json
│   └── badge-ai.png                     # AIGC 角标（生成物）
├── out/
│   ├── base.mp4                         # 底片 —— 必须保留
│   └── final.mp4                        # 成片 —— 最终交付物
├── SOURCES.json                         # 汇总索引（审计用）
├── aigc.json                            # AIGC 判定结果
└── reports/
    ├── audit.json                       # 机器可读审计
    └── audit.md                         # 人类可读审计（Markdown 表格）
```

---

## 3. 数据结构

### 3.1 `RESERVED` —— 预留位声明（注入项目副本 `timeline.js`）

**原型已验证的注入路径**：`scaffold.sh:26` 用 `cp`（非 symlink）复制 starter 的 `timeline.js` → 项目里是**普通文件副本** → Node 可直接 `import` 并读取。**完全不触碰上游仓库**。

```js
// 注入到项目副本 timeline.js 末尾
export const RESERVED = [
  {
    id: 'slot-a',
    x: 660, y: 300, w: 660, h: 371,   // 设计坐标，1080 短边基准
    t0: b(4), t1: b(9),               // 拍→秒，与 timeline.js 同一套 b()
    mediaId: 'clip-01',              // 对应 assets/media 的素材标识（可空，编排层回填）
    label: '产品实拍',               // 占位框上的可见标签
    aiGenerated: false,              // 该槽位贴的素材是否 AI 生成
    aspect: 16 / 9,                  // 可选，期望素材画幅
  },
  {
    id: 'slot-b',
    x: 120, y: 640, w: 400, h: 225,
    t0: b(11), t1: b(14),
    mediaId: 'clip-02',
    label: '场景补充',
    aiGenerated: false,
  },
];
```

**约束**：

- `t0`/`t1` 用 `timeline.js` 自带的 `b()`（拍→秒），与 SHOTS/CUES 同一时间轴 → 预留位自动跟随底片节奏
- 坐标一律用**设计坐标**（1080 短边基准），渲染尺寸由 `U = min(W,H)/1080` 换算（§8.1）
- 预留位必须落在**安全区**内：竖屏上下各 12%（`render.mjs:78-86` 的 `safeZone()`）→ 选位时硬约束 + 复用上游 `--text-check` 校验
- 占位框渲染：**可见占位框 + 标签**（`label` 字段），让用户在预览期就知道哪里会贴什么

### 3.2 `AI_LAYERS` —— AI 图层声明（注入项目副本 `timeline.js`）

```js
export const AI_LAYERS = [
  { shot: 'shot-1', file: 'assets/ai/hero-illustration.png', desc: '产品插画', provider: 'external' },
];
```

### 3.3 `loadImage` hook（注入项目副本 `motion.js`）

上游 `assets/starter/motion.js:193` 的 `loadImage` 是普通 `Image` 加载。**只改项目副本**，包装成：

```js
const __origLoadImage = loadImage;
loadImage = async (src) => {
  if (typeof src === 'string' && src.includes('assets/ai/')) {
    (window.__aigcLayers ||= []).push(src);
  }
  return __origLoadImage(src);
};
```

**作用**：记录**实际被渲染**的 AI 图层。判定用「声明 ∪ 实际」，避免声明了但没渲染、或渲染了但没声明的漏判。

> ⚠️ 注入前必须确认项目副本 `motion.js` 的实际导出形式（是 `export function loadImage` 还是模块内私有函数）。若为模块内私有函数且不可注入，**降级方案**：改为渲染后由编排层扫描 `out/base.mp4` 的同源 `assets/ai/` 文件是否被引用 —— 此时判定退化为「声明 ∪ assets/ai/ 目录非空」，并在审计报告标注 `detectionDegraded: true`。实现阶段第一件事就是确认这一点。

### 3.4 候选清单 `assets/.candidates/<slot>.json`

```json
{
  "slot": "slot-a",
  "query": "产品 展示 桌面",
  "slotDurationSec": 2.5,
  "generatedAt": "2026-12-03T10:00:00Z",
  "candidates": [
    {
      "id": "pixabay:12345678",
      "source": "pixabay",
      "title": "Slow motion coffee cup on table",
      "author": "Jane Doe",
      "pageUrl": "https://pixabay.com/videos/...",
      "downloadUrl": "https://cdn.pixabay.com/...",
      "durationSec": 7.2,
      "width": 1920,
      "height": 1080,
      "license": {
        "raw": "Pixabay Content License",
        "commercialUse": true,
        "attributionRequired": false,
        "shareAlike": false,
        "derivativeWorksAllowed": true
      },
      "eligible": true,
      "rejectedReason": null,
      "needsHumanReview": "possible_live_person",
      "previewUrl": "https://cdn.pixabay.com/.../preview.mp4"
    },
    {
      "id": "coverr:abc123",
      "source": "coverr",
      "title": "...",
      "license": { "raw": "Coverr license", "commercialUse": true, "attributionRequired": false, "shareAlike": false, "derivativeWorksAllowed": true },
      "eligible": false,
      "rejectedReason": "duration_too_short: 1.8s < 2.5s",
      "needsHumanReview": null
    }
  ]
}
```

**关键**：`eligible: false` 的候选**保留在清单里**（可解释、可追溯），但**下载器只允许下载 `eligible: true` 的**。这才是「下载前过滤」。

### 3.5 素材 sidecar `assets/media/<file>.license.json`

```json
{
  "file": "slot-a-12345678.mp4",
  "sha256": "…",
  "bytes": 1234567,
  "retrievedAt": "2026-12-03T10:01:00Z",
  "source": "pixabay",
  "sourceId": "12345678",
  "title": "Slow motion coffee cup on table",
  "author": "Jane Doe",
  "pageUrl": "https://pixabay.com/videos/...",
  "durationSec": 7.2,
  "width": 1920,
  "height": 1080,
  "license": {
    "raw": "Pixabay Content License",
    "commercialUse": true,
    "attributionRequired": false,
    "shareAlike": false,
    "derivativeWorksAllowed": true
  },
  "attribution": {
    "required": false,
    "text": null
  },
  "channel": "api",
  "rightsHolder": "creator",
  "userDeclaration": null,
  "sha256Verified": true
}
```

**`channel` 的两个值**：

- `api` —— 从白名单 API 抓取
- `user` —— 用户自备（走 `assets/` 既有约定，用户把文件放进去）

**用户自备素材的强制要求**：`userDeclaration` 字段必须由用户填写授权声明文本（如「本人拍摄，授权用于商业发布」），否则门禁 G10 阻断。**用户自备素材同样强制写清单 —— 审计不能有缺口。**

### 3.6 汇总索引 `SOURCES.json`

```json
{
  "project": "demo",
  "generatedAt": "2026-12-03T10:05:00Z",
  "assets": [
    { "file": "assets/media/slot-a-12345678.mp4", "slot": "slot-a", "source": "pixabay", "license": { "…": "…" }, "attributionRequired": false }
  ],
  "requiredAttributions": [
    { "file": "assets/media/x.mp4", "text": "Video by Jane Doe (Pixabay)" }
  ],
  "aigc": {
    "status": "ai",
    "detectionDegraded": false,
    "reason": "assets/ai/hero-illustration.png 在 shot-1 被实际加载",
    "explicitBadge": { "burned": true, "mode": "opening", "durationSec": 3.0 },
    "implicitMetadata": { "written": true, "contentId": "…" }
  },
  "gates": [
    { "id": "G1-commercial-use", "level": "block", "passed": true, "detail": "3/3 素材满足" }
  ],
  "forcedGates": []
}
```

**sidecar 与汇总索引并存**的理由：sidecar 跟素材走（素材被单独拷走时凭证不丢），汇总索引供全局审计（一次看全）。

### 3.7 审计输出 `reports/audit.json` + `reports/audit.md`

- `audit.json` —— 机器可读，供 CI / 后续工具消费
- `audit.md` —— 人类可读的 **Markdown 表格**，列：文件名 / 来源 / 作者 / 许可证原文 / 商用 / 需署名 / 同协议 / 可衍生 / 槽位 / 时长 / 门禁结果

---

## 4. CLI 命令模板

### 4.1 命令总览

CLI 可执行名：**`aov`**（asset overlay）。

| 命令 | 作用 | 是否联网 | 是否写盘 |
|---|---|---|---|
| `aov search` | 检索候选素材，产出候选清单 | ✅ 仅官方 API | ✅ 写候选清单 |
| `aov pick` | 从候选清单选定素材（Q3 的 B 阶段确认点） | ❌ | ❌ |
| `aov fetch` | 下载 + 落盘 + 写 sidecar | ✅ 仅官方 API | ✅ |
| `aov gate` | 跑全部门禁，产出 SOURCES.json | ❌ | ✅ |
| `aov overlay` | 合成底片 + 素材 → out/final.mp4 | ❌ | ✅ |
| `aov label` | AIGC 判定 + 烧角标 + 写隐式标识 | ❌ | ✅ |
| `aov report` | 输出审计 JSON + Markdown | ❌ | ✅ |
| `aov pipeline` | 编排：search →（人工确认）→ fetch → gate → overlay → label → report | ✅ | ✅ |

**全局参数**：

```
--project <dir>       项目目录（默认 cwd）
--force               逃生舱：跳过 block 级门禁（必须留痕，§6.3）
--category <类目>     发布类目（用于 §7.5 受限类目判定）
--dry-run             打印将要执行的命令与判定结果，不落盘（借鉴 ffmpeg-skill 的工程习惯）
--json                机器可读输出
```

### 4.2 各命令详解

#### `aov search`

```bash
aov search \
  --project ./demo \
  --slot slot-a \
  --query "咖啡 杯子 桌面 特写" \
  --duration 2.5 \
  --aspect 16/9 \
  --sources pixabay,coverr \
  --limit 10 \
  --json
```

行为：
1. 读项目副本 `timeline.js` 的 `RESERVED`，拿到 slot 的时长与画幅约束
2. 并行调白名单 API（§5.1）
3. **下载前过滤**：时长 < 槽位时长 → `eligible: false`；许可不满足商用 → `eligible: false`；分辨率不足 → 降级为 warn
4. 写 `assets/.candidates/slot-a.json`
5. **不做的事**：不下载任何文件；不自动选（Q3 的 B 阶段 → 交给 Agent / 用户确认）

#### `aov pick`

```bash
aov pick --project ./demo --slot slot-a --id pixabay:12345678
```

把候选锁定为该槽位的选定素材，写入 `assets/.candidates/slot-a.json` 的 `selected` 字段。**这是 Q3 的 B 阶段确认点** —— 实现第一版时**必须**走这一步。后期可加 `--auto` 迁移到 A（全自动）。

#### `aov fetch`

```bash
aov fetch --project ./demo --slot slot-a
```

行为：
1. 读选定候选；**校验 `eligible === true`**（不通过则拒绝下载）
2. 校验 `source` 在白名单内（不在则 G11 阻断）
3. 下载 → 写 `assets/media/<slot>-<sourceId>.<ext>`
4. 探测真实时长/分辨率（ffprobe），**不信 API 声称的字段**
5. **同刻写 sidecar**（含 sha256）
6. 回填 sidecar 的 `durationSec`（以 ffprobe 实测为准）

#### `aov gate`

```bash
aov gate --project ./demo [--force] [--json]
```

跑 §6.2 全部门禁，产出 `SOURCES.json` + `reports/audit.json` + `reports/audit.md`。任一 block 级门禁失败 → **退出码非 0**，不进入渲染。

#### `aov overlay`

```bash
aov overlay --project ./demo [--force] [--dry-run]
```

行为（§8 有完整细节）：
1. 读 `RESERVED` → 坐标换算（§8.1）
2. **时长预检**：素材时长 < 槽位时长 → G5 阻断（⚠️ FFmpeg 不会报错，只会静默冻结在末帧）
3. 生成 `filter_complex`
4. 执行 ffmpeg → `out/final.mp4`
5. 帧数校验：成片帧数 == 底片帧数

#### `aov label`

```bash
aov label --project ./demo [--label-badge-mode opening|persistent] [--label-badge-duration 3.0]
```

行为（§7）：
1. AIGC 判定（§7.1）
2. 若判定为 AIGC：生成角标 PNG → 在起始画面叠加 → 写隐式标识 metadata
3. 若判定为非 AIGC：**不烧角标**
4. 若判定降级（登记表缺失）→ 按 AIGC 处理 + `detectionDegraded: true`

#### `aov report`

```bash
aov report --project ./demo --format json|md|both
```

### 4.3 流水线编排

```bash
aov pipeline --project ./demo --category 餐饮 --limit 10
```

自动串起 search → **停在 pick 等确认** → fetch → gate → overlay → label → report。

**Q3 的分阶段落地**：
- **阶段 B（首版）**：`pipeline` 在 search 后停下，等 Agent/用户确认候选
- **阶段 A（后期）**：候选数与相关性强到可自动选时，加 `--auto`，跳过确认直接 pick

迁移判据（写进代码注释）：连续 N 次人工确认中，Agent 的首选与人工首选一致率 ≥ 阈值 → 才启用 `--auto`。**不要凭感觉开全自动。**

---

## 5. 素材来源适配器

### 5.1 白名单（硬边界）

| 源 | 许可 | 商用 | 署名 | 同协议 | 可衍生 | 角色 |
|---|---|---|---|---|---|---|
| **Pixabay** | Pixabay Content License | ✅ | ❌ | ❌ | ✅ | 主 |
| **Coverr** | Coverr license | ✅ | ❌ | ❌ | ✅ | 备 |
| **Wikimedia Commons** | PD / CC0 | ✅ | ❌ | ❌ | ✅ | 补位 |
| ~~Pexels~~ | — | — | — | — | — | ❌ API key 停发 |
| ~~Giphy~~ | — | ❌ | — | — | — | ❌ 仅限非商用、禁爬 |
| ~~Mixkit~~ | — | — | — | — | — | ❌ 禁批量下载 |
| ~~YouTube / Vimeo~~ | — | ❌ | — | — | — | ❌ 禁用于发布 |
| ~~Unsplash~~ | — | — | — | — | — | ❌ 无视频 |

> Commons 的判定只认 **PD 与 CC0**；CC-BY / CC-BY-SA 不在白名单（BY-SA 的传染性会让成片许可变复杂，成本大于收益）。

### 5.2 适配器契约

三个适配器实现同一接口：

```js
// 检索
async function search({ query, durationSec, aspect, limit }) → Candidate[]
// 下载
async function download(candidate) → { path, sha256, bytes }
// 许可映射
function normalizeLicense(rawPayload) → License
```

`License` 结构（§3.4 已列）：

```json
{
  "raw": "原始条款文本（尽量逐字引用官方页面）",
  "commercialUse": true,
  "attributionRequired": false,
  "shareAlike": false,
  "derivativeWorksAllowed": true
}
```

**「原始条款 + 四个归一化布尔」** —— 四个布尔是**工程判断**，原始条款是**法务依据**。两者并存：布尔驱动门禁，原始条款供人工复核与申诉。

### 5.3 检索参数

| 参数 | 作用 |
|---|---|
| `query` | Agent 生成的关键词（中英文） |
| `durationSec` | **硬约束** —— 素材必须 ≥ 槽位时长 |
| `aspect` | 期望画幅；不匹配只 warn，不阻断（缩放会裁） |
| `minWidth` | 低于槽位像素宽度则 warn（放大会有画质损失） |
| `limit` | 每源候选数上限 |

### 5.4 不爬网页（刻意边界）

- 只调用白名单源的**官方 API**
- 任何需要解析 HTML、反爬、逆向私有接口的路径**一律不实现**
- 素材不足时的兜底顺序：

```
代码生成 → 用户自备 → 付费图库 → 【到此为止，不提供爬网页兜底】
```

**为什么到付费图库为止**：付费图库（如 Getty / Shutterstock / Adobe Stock）提供正式授权凭证与发票，是可审计的商业闭环。再往前一步爬网页会把整个 skill 拖进不可控的法务灰区 —— 一个「顺手抓一下」的例外，会让整套合规机制失去意义。**这个边界是刻意的，不是遗漏。**

---

## 6. 授权与合规门禁

### 6.1 归一化布尔定义

| 布尔 | 含义 | 判定依据 |
|---|---|---|
| `commercialUse` | 是否允许商业用途 | 源官方许可原文 |
| `attributionRequired` | 是否必须署名 | 源官方许可原文；署名可自动化写入时记 true 但门禁不阻断 |
| `shareAlike` | 是否要求相同方式共享（BY-SA 类） | 源官方许可原文 |
| `derivativeWorksAllowed` | 是否允许制作衍生作品 | 源官方许可原文 |

### 6.2 门禁矩阵

| ID | 触发条件 | 级别 | 判定点 | 解除方式 |
|---|---|---|---|---|
| **G1** | `commercialUse === false` | 🔴 block | fetch | 换素材 |
| **G2** | `derivativeWorksAllowed === false` | 🔴 block | fetch | 换素材（叠加即构成衍生） |
| **G3** | `attributionRequired === true` 且无法自动生成署名文本 | 🔴 block | gate | 补署名文本 |
| **G4** | `shareAlike === true` | 🟡 warn | gate | 成片标注同协议；**不阻断** |
| **G5** | 素材实测时长 < 槽位时长 | 🔴 block | overlay | 换素材 / 缩短槽位 / 显式 `tpad` 补静帧 |
| **G6** | 素材缺 sidecar | 🔴 block | gate | 补写清单 |
| **G7** | 疑似真人出镜且未经人工确认 | 🔴 block | gate | Agent 判断 + 人工确认（记入确认记录） |
| **G8** | 判定为 AIGC 但未烧显式标识 / 未写隐式标识 | 🔴 block | label | 自动补烧补写后重过 |
| **G9** | `--category` 命中受限类目且存在 AI 图层 | 🔴 block | label | 禁用 AI 图层，改走真实素材 |
| **G10** | 用户自备素材无授权声明 | 🔴 block | gate | 补 `userDeclaration` |
| **G11** | 素材来源不在白名单 | 🔴 block | fetch | —（无解除路径，硬边界） |
| **G12** | 审计发现「未过滤即下载」的素材 | 🔴 block | gate | 清理并重跑 |

**BY-SA（G4）明确不阻断**：BY-SA 素材在白名单外（§5.1），此门禁是为「用户自备素材」预留的 —— 用户自带的 BY-SA 素材标注即可，不必阻断整个项目。

### 6.3 逃生舱 `--force`

| 规则 | 说明 |
|---|---|
| 作用范围 | 只跳过 🔴 block 级门禁；🟡 warn 一律照常输出 |
| 必须留痕 | ① `SOURCES.json.forcedGates[]` 记录被跳过的门禁 ID + 时间 + 原因 ② `reports/audit.json` 同记 ③ **成片 metadata 写入 `forced=1`** ④ 交付说明**首行**标注「本次使用了逃生舱」 |
| 不可跳过 | G11（来源不在白名单）—— 即使 `--force` 也不放行，因为白名单是安全边界不是合规判断 |
| 禁止静默 | `--force` 的使用必须在终端输出显著提示，不得只写日志文件 |

**逃生舱的设计意图**：门禁会误伤（许可原文理解错了、边缘类目误判）。硬阻断会卡死流程。但合规不能有「悄悄绕过」的路径 —— 所以逃生舱必须**留下无法隐藏的痕迹**。

### 6.4 署名实现

| 条件 | 行为 |
|---|---|
| 存在 `attributionRequired === true` 的素材 | 成片**片尾**加字幕条（逐条列出素材 + 作者 + 来源 + 许可） |
| 无需署名素材 | **不显示片尾条**（不制造无用画面） |
| 署名内容 | 同时写入成片 metadata（`comment` 字段） |

片尾条生成方式：**用 motion-showreel 的浏览器渲染管线生成 PNG 帧 → 叠加**，而非 ffmpeg `drawtext`（本机 ffmpeg 缺 freetype，见 §7.2）。

---

## 7. AIGC 标识与合规落地

> 本章 = 票据 #10 的决策落地。

### 7.1 判定链

```
① 声明期：项目副本 timeline.js 的 AI_LAYERS
② 渲染期：项目副本 motion.js 的 loadImage hook → window.__aigcLayers
③ 合并：AI_LAYERS ∪ window.__aigcLayers
④ 判定：非空 → AIGC；空 → 非 AIGC
⑤ fail-safe：登记表缺失 / 读取失败 / 状态不确定 → 视为 AIGC + detectionDegraded: true
```

**为什么用页面侧标记**：静态帧是逐镜头的，brief 层面的单一布尔无法表达「只有其中 2 个镜头含 AI 图像」。

**为什么加 fail-safe**：第 ⑤ 步与决策 C（「不含 AI 图像时不烧角标」）不冲突 —— 决策 C 的前提是「**确实**不含 AI 图像」。当无法确认时，漏标的代价（行政处罚）远大于误标（轻微可信度损失）。**宁可多标，不可漏标。**

### 7.2 显式标识（文件侧）

**依据**：《标识办法》第四条第（四）项 ——

> 在视频起始画面和视频播放周边的适当位置添加显著的提示标识，**可以**在视频末尾和中间适当位置添加显著的提示标识

→ 起始画面是**必需项**，末尾/中间是**可选补充项**。**默认 (b) 仅起始画面**。

| 参数 | 默认 | 说明 |
|---|---|---|
| `--label-badge-mode` | `opening` | `opening` = 仅起始画面；`persistent` = 全程常驻（保守模式，可选） |
| `--label-badge-duration` | `3.0` 秒 | `opening` 模式下的持续时长 |

**角标实现（不用 drawtext）**：本机 ffmpeg 9.1 未编入 `drawtext`（Homebrew 未开 `--enable-libfreetype`），且 drawtext 还要额外解决中文字体问题。

→ **改用预生成 PNG 图层叠加**：用 Playwright 渲染一个 HTML 角标（半透明深色底 + 白色「AI 生成」文字 + 描边），截图成 `assets/badge-ai.png`，再作为普通 overlay 图层叠加。

尺寸：按 1080 短边设计基准 —— 宽 216、高 60，位置右下角，margin 32。渲染时按 `U` 换算。

叠加命令（接在素材 overlay 链之后）：

```
[badge:v]scale=-2:BH,setsar=1[bg];[chain][bg]overlay=W-216-32:H-60-32:enable='between(t,0,3)'[v]
```

### 7.3 隐式标识（元数据侧）

《标识办法》要求文件元数据含「内容属性 + 服务提供者名称或编码 + 内容编号」。

```bash
-metadata "comment=AIGC;attribute=AI-generated;provider=asset-overlay;provider-code=<code>;content-id=<uuid>"
```

**实现阶段待查**：GB 45438-2025 规定的标准字段名（§12.1）。当前用 `-metadata` 写自定义 key 兜底，并把完整信息同时写进 `aigc.json` 与 sidecar。

**硬规则**：**不主动剥离任何已有元数据**（《标识办法》第十条禁止隐匿标识）。来自第三方的 AI 素材自带元数据 → 保留。FFmpeg 转码默认会带过部分元数据，但**必须实测确认哪些 key 被保留**，并在实现阶段补 `-map_metadata 0`（若需要保留全部来源元数据）。

### 7.4 平台侧发布指引（发布者义务）

抖音《关于升级 AI 内容标识功能的公告》（2025-09-01 试行生效）规定：创作者在**作品发布界面**「高级设置 → 发文助手自主声明 → **内容由 AI 生成**」完成显式声明；未主动声明的，平台会补加「疑似使用了 AI 生成技术，请谨慎甄别」。

→ **文件侧与平台侧是两条线，都要做**。skill 的交付清单必须输出**发布前操作指引**：

```
发布前操作指引（本片为 AI 生成合成内容）：

1. 上传前在文件管理器确认视频起始画面有「AI 生成」角标（已自动烧录）
2. 抖音发布页 →「高级设置」→「发文助手自主声明」→ 选择「内容由 AI 生成」
3. 如发布到其他平台，按各平台对应入口勾选 AI 声明
4. 元数据已写入，请勿用工具「清理元数据」后再上传（违规）
```

**关于抖音的角标口径（2026-12-03 已核实）**：抖音的显式标识由**发布页勾选自主声明**实现，**不是**要求创作者在画面里全程烧角标。先前流传的「前 5 秒大字、持续满 5 秒或全程固定角标」出自自媒体转述，与抖音官方公告的机制描述矛盾，不予采信。抖音开放平台官方公告对视频的表述与国家办法一致（起始画面必需，末尾/中间可选）。

### 7.5 受限类目（`--category`）

2026-12-04 执行的《抖音生活服务 AIGC 创作规范》：餐饮、住宿、游玩、洗浴按摩、丽人、维修、家政等重点类目，**商品内容、场景、服务过程及效果不得使用 AI 生成内容**。

```bash
aov overlay --project ./demo --category 餐饮
```

行为：
1. 命中受限类目 → 检查 AIGC 判定结果
2. 存在 AI 图层 → **G9 阻断**，报错并**列出被禁用的图层与所在镜头**：

```
⛔ G9 受限类目禁用 AI 生成内容
   发布类目：餐饮（命中《抖音生活服务 AIGC 创作规范》重点类目）
   违规图层：
     - assets/ai/hero-illustration.png  (shot-1, 产品插画)
   处置：改用真实素材通道（aov search --slot slot-a）后重跑
   逃生舱：--force（会留痕）
```

3. **不悄悄替换** —— 报错让 Agent/用户决定走真实素材通道
4. 受限类目清单**须以官方原文校准**（§12.3）

---

## 8. 合成实现

### 8.1 坐标换算

设计坐标以 **1080 短边**为基准（对齐 `assets/starter/index.html:24` 的 `U = min(W,H)/1080`）：

```
U = min(W, H) / 1080
px = round(design × U)
```

实测（底片 1280×720）：

```
U = 720/1080 = 0.6667

slot-a: 设计(660, 300, 660×371) → 像素(440, 200, 440×247)
slot-b: 设计(120, 640, 400×225) → 像素(80, 427, 267×150)
```

→ 画面落位分毫不差（实测截图确认）。

### 8.2 ffmpeg 命令模板

**单预留位**：

```bash
ffmpeg -v error -y \
  -i out/base.mp4 \
  -i assets/media/slot-a-12345678.mp4 \
  -filter_complex "[1:v]scale=-2:247,setsar=1,crop=440:247[v1];\
[0:v][v1]overlay=440:200:enable='between(t,2,4.5)'[v]" \
  -map "[v]" \
  -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
  -r 24 \
  -c:a aac -movflags +faststart \
  out/final.mp4
```

**多预留位（单 `filter_complex` 内串联）**：

```bash
ffmpeg -v error -y \
  -i out/base.mp4 -i assets/media/clip-01.mp4 -i assets/media/clip-02.mp4 \
  -filter_complex "[1:v]scale=-2:247,setsar=1,crop=440:247[sv0];\
[2:v]scale=-2:150,setsar=1,crop=267:150[sv1];\
[0:v][sv0]overlay=440:200:enable='between(t,2,4.5)'[ov0];\
[ov0][sv1]overlay=80:427:enable='between(t,5.5,7)'[v]" \
  -map "[v]" \
  -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
  -r 24 \
  -c:a aac -movflags +faststart \
  out/final.mp4
```

**角标叠加（接在链尾）**：

```bash
  -i assets/badge-ai.png \
  -filter_complex "...[ov1][badge:v]scale=-2:60,setsar=1[bg];\
[ov1][bg]overlay=W-248:H-92:enable='between(t,0,3)'[v]"
```

### 8.3 缩放策略（必须用推荐写法）

| 写法 | 命令 | 效果 | 风险 |
|---|---|---|---|
| **推荐** | `scale=-2:H,setsar=1,crop=W:H` | 保比例不裁主体，crop 掉多余像素 | 无（实测无变形无黑边） |
| 精确拉伸 | `scale=W:H,setsar=1` | 填满但可能轻微变形 | 比例接近时几乎无感 |
| 填满裁切 | `scale=W:H:force_original_aspect_ratio=increase,crop=W:H` | 填满，可能裁掉主体 | **有**（可能裁掉画面重点） |

**⛔ 禁用** `force_original_aspect_ratio=decrease` + `pad` 的组合 —— 见 §8.5。

### 8.4 帧率与编码

| 项 | 规则 | 理由 |
|---|---|---|
| `-r` | **动态跟随底片帧率**（`ffprobe` 读 `r_frame_rate`） | 固定 30 会重采样。原型中底片 24fps、合成固定 30 → 成片 240 帧 vs 底片 192 帧，**必须修** |
| 视频编码 | `libx264 -crf 18 -preset medium -pix_fmt yuv420p` | 画质足够发布，`yuv420p` 保证兼容性 |
| 音频 | `-map 0:a?`（底片音轨可选映射）；**素材自带音频一律丢弃** | 只保留底片音轨，素材音轨不该混进成片 |
| 容器 | `-movflags +faststart` | 平台上传友好 |
| 帧数校验 | 成片 `nb_read_packets` == 底片帧数 | 防丢帧 |

**底片是否有音轨**：原型探针用 `--audio none` 渲染（无音轨）。实现阶段须实测有音轨的情况，确认 `-map 0:a?` 行为（§12.6）。

### 8.5 时长校验（硬要求）

FFmpeg overlay 在**素材耗尽时静默冻结在末帧** —— 不报错、不变黑、不消失。实测：2s 素材放进 2.5s 窗口，画面时间戳停在 `00:00:01.967`，两帧文件大小几乎一致。

| 情况 | 行为 | 应对 |
|---|---|---|
| 素材 > 窗口 | 正常，多余部分被 `enable` 自然截断 | 无需处理 |
| 素材 < 窗口 | **静默冻结在末帧** | **事前校验阻断（G5）** |

三层防线：
1. **首选**：检索时就把槽位时长作为硬约束传给检索层 → 从源头避免
2. **兜底**：合成前校验实测时长 < 槽位时长 → 阻断
3. **兜底**：显式 `tpad=stop_mode=clone:stop_duration=N` 补静帧（需用户明确同意，因为定格通常是缺陷）

### 8.6 踩坑清单（禁写 / 必须实测）

| 坑 | 现象 | 规则 |
|---|---|---|
| `force_original_aspect_ratio=decrease` + `pad` | `Padded dimensions cannot be smaller than input dimensions`；**单帧 `-frames:v 1` 能过，整片报错** | ⛔ 禁用该组合，用 `scale=-2:H,setsar=1,crop=W:H` |
| filter_complex 隐式 scale | 滤镜链内部会隐式插入 scale，改变尺寸协商行为 | 尺寸相关滤镜组合**必须实测**，不能凭单命令结果推断 |
| 素材耗尽 | 静默冻结在末帧 | 事前校验（§8.5） |
| 固定 `-r 30` | 重采样，帧数与底片不符 | `-r` 跟随底片 |
| `gh issue create --body "..."` | 反引号被 shell 吃掉 | 一律 `--body-file` |
| heredoc 与 `cd` 同命令 | 路径含空格时失败 | 拆开执行 |
| Python `str.replace` | 无次数限制，误替换多处 | `re.search` 定位 + `replace(..., 1)` |
| Playwright 1.63 | 需 chromium-1243，下载 900s 超时 | `CHROME_PATH` 指向已装的 chromium-1255（`scripts/lib/browser.mjs:37` 支持） |

### 8.7 FFmpeg 许可（分发边界）

- Homebrew ffmpeg 是 **GPL-3.0-or-later** 构建
- **生成的 MP4 是输出物，不受 FFmpeg 许可约束** → 成片可自由商用 ✅
- **若随 skill 分发 FFmpeg 二进制 → 触发 GPL 分发义务** ⛔
- → **新 skill 只调用系统已装的 ffmpeg，不分发二进制**，完全规避
- **必须在 skill 文档与安装检查里写明**：`ffmpeg` 与 `ffprobe` 须由用户自行安装（brew / apt / 官方包）

---

## 9. 预览与交付

### 9.1 预览一致性（方案 b）

motion-showreel 的核心流程是「先预览，确认后才导出」。Q2 路线下素材叠加发生在底片产出**之后** → 用户审片时看到的画面还没有素材。

**解法**：预留位画**可见占位框 + 标签**，另加独立的「素材叠加预览」步骤：

```
渲染底片（带占位框 + 标签）  →  叠加素材产出 out/final.mp4  →  用户审这一版  →  导出
```

→ **叠加后的 MP4 即最终交付物**，既是预览也是成片，审的就是它。**预览一致性天然成立**，且**不碰编辑器的音频轨模型**（上游 `editor-model.mjs:57` 的轨道白名单是音频专用，不扩展）。

底片本身也保留为可交付物（`out/base.mp4`），便于用户二次编辑。

### 9.2 交付物清单

```
deliverables/
├── out/final.mp4              # 成片（最终交付物）
├── out/base.mp4               # 底片（保留，供复用）
├── SOURCES.json               # 汇总索引
├── aigc.json                  # AIGC 判定结果
├── reports/audit.json         # 机器可读审计
├── reports/audit.md           # 人类可读审计（Markdown 表格）
├── assets/media/*.mp4         # 素材原件
├── assets/media/*.license.json# 每条素材的 sidecar
└── assets/badge-ai.png        # 角标（若烧录）
```

### 9.3 发布前操作指引

见 §7.4。**必须**随交付物一起输出到 `reports/audit.md` 顶部。

---

## 10. 失败路径与兜底

| 失败点 | 行为 | 兜底顺序 |
|---|---|---|
| 检索无结果 | 报错，列出三个源各自返回空的原因 | ① 换关键词（Agent 扩写）→ ② 放宽时长约束（缩短槽位）→ ③ **用户自备素材** → ④ 付费图库 → ⑤ **不提供爬网页兜底** |
| 素材时长不足 | G5 阻断 | ① 换素材 → ② 缩短槽位 → ③ `tpad` 补静帧（需同意） |
| 许可不满足商用 | G1/G2 阻断 | 换素材（**无绕过路径**，`--force` 不解锁 G1/G2 的语义，只留痕放行） |
| 疑似真人出镜 | G7 阻断 | Agent 判断 + 人工确认，确认记录写进 sidecar |
| AIGC 判定降级 | 按 AIGC 处理 + `detectionDegraded: true` | 修 hook 后重跑 |
| 命中受限类目且有 AI 图层 | G9 阻断 | 换真实素材通道 |
| ffmpeg 缺失 | 安装检查直接失败 | 提示用户安装（不随 skill 分发） |
| 角标渲染失败 | 报错，不静默跳过 | 修 Playwright 环境 |

**用户自备素材**是**正式第二通道**，不是应急后门：走 `assets/` 既有约定，用户把文件放进 `assets/media/`，然后 `aov fetch --slot X --from-user <file>`，skill 强制写 sidecar（含 `channel: "user"` 与 `userDeclaration`）。

---

## 11. 验收标准

### 11.1 功能验收

| ID | 验收项 | 通过判据 |
|---|---|---|
| E1 | 检索只走白名单 API | 网络日志中仅有 3 个白名单域名的请求；代码中无 HTML 解析路径 |
| E2 | 下载前过滤生效 | 构造一个 `durationSec < 槽位时长` 的候选 → 不得出现下载请求，候选清单中 `eligible: false` |
| E3 | 坐标换算正确 | 抽帧比对：预留位区域像素 == 素材对应帧像素（允许编码误差） |
| E4 | 底片复用 | 换素材后只重跑 overlay，**耗时 ≤ 2 秒**（实测 0.4 秒），底片文件 mtime 不变 |
| E5 | 帧率跟随 | 成片 `r_frame_rate` == 底片 `r_frame_rate`；成片帧数 == 底片帧数 |
| E6 | 多预留位不串扰 | 抽 t=3 / t=6 两帧，各自只有对应时段素材出现 |
| E7 | 清单完整性 | `assets/media/` 下每个文件都有同名 `.license.json`；`SOURCES.json` 条目数 == sidecar 数 |
| E8 | 审计输出 | 同时产出 `audit.json`（合法 JSON）与 `audit.md`（含 Markdown 表格） |
| E9 | 幂等 | 同输入连跑两次 → `out/final.mp4` 内容一致（除 metadata 中的时间戳/uuid） |
| E10 | 不分发二进制 | 仓库内无 ffmpeg 二进制文件；安装检查检测到系统 ffmpeg |

### 11.2 合规验收

| ID | 验收项 | 通过判据 |
|---|---|---|
| C1 | 硬阻断生效 | 伪造 `commercialUse: false` 的 sidecar → `aov gate` 退出码非 0，阻断渲染 |
| C2 | 逃生舱留痕 | `--force` 通过后：`SOURCES.json.forcedGates` 非空、`audit.json` 有记录、成片 metadata 含 `forced=1`、交付说明首行有标注 |
| C3 | 署名片尾条 | 存在 `attributionRequired: true` 素材 → 成片有片尾条；移除后 → **无**片尾条 |
| C4 | BY-SA 不阻断 | 构造 `shareAlike: true` 素材 → 门禁通过但有 warn，且审计标注同协议要求 |
| C5 | AIGC 烧标 | 项目含 `assets/ai/` 图层且被实际加载 → 成片起始 1 秒有角标 + metadata 有隐式标识 |
| C6 | 无 AI 图不烧标 | 项目无 `assets/ai/` 图层 → 成片**无**角标，metadata 无隐式标识 |
| C7 | 判定降级 fail-safe | 删除 `AI_LAYERS` 与 hook → 判定为 AIGC 且 `detectionDegraded: true` |
| C8 | 受限类目阻断 | `--category 餐饮` + 含 AI 图层 → 阻断，报错列出被禁用图层 |
| C9 | 真人出镜确认 | 标记 `needsHumanReview` 的素材 → 未确认时阻断；确认后通过且确认记录入库 |
| C10 | 用户自备素材也写清单 | 用户通道素材缺 sidecar → 阻断；补齐后通过 |
| C11 | 门禁顺序正确 | 门禁未过时 `aov overlay` 拒绝执行 |
| C12 | 不剥离元数据 | 源素材带自定义 metadata → 成片保留（或在 `audit.json` 中明确记录哪些 key 被 FFmpeg 丢弃） |

### 11.3 建议的自动化测试点

```
test/
├── unit/
│   ├── coords.test.mjs        # 设计坐标 ↔ 像素换算（含竖屏、横屏、方屏）
│   ├── license.test.mjs       # 三个源的归一化布尔映射
│   ├── gate.test.mjs          # G1..G12 每条门禁的正反用例
│   ├── aigc.test.mjs          # 判定链 + fail-safe
│   └── manifest.test.mjs      # sidecar / SOURCES.json 读写与一致性
├── integration/
│   ├── overlay.test.mjs       # 真实底片 + 真实素材 → 抽帧比对
│   ├── reuse.test.mjs         # 底片复用（mtime + 耗时断言）
│   └── label.test.mjs         # 角标烧录 + metadata 断言
└── fixtures/
    ├── base-1280x720.mp4      # 2s 夹具底片
    ├── clip-640x360-5s.mp4
    └── clip-640x360-2s.mp4    # 短素材（测 G5）
```

---

## 12. 实现阶段待查项

**这些不阻塞规格定稿，但必须在实现对应功能前核实清楚。**

| # | 待查项 | 影响 | 优先级 |
|---|---|---|---|
| 12.1 | **GB 45438-2025 显式标识的量化规格**（尺寸/时长/位置/字号） | 决定角标 PNG 的尺寸与默认持续时长。当前 `3.0s` 是设计默认值，**不得当作合规标准** | 🔴 高 |
| 12.2 | GB 45438-2025 隐式标识在 MP4 中的**标准字段名** | 决定 `-metadata` 的 key。当前用自定义 key 兜底 | 🔴 高 |
| 12.3 | **《抖音生活服务 AIGC 创作规范》受限类目原文清单** | 决定 `--category` 的拦截范围。当前清单来自转述 | 🔴 高 |
| 12.4 | 三个源 API 的**实际响应字段与速率限制** | 决定适配器实现与重试策略 | 🟡 中 |
| 12.5 | Commons 的许可字段机器可读性（如何可靠区分 PD / CC0 / CC-BY-SA） | 决定 Commons 适配器的许可映射 | 🟡 中 |
| 12.6 | motion-showreel **有音轨时**的 `render.mjs` 输出（音频流规格、是否已是 AAC） | 决定 `-map 0:a?` 与 `-c:a aac` 的精确写法 | 🟡 中 |
| 12.7 | 项目副本 `motion.js` 的 `loadImage` **是否可注入**（模块内私有 vs 导出） | 决定 §3.3 的 hook 方案 vs 降级方案 | 🔴 高 |
| 12.8 | 运动模板库现有 `assets/` 目录约定的完整字段 | 决定「用户自备素材」的落盘规范 | 🟢 低 |

---

## 13. Definition of Done（实现阶段的完成定义）

一个可交付的 `asset-overlay` skill 满足以下全部条件：

1. `aov search / pick / fetch / gate / overlay / label / report / pipeline` 八个命令全部可用
2. §11.1 的 E1–E10 全部通过
3. §11.2 的 C1–C12 全部通过
4. §12 的 4 个 🔴 高优先级待查项全部核实并回写本文
5. `SKILL.md` 写明：何时用、怎么用、边界、以及**「需要用户自己装 ffmpeg」**
6. 安装检查包含 **motion-showreel 的 lockfile 修复**（7 处 `bnpm.byted.org` → `registry.npmjs.org`）
7. 安装检查包含 **Playwright/Chromium 版本兜底**（`CHROME_PATH`）
8. `references/` 四份文档落地，与本文一致
9. 仓库不含任何 FFmpeg 二进制
10. 一条完整的端到端 demo 被记录（真实底片 + 真实素材 + 真实角标 → 成片 + 审计报告）

---

*本文由 wayfinder map 收敛产出。map 的决策记录见 GitHub Issues #1–#10。*
