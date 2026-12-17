# Changelog / 更新日志

仅记录重要里程碑版本与主要功能变更。

---

## v1.1.0 (2026-12-17)

- **新增配套 Skill `handwritten-notes-to-latex`**（`skills/handwritten-notes-to-latex/`）：提供从 20–60+ 页手写数学笔记 PDF 与课后作业/解答 PDF 到模块化 LaTeX 工程与成品 PDF 的端到端 7 步工作流（含并行逐页转写、高密度 TikZ 随机轨迹重绘、作业紧凑排版与 `pdfpages` 附录汇编、逐页视觉 QA 与 10 条避坑指南）。
- **增强通用模板基础配置**（根目录与 `skills/personal-math-notes/assets/template/` 同步更新）：
  - `personal.tex`：新增高对比度手写笔迹色板（`inkRed` ～ `inkHighlight`）。
  - `config/mathmacros.tex`：新增 `\cred` ～ `\chl` 笔迹着色宏（基于 `\begingroup\color{...}` 避免盒内换行空行）与自适应 TikZ `\textcircled`。
  - `config/packages.tex`：补充 `cancel`、`pifont`、`float`、`pdfpages` 常用宏包。
  - `config/theorems.tex`：`mathboxbase` 增加 `lines before break=4`，防止跨页盒子在页尾只留孤立标题。
- **文档更新**：同步更新 `README.md` 与 `README_EN.md`，补充 `handwritten-notes-to-latex` 使用说明与目录结构。

---

## v1.0.0

- **初始模板发布**：提供基于 `ctexbook` + `tcolorbox` 的个人数学笔记 LaTeX 模板（5 大核心色系定理环境、共享编号与中英双语切换、单文件配置 `personal.tex`、通用数学快捷宏库 `mathmacros.tex` 与封面/目录样式 `cover.tex`）。
- **配套 Skill `personal-math-notes`**：提供 AI 写作技能包、便携模板副本与一键安装脚本 `scripts/install.sh`。
