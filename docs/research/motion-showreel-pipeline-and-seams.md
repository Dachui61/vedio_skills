# 调研报告：motion-showreel 渲染管线与视频接入接缝

> 调研日期：2026-12-02。方法：只读勘察 `/Users/liuyu/.agents/skills/motion-showreel`（SKILL.md、references/*.md、scripts/*.mjs、scripts/lib/、assets/）。

## 摘要

motion-showreel 是一个**纯浏览器逐帧渲染 → ffmpeg 编码**的管线。最终 MP4 的唯一视频来源是 Playwright 截出的 JPEG/PNG 帧流；**ffmpeg 从头到尾没有接过任何外部视频文件**（`scripts/render.mjs:342-372`）。仓库里"视频"相关的既有物全部停留在**文档层面**（`references/stack.md:66`、`references/formats.md:69-77`），**代码层面零实现**。这正是新能力要落的接缝。

## 1. 渲染管线（`scripts/render.mjs`）

主流程 `video()` 在 `scripts/render.mjs:291-381`：

- **探测时长**：`window.DUR`（`:295-298`），或 `--duration`。
- **分片**：`TOTAL = round(dur*FPS)`，按 `--workers`（默认 3，`:301`）切段；每个 worker 开**自己的页面**和**自己的 ffmpeg**（`:338-344`）。
- **逐帧取像**：`shoot()`（`:62-67`）= `page.evaluate(() => window.render(t))` → `page.screenshot({type:'jpeg', quality:95, clip:{x:0,y:0,width:W,height:H}})`。`page.evaluate` 会 await 页面返回的 Promise，所以 **`render(t)` 可以是 async**。
- **子帧/滤镜链**（`:329-334`）：
  ```js
  if (SUB > 1) vf.push(`tmix=frames=${SUB}:weights=...`, `select='eq(mod(n\,${SUB})\,${SUB - 1})'`);
  vf.push(`setpts=N/(${FPS}*TB)`);
  if (DPR !== 1) vf.push(`scale=${W}:${H}:flags=lanczos`);
  if (GRAIN > 0) vf.push(`noise=c0s=${GRAIN}:allf=t`);
  vf.push('scale=out_color_matrix=bt709:out_range=tv', 'format=yuv420p');
  ```
- **编码器（分片）**（`:342-344`）：输入是 **`image2pipe`（图片流）**，不是任何视频输入。
  ```js
  spawn('ffmpeg', ['-v','error','-y','-f','image2pipe','-c:v','mjpeg','-framerate',String(FPS*SUB),'-i','-',
    '-vf', vf.join(','), '-r', String(FPS), '-c:v','libx264','-preset','medium','-crf',String(CRF),
    '-colorspace','bt709','-color_primaries','bt709','-color_trc','bt709', `seg_${k}.mp4`], { cwd: tmp })
  ```
- **拼接 + 混音（最终 MP4）**（`:365-372`）：
  ```js
  const cmd = ['-v','error','-y','-f','concat','-safe','0','-i','list.txt'];
  if (audio) cmd.push('-ss',String(start),'-i',audio,'-map','0:v','-map','1:a',
                     '-c:v','copy','-c:a','aac','-b:a','256k','-af','apad','-t',String(TOTAL/FPS));
  else cmd.push('-c','copy');
  cmd.push('-movflags','+faststart','joined.mp4');
  ```
- **发布前校验**：`ffprobe -count_packets` 数帧，必须等于 `TOTAL ±1`，否则不发布（`:374-378`）。

> **关键结论**：`render.mjs` 里 ffmpeg 只有两个输入面——**图片管道**和**一条音频轨**。要"把外部视频贴到成片上"，要么在**浏览器里**把视频帧画进 canvas（像素级合成），要么在 `joined.mp4` 之后**新增一段 ffmpeg filter_complex**（当前不存在）。

## 2. 时间轴模型

`timeline.js`（`assets/starter/timeline.js:1-36`）是"唯一时间真相"，页面与 `score.mjs` 共同 import：

```js
export const BPM = 120; export const BEAT = 60/BPM; export const BAR = BEAT*4;
export const b = n => n * BEAT;                       // :8  拍→秒
export const revealOn = (hit, dur, reveal = 0) => hit - reveal*dur;  // :12
export const DUR = b(16);                             // :14
export const SHOTS = [{ id:'hook', t0:b(0), t1:b(4) }, …];  // :17-21
export const CUES  = [{ t:b(0.5), sfx:'pop' }, …];         // :24-30
export const HOLDS = []; export const DROPS = [];            // :34-36
```

- **形状**：`SHOTS: {id:string, t0:number, t1:number}[]`；`CUES: {t:number, sfx:string}[]`；`HOLDS: [t0,t1][]`；`DROPS: number[]`。**没有 track/segment 数组，没有图层栈**——镜头顺序只由代码里的 `if (t < shot('word').t0)` 决定（`assets/starter/index.html:46-78`）。
- **Node 侧读取**：`scripts/lib/project.mjs:22-41` 把 `timeline.js` 归一化成 `{DUR, BEAT, HOLDS, DROPS, SHOTS}`，供 `inspect.mjs` 按镜头报运动。
- **音频"轨道"模型在编辑器里**，不在 timeline.js：`scripts/lib/editor-model.mjs:55-65`
  ```js
  { id, kind:'voice'|'bgm'|'sfx'|'mix', name, file, sourceDuration,
    gain, mute, clips:[{ id, start, in, duration, gain, fadeIn, fadeOut }] }
  ```
  项目对象 `editor-model.mjs:72-74`：`{version,name,size,fps,duration,page,originalAudio,tracks,duckDb,intervals,notes,shots,sourceSignature}`。

## 3. 现有视频/媒体处理：几乎全部缺席

| 项 | 位置 | 性质 |
|---|---|---|
| HTTP 服务器支持 `.mp4`/`.webm` MIME | `scripts/lib/browser.mjs:52` | 只是 MIME 表 |
| `.mov` **无** MIME 条目 | 同上（表止于 `:54`） | 落到 `application/octet-stream` |
| 文档：`<video>` 不得自然播放 | `references/stack.md:66` | **纯文字规约** |
| 文档：`render(t)` 可返回 Promise"（比如要等视频帧解码） | `references/stack.md:11` | 纯文字规约 |
| `chromakey` 滤镜存在性检查（仅 warn） | `scripts/check-env.mjs:17` | 不执行抠像 |

**确认缺席**（全库 grep 无命中）：无 `createElement('video')`、无 `video.currentTime` seek、无 `seeked` 监听、无 `requestVideoFrameCallback`；无 `movie=` / `overlay=` / `chromakey=` / `colorkey` 的 ffmpeg 滤镜调用；无 `.mp4/.mov/.webm` 资产摄取逻辑（`motion.js` 导出只有 `loadFonts`(:191) 和 `loadImage`(:193)）；无 stock footage / 素材库 / 下载器（grep `stock|Pexels|Unsplash|pixabay` 无命中）；无"录屏/实拍"概念，且 `SKILL.md:31` 明确排除。

## 4. HTML/DOM 渲染模型

- **DOM 结构极简**：`assets/starter/index.html:13-14` = `<body><canvas id="c"></canvas>` + module script。
- **契约**（`index.html:32/33/87`）：`window.DUR`、`window.render = t => {...}`、`window.READY = true`（在 `await loadFonts(...)` 之后）。
- **页面托管**：`scripts/lib/browser.mjs:87-111` `openPage()` —— 视口 = `--size`，DPR = `--dpr`；`page.on('response')` 对 **script/document 404 直接 die**（`:97`），非脚本资源仅告警（`:98`）；等 `window.render` 存在且 READY（超时 180s，`:106`），再 `document.fonts.ready`（`:107`）。
- **确定性红线**（`references/stack.md:55-67`）：禁 `Math.random`/`Date.now`/rAF/CSS 动画；`:66` 明确：`<video>` 元素自然播放 → **改为 `video.currentTime = t` 并等 `seeked`（render 返回 Promise），或先用 ffmpeg 拆成图片序列**。

**若要让 `<video>` 真正播放并逐帧被捕获**，需要（均**尚不存在**）：
1. 页内创建 `<video muted playsinline>`，`preload="auto"`，`src` 指向项目内相对路径（服务器能服务 mp4/webm，但 `.mov` 需补 MIME）；
2. 在 `render(t)` 内做 **seek + await `seeked`**（确定性），而非自然播放；
3. 用 `ctx.drawImage(video, x, y, w, h)` 把当前帧画进 canvas（`<video>` 是合法 `CanvasImageSource`）；或 DOM 路线：`position:absolute` 的 `<video>` 直接被 Playwright 截进整帧；
4. **`seeked` 是异步的 → `render(t)` 必须返回 Promise**，`render.mjs:63-65` 的 `page.evaluate` 已天然支持。

> **一个未解决的硬约束**：`scripts/lib/browser.mjs:58-73` 的 `serve()` **不实现 HTTP Range**（无 `Accept-Ranges`、无 206 分支，直接 `createReadStream(file).pipe(res)`）。而 `scripts/preview.mjs:36-50` 与 `scripts/editor.mjs:21-31` **单独实现了 Range/206**（preview 仅限 `AUDIO_TYPES`，`preview.mjs:10`）。Chromium 的 `<video>` seek 依赖 byte-range，**渲染用的那个服务器目前无法可靠支持 seek**。这是最容易被低估的工程缺口。

## 5. 素材目录约定

- **建目录**：`scripts/scaffold.sh:34` → `mkdir -p "$DEST/fonts" "$DEST/assets" "$DEST/audio" "$DEST/qa" "$DEST/out"`。
- **总清单**：`SKILL.md:57`。
- **`assets/`**：`references/stack.md:138`「用户给的 logo、截图、产品图、字体：复制到 `assets/`，用相对路径引用，**不要热链**」；`:139` 品牌任务必须用真实 logo；`:140` 产品界面用真实截图。
- **`fonts/`**：`stack.md:131-134` 自托管 `.woff2` + `@font-face`，渲染时不链接 Google Fonts；可从 `github.com/google/fonts/tree/main/ofl/<family>`（OFL）拉取；CJK 按 `&text=` 子集化。
- **`audio/`**：`music.wav`、`final.wav`、`narration.wav`、`mix.json`、`beats.json`。
- **`out/`**：`final.mp4`、`poster.png`、`editor-<task-id>.mp4`。
- **`qa/`**：`qa/stills/`、`qa/text.json`、`qa/final/`、`qa/review_log.md`。
- **授权规则**：`stack.md:141`「只用自己有权使用的素材，交付时把来源和授权写清楚」；`SKILL.md:222`；`SKILL.md:233` 底线 4；`review.md:133` 交付清单「素材和字体的授权已列出」。
- **关于"下载的远程素材放在哪"——没有任何规则**：`assets/` 的语义被限定为"用户给的 logo/截图/产品图"。**不存在 media/、footage/ 之类目录约定，也不存在远程素材的许可清单机制。**

## 6. H 类格式（`references/formats.md:69-77`，全文引用）

> ## H 绿幕人物 + 代码场景
>
> 代码画不好写实人物和复杂动作，所以让视频模型只负责人物，其余全部用代码做。
>
> 1. 用户用视频模型（Seedance、可灵、即梦、Grok 等）生成人物片段：**纯绿背景**、全身入镜、不出画。这一步由用户完成，本 Skill 不调用视频模型。
> 2. 抠像：`ffmpeg -i dancer.mp4 -vf "chromakey=0x19FF0A:0.16:0.08,despill=type=green,format=yuva444p10le" -c:v prores_ks -profile:v 4444 dancer_alpha.mov`。颜色值从抽帧里取，先抠一帧检查边缘。
> 3. 背景、大字、贴纸、分屏用代码渲成一层视频，按节拍变化。
> 4. 合成：`ffmpeg -i bg.mp4 -i dancer_alpha.mov -filter_complex "[0][1]overlay=(W-w)/2:H-h" …`。人物前面需要元素时，把人物导出成图片序列，在页面里按 t 选帧绘制。
> 5. 交付时写清哪些画面来自视频模型、哪些来自代码。

**现状解读**：H 类是「AI 生成视频 + 代码叠加」的最近类比物，但**纯文档 + 全手工**：抠像靠用户手工跑 ffmpeg，`format=yuva444p10le` + `prores_ks -profile:v 4444` 造出带 alpha 的中间件 `dancer_alpha.mov`（不是 WebM/VP9 alpha）；`despill=type=green` 去溢色；颜色 `0x19FF0A` 是抽帧得来的**硬编码示例值**。合成用 `overlay=(W-w)/2:H-h`，即**把人物贴在代码背景之上**——方向与"把素材贴在 AI 视频上"**相反**。**没有任何脚本执行这些命令**；`check-env.mjs:17` 仅 warn。

## 7. 集成接缝（按落地顺序）

| # | 接缝 | 文件与位置 | 需要做什么 |
|---|---|---|---|
| **S1** | **素材获取层（全新）** | 新建，如 `scripts/fetch-media.mjs` | 拉取 stock 素材 → 落盘到项目内固定目录；记录 URL/作者/许可到 `assets/media/SOURCES.json`（对齐 `stack.md:141`、`SKILL.md:222`）。当前无任何等价物。 |
| **S2** | **素材目录约定（新增）** | `scripts/scaffold.sh:34`（加 `media/`）、`SKILL.md:57`、`references/stack.md:136-141` | 定义 `media/`（或规定复用 `assets/`）、命名规则、许可清单文件位置。 |
| **S3** | **预处理（代理/抠像/裁切）** | 新建 `scripts/lib/media-prep.mjs` 或复用 `scripts/lib/synth.mjs:490` 的 `loadAudio()` 同款 execFileSync 风格 | 统一 codec/尺寸/时长；抠像走 `formats.md:74` 的 chromakey+prores 4444；生成代理供 seek。 |
| **S4** | **静态服务器补 Range + `.mov` MIME** | `scripts/lib/browser.mjs:46-55`（MIME）、`:58-73`（`serve()`） | 照抄 `scripts/preview.mjs:36-50` / `scripts/editor.mjs:21-31` 的 206 实现，扩展到 video 类型。**否则 `<video>` seek 不可靠。** |
| **S5** | **页面侧视频层** | `assets/starter/motion.js`（新增 `loadVideo`/`seekVideo`，仿 `loadImage` :193）、`assets/starter/index.html` | `loadVideo()` 载入 → `render(t)` 内 `await seek(t)` 后 `ctx.drawImage(video,…)`；或按 `formats.md:76` 走图片序列 + `loadImage`。 |
| **S6** | **时间轴扩展** | `assets/starter/timeline.js`（新增 `FOOTAGE: [{id,file,t0,t1,in,layer}]` 一类的段表） | 现有只有 SHOTS/CUES/HOLDS/DROPS（`:17-36`），**没有图层/segment 表**。需新增，且必须被页面与 QA 工具共用（`scripts/lib/project.mjs:22-41` 也要能读它）。 |
| **S7** | **渲染器/合成器** | `scripts/render.mjs:342-372` | 二选一：(a) 合成留在浏览器（S5+S6 完成，改动最小）；(b) 在 `joined.mp4` 之后新增 ffmpeg `filter_complex` overlay 段（`render.mjs:371` 之后）。 |
| **S8** | **编辑器/验收** | `scripts/lib/editor-model.mjs:57`（`kind` 白名单）、`scripts/inspect.mjs` | 若要把视频做成可编辑轨，需扩 `kind`；`inspect.mjs` 只分析输出，需能校验外嵌视频层的时序。 |
| **S9** | **文档/格式** | `references/formats.md`、`references/stack.md:66`、`SKILL.md:31` | 现行 SKILL 明确把"剪辑已有素材"排除在外（`SKILL.md:31`），新能力必须同时改这条边界。 |

## 现状缺口（真的没有，必须新建）

1. **ffmpeg 不接受外部视频输入** —— `render.mjs:342-372` 的 ffmpeg 只有 image2pipe + 音频两条输入。
2. **页面/画布层零视频支持** —— 无 `<video>` 创建、无 seek 等待、无 `drawImage(video)`；`motion.js` 无视频 loader。
3. **渲染服务器不支持 Range**（`browser.mjs:58-73`）且**无 `.mov` MIME**（`:46-55`）；与 `preview.mjs:36-50` / `editor.mjs:21-31` 的能力不一致。
4. **无素材获取能力** —— 无下载器、无 stock 站点连接器、无许可清单机制。
5. **无代理/预处理管线** —— H 类的 chromakey 是文档里给用户手工执行的命令，没有脚本化实现。
6. **时间轴无图层/段模型** —— `timeline.js` 只有 SHOTS/CUES/HOLDS/DROPS；镜头顺序散落在 `index.html` 的 if/else 里，**没有可插拔的图层栈**。
7. **编辑器轨道模型是音频专用** —— `editor-model.mjs:57` 白名单仅 `voice|bgm|sfx|mix`。
8. **无远程/下载素材的目录约定与授权归档位置**。

## 未知 / 风险

- **未验证**：`<video>` 在该 Chromium（`browser.mjs:29-34` 的 Metal + `--autoplay-policy=no-user-gesture-required`）下按 `stack.md:66` 做 seek 捕获的实际帧精度与耗时 —— 需实测（每帧一次 seek 会显著拖慢渲染，`stack.md:153` 给了耗时估算公式）。
- **未验证**：H 类 `chromakey` 命令在本机 ffmpeg 上的滤镜可用性（`check-env.mjs:17` 只 warn）。
- **许可风险**：自动拉取的第三方素材的授权条款需在新 Skill 层单独裁决；现有两条硬规则会冲突 —— `references/stack.md:138` 明令**"不要热链"**，且 `SKILL.md:31` 把"剪辑已有素材"列为不做。

## 建议下一步

先做一个**最小可验证原型**再谈合并：取一段 CC0 素材 → 用 `ffmpeg` 转成统一尺寸 H.264 → 落 `assets/media/` → 在一个测试页里实现 `await seekVideo(video, t)` + `ctx.drawImage` → 用 `render.mjs --still 0.5,2` 验证帧内容正确 → 再用 `--determinism`（`render.mjs:253-288`）验证 seek 路径的确定性。**这条路径一旦成立，S4/S5/S6 就是全部工作量；若不成立（seek 太慢或不可靠），则退回 `formats.md:76` 的图片序列方案**，代价是失去任意时间点裁剪的灵活性。
