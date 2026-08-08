

# The Hitchhiker's Guide to Agentic AI: From Foundations to Systems

This is the Simplified Chinese translation of *The Hitchhiker's Guide to Agentic AI: From Foundations to Systems* by Haggai Roitman, authorized by the original author, translated and edited by Andy Bo Wu, and released under CC BY-SA 4.0.

- Original online version: <https://arxiv.org/abs/2606.24937>
- Original version: arXiv:2606.24937v1, Book Version 1.2.2
- Chinese PDF: [agentic-ai-zh-cn.pdf](agentic-ai-zh-cn.pdf)
- License: [CC BY-SA 4.0](LICENSE.md)

## Book Overview

Starting from the foundations of modern LLMs, this book progressively moves toward deployable agentic AI systems. It covers the Transformer architecture, GPUs and distributed systems, reinforcement learning, PPO/DPO/GRPO, reward models, SFT, large reasoning models, LLM evaluation, RAG, memory systems, agent orchestration, MCP, A2A, multi-agent systems, agent development frameworks, and agentic UIs.

This is not an official Chinese edition, and it does not imply that the original author or arXiv has reviewed or endorsed the translation word-for-word. For critical technical details, please refer to the original English version.

## Translator's Notes and Contact

The translation adapts Chinese expressions and layout where necessary while remaining faithful to the original meaning. Terminology strives for consistency, and equations, code, proper nouns, and citations are kept traceable to the original book. Any omissions, mistranslations, or formatting issues are the translator's responsibility and do not reflect the original author's views or statements.

- Simplified Chinese Translation & Editing: Andy Bo Wu
- Email: <andybowu@gmail.com>
- GitHub: <https://github.com/andybowu>
- LinkedIn: <https://www.linkedin.com/in/andybowu/>
- X: <https://x.com/andybowu>

## Repository Structure

```text
agentic-ai-zh-cn.pdf    Simplified Chinese PDF
zh/                     Simplified Chinese LaTeX source
source/book.bib         BibTeX file for references
source/figures/         Image assets
docs/GLOSSARY.md        Glossary
docs/BUILD.md           Build instructions
LICENSE.md              License information
NOTICE.md               Attribution and modification notes
```

## Build

The Chinese translation is built using XeLaTeX. See [docs/BUILD.md](docs/BUILD.md) for details.

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=output/pdf zh/book-zh.tex
```

## Feedback

Feel free to submit typos, omissions, terminology suggestions, or formatting issues via GitHub Issues, or reach out to the translator using the contact information above. When providing feedback, please try to include the PDF page number, section title, or corresponding source location.

## Attribution

- Original Author: Haggai Roitman
- Simplified Chinese Translation & Editing: Andy Bo Wu

This translation retains attribution to the original author and notes modifications made for translation and layout adaptation. Any redistribution or adaptation must preserve attribution, indicate modifications, and continue to use the CC BY-SA 4.0 license.
