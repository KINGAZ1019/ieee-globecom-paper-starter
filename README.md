# GlobeCom Paper Starter

Select a README language:

- [English](README.en.md)
- [简体中文](README.zh-CN.md)

This repository provides a generic IEEE GLOBECOM-style LaTeX starter.
GitHub only auto-displays one root `README.md`, so the full documentation is split into separate language files.

<!--

## 中文

这是一个面向 IEEE GLOBECOM 风格会议论文的通用 LaTeX 起步模板。
它基于标准 `IEEEtran` conference 文档类构建，保留了公开仓库友好的中性占位内容，便于你快速替换成自己的论文。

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

- 使用通用、可复用的章节占位文本
- 默认不启用参考文献，避免公开仓库中暴露现有引文
- 不保留特定项目的方法命名、公式组织或实验叙述
- 仅保留一个完全通用的示例公式，方便测试数学环境
- 默认文件名保持中性，用户可按论文需要自行重命名

### 使用方式

1. 修改 `main.tex` 中的论文标题
2. 填写 `sections/author.tex` 中的作者与单位信息
3. 将 `sections/01_section_one.tex` 到 `sections/05_section_five.tex` 替换为自己的正文
4. 如果需要引用文献，再启用 `main.tex` 中被注释的 bibliography 配置

### 说明

这是一个通用 starter，而不是官方投稿包的镜像。
正式投稿前，仍建议你根据目标年份的征稿说明和作者指南自行核对格式要求。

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
-->

<!--
## English

This repository is a generic LaTeX starter for IEEE GLOBECOM-style conference papers.
It is built on the standard `IEEEtran` conference class and keeps the tracked content neutral, reusable, and safe for public sharing.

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

- Neutral and reusable placeholder text
- References disabled by default
- No project-specific method naming, formula flow, or evaluation narrative
- A single universally known sample equation for math formatting checks
- Intentionally generic section filenames that you can rename later

### How To Use

1. Update the paper title in `main.tex`
2. Fill in `sections/author.tex`
3. Replace `sections/01_section_one.tex` through `sections/05_section_five.tex` with your own content
4. Uncomment the bibliography lines in `main.tex` only when you are ready to add references

### Note

This is a reusable starter, not a copy of an official event package.
Before final submission, you should still verify the format against the author instructions for your target year.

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
-->
