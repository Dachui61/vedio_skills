# 原型验证：FFmpeg 素材叠加机制（票据 3）

> 验证日期：2026-12-02 · 环境：macOS arm64, ffmpeg 9.1 (GPL-3.0-or-later, Homebrew), ffprobe 9.1

## 结论摘要

**Q2 方案二的技术路线已验证可行。** 四个核心机制全部实测通过：

| 机制 | 结果 |
|---|---|
| 单次 `overlay` + 时间窗 `enable` | ✅ 素材精确出现在预留位区域与时间窗内 |
| 多预留位串联 | ✅ 两次 overlay 串联，时段独立不串扰 |
| 底片复用 | ✅ 换素材重跑 overlay 仅 **0.4 秒**，无需重渲染底片 |
| 预留位注入（不改上游） | ✅ `RESERVED` 注入项目副本 `timeline.js` 后 Node 可直接 import |

---

## 1. 预留位注入 —— 不 fork 上游的完整路径

### 验证过程

`scaffold.sh:26` 用 `cp`（**非 symlink**）把 starter 的 `timeline.js` 复制进项目目录 → **项目里的是普通文件副本**。
`build.sh:26` 已证明 Node 可直接 `import` 项目副本并读取 `DUR`。

在项目副本末尾注入：

```js
export const RESERVED = [
  { id: 'slot-a', x: 660, y: 300, w: 660, h: 371, t0: b(4), t1: b(9), mediaId: 'clip-01' },
  { id: 'slot-b', x: 120, y: 640, w: 400, h: 225, t0: b(11), t1: b(14), mediaId: 'clip-02' },
];
```

### 实测输出

```
DUR    = 8
SHOTS  = 3
RESERVED = [
 { "id": "slot-a", "x":660, "y":300, "w":660, "h":371, "t0":2,    "t1":4.5,  "mediaId":"clip-01" },
 { "id": "slot-b", "x":120, "y":640, "w":400, "h":225, "t0":5.5,  "t1":7,    "mediaId":"clip-02" }
]
```

`b()` 拍→秒转换正常（BEAT=0.5，故 b(4)=2.0）。

### 结论

**新 skill 可在 `scaffold` 后改写项目自己的 `timeline.js` 注入 `RESERVED`，完全不触碰上游仓库** —— 满足 Q1 的「不 fork」约束。

---

## 2. 单次 overlay + 时间窗

### 命令

```bash
ffmpeg -i base.mp4 -i clip.mp4 \
  -filter_complex "[1:v]scale=660:371,setsar=1[v1];[0:v][v1]overlay=660:300:enable='between(t,2,4.5)'[v]" \
  -map "[v]" -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart overlay_test.mp4
```

底片 1920×1080 / 30fps / 8s；素材 640×360 / 30fps / 5s。

### 输出规格

```
width=1920  height=1080  r_frame_rate=30/1  duration=8.000000  nb_frames=240
```

**帧数与底片完全一致**（240 = 8×30），无丢帧、无拉伸。

### 画面验证（采样截图）

| 时间点 | 状态 | 实测 |
|---|---|---|
| t=1（窗口外） | 预留位为纯底片色 | ✅ 该区域无任何素材 |
| t=3（窗口内） | 素材精确出现在 x=660, y=300, 660×371 | ✅ 位置与尺寸分毫不差 |

---

## 3. 多预留位串联

### 命令

```bash
ffmpeg -i base.mp4 -i clip.mp4 -i clip_v2.mp4 \
  -filter_complex "[1:v]scale=660:371,setsar=1[v1];[2:v]scale=400:225,setsar=1[v2];\
[0:v][v1]overlay=660:300:enable='between(t,2,4.5)'[a];\
[a][v2]overlay=120:640:enable='between(t,5.5,7)'[v]" \
  -map "[v]" -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart multi.mp4
```

输出：240 帧 / 8 秒，规格不变。

### 画面验证

- t=3：仅 slot-a 出现（660×371 @ 660,300）
- t=6：仅 slot-b 出现（400×225 @ 120,640），**slot-a 已消失**（其时段 2–4.5 已过）

→ **多个 overlay 串联时，各自的时间窗独立生效，互不串扰。**

---

## 4. 底片复用（关键性能结论）

换一版素材（`hue=h=180`）后，**只重跑 overlay**：

```
real 0m0.405s
```

输出 v1.mp4 与 v2.mp4 均为 1920×1080 / 240 帧。

### 结论

**换素材版本不需要重渲染底片。** 对 20 分钟成片，这是数量级的差异 —— 底片渲染是分钟级（逐帧 Playwright 截图），overlay 是亚秒级。

→ **必须保留 `out/base.mp4`**，它是可复用产物。

---

## 5. ⚠️ 素材与窗口时长不匹配的行为（重要细节）

### 情况 A：素材比窗口长（5s 素材，2.5s 窗口）

```
输出：duration=8.000000, nb_frames=240   ✅ 正确
```

窗口内正常播放素材的前 2.5 秒，超出部分被 `enable` 窗口自然截断。**无需特殊处理。**

