# 模型详细参数

本文档详细介绍了 Claude Relay 系统中支持的各种 AI 模型及其参数配置。

## 目录

- [支持的模型类型](#支持的模型类型)
- [Claude 官方模型](#claude-官方模型)
- [OpenAI 兼容模型](#openai-兼容模型)
- [Google Gemini 模型](#google-gemini-模型)
- [魔搭社区模型](#魔搭社区模型)
- [参数映射规则](#参数映射规则)
- [路由配置策略](#路由配置策略)
- [模型选择指南](#模型选择指南)

## 支持的模型类型

Claude Relay 系统支持以下四种主要模型类型：

| 类型 | 描述 | 转换器 | 典型用例 |
|------|------|--------|----------|
| Claude 官方模型 | Anthropic Claude 系列模型 | 无需转换 | 通用对话、编程、分析 |
| OpenAI 兼容模型 | GPT 系列及兼容 API | claude-to-openai | 编程、逻辑推理 |
| Google Gemini 模型 | Google AI Studio Gemini 系列 | claude-to-gemini | 多模态、思考推理 |
| 魔搭社区模型 | 阿里云魔搭社区开源模型 | claude-to-openai | 中文理解、成本优化 |

## Claude 官方模型

### Claude 3.5 系列

| 模型名称 | 上下文窗口 | 最大输出 | 特色功能 | 适用场景 |
|----------|------------|----------|----------|----------|
| `claude-3-5-sonnet-20241022` | 200K | 8K | 平衡性能与成本 | 通用任务、编程 |
| `claude-3-5-haiku-20241022` | 200K | 8K | 快速响应 | 轻量级任务、实时交互 |
| `claude-3-opus-20240229` | 200K | 4K | 最强性能 | 复杂推理、创意写作 |

### 核心参数

```typescript
{
  model: "claude-3-5-sonnet-20241022",
  max_tokens: 8192,           // 最大输出 tokens
  temperature: 0.7,            // 创造性 (0.0-1.0)
  top_p: 0.95,               // 核采样 (0.0-1.0)
  top_k: -1,                 // 仅限 Gemini
  stop_sequences: ["</end>"], // 停止序列
  stream: true,               // 流式响应
  thinking: false             // 思考模式 (Claude 3.5)
}
```

## OpenAI 兼容模型

### GPT 系列

| 模型名称 | 上下文窗口 | 最大输出 | 特色功能 | 适用场景 |
|----------|------------|----------|----------|----------|
| `gpt-4-turbo` | 128K | 4K | 强大推理能力 | 复杂问题解决 |
| `gpt-4o` | 128K | 4K | 多模态支持 | 图像理解、编程 |
| `gpt-4o-mini` | 128K | 16K | 成本优化 | 轻量级任务 |
| `gpt-3.5-turbo` | 16K | 4K | 快速响应 | 简单对话、分类 |

### 参数转换规则

Claude → OpenAI 参数映射：

| Claude 参数 | OpenAI 参数 | 说明 |
|-------------|-------------|------|
| `max_tokens` | `max_completion_tokens` | 最大输出 tokens |
| `temperature` | `temperature` | 创造性 (0.0-2.0) |
| `top_p` | `top_p` | 核采样 (0.0-1.0) |
| `stop_sequences` | `stop` | 停止序列 |
| `tools` | `tools` | 工具调用 |
| `tool_choice` | `tool_choice` | 工具选择策略 |

### 示例配置

```typescript
// OpenAI 兼容 API 配置
{
  name: "Custom OpenAI Service",
  type: "openai",
  endpoint: "https://api.openai.com/v1/chat/completions",
  models: ["gpt-4-turbo", "gpt-4o", "gpt-3.5-turbo"],
  transformer: "claude-to-openai"
}
```

## Google Gemini 模型

### Gemini 2.5 系列

| 模型名称 | 上下文窗口 | 最大输出 | 特色功能 | 适用场景 |
|----------|------------|----------|----------|----------|
| `gemini-2.5-pro` | 1M | 8K | 思考链推理 | 复杂问题、科学研究 |
| `gemini-2.5-flash` | 1M | 8K | 快速响应 | 实时应用、批量处理 |
| `gemini-2.5-flash-lite` | 1M | 8K | 成本优化 | 简单任务、高频调用 |

### 参数转换规则

Claude → Gemini 参数映射：

| Claude 参数 | Gemini 参数 | 说明 |
|-------------|-------------|------|
| `max_tokens` | `maxOutputTokens` | 最大输出 tokens |
| `temperature` | `temperature` | 创造性 (0.0-2.0) |
| `top_p` | `topP` | 核采样 (0.0-1.0) |
| `top_k` | `topK` | 采样数量 (Gemini 专有) |
| `stop_sequences` | `stopSequences` | 停止序列 |
| `thinking` | `thinkingConfig` | 思考配置 |

### 思考模式配置

```typescript
// Gemini 思考模式
{
  thinkingConfig: {
    includeThoughts: true,  // 包含思考过程
    thinkingBudget: -1      // 自动预算
  }
}
```

## 魔搭社区模型

### Qwen 系列

| 模型名称 | 上下文窗口 | 最大输出 | 特色功能 | 适用场景 |
|----------|------------|----------|----------|----------|
| `Qwen/Qwen3-Coder-480B-A35B-Instruct` | 32K | 8K | 编程专用 | 代码生成、调试 |
| `Qwen/Qwen2.5-72B-Instruct` | 128K | 8K | 中文优化 | 中文对话、创作 |
| `Qwen/Qwen2.5-32B-Instruct` | 128K | 8K | 平衡性能 | 通用任务 |

### 预设配置

```typescript
// 魔搭社区预设
{
  name: "魔搭社区",
  type: "openai",
  endpoint: "https://api-inference.modelscope.cn/v1/chat/completions",
  models: ["Qwen/Qwen3-Coder-480B-A35B-Instruct"],
  transformer: "claude-to-openai"
}
```

## 参数映射规则

### 通用参数

所有模型类型都支持以下基础参数：

| 参数 | 类型 | 范围 | 默认值 | 说明 |
|------|------|------|--------|------|
| `model` | string | - | - | 模型名称 |
| `max_tokens` | number | 1-200K | 4096 | 最大输出 tokens |
| `temperature` | number | 0.0-2.0 | 0.7 | 创造性控制 |
| `top_p` | number | 0.0-1.0 | 0.95 | 核采样 |
| `stream` | boolean | true/false | false | 流式响应 |
| `system` | string/object | - | - | 系统提示词 |

### Claude 专有参数

| 参数 | 类型 | 范围 | 默认值 | 说明 |
|------|------|------|--------|------|
| `top_k` | number | 0-500 | -1 | 仅限 Gemini |
| `stop_sequences` | string[] | - | - | 停止序列 |
| `tools` | Tool[] | - | - | 工具定义 |
| `tool_choice` | string/object | - | "auto" | 工具选择策略 |
| `thinking` | boolean | true/false | false | 思考模式 |

### 工具调用参数

```typescript
// 工具定义示例
{
  name: "calculator",
  description: "执行数学计算",
  input_schema: {
    type: "object",
    properties: {
      expression: {
        type: "string",
        description: "数学表达式"
      }
    },
    required: ["expression"]
  }
}

// 工具选择策略
"auto" | "none" | {
  type: "tool",
  name: "calculator"
}
```

## 路由配置策略

### 智能路由规则

系统支持基于场景的智能模型选择：

| 场景类型 | 触发条件 | 推荐模型 | 配置示例 |
|----------|----------|----------|----------|
| 默认 | 无特殊条件 | 平衡模型 | `rules.default` |
| 长上下文 | tokens > 60K | 长上下文模型 | `rules.longContext` |
| 后台任务 | model 包含 "haiku" | 轻量级模型 | `rules.background` |
| 思考推理 | `thinking: true` | 推理模型 | `rules.think` |
| 网络搜索 | 工具包含 web_search | 搜索优化模型 | `rules.webSearch` |

### 路由配置示例

```typescript
{
  name: "生产环境路由配置",
  description: "根据场景自动选择最优模型",
  rules: {
    default: {
      providerId: "claude-official",
      model: "claude-3-5-sonnet-20241022"
    },
    longContext: {
      providerId: "google",
      model: "gemini-2.5-pro"
    },
    background: {
      providerId: "claude-official", 
      model: "claude-3-5-haiku-20241022"
    },
    think: {
      providerId: "google",
      model: "gemini-2.5-pro"
    },
    webSearch: {
      providerId: "openai",
      model: "gpt-4o"
    }
  },
  config: {
    longContextThreshold: 60000  // 长上下文阈值
  }
}
```

### 长上下文阈值配置

| 应用类型 | 推荐阈值 | 说明 |
|----------|----------|------|
| 文档分析 | 100K | 处理长文档、报告 |
| 代码审查 | 60K | 大型项目代码分析 |
| 对话总结 | 40K | 长对话历史处理 |
| 实时应用 | 20K | 保持响应速度 |

## 模型选择指南

### 性能对比

| 维度 | Claude 3.5 | GPT-4 Turbo | Gemini 2.5 Pro | Qwen 系列 |
|------|------------|-------------|----------------|------------|
| 推理能力 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 编程能力 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 中文理解 | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 多模态 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| 响应速度 | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 成本效益 | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

### 场景推荐

#### 编程开发
- **首选**: Claude 3.5 Sonnet (代码理解、调试)
- **备选**: Qwen Coder (编程专用)
- **复杂逻辑**: GPT-4 Turbo

#### 中文应用
- **首选**: Qwen 2.5 系列 (中文优化)
- **备选**: Claude 3.5 (多语言支持)
- **成本敏感**: 魔搭社区模型

#### 实时应用
- **首选**: Claude 3.5 Haiku (快速响应)
- **备选**: Gemini 2.5 Flash (高吞吐)
- **简单任务**: GPT-3.5 Turbo

#### 复杂推理
- **首选**: Gemini 2.5 Pro (思考链)
- **备选**: Claude 3.5 Sonnet (深度推理)
- **学术研究**: GPT-4 Turbo

#### 多模态任务
- **首选**: GPT-4o (图像理解)
- **备选**: Claude 3.5 Sonnet (图文混合)
- **视频分析**: Gemini 2.5 Pro

### 成本优化策略

1. **智能路由**: 根据任务复杂度选择合适模型
2. **模型降级**: 非关键任务使用轻量级模型
3. **缓存机制**: 相似问题复用结果
4. **批量处理**: 合并小请求减少调用次数
5. **区域优化**: 选择就近的服务节点

### 最佳实践

1. **参数调优**
   - 创造性任务：`temperature: 0.8-1.0`
   - 事实性任务：`temperature: 0.1-0.3`
   - 代码生成：`temperature: 0.2-0.4`

2. **上下文管理**
   - 及时清理无关历史
   - 使用摘要压缩长对话
   - 合理设置 `max_tokens`

3. **错误处理**
   - 实现重试机制
   - 设置超时限制
   - 准备备用模型

4. **监控优化**
   - 跟踪 token 使用量
   - 监控响应时间
   - 分析成功率指标

---

## 附录

### API 端点

- **Claude 代理**: `POST /v1/messages`
- **健康检查**: `GET /v1/health`
- **模型管理**: `GET/POST /api/admin/models`

### 配置文件位置

- 路由配置: `shared/types/admin/routes.ts`
- 供应商配置: `shared/constants/admin/providers.ts`
- 转换器实现: `packages/backend/src/services/proxy/transformers/`

### 相关文档

- [部署指南](deployment.md)
- [开发指南](development.md)
- [API 文档](api.md)