# SpreadJS 预算编制示例

基于 Vue 3 + SpreadJS 的在线预算编制与审核示例。预算模板在浏览器里的 SpreadJS 设计器中修改，下发给各部门后由各部门分别填报、签名、提交，最后回到审核页预览和打印。没有后端服务，任务与填报数据都保存在浏览器本地。

## 功能

- **模板设计**：内置 SpreadJS Designer，可修改模板、拖拽字段做数据绑定。Ribbon 上新增「预算操作（定制按钮）」选项卡，提供预算类型切换、任务下发、清除本地缓存。
- **任务下发**：按模板中的部门 sheet 生成填报链接，每个部门拿到自己的入口。
- **部门填报**：填报页只显示当前部门的 sheet，其余 sheet 隐藏并启用表单保护；支持右键插入文字签名和手写签名（画板生成图片，固定在单元格上）。
- **预算审核**：任务列表按预算类型切换，用标签展示流程状态；管理员可以进入填报页完成审核，也可以预览整份预算表并按 A4 打印。
- **本地持久化**：任务、模板缓存、填报结果通过 localforage 写入 IndexedDB，刷新页面不丢。

## 技术栈

| 依赖 | 说明 |
| --- | --- |
| Vue 3 / Vue Router 4 | 页面框架，hash 路由 |
| Vite 4 | 开发与构建 |
| Element Plus | 菜单、表格、弹窗、表单控件 |
| SpreadJS 19.2.3 | 表格内核、Designer、打印、PDF、透视表等插件，通过 CDN 引入 |
| Inter / 系统中文回退 | 拉丁字体 Inter 走字体 CDN，中文回退到微软雅黑、苹方、Noto Sans CJK |
| localforage | IndexedDB 封装，存任务与填报数据 |
| vue-esign | 手写签名画板 |
| driver.js | 页面引导脚本（`src/utils/intro.js`，当前未挂到页面） |

## 运行

需要 Node.js 16 及以上版本。

```bash
npm install
npm run dev
```

开发服务器默认端口 `9000`（见 `vite.config.js`），启动后自动打开浏览器。端口被占用时 Vite 会顺延到下一个可用端口。

```bash
npm run build     # 产物输出到 dist
npm run preview   # 本地预览构建结果
```

也可以使用 pnpm 或 yarn，仓库自带 `pnpm-lock.yaml`。

## 使用流程

1. 打开 `/#/release`，在 SpreadJS 设计器里选择「销售预算」或「成本预算」。切换类型会加载 `public/templates/` 下对应的模板。
2. 按需修改模板内容、绑定字段，点击 Ribbon 上的「预算编制」下发任务。模板首行绑定区域里的必填项需要填完整，否则会提示缺项。
3. 下发弹窗列出模板中的每个部门 sheet，点击「编制链接」在新窗口打开该部门的填报页。链接形如 `/#/fill?budgetType=sales&id=任务编号&user=部门名`。
4. 各部门填写数据，通过右键菜单插入文字签名或手写签名，然后提交。提交后该部门状态记为已填报。
5. 所有部门提交后，回到下发弹窗点「编制完成」，任务进入「编制审核」节点。
6. 打开 `/#/task` 预算审核页。处于「编制审核」的任务可以进入管理员视角审核；管理员提交「审核完毕」后回到任务列表，该任务出现「打印预算表」按钮，点开可预览整份预算表并按 A4 打印。

演示时如果两个人协作，把填报链接发给对方在同一个浏览器的不同窗口打开即可，因为数据存在浏览器本地，不同设备之间不互通。

## 目录结构

