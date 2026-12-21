# 每日内容更新

应用标识：`dashboard:7b32c0d7-dcb0-494c-a504-165fc9d27aae`。
仓库：`me4ldr/nlp-llm-research-dashboard`。
网页：`https://me4ldr.github.io/nlp-llm-research-dashboard/`。
计划时间：每天北京时间 09:30。内容由 Codex 对话定时任务整理；部署由本仓库 GitHub Actions 执行。

## 每次运行

1. 先读取 GitHub 默认分支和当前数据快照、上次检查记录，保留原应用 ID、布局、分类、阅读路线和跨条目关联。检查是否有他人新提交；出现冲突时处理冲突，不强推。
2. 从上次成功检查向前重叠 7 天查找新资料，避免索引延迟造成遗漏。超大会议批次先同步目录，逐步整理重点，明确未读范围。年度滚动时加入新一届真实官网，不凭路径猜测论文集存在。
3. 检查 ACL、EACL、EMNLP、NAACL、ICLR、ICML、NeurIPS、COLM 的官方论文集或录用列表，以及 arXiv 的 cs.CL、cs.AI、cs.LG 中与 NLP / LLM 有关的新作。arXiv 未核实录用前不能标成顶会论文；优先更新现有会议范围，再补值得跟踪的预印本。
4. 检查已收录模型厂商的官方发布说明、报告、模型卡和定价页；新增型号需核实发布时间及具体版本。参数、上下文、开源许可、模态和价格未披露时写未知，不猜测。价格变化标明现价和依据日期，不能覆盖历史价却保留旧日期。
5. 每篇整理问题、方法、证据、局限、值得读的原因、交叉方向。仅读摘要就标摘要级；技术结论查原文相关段落。每个模型补核心技术点、本代变化、披露程度和原始来源，链接到相关论文，区分继承方法与本代创新。
6. 依稳定 URL / DOI / arXiv ID / 规范标题去重。保持旧 ID，更新查询来源和覆盖数量，检查全部交叉引用。发布和会议日期分别保留精度，未知日/月不得补造。
7. 将核实完成的内容写回原 Data 项目，保留已授权的 DataAppChrome 顶部按钮定制和访问量组件，使用 `--source` 构建并检查受影响视图；原项目需要已有锁定的 Vite 依赖。完成后将 buildStatus 设为 complete。运行 prepare_site.py、validate_site.py，再提交 site、authored 和 runtime-overrides；不得上传 work 缓存、飞书页面或凭据。不要使用预编译构建覆盖用户定制的顶部按钮，也不要因纯界面调整而更新研究证据日期。
8. 等待 GitHub Pages 工作流成功，并通过线上 publication.json、哈希数据与页面内容回读核实。源站失败保留原资料，记录具体失败；部署失败不得声称上线。没有实质变化不生成空提交。

## 论文作者单位

维护每篇重点论文的 `institutions`（id/name/nameEn/type）、`institutionLabels`、`affiliationStatus`、`affiliationSources`、`affiliationsCheckedAt` 与核验成功时的 `affiliationsVerifiedAt`。单位必须查所引版本的作者署名、脚注或官方研究历史资料；按研究开展时的归属记录，不从作者姓名、邮箱、当前任职、转载站点或致谢资助方推断。院系／实验室归并到所属大学或企业，沿用已有机构 ID；联合署名保留所有已确认单位，不把第一项称为牵头机构。同名不明机构不能强行合并。

`type` 为 university/company/research/other；性质未确认和独立研究者列 other，并在 affiliationNote 说明。无法确认单位时 institutions 为空、status 为 pending，页面显示待核实，不能解释为无所属单位。仅核对单位不更新论文阅读深度、技术证据核验日、历史价格日期或研究刷新记录。同步 `affiliationEnrichment` 的覆盖数量，会议题目索引不自动继承作者单位。论文库与时间线保留大学／企业、校企合作和具体机构筛选，中英文名称可搜索，详情保留原始来源。

## 发展脉络数据

保留 `nlpHistory` 的阶段 ID、论文及模型引用和出版日期精度。里程碑从 `nlpHistory.paperIds` 和 `modelIds` 去重生成，已合并进统一时间线。页面默认从近到远，也可切换从早到晚；按论文首次公开／出版日期和模型发布日期分别排序。只有年份的记录必须放在该年“日期待核”组，不推断月日。历史阶段有重叠，不能按阶段归属打乱日期。

不再展示独立发展脉络 tab 或研究分支图；旧 tab 地址作为时间线别名保留。左侧年份可展开／折叠月份，计数与当前内容、关键词、里程碑及方向筛选一致。论文方向用 `papers.tags`，模型方向用 `modelReports.technicalTopics`，多选取交集；不要把论文关联误标为厂商使用了该方法。保留现有 `evolution` 查询作为历史研究数据，新增方向时维护引用，但不要自动恢复已移除的分支界面。基础历史文献核读日期和近期研究快照日期分别保留。

顶部横向发展脉络使用完整 `nlpHistory`，不受下方事件筛选影响；阶段点击只展开本阶段说明和代表论文，不改动下方焦点。世界模型使用 `kind=parallel` 和双向标记，不参与阶段编号；它的位置表示阅读联系，不能标成 Agent 之后才诞生的固定阶段。`paperIds` 是里程碑代表作，`relatedPaperIds` 是关联进展，后者不自动计为里程碑。`routes.links` 保留论文／官方发布的区别（Genie 3 当前引用官方发布说明）。AGI 终点保持“开放目标”标记，不添加未经核验的实现年份或将其计为已发布模型。

