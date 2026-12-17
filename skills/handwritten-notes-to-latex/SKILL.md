---
name: handwritten-notes-to-latex
description: End-to-end workflow for converting multi-page handwritten math note PDFs into a clean, modular LaTeX project and compiled PDF, designed to pair with the user's `personal-math-notes` template. Covers parallel page transcription, date/recall lecture sectioning, midterm/homework placeholder chapters, high-contrast ink color preservation, TikZ diagram redrawing, clean directory separation (`latex/` vs top-level PDF), and visual QA.
---

# Handwritten Math Notes to LaTeX (手写数学笔记转 LaTeX 工作流)

> **定位**：本 Skill 是 `personal-math-notes` 模板的**上游采集与工程化流水线**，专注于把长篇手写笔记 PDF（20–60+ 页）无遗漏地转化为模块化 LaTeX 工程与出版级 PDF。

---

## 1. 目录与交付物规范（保持顶层一眼清晰）

工作目录（例如某门课程文件夹）顶层只保留 3 类清晰可见的条目，**绝不把 `.aux`/`.log`/`.out`/`.toc` 散落在根目录**：

```text
<course-folder>/
├── <原笔记>.pdf                    # 用户提供的原始手写 PDF
├── <书名>_LaTeX.pdf                # 最终编译输出的 LaTeX PDF（顶层直接可见）
└── latex/                          # 完整的 LaTeX 模板与源码工程
    ├── main.tex
    ├── personal.tex
    ├── compile.bat                 # 编译后自动拷贝 PDF 到 ../ 并清理临时文件
    ├── config/
    ├── chapters/
    │   ├── 00-template/chap.tex
    │   └── NN-topic/chap.tex
    └── figures/
        ├── tikz/*.tex              # TikZ 源码备份
        └── fig-*.png               # 220 DPI 导出图
```

---

## 2. 端到端 7 步工作流

### Step 1: 初始化 `latex/` 工程与个性化配置
1. 从 `personal-math-notes` 的 `assets/template/`（或用户指定的仓库）复制核心文件到 `<course-folder>/latex/`。
2. 更新 `latex/personal.tex`：
   - 设置封面信息（`\myTitle`、`\mySubtitle`、`\myAuthor`、`\myCourse`）。
   - 若正文为英文/中英混排且希望盒子标签使用英文原文（`Definition`、`Theorem`、`Remark`、`Example`、`Proof`、`Solution`），将 `\else` 分支的环境名同步设为英文并设 `\def\nmLParen{ (}`、`\def\nmRParen{)}`。
   - 若希望正文的 `Example` 每节从 `1` 简洁计数（`Example 1`、`Example 2`），在 `latex/config/theorems.tex` 中将 `\renewcommand{\theEx}{\thesection.\arabic{Ex}}` 改为 `\renewcommand{\theEx}{\arabic{Ex}}`（`Definition`/`Theorem`/`Proposition` 仍保留章节号）。
   - 保留模板 5 大色系定理盒子配色，并在 `personal.tex` 追加高对比度笔迹色板（`inkRed`、`inkBlue`、`inkGreen`、`inkPurple`、`inkOrange`、`inkAmber`、`inkHighlight`）。
3. 在 `latex/config/mathmacros.tex` 追加笔迹着色宏（`\cred{}`、`\cblue{}`、`\cgreen{}`、`\cpurple{}`、`\corange{}`、`\camber{}`、`\chl{}`）时，**必须使用 `\ifmmode{\color{...}#1}\else\begingroup\color{...}#1\endgroup\fi`**（不要用会触发 `\leavevmode` 的 `\textcolor`），避免包裹盒内 `enumerate`/`align*` 时平白多出一行空白；同时追加本学科常用符号宏，以及用 TikZ 自适应圆圈重定义 `\textcircled`（`\tikz[baseline=(char.base)]{\node[shape=circle,draw,inner sep=1.5pt]{#1};}`）。
4. 在 `latex/config/packages.tex` 按需补充宏包（`\usepackage{cancel}`、`\usepackage{pifont}` 用于空心五角星 `\ding{73}`、`\usepackage{float}` 用于 `[H]` 固定插图）；在 `latex/config/theorems.tex` 的 `mathboxbase` 中设置 `lines before break=4`，防止盒子页尾只留孤立标题。

### Step 2: 渲染 PDF 页面图（隔离在临时目录）
- 用 `pdfinfo <原笔记>.pdf` 确认总页数。
- 用 `pdftoppm -png -r 150 "<原笔记>.pdf" "<scratch>/pages/page"` 将全书导出为临时 PNG（**不要放在用户工程目录内**）。