### 情况 B：素材比窗口短（2s 素材，2.5s 窗口）

```
输出：duration=8.000000, nb_frames=240   ✅ 帧数正确
```

但**画面行为需特别注意**：t=2.5 与 t=4.3 两帧的文件大小几乎一致（73927 vs 73947 字节），截图显示素材时间戳停在 `00:00:01.967` —— 即**素材耗尽后 overlay 冻结在最后一帧**。

→ **不报错、不变黑、不消失，就是静帧。** 这是 FFmpeg overlay 的默认语义。

### 应对

1. **首选**：在**选素材阶段**就把预留位时长作为硬约束传给检索层（Agent 检索时已知要几秒），从源头避免不匹配
2. **兜底**：合成前校验 `素材.duration >= 预留位时长`，不满足则告警或用 `tpad` 补静帧 / `loop` 循环
3. **注意**：静帧在观感上不一定是 bug（像定格），但如果是意外就是缺陷 → **必须有校验**，不能靠肉眼发现

---

## 5b. ⚠️ 素材缩放策略的实测踩坑（重要）

### 现象

用 `force_original_aspect_ratio=decrease` + `pad` 做 letterbox 适配，在 filter_complex 里**直接失败**：

```
[Parsed_pad_1 @ 0x762d01f900] Padded dimensions cannot be smaller than input dimensions.
[Parsed_pad_1 @ 0x762d01f900] Failed to configure input pad on Parsed_pad_1
[fc#0 @ ...] Error reinitializing filters!
```

### 根因

素材 640×360（比例 1.778）缩到预留位 440×247（比例 1.781）时，`decrease` 会得到 **440×248**（比目标高 1 像素），`pad` 无法再缩小 → 直接报错。

### 为什么难发现

**同一条命令单独跑 `-frames:v 1` 却成功**（只解一帧不触发完整滤镜协商）：

| 执行方式 | 结果 |
|---|---|
| `ffmpeg -i clip -vf "scale=...,pad=..." -frames:v 1 out.png` | ✅ 成功 |
| 同样的 filter 放进 filter_complex 做 overlay | ❌ 报错 |

「单帧能过、整片报错」—— 这类坑在开发时极易误判为环境问题。

### 三种实测稳定的写法

| 写法 | 命令 | 效果 | 风险 |
|---|---|---|---|
| **推荐** | `scale=-2:H,setsar=1,crop=W:H` | 保比例不裁主体，crop 掉多余像素 | 无（实测 192 帧，画面无变形无黑边） |
| 精确拉伸 | `scale=W:H,setsar=1` | 填满但可能轻微变形 | 比例接近时几乎无感 |
| 填满裁切 | `scale=W:H:force_original_aspect_ratio=increase,crop=W:H` | 填满，可能裁掉主体 | **有**（可能裁掉画面重点） |

**推荐第一种**：`scale=-2:247,setsar=1,crop=440:247` 实测输出 192 帧，采样截图确认素材完整铺满预留位，无变形、无黑边。

### 附带发现

filter_complex 内部会自动插入隐式 scale 以适配输出格式，这会改变滤镜链的尺寸协商行为 —— **在 filter_complex 里写尺寸相关的滤镜组合时，必须实测，不能凭单命令的结果推断。**

---

## 6. 环境事实（票据 7）

### ffmpeg / ffprobe

```
ffmpeg  9.1   Copyright (c) 2000-2026 FFmpeg developers
ffprobe 9.1
brew: ffmpeg 9.1 (bottled), License: GPL-3.0-or-later
```

### 滤镜与编码器 —— motion-showreel 所需全部就位

| 类别 | 结果 |
|---|---|
| 滤镜 | `overlay` `scale` `setsar` `crop` `pad` `tmix` `loudnorm` `ebur128` `showspectrumpic` `freezedetect` `chromakey` `despill` 全部 ✅ |
| 编码器 | `libx264` `prores_ks` `libx265` `aac` 全部 ✅ |
| Node | v26.13.0 ✅ |

### 唯一缺失：`drawtext`

Homebrew 的 ffmpeg 9.1 未编入 `drawtext`（需 `--enable-libfreetype`）。motion-showreel 自身标注 **harmless** —— 仅影响 contact sheet 无时间戳，不影响渲染与合成。**不阻塞。**

### 许可事实

Homebrew ffmpeg 是 **GPL 构建**：

```
--enable-gpl --enable-libx264 --enable-libx265 --enable-libvpx
--enable-libsvtav1 --enable-libopus --enable-libmp3lame --enable-libdav1d
--enable-libvmaf --enable-openssl --enable-videotoolbox
```

**影响**：
- 生成的 MP4 是**输出物**，不受 FFmpeg 许可约束 → 成片可自由商用 ✅
- 若随 skill **分发 FFmpeg 二进制**，则触发 GPL 分发义务 → **新 skill 只调用系统已装的 ffmpeg，不分发二进制**，即可完全规避。须写入 skill 文档。
- 因 Q2 路线不使用 RVM（GPL-3.0），**不再存在 GPL 传染性叠加问题**

