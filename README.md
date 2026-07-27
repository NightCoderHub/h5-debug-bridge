# h5-debug-bridge

> 一个用于 **调试 H5 与微信小程序 `web-view` 通信** 的 uni-app（Vue3）H5 页面。

本项目是一个最小可运行的 H5 调试桥接页，被嵌入到小程序的 `<web-view>` 组件中运行，
用于验证并调试 H5 和小程序之间的双向通信与页面跳转能力。
内置 [VConsole](https://github.com/Tencent/vConsole) 移动端调试面板，方便在真机上查看日志。

---

## 功能特性

- **环境检测**：通过 `uni.getEnv` 自动识别当前运行环境（微信小程序 / App(HTML5+) / 普通 H5 浏览器），并在页面顶部展示。
- **H5 → 小程序消息通信**：通过 `postMessage` 向小程序发送消息，小程序端在 `<web-view>` 的 `@message` 事件中接收。
- **小程序页面导航**：封装调用 `navigateTo` / `navigateBack` / `switchTab` / `reLaunch` / `redirectTo`，用于调试各类跳转行为。
- **移动端调试**：集成 VConsole，真机扫码即可查看 `console` 日志、网络请求与系统信息。
- **桥接防覆盖**：在 `index.html` 中提前保存 `window.__uniWebView = window.uni`，避免被 uni-app 框架自身的 `uni` 对象覆盖。

---

## 目录结构

```
h5-debug-bridge/
├── index.html              # H5 入口，引入微信 JS-SDK(jweixin,提供 wx.miniProgram.*) 与 DCloud 的 uni.webview 桥接 SDK，并保存桥接引用
├── main.js                 # 应用入口，初始化 VConsole 与 Vue3 SSR App
├── App.vue                 # 应用根组件（生命周期钩子）
├── pages.json              # 页面路由与全局样式配置
├── manifest.json           # uni-app 应用配置（小程序/App 打包信息）
├── uni.scss                # uni-app 内置样式变量
├── uni.promisify.adaptor.js# uni API Promise 化适配器
├── pages/
│   └── index/
│       └── index.vue       # 调试主页：环境检测、消息发送、页面导航
└── static/
    ├── uni.webview.1.5.8.js# DCloud 跨平台 web-view 通信桥接 SDK（微信端内部转发至 wx.miniProgram.*）
    └── logo.png            # 应用图标
```

---

## 环境要求

- [HBuilderX](https://www.dcloudio.cn/hbuilderx.html)（推荐）或支持 uni-app 的 Node 构建环境
- 微信开发者工具（用于配合小程序端调试）
- 依赖：`vconsole@^3.15.1`

---

## 运行与调试

### 方式一：HBuilderX（推荐）

1. 使用 HBuilderX 打开本项目根目录。
2. 顶部菜单 **运行 → 运行到浏览器**（任选 Chrome 等）进行本地预览。
3. 调试 `web-view` 通信时，需将打包后的 H5 部署到可公网访问的地址，
   再在小程序端的 `<web-view src="你的H5地址">` 中加载。

### 方式二：命令行

```bash
# 安装依赖
npm install

# 本地开发预览（需配合 uni-app CLI，详见官方文档）
npm run dev:%PLATFORM%     # 例如 npm run dev:h5

# 构建 H5 发行包
npm run build:h5
```

> 注：本项目 `package.json` 暂未配置 `dev` / `build` 脚本，如需命令行构建请按需补充对应 `scripts`。

---

## 与小程序配合的通信说明

### 1. 小程序端（宿主）

```html
<!-- 小程序页面的 wxml -->
<web-view src="https://your-domain.com/" bindmessage="onWebviewMessage" />
```

```js
// 小程序页面的 js，接收 H5 发来的消息
Page({
  onWebviewMessage(e) {
    // e.detail = { data }，data 是数组：每次 postMessage({ data: X }) 的 X 累积为一个元素
    console.log('收到 H5 消息数组：', e.detail.data)
    e.detail.data.forEach((msg, i) => console.log(`第 ${i + 1} 条：`, msg))
  }
})
```

### 2. H5 端（本项目）

- **发送消息**：调用 `window.__uniWebView.postMessage({ data: {...} })`。
  - 注意：`postMessage` 的消息**不会立即**送达，而是在小程序**后退、组件销毁、分享、复制链接（基础库 2.31.1 起）** 时才触发 `bindmessage` 回调。
    本项目的「postMessage 发送消息」按钮在发送后会紧跟 `navigateBack`，
    以保证消息能在页面后退时被小程序即时收到（这是微信 web-view 的已知行为）。
  - 回调参数 `e.detail.data` 是**数组**，元素为各次 `postMessage` 传入的 `data`；取值需 `e.detail.data[0]` 或遍历，勿直接 `e.detail.data.xxx`。
- **环境判断**：调用 `window.__uniWebView.getEnv((res) => {...})` 区分运行环境。
- **页面跳转**：直接调用 `navigateTo` / `switchTab` 等 API，目标路径为小程序内页面路径。

### 3. 关键实现细节

`index.html` 中保存了 SDK 原始引用，避免被 uni-app 框架对象覆盖：

```html
<script src="/static/uni.webview.1.5.8.js"></script>
<script>
  // 保存 webview SDK 引用，防止被 uni-app 框架的 uni 对象覆盖
  window.__uniWebView = window.uni;
</script>
```

H5 页面统一通过该引用调用桥接能力：

```js
const webView = window.__uniWebView || {}
webView.getEnv((res) => { /* ... */ })
webView.postMessage({ data: { action: 'userMessage', content: 'hello' } })
```

---

## 注意事项

- `postMessage` 的触发时机依赖小程序侧行为（后退/销毁/分享/复制链接(2.31.1)），调试时请留意此限制。
- `manifest.json` 中已放开微信小程序 `urlCheck`，便于本地联调；正式发布前请按需校验业务域名。
- 微信 JS-SDK（`jweixin-1.6.0.js`）在 `index.html` 中以 CDN 方式引入，离线环境需替换为本地副本。
- VConsole 仅建议在调试阶段使用，生产环境请移除或按需关闭。

---

## 许可证

ISC