### Step 3: 并行多模态逐页转写（防上下文溢出与漏写）
- **禁止**把几十张图片直接塞进主对话上下文；按 **6–8 页/批** 派发给只读多模态子代理（`research`），要求返回**纯文本**转写稿。
- 每个子代理必须遵守：
  1. 按 `## Page XX` 逐页 100% 完整转写，**不得概括或省略任何推导、旁注或例题**。
  2. 识别每次课的边界标记：支持**手写框选日期**（如 `2026.9.7`、`2026.10.19`）或 `racll` / `recall` 标记，分别标注为 `### [CLASS DATE: ...]` 或 `### [RACLL / CLASS START] ...`。
  3. 用内联标签保留非黑色笔迹颜色（如 `[RED: ...]`、`[BLUE: ...]`、`[GREEN: ...]`、`[PURPLE: ...]`）。
  4. **静默修正**明显的英文单词拼写错误或明显笔误（不在源码留注释）。
  5. 为每张手绘图形输出 `[DIAGRAM: ...]` 几何描述（坐标轴、标签、曲线、配色），供下一步 TikZ 重绘。

### Step 4: TikZ 高精度重绘插图
- 在 `latex/figures/tikz/fig-<name>.tex` 中使用 `\documentclass[tikz,border=4pt]{standalone}` 编写重绘图。
- **随机波动与散点真实感**：
  - 布朗运动 / SDE 轨迹图**禁止使用十来段的粗折线**，应通过独立 `.py` 脚本（避免在 PowerShell 下用 `python -c "..."` 导致 `\n`/`$` 转义丢失）生成 150–250 步的高密度随机游走坐标，还原真实的锯齿随机波动。
  - 蒙特卡洛（MC）多路径扩散图用 Brownian bridge 到有序终点（如 $W_T^{(1)} > W_T^{(2)} > W_T^{(i)} > W_T^{(N)}$）生成自然发散轨迹，禁止硬截断 `min/max` 产生平顶直线。
  - 参数估计 / 矩估计散点图**不要擅自加虚线拟合或规则排列**，应生成 200+ 个细小（如 `0.45pt`）且带真实高斯噪声的离散散点点云。
- **必须加 `\clip`** 控制画布边界，且为下方/侧方标签留足余量（`below=18pt` 等需相应扩大 `\clip` 下界）。
- 批量用 `xelatex` 编译并用 `pdftoppm -png -r 220 -singlefile` 导出到 `latex/figures/fig-<name>.png`，随后清理 `figures/tikz/` 下的 `.aux/.log/.pdf`。

### Step 5: 章节组织与结构化排版
1. 按主题拆分为 `latex/chapters/NN-topic/chap.tex`，保留 `\ifx\allfiles\undefined ... \fi` 独立编译头尾。
2. 每次上课按日期或 `racll` 作为该章下的 `\section`，**务必使用短节名参数**避免页眉重叠：
   ```latex
   \section[Lecture 2 (2026.9.14)]{Lecture 2 (2026.9.14): Probability Space, ...}
   % 或按 Recall 划分时：
   \section[Lecture 2 (Recall)]{Lecture 2 (Recall): Distributions, Moments, ...}
   ```
