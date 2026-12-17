# AI Film Studio V0.65 — 动作动力学与动作摄影增量规范

状态：CANDIDATE / 未合并 / 未实测。基线：现有 V0.6 与已部署参考图、宿主门禁。本文是共享规则补丁，不是完整 Skill 安装包，也不替换八角色。面向虚构影视动画及无接触数字预演，不用于现实搏击训练。

## 1. 总原则

先定义剧情动作节拍及角色状态，再设计双方完整表演、环境响应、摄影和预剪辑。每次有意施加作用的动作必须具有可解释的准备、执行、接触或未接触结果、余势及恢复；受力方必须有与画面因果相符的反馈。不是每个动作都要显式蓄力、后退、慢动作或特写。快速动作可以省略可见准备，但不能产生不明原因的位移或状态跳变。反馈幅度按角色、动作意图、环境、支撑及世界观决定，不按性别机械分档。

## 2. 动作事件与状态契约

使用宿主已有 scene/shot/actor/event ID 和坐标协议；下列字段为新增 sidecar 建议，不改变原 schema：

- event_id, scene_id, actor_ids, narrative_purpose, emotion_before/after, physics_profile (grounded/stylized/supernatural), exception_reason
- world_time_range, phase_windows: anticipation, execution, apparent_contact, follow_through, recovery；允许标记不适用、不可见或跨镜延续，并解释原因
- contact_result (apparent_contact/miss/blocked/none), affected_object_or_actor, visible_contact_region, intensity_class (light/medium/heavy/fictional), reaction_type, reaction_onset, settle_state
- start_state/end_state: actor position, orientation, pose, support/contact state, movement direction, balance, held props, persistent discomfort/mobility/fatigue, environment state
- camera_coverage, focus_subject, continuity_anchor, shot_reference_paths, evidence_refs, review_status
- 时间分别保存世界时间、素材时间和剪辑时间。重复展示同一动作必须共享 event_id 并标记时间重叠，不能把重复剪辑当第二次作用。真实接触不是数字预演要求；屏幕接触是视觉叙事事件。

## 3. 表演及受力规则

- 准备：意图、姿态或视线提供可读线索，幅度服从情境；执行：速度节奏与动作目标一致；结束：有制动、余势和稳定状态，或明确进入下一个动作。
- 接触与未接触必须区分。没有因果证据不能凭空出现后退、物体破损或撞击声；明确的超自然作用需先有世界观约定。
- 受力反馈检查局部反应、身体平衡及恢复过程。示例：故事写左脚受击后失衡，动画应在接触后表现对应侧的可见反应及合理的站稳过程；是否退步、退几步由表演和空间决定，而非固定模板。后续镜头保留该状态，直至剧情解释恢复。
- 衣物、头发、道具等次级运动应服从主动作与材质，允许合理滞后与衰减，不同步乱抖。
- 日常动作也适用：轻敲门的局部反馈和声音匹配；没有结构或剧情依据，窗户、墙壁不能剧烈震动。搬重物、开门、跑步停止同样检查重量感、惯性与稳定性。
- 普通写实、武侠、超自然三档分开；允许艺术夸张，但必须记录规则和表现边界。

## 4. 摄影与剪辑

- 优先用可读的双人中景/中大全景覆盖关键动作和反馈；遮挡、剪辑或过近特写不能成为掩盖动作错误的默认方案。
- 建立空间与运动轴；保持角色相对位置、屏幕方向和动作接点；必要时以中性镜头、可见连续运动或新建立镜头交代换轴。
- 关键节拍可切局部特写、面部反应或环境反馈，必须回到同一事件状态；重要情绪由实际发生心理变化的角色获得覆盖。
- 运镜与主体运动相协调，保证可读性；不默认手持抖动、快速切镜、冲击变焦。英雄镜头可使用慢动作、环绕、局部细节，但必须共享世界时间轴，不重复计数。
- 打击音、衣物音、落地音及环境响应与画面节拍对应；不使用固定的夸张音效掩盖因果问题。
- 先做安全的虚拟预演，禁止把真实演员接触或危险特技作为验证手段。

## 5. 角色接入

