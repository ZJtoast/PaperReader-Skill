---
name: paper-reader
description: Create or revise a full or simple offline HTML reading report for a research paper. Use for English or Chinese requests for a paper walkthrough in this report format, including a simple edition derived from an existing full report.
---

# PaperReader

Use the supplied paper, PDF, or existing report as the starting point. Deliver one self-contained HTML file per requested paper, edition, and language. An HTML index is optional for a collection.

## Edition and language

Read the [shared report rules](references/report-format.md) and the guide for the requested edition.

- **Full edition (default).** Follow the [full-edition guide](references/full-edition.md) to explain the paper's reasoning, trace the method, and interpret its experiments.
- **Simple edition.** Follow the [simple-edition guide](references/simple-edition.md) for a shorter Motivation and Method with the complete Overview and Evaluation. If a full report exists, use it as the starting point and check it against the paper.
- **Language.** Accept prompts in Chinese or English. Use the requested report language, or follow the language of the prompt when none is specified. If the user requests both languages, produce a matching pair. Use the report language for explanations, captions you write, definition cards, pseudocode comments, and control labels. Keep the paper's original title, identifiers, equations, and quoted figure labels. In Chinese prose, retain established English terms and explain them in Chinese through the definition cards.

For every expanded definition card, use two body sections, **Meaning** and **Role in this paper**. In Chinese, label them **含义** and **在本文中的作用**. Keep a verified full name in the heading when useful. Omit separate expansion and source rows. Explain the term through concrete details, then describe how the paper uses it.

Start with the paper's full title. Use the exact English H2 headings **Overview**, **Motivation**, **Method**, and **Evaluation**, in that order, in both editions and all report languages. Write subsection headings as descriptive noun phrases.

Use crops from the paper PDF as the default figures. Use short captions that identify what the reader is looking at, with the original figure number and page link for PDF crops. Render any explanatory pseudocode as a readable algorithm block with typeset math. Use the shared rules to check the actual desktop rendering, including the original figures, pseudocode, and offline behavior.
