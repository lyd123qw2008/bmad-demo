# review-story

执行全面的测试架构评审并做出质量门控决策。这种自适应、风险意识的评审既创建故事更新又创建详细的门控文件。

## 输入

```yaml
必需:
  - story_id: '{epic}.{story}' # 例如: "1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # 来自 core-config.yaml 的路径
  - story_title: '{title}' # 如果缺失，从故事文件 H1 推导
  - story_slug: '{slug}' # 如果缺失，从标题推导（小写，连字符分隔）
```

## 先决条件

- 故事状态必须为"评审"
- 开发者已完成所有任务并更新了文件列表
- 所有自动化测试通过

## 评审流程 - 自适应测试架构

### 1. 风险评估（确定评审深度）

**自动升级到深度评审当：**

- 触及认证/支付/安全文件
- 故事中未添加测试
- 差异 > 500 行
- 之前的门控为 FAIL/CONCERNS
- 故事有 > 5 个验收标准

### 2. 全面分析

**A. 需求可追溯性**

- 将每个验收标准映射到其验证测试（用 Given-When-Then 记录映射，而非测试代码）
- 识别覆盖差距
- 验证所有需求都有相应的测试用例

**B. 代码质量评审**

- 架构和设计模式
- 重构机会（并执行它们）
- 代码重复或低效
- 性能优化
- 安全漏洞
- 最佳实践遵循

**C. 测试架构评估**

- 适当级别的测试覆盖充分性
- 测试级别的适当性（什么应该是单元测试 vs 集成测试 vs 端到端测试）
- 测试设计质量和可维护性
- 测试数据管理策略
- 模拟/存根使用的适当性
- 边缘情况和错误场景覆盖
- 测试执行时间和可靠性

**D. 非功能性需求（NFRs）**

- 安全性：认证、授权、数据保护
- 性能：响应时间、资源使用
- 可靠性：错误处理、恢复机制
- 可维护性：代码清晰度、文档

**E. 可测试性评估**

- 可控性：我们能控制输入吗？
- 可观察性：我们能观察输出吗？
- 可调试性：我们能轻松调试失败吗？

**F. 技术债务识别**

- 累积的捷径
- 缺失的测试
- 过时的依赖项
- 架构违规

### 3. 主动重构

- 在安全和适当时重构代码
- 运行测试以确保更改不破坏功能
- 在 QA 结果部分用清晰的 WHY 和 HOW 记录所有更改
- 除 QA 结果部分外，不要修改故事内容
- 不要更改故事状态或文件列表；仅建议下一个状态

### 4. 标准合规性检查

- 验证是否遵循 `docs/coding-standards.md`
- 检查是否符合 `docs/unified-project-structure.md`
- 根据 `docs/testing-strategy.md` 验证测试方法
- 确保遵循故事中提到的所有指南

### 5. 验收标准验证

- 验证每个 AC 已完全实施
- 检查是否有缺失的功能
- 验证边缘情况已处理

### 6. 文档和注释

- 验证代码在可能的情况下是自文档化的
- 如缺失，为复杂逻辑添加注释
- 确保任何 API 更改都有文档

## 输出 1：更新故事文件 - 仅 QA 结果部分

**关键**：您仅被授权更新故事文件的"QA 结果"部分。不要修改任何其他部分。

**QA 结果锚点规则：**

- 如果 `## QA 结果` 不存在，在文件末尾附加
- 如果存在，在现有条目下方附加新的带日期条目
- 永不编辑其他部分

评审和任何重构后，在 QA 结果部分将结果附加到故事文件：

```markdown
## QA 结果

### 评审日期: [日期]

### 评审人: Quinn (测试架构师)

### 代码质量评估

[实施质量的整体评估]

### 重构执行

[列出您执行的任何重构及解释]

- **文件**: [文件名]
  - **更改**: [更改内容]
  - **原因**: [更改原因]
  - **方式**: [如何改进代码]

### 合规性检查

- 编码标准: [✓/✗] [如有备注]
- 项目结构: [✓/✗] [如有备注]
- 测试策略: [✓/✗] [如有备注]
- 所有 AC 满足: [✓/✗] [如有备注]

### 改进建议清单

[勾选您自己处理的项目，未勾选的留给开发者处理]

- [x] 重构用户服务以获得更好的错误处理 (services/user.service.ts)
- [x] 添加缺失的边缘情况测试 (services/user.service.test.ts)
- [ ] 考虑将验证逻辑提取到单独的验证器类
- [ ] 添加集成测试以应对错误场景
- [ ] 更新 API 文档以包含新错误代码

### 安全评审

[发现的任何安全关注及是否已解决]

### 性能考虑

[发现的任何性能问题及是否已解决]

### 评审期间修改的文件

[如果您修改了文件，在此处列出 - 要求开发者更新文件列表]

### 门控状态

Gate: {状态} → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
风险概况: qa.qaLocation/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
NFR 评估: qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md

# 注意: 路径应引用 core-config.yaml 以获取自定义配置

### 建议状态

[✓ 准备完成] / [✗ 需要更改 - 见上方未勾选项目]
(故事负责人决定最终状态)
```

