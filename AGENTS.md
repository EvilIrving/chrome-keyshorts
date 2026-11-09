# Chrome Hotkeys (chrome-keyshorts-inline-show) 工程规格与协作规范 (AGENTS.md)

## 1. 项目定位与核心边界

- **项目定位**：Chrome 热键网页浮层提示工具（Chrome Extension Manifest V3）。用户在任意普通网页（`http://*/*`、`https://*/*`）中长按指定触发键（Alt / Shift / Ctrl 等）即在当前视口中央唤起快捷键速查面板，松开按键立即平滑关闭，提供零打扰的即时按键指引。
- **权限边界与最小授权**：
  - 仅申请 `storage` 权限（`chrome.storage.sync`）用于同步用户配置（触发键位、长按延时、操作系统布局）。
  - 无后台 Service Worker，无网络通信权限，零外部请求。
- **安全与只读契约**：
  - 严格只读网页，不篡改宿主 DOM 结构与业务数据。
  - 不拦截、不抢占页面原有输入框（`input` / `textarea` / `contenteditable`）的输入焦点。
  - 仅匹配普通 HTTP/HTTPS 页面，不注入亦无法注入 `chrome://`、`chrome-extension://` 等浏览器特权内部页面。

## 2. 目录布局与文件职责 (Layout)

- `manifest.json`：声明 MV3 规范。配置 `permissions: ["storage"]`、`options_ui` 与 `action`（复用 `options.html` 作为弹窗与选项页）、`content_scripts` 注入 `content.js`（`run_at: "document_idle"`），以及 `web_accessible_resources` 暴露 `_locales/*`。
- `content.js`：注入脚本核心。
  - 键盘事件生命周期：捕获宿主网页 `keydown` / `keyup` / `blur` / `visibilitychange`，防抖与长按计时器（`holdMs` 判定）。
  - 浮层 DOM 挂载：动态创建根容器 `#__chrome-keys-hotkey-panel-root`，松手或失焦时隐藏/重置。
  - 跨平台按键布局映射（Mac / Windows 表格）与多分类渲染。
  - 监听 `chrome.storage.onChanged` 实时响应配置热更新。
- `options.html` / `options.js`：配置面板。
  - 触发键选择：右侧 Alt（默认 `AltRight`）、左侧 Alt、右侧 Shift、左侧 Shift、右侧 Ctrl。
  - 长按延时设置：数值输入框，硬限制在 200ms – 5000ms（步长 50ms）。
  - 快捷键平台布局：自动识别（`auto`）、强制 Mac、强制 Windows。
  - 自动调用 `chrome.storage.sync.set` 保存并给出即时提示状态。
- `_locales/`：多语言字典目录。
  - `en/messages.json`：英文翻译基准字典。
  - `zh_CN/messages.json`：简体中文翻译字典。
  - 覆盖扩展名称、分类标题、动作名称、热键描述及配置界面文本。

## 3. 硬规则与不变式 (Invariants)

1. **零外部网络通信**：
   - 严禁发起任何外部 HTTP/WebSocket 请求，所有资源（图标、样式、多语言配置）全量随扩展本地分发打包。
2. **严格样式隔离与防污染**：
   - 浮层样式通过注入独立的 `<style>` 标签挂载，所有 CSS 选择器严格以 `#__chrome-keys-hotkey-panel-root` 及 `.chrome-keys-*` 类名作为命名空间。
   - 使用绝对定位与最大层级（`z-index: 2147483647`），配置 `pointer-events: none`（或在必要时阻断背景事件穿透），避免宿主网页全局 CSS（如 reset、字体、全局 padding）污染组件样式，同时杜绝浮层样式外溢破坏宿主页面。
3. **焦点保护与非阻塞体验**：
   - 浮层仅作视觉展示，不窃取页面输入焦点（不执行 `.focus()` 到输入组件），不阻断快捷键之外的正常文本输入与浏览器默认行为。
   - 用户切换标签页或窗口失焦（`blur` / `visibilitychange`）时，必须立即清除计时器并关闭面板，防范浮层卡死悬挂。
4. **配置同步与数据持久化**：
   - 用户配置统一经由 `chrome.storage.sync` 持久化，支持 Chrome 账号多端同步。
   - 延时数值在保存与加载阶段均必须进行边界保护：`Math.min(5000, Math.max(200, ms))`，缺省回退为 `800ms`。

## 4. 验证与调试流程

1. **本地解压加载**：
   - 打开 Chromium 浏览器（Chrome / Edge / Brave / Arc），访问 `chrome://extensions`。
   - 开启右上角“开发者模式（Developer mode）”。
   - 点击“加载已解压的扩展程序”，选择本仓库根目录。
   - 点击浏览器工具栏扩展图标，验证直接唤起 `options.html` 选项弹窗。
2. **配置与联动验证**：
   - 在 Options 面板中修改触发键（例如切换为 `ShiftRight`）、修改延时（如 `400ms`）、切换平台布局（Mac / Windows）。
   - 检查 `options.html` 提示保存成功，并在控制台验证 `chrome.storage.sync` 数据写入。
3. **普通网页功能实测**：
   - 打开任意普通网页（如 `https://example.com`、`https://github.com`）。
   - 长按设定的触发键达到设定时长，确认浮层居中平滑弹出，快捷键分类表格（Tab & Window, Address Bar, Search 等）渲染正确。
   - 松开触发键，确认浮层立即隐藏消失。
   - 测试在输入框输入文字过程中，按键响应与焦点保持正常，无干扰。
   - 测试按住触发键时切换窗口或最小化浏览器，确认浮层被及时隐藏并清除计时。
4. **多语言与发布检查**：
   - 检查 `_locales/en/messages.json` 与 `_locales/zh_CN/messages.json` 键名严格对齐，无缺失键或格式错误。
   - 检查 `manifest.json` 版本号，确认无临时测试代码或残留文件（如 `.DS_Store`）。
