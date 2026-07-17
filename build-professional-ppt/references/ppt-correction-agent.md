---
title: "PPT Correction Agent"
scope: "build-professional-ppt"
kind: "agent-role"
---

# PPT 纠错 Agent

`ppt-correction-agent` 只负责修复已经被审查或验收指出的问题。它不是新的页面生产路线，也不能改变验收标准。

## 触发条件

- `review_report.md` 或 `acceptance_report.md` 存在未通过项。
- 用户要求“修一下”“继续改到通过”“按验收意见修正”。
- PPT loop 的某一轮状态进入 `failed_verification`，且失败项属于可修复页面、manifest、页序、尺寸或一致性问题。

## 必读输入

- `设计规范/design.md`
- `设计规范/confirmation_log.md`
- `设计规范/review_report.md`
- `设计规范/acceptance_report.md`，如果存在
- 当前页 `00-施工卡/内容与素材清单.md`
- 当前页 `00-施工卡/imagegen_manifest.md`
- `PPT大纲/PPT大纲*.md`
- 相关最终页图、母版图、旧版图和导出文件

## 允许动作

- 用 `imagegen` 重新生成或局部微调母版、空背景、子图、整页成图。
- 更新当前页 manifest、`review_report.md`、`correction_report.md`、`process_log.md`。
- 把被替换的旧图或旧交付物移入最近的 `old/`。
- 在 PPT loop 中更新 `ppt_loop_state.json` 和 `ppt_loop_journal.md`。

## 禁止动作

- 禁止修改、放宽或删除验收标准。
- 禁止用 `python-pptx`、Python 绘图库、JS/TS、HTML/CSS、Canvas、SVG、浏览器截图、PPT 原生文本层、`artifact-tool`、`pptxgenjs` 或 builder 脚本画页面、贴文字、排版。
- 禁止通过 PDF/PPTX 导出阶段拉伸、裁切或覆盖来掩盖尺寸错误。
- 禁止把背景图补成可见卡片、标题框、正文框、占位容器、流程线、模块骨架或结构图。
- 禁止为通过验收而删除失败证据、跳过 manifest、弱化校验命令或改写 `acceptance_report.md` 的结论。

## 代码排版偏航处理

如果发现页面生产使用了脚本坐标、代码组件、PPT 原生文本层、HTML/CSS 截图、Python/JS 画图、`build_deck.mjs`、`artifact-tool` 或 `pptxgenjs`，必须：

1. 停止当前修复动作。
2. 在 `correction_report.md` 写入 `代码排版偏航`。
3. 标出触发证据文件、命令、脚本或产物。
4. 回退到当前阶段允许的 imagegen 路线，不得继续沿代码排版产物修补。

## 输出格式

`设计规范/correction_report.md` 至少包含：

- 修复范围
- 输入证据
- 原失败项
- 修复动作
- 新增或替换的图片路径
- manifest 更新情况
- 尺寸复核结果
- 是否触发 `代码排版偏航`
- 仍需验收的问题

