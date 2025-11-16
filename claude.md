# Dynos - 动态 Workers 代码库文档

## 项目概述

**Dynos** 是一个展示 Cloudflare Workers Loaders 特性的演示项目，展示了如何在运行时动态创建和执行 Workers。这个项目探索了在边缘计算环境中按需创建具有自定义模块、环境绑定和服务集成的 Workers 的能力。

**项目类型**: Cloudflare Workers 边缘计算应用
**主要语言**: TypeScript
**运行环境**: Cloudflare Workers Runtime
**开发工具**: Vite + Wrangler + Biome

---

## 核心功能

### 1. 动态 Worker 创建
- 使用 `LOADER` 绑定在运行时以编程方式创建 Workers
- 每个请求可以创建带有唯一标识符的独立 Worker 实例
- 动态 Worker 可以有自定义的模块、环境绑定和配置

### 2. 自定义模块系统
- 动态 Worker 可以定义多个内联 JavaScript 模块
- 模块之间可以相互导入（如 `import bar from "./bar.js"`）
- 支持 ES 模块和 Node.js 内置模块（`node:util` 等）

### 3. 环境绑定
- **TEXT**: 字符串类型的环境变量
- **JSON**: 复杂的 JSON 对象绑定
- **exposed**: 通过 `ctx.exports` 暴露的主 Worker 服务

### 4. 服务集成
- 主 Worker 通过 `WorkerEntrypoint` 类暴露服务
- 演示项目包含两个暴露的服务：
  - `ExposeSomeFunctions`: 包含 `addNumbers()` 和 `spongeBobText()` 工具函数
  - `globalOutbound`: 控制网络访问和 fetch 行为

### 5. 网络控制
- 自定义 `globalOutbound` fetch 处理器拦截所有出站请求
- 可以阻止、修改或重定向网络请求
- 示例：阻止对 `example.com/sub-path` 的请求，返回 403 状态

### 6. Node.js 兼容性
- 完全支持 Node.js 内置模块
- 示例使用：`util.isDeepStrictEqual()` 进行深度相等性检查

---

## 技术栈

### 运行时与框架
- **运行时**: Cloudflare Workers（边缘计算平台）
- **语言**: TypeScript 5.9.3
- **模块系统**: ES Modules (ESM)
- **兼容性标志**: `nodejs_compat`, `enable_ctx_exports`

### 构建工具
- **构建打包器**: Vite 7.2.2
- **Workers CLI**: Wrangler 4.46.0
- **转译器**: Babel（通过 Vite + Cloudflare 插件）

### 开发工具
- **代码检查**: Biome 2.3.4 - 高性能 linter 和 formatter
- **类型检查**: TypeScript 编译器（严格模式）
- **类型定义**: `@cloudflare/workers-types` 4.20251107.0

### 依赖库
- **React**: 19.2.0（已安装但核心功能未使用）
- **React DOM**: 19.2.0

---

## 目录结构

```
dynos/
├── src/
│   └── index.ts                    # 主 Worker 入口点
├── public/
│   └── favicon.ico                 # 静态资源
├── package.json                    # 项目依赖
├── package-lock.json               # 依赖锁定文件
├── wrangler.jsonc                  # Cloudflare Workers 配置
├── tsconfig.json                   # TypeScript 配置
├── vite.config.ts                  # Vite 构建配置
├── biome.json                       # Biome linter 配置
├── env.d.ts                         # 生成的类型定义
├── README.md                        # 项目文档
└── .gitignore                       # Git 忽略规则
```

---

## 关键文件详解

### src/index.ts
**作用**: 主 Worker 入口点和应用程序核心

**核心组件**:

1. **fetch() 处理器** (第 17-106 行)
   - 接收 HTTP 请求
   - 通过 LOADER 创建动态 Worker
   - 动态 Worker 定义包含：
     - 兼容性设置
     - 自定义模块（`foo.js`, `bar.js`）
     - 环境绑定
     - 全局出站控制

2. **ExposeSomeFunctions 类** (第 109-120 行)
   - 导出的服务，提供 RPC 方法
   - `addNumbers(a, b)`: 数字相加
   - `spongeBobText(text)`: 随机大小写文本转换

3. **globalOutbound 对象** (第 122-139 行)
   - 网络 fetch 拦截器
   - 实现安全规则（阻止特定路径）

**关键代码片段**:
```typescript
// 动态 Worker 创建 (index.ts:20)
const worker = env.LOADER.get(`${url.pathname}-${Math.random()}`, () => {
  return {
    compatibilityDate: "2025-06-01",
    compatibilityFlags: ["nodejs_compat"],
    mainModule: "foo.js",
    modules: {
      "foo.js": `/* 动态 Worker 代码 */`,
      "bar.js": `export default 123;`,
    },
    env: {
      TEXT: `环境变量`,
      JSON: { /* JSON 对象 */ },
      exposed: ctx.exports.ExposeSomeFunctions(),
    },
    globalOutbound: env.globalOutbound,
  };
});
```

### wrangler.jsonc
**作用**: Cloudflare Workers 部署和功能配置

**关键配置**:
- `compatibility_date`: "2025-11-05" - 确定 API 兼容性
- `compatibility_flags`: 启用 Node.js 兼容和 ctx.exports
- `worker_loaders`: 配置 LOADER 绑定
- `services`: 定义 globalOutbound 和 ExposeSomeFunctions 服务绑定

### package.json
**作用**: 项目元数据和依赖管理