导演：选择动作的叙事目的、情绪和现实/夸张级别，批准预剪辑。编剧：明确动作前后的信息与状态变化。分镜/动作设计：建立事件时间轴、双方表演和环境反馈。摄影/布景：通过同一三维世界与摄影机验证构图、遮挡、运动轴、关键状态。美术：维护材质、道具和次级动效。连续性/物理：验证因果与状态传播。视频生成：按实际工作流能力传入控制素材，禁止假设支持所有通道。审片：检查实际图像/视频而非模型自报。以现有八角色 registry 实际 ID 映射职责，不新增角色或替换原有职责。

## 6. Blender、生成与验收

每镜保留已有 shot reference；复杂动作增加接点前/接点/接点后/稳定姿态关键板和连续 CPU 白模预演（有条件时包含双方骨架、Depth、Mask 等）。参考板来自同一场景、相机和事件。静态板不能证明时序或力度；动态预演可验证空间与表演设计但不证明 H3 成片合格。无实际视频证据时标 NOT_TESTED。正式图片或视频提交仍服从原参考图审批和资源授权。

门禁：缺关键事件、未解释的接触与反馈矛盾、明显状态跳变、动作重复计数、不可读关键动作、无依据环境响应等进入 REVIEW_REQUIRED 或宿主现有拦截状态；允许有证据的艺术例外，不允许凭模型自报放行。自动返修最多两次，仍失败转人工；不改已批准白模或成片。

## 7. 回归测试建议（尚未执行）

| ID | 场景 | 通过证据 |
| --- | --- | --- |
| AD01 | 普通虚拟出拳表演 | 准备/执行/结束可辨，动作不重置；双人反馈有依据 |
| AD02 | 左脚受击的虚构片段 | 对应侧反应、平衡变化与后镜状态一致，无固定退步模板 |
| AD03 | 未接触/闪避 | 不产生无依据的受击位移或撞击反馈 |
| AD04 | A1-01/02 敲门 | 局部响应与声音合理，窗户无无因剧震 |
| AD05 | 跑步停止 | 动作及次级运动合理衰减 |
| AD06 | 跨镜连续动作 | 上一镜结束与下一镜起始兼容，时间重叠有标记 |
| AD07 | 英雄镜头慢动作 | 多视角共享事件，关键因果可读 |
| AD08 | 超自然作用 | 有设定依据、表现规则和状态后果 |
| AD09 | 错误输入负例 | 缺接点、错误侧、无故位移、无故震动、重复事件均拦截或进入审核 |
| AD10 | 新文本盲测 | 同一模型和预算比较 V0.6 与候选版；保留真实输入输出、白模、盲评、失败及成本 |

先核验实际 V0.6 宿主与 V0.55 参考图接口，隔离开发，保留旧版本；先离线 schema/门禁测试，再 CPU Blender 动态预演。Qwen 实测、GPU 生成、正式视频须满足既有授权和资源门禁。不重启、不抢占、不覆盖、不外发。交付 diff、测试日志、参考图/视频实际路径及哈希、失败案例、未验证项、回滚方案。

## 8. 专业资料（原创规则是本项目的归纳，不是原文转载）

- Criterion Channel, Jackie Chan: My Stunts (1999): https://www.criterionchannel.com/supplements/Ha6ABEVw/jackie-chan-my-stunts
- Every Frame a Painting, Jackie Chan — How to Do Action Comedy: https://www.youtube.com/watch?v=Z1PCtIaM_GQ
- Filmmaker Magazine, Chad Stahelski on John Wick: Chapter 2: https://filmmakermagazine.com/101633-the-bike-is-going-to-hit-the-camera-chad-stahelski-on-john-wick-chapter-2-stair-falls-and-other-stunts/
- British Cinematographer, Dan Laustsen / John Wick: Chapter 4: https://britishcinematographer.co.uk/dan-laustsen-asc-dff-john-wick-chapter-4/
- Filmmaker Magazine, editor Nathan Orloff on John Wick: Chapter 4: https://filmmakermagazine.com/121071-interview-editor-nathan-orloff-john-wick-chapter-4/
- Toon Boom, 12 Principles of Animation: https://helpcentre.toonboom.com/hc/en-ca/articles/57087608774931-About-the-12-Principles-of-Animation
