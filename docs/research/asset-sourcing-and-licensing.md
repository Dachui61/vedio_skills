# 调研报告：视频素材源与授权矩阵

> 调研日期：2026-12-02。方法：所有许可结论均来自实际抓取的官方页面。Pexels / Pixabay / Unsplash / Mixkit 部分页面有 Cloudflare 或 Anubis 反爬，改用 `r.jina.ai` 文本代理读取原站内容。未抓到的条款一律标注「未验证」。

## A. 可编程视频素材来源

| 来源 | 有 API | 免费额度 | 商用允许 | 需署名 | 可自动化下载 |
|---|---|---|---|---|---|
| **Pixabay** | 有（`GET pixabay.com/api/videos/`，含 duration、4 档分辨率 URL） | 100 req/60s；结果缓存 24h | 允许 | 许可不要求；API 条款要求展示来源 | 可，但「系统化批量下载」被 ToS 禁止 |
| **Coverr** | 有（OpenAPI，`api.coverr.co`；搜索、筛选、取签名 mp4 URL） | 免费 | 允许（广告、品牌项目） | 下载不要求；免费 API 应用例外 | 可（限 API 用量） |
| **Wikimedia Commons** | 有（MediaWiki API，`filemime:video/webm` 命中 260,446 个文件） | 全免费 | 逐文件判定 | 逐文件 `AttributionRequired` 字段 | 可 |
| **Internet Archive** | 有（advancedsearch / metadata / download） | 全免费 | 逐条目判定 | 逐条目 | 可 |
| **Pexels** | 有 | 免费，但**新 key 申请已暂停** | 允许 | 许可不要求；API 条款要求署名以免费提额 | 可，须走 API 官方路径 |
| **Mixkit** | 无公开 API，仅 HTML | 免费 | 分许可：Free 允许商用；Restricted 仅个人非商用 | Free 不要求 | **禁止脚本批量下载** |
| **Giphy** | 有（GIF/Sticker/Clips） | beta 免费 | **ToS 仅限个人非商用** | 需展示创作者名 | **ToS 禁止爬虫** |
| **Videvo / Mazwai** | 无 | — | 已并入 Freepik→Magnific | — | 受 Magnific 条款约束 |
| **Unsplash** | 只有照片/插画 API，**无视频产品** | — | — | — | — |
| **YouTube / Vimeo** | 有 API，但**不是素材来源** | — | — | — | **明确禁止下载用于发布** |

### 关键条款原文

**Pixabay** 许可摘要：「Use Content without having to attribute the author」「Modify or adapt Content into new works」；禁止「sell or distribute Content on a Standalone basis」。ToS 第 8 条：「Data mining, extraction, scraping and the use of programs or robots for automatic data collection… is strictly prohibited」「Bulk, large-scale or systematic copying of Content is strictly prohibited unless explicit permission has been granted by us.」

**Coverr**（2026-11-04 更新）：「No AI Training」——不得用于训练/微调/蒸馏模型；不得用于构建竞品素材库；「Attribution: Not required for anything you download from Coverr, on any plan… Free API apps are the exception」；「We require releases for content uploaded to Coverr, but we can't guarantee that every use is covered.」→ **model release 不随素材转移**。

**Pexels** 许可页：「All photos and videos on Pexels are free to use. Attribution is not required.」禁止：原样转售、暗示人物/品牌代言、在其他素材平台再分发、用于商标。API 页 FAQ：「New API key issuance is currently paused and cannot be requested.」→ **不应作为唯一或首发依赖**。

**Mixkit** ToS 第 9 条：「use scripts or bots to mass download Items」被禁止；第 13 条要求自行判断第三方商标/肖像许可。

**Giphy** ToS 第 5 条：除公有领域或已获许可内容外，只允许「solely for personal and non-commercial purposes」；第 6 条禁止任何自动爬取。Clips 是「GIF with Sound」，属娱乐反应素材，不是 B-roll 库。

**YouTube** ToS：「1. access, reproduce, download, distribute… any part of the Service or any Content except: (a) as expressly authorized by the Service; or (b) with prior written permission」「3. access the Service using any automated means… except… with YouTube's prior written permission」「9. use the Service to view or listen to Content other than for personal, non-commercial use」。**Vimeo** §5.4 同义。

**Commons / IA**：两者都把许可下沉到每个文件/条目。Commons API 的 `extmetadata` 直接给出 `LicenseShortName`、`AttributionRequired`、`LicenseUrl`、`Restrictions`。IA 开发者门户：「The Internet Archive does not assert any new copyright or other proprietary rights over any of the material in its database.」→ **IA 只存不担保权利**，by-nc-* / by-nd 类许可大量存在。

## B. 现有开源 skill 已提供什么