**可用命令**:
- `npm start`: 启动 Vite 开发服务器
- `npm run types`: 生成 Wrangler 类型定义
- `npm run check`: 运行 Biome linter 和 TypeScript 检查

### tsconfig.json
**作用**: TypeScript 编译器配置

**关键设置**:
- `target`: "esnext" - 现代 JavaScript
- `module`: "esnext" - ES 模块
- `strict`: true - 严格类型检查
- `types`: 包含 `@cloudflare/workers-types` 和 `node`

---

## 架构设计

### 边缘计算模式
- 利用 Cloudflare 全球边缘网络实现低延迟请求处理
- 动态 Worker 创建允许运行时自定义，无需重新部署

### 入口点架构
```
主 Worker (index.ts)
  ├── fetch() 处理器
  │   └── 动态创建 Worker
  │       ├── 自定义模块 (foo.js, bar.js)
  │       ├── 环境绑定 (TEXT, JSON, exposed)
  │       └── 全局出站控制
  │
  ├── ExposeSomeFunctions (WorkerEntrypoint)
  │   ├── addNumbers()
  │   └── spongeBobText()
  │
  └── globalOutbound
      └── fetch() 拦截器
```

### 模块组合
- 动态 Worker 可以由多个内联模块组成
- 支持单个请求生命周期内的模块化代码组织

### 网络隔离
- `globalOutbound` 为所有网络请求提供安全边界
- 出站 fetch 行为的集中控制点

---

## 核心工作流程

### 1. 请求到达主 Worker
```typescript
// src/index.ts:17
async fetch(request: Request, env: Env, ctx: ExecutionContext)
```

### 2. 创建动态 Worker
```typescript
// src/index.ts:20
const worker = env.LOADER.get(`${url.pathname}-${Math.random()}`, () => {
  // Worker 配置
});
```

### 3. 动态 Worker 执行
动态 Worker 内部可以：
- 导入 Node.js 内置模块 (`node:util`)
- 导入自定义模块 (`./bar.js`)
- 访问环境绑定 (`env.TEXT`, `env.JSON`)
- 调用暴露的服务 (`env.exposed.addNumbers()`)
- 发起网络请求（受 `globalOutbound` 控制）

### 4. 响应返回
```typescript
// src/index.ts:105
return await defaultEntrypoint.fetch(request);
```

---

## 使用场景

1. **插件系统**: 动态代码执行，实现可扩展应用
2. **用户脚本**: 安全执行用户提供的代码
3. **微服务**: 按需服务创建
4. **A/B 测试**: 动态功能切换
5. **代码沙箱**: 隔离的执行环境
6. **多租户**: 每个租户独立的 Worker 实例
7. **边缘函数**: 在全球边缘节点上执行自定义逻辑

---

## 开发指南

### 本地开发
```bash
# 安装依赖
npm install

# 启动开发服务器
npm start

# 类型检查和代码检查
npm run check
```

### 部署
```bash
# 使用 Wrangler 部署
wrangler deploy
```

### 添加新的暴露服务
1. 在 `src/index.ts` 中创建新的 `WorkerEntrypoint` 类
2. 在 `wrangler.jsonc` 的 `services` 数组中添加服务绑定
3. 在动态 Worker 的 `env` 中引用服务

示例:
```typescript
// 1. 定义服务
export class MyNewService extends WorkerEntrypoint {
  async myMethod() {
    return "Hello!";
  }
}

// 2. 在 wrangler.jsonc 中添加
{
  "binding": "MyNewService",
  "service": "test-dynos",
  "entrypoint": "MyNewService"
}

// 3. 在动态 Worker 中使用
env: {
  myService: ctx.exports.MyNewService(),
}
```

### 自定义网络控制
修改 `globalOutbound.fetch()` 函数以实现自定义规则：

```typescript
// src/index.ts:122
export const globalOutbound = {
  fetch: async (input, init) => {
    const url = new URL(input);

    // 添加自定义规则
    if (url.hostname === "blocked-site.com") {
      return new Response("Blocked", { status: 403 });
    }

    return fetch(input, init);
  },
};
```

---

## 安全考虑

1. **隔离执行**: 动态 Worker 在隔离环境中运行
2. **网络控制**: 通过 globalOutbound 控制网络访问
3. **环境绑定**: 提供对资源的受控访问
4. **服务调用**: 经过身份验证和授权的服务调用
5. **无状态设计**: 每个请求创建新的 Worker 实例

---

## 注意事项

1. **性能**: 动态 Worker 创建有轻微的性能开销
2. **内存**: 每个动态 Worker 占用独立的内存空间
3. **兼容性**: 需要 Cloudflare Workers 的最新功能支持
4. **调试**: 动态 Worker 的日志会输出到控制台
5. **限制**: 受 Cloudflare Workers 的资源限制约束

---

## 扩展可能性

1. **持久化存储**: 集成 Durable Objects 或 KV 存储
2. **消息队列**: 使用 Queues 进行异步处理
3. **WebSocket**: 实现实时通信
4. **定时任务**: 使用 Cron Triggers 定期执行
5. **分析追踪**: 集成 Analytics Engine

---

## 相关资源

- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [Worker Loaders 文档](https://developers.cloudflare.com/workers/runtime-apis/loaders/)
- [Wrangler CLI 文档](https://developers.cloudflare.com/workers/wrangler/)
- [TypeScript 文档](https://www.typescriptlang.org/)

---

## 许可证

ISC License - 详见 package.json

---

*此文档由 Claude 生成，基于对 Dynos 代码库的全面分析。*
