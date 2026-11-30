# Shared report format

## Document and sources

Write for desktop reading and printing. Embed styles, scripts, definitions, and images in the HTML so that opening the file offline is sufficient. Keep source PDFs, drafts, crop previews, build scripts, and validation records outside the deliverable folder. Publish reports externally only when requested.

Use the paper's complete English title, checked against the original, as the H1, browser title, and link text in an optional index. If the paper has no official English title, preserve its published title. Identify editions through files or folders. Start the report directly with the title and Overview. Keep the four main sections in order and use descriptive subsection headings. Write plainly in the report language, explaining the paper's argument without course schedules, exercises, reader praise, or tutorial dialogue.

Place source and version information with the relevant figure, citation, or short end reference. Keep section anchors for internal references. Omit title banners, author metadata cards, insertion placeholders, fixed toolbars, sidebars, cross-paper navigation, contents panels, export and print buttons, and back-to-top controls.

## Definitions and cited papers

Make each occurrence of a recognized term clickable in editable report text, including headings, lists, tables, and captions. Cover abbreviations, datasets, benchmarks, models, metrics, methods, mechanisms, systems, and important cited papers. Map full names, abbreviations, case variants, and aliases to the same record. Distinguish different meanings by context. Keep formulas, code, external links, and source images intact. Use the editable caption for key terms in an image. Use one control per passage and avoid nested buttons.

Open a collapsed card at the point of reading. Use the term or cited paper's title as the heading and keep the category when helpful. If an abbreviation has a verified official full name, include it next to the name. Omit standalone expansion, naming-origin, and source rows, including placeholders for missing expansions. Put citation links in the surrounding report where the claim or work is discussed.

The body has two sections, in this order. Use these labels in Chinese and the corresponding labels in English.

- **含义 / Meaning.** Explain the term in plain language. Give enough detail for a first-time reader to say what it acts on, how it works or is measured, and what it produces or describes. Choose the details that matter for the type of term. If a decision still feels abstract, show a short example with a specific input and outcome. Keep enough detail to make the meaning usable in both report editions.
- **在本文中的作用 / Role in this paper.** Explain where the authors use it, what they do with it, and what part of the method, comparison, or result it helps the reader understand.

| Card | Concrete details for the meaning |
| --- | --- |
| Dataset or benchmark | Where the data comes from, what one sample contains, the unit, the task, and what the benchmark evaluates. Put result-sensitive settings in Evaluation. |
| Metric | The quantity it measures, how it is computed or aggregated, the unit, and how to interpret a larger or smaller value. |
| Method, mechanism, model, or system | The input or object it acts on, the main operation or decision rule, and the result. Include an important condition when it changes the behavior. |
| Important cited paper | Its problem, main idea, and the specific result or contribution being cited. Give verified publication details in the report citation. Disambiguate similarly named papers and software. |

Check facts against the original paper, official dataset card, project documentation, or originating publication. Check publication status against proceedings or the publisher. Distinguish main conferences, workshops, journals, technical reports, and preprints. Embed the card content locally. Use keyboard-focusable triggers, toggle on a second click, provide a close control, and support Escape. Keep the page free of a permanent glossary or global toolbar.

## Equations and identifiers

Use native MathML for inline and display math and for expressions in tables and definition cards. Use the corresponding MathML structures for fractions, matrices, sums, scripts, norms, and piecewise functions. Show original equation numbers separately beside the expression. Match subscripts and superscripts across prose, tables, and equations. Use monospace for program identifiers. Give long equations a local horizontal scroll area and keep equation blocks together in print where practical.

## Original figures, tables, and algorithms

Obtain the source PDF and locate each figure, table, theorem, or algorithm needed for the discussion. Crop to the item's boundaries and retain its number, full caption, axes, legends, error bars, panel labels, and other evidence. An algorithm crop includes the complete box. Inspect every crop for clipped content or adjacent body text. Preserve the original values, drawing, and aspect ratio.

Embed the crop as an image data URL near the explanation. Identify the paper, item number, PDF version and one-based PDF file page in the editable caption, with a page-targeted link to the source. Distinguish the PDF file page from printed page numbers. Identify any author-created explanatory diagram as such. Use an internal anchor for later references to the same figure.

Use at least twice the image's normal desktop display width in pixels. Render at a higher resolution for fine labels. Let the reader open the full-resolution image locally and close it with a control or Escape. Typeset mathematical reasoning separately from source screenshots.

## Typography and print layout

Use Times New Roman for English text, Songti or SimSun with Noto Serif CJK SC as a fallback for Chinese report prose, and monospace for code. Indent the first line of Chinese body paragraphs by two character widths. Align captions, lists, tables, and code according to their own structure. Fit short tables to their content and center headers and cells. Wrap long entries or scroll the table locally. Keep the desktop page free of horizontal overflow. Use desktop layouts without mobile-specific breakpoints.

Provide a print stylesheet that keeps text, captions, sources, figures, and formulas readable and hides interactive controls and open overlays. Leave printing to the browser.

## Offline and visual checks

- Open the finished file in a desktop browser engine with networking disabled. Check text, every image's decoding and intrinsic size, and locally available definitions and paper summaries.
- Check term coverage across the entire editable report, including repeated occurrences and aliases. Verify that each card uses the two section labels, explains the term in concrete terms, identifies the authors' use, and omits standalone expansion and source rows. Check keyboard focus, opening and closing, Escape, and the image viewer.
- Inspect every MathML element for parsing errors, empty expressions, leftover LaTeX or dollar delimiters, and abnormal dimensions. View representative screenshots of fractions, matrices, long subscripts, wide equations, and table math.
- Inspect all source crop previews, then view complex figures, complete algorithm boxes, and long tables in the rendered page. Check desktop overflow and print preview. Confirm that the report has no leftover navigation panels, metadata banners, or image placeholders.
- Record structural checks and visual checks separately outside the delivery folder. Correct failures before delivery.
