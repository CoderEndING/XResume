# CoderEnd - 个人主页 / 简历 / 作品集

三页统一的**杂志 / 编辑风格**静态站点，设计语言参照 [xddcore 个人主页](https://xddcore.github.io/)：暖白纸色（`#f7f5f0`）、墨色正文、赭红点缀、衬线大标题、等宽小字、细线分隔、真实照片驱动。

## 页面结构

| 文件 | 用途 | 说明 |
|---|---|---|
| `index.html` | 聚合首页 | 照片驱动的门户，导航进入「简历」与「作品集」。访问 `XResume/` 默认看到此页。 |
| `resume.html` | 求职简历 | 统一设计语言的双栏简历，含项目锚点与技术脉络。适合投递 HR，可导出 PDF。 |
| `portfolio.html` | 项目作品集 | 项目作品横排列表、开源社区（XCET）、竞赛荣誉、论文期刊页截图与完整信息栏、联系区。 |
| `assets/` | 论文截图 | `paper-01~05.png`：从各论文 DOI 期刊页截取的标题信息区（含署名/卷期/DOI）。 |
| `style.css` | 共享设计系统 | 设计变量、衬线字体、masthead、页脚、通用组件、首页样式。 |
| `resume.css` | 简历样式 | 杂志化双栏布局 + `@media print` A4 紧凑单栏导出样式。 |
| `portfolio.css` | 作品集样式 | 项目横排列表、开源社区、竞赛列表、论文列表、联系区。 |

三页通过顶部 masthead 互相链接；作品集的项目卡片点击跳转到 `resume.html` 对应项目锚点。

## 设计语言（与参考站一致）

- **配色**：纸色底 `#f7f5f0`、墨色 `#242723`、赭红点缀 `#944531`、细线 `#d8d5cc`
- **字体**：衬线展示字体 Instrument Serif（跨域引用 xddcore 托管，带宋体/Georgia fallback）；正文 PingFang/微软雅黑；辅助信息用等宽字体
- **版式**：细线分隔、大留白、衬线大标题、等宽小字 meta、图片驱动
- **克制**：无渐变按钮、无药丸标签墙、无强阴影卡片；强调内容而非装饰

## 图片说明

首页入口图与作品集首屏照片使用 Unsplash 免费图片直链作为**题材示意图**（电路、芯片、实验室），不冒充个人作品实拍。替换为自己的照片：直接改 HTML 中的 `<img src="...">` 即可。

作品集项目配图在 `assets/`：`rtos-arch.jpg`、`eworkbench-zone.png`、`motor-board.webp`、`fpga-chaos.jpg` 为对应项目的架构图 / 截图 / 实拍；`sim-platform.svg` 是**按简历中的功能描述绘制的仿真平台界面示意**（右下角带「界面示意」角标），不是实机截图，如有可公开的真实截图可直接替换。

## 使用方法

1. **浏览**：双击任意 HTML，或在本目录运行 `python -m http.server` 后访问 `http://localhost:8000`。
2. **导出简历 PDF**：打开 `resume.html`，`Ctrl+P` → 另存为 PDF，A4、勾选"背景图形"。打印时自动切换紧凑单栏，导航/页脚/悬浮按钮隐藏。
3. **部署**：纯静态，推送到 GitHub/Gitee Pages 即可，无构建步骤。

## 修改内容

- 简历文字：编辑 `resume.html`。
- 作品集项目/论文：编辑 `portfolio.html`。论文配图在 `assets/paper-01~05.png`，可直接替换为更清晰的正式截图。
- 主题色：编辑 `style.css` 顶部 `:root` 变量，三页同步生效。

## 论文

作品集页的 5 篇论文通过 Crossref / OpenAlex 按作者 **Zixuan Wang**（西安邮电大学，与 Pengfei Ding、Ke Li 合作）核实，均为混沌系统 + 图像加密方向的 SCI 期刊论文，已填真实题目、作者、期刊卷期与 DOI 直链，按年份排列：

1. Generation multi-scroll chaotic attractors… — Physica Scripta 99(4), 2024 — `10.1088/1402-4896/ad2b3f`
2. Design and analysis of image encryption based on memristor chaotic systems… — Physica Scripta 99(7), 2024 — `10.1088/1402-4896/ad56cf`
3. A novel chaotic system with 2-D grid multi-scroll… — Analog Integr. Circuits 123(1), 2025 — `10.1007/s10470-025-02345-9`
4. Construction of memristor chaotic system without equilibrium point… — J. Supercomputing 81(15), 2025 — `10.1007/s11227-025-07890-8`
5. Analysis of chaotic system with multi-scroll attractors generated in two directions… — Physica Scripta 100(11), 2025 — `10.1088/1402-4896/ae1e3d`

> 注：OpenAlex 按姓名匹配会混入同名研究者，以上 5 篇均经过 DOI 与作者组合交叉核实。请在手机上核对署名无误。论文配图是从各论文 DOI 期刊页（IOPscience / Springer）截取的标题信息区，存于 `assets/`。SCI 全文多需订阅，故未截取正文首页。

## 待补充

- 如有项目开源仓库 / 演示视频，可在作品卡片 `.source-links` 增加外链。
- 如需正式论文 PDF 首页截图，可自行替换 `assets/` 中的图片。
