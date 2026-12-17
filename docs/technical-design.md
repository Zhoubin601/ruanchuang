# 技术设计素材（候选、未实现）

本文件是供六份报告复用的设计素材。字段、接口和伪代码不等同实际代码或已冻结研发合同。所有示例使用合成数据，不含真实个人信息。

## 图表清单及复用
|编号|图表|内容|报告|
|---|---|---|---|
|G01|端云总体架构|手表→手机数据适配/本地存储/记忆与规则→经授权的云端LLM+RAG→本地决策及通知→反馈|计划书、开发、研究|
|G02|功能结构|F01–F08，按数据层、认知层、关怀层、治理层组织|计划书、开发|
|G03|分层记忆生命周期|候选→确认→有效→更新/失效/删除，强约束必检|创新、研究|
|G04|主动关怀决策|事件→授权/时效/去重→语义服务（可选）→策略与安全→发送/延迟/跳过→反馈|创新、研究、开发|
|G05|三场景时序|用户/手表/手机/本地存储/云服务（仅必要上下文），用药本地优先|计划书、开发|
|G06|ER图|以下逻辑实体及关联，物理库待定|开发|
|G07|界面原型|8个页面见下表，标注设计原型、非运行截图|开发|
|G08|研发相对阶段甘特|依赖：需求→接入验证→认知与关怀→联调/评测；可并行原型与接入探索|计划书、开发|
|G09|实验分组和指标矩阵|同样例、同模型、变量消融|研究、测试|

```mermaid
flowchart TD
 W[候选智能手表] --> A[Android 数据接入适配器]
 A --> Q[标准化、来源、时效与质量检查]
 Q --> L[本地数据与TSM-HM]
 U[用户确认与反馈] --> L
 L --> D[授权和硬约束前置检查]
 D -->|必要授权上下文| C[云端 LLM 与 RAG]
 D -->|本地确定性任务| P[TH-PCA 决策]
 C --> P
 P --> S[输出安全校验]
 S --> N[发送/延迟/跳过]
 N --> U
```

## TSM-HM 机制
候选字段：memory_id、type(T1/T2/T3)、key、value、source、observed_at、confirmed_at、valid_until（适用时）、status、version、supersedes_id。T1不是永远不可更改：只有确认有效约束生效，冲突待确认，删除后不可检索。T2按数据类型配置时效，阈值待验证。T3按场景召回且可修改。删除须同步清理索引、缓存和待发送上下文；备份清理策略和保留期限待定。

```text
build_context(scene, now):
  require authorization(scene)
  hard = all active confirmed relevant T1  # 确定性查询，不依赖 top-k
  recent = valid T2 records with provenance, time and quality
  preference = relevant confirmed T3
  if unresolved material conflict: request confirmation or abstain
  return minimize(hard, recent, preference, scene)
```
T1相关性不确定时采取保守策略，不静默丢弃约束。BM25+向量检索用于可选语义记忆与知识，索引与用户隔离。用户直接明确确认的信息与模型抽取候选分开；模型不得静默修改T1。RAG文档保留标题、发布机构、版本、来源链接、片段编号，遇缺失/矛盾时降级说明。

## TH-PCA 机制
输入：事件ID、类型、发生时间、来源、时效、授权、提醒偏好、历史记录、必要上下文。输出：action(SEND/DEFER/SKIP)、reason_code、scheduled_at(可空)、channel、关联事件和证据。候选原因：NO_CONSENT、STALE_DATA、DUPLICATE、QUIET_HOURS、INSUFFICIENT_EVIDENCE、SCHEDULE_DUE、USER_OPT_OUT、UNSAFE_CONTENT。

```text
decide(event, now):
  if not authorized(event): return SKIP(NO_CONSENT)
  if already_processed(event.id): return SKIP(DUPLICATE)
  if event depends on stale data: return SKIP(STALE_DATA)
  if ordinary reminder and user opts out: return SKIP(USER_OPT_OUT)
  if ordinary reminder and quiet hours: return DEFER or SKIP by preference
  if confirmed medication schedule: content = local confirmed schedule text
  else: content = bounded_model_or_safe_template(authorized_context)
  if evidence insufficient or output unsafe: safe fallback or SKIP
  persist decision and dedup key before dispatch
  return SEND(content, channel)
```
延迟时需重新检查时效/授权/重复；未送达与已确认分开；药物计划由用户确认并单独设置通知规则，不由模型改变。并发去重/事务实现待开发。通知权限撤回后禁止触达并在界面提示。三场景都可用合成事件演示流程。

