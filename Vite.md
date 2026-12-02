# Vite 工程化

## 先搞清楚几个概念

- **构建工具**：把源码转换成浏览器能运行的文件，开发时提供本地服务，发布时做压缩、拆分和优化。
- **开发服务器（dev server）**：本地启动的服务，负责按需编译、热更新和代理请求。
- **ESM**：浏览器原生支持的模块规范，可以按模块加载，不必先打成一个整包。
- **依赖预构建**：把 CommonJS、UMD 等旧格式依赖转换成 ESM，并把多个小文件合并，减少请求数。
- **HMR**：热更新。改代码后只更新受影响的模块，不刷新整个页面。
- **生产构建**：把代码打包、压缩、拆分，生成可以部署的静态文件。
- **插件（plugin）**：扩展 Vite 能力的模块，在配置、加载、转换等阶段执行。

## 1. Vite 是什么？为什么开发启动比 Webpack 快？

**回答：** Vite 是一个前端构建工具，开发时利用浏览器原生 ESM 按需编译，生产时再做完整打包。

开发快的原因：

1. **不先打整包**：Webpack 启动时通常要先构建完整依赖图；Vite 启动时只启动服务，浏览器请求哪个模块再编译哪个。
2. **依赖预构建**：用 esbuild 把第三方依赖提前转换成 ESM 并合并，减少浏览器请求数量。
3. **按需编译**：页面没访问到的代码不会在开发时被提前处理。
4. **HMR 范围小**：改一个文件，只更新相关模块，不重新构建整包。

生产环境仍然需要打包：

1. 浏览器请求太多小模块会影响加载性能。
2. 需要压缩、Tree Shaking、代码分割和兼容处理。
3. Vite 旧版本生产构建使用 Rollup，Vite 8 已切换到 Rolldown；回答时说明自己项目实际使用的版本。

**一句话总结：** 开发时“按需编译 + 原生 ESM”，生产时“完整打包 + 优化”。

## 2. 开发环境和生产构建有什么区别？

**回答：** 两者目标不同：开发环境追求启动和更新速度，生产环境追求加载性能、稳定性和兼容性。

| 对比项 | 开发环境 | 生产构建 |
| --- | --- | --- |
| 模块处理 | 浏览器原生 ESM，按需编译 | 打包成一个或多个 chunk |
| 依赖 | 预构建，减少请求 | Tree Shaking，去掉未使用代码 |
| 代码 | 不压缩，保留 sourcemap | 压缩，按需生成 sourcemap |
| 热更新 | 支持 HMR | 不支持 |
| 环境变量 | `.env.development` | `.env.production` |
| 代理 | `server.proxy` 生效 | 由 Nginx 或网关处理 |
| 目标 | 开发体验 | 加载速度、缓存、兼容性 |

**关键点：**

1. `server.proxy` 只在开发时有效，生产跨域要靠 Nginx 或后端配置。
2. 开发时能跑的代码，生产可能因为压缩、Tree Shaking 或环境变量不同而出问题，所以发布前必须跑一次生产构建。
3. `base`、静态资源路径、路由模式在生产环境更容易出问题。

## 3. Vite 常用配置有哪些？