- **`browser-use/video-use`（MIT）**：**有 yt-dlp 路径**。README 写「brew install yt-dlp # optional, for downloading online sources」；`SKILL.md` 目录布局含 `downloads/ ← yt-dlp outputs」。但仓库树显示 helpers 只有转写/打包/渲染/调色/时间线视图，**没有素材检索或下载脚本**，yt-dlp 是纯人工调用。**通读 README 与 SKILL.md 未发现任何关于下载素材版权/许可的说明** —— 这是明确的空白，可作为新 skill 的差异化点。
- **`digitalsamba/agent-video-toolkit`（MIT）**：**无 stock footage 抓取能力**。走自建开源模型路线（FLUX.2 / Qwen3-TTS / ACE-Step，跑在自建 GPU）。声音素材用 **Openverse/Freesound**（`sfx_search.py`，只取 `cc0,by`），并强制留下 `.attribution.txt` 署名文件。README 的「Gather assets」= 录屏 + 人工放入外部视频。→ **提供"生成"和"本地库"，不是"在线检索+许可校验"**。
- **`kajisho5/ffmpeg-skill`（MIT）**：纯媒体操作，41+ 工具，无 sourcing。但**已具备合成底座**：`background.py --transparent`（ProRes 4444 透明画布）、`overlay`（--place）、字幕/成片/QC。→ **合成层无需重造，缺的是"素材层"**。

## C. 技术现实：把外部视频贴到 AI 生成视频上

### FFmpeg 官方滤镜

- `chromakey` — YUV 色度键控，参数 `color / similarity / blend / yuv`；`blend` 越高半透明越多。
- `colorkey` — RGB 键控，「operating on 8-bit RGB format frames by setting the alpha component of each pixel… to 0」。
- `overlay` — 「Overlay one video on top of another」，双输入一输出，图层叠加通用原语；另有 `chromakey_cuda`、`colorkey_opencl`、`overlay_cuda` 硬件变体。
- 典型管线：`[broll]chromakey=0x00FF00:0.3:0.1[ov];[ai][ov]overlay=…`，配 `despill` 去溢色。

### AI 视频生成器的 alpha / 绿幕现状

- **Adobe Firefly Video：唯一官方支持真 alpha 的商用生成器**。Advanced settings → Transparent background，下载 ZIP 含**前景视频 + 独立 alpha 视频**两支（默认 24fps / 5 秒）；首尾帧须为已带透明度的 PNG。
- **Wan-Alpha（WeChatCV，MIT）**：开源直接输出 RGBA 视频，CVPR 2026 Highlight；有官方 ComfyUI 集成。基座 Wan2.1-T2V-14B 为 Apache-2.0。
- **Runway**：提供 ProRes（含 4444）与 PNG sequence 作为「editorial/VFX/compositing」格式，但**官方未声明输出含 alpha**；可行路径是 Aleph 把画面改成纯色绿幕再 key。
- **Kling / Veo / Sora / Luma / Pika**：截至 2026-11 厂商文档均**无 alpha 输出**；提示词写 "transparent background" 不会给 MP4 加 alpha 通道，最多是画一块可键的纯色底。**Sora 尤其不可依赖**：web/app 已于 2026-04-26 停用，API 于 2026-09-24 关停。

### 视频抠像（matting）OSS 现状

- **Robust Video Matting**（ByteDance，**代码 GPL-3.0**）：递归网络带时序记忆，4K 76FPS / HD 104FPS；`convert_video()` 直接输出 `output_alpha` 与 `output_foreground`，是首选「真·视频 matting」方案。
- **rembg**（danielgatis，**MIT**）：本质图像抠图，但 `rembg b` 支持从 stdin 读 RGB24 帧流，可逐帧抠。**关键坑**：README 明说「Model weights carry their own licenses, independent of rembg's MIT license」——默认模型 `bria-rmbg` 用 BRIA 许可，商用需付费协议。
- **BiRefNet**（ZhengPeng7，**MIT**）：高分辨率二分图像分割，rembg 的 `birefnet-general/portrait/dis` 即其权重。
- **ComfyUI** 生态已有成片级视频抠像/合成工作流。

### 结论：2026 年的三档降级

① Firefly / Wan-Alpha 直接拿 alpha；
② 让模型出纯色绿幕 + ffmpeg `chromakey` + `despill`；
③ 用 RVM / rembg 对生成视频做时序抠像再 `overlay`。第③档需要 GPU 与 GPL/MIT 许可评估。

## D. 法律风险实况

