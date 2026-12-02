# Node.js 与 Egg.js

## 先搞清楚几个概念

- **Node.js**：让 JavaScript 能运行在服务端的运行时。它不是语言，也不是框架。
- **单线程 + 事件循环**：Node 用一个主线程执行 JS，把网络、文件等耗时操作交给系统，完成后通过回调继续处理，所以适合高并发的 I/O 场景。
- **BFF**：Backend for Frontend，夹在前端和后端服务之间的中间层，专门为某个前端做接口聚合、裁剪和适配。
- **Egg.js**：阿里开源的 Node 框架，核心思想是“约定优于配置”，目录和职责有固定约定。
- **Controller**：接收请求、校验参数、组织返回结果。
- **Service**：写业务逻辑，可以被多个 Controller 复用。
- **Middleware**：请求链路上的拦截器，可以在进入 Controller 前后做事情。
- **Plugin**：可复用的功能模块，通常包含中间件、Service、配置等。
- **多进程**：Egg 启动一个 master、多个 worker，充分利用多核 CPU。

一个请求的大致链路：

```text
浏览器 → Nginx → Egg worker → Middleware → Router → Controller → Service → 后端服务/数据库
```

## 1. Node 一般用来做什么？前端为什么也要了解 Node？

**回答：** Node 主要用来写服务端程序，但在前端工作里更常见的用途是工具链和中间层。

常见用途：

1. **前端工具链**：Vite、Webpack、ESLint、脚手架、Mock 服务，底层都跑在 Node 上。
2. **BFF 中间层**：给前端聚合接口、裁剪字段、适配多端。
3. **服务端渲染**：SSR、SSG 的运行环境。
4. **脚本和自动化**：构建、部署、文件处理、CI 脚本。
5. **轻量服务**：内部工具、接口代理、文件上传服务。

前端了解 Node 的价值：

1. 能看懂构建配置和插件，出问题不只靠猜。
2. 能自己写 Mock、代理和联调工具。
3. 能承担 BFF，理解接口设计和鉴权。
4. 排查问题时能从前端追到服务端，定位更快。

## 2. 什么是 BFF？它解决什么问题？

**回答：** BFF 是给特定前端服务的中间层。前端不直接调多个后端服务，而是调 BFF，由 BFF 去聚合和适配。

```text
浏览器 → BFF → 用户服务
              → 订单服务
              → 商品服务
```

解决的问题：

1. **接口聚合**：一个页面要调三个接口，BFF 合成一个，减少请求次数。
2. **字段裁剪**：后端返回很多前端不需要的字段，BFF 只返回页面要用的。
3. **多端适配**：PC、H5、小程序需要的字段不同，可以各自有 BFF，或者在同一层做适配。
4. **鉴权统一**：在 BFF 统一校验登录态、透传 token、处理 401。
5. **协议转换**：后端是 gRPC 或内部协议，BFF 转成前端友好的 HTTP/JSON。
6. **缓存和降级**：在 BFF 做短缓存、超时控制和降级。

不该用 BFF 的场景：

1. 团队没有 Node 运维能力，多一层就多一个故障点。
2. 只是简单转发，没有聚合和适配需求。
3. 对性能和稳定性要求极高，又缺少完整的监控和压测。

## 3. Egg 的项目目录大概长什么样？Controller 和 Service 分别负责什么？

**回答：** Egg 用固定目录表达职责，减少配置。

```text
app/
├── controller/       # 接收请求
├── service/          # 业务逻辑
├── middleware/       # 中间件
├── schedule/         # 定时任务
├── router.js         # 路由
└── extend/           # 扩展 ctx、helper 等
config/
├── config.default.js
├── config.prod.js
└── plugin.js
```

Controller：

1. 读取 `ctx.params`、`ctx.query`、`ctx.request.body`。
2. 做基础参数校验。
3. 调用 Service。
4. 设置状态码和响应体。

Service：

1. 写业务逻辑，例如查询订单、计算价格。
2. 可以被多个 Controller 调用。
3. 通常不直接处理 HTTP 细节，方便复用和测试。

```js
// app/router.js
module.exports = (app) => {
  const { router, controller } = app
  router.get('/api/user/:id', controller.user.detail)
}
```

```js
// app/controller/user.js
const Controller = require('egg').Controller

class UserController extends Controller {
  async detail() {
    const { id } = this.ctx.params
    const user = await this.ctx.service.user.find(id)
    this.ctx.body = { code: 0, data: user }
  }
}

module.exports = UserController
```

```js
// app/service/user.js
const Service = require('egg').Service

class UserService extends Service {
  async find(id) {
    return this.ctx.model.User.findByPk(id)
  }
}

module.exports = UserService
```

## 4. 中间件和插件有什么区别？

**回答：** 中间件是请求链路上的一个处理函数，插件是一组能力的集合。

中间件：

1. 关注单次请求的“前后”处理，例如日志、鉴权、错误捕获、跨域。
2. 使用洋葱模型，`await next()` 之前的代码在进入 Controller 前执行，之后的代码在返回后执行。
3. 在 `config.default.js` 里通过 `middleware` 配置启用和顺序。

```js
// app/middleware/auth.js
module.exports = () => {
  return async function auth(ctx, next) {
    const token = ctx.get('authorization')
    if (!token) {
      ctx.status = 401
      ctx.body = { code: 401, message: '未登录' }
      return
    }
    await next()
  }
}
```

插件：

1. 是一个独立的功能包，可以包含中间件、Service、配置、扩展。
2. 例如数据库、Redis、跨域、模板引擎，通常以 npm 包形式接入。
3. 在 `config/plugin.js` 里声明启用。

