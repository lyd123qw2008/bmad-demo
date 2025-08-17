# 测试级别框架

为不同场景确定适当测试级别（单元、集成、端到端）的全面指南。

## 测试级别决策矩阵

### 单元测试

**何时使用：**

- 测试纯函数和业务逻辑
- 算法正确性
- 输入验证和数据转换
- 隔离组件中的错误处理
- 复杂计算或状态机

**特点：**

- 快速执行（即时反馈）
- 无外部依赖（数据库、API、文件系统）
- 高度可维护和稳定
- 易于调试失败

**示例场景：**

```yaml
unit_test:
  component: 'PriceCalculator'
  scenario: 'Calculate discount with multiple rules'
  justification: 'Complex business logic with multiple branches'
  mock_requirements: 'None - pure function'
```

### 集成测试

**何时使用：**

- 组件交互验证
- 数据库操作和事务
- API 端点合约
- 服务到服务通信
- 中间件和拦截器行为

**特点：**

- 中等执行时间
- 测试组件边界
- 可能使用测试数据库或容器
- 验证系统集成点

**示例场景：**

```yaml
integration_test:
  components: ['UserService', 'AuthRepository']
  scenario: 'Create user with role assignment'
  justification: 'Critical data flow between service and persistence'
  test_environment: 'In-memory database'
```

### 端到端测试

**何时使用：**

- 关键用户旅程
- 跨系统工作流
- 视觉回归测试
- 合规和监管要求
- 发布前的最终验证

**特点：**

- 执行较慢
- 测试完整工作流
- 需要完整环境设置
- 最真实但最脆弱

**示例场景：**

```yaml
e2e_test:
  journey: 'Complete checkout process'
  scenario: 'User purchases with saved payment method'
  justification: 'Revenue-critical path requiring full validation'
  environment: 'Staging with test payment gateway'
```

## 测试级别选择规则

### 偏向单元测试的情况：

- 逻辑可以隔离
- 不涉及副作用
- 需要快速反馈
- 高圈复杂度

### 偏向集成测试的情况：

- 测试持久层
- 验证服务合约
- 测试中间件/拦截器
- 组件边界关键

### 偏向端到端测试的情况：

- 面向用户的关键路径
- 多系统交互
- 监管合规场景
- 视觉回归重要

## 需避免的反模式

- 使用端到端测试验证业务逻辑
- 单元测试框架行为
- 集成测试第三方库
- 跨级别重复覆盖

## 重复覆盖防护

**在添加任何测试之前，请检查：**

1. 这是否已在较低级别测试过？
2. 单元测试是否可以覆盖此内容而不是集成测试？
3. 集成测试是否可以覆盖此内容而不是端到端测试？

**只有在以下情况下才可接受覆盖重叠：**

- 测试不同方面（单元：逻辑，集成：交互，端到端：用户体验）
- 需要深度防御的关键路径
- 防止之前故障功能的回归

## 测试命名约定

- 单元：`test_{component}_{scenario}`
- 集成：`test_{flow}_{interaction}`
- 端到端：`test_{journey}_{outcome}`

## 测试 ID 格式

`{EPIC}.{STORY}-{LEVEL}-{SEQ}`

示例：

- `1.3-UNIT-001`
- `1.3-INT-002`
- `1.3-E2E-001`