```
.
├─ index.html                 # 通用头部、SpreadJS 19.2.3 CDN 资源、统计脚本
├─ public/
│  ├─ site-header.css         # 官网通用头部样式（来自 _shared/site-header）
│  ├─ spjs_logo.png           # 通用头部 Logo
│  └─ templates/              # 预置模板 cost.json / sales.json
├─ src/
│  ├─ components/
│  │  ├─ OnlineDesigner.vue   # 预算编制：Designer、下发弹窗
│  │  ├─ SpreadDataFill.vue   # 部门填报 / 管理员审核
│  │  ├─ budgetTask.vue       # 预算审核列表与打印预览
│  │  └─ commonDialog.vue     # 通用确认弹窗（预留）
│  ├─ views/
│  │  ├─ PcView.vue           # 整体布局
│  │  └─ AsideMenu.vue        # 左侧业务菜单
│  ├─ config/
│  │  ├─ baseSetting.js       # 预算类型、流程节点、业务菜单
│  │  └─ constantValue.js     # ADMIN 等常量
│  ├─ models/                 # TaskData / BusinessType，任务与模板读写
│  ├─ utils/
│  │  ├─ common.js            # 设计器定制、下发、填报、提交、签名
│  │  ├─ spreadFont.js        # SpreadJS 主题/单元格/编辑器字体统一
│  │  ├─ dbManager.js         # 填报记录读写
│  │  ├─ intro.js             # driver.js 引导步骤
│  │  └─ processData.js       # 生成模拟实际数据
│  ├─ style.css               # 字体栈、全局变量、布局、Element Plus 主题色
│  └─ router/index.js
└─ vite.config.js
```

## 配置

- **预算类型与流程**：`src/config/baseSetting.js`。`businessType` 决定左侧菜单和路由，`budgetStep` 定义「编制开始 / 编制审核 / 审核完成」三个节点，`budgetType` 定义成本与销售两种预算。
- **管理员标识**：`src/config/constantValue.js` 中的 `ADMIN`，默认 `'admin'`。填报链接里的 `user=admin` 即管理员视角。
- **模板**：放在 `public/templates/`，文件名与预算类型值一致。首次加载后会缓存到 IndexedDB，修改模板文件后需要点 Ribbon 的「清除本地缓存」才会重新读取。
- **主题色**：`src/style.css` 里的 CSS 变量，`--brand-color` 与 Element Plus 的 `--el-color-primary` 都指向 `#95106b`。侧边栏使用同一个色系的渐变。
- **字体**：`src/style.css` 顶部通过 `@font-face` 引入 Inter 400/600（字体 CDN），`--font-sans` 定义中英文回退顺序；SpreadJS 的主题字体、模板单元格字体和单元格编辑框由 `src/utils/spreadFont.js` 统一，并在 `document.fonts.ready` 后重绘。字体 CDN 有防盗链，localhost 下会回退到系统字体，正式域名需复核一次。
- **通用头部**：`index.html` 中直接使用 `_shared/site-header` 的标准结构和样式，配套 `public/site-header.css`、`public/spjs_logo.png`。修改时先改共享源文件再同步，不要单独改本项目的头部结构。
- **生产路径**：`vite.config.js` 中 `base` 在生产环境为 `/spreadjs/demos/cases-budgeting`，部署到其他子路径时改这里。

## 数据存储

任务和填报数据都在浏览器 IndexedDB 中，主要 key 有：

- `task_cost` / `task_sales`：对应预算类型的任务列表，包含绑定的初始数据、流程节点和完整表格 JSON。
- `temp_cost` / `temp_sales`：从模板文件读取后的缓存。

更换浏览器、清理站点数据或使用无痕窗口都会丢失数据。需要重新演示时，用 Ribbon「数据」分组里的「清除本地缓存」重置。

## 已知限制

- 纯前端演示，没有后端、登录和权限控制，`user` 参数直接决定填报身份。
- SpreadJS 资源从 `cdn.grapecity.com.cn` 加载，离线环境无法运行；未授权时表格带有试用水印。
- 打印使用 SpreadJS 自带的打印能力，纸张固定为 A4，边距和缩放写在 `budgetTask.vue` 的 `printWorkbook` 中。
- 页面按桌面端设计，窄屏下 Designer 和表格的操作体验会下降。

## 参考

- [SpreadJS 产品首页](https://www.grapecity.com.cn/developer/spreadjs)
- [SpreadJS 在线 Demo](https://www.grapecity.com.cn/developer/spreadjs/demo)
- [SpreadJS 文档](https://demo.grapecity.com.cn/spreadjs/help/docs/)
- [原始示例仓库](https://github.com/GrapeCityXA/budgeting-case)
