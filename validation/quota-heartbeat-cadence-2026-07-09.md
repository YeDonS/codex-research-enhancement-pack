# 额度窗口与轻量 Heartbeat 验证

日期：2026-07-09

## Source Status

| Source | Status | Notes |
|---|---|---|
| 小红书笔记 `6a2cc0c30000000006020733` | Partial | 用户提供标题、链接和操作规则；公开正文和评论未可靠读取。 |
| 用户补充规则 | Readable | 若更新时间为 16:08，则在 17:00、22:00、03:00、08:00 发送 `1+1+？`。 |

## Method Extraction

| Unit | Classification | Rationale |
|---|---|---|
| 按额度更新时间安排多次轻量触发 | Rewrite | 有助于长期任务恢复和上下文续接，但不能照抄为“最大化额度”或规避限制。 |
| 用无负担短消息唤醒线程 | Keep with limits | 可作为 heartbeat；必须用户授权、轻量、时区明确，并有停止条件。 |
| 自动化保证额度收益 | Drop | 没有可验证证据，也可能违反平台或团队规则。 |

## Converted Artifacts

| Artifact | Change |
|---|---|
| `skills/research-program-manager/SKILL.md` | 增加资源窗口、轻量 heartbeat、cadence 记录和失败修正。 |
| `workflows/research-task-flows.md` | 新增“资源窗口与轻量 Heartbeat 流程”。 |
| `checklists/research-quality-checklists.md` | 新增“资源窗口与 Heartbeat 自动化清单”。 |
| `templates/prompt-goal-templates.md` | 新增 heartbeat 配置模板。 |
| `examples/usage-examples.md` | 新增额度窗口方法的使用示例。 |
| `docs/USER_GUIDE.md` | 增加手册说明和风险边界。 |

## Automation Verification

| Check | Result |
|---|---|
| User asked for specific reminder message | Pass |
| Current-thread heartbeat created | Pass |
| Message is exact and lightweight | Pass: `1+1+？` |
| Times match user rule | Pass: 17:00, 22:00, 03:00, 08:00 |
| Heavy work avoided | Pass |
| Platform-policy bypass claim avoided | Pass |

## Limits

- This validation proves the automation was configured and the method was converted into bounded artifacts.
- It does not prove that the method increases quota, improves model quality, or complies with every future platform policy.
- The source page comments were not used because they were not readable in this session.

## Next Proof

After one complete cycle, review whether the heartbeat:

1. Restored the right thread context.
2. Avoided triggering stale work.
3. Reduced user effort compared with manual reopening.
4. Stayed quiet enough to keep.
5. Should continue, pause, or be deleted.
