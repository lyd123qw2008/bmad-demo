# nfr-assess

快速非功能性需求验证，专注于核心四项：安全性、性能、可靠性、可维护性。

## 输入

```yaml
必需:
  - story_id: '{epic}.{story}' # 例如: "1.3"
  - story_path: `bmad-core/core-config.yaml` 中的 `devStoryLocation`

可选:
  - architecture_refs: `bmad-core/core-config.yaml` 中的 `architecture.architectureFile`
  - technical_preferences: `bmad-core/core-config.yaml` 中的 `technicalPreferences`
  - acceptance_criteria: 来自故事文件
```

## 目的

评估故事的非功能性需求并生成：

1. 门控文件 `nfr_validation` 部分的 YAML 块
2. 简要的 markdown 评估，保存到 `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`

## 流程

### 0. 缺失输入的故障安全

如果找不到 story_path 或故事文件：

- 仍然创建评估文件并注明："未找到源故事"
- 将所有选定的 NFR 设置为 CONCERNS 并注明："目标未知/证据缺失"
- 继续进行评估以提供价值

### 1. 启发范围

**交互模式：** 询问要评估哪些 NFR
**非交互模式：** 默认为核心四项（安全性、性能、可靠性、可维护性）

```text
我应该评估哪些 NFR？（输入数字或按回车使用默认值）
[1] 安全性（默认）
[2] 性能（默认）
[3] 可靠性（默认）
[4] 可维护性（默认）
[5] 可用性
[6] 兼容性
[7] 可移植性
[8] 功能适用性

> [回车选择 1-4]
```

### 2. 检查阈值

在以下位置查找 NFR 要求：

- 故事验收标准
- `docs/architecture/*.md` 文件
- `docs/technical-preferences.md`

**交互模式：** 询问缺失的阈值
**非交互模式：** 标记为 CONCERNS 并注明："目标未知"

```text
未找到性能要求。您的目标响应时间是多少？
> API 调用 200ms

未找到安全要求。需要的认证方法？
> JWT 带刷新令牌
```

**未知目标策略：** 如果目标缺失且未提供，将状态标记为 CONCERNS 并注明："目标未知"

### 3. 快速评估

对于每个选定的 NFR，检查：

- 是否有证据表明已实施？
- 我们能否验证它？
- 是否存在明显差距？

### 4. 生成输出

## 输出 1：门控 YAML 块

仅为实际评估的 NFR 生成（无占位符）：

```yaml
# 门控 YAML（复制/粘贴）：
nfr_validation:
  _assessed: [security, performance, reliability, maintainability]
  security:
    status: CONCERNS
    notes: '认证端点无速率限制'
  performance:
    status: PASS
    notes: '响应时间 < 200ms 已验证'
  reliability:
    status: PASS
    notes: '错误处理和重试已实施'
  maintainability:
    status: CONCERNS
    notes: '测试覆盖率为 65%，目标为 80%'
```

## 确定性状态规则

- **FAIL**：任何选定的 NFR 存在关键差距或明显未达到目标
- **CONCERNS**：无 FAIL，但任何 NFR 未知/部分/缺少证据
- **PASS**：所有选定的 NFR 均达到目标并有证据

## 质量分数计算

```
quality_score = 100
- 每个 FAIL 属性扣 20 分
- 每个 CONCERNS 属性扣 10 分
下限为 0，上限为 100
```

如果 `technical-preferences.md` 定义了自定义权重，则使用这些权重。

## 输出 2：简要评估报告

**始终保存到：** `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`

