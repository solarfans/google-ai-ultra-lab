# Google AI Ultra Lab — Current State & Ledger

**最后更新**：2026-12-11 14:00 SGT (MacBook Pro)  
**项目状态**：`DUAL_PRO_TRANSITION_ACTIVE / TURKEY_ULTRA_CANCELLED_20261203 / GCP_FREE_TRIAL_ACTIVE_TO_20270207 / 3_LINE_VPN_LIVE`  
**负责席位**：Antigravity Desktop (MacBook)  
**核心操作总纲**：[**skills/google-ai-ultra/SKILL.md**](./skills/google-ai-ultra/SKILL.md) (v5.2) | [**skills/google-ai-ultra/references/ai_explainer_sop.md**](./skills/google-ai-ultra/references/ai_explainer_sop.md) | [**docs/GCP_CREDIT_LEDGER.md**](./docs/GCP_CREDIT_LEDGER.md)

---

## 0. 2026-11-22 管线固化与磁盘清理基线

- **Global EN AI Explainer 双轨管线固化（`google-ai-ultra` Skill v5.2）**：
  - **Track A（默认 `$0 / 0 CU` 纯动效 UI + WordBoundary 白底字幕 — Ep02 v2 基线）**：`scripts/synth_ep02_v2_en_brian.py`（`en-US-BrianMultilingualNeural` `+1%` + `WordBoundary` 药丸字幕 + 程序化 `pop/whoosh/tick` 音效 + Flow Music `-22 dB`）+ `pipelines/ai_explainer_ep01/pk_talkcraft/remotion/src/ep02_components.tsx`（`Ep02GeminiTasks` `16:9` & `Ep02GeminiTasksVertical` `9:16`）。
  - **Track B（按需 Colab G4 `InfiniteTalk` 真实口型数字人 — Ep01 LipSync 基线）**：`scripts/synth_en_v2_brian.py`（`<58s` Shorts 安全时长 + `anchor_832x480.png`）+ `scripts/run_phase_b_infinitetalk_g4.py` + `scripts/g4_infinitetalk_worker.py`（~`2.92 CU` / ~`18.5m`）+ `MainEN.tsx` / `MainENVertical.tsx`（根级 `<OffthreadVideo>` 零重置口型合成）。
- **《魔兽世界：伊利丹》Ep01 好莱坞暗黑短片基线保留**：
  - 保留已验收 `1080p` 母带 [`Illidan_The_Betrayer_1080p_Clean.mp4`](./pipelines/warcraft_illidan_ep01/Illidan_The_Betrayer_1080p_Clean.mp4) (`62M`) 与 [`Illidan_The_Betrayer_1080p_Subtitled.mp4`](./pipelines/warcraft_illidan_ep01/Illidan_The_Betrayer_1080p_Subtitled.mp4) (`61M`)、分镜 [`STORYBOARD_EP01.md`](./pipelines/warcraft_illidan_ep01/STORYBOARD_EP01.md)、定妆/关键帧 `assets/` 及渲染脚本；工作流已固化于 [`cinema_flow_veo_sop.md`](./skills/google-ai-ultra/references/cinema_flow_veo_sop.md)。
- **废弃实验媒资清理（2026-11-22）**：已清理 `tiktok_shop_sg`、`fern_doc_ep01`、`how_markets_break_*` 渲染/中间图表、`warcraft_illidan_ep01/{master_work,renders}` 及超大重复母带、`ai_explainer_ep01` 对标拆解与试音过程、`short_drama` 历史 `.mp4`（代码与 `json/md` 保留，`.gitignore` 已拦截 `pipelines/short_drama/*.mp4`），以及已退役的 `tools_runtime/{voxcpm2,hyperframes,rea-video}` 与 `~/.cache/huggingface/hub` 中的 `VoxCPM2`（`video-talkcraft` 与 `assets/{digital_twin,music_library}` 完整保留）。