### Playwright 安装踩坑（已解决）

`setup.sh` 首次失败：

```
npm error network request to https://bnpm.byted.org/tslib/-/tslib-2.8.1.tgz failed
reason: getaddrinfo ENOTFOUND bnpm.byted.org
```

**根因**：`motion-showreel/scripts/package-lock.json` 中 **7 个依赖的 `resolved` 字段锁向作者的内网私有源** `bnpm.byted.org`（该 lockfile 来自其内部环境）。全局 `~/.npmrc` 虽指向 `registry.npmjs.org`，但 lockfile 的 `resolved` 优先。

**修复**：把 lockfile 里 7 处 `https://bnpm.byted.org/` 重写为 `https://registry.npmjs.org/`，随后 `npm install` 成功（added 7 packages in 15s）。

> ⚠️ 这是一个**上游 skill 的既有缺陷**，任何非字节跳动内网环境安装 motion-showreel 都会踩到。新 skill 若依赖它，应在安装步骤里内置这个修复（或在 skill 文档中提示）。

---

## 7. ✅ 端到端验证（全部完成）

### 渲染管线 —— 真实 motion-showreel 项目跑通

用 `scaffold.sh` 生成探针项目（`--audio none`），注入 `RESERVED`，真实渲染：

```
192 frames, 8.00s, 2.8s wall (14 ms/sample)
```

底片规格：`1280×720 / 24fps / 192 frames / 8.00s`

> **Chromium 版本问题已绕过**：Playwright 1.63 要求 chromium-1243，下载 900s 超时未完成；但本机已有 chromium-1255，通过 `CHROME_PATH` 环境变量（`scripts/lib/browser.mjs:37` 支持）**完整跑通静帧与视频渲染**。→ 新 skill 的安装说明应记录这条兜底路径。

### 坐标换算 —— 设计坐标 → 像素坐标

底片 1280×720，RESERVED 用 1080 短边设计坐标：

```
U = min(1280,720)/1080 = 0.6667

slot-a: 设计(660,300,660x371) → 像素(440,200,440x247) t=[2,4.5]
slot-b: 设计(120,640,400x225) → 像素(80,427,267x150) t=[5.5,7]
```

### 合成脚本（模拟新 skill 的实现）

写了一个 `compose.mjs`：读项目副本 `timeline.js` 的 `RESERVED` → 换算像素 → **预检素材时长** → 自动生成 `filter_complex` → 执行 ffmpeg。

自动生成的命令：

```bash
ffmpeg -v error -y -i out/base.mp4 -i media/clip-01.mp4 -i media/clip-02.mp4 \
 -filter_complex "[1:v]scale=440:247,setsar=1[sv0];\
[0:v][sv0]overlay=440:200:enable='between(t,2,4.5)'[ov0];\
[2:v]scale=267:150,setsar=1[sv1];\
[ov0][sv1]overlay=80:427:enable='between(t,5.5,7)'[ov1]" \
 -map "[ov1]" -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart out/final.mp4
```

### 成片验证

```
out/final.mp4: 1280×720 / 30fps / 240 frames / 8.000000s
```

采样截图证实：
- **t=1**（窗口外）：纯动效画面，无素材
- **t=3**（slot-a 窗内）：真实动效画面（"MOTION" 文字 + 橙色进度条）+ 素材精确落在换算后的 (440,200) 440×247 区域
- **t=6**（slot-b 窗内）：仅 slot-b 出现，slot-a 已消失

**✅ 完整链路打通：真实底片 + 真实 RESERVED + 真实素材 → 成片。**

### 时长预检生效

`compose.mjs` 内置的预检在素材短于预留位时告警：

```
⚠️  slot-x: 素材 1.97s < 预留位 2.50s → overlay 将冻结在末帧
```

本次测试两个素材均足够长，输出「无告警」。

### 帧数校验

成片 240 帧 = 8s × 30fps，与底片一致。**注意**：底片是 24fps 而 overlay 输出是 30fps —— 因为合成命令固定 `-r 30`。实现时必须让 `-r` 跟随底片帧率，否则会重采样。**这是合成脚本必须处理的一个细节。**

---

## 8. 对实现阶段的直接结论

1. **合成命令模板**（单预留位）：
   ```
   [1:v]scale=W:H,setsar=1[v1];[0:v][v1]overlay=X:Y:enable='between(t,T0,T1)'[v]
   ```
   多预留位则串联，每个预留位一段。

2. **坐标换算**：预留位用设计坐标（1080 短边，对齐 `index.html:24` 的 `U = min(W,H)/1080`），合成时按最终分辨率换算成像素。

3. **产物链**：`render.mjs → out/base.mp4 → [overlay] → out/final.mp4 → inspect.mjs qa`

4. **底片必须保留**：换素材只重跑 overlay（0.4s vs 分钟级重渲染）。

5. **必须做时长校验**：素材耗尽会导致静帧（不报错），只能靠事前校验拦截。
