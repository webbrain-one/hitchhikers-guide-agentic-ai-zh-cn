# Build

本仓库的中文译本使用 XeLaTeX 构建。

## Requirements

- TeX Live 或 MacTeX
- `latexmk`
- XeLaTeX
- `ctex`
- `natbib`
- `tcolorbox`

## Build PDF

从仓库根目录运行：

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=output/pdf zh/book-zh.tex
```

生成结果：

```text
output/pdf/book-zh.pdf
```

## Clean

```bash
latexmk -C -outdir=output/pdf zh/book-zh.tex
```

## Quick QA

```bash
pdfinfo output/pdf/book-zh.pdf
rg -n "(Undefined control sequence|LaTeX Error|Citation .* undefined|Reference .* undefined|Missing character|Overfull)" output/pdf/book-zh.log
```

如果 `rg` 没有输出，通常表示没有未定义引用、缺字或 overfull 行。
