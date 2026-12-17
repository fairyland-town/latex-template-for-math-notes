# 常见排版与工程避坑清单（Pitfalls & Fixes）

按问题类别整理为 10 条高价值规则（已去重与合并早期试错记录）：

## 1. 彩色盒内禁止浮动体，正文插图用 `[H]` 固定
- **现象**：`tcolorbox`（`example`、`definition`、`remark`）内用 `\begin{figure}[htbp]` 会报错 `Not in outer par mode`；正文里用 `[htbp]` 则可能浮动到“引导句”与其“公式”之间。
- **修复**：盒内插图用 `\begin{center}\includegraphics[width=...]{...}\end{center}`；正文带标题插图引入 `\usepackage{float}` 并改用 `\begin{figure}[H]` 原地固定。

## 2. 配色宏改用 `\begingroup\color{...}`，消除盒内多余空行
- **现象**：`\cblue{\begin{enumerate}...\end{enumerate}}` 若用 `\textcolor`，其内部 `\leavevmode` 会在盒子标题下方平白插出一整行空白。
- **修复**：在 `config/mathmacros.tex` 中定义为 `\ifmmode{\color{...}#1}\else\begingroup\color{...}#1\endgroup\fi`。

## 3. 盒子标题直连公式的间距、防孤立标题与短例题防拆页
- **现象**：`definition`/`example` 标题后直接接 `\[ ... \]` 或 `align*` 时会多出一行空白；页尾仅剩 2 行时盒子只印标题；页尾短例题把 1 行文字留上页、插图拆到下页。
- **修复**：
  - 标题后无引导文字、直连 `\[ ... \]` / `align*` 时，在公式前加 `\vspace{-0.5\baselineskip}`，保持与 `Remark`/`Example` 一致的适度呼吸空间；
  - `theorems.tex` 的 `mathboxbase` 中设置 `lines before break=4`；
  - 页尾被拆成“文字在上页、图在下页”的短例题前加 `\newpage` 保持图文同页。

## 4. `ctexbook` 缩进对齐：`Q:`/`A:`、小标题与多编号证明
- **现象**：`ctexbook` 默认首行缩进两字符，导致正文中未加 `\noindent` 的 `\textbf{Q:}`、`\textbf{1. ...}` 缩进，而带 `\par\noindent` 的 `\textbf{A:}` 或后续正文顶格；多编号证明开头直接写 `1)` 会错位。
- **修复**：
  - 正文所有 `Q:` 与 `A:` 分别写成 `\noindent\textbf{Q:}` 与 `\par\noindent\textbf{A:}`，左端顶格且分占两行；
  - 正文 `\textbf{1. ...}` 小标题统一加 `\noindent`；
  - 多编号证明开头加 `\mbox{}\par\noindent`。

## 5. 长公式分行、链式推导对齐与独立 `Recall:`
- **现象**：`where ...` 或 `\int_\R ...` 挤在行内触发换行会把前两行词距拉得稀稀拉拉；`align*` 按 `=` 对齐导致连续 `\implies` 左右错位；`Recall` 孤立挂在行尾。
- **修复**：
  - 过长行内式改用居中 `\[ ... \]` + `\par\noindent` 分行，`where ...` 用 `\\ where ...` 另起一行，`Recall:` 单独置于公式上一行；
  - 链式推导在 `align*` 中将 `&` 放在左端 `\implies` 处。

## 6. 忠实保留课堂笔记原生逻辑流与对称结构
- **现象**：把“先写结论/先直接展开再推导、写到中途嫌长才临时设 $A(t)$”的笔记强行改写成开头预先 `Let $A(t)=\dots$`，或推导前提前剧透方法名（如 `Higher-order approximation (Milstein Method):`），以及章尾留 2 行已在下一章开头展开的半截预告。
- **修复**：严格按原笔记记号出现时机与推导顺序还原；并列方法使用对称的 `\begin{definition}[...]` 盒子；已在下一章开头完整展开的 2 行预告小节直接删去。

## 7. 手写符号精准还原（`\nsim`、`=`、空心星号与 `\textcircled`）
- **修复对照**：
  - “无关”波浪斜杠：全书统一用 `\nsim`（`amssymb`，严禁残余 `\not\propto`）配合 `\underset{\cred{\text{与 }X_t\text{ 无关}}}{\nsim}`；
  - 波浪下划线引出等价定义（如 $\theta$ 下方画波浪线引出 $\E(X_t)$）：写作 `=`（$\theta = \E(X_t)$），不要误作 `\sim`；
  - 空心五角星重点（☆）：引入 `pifont` 用 `\item[\ding{73}]`；
  - 圆圈标注：在 `mathmacros.tex` 用 TikZ 自适应圆圈重定义 `\textcircled`（`inner sep=1.5pt`），避免原生固定圆圈压盖字母。

## 8. TikZ 真实随机轨迹、散点云与 `\clip` 边界余量
- **修复对照**：
  - 布朗运动 / SDE 轨迹用独立 `.py` 脚本（勿用 PowerShell `python -c "..."`）生成 150–250 步随机游走；MC 多路径用 Brownian bridge 到有序终点自然发散，禁止 `min/max` 硬截断平顶；参数估计用 200+ 个 `0.45pt` 带高斯噪声的细小散点云；
  - `\clip (xmin,ymin) rectangle (xmax,ymax)` 上下左右为 `node[above]`、`node[below=18pt]` 等标签多留 `0.4–0.6` 单位，避免纵轴顶端（如 $\rho(x,t)$、$X_t$）被裁剪。

## 9. 长节名页眉重叠与作业紧凑排版
- **修复对照**：
  - 所有 `\section` 均用 `\section[短标题]{完整标题}` 避免 `fancyhdr` 左右页眉碰撞；
  - 每章末尾固定 `\newpage\section{课后习题}` 另起一页；现成作业 PDF 用 `\begin{enumerate}[label=\arabic*., leftmargin=*]` 纯黑列表（**不套 `example` 盒子与空 `solution`**），仅补充讲义用 `remark` 盒子；正文例题改用每节重置的 `\renewcommand{\theEx}{\arabic{Ex}}`。

## 10. 目录隔离、自动清理与顶层 PDF 文件锁
- **修复对照**：源码收拢于 `latex/`，图片与临时文件隔离；`compile.bat` 编译后自动拷贝 `main.pdf` 至 `..\<书名>_LaTeX.pdf` 并删除 `.aux/.log/.out/.toc`。若用户正打开顶层 PDF 导致 `Copy-Item` 被占用，先确认 `latex/main.pdf` 编译成功，再提示关闭阅读器后覆盖。
