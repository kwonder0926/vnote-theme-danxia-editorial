# 丹霞原稿 · Danxia Editorial for VNote

> 一款面向 [VNote 4](https://github.com/vnotex/vnote) 的现代桌面端亮色主题——融合瑞士编辑部排版美学与 Bear 2 空间层次，兼顾长时间写作护眼、高对比度代码高亮（含 YAML 专项强化）与全套 143 枚双色重绘图标。

---

## 视觉预览

### 阅读模式

![Read Mode](./screenshots/reading-mode.png)

### 编辑模式与左侧目录树

![Edit Mode](./screenshots/editing-mode.png)

### 设置页与原生弹窗

![Settings](./screenshots/settings-dialog.png)

---

## 设计特性

* **三层桌面端空间层次**：深勃艮第炭棕侧轨（`#2A1F22`）+ 暖亚麻灰目录区（`#F7F5F1`）+ 暖白原稿纸正文区（`#FFFEFC`），告别千篇一律的扁平蓝白网页风。
* **高辨识度目录选中态**：深褐炭色反白选中块搭配左侧 3px 平直珊瑚竖条（`#E86A50`，无圆角弧边），失焦态高亮清晰，缩进分支区域保持干净底色无多余色块。
* **瑞士编辑部标签栏与顶栏**：简洁的底部丹霞红游标线（`#C84B31`）标示当前文档；无边框标题栏与右上角最小化/最大化/关闭按钮背景无缝统一，并兼容 VNote 4.21.0 的 `TitleBarContainer` 与标题栏弹出菜单。
* **书刊级 Markdown 排版**：衬线大标题、暖红底条二级标题、普鲁士蓝三级标题、Booktabs 三线表、暖陶粉行内代码、暖杏色引用卡片与全宽无留白阅读视图。
* **全语言护眼代码高亮 & YAML 强化**：集成 `Catppuccin Latte` 编辑区配色，并针对预览页 Prism.js YAML/YML 代码块区分注释、键、普通值、字符串、数字、日期时间、布尔值、空值、锚点/别名、指令、标签与标点。
* **全量 143 枚双色 SVG 图标**：基于 VNote 源码重绘全部内置图标，左侧暗色导航轨专属暖白 + 珊瑚红双色适配，避免暗底发灰。
* **原生弹窗与下拉菜单深度适配**：统一美化「新建笔记本」、设置页及通用弹窗的圆角输入框、多行文本边框、丹霞红聚焦框、深炭黑主按钮，并消除下拉菜单与组合框弹窗的透明重影与样式泄漏。

---

## 核心色板

| 视觉区域 / 角色 | 色值                    | 说明                                     |
|:--------- |:--------------------- |:-------------------------------------- |
| 左侧深色导航轨   | `#2A1F22`             | 勃艮第炭棕，搭配 `#F5ECE9` / `#F28B74` 双色图标    |
| 目录侧栏与顶栏   | `#F7F5F2` / `#F7F5F1` | 暖亚麻灰，柔化边界减少眩光                          |
| 编辑与阅读底纸   | `#FFFEFC`             | 温润原稿白，高对比度且不发黄                         |
| 丹霞强调色     | `#C84B31`             | `H2`、标签游标、聚焦边框、链接与列表圆点                 |
| 深丹霞红      | `#A32717` / `#9E2A1C` | `H1` 大标题与 YAML 键名                      |
| 普鲁士蓝      | `#1E4E79`             | `H3` 标题、斜体、数学公式、YAML 标签与部分图标           |
| 松柏纯绿      | `#15803D`             | `H4` 标题、字符串与校验成功                       |
| 琥珀赭色      | `#C25E00`             | `H5` 标题、数字常量与警示提示                      |
| 目录选中态     | `#2A1F22`             | 深炭反白底 + `#FFFDFB` 字体 + `#E86A50` 平直左竖条 |
| 代码块卡片底色   | `#F4F0EA`             | 暖石灰底 + 深炭左竖线，与正文清晰区隔                   |

---

## 安装方法

1. 从 [Releases](../../releases) 下载最新压缩包（或直接克隆本仓库），解压得到 `danxia-editorial` 文件夹。
2. 打开 VNote，进入 **设置 → 外观 → 主题 → 打开路径**。
3. 将整个 `danxia-editorial` 文件夹复制到打开的主题目录中。
4. 回到 VNote 主题列表点击 **刷新**，选择 **丹霞原稿（Danxia Editorial）** 并**重启 VNote** 即可完整生效。

> **小提示**：如需在编辑源码模式中也同步显示代码块彩色高亮，请在 **设置 → 编辑器 → Markdown 编辑器** 中开启代码块语法高亮选项。

---

## 仓库目录结构

```text
vnote-theme-danxia-editorial-github-repo/
├── danxia-editorial/          # VNote 主题核心目录（直接复制到 VNote themes 目录）
│   ├── palette.json           # 全局色板与元数据配置
│   ├── interface.qss          # Qt 桌面端界面、目录树、菜单与弹窗样式
│   ├── text-editor.theme      # 编辑模式 Markdown 语法与光标行配色
│   ├── web.css                # 阅读模式排版、表格/引用/代码块与 YAML 高亮
│   ├── *.svg                  # 树形箭头、复选框、单选框等基础控件图标（30 枚）
│   ├── icons/                 # 全量 143 枚双色重绘功能图标
│   └── README.md              # 主题包内简要说明
├── screenshots/               # 预览截图目录
├── CONTRIBUTING.md            # 贡献指南
├── LICENSE                    # MIT 开源协议
└── README.md                  # 项目说明文档
```

---

## 参与贡献

欢迎提交 Issue 或 Pull Request，详情请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 开源协议与致谢

* 本主题基于 [MIT License](LICENSE) 开源，欢迎 Fork、魔改或提交 PR 一起完善。
* 感谢 [VNote](https://github.com/vnotex/vnote) 提供优秀的开源 Markdown 桌面客户端与主题扩展机制。
* 语法高亮配色致谢 [Catppuccin Latte](https://github.com/catppuccin/catppuccin)，视觉空间结构灵感源自 Bear 2 与瑞士编辑部排版风格。
