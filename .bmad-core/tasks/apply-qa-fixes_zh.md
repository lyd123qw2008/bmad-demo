# apply-qa-fixes

基于 QA 结果（门控和评估）为特定故事实施修复。此任务供开发代理系统地使用 QA 输出并应用代码/测试更改，同时仅更新故事文件中允许的部分。

## 目的

- 读取故事的 QA 输出（门控 YAML + 评估 Markdown）
- 创建优先级确定的修复计划
- 应用代码和测试更改以弥合差距并解决问题
- 仅更新开发代理允许的故事部分

## 输入

```yaml
必需:
  - story_id: '{epic}.{story}' # 例如: "2.2"
  - qa_root: 来自 `bmad-core/core-config.yaml` 键 `qa.qaLocation` (例如: `docs/project/qa`)
  - story_root: 来自 `bmad-core/core-config.yaml` 键 `devStoryLocation` (例如: `docs/project/stories`)

可选:
  - story_title: '{title}' # 如果缺失则从故事 H1 推导
  - story_slug: '{slug}' # 如果缺失则从标题推导（小写，连字符分隔）
```

## 要读取的 QA 源

- 门控 (YAML): `{qa_root}/gates/{epic}.{story}-*.yml`
  - 如果有多个，使用修改时间最新的
- 评估 (Markdown):
  - 测试设计: `{qa_root}/assessments/{epic}.{story}-test-design-*.md`
  - 可追溯性: `{qa_root}/assessments/{epic}.{story}-trace-*.md`
  - 风险概况: `{qa_root}/assessments/{epic}.{story}-risk-*.md`
  - 非功能性需求评估: `{qa_root}/assessments/{epic}.{story}-nfr-*.md`

## 先决条件

- 仓库在本地构建和测试运行（Deno 2）
- 可用的 Lint 和测试命令：
  - `deno lint`
  - `deno test -A`

## 流程（不要跳过步骤）

### 0) 加载核心配置并定位故事

- 读取 `bmad-core/core-config.yaml` 并解析 `qa_root` 和 `story_root`
- 在 `{story_root}/{epic}.{story}.*.md` 中定位故事文件
  - 如果缺失则停止并要求正确的故事情节 ID/路径

### 1) 收集 QA 发现

- 解析最新的门控 YAML：
  - `gate` (PASS|CONCERNS|FAIL|WAIVED)
  - `top_issues[]` 包含 `id`、`severity`、`finding`、`suggested_action`
  - `nfr_validation.*.status` 和备注
  - `trace` 覆盖摘要/差距
  - `test_design.coverage_gaps[]`
  - `risk_summary.recommendations.must_fix[]`（如果存在）
- 读取任何存在的评估 Markdown 并提取明确的差距/建议

### 2) 构建确定性修复计划（优先级顺序）

按顺序应用，优先级最高优先：

1. `top_issues` 中的高严重性项目（安全性/性能/可靠性/可维护性）
2. NFR 状态：所有 FAIL 必须修复 → 然后是 CONCERNS
3. 测试设计 `coverage_gaps`（如果指定则优先考虑 P0 场景）
4. 追踪未覆盖的需求（AC 级别）
5. 风险 `must_fix` 建议
6. 中等严重性问题，然后是低严重性问题

指导原则：

- 优先在代码更改之前/同时添加测试以弥合覆盖差距
- 保持更改最小化和有针对性；遵循项目架构和 TS/Deno 规则

### 3) 应用更改

- 根据计划实施代码修复
- 添加缺失的测试以弥合覆盖差距（首先单元测试；根据 AC 要求添加集成测试）
- 通过 `deps.ts` 集中化导入（参见 `docs/project/typescript-rules.md`）
- 遵循 `src/core/di.ts` 中的 DI 边界和现有模式

### 4) 验证

- 运行 `deno lint` 并修复问题
- 运行 `deno test -A` 直到所有测试通过
- 迭代直到干净

### 5) 更新故事（仅允许的部分）

关键：开发代理仅被授权更新故事文件的以下部分。不要修改任何其他部分（例如，QA 结果、故事、验收标准、开发说明、测试）：

- 任务 / 子任务复选框（标记您添加的任何修复子任务为完成）
- 开发代理记录 →
  - 使用的代理模型（如果更改）
  - 调试日志引用（命令/结果，例如，lint/测试）
  - 完成说明列表（什么改变了，为什么，如何）
  - 文件列表（所有添加/修改/删除的文件）
- 变更日志（描述应用修复的新日期条目）
- 状态（见下述规则）

状态规则：

- 如果门控为 PASS 且所有识别的差距都已关闭 → 设置 `Status: Ready for Done`
- 否则 → 设置 `Status: Ready for Review` 并通知 QA 重新运行审查

### 6) 不要编辑门控文件

- 开发不修改门控 YAML。如果修复解决了问题，请请求 QA 重新运行 `review-story` 以更新门控

## 阻塞条件

- 缺失 `bmad-core/core-config.yaml`
- 找不到 `story_id` 的故事文件
- 找不到 QA 工件（既没有门控也没有评估）
  - 停止并请求 QA 生成至少一个门控文件（或仅在有明确的开发者提供的修复列表时继续）

## 完成检查清单

- deno lint: 0 个问题
- deno test -A: 所有测试通过
- 所有高严重性 `top_issues` 得到解决
- NFR FAIL → 已解决；CONCERNS 最小化或记录
- 覆盖差距已关闭或明确记录理由
- 故事已更新（仅允许的部分），包括文件列表和变更日志
- 状态根据状态规则设置

## 示例：故事 2.2

给定门控 `docs/project/qa/gates/2.2-*.yml` 显示

- `coverage_gaps`：返回操作行为未测试（AC2）
- `coverage_gaps`：集中化依赖执行未测试（AC4）

修复计划：

- 添加一个测试确保工具包菜单"返回"操作返回到主菜单
- 添加一个静态测试验证服务/视图的导入通过 `deps.ts`
- 重新运行 lint/测试并相应更新开发代理记录 + 文件列表

## 关键原则

- 确定性、风险优先的优先级排序
- 最小化、可维护的更改
- 测试验证行为并弥合差距
- 严格遵守允许的故事更新区域
- 门控所有权仍属于 QA；开发通过状态信号准备就绪