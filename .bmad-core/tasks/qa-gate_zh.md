# qa-gate

基于评审发现为故事创建或更新质量门控决策文件。

## 目的

生成一个独立的质量门控文件，提供明确的通过/失败决策和可操作的反馈。此门控作为团队了解质量状态的咨询检查点。

## 先决条件

- 故事已评审（手动或通过 review-story 任务）
- 评审发现可用
- 理解故事要求和实现

## 门控文件位置

**始终**检查 `bmad-core/core-config.yaml` 中的 `qa.qaLocation/gates`

Slug 规则：

- 转换为小写
- 用连字符替换空格
- 去除标点符号
- 示例："User Auth - Login!" 变为 "user-auth-login"

## 最小必需模式

```yaml
schema: 1
story: '{epic}.{story}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2 句解释门控决策'
reviewer: 'Quinn'
updated: '{ISO-8601 时间戳}'
top_issues: [] # 如果无问题则为空数组
waiver: { active: false } # 仅在 WAIVED 时设置 active: true
```

## 带问题的模式

```yaml
schema: 1
story: '1.3'
gate: CONCERNS
status_reason: '认证端点缺少速率限制存在安全风险。'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'SEC-001'
    severity: high # 仅限: low|medium|high
    finding: '登录端点无速率限制'
    suggested_action: '在生产前添加速率限制中间件'
  - id: 'TEST-001'
    severity: medium
    finding: '认证流程无集成测试'
    suggested_action: '添加集成测试覆盖'
waiver: { active: false }
```

## 豁免时的模式

```yaml
schema: 1
story: '1.3'
gate: WAIVED
status_reason: '已知问题在 MVP 发布中被接受。'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'PERF-001'
    severity: low
    finding: '仪表板在 1000+ 项目时加载缓慢'
    suggested_action: '在下个冲刺中实现分页'
waiver:
  active: true
  reason: 'MVP 发布 - 性能优化延期'
  approved_by: '产品负责人'
```

## 门控决策标准

### 通过

- 满足所有验收标准
- 无高严重性问题
- 测试覆盖率符合项目标准

### 关注

- 存在非阻塞性问题
- 应跟踪和安排
- 可以在了解情况下继续

### 失败

- 未满足验收标准
- 存在高严重性问题
- 建议返回进行中状态

### 豁免

- 明确接受问题
- 需要批准和理由
- 尽管存在已知问题仍继续

## 严重性等级

**固定值 - 无变化：**

- `low`：次要问题，外观问题
- `medium`：应尽快修复，非阻塞
- `high`：关键问题，应阻止发布

## 问题 ID 前缀

- `SEC-`：安全问题
- `PERF-`：性能问题
- `REL-`：可靠性问题
- `TEST-`：测试差距
- `MNT-`：可维护性关注
- `ARCH-`：架构问题
- `DOC-`：文档差距
- `REQ-`：需求问题

## 输出要求

1. **始终**在以下位置创建门控文件：`qa.qaLocation/gates` 来自 `bmad-core/core-config.yaml`
2. **始终**将此确切格式附加到故事的 QA 结果部分：

   ```text
   Gate: {状态} → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
   ```

3. 将 status_reason 保持在最多 1-2 句
4. 精确使用严重性值：`low`、`medium` 或 `high`

## 故事更新示例

创建门控文件后，附加到故事的 QA 结果部分：

```markdown
## QA 结果

### 评审日期: 2025-01-12

### 评审人: Quinn (测试架构师)

[... 现有评审内容 ...]

### 门控状态

Gate: CONCERNS → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
```

## 关键原则

- 保持最小化和可预测
- 固定严重性等级（低/中/高）
- 始终写入标准路径
- 始终用门控引用更新故事
- 清晰、可操作的发现