```markdown
# NFR 评估: {epic}.{story}

日期: {date}
评审员: Quinn

<!-- 注意: 未找到源故事（如适用） -->

## 摘要

- 安全性: CONCERNS - 缺少速率限制
- 性能: PASS - 满足 <200ms 要求
- 可靠性: PASS - 正确的错误处理
- 可维护性: CONCERNS - 测试覆盖率低于目标

## 关键问题

1. **无速率限制**（安全性）
   - 风险: 可能发生暴力攻击
   - 修复: 为认证端点添加速率限制中间件

2. **测试覆盖率 65%**（可维护性）
   - 风险: 未测试的代码路径
   - 修复: 为未覆盖的分支添加测试

## 快速胜利

- 添加速率限制: ~2 小时
- 增加测试覆盖率: ~4 小时
- 添加性能监控: ~1 小时
```

## 输出 3：故事更新行

**以这行为结尾供评审任务引用：**

```
NFR 评估: qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md
```

## 输出 4：门控集成行

**始终在最后打印：**

```
门控 NFR 块已准备 → 粘贴到 qa.qaLocation/gates/{epic}.{story}-{slug}.yml 下的 nfr_validation
```

## 评估标准

### 安全性

**PASS 如果：**

- 已实施认证
- 已实施授权
- 存在输入验证
- 无硬编码密钥

**CONCERNS 如果：**

- 缺少速率限制
- 加密弱
- 授权不完整

**FAIL 如果：**

- 无认证
- 硬编码凭证
- SQL 注入漏洞

### 性能

**PASS 如果：**

- 满足响应时间目标
- 无明显瓶颈
- 资源使用合理

**CONCERNS 如果：**

- 接近限制
- 缺少索引
- 无缓存策略

**FAIL 如果：**

- 超过响应时间限制
- 内存泄漏
- 未优化查询

### 可靠性

**PASS 如果：**

- 存在错误处理
- 优雅降级
- 需要时有重试逻辑

**CONCERNS 如果：**

- 某些错误情况未处理
- 无断路器
- 缺少健康检查

**FAIL 如果：**

- 无错误处理
- 错误时崩溃
- 无恢复机制

### 可维护性

**PASS 如果：**

- 测试覆盖率达标
- 代码结构良好
- 存在文档

**CONCERNS 如果：**

- 测试覆盖率低于目标
- 存在一些代码重复
- 缺少文档

**FAIL 如果：**

- 无测试
- 高度耦合代码
- 无文档

## 快速参考

### 要检查的内容

```yaml
security:
  - 认证机制
  - 授权检查
  - 输入验证
  - 密钥管理
  - 速率限制

performance:
  - 响应时间
  - 数据库查询
  - 缓存使用
  - 资源消耗

reliability:
  - 错误处理
  - 重试逻辑
  - 断路器
  - 健康检查
  - 日志

maintainability:
  - 测试覆盖率
  - 代码结构
  - 文档
  - 依赖项
```

## 关键原则

- 默认专注于核心四项 NFR
- 快速评估，非深度分析
- 门控就绪的输出格式
- 简要、可操作的发现
- 跳过不适用的内容
- 确定性状态规则以保持一致性
- 未知目标 → CONCERNS，非猜测

---

## 附录：ISO 25010 参考

<details>
<summary>完整的 ISO 25010 质量模型（点击展开）</summary>

### 所有 8 个质量特性

1. **功能适用性**：完整性、正确性、适当性
2. **性能效率**：时间行为、资源使用、容量
3. **兼容性**：共存、互操作性
4. **可用性**：可学习性、可操作性、可访问性
5. **可靠性**：成熟度、可用性、容错性
6. **安全性**：机密性、完整性、真实性
7. **可维护性**：模块化、可重用性、可测试性
8. **可移植性**：适应性、可安装性

在评估核心四项之外时使用这些。

</details>

<details>
<summary>示例：深度性能分析（点击展开）</summary>

```yaml
performance_deep_dive:
  response_times:
    p50: 45ms
    p95: 180ms
    p99: 350ms
  database:
    slow_queries: 2
    missing_indexes: ['users.email', 'orders.user_id']
  caching:
    hit_rate: 0%
    recommendation: '为会话数据添加 Redis'
  load_test:
    max_rps: 150
    breaking_point: 200 rps
```

</details>