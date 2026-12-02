# 调研报告：AI 视频生成 API 商用接入

> 调研日期：2026-12-02。一手依据：`developer.adobe.com/firefly-services/docs/firefly-api/getting-started/usage-notes/`、`ai.google.dev/gemini-api/docs/video` 与 `/pricing`、`docs.dev.runwayml.com/guides/{models,pricing,professional-outputs}`、`dev.runway.com/learn/commercial-use`、`kling.ai/document-api/pricing/base/video.md`、`github.com/Wan-Video/Wan2.2`、`volcengine.com/docs/82379/1544106`。其余标注为搜索摘要或第三方汇总。

## 四个改变路线判断的发现

1. **Sora 彻底出局** —— OpenAI 官方文档：「The Sora 2 models and Videos API were shut down on September 24, 2026 and are no longer available. No one-to-one replacement API is available.」（Sora App 2026-04-26 关闭）
2. **Veo 的 Gemini API 通道也变了** —— Veo 3.1 三个 preview ID 于 **2026-10-22 在 Gemini API 停服**；Gemini API 现在给视频的是 `gemini-omni-1.2-flash`。Veo GA 只在 Vertex AI / Gemini Enterprise Agent Platform。
3. **Runway Dev API 已是多模型聚合网关** —— 官方模型目录含 Kling 4.0 / Seedance 2.5 / Veo 3.1 / Wan 3.0 / Gen-4.5 / Aleph 2.0 / Gemini Omni，$0.01/credit，单一 SDK 切 20+ 模型。**这是「agent 用一套代码调多模型」最省事的落点**，也直接对冲 Sora 下线与 Veo preview 停服这类变更。
4. **alpha 只有一条路且是 Web 端** —— Adobe Help 记载 Firefly Video 的 Transparent background 下载**前景视频 + alpha 视频**的 ZIP；但 Firefly API 的 usage notes 里**没有 transparent 参数** → **API 透明背景属「未验证」**，生产仍应走绿幕 + ffmpeg chromakey，或自建 Wan-Alpha（MIT，RGBA）。

## A. 程序化 API 与商用条款

