# PPT Loop 联动规范

PPT loop 用于长任务的状态管理和逐轮推进，不是绕过确认门禁的自动驾驶。它把 `loop-engineering` 的停止条件、持久状态、验证和升级路径落到 PPT 施工流程里。

## 何时启用

启用条件：

- 用户明确说“持续推进”“自动跑”“循环”“直到完成”“长任务”“不中断继续做”“自运行 agent”。
- 一次任务跨越多个阶段或多页正式生产，且用户授权在已确认门禁之后继续逐页推进。
- 需要跨会话恢复，例如继续一个已有 PPT 工作目录。

不启用条件：

- 用户只要大纲、只要母版、只要纯背景、只改一页，且没有要求持续推进。
- 任一确认门禁未通过时，不允许用 loop 自动进入下一阶段。

## 固定状态文件

启用后必须创建或更新：

- `设计规范/ppt_loop_state.json`
- `设计规范/ppt_loop_journal.md`

`ppt_loop_state.json` 至少包含：

```json
{
  "version": "1.0",
  "project": "",
  "mode": "semi_autonomous",
  "current_stage": "",
  "iteration_type": "production",
  "current_slide": null,
  "target_canvas": "",
  "gates": {
    "design": "pending",
    "master": "pending",
    "outline": "pending"
  },
  "expected_slide_count": null,
  "completed_slides": [],
  "blocked_slides": [],
  "iteration": 0,
  "max_iterations": 0,
  "no_progress_count": 0,
  "last_state_fingerprint": "",
  "status": "running",
  "last_verification": {
    "command": "",
    "result": "",
    "evidence": ""
  },
  "last_acceptance_report": "",
  "human_escalation_reason": ""
}
```

状态值只允许使用明确枚举：

- gate：`pending` / `approved` / `rejected` / `needs_revision`
- status：`running` / `human_gate` / `blocked` / `failed_verification` / `budget_exhausted` / `complete`
- iteration_type：`production` / `correction` / `acceptance` / `export`

## 每轮循环

每一轮只做一个原子动作：

- 生成或修正一张母版
- 整理一页施工卡
- 生成一页正式成图
- 修正一页
- 审查一页
- 验收一页或一批页面
- 导出一个交付物

每轮开始必须从文件系统重建上下文：

1. 读取 `ppt_loop_state.json`
2. 读取 `design.md`
3. 读取 `confirmation_log.md`
4. 读取当前阶段需要的 `imagegen_manifest.md`、大纲、施工卡或最终页图

每轮结束必须更新：

- `ppt_loop_state.json`
- `ppt_loop_journal.md`
- `process_log.md`
- 对应页的 `imagegen_manifest.md` 或相关交付记录

## 停止条件

必须停止并返回用户：

- 设计确认、母版确认或大纲确认任一门禁需要用户判断。
- 输出图尺寸不等于 `design.md` 目标画布，且重做后仍未通过。
- 连续 `3` 轮状态指纹没有变化。
- 达到 `max_iterations`、用户给定预算或当前上下文预算。
- 验证器失败，例如最终页图缺失、manifest 缺字段、PDF 导出尺寸校验失败。
- 发现代码排版、后贴文字、PPT 原生文本层、HTML/CSS 截图或 builder 产物承担页面生产职责。
- 需要发布、发送、覆盖外部文件、删除文件或使用真实凭证。

## 机器可检查完成条件

普通完整 deck 只有同时满足这些条件才可标记 `complete`：

- `confirmation_log.md` 中设计、母版、大纲均为明确通过。
- `design.md` 有 `画布规格`。
- `ppt_loop_state.json.expected_slide_count` 与大纲页数、最终页图数量一致。
- `成品目录/01-逐页成图/` 中每页最终图都存在。
- 每页最终图实际像素等于 `design.md` 目标画布。
- 每页 `imagegen_manifest.md` 记录最终提示词、输入图、输出图、目标画布、实际像素和父子关系。
- `review_report.md` 没有未处理的阻塞问题。
- `acceptance_report.md` 结论为 `pass`，且没有 `代码排版偏航`、`尺寸不一致`、`manifest缺失` 或 `导出不一致`。
- 请求的 PDF/PPTX/Word/Video 已导出，并通过对应导出校验。

背景图或母版任务只检查该阶段产物，不得把任务推进到正式页生产。

## 防跑飞规则

- loop 不能跳过确认门禁。
- loop 不能把“看起来差不多”当完成条件。
- loop 不能修改或削弱校验脚本、导出尺寸检查、manifest 必填项。
- loop 不能删除旧文件，只能按 `old/` 归档。
- loop 不能把 Python、JS、HTML、Canvas 或 PPT 原生文本层作为页面生产工具。
- loop 不能让同一轮同时纠错和验收；纠错轮可修复，验收轮只读判定。
- loop 不能让纠错 agent 修改验收标准，也不能让验收 agent 修改产物。