---

## 1. 订阅现状与独立成本池清单（2026-12-11 SGT 核实口径）

### 1.1 当前 Google AI 订阅矩阵（2026-12-03 土区 Ultra 清退后双 Pro 过渡架构）

| 账号 | 区域 / 渠道 | 套餐与实付成本 | 当前状态与有效期 | 关键操作与防呆门禁 |
| :--- | :--- | :--- | :--- | :--- |
| **`wowsengkang@gmail.com`** (**主力 Pro #1**) | 土区 Apple App Store (`Google One` 内购) | **Google AI Pro (5 TB)**<br>`₺219.99/月 × 3 个月`（约 `S$5.57 / ¥28.73 / US$4.30`） | **`ACTIVE` (`2026-12-11` 开通)**<br>实测 AGY Desktop & `agy usage` 全通（`99%` 周 / `98%` 5h） | 使用原土区退回余额支付，目前余额 **`₺325.32`**（够自动续第 2 个月 `2027-01-10`）；设闹钟 **`2027-03-08`** 退订，防 `2027-03-10` 恢复 `₺869.99/月` |
| **`tigerofkey@gmail.com`**（过渡号） | 新加坡 Google Play | **Google AI Pro (5 TB)**<br>学生优惠 `SGD 7.28/月` | **`CANCELLED`（已于 `12-11` 取消续费）**<br>权益有效至 **`2026-12-19`** | 避免 `12-19` 按新加坡正价 `SGD 28.99/月` 自动续费 |
| **`maxli1985939495@gmail.com`**（待激活 Pro #2） | 美区 Web Google Play (`one.google.com/ai-student`) | **Google AI Pro (5 TB) + YouTube Premium**<br>`US$8.99 + $0.72 tax = US$9.71/月`（约 `S$12.45/月`，最长 4 年） | **`QUEUED`（计划 `12-19` 后激活）**<br>SheerID 状态在架、可直拉结账；含 `$10/月` GDP 赠金 | 与 `wowsengkang` 组成**双 Pro 轮转**（合计约 `S$18/月`）；若启用 `My Billing Account 2`（`01F2BB-EDEA1F-BBC18C`，`Paid account`），须先设 `$9` 预算告警防超支 |
| **`maxnever@gmail.com`**（原 Ultra 20x 主号 / GCP 赠金池） | 原土区 Apple ID (`₺2,949.99/月`) | **Google AI Ultra 20x (30 TB)**（已退订） | **`CANCELLED` (`2026-12-03` 全网清退)**<br>Apple 退回 `₺395.30`；Drive `6.8/15 GB` 安全；Flow/Colab G4 暂停 | `antigravity.google/docs/faq` 将 Türkiye 列为 Ultra/部分计划受限区，且低价旧 SKU (`g1.30tb` / `g1.20tb`) 已下架停发；**保持不动，专职托管 GCP 赠金与 3 线 VPN** |

> **2026-12-11 市场调研结论（归档留存）：** 土区 `₺2,949.99`（20x）/`₺1,989.99`（5x）重订通道（`@zhuzouma`、`Dgkncn/g1-acq-plus`）及 `$2.89–$2.98` Android 脚本均已于 12 月初封堵或大面积清退，仅极少数未断订的存量 5x 老号仍可按旧价续费；Google 于 `2026-12-09` 新增 Ultra（5x/20x）直连 7 款第三方 Coding Agent（`Hermes`/`OpenClaw`/`OpenCode` 等）独立月度额度试点至 `2027-01-09`，但因本机 `Hermes v0.23.1` 与 `OpenClaw 2026.11.3` 已稳定走 `cpa-codex-plus` + `$40/月 openai-official`，无需为 30 天试点额外高价重开 Ultra。

### 1.2 独立成本池与算力状态（2026-12-11 口径）

| 权益项目 | 历史基线 / 规则 | 当前实测状态 | 生产定位与边界 |
| :--- | :--- | :--- | :--- |
| **1. AGY / Gemini 4** | Ultra 20x (已退) -> 双 Pro 轮转 | **已就绪 (`wowsengkang` Pro 激活中)** | `Neon` / `Carbon` / `Hydrogen` / `Orchestrator` / `Claude Opus 5.5` / `Sonnet 5.5` 全通；`12-19` 前双号为 `wowsengkang + tigerofkey`，`12-19` 后切 `wowsengkang + maxli` |
| **2. Flow Video / Music** | Pro 含 `1,000` Flow credits/月（Ultra `25,000` 已暂停） | **Pro 档可用（轻度按需）** | 高消耗大片/3D 漫剧批产暂停；日常短视频/动效走本地 `Remotion` + `FFmpeg` (`$0`) |
| **3. GDP Cloud & Free Trial (`maxnever`)** | Free Trial `SGD 384.83` + GDP `SGD 128.28` | **`Available`（`12-03` 核验余 `SGD 476.87`）** | 由 [**`docs/GCP_CREDIT_LEDGER.md`**](./docs/GCP_CREDIT_LEDGER.md) 记账；`Welcome Trial` 有效期至 **`2027-02-07`**（Free Trial 未开 Paid 0 超支风险），继续支撑 3 线 VPN 与 `lyria-002` |
| **4. Colab GPU 算力 (`CU`)** | Ultra `2,000 CU/月` 已暂停 -> Pro `200 CU/月` | **活跃实例 `0` (`0.00 CU/h`)** | 非必要不跑重型云端 GPU；量化/媒体按需再评估增购 CU 或 Ultra 5x (`SGD 139.99/月`) |
| **本地 M3 Pro 算力** | Apple Silicon M3 Pro 36GB | **已部署运行** | 本地零成本执行 `2.35:1` 暗夜 LUT 调色、FFmpeg 混音、`WhisperX` 与母带压制 |

<details>
<summary>历史记录：2026-11-13 ~ 2026-12-02 Ultra 20x 实测五大成本池基线（已归档）</summary>

- Ultra 20x (30 TB) 曾实测持有 `Flow Video 25,050 credits`、`Flow Music 30,000 credits`、`Colab 2,477.54 CU` 及 `$100/月` GDP 赠金，已于 `2026-12-03` 随土区 Ultra 清退终止；期间保留之《伊利丹 Ep01》《楚氏春秋 Ep01–03》《AI Explainer Ep01–02》成片与管线代码全部完好。

</details>

---

## 1.5 好莱坞真人暗黑电影工业流 v5.0 与《魔兽世界：伊利丹》Ep01 通关（2026-11-13 SGT）

- **全量复盘与对标升级**：
  - 彻底复盘并封杀此前 TikTok 硬广拼贴 (`LL-008`/`LL-009`) 与 Silk Road 无脸青色假人纪实片 (`LL-010`) 的“图省事”顽疾；
  - 深度拆解 YouTube 百万级标杆（`Avaren` 92.5万播放《阿尔萨斯》、《Pop Lab AI》27.6万播放、《逆风北伐》36.4万播放）及 GitHub 2026-11 前五高星工具（`Toonflow-app ★21.5k`、`huobao-drama ★17.3k`、`ViMax ★12.9k`、`shuohao-skills ★6.5k`、`drama-skills ★4.1k`），沉淀完整报告 [**`docs/research/HOLLYWOOD_AI_CINEMA_BENCHMARKS_TOOLS_AND_SOP_2026-11-12.md`**](./docs/research/HOLLYWOOD_AI_CINEMA_BENCHMARKS_TOOLS_AND_SOP_2026-11-12.md)。
- **首部好莱坞真人暗黑电影级短片交付（`pipelines/warcraft_illidan_ep01/`）**：
  - 剧目：**《ILLIDAN: THE PRICE OF SACRIFICE / 背叛者的献祭：费伍德雨夜吞噬古尔丹之颅与兄弟放逐》**（`1080p`, `2.35:1` 宽银幕, `42.10s`, 8 镜正反打快切 + 原生英语口型咬字 + 暴雨邪能物理音效 + `Lyria-002` D 小调大提琴/铜管战鼓双段交响配乐）；
  - 定妆三视图、7 张关键帧母片与分镜单已归档于 [`pipelines/warcraft_illidan_ep01/STORYBOARD_EP01.md`](./pipelines/warcraft_illidan_ep01/STORYBOARD_EP01.md)；消费赠金 `USD $18.52` (`SGD 23.76`) 已精确记入 [`docs/GCP_CREDIT_LEDGER.md`](./docs/GCP_CREDIT_LEDGER.md) (`TX-20261112-002`)。
- **通道 A（`flow.google.com`）持久化打通**：
  - Antigravity 内置浏览器已完成 Google AI Ultra 账号一次性登录并保存会话，核验余额 **`25,050` Flow Credits** 及最新旗舰模型 **`Omni 1.2 Flash`** 就绪；后续剧集默认 100% 走通道 A（`$0` 赠金消耗）。

---

## 2. 《楚氏春秋》3D 国漫生产进度与 v4.5 工业化管线（2026-11-10 SGT）

- **已交付成片基线**：
  - **第 1 集《北赵楚氏》(`50.66s`)**：已完成 5 镜 3D 国漫动态渲染、Shot 03 单镜手术刀修复与去 `【角色名】` 纯台词字幕压制（[`ChuShiChunQiu_Ep01_BeizhaoChushi_Master_v2.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep01_BeizhaoChushi_Master_v2.mp4) / [`Subtitled_Audit.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep01_BeizhaoChushi_Subtitled_Audit.mp4)）。
  - **第 2 集 v2《转世重生》(`60.75s`，6 镜全重制精修版)**：
    - 彻底解决 v1 的 6 项缺陷：移除空姐站座位旁拿电话广播的常识错误、全面替换为 `edge-tts` Neural 音色种子（消除 `say`/`asetrate` 鬼叫失真）、落地 **“闭嘴演眼神 + 28 岁成年男声混响内心独白（OS）”** 与 **“画外航空带通滤波广播（PA）”**、100% 还原原著第二章核心名场面（王秀荷磕头滴血认母、吴安然逃亡平原郡回味豆花店两指按铜钱入木桌毛遂自荐、楚府偏厅暗施十成大搜魂手反助楚铮贯通任督二脉）；
    - 单次 Colab G4 会话耗时 `25.46 min`、消耗 `4.08 CU` 完成 6 镜渲染；成片已交付至 [`ChuShiChunQiu_Ep02_ZhuanshiChongsheng_Master_v2.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep02_ZhuanshiChongsheng_Master_v2.mp4) 与 [`ChuShiChunQiu_Ep02_ZhuanshiChongsheng_Subtitled_Audit.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep02_ZhuanshiChongsheng_Subtitled_Audit.mp4)。
  - **第 3 集《颠倒乾坤》(`60.77s`，原著第三章 6 镜完整出片)**：
    - 100% 还原原著第三章《颠倒乾坤》全部 6 幕核心剧情与草蛇灰线：
      1. `Shot 01`：吴安然并指御气将大赵云山绿茶凝成碧绿水龙盘旋飞舞诱徒，楚铮惊喜答应拜师学武；
      2. `Shot 02`：后院阳光草坪抚白猫“雪玉”，楚铮闭嘴按胸口与体内残留的小楚铮灵魂共鸣立誓（`single_inner_monologue_os`，28 岁成年男声混响 OS）；
      3. `Shot 03`：楚铮苦脸撒娇拒喝苦药开口唤娘，母亲王秀荷手中青花药碗摔碎在地、喜极而泣紧抱小五儿；
      4. `Shot 04`：书房内楚铮高声向父亲楚名棠请安，楚名棠狂喜抱儿转圈大笑并定下择日行拜师大礼；
      5. `Shot 05`：暮色回廊下，靖北侯派驻楚府的高总管（新增设定卡 `manju_char_gaoshiying_sheet_1344x768.png` 与 `zh-CN-YunyangNeural` 低音种子）向王秀荷密报吴安然乃魔门血影宗主“魔秀士”，王秀荷神秘微笑道“那可真是巧了”并嘱咐瞒着楚名棠；
      6. `Shot 06`：点题高潮《颠倒乾坤》——书房读繁体《论语》《史记》，王秀荷温柔讲述“后汉太宗刘禅雄才大略，五年一统天下”，楚铮闭嘴石化瞪圆双眼（成年灵魂抓狂 OS：“扶不起的阿斗竟一统天下？！这历史简直颠倒乾坤！”）。
    - 单次 Colab G4 会话耗时 `25.60 min`、仅消耗 **`3.57 CU` (`0.595 CU/镜`)** 完成 6 镜渲染并自动销毁实例；6 道门禁（含 Gate 6 `--post-render` 成片声学门禁）全绿通过，交付 [`ChuShiChunQiu_Ep03_DiandaoQiankun_Master_v2.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep03_DiandaoQiankun_Master_v2.mp4) (`46.44 MB`) 与 [`ChuShiChunQiu_Ep03_DiandaoQiankun_Subtitled_Audit.mp4`](./pipelines/short_drama/ChuShiChunQiu_Ep03_DiandaoQiankun_Subtitled_Audit.mp4) (`42.38 MB`)。
- **v4.5 管线合并升级（吸收 2026-11-10 Ultra & Creator Strategy 研究成果）**：
  1. **6 道 Pre-Flight + Post-Render 自动化门禁（[`scripts/manju_qa_gate.py`](./scripts/manju_qa_gate.py) v4.5）**：在渲染前 5 道门禁基础上，新增 **Gate 6 (`--post-render`)**，对每个实际渲染出的 MP4 执行 `ffprobe` 流完整性核验与对白时间窗 PCM 声学能量（`dBFS > -36 dBFS`）核查，杜绝空轨、截断与假通过。
  2. **SHA-256 指纹校验断点续跑（[`scripts/manju_compiler.py`](./scripts/manju_compiler.py) v3.2）**：不再仅凭 `status == "completed"` 盲目跳过；必须同时满足 `output_mp4` 存在有效且 `input_fingerprint`（覆盖首帧图像哈希、台词、模式、角色）完全一致才跳过，并预留 `model_backend`（`h3_comfyui` / `flow_veo_3_1_lite` / `flow_omni_1_2`）混合路由字段。
  3. **经验教训与防呆台账**：全量归档于 [`pipelines/short_drama/LESSONS_LEARNED.md`](./pipelines/short_drama/LESSONS_LEARNED.md)（`LL-001` 至 `LL-007`）。

---

## 3. 下一步行动计划（Phase 4：第 4 集《上京风云》推进 + 1–3 集合集长片包装）

1. **第 3 集《颠倒乾坤》视听验收与第 4 集《上京风云》筹备**：推进原著第四章《上京风云》（北赵国都上京皇宫御书房赵王与琳贵妃楚琳夜谈、楚铮正式拜师吴安然习练魔门筑基功法与《颠倒乾坤》）。
2. **双画幅与长短结合发行包装**：保留 `16:9 Clean Master` 与独立分轨，导出 `9:16` 竖屏安全区版；应对 YouTube `2027-02-01` YPP 新门槛（8,000 长视频观看小时或 2,000 万 Shorts/90 天），将已完成的第 1–3 集（开篇平原本纪三部曲）合成为长视频合集。

---

## 4. Google Cloud Billing 与 Ultra 开发者赠金（2026-11-08 SGT）

**BOTH_CREDITS_ACTIVE / BILLING_VERIFIED — Owner screenshot-backed Google Cloud Billing Credits ledger (2026-11-08 SGT).** 仅记录订阅权益，不修改 AGY 算力/内容生产工作流。

- Google Cloud **Free Trial** 已激活，Billing UI 账户名为 `My Billing Account`，项目存在；Cloud Billing → Credits 核实 **SGD 384.83** 试用赠金（对应标准 **US$300**，是币种换算，**不是 US$385**）、**90 天**、到期日 **2027-02-07**，当时用量为 0。免费试用界面显示 `Upgrade`，Owner 未提供已升级 Paid 的证据；记录为 **Free Trial**。
- Google Builders Hub `Benefits` → **November '26 / US$100 monthly Gen AI & Cloud credits**，已选择 `My Billing Account`，勾选 `Always use this billing account` 并点击 `Apply`。之后 Benefits 卡片显示本地换算 **SGD 128.28**、`Remaining balance: $128.28` 和 `Google Cloud Billing` 入口；按截图判断 **2026-11 月度福利已应用于所选账单账户**。随后 Billing → Credits 显示该项独立 Credit 为 `Google Developer Program premium benefit - CREDIT_TYPE_MONTHLY`，状态 **Available**、剩余 **100%**、原值与剩余值均 **SGD 128.28**，入账已核实。截图亦显示 `EXPIRING ON: NOV 8, 2027`，但尚不能据此推断各月赠金的独立到期方式。
- **两类 Credits 不要混同：** Google Cloud Billing → Credits 逐项核实：`Free Trial` **SGD 384.83**，Available / 100%；`Google Developer Program premium benefit - CREDIT_TYPE_MONTHLY` **SGD 128.28**，Available / 100%。**合计 SGD 513.11 可用账面 Credit**（两笔独立入账，并非现金余额）。适用产品、抵扣顺序及 Free Trial 状态下具体消费限制仍待验证。
- **待验证：** 两笔 Credit 的服务适用范围、AI Studio Gemini API / Vertex AI / Agent Platform 等具体抵扣条件；未来月份是否自动 Apply、是否需要人工领取、月度 Credit 的实际到期时间及抵扣顺序。不得把勾选默认 Billing Account 解释为已验证自动每月领款。
- **操作边界：** 未申请 Paid Upgrade、未启动 GPU VM/收费资源、未改动付款账户、密钥或部署。既有 Google AI Ultra Apple 订阅与 Colab CU 额度独立于 Cloud Billing 赠金。
- **证据来源：** Owner 2026-11-08 当前对话的 Google Cloud Free Trial Overview、Builders Hub Benefits Apply 前/后，以及最新 **Google Cloud Billing → Credits / All credits** 截图；本记录不包含账户号码、付款资料或个人地址。

---

## 5. Google Cloud 双机接力私人 VPN 基础设施（2026-11-08 SGT）

**DEPLOYED / CONNECTIVITY_VERIFIED / US_IP_VERIFIED / TW_IP_VERIFIED / GUARDRAILS_ACTIVE**

- **目标与架构**：针对中国大陆差旅场景，在项目 `project-665ac784-237e-4a71-ad0` 下完成「台湾入口跳板 (`asia-east1-b`) ➡️ Google 内部跨洋骨干网 (`VPC`) ➡️ 美西原生出口 (`us-west1-b`)」双机接力部署，并同时提供台湾本地直连备用线路。完整技术与运维文档见 [**docs/gcp_dual_node_vpn.md**](./docs/gcp_dual_node_vpn.md)。
- **资源清单**：
  - 入口机：`node-tw-entry-01`（`asia-east1-b`, `e2-micro`, Debian 12, 10GB `pd-standard`, 静态公网 IP `35.194.245.4` / `ip-node-tw-01`, 内网 `10.140.0.2`）
  - 落地机：`node-us-exit-01`（`us-west1-b`, `e2-micro`, Debian 12, 10GB `pd-standard`, 美西公网出口 IP `35.247.83.37`）
  - 防火墙：`fw-allow-proxy-in`（放行 `proxy-entry` 的 `8443/2053` 端口）、`fw-allow-internal-xray`（放行 `10.128.0.0/9` 内部 `10808` 端口）
- **协议与安全护栏**：
  - 采用 `Xray-core v26.1.23`，外部协议 `VLESS + XTLS-RPRX-Vision + REALITY`（SNI `www.apple.com:443`）；
  - 已启用 `250GB/月` 流量自动熔断锁（`traffic_guard.sh` + `/etc/cron.d/xray-traffic-guard`）及 `play.googleapis.com` 遥测域名黑洞拦截；
  - 固定月租约 US$7.6/月（美西 `e2-micro` 命中 Free Tier，台湾 `e2-micro` 由 Cloud Credits 抵扣），未升级 Paid Billing，无现金超支风险。
- **端到端实测结果**：
  - **🇺🇸 美西专线 (`35.194.245.4:8443`)**：实测出口 IP `35.247.83.37` (`The Dalles, Oregon, US`)，MacBook 与 iPhone Hiddify 均连接验证通过；
  - **🇹🇼 台湾直连 (`35.194.245.4:2053`)**：实测出口 IP `35.194.245.4` (`Taipei, Taiwan, TW`)，MacBook 与 iPhone Hiddify 均连接验证通过；
  - 敏感凭据（UUID、REALITY 私钥/公钥、ShortId、完整 `vless://` 链接）严格隔离于本地，未写入 GitHub 仓库。

---

## 6. 全球 3 线高可用 VPN 矩阵与 `node-us-pro-01` 退役归档（2026-11-25 SGT）

**GLOBAL_3_LINE_MATRIX_ACTIVE / PRO_US_NODE_RETIRED_AND_BILLING_DISABLED ($0.00)**

- **Google AI Pro 节点退役清理（`2026-11-25 SGT`）**：
  - 原备用节点 `node-us-pro-01`（`136.86.239.13:8443`，`maxli1985939495-org` / `My Billing Account 2`）于 `11-14` 达到 `35.21 GiB` 触发 `traffic_guard.sh` 自动停服止血；`11-25` 因该账号 1 年学生版 Google AI Pro 优惠被取消，已完成 **删除 VM 及系统盘 ➔ 确认 0 残留静态 IP ➔ 核验 11 月实付 `$0.00` (`$5.23` 全额由赠金抵扣) ➔ 对 `myproject-514202` 执行 Disable billing** 全套销毁闭环。
- **现行全球 3 线高可用 VPN 矩阵（MacBook Hiddify `5.9.15` 已同步重配 `First proxy` + `VPN/TUN` + `Strict route`）**：
  1. **🇺🇸 `GCP-美西专线` (Google AI Ultra)**：`35.194.245.4:8443`（台湾跳板 ➡️ 谷歌跨洋内网 ➡️ 美西原生出口 `35.247.83.37`，`250GB/月` 锁；仅作美区 AI 临时切换，勿长期开全局 TUN）
  2. **🇹🇼 `GCP-台湾直连` (Google AI Ultra)**：`35.194.245.4:2053`（台湾台北直连出口 `35.194.245.4`，共享 `250GB/月` 锁；已入 OKX 白名单，大陆/澳门差旅主力 TUN）
  3. **🇸🇬 `VPN_ZZ` 新加坡专线 (Tencent Cloud Lighthouse)**：`43.134.74.51:443`（`sing-box 1.14.0` VLESS+REALITY，5 个独立客户端身份，`1TB/月` 流量包）

`hermes_surface_impact=NO_HERMES_IMPACT`; `project_ui_impact=NO_UI_IMPACT`。
