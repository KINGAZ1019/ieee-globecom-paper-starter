# Generic IEEE Paper Skeleton

## 中文

这是一个适合公开仓库使用的通用 IEEE 论文骨架模板。
它不包含特定研究问题、专有公式推导、真实引用内容或带有明显项目痕迹的章节标题。

### 文件结构

- `main.tex`：主入口
- `sections/00_abstract.tex`：摘要占位
- `sections/01_section_one.tex`：正文占位一
- `sections/02_section_two.tex`：正文占位二
- `sections/03_section_three.tex`：正文占位三
- `sections/04_section_four.tex`：正文占位四
- `sections/05_section_five.tex`：正文占位五
- `sections/06_acknowledgment.tex`：可选致谢
- `sections/author.tex`：作者信息占位
- `references.bib`：可选参考文献文件

### 设计原则

- 仅保留中性占位文本
- 不默认启用参考文献
- 不保留原论文的方法命名、公式结构或实验组织方式
- 仅提供一个完全通用的示例公式，便于测试排版

### 编译

默认情况下可直接执行：

```powershell
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

如果之后需要引用文献，再取消 `main.tex` 中的参考文献注释并执行：

```powershell
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

## English

This repository is a public-safe IEEE paper skeleton.
It intentionally avoids project-specific formulas, real citation content, and section titles that expose a particular manuscript structure.

### Layout

- `main.tex`: main entry point
- `sections/00_abstract.tex`: abstract placeholder
- `sections/01_section_one.tex`: body placeholder one
- `sections/02_section_two.tex`: body placeholder two
- `sections/03_section_three.tex`: body placeholder three
- `sections/04_section_four.tex`: body placeholder four
- `sections/05_section_five.tex`: body placeholder five
- `sections/06_acknowledgment.tex`: optional acknowledgment
- `sections/author.tex`: author block placeholder
- `references.bib`: optional bibliography file

### Principles

- Neutral placeholder text only
- References are disabled by default
- No method-specific naming, formula patterns, or experiment layout from the source manuscript
- A single universally known sample equation is kept only for formatting demonstration

### Compile

By default, run:

```powershell
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

If you later decide to use references, uncomment the bibliography lines in `main.tex` and run:

```powershell
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```