1. **许可兼容性**：只有「允许商用 + 无需署名（或署名可自动化写入）」的许可才能直接进变现视频。**NC（非商业）与 ND（禁改）许可与"可发布的商业视频"直接冲突** —— Commons 与 IA 中这类比例不低，必须在**下载前**过滤。
2. **署名义务**：Commons（CC-BY / CC-BY-SA）、IA（按条目）、Mixkit Restricted、Magnific 免费档、Giphy 均需署名。**BY-SA 的传染性**：若素材以 BY-SA 进入合成作品，合成整体可能被要求同许可发布。
3. **模型生成 ≠ 真人素材**：AI 生成视频没有肖像权问题，但混入**真人出镜的 stock footage** 时，Coverr 明说不转交 model release，Pexels 禁"暗示代言"，Pixabay 禁含可识别人物的不道德用法。→ **商业投放必须做"无人脸/无商标"筛选**。
4. **音乐是最常见陷阱**：Giphy Clips 自带声音、Pixabay 自带音乐、平台曲库授权仅限本平台。版权投诉与 Content ID 命中通常由**音频**触发而非画面。
5. **"公平使用"不适用于 stock B-roll**：素材与成片是替代关系而非评论关系，不具 transformative 用途。实务判例可参照汉中市南郑区人民法院《致网络媒体运营者的版权风险提示》（2026-02）：使用自称"免费商用"图站的 3 张图被判侵权，法院明确「"免费网站"声明并不等同于作品本身已进入公有领域或经过权利人合法许可」，且使用方负有「追溯至真正的权利人并取得有效授权」的审慎义务。（http://sxnzfy.sxfywcourt.gov.cn/article/detail/2026/02/id/9199270.shtml）
6. **平台规则**：
   - **抖音**：《抖音电商创作者管理总则》4.3「创作者需确保自己所上传发布的内容均为原创或经过权利人授权，不得直接盗用其他创作者作品或未经授权…」；《短视频创作者管理规范》禁止「批量制作低质视频，通过搬运视频素材进行低成本拼凑」；生活服务《AIGC 创作规范》要求发布 AIGC 内容**主动声明**，且「未经合法、明确、可追溯的授权，不得使用他人肖像、声音、作品等进行换脸、仿声、改编等 AIGC 创作」。
   - **B 站**：《哔哩哔哩协议汇总》含《创作公约》《侵权申诉指引》《针对站内低创内容处理规则的公告》——**具体条文未逐字抓取**。
   - **YouTube**：ToS 禁下载与商业化使用；二次风险是 Content ID 索赔（claim ≠ strike）。保留每条素材的许可凭证以申诉。

## 推荐组合

1. **Pixabay API 作为主源** —— 唯一同时满足「真实视频 API + 明确允许商用修改 + 无需署名 + 稳定 4 档分辨率 URL + duration 字段（便于按时长匹配分镜）」的免费源。约束：按 API 文档做 24 小时结果缓存、单 key 100 req/60s、只取少量需要的片段（避开「系统化批量下载」红线）、UI 显示 "Videos from Pixabay"。
2. **Coverr API 作为补充/主源备选** —— 有真正 OpenAPI 与搜索/筛选，许可同样允许商用免署名；额外收益是禁止用于训练 AI 模型。约束：签名下载 URL 15 分钟过期且计入下载配额；素材以竖版/背景片为主。
3. **Wikimedia Commons API（严格白名单）作为公有领域/CC0 补位** —— `filemime:video/webm` + `extmetadata` 强制过滤 `AttributionRequired=false` 且 `LicenseUrl` 属 PD/CC0（NASA 科学影像、历史素材），权利最干净。

**不作为首发依赖**：Pexels（新 API key 申请暂停）、Mixkit（禁脚本批量下载）、Videvo/Mazwai（已并入 Magnific）、Giphy（ToS 非商用 + 禁爬）、Unsplash（无视频）。

## 禁止 / 风险清单

- ❌ 从 YouTube / Vimeo 抓取素材用于发布（ToS 明文禁止）。
- ❌ 把 Giphy GIF/Clips 当 B-roll 素材库（仅个人非商用 + 禁爬 + 署名 + SDK 品牌要求）。
- ❌ 用 Mixkit 做脚本化批量下载（ToS 第 9 条）；Restricted 许可素材进商业片。
- ❌ 引入 NC / ND 许可素材，以及未取得 model release 的真人出镜素材用于品牌投放。
- ❌ 未记录逐条许可凭证就自动发布 —— 被 claim 时无申诉依据。
- ❌ 把 Coverr/Pixabay 素材用作 AI 训练集（Coverr 明令禁止）。
- ⚠️ 合成链路若用 RVM，注意其 **GPL-3.0** 与 GPL 构建的 FFmpeg（libx264 等）对分发的影响；若用 rembg，注意默认 `bria-rmbg` 权重的 **BRIA 商用付费**要求。

## 未验证 / 不确定

- Mixkit 各具体许可全文（Free vs Restricted 逐条差异）未取到原文 —— 许可详情页为 JS 动态渲染，猜测路径 404。
- Giphy「Giphy API Terms」独立文档未抓到（仅确认存在并被主 ToS 引用）。
- Bilibili《创作公约》原文未逐字抓取。
- Adobe Firefly 透明背景页与「Runway 2026-11-13 matte 输出」为检索快照/二手来源。
- SAM 2 等视频分割模型未做一手核实，未列入推荐。

## 建议下一步

新 skill 的最小可行形态应为：**「许可感知的素材检索层」** —— 统一适配 Pixabay + Coverr + Commons(PD/CC0) 三个 API，输出统一结构 `{file, source_url, license, attribution_required, commercial_ok, duration, width, height}` 并落一份可审计的 credits 清单；然后复用 `ffmpeg-skill` 的 `overlay`/透明画布做合成，用 `chromakey`+`despill` 或 RVM/rembg 兜底抠像。落地前建议单独跑一次「许可过滤回归测试」，把 NC/ND、无许可字段、以及真人/商标画面全部拒掉。