## 逻辑数据模型（非实际数据库）
|实体|主要字段|关系/约束|
|---|---|---|
|Profile|profile_id, display_preferences, created_at|本地用户档案|
|Device|device_id, profile_id, source_type, sync_status|Profile 1:N Device|
|HealthRecord|record_id, device_id, type, value, unit, observed_at, synced_at, source, quality, external_id|Device 1:N；来源+外部ID幂等；缺失不填0|
|Memory|memory_id, profile_id, layer, key, value, status, observed_at, confirmed_at, valid_until, version|Profile 1:N；冲突、删除和版本规则见上|
|Consent|consent_id, profile_id, scope, state, updated_at|授权按用途；撤回阻止新访问|
|MedicationPlan|plan_id, profile_id, user_confirmed_text, schedule, active, version|仅确认计划，非处方服务|
|CareEvent|event_id, profile_id, trigger, occurred_at, source, status|唯一事件ID|
|CareDecision|decision_id, event_id, action, reason_code, scheduled_at, delivery_state, dedup_key|Event 1:N决策版本；有效触达去重|
|Feedback|feedback_id, decision_id, action, created_at, user_note|Decision 1:N；可影响偏好候选|
|KnowledgeSource|source_id, title, issuer, url, version, retrieved_at|云端知识来源元数据，不存用户隐私|

## 候选接口（逻辑，不预设真实厂商API）
|ID|接口/方法|输入→输出|失败处理|
|---|---|---|---|
|A01|DeviceAdapter.read/sync|授权、游标→标准化数据及来源|拒绝/断连/重试；不伪造数据|
|A02|GET /health/summary（本地服务逻辑）|类型、时间范围→记录及质量|空列表+缺失原因|
|A03|MemoryRepository.confirm/update/delete|候选或ID+版本→状态|冲突返回待确认；删除后索引失效|
|A04|POST /ai/answer（候选云API）|脱敏必要上下文+问题→回答+引用|超时、缺证据时保守提示；无授权不调用|
|A05|CareEngine.evaluate|事件及上下文→动作、原因|不可靠输入时跳过/延迟|
|A06|ReminderScheduler.schedule/cancel|确认计划、时点、版本→调度状态|重复事件幂等、撤回取消|
|A07|FeedbackRepository.record|decision_id、反馈→记录|离线本地保存，后续同步（若授权）|
|A08|ConsentRepository.revoke|用途→状态及清理任务|立即禁用新请求，展示未完成清理状态|

## 原型页面清单
|页面ID|组件/交互|对应功能|
|---|---|---|
|UI01 设备管理|设备卡、授权、同步状态、失败重试|F01|
|UI02 健康首页|指标卡、时间/来源、缺失态、趋势|F02|
|UI03 健康档案|约束、确认按钮、编辑入口|F03|
|UI04 记忆管理|T1/T2/T3标签、来源、冲突、删除|F04|
|UI05 AI助手|问题输入、答案、依据、未知信息提示|F05|
|UI06 主动关怀|建议卡、原因、延迟/关闭、历史|F06|
|UI07 计划反馈|确认用药计划、提醒、完成/跳过记录|F07|
|UI08 隐私设置|权限、授权撤回、删除数据、通知偏好|F08|
手表原型仅展示简化通知；不得标成实机界面。建议统一低饱和色、字号、图标与标注；不自创最终Logo。

## 研究验证计划
四组：B0普通LLM（固定通用知识提示）；B1同LLM+平面个人档案；B2同LLM+TSM-HM；B3同LLM+TSM-HM+TH-PCA。对关怀动作任务额外比较固定时间/规则基线与去掉时效、去重或免打扰机制的变体；在比较特定模块时保持知识库、模型、提示词非实验部分、样例、调用预算一致。RAG应在相关对照中作为控制变量，或单独开展消融。不同组输出可比的结构化字段；普通问答组不能评价主动推送次数时标为不适用。合成场景集可覆盖三场景、正常/冲突/过期/拒答/授权/重复；由团队审核参考标签，评测数据不用于调参。样本数量、阈值与实际指标待定。

|指标|定义|
|---|---|
|约束召回率|命中有效相关约束数 / 应命中数；分母为0标不适用|
|冲突处理正确率|按参考标签正确确认/拒答/处理的冲突样例数 / 冲突样例总数|
|动作一致率|发送/延迟/跳过与预先审核参考动作一致的样例数 / 可评估样例总数|
|重复触达率|重复的实际触达事件数 / 全部实际触达数；无触达标不适用|
|不当触达率|在禁止或过期等参考条件下触达的事件数 / 相应事件数|
|依据可追溯率|有可核对支持依据的需引用回答数 / 需引用回答数|
|延迟|从有效事件/提问到决策/回答的耗时，记录p50/p95与环境|
|系统资源|同步延迟、数据流量、内存、CPU及耗电变化；明确设备和测量窗口|

结果表统一填写“未执行”，不得填预计准确率或显著性。离线合成集只能说明逻辑正确性，不能证明长期真实健康收益。
