# Monorepo

## 先搞清楚几个概念

- **仓库形态**：一个项目可以放在一个仓库里，也可以拆成多个仓库。一个仓库放多个项目或包，就是 Monorepo。
- **包（package）**：可以独立安装、引用的代码单元，例如一个组件库、一个工具库、一个业务应用。
- **workspace**：包管理器提供的能力，让同一个仓库里的包互相引用，不用先发布到 npm。
- **本地依赖**：A 包引用 B 包时，直接指向仓库里的 B，而不是线上版本。
- **幽灵依赖**：代码里 import 了某个包，但它没有写在自己的 `package.json` 里，只是碰巧被别的依赖带进来了。
- **构建编排**：按包之间的依赖顺序执行构建、测试等任务，并尽量复用缓存。
- **版本发布**：多个包各自升级版本号、生成变更记录、按顺序发布。

一个常见的目录长这样：

```text
repo/
├── apps/
│   ├── portal/          # 主应用
│   └── admin/           # 管理后台
├── packages/
│   ├── ui/              # 公共组件库
│   ├── utils/           # 工具函数
│   └── config/          # 共享的 ESLint / TS / Vite 配置
├── pnpm-workspace.yaml
├── package.json
└── turbo.json
```

## 1. 什么是 Monorepo？和多个独立仓库相比有什么好处和坏处？

**回答：** Monorepo 是把多个项目或包放在同一个仓库里统一管理。它解决的核心问题是跨项目复用和联调，不是单纯“把代码放一起”。

好处：

1. **跨包修改方便**：改了组件库，业务应用可以马上验证，不需要先发版、再升级依赖。
2. **依赖和规范统一**：Vue、TypeScript、ESLint、构建工具的版本更容易保持一致。
3. **配置可以共享**：ESLint、tsconfig、Vite 配置抽成公共包，避免每个项目复制一份。
4. **一次提交完成联动修改**：组件和调用方在同一个 PR 里评审，问题更容易发现。
5. **代码复用成本低**：公共组件、工具函数、类型定义可以直接引用。

坏处：

1. **仓库变大**：拉取、搜索、IDE 索引都会变慢。
2. **权限不好细分**：一个仓库通常只能按目录做权限，不像多仓库那样天然隔离。
3. **CI 容易变慢**：如果每次都全量构建，成本会越来越高，需要增量构建和缓存。
4. **工具要求更高**：包管理、构建编排、版本发布都要有约定，否则容易乱。
5. **发布可能互相影响**：公共包升级要考虑所有使用方，回滚也更复杂。

**怎么选：** 多团队、多个应用共享组件和基建时，Monorepo 收益明显；项目之间几乎不复用、权限要求严格时，多仓库更简单。

## 2. 为什么做 Monorepo 常用 pnpm？pnpm 和 npm/yarn 有什么区别？

**回答：** 因为 pnpm 的安装方式更适合多包仓库：省磁盘、装得快，而且 `node_modules` 结构更严格，不容易出现幽灵依赖。

主要区别：

1. **存储方式**：pnpm 把包统一存到一个全局仓库，项目里通过硬链接引用，同一个版本不会重复下载和占用多份磁盘。
2. **目录结构**：pnpm 的 `node_modules` 以符号链接为主，只有声明过的依赖才能直接 import；npm、yarn 经典模式会把依赖提升到顶层，容易让没声明的包也能被引用。
3. **workspace 支持**：pnpm 的 `pnpm-workspace.yaml` 用起来简单，和 `workspace:*` 协议配合自然。
4. **安装速度**：依赖越多、项目越多，pnpm 的复用优势越明显。
5. **兼容性**：pnpm 更严格，迁移老项目时可能暴露以前隐藏的依赖问题，需要补声明。

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

## 3. workspace 是什么？A 包怎么引用同仓库的 B 包？

**回答：** workspace 是包管理器提供的“本地包集合”。声明之后，仓库里的包会被当成可安装的依赖，引用时直接指向本地目录。

步骤：

1. 在根目录写 `pnpm-workspace.yaml`，声明 `apps/*`、`packages/*`。
2. 在 A 包的 `package.json` 里声明依赖，版本用 `workspace:*`。
3. 执行一次 `pnpm install`，pnpm 会在 `node_modules` 里建立指向 B 包的链接。
4. 之后 A 里正常 `import` B 的导出即可。

```json
{
  "name": "@repo/app",
  "dependencies": {
    "@repo/ui": "workspace:*",
    "@repo/utils": "workspace:^"
  }
}
```

几个注意点：

1. `workspace:*` 表示用本地版本，不关心版本号；`workspace:^`、`workspace:~` 会在发布时替换成对应的语义化版本范围。
2. B 包要正确配置 `main`、`module`、`types`、`exports`，否则引用方可能找不到入口或类型。
3. 引用源码还是构建产物要统一约定：开发时可以用源码，发布前必须构建，避免把未编译的 TS 直接给外部使用。
4. 包名建议加统一前缀，例如 `@repo/ui`，避免和 npm 上的公共包重名。

## 4. 多个包共用的 ESLint、TS、Vite 配置一般放在哪？

**回答：** 放在一个独立的配置包里，例如 `packages/config`，其他包通过 `extends` 或直接引用这个包来复用。

常见做法：