3. 合理映射到模板环境：`definition`、`theorem`、`lemma`、`corollary`、`proposition`、`example`、`remark`、`proof`、`solution`。
   - 原笔记中的 `E.g.:` / `Eg:` 应完整放入 `\begin{example}`（不要塞进单行长公式中）。
   - `Q:` 与 `A:` 问答统一写成 `\noindent\textbf{Q:}` 与 `\par\noindent\textbf{A:}`，确保左端顶格对齐并强制分占两行。
   - 多编号证明（如 `\begin{proof}[Proofs of 1, 4, 5, 6]`）开头用 `\mbox{}\par\noindent` 使第 1 条与后续编号对齐；正文中的 `\textbf{1. ...}` 小标题统一加 `\noindent`，避免 `ctex` 默认首行缩进导致“标题缩进、正文顶格”的倒挂视觉。
   - 连续推导（如条件期望链式推导）优先将 `align*` 的 `&` 锚点放在左端 `\implies` 处，避免按 `=` 对齐导致箭头左右错位；例题首行末尾的 `where ...` 若拉宽首行字距，用 `\\ where ...` 换到第二行开头。
   - **符号与语义精准还原**：手写“无关”波浪斜杠统一用 `\nsim`（`amssymb`，禁止残余 `\not\propto`）并用 `\underset{\cred{\text{与 }X_t\text{ 无关}}}{\nsim}` 直接标注；注意区分“波浪下划线引出等价定义”（如 $\theta$ 下方画波浪线引出 $\E(X_t)$ 应写作 $\theta = \E(X_t)$ 而非 $\sim$）；手写空心五角星重点标记使用 `\item[\ding{73}]`（`pifont`）；像 `dW_t^{(1)}dW_t^{(2)} = \rho dt` 等条件须完整写出“$\rho$ 为相关系数，独立时为 $0$”；保留原笔记虚线分界线。
   - **盒子间距、对称性与图文不拆页**：
     - 盒子标题后无引导文字、直连 `\[ ... \]` 或 `align*` 时，在公式前加 `\vspace{-0.5\baselineskip}`，保持与 `Remark`/`Example` 一致的适度呼吸空间。
     - 并列方法（如 `Euler--Maruyama` 与 `Milstein`）使用对称的 `\begin{definition}[...]` 盒子，且遵循原笔记顺序先推导、最后再给出命名盒子；`Recall:` 单独置于公式上一行；含长公式导致词距不均的段落改用居中 `\[ ... \]` + `\par\noindent` 分行。
     - 正文插图使用 `\begin{figure}[H]` 固定原地，防止浮动拆散文字与公式；页尾拆页的短例题前加 `\newpage` 保持图文同页；已在下一章开头完整展开的 2 行“下节预告”直接删去。
   - **保持课堂笔记原生逻辑流（禁止改写成“教材/标准证明书”风格）**：严格按原笔记的书写顺序还原——先写结论再写推导、或先直接展开完整表达式，**中途写到后面嫌长才临时引入简化记号**（例如先直接写 $e^{-\int_0^t \alpha(s)\,\mathrm{d}s}$，写两步后再用红字引入 $A(t) = \int_0^t \alpha(s)\,\mathrm{d}s$），**绝不**自作主张在一开头就预先 `Let $A(t)=\dots$` 或把笔记重排成教科书式严谨证明。
4. **未上传测验/作业预留章节**：若课程包含期中/期末测试或尚未整理的作业汇编，可按时间顺序单独建章（如 `chapters/03-midterm-exam/chap.tex`），用 `\clearpage \thispagestyle{plain} ... \clearpage` 预留整页空白，方便后续直接填充。
5. **课后作业（Homework）排版规范**：每章末尾固定设 `\newpage\section{课后习题}`，所有习题章节均另起一页开始，不紧接正文同页排布。录入现成作业 PDF 时：
   - 用 `\subsection{Homework N (Due on ... --- Lecture M: ...)}` 挂接对应课次并保留目录索引。
   - 题目正文**不要套用 `example` 盒子/灰框**，也不要在每题后加空 `\begin{solution}` 占位，直接使用纯黑编号列表 `\begin{enumerate}[label=\arabic*., leftmargin=*]`，保持与原作业 PDF 一致的紧凑间距；若有 `Supplementary Lecture Notes` 等讲义补充块，再使用 `remark` 浅色盒子。
   - 若某章暂缺作业，用注释占位（如 `% 注：Homework 5 暂缺`）方便后续补充。
6. 更新 `latex/main.tex` 的 `\include{...}` 列表，并升级 `latex/compile.bat` 使其编译后自动同步 PDF 到 `..\<书名>_LaTeX.pdf` 并清理临时文件；若顶层 PDF 被阅读器占用，先确认 `latex/main.pdf` 编译无误并提示用户关闭阅读器后覆盖。

### Step 6: 双轮编译与日志检查
```powershell
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```
- 检查两次退出码均为 `0`，检索 `main.log` 确认无 `^!`、`LaTeX Error`、`Undefined control sequence`。

### Step 7: 逐页核对与视觉抽检（必做）
- **逐页源码核对**：派发只读子代理将原 PDF 页面图与对应 `.tex` 逐页比对，补全所有遗漏的中间推导步、基础规则证明、旁注草图与过渡小节。
- **视觉抽检**：用 `pdftoppm -png -r 110 main.pdf <scratch>/preview/page` 渲染输出页，派发子代理抽检封面、目录、跨页盒子、彩色字迹对比度、页眉与 TikZ 插图，重点排查：
  - 页眉左右 `\leftmark` / `\rightmark` 是否碰撞
  - TikZ 标签是否被 `\clip` 裁剪、布朗轨迹是否足够密集
  - 长公式是否超出右边界、盒子标题是否孤立留在页尾

---

## 常见避坑清单

详细踩坑记录与修复对照见：[references/pitfalls-and-fixes.md](references/pitfalls-and-fixes.md)。