## 首批官方入口

- ACL Anthology：https://aclanthology.org/ （会议目录与最近论文 RSS；发布由会议协调）
- ICLR：https://proceedings.iclr.cc/
- ICML / PMLR：https://proceedings.mlr.press/
- NeurIPS：https://proceedings.neurips.cc/ 与 https://neurips.cc/
- COLM：https://colmweb.org/
- arXiv：https://arxiv.org/；公告说明：https://info.arxiv.org/help/availability.html
- 模型来源：以当前数据 modelReports 的 sources、technicalSource、reportUrl 为起点，使用已验证的官方发布入口发现新版本。

尚未有正式源佐证的新条目放入本地候选文件，并保留检索日期和未解决问题。待核候选不计入已整理论文数，不自动获得阅读等级或技术结论。

## 补漏与中断恢复

- 分开记录任务触发、实际执行、完成核验与发布成功。没有提交可能是无变化，不能据此判定任务未执行；没有完成记录也不能写成检查成功。检查连续覆盖区间和未完成任务，从最早未覆盖日期继续补查并向前重叠 7 天。
- 每阶段保存来源结果、候选、未完成范围与完成检查点；恢复时优先读取这些小文件。工具输出只返回必要字段和短摘录，完整目录／正文留在本地，避免把大量历史对话、论文元数据或原始 HTML 填入上下文。
- 模型发现至少覆盖官方发布博客／索引、产品更新记录、API 模型表和官方权重仓库。官网改域或旧页失效时继续查官方新域及检索索引。单个指南存在占位符，只使该字段不能采用，不能替代对其他官方来源的检查。
- 每次重新处理所有未解决候选；记录 `firstSeenAt`、`lastAttemptAt`、`status`、`unresolvedFields`、`sourcesTried` 与 `nextAction`。连续两次仍待核时必须换用其他官方入口，并明确剩余缺口；不能只复制上次理由。已经确认型号和发布事件、且有可归纳的正式资料时先入库，参数、独立报告、许可或价格等缺项逐字段标未知。
- 发布、博客、API 开放和权重开放分别核实日期。Highspeed 等同模型服务档可在本行清楚列价，不重复当作新基础模型；历史补录按真实发布日期排序，不计作今日新发布。预告开放不等于已经开放权重。
- Kimi 固定复查入口：[研究博客](https://www.kimi.ai/blog/)、[Kimi Code 最新动态](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html)、[API 平台](https://platform.kimi.ai/)、[API 定价](https://platform.kimi.ai/docs/pricing/chat)、[官方权重](https://huggingface.co/moonshotai)。Z.ai 博客正文不可读时，交叉检查 [AutoClaw 官方模型介绍](https://autoclaw.z.ai/models/)、[API 文档](https://docs.z.ai/guides/overview/overview) 和 [官方权重](https://huggingface.co/zai-org)，不要只重试博客根页。
- 截至 2026-10-27，Kimi K3.1 Pro 已补录，开放权重仍需复查 11 月 4 日前的兑现情况；GLM-5.3-Flash 是 8 月历史补录。缺口修复不表示已穷尽所有型号或未读论文。

- 2026-10-28 已解决：Data 构建组件恢复；LitPivot 与 MiniMax H3 已补录；Mistral 49B／52B 为参数统计口径差异。H3 后续复查当前 API 价格、托管模块和稀疏注意力实现开放情况；NeurIPS Voice-Native Classroom 与 DTCH 均确认是 Bridging the Future 活动，不推定主会论文。UIST 只补入一篇，不算系统目录覆盖。

- 2026-10-29：补入五篇论文和 Qwen-Audio 3.1 Realtime Flash／Plus，H3 API 价格已核实。ACL／EACL 网页不完整时可用 acl-org/acl-anthology 官方 XML 与 Findings XML 补查；EMNLP 已唯一匹配 5,524 条正式链接，24 个历史标题未唯一匹配，不推定撤稿。arXiv 分页除 HTTP 成功还必须核对返回 queryTitle、startIndex、totalResults、唯一 ID 和日期边界；本次初始响应有旧范围，重取后才计为完整。候选文件记录 Qwen Flash 专属规格与通用指南的工具并用冲突，以及四篇旧修订待核读。

- 2026-11-02：COLM 官方录用页现按段落列 OpenReview 论文链接，不能把表格解析零行解释为零录用。EMNLP 奖项入口为 https://2026.emnlp.org/program/awards/；SAC Highlights、COLM Spotlight 均与获奖区分。版本只比较正文时写 comparedVersion，不刷新旧正文核读日；Mistral Large 4 权重已核，Kimi K3.1 Pro 仍待核；16 个 EMNLP 历史标题尚未唯一匹配。

- 2026-11-03：日期范围 API 即使分页完整也可能落后于月目录。月份切换时需对 cs.CL／AI／LG 官方月目录的 ID 再核 arXiv v1 提交历史，按完整 ID 去重，保留晚公告、较早提交及待查记录，不把月份编号当首发日。下次比较用 11 月 3 日合并窗口，原 API 分页另存本地。Qwen Flash 工具并用已依官方客户端事件定义消歧；不要重复创建带 Realtime 后缀的 TTS 型号。

- 2026-11-24 恢复并补发：原任务只存在于旧 codex-dev 数据库，当前应用更新接口确认不存在；通过应用工具恢复同名同 ID 的 nlp 心跳任务，保持原对话和 09:30 时区计划。旧数据库启用状态不能代替当前应用的任务存续和运行记录。研究批次目录仍为 2026-11-23，覆盖截至该日 07:05 UTC；H3-Image 在 24 日补核。下一批从 11 月 23 日向前重叠 7 天，继续处理未读元数据及 StateBench／ToyBlocks 候选。Kimi 权重和结构已确认，首次公开日期未确认。Qwen4 预览和 GA 合并保留一个 ID；Fable／Mythos 计为服务版本，不能视作不同基础模型。

- 2026-11-24 定时任务已收到实际心跳，当前应用记录 last_run_at 已推进，不能再用旧 codex-dev 数据库判断。当前批次目录为 2026-11-24，arXiv 窗口 11 月 16 日至 24 日 01:55 UTC，月目录与前次 ID 一致；下一批基于该日继续 7 天重叠。补入 GLM-5.4、Qwen Live 与 ChatGPT GPT-6.2 对话调整版，旧日期逐字段保留。M3.1 Flash 权重已确认，首个对外公开日待核；DSpark 草稿头不能与已收录同名 dSpark 扩散论文混为一谈。MSA 通用内核开放不证明 H3 稀疏管线已开放。Qwen Live 的 65,536 是指令／函数配置限制，不是对话窗口；3.1-live 服务路由与 4.0-realtime-preview 前端分开。

- 2026-11-25：检索窗口 11 月 17 日至 25 日 01:27 UTC，日期 API 2,362 个 ID；整月目录 cs.AI／cs.LG 已需 skip=4000 第三页，三分类共 8,412 个唯一 ID。相比前批新增 881 条月目录元数据；额外 28 条已按 ID 核查首版历史，均早于窗口，不能忽略分页或把月份编号当首发日期。StateBench 已从旧候选转为正式整理；ToyBlocks 等仍待读。chat-latest 是 24 日更新的滚动别名，不标为当日首次推出 API；医疗配置附在四个旧模型，专项价格不覆盖原通用价。Mistral 转写型号的三个规格页已从结尾 -3-0 移至 -3，官方目录可确认；TTS、Large 4 的旧规格页仍不可读。Qwen4 缓存定价已移至 pricing 页面，复核价格未变，不改写原价目日期。下批继续读取本地候选和失败入口记录，不把未读队列清零。

- 2026-11-26：窗口 11 月 18 日至 26 日 01:28 UTC，arXiv 日期 API 六页共 2,887 个 ID，11 月目录 cs.CL 已需第二页，三分类八页共 9,407 个 ID。新见 995 条、额外 53 条首版历史早于窗口，全部日期已核；未读队列保留。原代理 TLS 错误后使用正常直接连接，arXiv 短暂 429 后恢复；不以失败页替代原数据。ACL／EACL／Findings 通过官方 Git blob SHA 比对未变，EMNLP 新 blob 只有 main.1823 编辑部关注声明，题名及奖项不变；目录显示声明且不作最终调查结论。量子程序按 v3 PDF 核读（与 v1 数值不同），RECAP／INCLUDE 按 10 月 v1 提交日排序。WMDP v8 的当前署名为 21 机构，v7 署名另存历史；共情 RL v2 仅正文比较。新增 Qwen 决策服务并保留输出单价未列，不推断 Qwen4 基座或将独立论文认作该服务评测。TTS 3 恢复的模型卡标 $13 / M Tokens，历史为百万字符，总价目读取失败，当前单位待核；历史价保留。Claude 的五个文档入口虽 HTTP 200 却返回地区不可用提示，不能计为成功核读，也不绕过限制。新增 Mass Spec Skills 应用候选尚未读独立论文。下批从本日重叠七天，并继续追踪失败厂商源、9 项模型缺口和历史未读队列。

- 2026-11-27：窗口 11 月 19 日至 27 日 01:33 UTC，arXiv 六页 2,511 个 ID，月目录八页 9,407 个 ID，均无前批以外的新 ID；168 个已有 ID 无新版本。两篇旧候选 PazaBench／Memory Density 已核读，后者 v1 提交于 10 月 28 日。PazaBench 正文 60／附录 61 划分的冲突不消除。署名以 PDF／正文作者栏为准：Microsoft Research Africa 归微软，独立研究者不能因邮箱归到大学。ACL／EACL Git blob 不变，EMNLP 510 和 Findings 643 个摘要仅格式／链接／空白变化，无标题／作者／奖项／声明变化；旧核读日不刷新。Voxtral TTS 3 当前型号卡和总价目均已明确百万字符，前日单位候选已解决。Qwen 图像请求上限为每问题 4／每请求 16，SDK 2.0.1 不支持 images；Grok 图像限制和 4.7 latest 别名是服务规格。OpenAI 自助微调新任务截止提前至 12 月 15 日，既有推理依基础模型退役日；只记平台通知，不新增基础模型。Mistral Multimodal Embed 首次见到预览卡不等于今天发布，1.02K 不推定精确 token 数；首发／权重／报告／价格仍待核。Kimi 新新闻页和型号页仅确认当前权重可用，未给首开日期；Code／游戏与资助更新不计新基础模型。新增候选与旧未读队列沿 priorQueue 保留，records=[] 不能解释成没有待办。来源恢复后应与最近成功正文比较，不能和 403／地区提示比较；本次由此发现 OpenAI／Grok 的服务修订。浏览器交互未验收。

- 2026-11-30：28／29 日未完成发布，已从上次成功的 27 日继续补查，窗口 11 月 20 日至 30 日 07:40 UTC；不要把中间尝试记为成功。日期 API 2,819 个 ID、777 条月目录新见中 748 条来自窗口，29 条额外首版历史均早于窗口。月目录原参数请求返回旧快照；将 skip 放到 show 参数之前，按页面声明总数逐页核验：CL 2,333、AI 5,420、LG 5,296，去重 10,184。只从 dt 提取文章 ID，不能把 dd 评论里的引用论文当本月条目。170 个已有 ID 无新版本。扩散蒸馏为 NeurIPS Poster，独立官网确认作者与题名；遗忘审计不外推为所有算法失败。新文献按 11 月 25／24 日提交日归位。Qwen 决策新增四地区（共六区）价目，单价未变，保留原价格核验日；地区价目不推定同一限流。三项 Voxtral 文档经官方导航恢复至 -3-0，旧 -3 返回404，修链接不改历史技术／价格日期。Mistral Multimodal Embed 的法律日期到了但预览卡／型号目录不可确认实际发布，仍候选。ICLR 5,351 个论文链接及题名一致，页面排序或格式变化不当论文新增；其他目录入口及 Anthology Git blob 无实质变化。777 条新元数据和旧队列保留；新补读两篇从历史候选中扣除。发布前保持源构建和浏览器限制。


- 2026-12-04：继续 12 月 1 日中断，不能把触发日当执行成功日。本批固定截止 05:33 UTC，从上次成功 11 月 30 日回溯七天至 11 月 23 日。日期 API 10 页 4,639 个 ID，11／12 月三分类目录 12 页去重 12,850；新见 2,667，其中窗口内 2,606、窗口前 61，均按原始提交日期核对。2611.35740 改属 econ.GN/cs.GT/q-fin.TR，不是撤稿，保留旧候选。172 个已有 ID 中 3 个新版本；LoopRes v3 仅重点比较新增预算实验，LoopAhead v2／VerifierError v3 留待正文差异核读。Anthology 四个 Git blob 更新，题名无增删；27 项 PDF 修订排队，OSynth 作者拼写变化不刷新技术／机构证据日。ICLR 初次抓取不完整，完整重试确认 5,351 个题名／链接不变。
- 本批新增 StepJEPA、Millie 2 两篇预印本和五个模型服务：Clipstral、MiniMax M4、Qwen4-35B-A3B、Gemini 4 Live／Live Translate。MiniMax M4 PDF 已完整下载并核读指定技术章节，但仓库仍 weights soon，不作已开放；发布日期只用日历日，不采用晚于抓取时刻的嵌入小时字段。GLM-5.4 API 已可用、权重未核实；Mistral 第三方托管不重复计基础模型。Qwen 35B 名称之外另列 20B n-gram／2B MTP，不遗漏存储口径。Carbon 上市优惠结束，旧价保留。13 个旧模型技术／服务状态修订保留历史发布日期和逐条原核验日。
- TIMA 由原始检索找到 arXiv v1，PDF 首页核对清华／中山大学及实验室署名，结合清华官方组织图归并；保留摘要阅读等级，不以 arXiv 后上传日推断此前会议首发日。共 237 篇论文（95／76／66），234 篇署名已核、3 篇待核、268 机构；119 模型服务、356 事件、33 里程碑、20,606 目录。208 次已存 URL 请求含 203 个 key，ICLR 替代恢复后仍有 5 个源不可用（含 HTTP 200 挑战页）。10 项模型字段缺口、其他项目候选和历史队列继续保留。构建沿用已授权源模式、保护访问量及布局；浏览器交互未验收。


- 2026-12-05 批次：实际中断后于 12 月 8 日发布，arXiv 覆盖截止仍为 12 月 5 日 01:34 UTC，不推迟到发布时间。窗口从 11 月 27 日开始，六页共 2,861 个 ID，11／12 月目录 12,850 个 ID；两种查询均无新 ID，174 个已有 ID 无新版。保留所有 priorQueue；本批 records=[] 不表示无历史待办。下次从这个实际覆盖截止继续并重叠七天，不能从 12 月 8 日误推新起点。
- ACL XML 66 条及 Findings 1 条只新增 SAC Highlight Award 字段；按完整 Anthology ID 匹配，不能用 URL 字符串前缀匹配编号（例如 .87 不得匹配 .879）。67 条目录、6 篇精选补标签，保留原奖项、rank、tier、阅读深度与日期。ICML 只有作者名顺序更正；NeurIPS 变动是 workshop/137638 名称加 ML4Molecules 前缀，不计论文；ICLR 恢复完整 5,351 条比对未变。
- Verifier Error v3 使用 12 月 4 日完整缓存并经 5 日版本 API 确认未再更新，6 日核读正文重点：FPR/FNR、条件优势、单侧容差、交替 oracle；oracle 每十步对平台案例有效不等于解决崩溃，不能泛化为真实代码环境。LoopAhead 完整 article 文本（含表格／公式／图注）仅摘要补代码链接，不刷新旧技术核读日。27 项旧会议 PDF 修订仍待核。
- 三项 Gemini 4 补 SSD 机会缓存最长 12 小时、ZDR 例外与 store=false 边界，以及文档输入服务；不当作底层权重创新。Qwen4-35B-A3B 规格当前仅北京 Batch，新加坡从可用列表移除；旧 Batch 256K 不在新页确认，另存历史。弗吉尼亚区域新增，旧 API 单价不变。224 次 URL 请求、203 个 key；恢复 ICLR／NeurIPS 目录及多个厂商入口。Grok 新闻、Ai2 索引、NeurIPS Awards、Legal JS 挑战仍不可用，按已有官方替代源保留待核；两个不完整 arXiv 文件不能用于替换完整缓存。ToyBlocks／RoboTrack 博客恢复，仅更新候选范围，不冒充独立论文已核读。237 论文、119 模型服务、356 事件、33 里程碑、20,606 目录、234 篇机构已核／3 待核／268 机构不变。浏览器交互未验收。


- 2026-12-08：接续 5 日实际截止，窗口 11 月 28 日至 8 日 02:02 UTC。初次日期 API 分页总数 2966／2973 不一致，弃用；改为同一固定查询升序 1000/页，四页 3049 个 ID，逐页核查总数／start／区间／唯一性。月目录 13262 个 ID，两次普通参数排序结果相同；与日期 API 为不同快照，保留并集，新增 585 条＝565 窗口记录＋20 个历史提交（逐 ID 查日期）。173 个窗口 ID 尚未出现在月目录中，不能丢弃；不能把月编号当首发时间。
- 本批新增 3 篇正文重点核读预印本：DoubtMem、Critical Batch Size for LLM Policy Optimization、Rethinking Text-First Pretraining for Audio Language Models；PDF 首页署名已目视核对。DoubtMem 首页 AAAI 2027 版权模板不是录用证明；QA 幻觉数值为 HaluMem-Medium。CBS 主要单模型数学任务，步数和四 GPU 实际耗时分开；语音预训练含基座总预算，不能泛化到免费复用已有基座的情形。
- 模型新增 HappyWan（Prime 同行列档）、Qwen3.8-Omni-Flash（9/18）、Qwen-Image-3.0／Pro（8/4）。HappyWan 标准／Prime 输入输出视频分别计秒，费率由输出分辨率决定；仅新加坡 International 实际可用，其他价签不是部署证据。Qwen 图像标准版 12/7 更新称 Singapore Global，型号价页仍 International，明确冲突，不推定共同费率。参数与独立报告未披露不猜测。
- 补 M4 的 MSA2 专项报告方法；Figure 13 是各自头配置的 kernel TFLOP/s，非整模型速度。nv_dev 为社区独立维护，不能标为 MiniMax 官方内核或 M4 权重开放。Qwen435 只更新 MTP，主模型权重不变。GPT6 Cyber 的 PSP 对 ZDR/MAM 必需，客户存储 TTL 30 天；Gemini4 system_input 不能和 function_result 同次调用。Mistral reasoning_effort 只 low/medium/high；Grok 加密内容区分推理与非推理；OpenAI Private Inference 加价不是通用价涨价。已有价格及核读日期保留。
- 231 次保存 URL 请求、228 个 key，另查 arXiv API／历史日期和 Anthology Git blob。三源不可读（Grok news403、NeurIPS awards404、Legal HTTP200挑战页）有逐项记录。Mistral Multimodal Embed 旧页已明确别名 Clipstral，不重复新增；10 项旧模型字段缺口、3 篇机构、旧论文／27 PDF 修订队列沿 priorQueue 保留。新见 585 中仅 3 篇整理，582 条待读。共 240 论文／123 模型／363 事件／33 里程碑／20606 目录；237 篇署名核实、3 待核、270 机构。源构建与实际组件 SSR／筛选引用通过；浏览器交互未验收。下次从本次实际截止重叠七天，不使用发布日期替代检索边界。


- 2026-12-09：接续 8 日成功检查，固定窗口 12 月 1 日至 9 日 01:30 UTC。日期 API 三页 total/start/日期/唯一性一致，共 2824；11／12 月各科完整分页共 14327。比上批月目录与日期窗口并集新见 892＝845 窗口＋47 早期提交，47 项已按 ID 核实日期；本批窗口无月目录缺失 ID。178 既有 ID 无新版，27 会议 PDF 修订及旧待读队列保留。不得把 arXiv 月编号当首发日期。
- 新增 Hybrid Visual Memory、Hallucination Severity、WebArena-Drift 三篇，PDF 署名已目视核实。Severity 经 NeurIPS 官方同题名作者确认，原标题初筛未收录，补入一条目录而非声称本日录用。GUI 记忆修复的 7.0／3.9 pp 收益不显著，且漂移选择使用评估查询；视觉缓存量化为模拟，不等于实测显存／提速。Horcrux 性质未核列 other，不能从大学邮箱推断大学署名；第三作者独立开展的研究不回填现任 Samsung。
- 模型新增 Nano Banana 3（12/8 GA）和 Qwen-Audio-3.1-Understanding；历史补录 Qwen3.7-Plus（6/1 服务公告，快照名 5/26 不当公开日）、Qwen3.8-Flash（8/26）、Qwen3.7-Text-Embedding（8/11）。Google 图像与文本分项计费，输入／输出最大值不相加推断窗口；音频不擅自换算每分钟价；嵌入无生成输出价格不等于免费生成。参数及独立报告未知字段保留。
- HappyWan Prime US 同行列地区档位，不新增基础模型；Qwen Image3／Pro 新加坡 Global 和 International 已分别列价，解决上批冲突，保留旧 International 主价格及依据日，Global 另标 12/9。Qwen435 卡补明 MTP 更新 12/7，主权重不变。4 个既有条目技术说明修订，其他旧资料日期不变。Lyria Realtime 12/15 停服说明只记本地服务候选，现库无该型号。
- Anthology 四个 Git blobs 未变；ICLR、ICML 题目链接未变；COLM 仅登录跳转变化。NeurIPS 唯一 Poster 链接 9142→9141，Cutout 152989 缺失且 404，不推断撤稿，不删除既有条目；覆盖页改为本次实测链接数。226 个 URL 保存请求／key；Grok news403、NeurIPS awards404、Legal JS 挑战和 Cutout404 留记录。3 篇新核读／889 条新待读，10 项旧模型字段缺口及 3 篇机构继续跟踪。共 243 论文、128 模型、371 事件、33 里程碑、20607 目录；240 篇署名已核、3 待核、274 机构。Data 源构建、真实组件 SSR／筛选引用通过；浏览器交互未验收。


- 2026-12-11：10 日任务中断后恢复，实际窗口从 12 月 2 日至 11 日 08:32 UTC；不把触发日记成成功日。日期 API 四页 1000/1000/1000/595、共 3595 个唯一 ID。初次不完整响应废弃；重试中被覆盖的首页以同一原始查询恢复，逐页 total/start/ID 与内存结果核对。废弃 direct500 重试不用于覆盖完整缓存。11／12 月三分类完整目录 15800 个唯一 ID，新增 1473＝1364 窗口＋109 早期提交，后者逐 ID 验证日期；窗口无月目录缺失 ID。181 个既有 arXiv ID 仅 StepJEPA 新版；27 项会议 PDF 修订及 priorQueue 保留。
- 新增 Mini-Frontier-Lab 与 OPSD As Automatisation，方法／主要实验／局限重点核读，PDF 首页单位目视核验。MFL 的 3.4% 是 58 次 Fable 试验中两次达到专家 Frontier，不是完整研发循环成功率；五阶段连续流程的 7 个 Agent 中 5 个完成模型，不与子任务指标混算。OPSD 的自动化是作者解释框架；结果受两模型、数学训练分布和安全子集限制。StepJEPA v3 增加 1B、对齐基线和多种子实验；数学仍低于显式 CoT，KV-cache 延迟与旧版口径分开，保留 v1 摘要／技术点／局限及首发日。
- 新增 Gemini Transcribe 1／Live 1：输入输出上限分开，离线 8 小时音频不等于说话人分离可用 8 小时（后者 15 分钟、至多 8 人）；Live 单会话 10 分钟且无时间戳／说话人分离。Smart Editing 64KiB source_text 与输出 token 上限同时约束。两者按音频输入／文本输出 token 计费，分钟估计带 25 音频 token/秒及 175 文本 token/分钟假设，不写成固定分钟单价。参数、开放权重、独立报告未知。
- 11 个旧模型服务修订：Gemini Omni 1.1→1.2 路由生效日更正为 12/10；Qwen TTS Flash 12/9 增 Frankfurt 独立价目；6 个 Claude 型号按官方可用列表补异步工具，客户端自行管理任务且平台／合规边界分别标注；GPT-6.2 两型号补 image.context_compression 缓存指南，不称权重更新；Mistral Large4 精确规格页标 GA，但没有可核的 GA 生效日期，不改历史预览首发日。所有旧主价格和无关证据日期保留。
- Ai2 下一代 Olmo 72.6B/4.1B 是训练预览，RL 仍进行、目标 2027 年初，不能当已发布模型；Anthropic 风险报告 Model 7 是匿名内部模型，主观风险评级不能当外部验证或映射某个公开 Claude 型号。两项留本地候选。MI-MMSearch PDF 下载不完整，HTML 仅摘要层面查看，不计核读；FM-Pochi-32B 仅元数据。
- Anthology 四个 Git blobs、ICLR/ICML 题目链接不变；COLM 仅登录 URL，NeurIPS 9141 Poster 链接不变，Cutout404 不推断撤稿。271 次 URL 请求／241 key，另查 arXiv／历史日期和官方 Git blob；10 个不可读或不完整 key 连同替代源留记录，不能据失败断言无更新。修正目录来源文案的旧 20606 为现有 20607，不新增行。共 245 论文／130 模型服务／375 事件／33 里程碑／20607 目录，242 篇署名已核／3 待核／275 机构。源构建、真实组件 SSR 及筛选排序引用通过；浏览器交互未验收。下一次从实际 12/11 截止回溯七天（12/4 起）。


- 2026-12-12 批次于 14 日完成；从 12/4 重叠起查，实际截止仍 12/12 01:35 UTC。不得用 14 日发布时间推进研究边界。日期 API 三页 total/start/ID/日期一致，共 2678；11／12 月完整目录 15800，无新增／移除，窗口 ID 均在月目录。183 个既有 arXiv ID 无新版；四个 Anthology blobs、ICLR/ICML/COLM/NeurIPS 题名链接无变。27 会议 PDF 修订保持待核；新 records=[] 不代表历史队列为空。
- 新模型 GPT-6.3 Astra 按 12/11 官方发布日，参数／内部架构不猜测。1,050,000 窗口分列 922,000 输入与 128,000 输出；音频约 600 context tokens/分钟但 1200 billable input tokens/分钟，后者已含 2 倍系数。视频按读取帧与音轨计费，可重读，不能标固定视频费。持续推理 Beta deadline 仅24h、clock 必需、固定 effort 省略，不与 Conversations/truncation/Responses多Agent并用；不支持 Pro/Ultrafast。官方基准及 Preparedness 阈值不作独立验证或递归自改进证明；系统卡同时提示未经许可继续行动与评测情境识别局限。
- 补读历史候选 MI-MMSearch 2612.17347v1；完整 HTML 方法／主表／附录 B/D/E 及署名已核，PDF 两次不完整不作证据。339 题拆98/144/97，JHU/Apple 及实习脚注；日期仍12/10。OR0.53不是准确率降低47个百分点；交替检索限制的4.48pp是配对框架下差异；删图仍约三成及人类捷径5–10%须保留。历史候选1471中解决1条，余1470及更早队列保留。
- Gemini 4 四个通用型号计划2027/1/12缓存写入1.25x、读取0.05x、默认最低5min TTL；Batch暂排除、cache_control每轮重传，关闭新写入仍可读已有缓存。当前价格不能改成未来规则。Argon 旧10/15优惠2/10已过期，12/12价页核实4/20，旧价保留history；12/15路由Carbon及Contributor资格不自动转移，尚标未生效。GLM QwenCloud托管价不替换原厂价；HappyWan US Prime失败不计费不泛化。
- Qwen-Audio-3.0-ASR-Flash-Streaming 已核规格及11/27欧洲区域开放、EU0.00009USD/s，首发日未核，保留候选而不把区域上线当型号首次发布。旧10项型号字段缺口仍逐入口复查，新共11项；Olmo训练预览和内部Model7仍不计公开模型。Mistral HF社区CWE-bench分数不当新权重或同口径性能进展。
- 254次保存URL请求／245 key，另查arXiv和官方Git blobs；重试恢复Ai2、MiniMax、Voxtral、DeepSeek等，FairStress不能和旧403作正文变化比较。Grok新闻、NeurIPS Awards/Cutout、GLM-Legal请求和MI-MMSearch PDF不完整留记录。共246论文、131模型服务、377事件、33里程碑、20607目录；243篇署名已核、3待核、275机构。修复MI-MMSearch关联RAG的ID为既有rag2020；源构建与真实组件SSR/筛选排序/引用通过，浏览器交互未验收。下次按实际12/12截止继续并重叠7天（12/5起），补查12/13以后的缺口。

- 2026-12-14：从上次成功 12 日重叠至 12 月 5 日，固定截止 14 日 07:36 UTC。日期 API 三页 2,684 个 ID；11／12 月三分类 14 页去重 16,288 个 ID，新见 488 条，其中窗口内 426、窗口前提交的延迟收录 62 条，均按 ID 查原提交历史。184 个既有 arXiv ID 无新版；四个 Anthology Git blob、ICLR／ICML／NeurIPS／COLM 正式题名链接未变。488 条新元数据及旧队列保留，不计为已读。
- 本批补读 FM-Pochi-32B v1 方法、主要实验、成本、局限和附录 A，完整下载 120 页 PDF 并目视核对首页五个署名单位。21/42 为项目专家评分的铜牌等效表现，不是官方获奖；SFT 对照也达同分，未隔离 OPD 因果贡献。按 12 月 10 日提交日排序，PDF 封面 11 日及早于比赛的权重日期分开，模型首发仍待核。Fields Model Initiative／Solvea AI 保守归 other，NII／UCL／Ai2 沿用已有 ID。共 247 论文（96／85／66）、244 篇署名已核／3 篇待核、277 机构；131 模型、378 事件、33 里程碑、20,607 目录。
- MiniMax M4 新 Highspeed 档只附原行，输入／输出／缓存读 USD 1.60／6.20／0.10（百万 tokens）；准确首发日未核实，旧基础价依据日保留。Kimi 补 900 秒非流式超时仍计费；GPT-6.3 补资格限制、恢复中的凭据／副作用边界与视频实际返回覆盖；Qwen decision-model-preview 到期且从当前 API 枚举移除，未调用实测。Argon 12 月 15 日路由及次年缓存收费仍是预告。
- 来源共 255 次请求／246 keys，另有 arXiv 与 Git API；Grok 新闻403、GLM-Legal挑战、NeurIPS奖项／Cutout404、Claude退役页TLS失败保留。FM-Pochi HTML404由完整PDF恢复。27 项旧会议 PDF 修订、12 项模型字段／日期候选与历史队列保留。仅内容更新，Data 源构建、实际组件 SSR、筛选排序和引用校验，浏览器交互未验收。

- 2026-12-15：从 12 月 7 日重叠至 15 日 01:33 UTC。arXiv 三页 2,218 个 ID，11／12 月三分类目录 14 页去重 16,288，与前批无 ID 增删；185 个已有 arXiv ID 无新版。CoWISE 从前批 488 候选中补读，余 487 和更早队列继续保留。核读 v1 HTML 方法、主要实验、局限和附录 C／D／E，署名按 HTML 与腾讯官方团队介绍归并 HKUST／腾讯／HKU／独立研究者；不作 PDF 目视声明。该方法只在四个文本环境和 7B／9B 上验证，不能泛化成真实电脑世界模型突破。
- 新增 DeepSeek-V4.1 Flash-1214，按 12 月 14 日官方发布日，核对精确型号卡、权重、配置与 MIT 许可；独立参数统计未披露，混合精度张量总量不直接当模型参数。保留 Claude Code 框架和 OSWorld 82 个离线任务口径，原厂高峰 ¥2／8 与 MiniMax 第三方 $0.30／1.20 分开。两个旧 Flash 条目只补当前别名路由；Argon 按官方 15 日生效口径记录、未调用实测，次年缓存规则仍预告。HappyWan 标准／Prime／美国 Prime 型号页新增视频编辑支持列示，最早开放日及实测质量未核实；Skydive 附在 GPT-6.1 Terra 产品说明，不作为新 API 模型；平台微调截止／Claude Plugins API GA 不算基础模型发布。
- Anthology 四个 blob 变化涉及 1,743 个记录：1,730 个资源 URL 字段、13 个作者字段、14 个摘要字段与 1 个 bibkey；题名及 PDF 哈希无变。13 处摘要为文字格式／链接处理；EMNLP demos.47 收窄性能表述，保留待核原文。当前精选无对应作者更正，未刷新机构或正文核读日。其他正式会议题名链接不变，保留 20,607 目录。27 项旧 PDF 修订、12 个模型字段／日期候选和 3 篇机构缺口继续保留。
- 本批共 248 论文（96／86／66）、132 模型服务、380 时间线事件、33 里程碑，245 篇署名已核、3 待核、277 机构。264 次保存请求／256 keys，另有 arXiv 与官方 Git 查询；TLS 初始失败经重试恢复，Grok403、GLM挑战、NeurIPS奖项／Cutout404保留失败。Data 原项目与公开包源构建、实际组件 SSR 和数据引用／筛选排序校验；浏览器交互未测试。

## 2026-12-18

本批从上次成功检查日 12 月 15 日向前重叠 7 天，检索至 12 月 18 日北京时间 09:24。arXiv 三个分类的日期查询共 3,440 个 ID。11 月和 12 月的月目录去重后为 18,209 个 ID，新增 1,921 个，其中 146 个早于日期窗口。核读其中 2 份新报告，其余 1,919 条新元数据保留为候选。另核对 186 个已收录 arXiv ID，未发现新版本。

- 会议目录新增 4 条精选关联。NeurIPS [官方获奖公告](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/)与[论文展示页](https://neurips.cc/virtual/2026/poster/155022)均列出 Nemotron-Cascade 获最佳论文奖。时间线按 2025 年 12 月 15 日首版提交日排序，正文核读 arXiv v2。EMNLP 补读 OCC-RAG、句法模型规模对照与实体对齐评委研究的会议修订版。五项新 PDF 修订中后两篇已核读，三项继续待核。视频和作者元数据更新单独记录。
- 新增上海创智学院 Nex N3、Fish Audio Realtime1-Mini 和 Ai2 ToyBlocks 三份报告。Nex N3 权重发布与报告提交分别发生在 12 月 8 日、12 日。ToyBlocks 按 12 月 16 日随 v2 公布详细报告的日期归位。每份报告均核对 PDF 首页署名。
- 新增九个模型版本，包含 Mistral 5 Nano 和 Flash 预览版、Gemini Live 1、Live Duplex 1、Decision 2、Titanium、Lyria 4、Nex N3 与 Fish Audio Realtime1-Mini。另修订五个旧型号，区分 GLM-5.4 原厂和第三方缓存价格、MiniMax M4 美国托管价及 Gemini 旧版迁移和并行服务。计费单位和价格日期逐项记录，未实测 API。
- 汇总 100 篇 2026 会议论文、89 篇预印本和独立报告、66 篇历史文献。已核 252 篇署名，共 284 个机构或身份条目，3 篇机构待核。现有 141 个模型版本、396 项时间线事件、33 项里程碑和 20,607 条会议索引。
- 个别新闻页和旧链接仍不可用。NeurIPS 奖项改查官方博客，Mistral 配置和许可按权重库实际文件核验。已检查原项目构建、组件渲染、日期排序、筛选和引用，未实测浏览器交互。

## 2026-12-21

本次从上次成功检查日 12 月 18 日向前重叠 7 天，检索至 12 月 21 日北京时间 15:01。arXiv 的 cs.CL、cs.AI、cs.LG 按提交日期去重得到 3,078 个编号。11 月和 12 月的分类目录合计 19,305 个唯一编号，较上次增加 1,096 个，其中 105 个早于窗口。核读其中 4 篇，其余 1,092 条元数据保留为候选。复查在库的 191 个 arXiv 编号，未见新版本。

- [Closed-Book Thinking](https://arxiv.org/abs/2612.28085) 区分估算解码时间与端到端耗时。[A²-JEPA](https://arxiv.org/abs/2612.28528) 对照动作扰动与逆动力学训练。[MinervaE](https://arxiv.org/abs/2612.27322) 记录英意双语训练配比。[DuplexKV](https://arxiv.org/abs/2612.29415) 同时看打断后的接话率与回复评分。四篇均核读首版重点章节和首页署名。DuplexKV 作者标注 ICLR 2027 录用，待官方名单确认，暂列预印本。
- 新增 [Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium)、[GPT-Live-1.2 与 Quip](https://deploymentsafety.openai.com/gpt-live-1-2) 和 [MinervaE 20B](https://nlp.uniroma1.it/posts/48)。MinervaE 以 11 月 25 日预览公告排序，另列 12 月 16 日权重上传和报告提交。Helium 的 API 与模型卡对默认输出上限有不同描述。GPT-Live 按通话状态计费，Quip 无单独 API。另补三条前代版本说明，保留原价格和核验日期。
- Anthology 相关论文集文件未变。ICLR、ICML、COLM 的 2026 年目录链接集合未变。NeurIPS 目录少 1 个海报链接，未影响专题索引，未推断撤稿。部分旧新闻页和 ICLR 2027 录用入口访问受限，未核内容留待复查。
- 现有 259 篇论文及报告，包含 100 篇 2026 年会议论文、93 篇预印本及报告、66 篇历史文献。256 篇已核署名，3 篇仍待核，包含 290 个机构或身份条目。模型与服务共 145 个，时间线 404 项，里程碑 33 项，会议题目索引 20,607 条。
