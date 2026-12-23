# Changelog

## 0.3.0

- 悬浮发送按钮时恢复可用外观，点击直接发送，不再需要按住修饰键；回车发送规则不变。

## 0.2.3

- 回车是否让给菜单，改为看菜单弹层是否存在；以 `/` 或 `@` 开头的草稿不再被误判成菜单，回车只断行。

## 0.2.2

- 点击时先按这次事件的修饰键改写按钮样式，再用同一个值决定放行，样式与发送行为出自同一处判断。

## 0.2.1

- 用 Cmd+Shift+S 这类被浏览器接管的组合键后，页面收不到按键抬起，按住态会一直留着；现在按键、鼠标移动、点击和页面隐藏都会重新校准。
- 中英文说明改成直白的说法。

## 0.2.0

- Enter inserts a line break; sending needs Cmd on macOS and Ctrl elsewhere.
- The send button keeps its disabled shape until the send key is held; clicks without it are ignored.
- Send labels are resolved when the composer mounts, so a late locale registration no longer leaves the button unstyled.
- Stop generating is never gated, and the `/` and `@` menus keep Enter.