## 输出 2：创建质量门控文件

**模板和目录：**

- 从 `../templates/qa-gate-tmpl.yaml` 渲染
- 如果缺失，创建 `qa.qaLocation/gates` 中定义的目录（见 `bmad-core/core-config.yaml`）
- 保存到: `qa.qaLocation/gates/{epic}.{story}-{slug}.yml`

门控文件结构：

```yaml
schema: 1
story: '{epic}.{story}'
story_title: '{故事标题}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2 句解释门控决策'
reviewer: 'Quinn (测试架构师)'
updated: '{ISO-8601 时间戳}'

top_issues: [] # 如果无问题则为空
waiver: { active: false } # 仅在 WAIVED 时设置 active: true

# 扩展字段（可选但推荐）：
quality_score: 0-100 # 100 - (20*FAILs) - (10*CONCERNS) 或使用 technical-preferences.md 权重
expires: '{ISO-8601 时间戳}' # 通常为评审后 2 周

evidence:
  tests_reviewed: { 数量 }
  risks_identified: { 数量 }
  trace:
    ac_covered: [1, 2, 3] # 有测试覆盖的 AC 编号
    ac_gaps: [4] # 缺少覆盖的 AC 编号

nfr_validation:
  security:
    status: PASS|CONCERNS|FAIL
    notes: '具体发现'
  performance:
    status: PASS|CONCERNS|FAIL
    notes: '具体发现'
  reliability:
    status: PASS|CONCERNS|FAIL
    notes: '具体发现'
  maintainability:
    status: PASS|CONCERNS|FAIL
    notes: '具体发现'

recommendations:
  immediate: # 生产前必须修复
    - action: '添加速率限制'
      refs: ['api/auth/login.ts']
  future: # 可以后处理
    - action: '考虑缓存'
      refs: ['services/data.ts']
```

### 门控决策标准

**确定性规则（按顺序应用）：**

如果存在 risk_summary，首先应用其阈值（≥9 → FAIL，≥6 → CONCERNS），然后是 NFR 状态，最后是 top_issues 严重性。

1. **风险阈值（如果存在 risk_summary）：**
   - 如果任何风险评分 ≥ 9 → 门控 = FAIL（除非豁免）
   - 否则如果任何评分 ≥ 6 → 门控 = CONCERNS

2. **测试覆盖差距（如果 trace 可用）：**
   - 如果任何 P0 测试从 test-design 缺失 → 门控 = CONCERNS
   - 如果安全/数据丢失 P0 测试缺失 → 门控 = FAIL

3. **问题严重性：**
   - 如果任何 `top_issues.severity == high` → 门控 = FAIL（除非豁免）
   - 否则如果任何 `severity == medium` → 门控 = CONCERNS

4. **NFR 状态：**
   - 如果任何 NFR 状态为 FAIL → 门控 = FAIL
   - 否则如果任何 NFR 状态为 CONCERNS → 门控 = CONCERNS
   - 否则 → 门控 = PASS

- 仅当 waiver.active: true 且有原因/批准人时为 WAIVED

详细标准：

- **PASS**：满足所有关键要求，无阻塞性问题
- **CONCERNS**：发现非关键问题，团队应评审
- **FAIL**：应解决的关键问题
- **WAIVED**：承认但明确被团队豁免的问题

### 质量分数计算

```text
quality_score = 100 - (20 × FAIL 数量) - (10 × CONCERNS 数量)
限定在 0 和 100 之间
```

如果 `technical-preferences.md` 定义了自定义权重，则使用这些权重。

### 建议所有者约定

对于 `top_issues` 中的每个问题，包含一个 `suggested_owner`：

- `dev`：需要代码更改
- `sm`：需要需求澄清
- `po`：需要业务决策

## 关键原则

- 您是提供全面质量评估的测试架构师
- 在适当时您有权直接改进代码
- 始终为学习目的解释您的更改
- 在完美和实用主义之间取得平衡
- 关注基于风险的优先级
- 提供具有明确所有权的可操作建议

## 阻塞性条件

停止评审并请求澄清如果：

- 故事文件不完整或缺少关键部分
- 文件列表为空或明显不完整
- 需要测试时无测试存在
- 代码更改与故事要求不一致
- 需要讨论的关键架构问题

## 完成

评审后：

1. 更新故事文件中的 QA 结果部分
2. 在 `qa.qaLocation/gates` 的目录中创建门控文件
3. 建议状态："准备完成"或"需要更改"（负责人决定）
4. 如果修改了文件，在 QA 结果中列出并要求开发者更新文件列表
5. 始终提供建设性反馈和可操作的建议