**回答：** 日常最常用的是路径别名、代理、环境变量、插件和构建配置。

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:7001',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
  build: {
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['vue', 'vue-router', 'pinia'],
        },
      },
    },
  },
})
```

常见配置分类：

1. **路径**：`resolve.alias`，配合 tsconfig 的 `paths`。
2. **服务**：`server.port`、`server.proxy`、`server.cors`。
3. **环境**：`define`、`.env` 文件、`mode`。
4. **样式**：`css.preprocessorOptions`、`css.modules`。
5. **构建**：`build.outDir`、`build.sourcemap`、`build.rollupOptions`。
6. **插件**：Vue、JSX、自动导入、组件按需加载。

## 4. 环境变量怎么区分多环境？

**回答：** Vite 用 `.env` 文件加 `mode` 区分环境，只有 `VITE_` 开头的变量才会暴露给前端。

文件约定：

```text
.env                  # 所有环境共用
.env.development      # 开发环境
.env.production       # 生产环境
.env.staging          # 预发布环境
```

```bash
# .env.production
VITE_API_BASE=https://api.example.com
```

```ts
console.log(import.meta.env.VITE_API_BASE)
console.log(import.meta.env.MODE)
console.log(import.meta.env.DEV)
```

**关键点：**

1. 只有 `VITE_` 前缀的变量会注入前端代码，其他变量不会暴露。
2. 前端环境变量最终会进入打包产物，**不能放密钥、数据库密码等敏感信息**。
3. 不同环境通过 `vite build --mode staging` 指定。
4. 变量在构建时被替换，改环境变量需要重新构建。

## 5. 代理怎么配？解决什么跨域？

**回答：** 开发时浏览器直接请求后端接口会跨域，可以配置 Vite 代理，让请求先到开发服务器，再由服务器转发。

```ts
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:7001',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    },
  },
}
```

参数说明：

1. `target`：真实后端地址。
2. `changeOrigin`：把请求的 Host 改成目标地址，很多后端会校验 Host。
3. `rewrite`：去掉或替换路径前缀。
4. `secure`：HTTPS 证书校验，内网自签名证书时可以按需关闭。

**关键点：**

1. 代理只在开发环境生效，生产环境要用 Nginx 或网关做同样的转发。
2. 代理解决的是开发期跨域，不是安全方案。
3. 如果接口依赖 Cookie，要确认 `cookieDomainRewrite` 和 `credentials` 配置。

## 6. 打包体积大怎么优化？

**回答：** 先分析体积构成，再决定是拆分、按需加载还是替换依赖。

1. **分析产物**：用 `rollup-plugin-visualizer` 看哪些包最大。
2. **路由懒加载**：页面用动态 `import()`，不要全部打进首屏。
3. **组件按需引入**：UI 库用按需加载插件，避免整包引入。
4. **拆分公共依赖**：用 `manualChunks` 把 Vue、UI 库、工具库拆开，利用缓存。
5. **替换大依赖**：例如用轻量日期库替代体积大的库，确认是否真的需要。
6. **图片优化**：压缩、使用 WebP、懒加载、按需加载。
7. **压缩和 CDN**：开启 gzip/brotli，静态资源放 CDN。
8. **Tree Shaking**：使用 ESM 版本，避免副作用标注不清的包。
9. **检查重复依赖**：`pnpm why` 查同一个包是否装了多个版本。

```ts
build: {
  rollupOptions: {
    output: {
      manualChunks(id) {
        if (id.includes('node_modules')) {
          if (id.includes('vue')) return 'vue-vendor'
          return 'vendor'
        }
      },
    },
  },
}
```

**关键点：** 不要为了分包而分包，chunk 太多会增加请求数；以实际加载指标为准。

## 7. 子应用接入微前端时，base 和资源路径怎么配？

**回答：** 子应用被主应用加载时，静态资源必须能从正确地址访问，关键是 `base`、跨域和路由前缀。

```ts
export default defineConfig({
  base: 'https://sub.example.com/',
  server: {
    cors: true,
    origin: 'https://sub.example.com',
  },
})
```

要检查：

1. **`base`**：部署在子路径时设为 `/sub-app/`，独立域名时设为完整地址。
2. **跨域**：主应用要能拉取子应用 HTML 和静态资源，子应用服务要允许主应用来源。
3. **路由 base**：Vue Router 的 `createWebHistory('/sub-app/')` 要和部署路径一致。
4. **接口地址**：不要写死开发环境地址，用环境变量或相对路径。
5. **`server.origin`**：开发时静态资源可能以相对路径返回，设置后能生成完整地址。

**常见问题：** 页面能打开但 JS、CSS 404，通常是 `base` 或资源公共路径不对；刷新子路由 404，通常是服务端没有回退到 `index.html`。

## 8. 常用插件有哪些？自定义插件怎么写？

**回答：** 常用插件主要解决框架支持、自动导入、按需加载和构建分析。

常用插件：

1. `@vitejs/plugin-vue`：支持 `.vue` 单文件组件。
2. `@vitejs/plugin-vue-jsx`：支持 JSX。
3. `unplugin-auto-import`：自动导入 API，减少重复 import。
4. `unplugin-vue-components`：组件自动注册和按需加载。
5. `rollup-plugin-visualizer`：分析打包体积。
6. `vite-plugin-compression`：生成 gzip 或 brotli 文件。

自定义插件示例：

```ts
import type { Plugin } from 'vite'

function myPlugin(): Plugin {
  return {
    name: 'my-plugin',
    transform(code, id) {
      if (!id.endsWith('.ts')) return
      // 在这里转换代码，返回 null 表示不处理
      return code.replace(/__VERSION__/g, '1.0.0')
    },
  }
}
```

常见钩子：

1. `config`：修改 Vite 配置。
2. `configResolved`：拿到最终配置。
3. `configureServer`：扩展开发服务器，例如加中间件。
4. `transform`：转换模块代码。
5. `load`：自定义模块加载。
6. `buildEnd`、`closeBundle`：构建结束后的处理。

**关键点：** 插件能解决构建期问题，但不要把运行时逻辑塞进插件；复杂转换优先找成熟插件。

## 9. 你项目里怎么用 Vite？

**回答框架：** 按“项目规模、配置、优化、问题”讲。

1. **项目情况**：Vue 3 + TypeScript，几个应用，是否用 Monorepo。
2. **基础配置**：别名、代理、环境变量、Vue 插件、自动导入。
3. **构建优化**：路由懒加载、依赖分包、体积分析、gzip。
4. **团队协作**：共享 Vite 配置包，统一插件和构建行为。
5. **遇到过的问题**：
   - 老依赖是 CommonJS，需要预构建或配置 `optimizeDeps`。
   - 动态 `import` 变量导致路径解析失败。
   - 环境变量误用，把敏感信息打进前端。
   - 子应用 `base` 配错导致资源 404。
6. **结果**：用构建耗时、首屏体积、加载时间等实际数据说明。

**提醒：** 没有深度定制过 Vite 时，讲清常用配置和排查思路即可，不要虚构插件开发经历。
