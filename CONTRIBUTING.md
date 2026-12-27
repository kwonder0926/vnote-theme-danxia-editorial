# 贡献指南 / Contributing to Danxia Editorial

感谢你对 **丹霞原稿 (Danxia Editorial)** 主题的兴趣！本仓库欢迎任何形式的优化建议、Bug 修复、图标重绘或配色微调。

## 如何修改与提交

1. **Fork 本仓库** 到你的 GitHub 账号下，并克隆到本地：
   ```bash
   git clone https://github.com/<你的用户名>/vnote-theme-danxia-editorial.git
   cd vnote-theme-danxia-editorial
   ```

2. **链接或复制到 VNote 主题目录进行实时测试**：
   - 打开 VNote → **设置 → 外观 → 主题 → 打开路径**。
   - 将仓库里的 `danxia-editorial` 目录复制到该路径下（或使用符号链接 `mklink /D` / `ln -s` 方便开发调试）。
   - 每次修改 `interface.qss`、`palette.json`、`text-editor.theme`、`web.css` 或 SVG 后重启 VNote 查看效果。

3. **修改注意事项**：
   - `palette.json` / `text-editor.theme`：保持合法 JSON 格式，确保所有 `@palette#...` / `@base#...` / `@widgets#...` 引用均存在对应键，避免缺失引用导致 Qt QSS 解析异常。
   - `interface.qss`：仅使用 Qt 6 支持的合法 QSS 属性（避免 `box-shadow`、`transition` 等 Web 专属属性，避免 `border-radius` 多值简写）；注意不要使用宽泛的 `vnotex--TitleBarContainer QWidget` 等后代选择器以免穿透到标题栏子 `QMenu`。
   - `web.css`：在编辑、阅读和导出 HTML 场景下确认排版与代码块高亮（含 YAML / YML）正常显示。

4. **提交 Pull Request**：
   - 提交清晰的 commit 说明；
   - 发起 PR 时建议附上修改前后的 VNote 截图，方便快速审核合并。
