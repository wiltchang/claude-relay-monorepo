# API 文档

本文档详细介绍了 Claude Relay 系统提供的所有 API 端点。

## 目录

- [认证方式](#认证方式)
- [Claude API 代理](#claude-api-代理)
- [管理中心 API](#管理中心-api)
- [Key Pool 管理 API](#key-pool-管理-api)
- [错误处理](#错误处理)
- [限流和配额](#限流和配额)

## 认证方式

### 管理后台认证

管理中心 API 使用 HTTP Basic 认证：

```bash
curl -X POST https://your-worker.workers.dev/api/admin/auth \
  -H "Content-Type: application/json" \
  -u "username:password" \
  -d '{}'
```

### Claude API 认证

Claude API 代理使用标准的 Anthropic API Key 认证：

```bash
curl -X POST https://your-worker.workers.dev/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: your-claude-api-key" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

## Claude API 代理

### POST /v1/messages

智能代理 Claude API 请求，支持官方 Claude 和第三方供应商路由。

#### 请求参数

```typescript
interface MessageCreateParams {
  model: string                    // 模型名称
  max_tokens: number              // 最大输出 tokens
  messages: MessageParam[]        // 对话消息
  system?: string | object        // 系统提示词
  temperature?: number            // 创造性 (0.0-1.0)
  top_p?: number                  // 核采样 (0.0-1.0)
  top_k?: number                  // 采样数量 (Gemini)
  stop_sequences?: string[]       // 停止序列
  stream?: boolean                // 流式响应
  tools?: Tool[]                  // 工具定义
  tool_choice?: ToolChoice        // 工具选择策略
  thinking?: boolean              // 思考模式
}
```

#### 响应格式

**非流式响应：**
```typescript
interface Message {
  id: string
  type: "message"
  role: "assistant"
  model: string
  content: ContentBlock[]
  stop_reason: "end_turn" | "max_tokens" | "stop_sequence" | "tool_use"
  stop_sequence: string | null
  usage: {
    input_tokens: number
    output_tokens: number
    cache_creation_input_tokens: number | null
    cache_read_input_tokens: number | null
  }
}
```

**流式响应：**
返回 Server-Sent Events (SSE) 格式的数据流。

#### 示例请求

```bash
curl -X POST https://your-worker.workers.dev/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: your-api-key" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1024,
    "temperature": 0.7,
    "messages": [
      {
        "role": "user",
        "content": "写一个 Python 函数计算斐波那契数列"
      }
    ]
  }'
```

#### 工具调用示例

```bash
curl -X POST https://your-worker.workers.dev/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: your-api-key" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "calculator",
        "description": "执行数学计算",
        "input_schema": {
          "type": "object",
          "properties": {
            "expression": {
              "type": "string",
              "description": "数学表达式"
            }
          },
          "required": ["expression"]
        }
      }
    ],
    "messages": [
      {
        "role": "user",
        "content": "计算 2^10 的值"
      }
    ]
  }'
```

### GET /v1/health

系统健康检查端点。

#### 响应

```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "version": "1.0.0"
}
```

## 管理中心 API

### 认证

#### POST /api/admin/auth

管理员登录认证。

#### 请求

```json
{}
```

#### 响应

```json
{
  "success": true,
  "message": "认证成功"
}
```

### 仪表板

#### GET /api/admin/dashboard

获取仪表板统计数据。

#### 响应

```json
{
  "stats": {
    totalProviders: 5,
    activeProviders: 3,
    totalKeys: 25,
    activeKeys: 18,
    totalRequests: 1250,
    successRate: 0.95
  },
  "recentActivity": [
    {
      id: "1",
      type: "provider_added",
      message: "添加了新的供应商：OpenAI",
      timestamp: "2024-01-01T12:00:00.000Z"
    }
  ]
}
```

### 供应商管理

#### GET /api/admin/providers

获取所有供应商列表。

#### 响应

```json
{
  "providers": [
    {
      "id": "provider-1",
      "name": "OpenAI",
      "type": "openai",
      "endpoint": "https://api.openai.com/v1/chat/completions",
      "models": ["gpt-4-turbo", "gpt-3.5-turbo"],
      "status": "active",
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T12:00:00.000Z",
      "description": "OpenAI 官方 API",
      "transformer": "claude-to-openai"
    }
  ]
}
```

#### POST /api/admin/providers

添加新供应商。

#### 请求

```json
{
  "name": "Custom Provider",
  "type": "openai",
  "endpoint": "https://api.example.com/v1/chat/completions",
  "models": ["custom-model-1"],
  "transformer": "claude-to-openai",
  "description": "自定义 OpenAI 兼容服务"
}
```

#### PUT /api/admin/providers/:id

更新供应商信息。

#### DELETE /api/admin/providers/:id

删除供应商。

### 模型管理

#### GET /api/admin/models

获取可用模型列表。

#### 响应

```json
{
  "models": [
    {
      "id": "claude",
      "name": "Claude 官方模型",
      "type": "claude"
    },
    {
      "id": "route-1",
      "name": "路由配置: 生产环境",
      "type": "route",
      "routeId": "route-1"
    }
  ],
  "selected": {
    "id": "claude",
    "name": "Claude 官方模型",
    "type": "claude"
  }
}
```

#### POST /api/admin/models/select

选择当前使用的模型。

#### 请求

```json
{
  "type": "route",
  "routeId": "route-1"
}
```

### 路由配置

#### GET /api/admin/route-configs

获取所有路由配置。

#### 响应

```json
{
  "configs": [
    {
      "id": "route-1",
      "name": "生产环境配置",
      "description": "生产环境智能路由",
      "rules": {
        "default": {
          "providerId": "claude-official",
          "model": "claude-3-5-sonnet-20241022"
        },
        "longContext": {
          "providerId": "google",
          "model": "gemini-2.5-pro"
        }
      },
      "config": {
        "longContextThreshold": 60000
      },
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T12:00:00.000Z"
    }
  ]
}
```

#### POST /api/admin/route-configs

创建新的路由配置。

#### 请求

```json
{
  "name": "开发环境配置",
  "description": "开发环境使用",
  "rules": {
    "default": {
      "providerId": "openai",
      "model": "gpt-3.5-turbo"
    }
  },
  "config": {
    "longContextThreshold": 40000
  }
}
```

#### PUT /api/admin/route-configs/:id

更新路由配置。

#### DELETE /api/admin/route-configs/:id

删除路由配置。

#### POST /api/admin/route-configs/:id/select

选择当前激活的路由配置。

### Claude 账号管理

#### GET /api/admin/claude-accounts

获取 Claude 账号列表。

#### 响应

```json
{
  "accounts": [
    {
      "id": "account-1",
      "email": "user@example.com",
      "status": "active",
      "lastTokenRefresh": "2024-01-01T12:00:00.000Z",
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

#### POST /api/admin/claude-accounts

添加新的 Claude 账号。

#### 请求

```json
{
  "email": "user@example.com"
}
```

#### DELETE /api/admin/claude-accounts/:id

删除 Claude 账号。

## Key Pool 管理 API

### 获取密钥池状态

#### GET /api/admin/key-pool/:providerId

获取指定供应商的密钥池状态。

#### 响应

```json
{
  "providerId": "openai",
  "stats": {
    totalKeys: 10,
    activeKeys: 8,
    healthyKeys: 7,
    failedKeys: 1,
    totalRequests: 1250,
    successRate: 0.95,
    averageResponseTime: 1250
  },
  "keys": [
    {
      "id": "key-1",
      "keyHash": "abcd1234...",
      "status": "active",
      "lastUsed": "2024-01-01T12:00:00.000Z",
      "requestCount": 125,
      "failureCount": 2,
      "averageResponseTime": 1200,
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

### 添加单个密钥

#### POST /api/admin/key-pool/:providerId/keys

向指定供应商的密钥池添加新密钥。

#### 请求

```json
{
  "apiKey": "sk-1234567890abcdef"
}
```

#### 响应

```json
{
  "id": "key-new",
  "keyHash": "efgh5678...",
  "status": "active",
  "createdAt": "2024-01-01T12:00:00.000Z"
}
```

### 批量添加密钥

#### POST /api/admin/key-pool/:providerId/keys/batch

批量添加密钥到密钥池。

#### 请求

```json
{
  "apiKeys": [
    "sk-1111111111111111",
    "sk-2222222222222222",
    "sk-3333333333333333"
  ]
}
```

#### 响应

```json
{
  "added": 3,
  "failed": 0,
  "results": [
    {
      "index": 0,
      "success": true,
      "keyId": "key-1"
    },
    {
      "index": 1,
      "success": true,
      "keyId": "key-2"
    },
    {
      "index": 2,
      "success": true,
      "keyId": "key-3"
    }
  ]
}
```

### 批量操作密钥

#### POST /api/admin/key-pool/:providerId/keys/batch-operation

对密钥池中的密钥执行批量操作。

#### 请求

```json
{
  "operation": "deactivate",
  "keyIds": ["key-1", "key-2", "key-3"]
}
```

支持的操作类型：
- `activate` - 激活密钥
- `deactivate` - 停用密钥
- `delete` - 删除密钥
- `reset-stats` - 重置统计

#### 响应

```json
{
  "processed": 3,
  "failed": 0,
  "results": [
    {
      "keyId": "key-1",
      "success": true
    },
    {
      "keyId": "key-2",
      "success": true
    },
    {
      "keyId": "key-3",
      "success": true
    }
  ]
}
```

## 错误处理

### 错误响应格式

所有 API 错误都遵循统一的响应格式：

```json
{
  "error": {
    "type": "validation_error",
    "message": "请求参数无效",
    "details": {
      "field": "model",
      "reason": "模型名称不能为空"
    }
  }
}
```

### 错误类型

| 错误类型 | HTTP 状态码 | 说明 |
|----------|-------------|------|
| `authentication_error` | 401 | 认证失败 |
| `permission_error` | 403 | 权限不足 |
| `not_found_error` | 404 | 资源不存在 |
| `validation_error` | 400 | 请求参数无效 |
| `rate_limit_error` | 429 | 请求频率超限 |
| `api_error` | 500 | 服务器内部错误 |
| `service_unavailable` | 503 | 服务不可用 |

### Claude API 特定错误

| 错误类型 | 说明 | 解决方案 |
|----------|------|----------|
| `invalid_api_key` | API Key 无效 | 检查 Key 配置 |
| `insufficient_quota` | 配额不足 | 检查账户余额 |
| `model_overloaded` | 模型过载 | 稍后重试 |
| `content_filter` | 内容被过滤 | 调整请求内容 |

## 限流和配额

### 限流策略

- **管理 API**: 每分钟 100 次请求
- **Claude API**: 根据供应商限制
- **Key Pool**: 每个密钥每秒 10 次请求

### 配额管理

系统自动管理以下配额：

- **Token 使用**: 跟踪输入输出 token 消耗
- **请求次数**: 记录 API 调用次数
- **错误率**: 监控成功率指标
- **响应时间**: 记录平均响应时间

### 配额超限处理

当配额超限时，系统会：

1. 返回 429 状态码
2. 包含 `Retry-After` 响应头
3. 自动切换到备用密钥（如果可用）
4. 记录超限事件用于监控

---

## SDK 和工具

### JavaScript/TypeScript

```typescript
import { ClaudeRelayClient } from 'claude-relay-sdk'

const client = new ClaudeRelayClient({
  baseURL: 'https://your-worker.workers.dev',
  apiKey: 'your-claude-api-key'
})

const response = await client.messages.create({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Hello!' }]
})
```

### Python

```python
from claude_relay import ClaudeRelayClient

client = ClaudeRelayClient(
    base_url="https://your-worker.workers.dev",
    api_key="your-claude-api-key"
)

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### cURL 示例

更多 cURL 示例请参考各端点的详细说明。

---

## 相关文档

- [部署指南](deployment.md)
- [开发指南](development.md)
- [模型参数](model-parameters.md)