**一句话区分：** 中间件是“请求链路上的一个环节”，插件是“可以包含多个环节的一整套能力”。

## 5. 用 Egg 写一个接口，大致流程是什么？

**回答：** 路由 → 中间件 → Controller → Service → 返回统一结构。

1. 在 `app/router.js` 注册路由。
2. 请求先经过全局中间件，例如日志、鉴权、错误处理。
3. Controller 读取参数并校验。
4. Controller 调用 Service 处理业务。
5. Service 访问数据库或后端接口。
6. Controller 按统一格式返回，例如 `{ code, data, message }`。
7. 出错时交给错误处理中间件，返回统一错误码。

```js
// app/controller/order.js
async create() {
  const { ctx } = this
  const { productId, count } = ctx.request.body

  ctx.validate(
    {
      productId: { type: 'string', required: true },
      count: { type: 'number', min: 1, required: true },
    },
    ctx.request.body,
  )

  const order = await ctx.service.order.create({ productId, count })
  ctx.body = { code: 0, data: order, message: 'ok' }
}
```

**注意：** 参数校验、权限校验和错误码统一，是接口层最容易被追问的三个点。

## 6. 前端工程里哪些地方会用到 Node？

**回答：** 除了服务端，前端日常工具几乎都跑在 Node 上。

1. **构建工具**：Vite、Webpack、Rollup 的配置和插件。
2. **脚手架**：创建项目、生成模板、批量修改文件。
3. **Mock 服务**：本地模拟接口，支持代理和延迟。
4. **CI/CD 脚本**：版本号生成、产物上传、通知。
5. **SSR**：Nuxt、Vite SSR 在 Node 里渲染页面。
6. **文件处理**：图片压缩、批量重命名、生成雪碧图。
7. **BFF**：接口聚合和鉴权。

**回答时举一个自己写过的脚本即可**，例如用 Node 读取目录生成路由配置，比空泛罗列更有说服力。

## 7. Egg 的多进程是怎么跑的？日志和定时任务怎么用？

**回答：** Egg 采用 master-worker 模型，一个 master 管理多个 worker，另有 agent 进程处理公共任务。

1. **master**：只负责管理和调度，不处理业务请求。
2. **worker**：真正处理 HTTP 请求的进程，数量通常和 CPU 核数相关。
3. **agent**：处理定时任务、公共连接等，避免每个 worker 重复执行。
4. **进程守护**：worker 异常退出后，master 会重新拉起。
5. **配置**：可以在 `config.default.js` 里设置 `workers` 数量。

日志：

1. `ctx.logger` 记录业务日志，带请求上下文。
2. `ctx.getLogger('name')` 创建自定义日志。
3. 常见分类有应用日志、错误日志、访问日志、agent 日志。
4. 生产环境要配置日志切割和保留时间，避免磁盘写满。

定时任务：

```js
// app/schedule/clean.js
module.exports = {
  schedule: {
    interval: '1h',
    type: 'worker', // 只在一个 worker 执行
  },
  async task(ctx) {
    await ctx.service.task.cleanExpired()
  },
}
```

**关键点：** 定时任务要避免多个 worker 重复执行，通常用 `type: 'worker'` 或加分布式锁。

## 8. 接口超时、鉴权透传、统一错误码一般怎么处理？

**回答：** 这三件事都适合放在 BFF 或接口层统一处理，不要散落在每个页面。

超时和重试：

1. 给后端请求设置超时时间，避免请求一直挂着。
2. 只对幂等请求做有限重试，例如查询；创建订单这类操作要谨慎。
3. 重试要有退避，并设置最大次数。
4. 超时后返回明确的错误码，前端好做提示和降级。

鉴权透传：

1. 前端登录后拿到 token 或 Cookie。
2. BFF 校验登录态，再把用户身份传给后端服务。
3. 不要直接把用户传来的用户 ID 当成可信身份，必须从 token 或会话里取。
4. 内部服务之间可以用签名或内网凭证，避免伪造。

统一错误码：

```js
// 统一响应结构
{
  code: 0,          // 0 表示成功
  data: {},
  message: 'ok'
}
```

1. 业务错误、参数错误、鉴权错误、系统错误分别有稳定的 code。
2. 错误处理中间件统一捕获异常，避免每个 Controller 都写 try/catch。
3. 日志里记录请求 ID，方便前后端一起排查。
4. 不要把堆栈和敏感信息直接返回给前端。

## 9. 接口怎么设计？REST 和 GraphQL 怎么选？

**回答：** 大多数业务接口用 REST 就够了，GraphQL 适合字段需求多变、多个端复用同一套接口的场景。

REST：

1. 用 URL 表示资源，用 HTTP 方法表示操作。
2. 结构简单，缓存和调试方便。
3. 缺点是容易返回过多或过少字段，复杂页面要多次请求。

GraphQL：

1. 前端声明需要哪些字段，一次请求拿到。
2. 适合多端、字段差异大的场景。
3. 缺点是服务端实现和权限控制更复杂，缓存和监控也更难。

**回答建议：** 说明项目实际用的方案和原因，不要为了显得高级强行选 GraphQL。

## 10. 一个请求从前端到数据库，大致经历什么？

**回答：** 可以按链路讲，重点说清每一层做什么。

1. 浏览器发起请求，经过 DNS、TCP/TLS、HTTP。
2. 到 Nginx 或网关，做转发、限流、静态资源缓存。
3. 进入 Node BFF 或后端服务，做鉴权、参数校验、业务处理。
4. 服务访问数据库或缓存，拿到数据。
5. 数据按接口约定组装，返回 JSON。
6. 前端拿到响应，更新状态并渲染页面。

**加分点：** 能说清哪一层适合做缓存、哪一层做鉴权、出错时怎么定位。
