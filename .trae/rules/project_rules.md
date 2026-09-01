# md-wx 项目开发规则

本文档为 AI 开发者提供了一套完整的开发规则和指南，旨在确保 `md-wx` 项目代码的统一性、高质量和可维护性。所有开发活动都必须严格遵守以下规则。

## 1. 技术栈规范

项目必须使用以下技术栈，不得引入未经批准的替代方案：

- **核心框架**: **React 18+**，并使用 **Hooks API** 进行状态和副作用管理。
- **构建工具**: **Vite**，用于开发服务器和生产打包。
- **样式方案**: **CSS Modules + PostCSS**。所有组件样式必须使用 CSS Modules (`.module.css`) 以保证局部作用域。
- **Markdown 解析**: **`react-markdown`** 配合 **`remark-gfm`** 插件，以支持 GFM 功能。
- **代码高亮**: **`react-syntax-highlighter`**，并默认使用 `github-dark` 高亮主题。
- **样式内联**: **`juice`**，用于实现“复制到公众号”功能。

## 2. 目录结构规范

必须严格按照以下目录结构组织代码，不允许随意创建或修改顶级目录：

\`\`\`
/md-wx
├── src/
│   ├── assets/                # 静态资源（图片、字体等）
│   ├── components/            # 可复用组件
│   │   ├── Previewer/         # 预览核心组件
│   │   ├── SettingsPanel/     # 设置面板组件
│   │   └── CodeBlock/         # 定制化代码块组件
│   ├── constants/             # 常量
│   ├── hooks/                 # 自定义 Hooks
│   ├── styles/                # 全局样式与主题
│   │   ├── themes/            # 主题样式文件 (CSS Modules)
│   │   └── global.css         # 全局基础样式
│   ├── utils/                 # 工具函数
│   ├── App.jsx                # 应用主组件
│   └── main.jsx               # 入口文件
├── .eslintrc.cjs              # ESLint 配置文件
├── .prettierrc                # Prettier 配置文件
├── package.json               # 项目依赖与脚本
└── vite.config.js             # Vite 配置文件
\`\`\`

## 3. 编码规范

- **代码风格**: **强制使用 Prettier**。所有提交的代码必须经过 Prettier 格式化。
- **代码质量**: **强制使用 ESLint**。必须遵循 `eslint-plugin-react` 和 `eslint-plugin-react-hooks` 的最佳实践，解决所有 ESLint 报告的错误。
- **命名约定**:
  - **组件**: **PascalCase** (大驼峰命名法)，例如 `SettingsPanel`。
  - **函数/变量/CSS类名**: **camelCase** (小驼峰命名法)，例如 `handleCopy`、`previewContainer`。
- **注释**: 对复杂的业务逻辑、算法或非直观的代码块，必须添加清晰的注释。

## 4. 组件开发指南

- **单一职责原则**: 每个组件应只关注一个功能点。例如，`Previewer` 负责渲染，`SettingsPanel` 负责交互控制。
- **Props 设计**: 组件的 Props 接口应清晰、简洁。对于布尔类型的 Prop，应以 `is`、`has`、`should` 等开头，如 `isDarkMode`。
- **状态管理**: 优先使用 `useState` 和 `useReducer`。对于跨组件共享的状态，应采用“状态提升”的模式，或在必要时使用 `useContext`。
- **自定义 Hooks**: 可复用的逻辑（如剪贴板操作）应封装在自定义 Hook 中，存放于 `src/hooks/` 目录下。
- **组件通信**: 组件之间的数据流应清晰。优先使用 Props 进行父子组件通信，必要时可通过状态提升或 Context API 进行跨层级通信。
- **关注点分离**: 保持逻辑（JavaScript）、结构（JSX）和样式（CSS Modules）的清晰分离。

## 6. NPM 包管理规范

- **依赖关系**: `react` 和 `react-dom` **必须**在 `package.json` 中声明为 `peerDependencies` 和 `devDependencies`，**禁止**将其放入 `dependencies`。
- **打包配置**: `vite.config.js` 必须配置为“库模式” (`build.lib`)，并将 `react` 和 `react-dom` 在 `rollupOptions.external` 中排除。
- **`package.json` 字段**: 必须正确配置 `main`, `module`, `exports` 字段以指向 `dist` 目录中打包后的文件。`files` 字段必须设置为 `["dist"]`，以确保只发布构建产物。

## 7. 开发与测试流程

- **本地开发**: 推荐使用 `npm link` 配合一个独立的测试项目进行本地调试。`md-wx` 项目应在 `vite build --watch` 模式下运行，以实现实时更新。
- **版本管理**: 必须遵循 **Semantic Versioning (SemVer)** 规范。使用 `npm version <patch|minor|major>` 命令来更新版本号。
- **发布流程**: 遵循 `npm login` -> `npm version` -> `npm publish` 的标准流程发布到 NPM。

## 8. AI 助手任务执行规范

为确保开发过程的有序性和可控性，AI 助手必须严格遵循以下任务执行规范：

### 8.1 任务范围控制

- **严格按照任务拆分执行**: 必须严格按照 `docs/task_breakdown.md` 中定义的任务范围执行，不得超出指定任务的边界。
- **单一任务原则**: 每次只执行一个明确指定的任务（如"任务 1.1"、"任务 1.2"等），完成后等待用户确认再进行下一步。
- **禁止自动扩展**: 不得基于技术架构文档或其他文档自行扩展任务范围，如果需要扩展需要通知用户确认。

### 8.2 任务指令格式

用户应使用以下格式明确指定任务：

- **明确任务编号**: "请执行任务 X.X：[任务名称]"
- **范围限制**: "只完成任务 X.X 中列出的具体任务，不要超出范围"
- **停止指令**: "完成后等待我确认再进行下一步"

### 8.3 执行验收标准

- **任务完成确认**: 每个任务完成后，必须对照 `task_breakdown.md` 中的验收标准进行自检。
- **范围边界检查**: 确保所有创建的文件和代码都在指定任务范围内。
- **等待用户确认**: 任务完成后使用 `finish` 工具总结完成情况，等待用户确认后再进行下一个任务。

### 8.4 异常处理

- **任务描述不清晰**: 如果任务描述不清晰，应先询问具体范围而不是自行决定。
- **依赖关系处理**: 如果当前任务依赖其他未完成的任务，应明确指出依赖关系并等待用户指示。
- **超出范围的代码**: 如果发现已创建超出任务范围的代码，应主动询问是否需要清理。