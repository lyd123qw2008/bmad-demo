# trace-requirements

使用 Given-When-Then 模式将故事需求映射到测试用例，以实现全面的可追溯性。

## 目的

创建一个需求可追溯性矩阵，确保每个验收标准都有相应的测试覆盖。此任务有助于识别测试中的差距，并确保所有需求都得到验证。

**重要**：这里使用 Given-When-Then 来记录需求和测试之间的映射，而不是用于编写实际的测试代码。测试应遵循您项目的测试标准（测试代码中没有 BDD 语法）。

## 先决条件

- 具有清晰验收标准的故事文件
- 访问测试文件或测试规范
- 对实现的理解

## 可追溯性流程

### 1. 提取需求

从以下来源识别所有可测试的需求：

- 验收标准（主要来源）
- 用户故事陈述
- 具有特定行为的任务/子任务
- 提到的非功能性需求
- 记录的边缘情况

### 2. 映射到测试用例

对于每个需求，记录哪些测试验证它。使用 Given-When-Then 来描述测试验证什么（而不是如何编写）：

```yaml
requirement: 'AC1: 用户可以使用有效凭据登录'
test_mappings:
  - test_file: 'auth/login.test.ts'
    test_case: '应成功使用有效电子邮件和密码登录'
    # Given-When-Then 描述测试验证什么，而不是如何编码
    given: '具有有效凭据的注册用户'
    when: '他们提交登录表单'
    then: '他们被重定向到仪表板并创建会话'
    coverage: full

  - test_file: 'e2e/auth-flow.test.ts'
    test_case: '完整登录流程'
    given: '用户在登录页面'
    when: '输入有效凭据并提交'
    then: '仪表板加载用户数据'
    coverage: integration
```

### 3. 覆盖分析

评估每个需求的覆盖范围：

**覆盖级别：**

- `full`：需求完全测试
- `partial`：某些方面已测试，存在差距
- `none`：未找到测试覆盖
- `integration`：仅在集成/e2e 测试中覆盖
- `unit`：仅在单元测试中覆盖

### 4. 差距识别

记录发现的任何差距：

```yaml
coverage_gaps:
  - requirement: 'AC3: 密码重置电子邮件在 60 秒内发送'
    gap: '没有测试电子邮件传递时间'
    severity: medium
    suggested_test:
      type: integration
      description: '测试电子邮件服务 SLA 合规性'

  - requirement: 'AC5: 支持 1000 个并发用户'
    gap: '未实施负载测试'
    severity: high
    suggested_test:
      type: performance
      description: '使用 1000 个并发连接进行负载测试'
```

## 输出

### 输出 1：门控 YAML 块

**生成以粘贴到门控文件中的 `trace` 下：**

```yaml
trace:
  totals:
    requirements: X
    full: Y
    partial: Z
    none: W
  planning_ref: 'qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md'
  uncovered:
    - ac: 'AC3'
      reason: '未找到密码重置时间测试'
  notes: '参见 qa.qaLocation/assessments/{epic}.{story}-trace-{YYYYMMDD}.md'
```

### 输出 2：可追溯性报告

**保存到：** `qa.qaLocation/assessments/{epic}.{story}-trace-{YYYYMMDD}.md`

创建一个可追溯性报告：

```markdown
# 需求可追溯性矩阵

## 故事：{epic}.{story} - {title}

### 覆盖摘要

- 总需求：X
- 完全覆盖：Y (Z%)
- 部分覆盖：A (B%)
- 未覆盖：C (D%)

### 需求映射

#### AC1: {验收标准 1}

**覆盖：完整**

Given-When-Then 映射：

- **单元测试**：`auth.service.test.ts::validateCredentials`
  - Given: 有效的用户凭据
  - When: 调用验证方法
  - Then: 返回 true 和用户对象

- **集成测试**：`auth.integration.test.ts::loginFlow`
  - Given: 具有有效账户的用户
  - When: 调用登录 API
  - Then: 返回 JWT 令牌并创建会话

#### AC2: {验收标准 2}

**覆盖：部分**

[继续所有 AC...]

### 关键差距

1. **性能要求**
   - 差距：没有并发用户的负载测试
   - 风险：高 - 可能在生产负载下失败
   - 行动：使用 k6 或类似工具实施负载测试

2. **安全要求**
   - 差距：未测试速率限制
   - 风险：中等 - 潜在的 DoS 漏洞
   - 行动：将速率限制测试添加到集成套件

### 测试设计建议

基于识别的差距，建议：

1. 需要的额外测试场景
2. 要实施的测试类型（单元/集成/e2e/性能）
3. 测试数据要求
4. 模拟/存根策略

### 风险评估

- **高风险**：没有覆盖的需求
- **中等风险**：只有部分覆盖的需求
- **低风险**：具有完整单元 + 集成覆盖的需求
```

## 可追溯性最佳实践

### Given-When-Then 用于映射（不是测试代码）

使用 Given-When-Then 记录每个测试验证什么：

**Given**：测试设置的初始上下文

- 测试准备的状态/数据
- 正在模拟的用户上下文
- 系统先决条件

**When**：测试执行的操作

- 测试执行什么
- 测试的 API 调用或用户操作
- 触发的事件

**Then**：测试断言什么

- 验证的预期结果
- 检查的状态变化
- 验证的值

**注意**：这仅用于文档记录。实际测试代码遵循您项目的标准（例如，describe/it 块，没有 BDD 语法）。

### 覆盖优先级

基于以下优先级确定覆盖：

1. 关键业务流程
2. 安全相关要求
3. 数据完整性要求
4. 用户面向的功能
5. 性能 SLA

### 测试粒度

在适当的级别进行映射：

- 业务逻辑的单元测试
- 组件交互的集成测试
- 用户旅程的 e2e 测试
- NFR 的性能测试

## 质量指标

良好的可追溯性显示：

- 每个 AC 至少有一个测试
- 关键路径有多个测试级别
- 边缘情况被明确覆盖
- NFR 有适当的测试类型
- 每个测试都有清晰的 Given-When-Then

## 红旗

注意：

- 没有测试覆盖的 AC
- 不映射到需求的测试
- 模糊的测试描述
- 缺少边缘情况覆盖
- 没有特定测试的 NFR

## 与门控的集成

此可追溯性输入到质量门控中：

- 关键差距 → 失败
- 小差距 → 关注
- 缺少来自测试设计的 P0 测试 → 关注

### 输出 3：故事钩子行

**打印此行以供审查任务引用：**

```text
追溯矩阵：qa.qaLocation/assessments/{epic}.{story}-trace-{YYYYMMDD}.md
```

- 完全覆盖 → 通过贡献

## 关键原则

- 每个需求必须可测试
- 使用 Given-When-Than 以提高清晰度
- 识别存在和不存在
- 基于风险确定优先级
- 使建议可操作