| 服务 | 程序化 API | 价格（4–10s 片段，1080p） | 商用条款 | alpha/绿幕 | 关键限制 |
|---|---|---|---|---|---|
| **Adobe Firefly Video** | 有。POST `/v3/videos/generate`（host `firefly-api.adobe.io`，必填 `x-model-version: video1_standard`），202 异步 + `statusUrl` 轮询 | API 单价未公开（计 Operations）；网页端 1080p ≈ 100 credits/秒 | 自有模型输出可商用；**IP 赔偿仅企业版** | **仅 Web 端有**（前景+alpha 双 ZIP，5s/24fps） | 固定 5s，body 无 duration 字段；组织限流 **4 RPM / 9000 RPD**；IMS token 24h |
| **Google Veo** | Vertex AI / Gemini Enterprise Agent Platform（GA）；Gemini API preview 已停 | Veo 3.1 $0.40/s（含音）、$0.20/s（无音）；Fast $0.12/s@1080p；Lite $0.08/s | 付费层不用于改进产品；**Veo 无官方 IP 赔偿** | 无 alpha，仅绿幕 | GA 按量购买受限（Fixed Quota / Provisioned Throughput，未验证） |
| **Gemini Omni Flash 1.2** | 有（`gemini-omni-1.2-flash`），3–15s，原生音频 | 官方价未取到；Runway 转售 1080p = 10 cr/s = $0.10/s | 同上 | 无 alpha | Veo 3.1 的迁移落点 |
| **可灵 Kling（国际）** | 有，Open Platform，异步 create+poll | Kling 4.0：1080p 1.5 units($0.235)/s → 5s ≈ $1.18；2.6/2.5 Turbo $0.07/s | 官方付费协议正文未取得（JS 渲染）→ 未验证 | 无 alpha | 预付 unit 包有效期 180 天、余额不退；失败不计费 |
| **可灵 Kling（国内）** | 有 | 1.5 积分/秒@1080p；旗舰包 ¥3000/3062 积分 → ¥0.98/积分 → 5s ≈ **¥7.35** | 同上（未验证） | 无 | 需企业认证才能申请商用授权（市场文章口径，未验证） |
| **Seedance / 即梦（火山方舟）** | 有，Content Generation API（视频任务创建+查询），AK/SK | Seedance 2.0：**1080p ¥13.56–30.13/条**；2.5 按 token（480p/720p 70 元/百万 tokens） | 企业需开通「商用授权」并加 `commercial_authorized`（**来源为市场文章，非合同文本→未验证**） | 无 alpha | **仅对成功生成的视频计费**，审核失败免费；资源包 7/9 个起售 |
| **Runway Dev API** | 有，且**聚合多厂模型** | $0.01/credit。Gen-4.5 12 cr/s（$0.12/s）；Kling 4 1080p 23.5 cr/s；Seedance 2.5 1080p 68 cr/s（$0.68/s）；Wan3 20 cr/s | 「does not claim ownership of any of your Inputs or Outputs… does not restrict your commercial use」；**IP 赔偿仅 Enterprise**；默认用你的数据训练（Enterprise 除外） | **无 alpha/matte**；ProRes / PNG sequence（+5 cr/s）属编辑格式非透明 | 需展示 "Powered by Runway" |
| **Sora** | **无**，2026-09-24 移除 | — | — | — | 已下线 |
| **自建 Wan2.2** | 权重公开，Apache-2.0；官方称不主张生成内容权利 | 无按次费；4090 约 ¥1.24–1.98/h，单条 ≈ $0.02–0.03 | Apache-2.0，无营收/地域限制 | 无 alpha（Wan-Alpha 才有，MIT） | 5B 需 24GB；A14B 需 80GB |
| **自建 LTX-2.x / HunyuanVideo / CogVideoX** | 均有 | 同上 | **LTX-2.x 社区许可（营收 >$10M 需付费）**；HunyuanVideo 腾讯社区许可（**排除欧盟/英国/韩国**）；CogVideoX-5B 权重需注册 | 无 | VRAM：LTX ~16GB；Hunyuan ~14GB(FP8)；CogVideoX-5B ~24GB |

## B. 中国平台约束（发布者义务）

### 国家层面：《人工智能生成合成内容标识办法》（国信办通字〔2025〕2 号）

2025-03-14 发布、**2025-09-01 施行**，与强制性国标 GB 45438-2025 同步。

- **显式标识**：用户可感知的文字/声音/图形提示
- **隐式标识**：文件元数据中的「内容属性 + 服务提供者名称或编码 + 内容编号」
- **第十条（发布者义务）**：用户发布生成合成内容，**应当主动声明并使用服务提供者提供的标识功能进行标识**；不得恶意删除、篡改、伪造、隐匿标识
- **第九条（对我们有利）**：可向服务方申请**不含显式标识**的文件，服务方在用户协议中明确你的标识义务、留存日志**不少于六个月**后提供
  → 工程含义：**生成端取「干净」文件（留日志），发布端必须自己补显式标识**

### 抖音侧

- 2025-09-01《抖音关于升级 AI 内容标识功能的公告》；**2026-05《抖音内容标识使用规范》**：用平台 AI 特效**或第三方 AI 工具**生成的内容都应添加「内容由 AI 生成」标识；「自主声明」入口前置到**投稿一级页面**；平台会**检测并为疑似 AI 内容补加显式标识**，并为站内所有 AI 内容**同步写入/更新隐式标识**；新增「未进行 AI 标识」投诉分类
- **《抖音生活服务 AIGC 创作规范》**（2026-04-20 生效，2026-11-27 更新、2026-12-04 执行）：强制「内容由 AI 生成」显著标识；严禁虚构商品/门店/服务；**餐饮、住宿、游玩、洗浴按摩、丽人、维修、家政等重点类目，商品内容、场景、服务过程与效果不得使用 AI 生成内容**
- **抖音电商**：AI 内容须明确标识且不得改变商品核心功能/效果/外观/规格/品质；食品类已发治理公告（AI 素材形状/颜色与实物不符可致商品封禁、扣违约金、冻结货款）
- **《直播电商监督管理办法》2026-02-01 施行**：不得利用 AI 编造虚假或引人误解的商业信息、假冒他人商业宣传

