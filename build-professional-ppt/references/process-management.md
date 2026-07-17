# 一致性与过程管理

这份文档用于保证三件事：

1. 页面内容一致
2. 大纲与讲稿一致
3. 历史文件可追溯
4. 每张 imagegen 图片的提示词和关联图片可追溯

如果项目已经进入审查轮，还要补一件事：

5. 审查结论和微调动作可回看

如果项目启用了 PPT loop，还要补两件事：

6. `ppt_loop_state.json` 可恢复当前阶段、当前页、门禁状态和验证状态
7. `ppt_loop_journal.md` 可回看每轮循环的动作、证据和停止原因

如果项目进入纠错或验收，还要补两件事：

8. `correction_report.md` 可回看每次失败项如何修复
9. `acceptance_report.md` 可证明最终是否允许进入下一阶段或交付

## 一致性原则

以下内容必须始终保持一致：

- 最终逐页成图
- `PPT大纲*.md`
- `slide_speech_map.md`
- `speech_script.md`
- 最终 PDF 页序
- `review_report.md`
- `correction_report.md`
- `acceptance_report.md`
- 各阶段 `imagegen_manifest.md`
- 启用 PPT loop 时的 `ppt_loop_state.json`

一致性检查至少包含：

- 页数是否一致
- 页序是否一致
- 页面标题是否一致
- 页面主判断是否一致
- 章节名和案例名是否一致
- 每张图是否都有提示词、输入参考图、输出图、目标画布、实际像素和父子关系记录
- 启用 PPT loop 时，当前阶段、当前页、门禁状态、已完成页和最终资产是否一致

## 修改同步规则

如果修改了某一页，至少同步这些地方：

1. 当前页最终成图
2. `PPT大纲*.md` 对应页
3. `slide_speech_map.md` 对应页
4. `speech_script.md` 对应页
5. `review_report.md` 中对应问题的处理状态
6. `correction_report.md` 中对应修复记录
7. 当前页 `00-施工卡/imagegen_manifest.md`
8. 如果影响页序，还要重导 PDF
9. 如果启用 PPT loop，还要同步 `ppt_loop_state.json` 和 `ppt_loop_journal.md`

如果是结构改动，还要同步：

- `design.md`
- `master_selection.md`

如果是新增或删减页面，优先参考：

- `references/page-change-playbook.md`

## 旧文件处理规则

旧文件不能直接删除，必须移入最近的 `old/`。

优先放置位置：

- 设计规范旧文档：`设计规范/old/`
- 大纲旧文档：`PPT大纲/old/`
- 单页素材旧文件：当前页素材目录下的 `old/`
- 旧讲稿：`成品目录/03-讲稿/old/`
- 旧 PDF：`成品目录/04-PDF导出/old/`
- 旧最终成图：`成品目录/01-逐页成图/old/`

## 过程记录规则

每次正式修改后，都要更新：

- `设计规范/process_log.md`

如果这轮属于审查与微调阶段，还要同步更新：

- `设计规范/review_report.md`
- `设计规范/correction_report.md`，如果本轮执行了纠错
- `设计规范/acceptance_report.md`，如果本轮执行了验收

最少记录：

- 日期
- 改了什么
- 影响哪些页面
- 同步更新了哪些文件
- 哪些旧文件被移动到了 `old/`
- 本轮新增或微调图片是否已写入 `imagegen_manifest.md`，并补齐目标画布和实际像素
- 如果启用 PPT loop，本轮状态、验证命令、验证结果和停止原因是否已写入 loop state 与 journal

## 常见错误

- 页面改了，但大纲没改
- 页面和讲稿不一致
- 页面改了，但 `review_report.md` 还写着旧状态
- 每页的背景图、插图、效果图混在一起，后期无法维护
- 每页只剩图片，没有对应提示词、输入图、输出路径、目标画布和实际像素记录
- PDF 还是旧版本
- 旧文件被直接覆盖，找不到历史版本
- 页面标题变了，但案例名或章节名没同步
- 启用 PPT loop 后只更新了对话进度，没有更新 `ppt_loop_state.json`
- 纠错 agent 为了通过验收而修改验收标准
- 验收 agent 一边验收一边修改页面、移动文件或归一化尺寸
- 代码排版、后贴文字或导出阶段贴字没有被标记为 `代码排版偏航`
