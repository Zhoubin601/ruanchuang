# 来源笔记（2026-12-17）

内部资料在基线 c6eefe34c64979f0e597e69898566174b0d60cc6 核对；外部资料当日查询。以下是写作证据索引，不是已经完成的系统实验。正式引文按实际使用核对书目信息，匿名报告不含内部仓库用户名。

|ID|来源|核验结果/适用范围|
|---|---|---|
|I01|raw/规划文档.md|项目构想、三端职责、T1/T2/T3、三类触发、设备与模型候选、风险。原始方案中多项尚未确定。|
|I02|docs/plan.md|六份阶段报告、F01–F08、S01–S03、真实性和目录规则。|
|I03|AGENTS.md|原始资料只读、过程稿与交付分离、来源记录、待确认、正式文件验收。|
|I04–I09|raw/需要完成的文档模板/ 六个 DOCX|已通过 OOXML 提取目录和正文标题核对；未进行视觉版式核对。AI交互模板目录第4、5节在正文缺失。|
|C01|[西北工业大学教务部：第二十届报名通知，2026-11-03](https://jiaowu.nwpu.edu.cn/info/1160/30698.htm)|核实 AI+健康赛题名称；区域赛初赛提交截止2027-01-15 18:00。不是用户学校校赛通知。|
|C02|[大连理工大学软件学院：第二十届参赛通知，2026-10-31](https://ss.dlut.edu.cn/info/1371/35562.htm)|第五、七部分：手机展示基于Android；匿名；区域赛初赛必交计划书，其余材料分阶段；模板可按实际合理调整；六份校赛交付来自团队要求，不能推断全国统一校赛要求。|
|C03|[大赛官网](https://www.swcontest.com.cn/introduce)|页面本次未取得可读正文；提交前由团队复核最新官方通知、赛题详情、评分标准及本校校赛要求。|
|R01|Khasentino J, et al. A personal health large language model for sleep and fitness coaching. Nature Medicine 31, 3394–3403 (2025). [DOI](https://doi.org/10.1038/s41591-025-03888-0)；[PubMed](https://pubmed.ncbi.nlm.nih.gov/40813712/)|已核实题名、期刊、页码、DOI；Nature直接打开失败，搜索摘要及PubMed可查。支持穿戴数据与健康辅导的研究背景，不证明本项目有效。|
|R02|Wu D, Wang H, Yu W, Zhang Y, Chang K-W, Yu D. LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory. ICLR 2025. [会议原文](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html)|核实摘要：长期交互记忆的信息提取、多轮推理、时间推理、知识更新和拒答等能力；启发记忆评测，不直接证明健康记忆方案。|
|R03|A Personalized Exercise Assistant Using Reinforcement Learning: Results From a Large-Scale Mobile Health Randomized-Controlled Trial. JMIR (2026), e91156. [原文](https://www.jmir.org/2026/1/e91156)|核实正文：PEARL根据用户状态选择干预类型和时机，比较自适应和固定策略；仅作为活动提醒相关工作。本项目不宣称采用或复现其强化学习/RCT。作者以原文导出引文为准。|
|R04|Nahum-Shani I, et al. Just-in-Time Adaptive Interventions (JITAIs) in Mobile Health: Key Components and Design Principles for Ongoing Health Behavior Support. Ann Behav Med 52(6), 446–462 (2018). [全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076/)|核实设计框架：决策点、选项、适配变量、决策规则等，适合解释 TH-PCA 的既有研究基础与差异。|
|T01|[Android Developers: Health Connect data types](https://developer.android.com/health-and-fitness/health-connect/data-types)|核实不同数据类型及权限，后台/历史读取需要额外权限；不能证明欢太健康写入或 OPPO Watch 3 兼容。|
|T02|[Android Developers: Health Connect integration codelab](https://developer.android.com/codelabs/health-connect)|核实读取集成与最小权限思路；SDK版本和设备实际能力待验证。|
|P01|[华为运动健康官网](https://consumer.huawei.com/cn/mobileservices/health/)|核实睡眠、心率趋势和会员健康管理/饮食分析等能力；区分会员与设备条件。|
|P02|[华为运动健康健康生活](https://consumer.huawei.com/cn/support/content/zh-cn16104114/)|核实睡眠、运动、情绪、饮食任务。|
|P03|[小米应用商店：小米穿戴](https://m.app.mi.com/details?id=com.xiaomi.wearable)|公开应用介绍确认运动数据与睡眠等健康管理；名称/版本可能较旧，不能直接等同当前所有小米运动健康功能。|
|P04|[Apple Support: Add and log medications](https://support.apple.com/en-us/105064)|核实iPhone/iPad/Apple Watch用药记录、随访提醒；不能声称用药提醒为本项目首创。|
|P05|[Apple Support: Track your medications](https://support.apple.com/en-asia/guide/iphone/iph811670c81/ios)|核实按用户创建的计划提醒、可设置后续提醒；同步有账户/系统条件。|

## 竞品比较底稿（公开证据，非穷尽）
|对象|确认的能力|长期记忆纠错与来源追溯|上下文低打扰综合决策|写作注意|
|---|---|---|---|---|
|华为运动健康|健康数据、健康任务、部分会员饮食分析（P01/P02）|公开资料未确认本项目定义的机制|公开资料未确认本项目定义的机制|不可写无AI或无提醒|
|小米穿戴/运动健康|运动、睡眠等（P03）|未确认|未确认|需核对当前具体App/版本|
|Apple 健康|用药计划、记录、随访提醒（P04/P05）|未确认|未确认|说明Apple生态条件|
|欢太健康|本项目候选数据来源（I01）|未确认|未确认|本次未取得可靠厂商接口/产品能力原文；列为待查，不补猜|
|灵犀守护|穿戴数据+记忆+知识增强+低打扰机制|拟设计T1/T2/T3及确认、撤回|拟设计发送/延迟/跳过与原因|所有能力均为规划，不与竞品实测对比|

## 未补证据
OPPO Wear Engine具体官方文档、Watch 3系统与权限、欢太健康对Health Connect支持、知识库具体权威资料及授权、用户访谈、硬件/模型实测、预算。本轮不阻塞报告：按候选与待验证列示。不要将搜索未命中解释为能力不存在。PPT未在基线仓库见到，不声称已阅读。