**实操清单**：①投稿页勾选 AI 声明；②成片烧录「内容由 AI 生成」角标**贯穿所有 AI 片段**；③不要剥离生成方水印/元数据（第十条禁止）；④商品类不虚构；⑤留存发票、授权链、生成日志。

## C. 成本对照

假设 1080p、5s/条；30s = 6 条、60s = 12 条；**按每条 2 次尝试**（1 次可用）→ 30s 生成 12 条、60s 生成 24 条。汇率 1 USD ≈ 7.1 CNY（**未核实**）。

| 方案 | 30s（含 2 次尝试） | 60s（含 2 次尝试） | 备注 |
|---|---|---|---|
| **Seedance 2.0（1080p）** | **¥163–362** | **¥326–724** | 失败不计费；国内结算、发票、版权链路最顺 |
| Kling 4.0 国际 | ≈ ¥100 | ≈ ¥200 | 预付 unit 包，余额不退 |
| Kling 4.0 国内 | ≈ ¥88 | ≈ ¥176 | ¥0.98/积分（旗舰包折后） |
| Veo 3.1 GA（含音） | ≈ ¥170 | ≈ ¥340 | Google 采购受限 |
| **Runway Gen-4.5** | ≈ ¥51 | ≈ ¥102 | +Prores/PNG 序列 $0.05/s |
| Runway Gemini Omni 1.2 | ≈ ¥43 | ≈ ¥85 | 官方价未验证 |
| Runway Seedance 2.5 | ≈ ¥290 | ≈ ¥580 | 转售溢价，别当主力 |
| Firefly（估算） | ≈ ¥213 | ≈ ¥426 | API 实际价未公开 |
| **自建 Wan2.2 5B** | ≈ **¥1.2** + 首次环境 4–8h | ≈ **¥2.4** 边际 | 5B 需 24GB；**A14B 需 80GB** |

**读法**：一次性小批量 → 火山 Seedance（国内）或 Runway Gen-4.5（国际）最划算；**只有当月生成量进入「千条级」或需要私有化/真 alpha 时，自建才摊平**（第三方测算的盈亏平衡点在每月千条量级）。

## 推荐组合

1. **主通道：火山方舟 Seedance**（国内发布、中文文档、按量计费、失败免费、隐式标识由服务方写入）。企业账号务必先开通商用授权并核对输出授权文书。
2. **多模型抽象层 + 备用：Runway Dev API**。把 `generate_clip(provider, model, prompt, dur, res)` 作为唯一内部函数，provider/model ID 放配置；Runway 一把 key 覆盖 Kling 4.0 / Seedance 2.5 / Veo 3.1 / Wan 3.0 / Gen-4.5，直接对冲 Sora 下线与 Veo preview 停服。
3. **批量与 alpha：自建 Wan2.2（Apache-2.0）**，需要真透明时叠加 **Wan-Alpha（MIT，RGBA）**；Wan-Alpha 需多卡，先用 8–24GB 量化成本再决策。
4. **合成方案：不要依赖 Firefly API 出 alpha**。生产路径用 prompt 出纯色绿幕 + `ffmpeg chromakey/despill`。
5. **合规层做成流水线的一环**：生成端申请「无显式标识」版本并落 6 个月日志；合成端烧录「内容由 AI 生成」角标；发布端走抖音投稿页「自主声明」。

## 未验证清单

1. Firefly **API** 是否支持透明背景参数，以及 API 单价。
2. 可灵 API **商用条款**是否强制要求快手企业协议；API 输出水印规则。
3. Veo 3.1 官方计价是「按秒」还是「按视频 1 count」。
4. Gemini Omni Flash 官方价。
5. Seedance 2.5 官方「每条」等价价（官方仅给 token 单价）。
6. 火山 Seedance 是否**必须**开通「商用授权」才可商用。
7. 《抖音内容标识使用规范》(2026-05) 原文 URL 与条款细节。
8. 自建 Wan2.2 单条生成耗时；A14B 实际吞吐。
9. LTX-2 / HunyuanVideo / CogVideoX 许可原文（本次仅取第三方汇总）。