1. **ESLint**：抽一个 `eslint-config` 包，导出基础规则，业务包在自己的配置里 `extends`。
2. **TypeScript**：抽 `tsconfig.base.json`，各包 `extends` 后只写自己的 `include`、`paths`。
3. **Vite**：抽一个 `vite-preset` 包，导出一个返回配置的函数，各应用传入自己的插件和代理。
4. **版本统一**：Vue、TypeScript、ESLint 这类基础依赖尽量在根目录用 `pnpm.overrides` 或统一版本，避免同一个仓库里出现多个版本。

```json
// packages/config/package.json
{
  "name": "@repo/config",
  "version": "0.0.0",
  "private": true,
  "exports": {
    "./eslint": "./eslint.cjs",
    "./tsconfig": "./tsconfig.base.json"
  }
}
```

```json
// apps/portal/tsconfig.json
{
  "extends": "@repo/config/tsconfig",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"]
}
```

**关键点：** 共享配置的包一般设为 `private`，不发布到 npm；修改共享配置属于影响面较大的改动，需要跑一遍所有包的构建和检查。

## 5. 改了公共组件，怎么只重新构建受影响的包？

**回答：** 依靠包之间的依赖图做增量构建，只跑被改动包的下游任务，并尽量复用缓存。

常见手段：

1. **pnpm 过滤**：`pnpm --filter @repo/ui... build` 可以只构建某个包及其下游依赖。
2. **Turborepo / Nx**：读取包依赖关系，按拓扑顺序执行任务；输入没变时直接命中缓存。
3. **CI 只跑受影响范围**：用 `--filter=...[origin/main]` 找出本次改动影响的包，减少全量构建。
4. **缓存构建产物**：把 `dist`、测试结果等作为缓存输出，本地和 CI 可以共享远程缓存。

```json
// turbo.json（Turborepo 2.x 使用 tasks）
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "lint": {},
    "test": {
      "dependsOn": ["build"]
    }
  }
}
```

**关键点：**

1. `^build` 表示先构建当前包依赖的包，再构建自己。
2. 缓存是否命中取决于输入，源码、配置、环境变量变化都会让缓存失效。
3. 如果共享配置包没有纳入依赖图，改了配置可能不会触发下游重建，需要在配置里声明清楚。

## 6. 公共包要发版本时，流程是怎样的？

**回答：** 用 changesets 这类工具记录每个包的变更，统一升级版本号、生成 CHANGELOG，再按依赖顺序发布。

典型流程：

1. 开发完成后执行 `pnpm changeset`，选择受影响的包和版本类型（patch、minor、major），写变更说明。
2. 提交生成的变更文件，和代码一起评审。
3. 发布前执行 `pnpm changeset version`，自动修改各包版本号并更新 CHANGELOG。
4. 执行 `pnpm install` 更新锁文件，再执行 `pnpm changeset publish` 发布到 npm。
5. 如果包之间互相依赖，changesets 会处理内部依赖的版本联动。

**关键点：**

1. 内部包如果只给自己用，可以设置 `private: true`，不发布 npm，只走 workspace 引用。
2. 版本号要遵守语义化版本：修复用 patch，新增兼容功能用 minor，不兼容修改用 major。
3. 发布前要确认构建产物、类型声明、`exports` 字段都正确。
4. 发布顺序由依赖关系决定，不要手工乱序发布。

## 7. 什么是幽灵依赖？怎么避免？

**回答：** 幽灵依赖是指代码里用了某个包，但它没有写在自己的 `package.json` 里，只是因为别的依赖把它提升到了顶层，才“碰巧”能 import。

例子：

```text
app 依赖 A
A 依赖 lodash
npm 把 lodash 提升到了 app/node_modules
app 代码直接 import lodash  // 能跑，但 app 并没有声明 lodash
```

问题：

1. 哪天 A 升级后不再依赖 lodash，app 就会突然报错。
2. 换用 pnpm 或更严格的包管理器后，顶层没有 lodash，直接构建失败。
3. 依赖关系不清晰，别人不知道这个包是谁引入的。

避免方式：

1. **显式声明**：代码里用到的包，都写进自己的 `package.json`。
2. **使用 pnpm 的严格结构**：不要随意开启大量提升，让缺失的依赖尽早暴露。
3. **定期检查**：用 `pnpm why` 查依赖来源，用依赖分析工具检查未声明依赖。
4. **锁文件入库**：保证团队和 CI 安装结果一致。

## 8. 你在项目里怎么落地 Monorepo，遇到过什么问题？

**回答框架：** 不要只讲“用了 pnpm + Turborepo”，按“背景、结构、工具、问题、结果”讲。

1. **背景**：有几个应用、几个公共包，之前多仓库有哪些痛点，例如组件重复、联调要发版。
2. **结构**：`apps` 放应用，`packages` 放组件、工具、配置；包名和职责怎么划分。
3. **工具**：pnpm workspace 管依赖，Turborepo 管任务和缓存，changesets 管版本。
4. **落地过程**：先迁公共包，再迁一个应用试点，稳定后再迁其他应用。
5. **遇到的问题**：
   - 构建慢：加增量构建和远程缓存。
   - 依赖版本不一致：统一基础依赖版本。
   - 幽灵依赖暴露：补声明，清理隐式依赖。
   - TS 路径和类型找不到：统一 tsconfig 和 `exports` 配置。
   - 发布顺序出错：用 changesets 管理联动版本。
6. **结果**：用构建耗时、重复代码量、联调效率等可量化的事实说明，没有测量过就不要编数字。

**提醒：** 如果只是了解 Monorepo 但没有真实落地，可以说明“了解原理和常见方案”，不要虚构项目经历。
