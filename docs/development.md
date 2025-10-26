# 开发指南

本文档提供了 Claude Relay 系统的完整开发指南。

## 目录

- [环境搭建](#环境搭建)
- [项目结构](#项目结构)
- [开发工作流](#开发工作流)
- [代码规范](#代码规范)
- [测试指南](#测试指南)
- [调试技巧](#调试技巧)
- [性能优化](#性能优化)
- [常见问题](#常见问题)

## 环境搭建

### 前置要求

- Node.js 18+ 
- Bun 1.0+
- Git
- VS Code (推荐)

### 克隆项目

```bash
git clone https://github.com/your-username/claude-relay.git
cd claude-relay
```

### 安装依赖

```bash
npm install
```

### 环境配置

创建本地环境变量文件：

```bash
# 后端环境变量 (packages/backend/.env)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-secure-password
CLAUDE_CLIENT_ID=your_claude_client_id  # 可选
CLAUDE_CLIENT_SECRET=your_claude_client_secret  # 可选

# 前端环境变量 (packages/frontend/.env)
NUXT_PUBLIC_API_BASE_URL=http://localhost:8787
```

### 启动开发服务器

```bash
# 启动后端开发服务器
npm run dev:backend

# 启动前端开发服务器 (新终端)
npm run dev:frontend
```

访问地址：
- 前端: http://localhost:3000/admin
- 后端: http://localhost:8787

## 项目结构

```
claude-relay/
├── packages/
│   ├── frontend/              # Nuxt 4 前端应用
│   │   ├── composables/       # Vue 组合式函数
│   │   ├── components/        # Vue 组件
│   │   ├── layouts/          # 布局组件
│   │   ├── pages/            # 页面组件
│   │   └── nuxt.config.ts    # Nuxt 配置
│   └── backend/               # Hono 后端应用
│       ├── src/
│       │   ├── routes/       # API 路由
│       │   ├── services/     # 业务逻辑
│       │   ├── repositories/ # 数据访问层
│       │   ├── middleware/   # 中间件
│       │   ├── constants/    # 常量定义
│       │   └── types/        # 类型定义
│       └── test/              # 集成测试
├── shared/                     # 共享代码
│   └── types/                 # 共享类型定义
├── docs/                      # 项目文档
└── .github/workflows/         # CI/CD 配置
```

### 核心模块说明

#### 后端架构

```
src/
├── routes/                    # API 路由层
│   ├── index.ts              # 主路由入口
│   ├── admin/                # 管理后台路由
│   └── proxy/                # Claude API 代理路由
├── services/                 # 业务逻辑层
│   ├── admin/                # 管理服务
│   ├── proxy/                # 代理服务
│   │   ├── engines/          # 引擎抽象
│   │   └── transformers/     # 格式转换器
│   └── key-pool/             # 密钥池管理
├── repositories/             # 数据访问层
├── middleware/               # 中间件
└── types/                   # 类型定义
```

#### 前端架构

```
composables/                 # 状态管理和 API 调用
├── useAuth.ts              # 认证状态
├── useProviders.ts         # 供应商管理
├── useModelSelection.ts     # 模型选择
├── useKeyPool.ts           # 密钥池管理
└── useRouteConfigs.ts      # 路由配置
```

## 开发工作流

### 分支策略

- `main` - 生产环境分支
- `develop` - 开发环境分支  
- `feature/*` - 功能开发分支
- `hotfix/*` - 紧急修复分支

### 提交规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```bash
# 功能开发
git commit -m "feat: 添加新的供应商管理功能"

# 问题修复
git commit -m "fix: 修复密钥池状态更新问题"

# 文档更新
git commit -m "docs: 更新 API 文档"

# 代码重构
git commit -m "refactor: 重构代理服务架构"
```

### 开发流程

1. **创建功能分支**
```bash
git checkout -b feature/new-provider-management
```

2. **开发和测试**
```bash
# 运行类型检查
npm run type-check

# 运行代码检查
npm run lint

# 运行集成测试
npm run test:backend
```

3. **提交代码**
```bash
git add .
git commit -m "feat: 添加新的供应商管理功能"
git push origin feature/new-provider-management
```

4. **创建 Pull Request**
- 填写详细的 PR 描述
- 关联相关的 Issue
- 等待代码审查

### 构建和部署

```bash
# 构建所有包
npm run build:all

# 部署到 Cloudflare Workers
npm run deploy:all
```

## 代码规范

### TypeScript 规范

#### 类型定义

```typescript
// 使用 interface 定义对象类型
interface User {
  id: string
  name: string
  email: string
}

// 使用 type 定义联合类型或复杂类型
type Status = 'active' | 'inactive' | 'pending'
type ApiResponse<T> = {
  success: boolean
  data: T
  error?: string
}
```

#### 函数定义

```typescript
// 使用箭头函数和明确的返回类型
const getUserById = async (id: string): Promise<User | null> => {
  const user = await userRepository.findById(id)
  return user
}

// 类方法定义
export class UserService {
  async createUser(userData: CreateUserRequest): Promise<User> {
    return await this.userRepository.create(userData)
  }
}
```

#### 错误处理

```typescript
// 使用 HTTPException 处理 API 错误
import { HTTPException } from 'hono/http-exception'

export const getUserHandler = async (c: Context) => {
  const { id } = c.req.param()
  
  if (!id) {
    throw new HTTPException(400, { message: '用户 ID 不能为空' })
  }
  
  const user = await userService.getUserById(id)
  if (!user) {
    throw new HTTPException(404, { message: '用户不存在' })
  }
  
  return c.json({ success: true, data: user })
}
```

### 命名规范

#### 文件命名

- 使用 kebab-case: `user-service.ts`, `key-pool-manager.ts`
- 测试文件添加 `.test.ts` 后缀
- 类型定义文件使用 `.ts` 后缀

#### 变量和函数命名

```typescript
// 变量使用 camelCase
const userName = 'john'
const isActive = true

// 函数使用 camelCase，动词开头
const getUserById = (id: string) => {}
const handleSubmit = () => {}

// 常量使用 UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3
const DEFAULT_TIMEOUT = 5000

// 类名使用 PascalCase
class UserService {}
class KeyPoolManager {}
```

### 注释规范

#### JSDoc 注释

```typescript
/**
 * 用户服务类
 * 处理用户相关的业务逻辑
 */
export class UserService {
  /**
   * 根据用户 ID 获取用户信息
   * @param userId - 用户 ID
   * @returns 用户信息，如果不存在返回 null
   * @throws {ValidationError} 当用户 ID 无效时
   */
  async getUserById(userId: string): Promise<User | null> {
    // 实现逻辑
  }
}
```

#### 行内注释

```typescript
// 检查用户权限
if (!user.hasPermission('admin')) {
  throw new ForbiddenError('权限不足')
}

// TODO: 优化这个查询性能
const users = await userRepository.findAll()
```

## 测试指南

### 测试架构

项目使用 Vitest 进行集成测试，专注于 API 端点和完整功能验证。

```
test/
├── integration/              # 集成测试
│   └── services/
│       ├── proxy/           # 代理服务测试
│       └── admin/           # 管理服务测试
├── helpers/                 # 测试辅助函数
└── setup/                   # 测试环境设置
```

### 编写测试

#### 测试文件结构

```typescript
// test/integration/services/proxy/claude-proxy.test.ts
import { describe, test, expect, beforeEach } from 'vitest'
import { createTestApp, createTestRequest } from '../../../helpers'

describe('Claude Proxy 集成测试', () => {
  let testApp: ReturnType<typeof createTestApp>

  beforeEach(() => {
    testApp = createTestApp()
  })

  test('健康检查', async () => {
    const request = createTestRequest('/v1/health')
    const response = await testApp.request(request)
    
    expect(response.status).toBe(200)
    
    const data = await response.json()
    expect(data.status).toBe('healthy')
  })
})
```

#### 测试辅助函数

```typescript
// test/helpers/index.ts
import { Hono } from 'hono'
import { createApp } from '../../packages/backend/src/app'

export function createTestApp() {
  const app = createApp({ testMode: true })
  return app
}

export function createTestRequest(
  path: string,
  options: RequestInit = {}
): Request {
  const url = `http://localhost:8787${path}`
  return new Request(url, {
    headers: {
      'Content-Type': 'application/json',
      ...options.headers
    },
    ...options
  })
}
```

### 运行测试

```bash
# 运行所有测试
npm run test:backend

# 运行特定测试文件
npm run test:backend claude-proxy.test.ts

# 监听模式运行测试
npm run test:backend:watch

# 启动 Vitest UI
npm run test:backend:ui

# 生成覆盖率报告
npm run test:backend:coverage
```

### 测试最佳实践

1. **测试真实场景**: 模拟真实的用户请求和业务流程
2. **使用测试数据**: 准备标准化的测试数据集
3. **独立测试**: 每个测试应该独立运行，不依赖其他测试
4. **清理状态**: 每个测试后清理数据状态
5. **错误测试**: 测试各种错误情况和边界条件

```typescript
test('错误处理：无效的 API Key', async () => {
  const request = createTestRequest('/v1/messages', {
    method: 'POST',
    headers: {
      'x-api-key': 'invalid-key'
    },
    body: JSON.stringify({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 100,
      messages: [{ role: 'user', content: 'Hello' }]
    })
  })

  const response = await testApp.request(request)
  expect(response.status).toBe(401)

  const error = await response.json()
  expect(error.error.type).toBe('authentication_error')
})
```

## 调试技巧

### 后端调试

#### 使用 console.log

```typescript
export class ModelRouterService {
  async selectModel(request: MessageCreateParamsBase, routeConfig: RouteConfig): Promise<ModelTarget> {
    console.log('🔍 模型路由请求:', {
      model: request.model,
      thinking: request.thinking,
      toolCount: request.tools?.length
    })

    // 业务逻辑...
    
    console.log('✅ 选择的模型:', selectedTarget)
    return selectedTarget
  }
}
```

#### 使用 VS Code 调试器

创建 `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Backend",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/packages/backend/src/index.ts",
      "outFiles": ["${workspaceFolder}/packages/backend/dist/**/*.js"],
      "runtimeArgs": ["--loader", "ts-node/esm"],
      "env": {
        "NODE_ENV": "development"
      },
      "console": "integratedTerminal"
    }
  ]
}
```

#### 使用 Wrangler 调试

```bash
# 使用 Wrangler 本地开发模式
npm run dev:backend:wrangler

# 查看实时日志
wrangler tail

# 部署到预览环境测试
wrangler deploy --env preview
```

### 前端调试

#### Vue DevTools

安装 Vue DevTools 浏览器扩展，调试 Vue 组件状态和响应式数据。

#### 网络请求调试

```typescript
// 在 composables 中添加调试日志
export const useProviders = () => {
  const { $fetch } = useNuxtApp()
  
  const getProviders = async () => {
    console.log('🔄 获取供应商列表...')
    
    try {
      const response = await $fetch<ApiResponse<Provider[]>>('/api/admin/providers')
      console.log('✅ 供应商数据:', response.data)
      return response.data
    } catch (error) {
      console.error('❌ 获取供应商失败:', error)
      throw error
    }
  }
  
  return { getProviders }
}
```

### 数据库调试

#### KV 数据查看

```typescript
// 添加调试端点查看 KV 数据
app.get('/debug/kv/:key', async (c) => {
  const key = c.req.param('key')
  const value = await c.env.CLAUDE_RELAY_ADMIN_KV.get(key)
  
  return c.json({
    key,
    value: value ? JSON.parse(value) : null
  })
})
```

#### 数据清理

```typescript
// 开发环境数据清理工具
export const clearDevData = async (kv: KVNamespace) => {
  if (process.env.NODE_ENV !== 'development') {
    throw new Error('只能在开发环境清理数据')
  }
  
  const keys = await kv.list()
  for (const key of keys.keys) {
    await kv.delete(key.name)
  }
  
  console.log('🧹 开发数据已清理')
}
```

## 性能优化

### 后端优化

#### 缓存策略

```typescript
// 使用内存缓存优化频繁查询
class ProviderService {
  private cache = new Map<string, Provider[]>()
  private cacheTimeout = 5 * 60 * 1000 // 5分钟

  async getProviders(): Promise<Provider[]> {
    const cacheKey = 'providers'
    const cached = this.cache.get(cacheKey)
    
    if (cached && Date.now() - cached.timestamp < this.cacheTimeout) {
      return cached.data
    }
    
    const providers = await this.providerRepository.getAll()
    this.cache.set(cacheKey, {
      data: providers,
      timestamp: Date.now()
    })
    
    return providers
  }
}
```

#### 并发处理

```typescript
// 并发处理多个请求
export class KeyPoolManager {
  async checkMultipleKeys(keyIds: string[]): Promise<KeyStatus[]> {
    const promises = keyIds.map(keyId => this.checkKey(keyId))
    const results = await Promise.allSettled(promises)
    
    return results.map((result, index) => ({
      keyId: keyIds[index],
      status: result.status === 'fulfilled' ? 'healthy' : 'failed',
      error: result.status === 'rejected' ? result.reason : null
    }))
  }
}
```

#### 数据库优化

```typescript
// 批量操作减少 KV 调用
export class UserRepository {
  async updateMultipleUsers(updates: Array<{ id: string, data: Partial<User> }>): Promise<void> {
    const promises = updates.map(({ id, data }) => 
      this.kv.put(`user:${id}`, JSON.stringify(data))
    )
    
    await Promise.all(promises)
  }
}
```

### 前端优化

#### 组件懒加载

```typescript
// pages/admin/providers.vue
<script setup>
// 懒加载组件
const ProviderForm = defineAsyncComponent(() => import('~/components/ProviderForm.vue'))
const ProviderList = defineAsyncComponent(() => import('~/components/ProviderList.vue'))
</script>
```

#### 数据预加载

```typescript
// 使用 useFetch 预加载数据
export const useProviders = () => {
  const { data: providers, pending, error } = useFetch<Provider[]>('/api/admin/providers', {
    key: 'providers',
    server: true  // 服务端预加载
  })
  
  return { providers, pending, error }
}
```

#### 防抖和节流

```typescript
// 搜索输入防抖
const searchQuery = ref('')
const debouncedQuery = refDebounced(searchQuery, 300)

watch(debouncedQuery, (newQuery) => {
  if (newQuery) {
    searchProviders(newQuery)
  }
})
```

## 常见问题

### 开发环境问题

#### Q: 后端启动失败，提示端口被占用
```bash
# 查找占用端口的进程
lsof -i :8787

# 杀死进程
kill -9 <PID>

# 或者使用不同端口
PORT=8788 npm run dev:backend
```

#### Q: 前端无法连接后端 API
检查环境变量配置：
```bash
# packages/frontend/.env
NUXT_PUBLIC_API_BASE_URL=http://localhost:8787
```

#### Q: KV 数据在开发环境不持久化
开发环境使用内存存储，重启后数据会丢失。使用 Wrangler 模式可以获得持久化存储：
```bash
npm run dev:backend:wrangler
```

### 代码问题

#### Q: TypeScript 类型错误
确保共享类型正确导入：
```typescript
// 正确的导入方式
import type { Provider } from '../../../../../shared/types/admin/providers'
```

#### Q: 测试失败，提示认证错误
在测试中使用正确的认证头：
```typescript
const request = createTestRequest('/api/admin/providers', {
  headers: {
    'Authorization': 'Basic ' + btoa('admin:password')
  }
})
```

### 部署问题

#### Q: 部署后前端页面空白
检查 `NUXT_PUBLIC_API_BASE_URL` 环境变量是否正确设置为 Worker 域名。

#### Q: API 调用失败
确认以下配置：
1. KV namespace 已正确绑定
2. 环境变量已设置
3. 路由配置正确

### 性能问题

#### Q: 响应速度慢
1. 检查是否有不必要的数据库查询
2. 添加适当的缓存
3. 优化网络请求并发

#### Q: 内存使用过高
1. 检查是否有内存泄漏
2. 及时清理缓存数据
3. 避免存储大量数据在变量中

---

## 相关文档

- [部署指南](deployment.md)
- [API 文档](api.md)
- [模型参数](model-parameters.md)