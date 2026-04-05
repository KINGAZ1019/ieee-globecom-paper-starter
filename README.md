# Generic IEEE Conference LaTeX Template

## 中文说明

这是一个面向 IEEE 会议论文的通用 LaTeX 模板仓库，采用按章节拆分的目录结构，方便改写、复用和公开分享。

### 目录结构

- `main.tex`：论文主入口文件
- `sections/00_abstract.tex`：摘要
- `sections/01_introduction.tex`：引言
- `sections/02_problem_setup.tex`：问题设定与背景
- `sections/03_method.tex`：方法部分
- `sections/04_results.tex`：实验与结果
- `sections/05_conclusion.tex`：结论
- `sections/06_acknowledgment.tex`：致谢（默认未启用）
- `sections/author.tex`：作者与单位信息
- `references.bib`：BibTeX 参考文献

### 模板特点

- 使用标准 `IEEEtran` 文档类
- 章节内容均为中性占位文本，适合替换为自己的论文内容
- 提供图、表、公式和章节引用的基本写法
- 适合单独作为 GitHub 仓库维护
- 附带 `.gitignore`，默认忽略常见 LaTeX 编译产物

### 编译方式

如需生成带参考文献的 PDF，可在当前目录执行：

```powershell
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

如果暂时没有参考文献，也可以先跳过 `bibtex` 步骤。

## English

This repository provides a generic IEEE conference LaTeX template with a section-based structure for clean editing, reuse, and public sharing.

### Layout

- `main.tex`: main manuscript entry point
- `sections/00_abstract.tex`: abstract
- `sections/01_introduction.tex`: introduction
- `sections/02_problem_setup.tex`: problem setup and background
- `sections/03_method.tex`: method section
- `sections/04_results.tex`: experiments and results
- `sections/05_conclusion.tex`: conclusion
- `sections/06_acknowledgment.tex`: acknowledgment (disabled by default)
- `sections/author.tex`: author and affiliation block
- `references.bib`: BibTeX bibliography file

### Features

- Uses the standard `IEEEtran` class
- Keeps all section text neutral and reusable
- Includes placeholder patterns for figures, tables, equations, and cross-references
- Suitable for publishing as an independent GitHub repository
- Ships with a `.gitignore` for common LaTeX build artifacts

### Compile

To build the manuscript with bibliography support, run:

```powershell
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

If you do not need references yet, you can skip the `bibtex` step for early drafts.
