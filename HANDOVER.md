# 交接

## 功能

DSH Web composer 的发送键改为修饰键：Enter 只换行；Cmd+Enter（macOS）或 Ctrl+Enter 发送；鼠标悬浮发送按钮时按钮恢复可用，点击即发送；按住同一修饰键点发送按钮同样有效。未悬浮时是禁用样式，点击不发送。停止生成不受影响。

## 实现

全部逻辑在 `client.js`，`index.js` 是空的 Host 半。

- document 捕获阶段拦 Enter：无修饰键、草稿非空时 preventDefault，再向编辑器补发 Shift+Enter，走 composer 自己的换行分支。
- 菜单打开时不拦。判据是页面里存在 `[data-trigger-menu]`。
- 按钮识别：用 `conversation` 命名空间里 `input.send`、`input.send.queue`、`input.send.steer` 三条文案匹配 `aria-label`；文案在 composer 挂载后解析。
- 按钮样式与放行判定同源：未悬浮且未按修饰键时显示禁用样式并拦截点击；悬浮由 CSS 的 `:not(:hover)` 和点击时的 `matches(':hover')` 共同读取。
- 平台：macOS 读 `Meta`，其它读 `Control`。

## 两处 DOM 依赖

都属于版本适配点。

1. 发送按钮文案。对不上时按钮退回原生状态：始终可用、点击即发。
2. 菜单标记 `[data-trigger-menu]`。对不上时菜单里的 Enter 会变成换行。

## 开发与安装

- 测试：`node test/smoke.mjs`，在 VM 里加载真 `client.js`。
- profile `web` 里是软链，改完刷新页面生效。
- 提交格式与公开文案按仓库维护约定。
