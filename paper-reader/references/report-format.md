# Shared report format

## Document and sources

Write for desktop reading and printing. Embed styles, scripts, definitions, and images in the HTML so that opening the file offline is sufficient. Keep source PDFs, drafts, crop previews, build scripts, and validation records outside the deliverable folder. Publish reports externally only when requested.

Preserve project RULE files unless the user authorizes edits. Keep report markup and scripts simple, with only the structure each feature needs. If the user requires a particular framework, implement the report through that framework. Use syntax checks and targeted browser checks for report verification. Ask before running a high-cost test.

Use the paper's complete English title, checked against the original, as the H1, browser title, and link text in an optional index. If the paper has no official English title, preserve its published title. Identify editions through files or folders. Use the exact H2 headings **Overview**, **Motivation**, **Method**, and **Evaluation**, in that order, even in Chinese. Give every authored subsection a noun-phrase heading that names its subject, method, or mechanism. Use the report language for authored subsections and captions.

Explain the paper in plain language for a first-time reader. Introduce the objects the method operates on before its formulas or implementation details. Keep established English terms in Chinese reports and give a Chinese definition at the first clickable occurrence. Use concrete wording as the report gets shorter. Avoid rhetorical questions, defensive digressions, course schedules, exercises, reader praise, and tutorial dialogue. When a request gives examples, cover analogous cases within its scope. For a requested rigor check, verify concepts, premises, reasoning, and evidence. If leaving out a condition or counterexample would change the interpretation, ask before proceeding with that omission. Keep the report within the requested scope and confirm before adding material beyond it.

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

Check facts against the original paper, official dataset card, project documentation, or originating publication. Verify venue and acceptance status for the target paper and related papers you look up using official proceedings, publisher records, or official conference listings. Distinguish main conferences, workshops, journals, technical reports, and preprints. Embed the card content locally. Use keyboard-focusable triggers, toggle on a second click, provide a close control, and support Escape. Keep the page free of a permanent glossary or global toolbar.

## Equations and identifiers

Use native MathML for inline and display math and for expressions in tables and definition cards. Use the corresponding MathML structures for fractions, matrices, sums, scripts, norms, and piecewise functions. Show original equation numbers separately beside the expression. Match subscripts and superscripts across prose, tables, and equations. Use monospace for program identifiers. Give long equations a local horizontal scroll area and keep equation blocks together in print where practical.

## Pseudocode layout

Use the paper's original algorithm crop when it contains the procedure the reader needs. When explanatory pseudocode is needed within the request, render it as a selectable HTML algorithm block. Give it a short descriptive title, clear input and output labels, and consistent indentation. Separate line numbers from the code column when using them. Keep code identifiers in monospace and typeset mathematical variables, indices, and expressions in inline MathML, including in conditions and assignments. Keep comments visually distinct and in the report language. Let long expressions wrap at meaningful boundaries or scroll within the block. Preserve line order, indentation, and legibility in print. Check the rendered block for raw markup, clipped formulas, overlapping comments, and shifts between line numbers and instructions.

## Original figures, tables, and algorithms

Use screenshots cropped from the original paper PDF wherever a figure, table, or algorithm supports the explanation. Check the paper and its appendix for a suitable original before considering a new illustration. If there is no suitable original, explain the mechanism in prose or with typeset math when that is enough. Crop to the item's boundaries and retain its number, full caption, axes, legends, error bars, panel labels, and other evidence. An algorithm crop includes the complete box. Inspect every crop for clipped content or adjacent body text. Preserve the original values, drawing, and aspect ratio.

Embed the crop as an image data URL near the explanation. Use a short caption that names what the figure shows. Give the original item number and link to its one-based PDF file page. Identify the source or version when needed to locate it. Keep section references that support a technical claim in the surrounding prose. For an additional illustration, use a descriptive caption about its subject. Omit parentheticals about who drew it, how it was assembled from sections, or whether it is a PDF screenshot. Use an internal anchor for repeated references.

Use at least twice the image's normal desktop display width in pixels. Render at a higher resolution for fine labels. Let the reader open the full-resolution image locally and close it with a control or Escape. Typeset mathematical reasoning separately from source screenshots.

## Additional illustrations

For an illustration requested by the user, prefer SVG. Split it into self-contained graphics when practical and embed the graphics in the offline report. Keep architecture, structure, computation, and matrices in layouts that show their actual relationships. Create a flowchart only on explicit request or after confirmation.

Use the report fonts and typeset math inside illustration boxes. Align the boxes and center their labels both ways. Size each box to fit its contents, distribute elements evenly, and crop excess margins. Use clear arrow paths with proportionate pointed heads. Keep the whole arrowhead visible and avoid overlaps where possible.

## Typography and print layout

Use Times New Roman for English text, SimHei for Chinese text, and monospace for code identifiers. Default to black text, unfilled table cells, and slightly thicker table borders. Indent the first line of Chinese body paragraphs by two character widths. Align captions, lists, tables, and code according to their own structure. Fit short tables to their content and center headers and cells. Wrap long entries or scroll the table locally. Keep the desktop page free of horizontal overflow. Use desktop layouts without mobile-specific breakpoints. Omit unnecessary footers, asides, disclaimers, editorial notes, and summaries.

Provide a print stylesheet that keeps text, captions, sources, figures, and formulas readable and hides interactive controls and open overlays. Leave printing to the browser.

## Offline and visual checks

- Open the finished file in a desktop browser engine with networking disabled. Check text, every image's decoding and intrinsic size, and locally available definitions and paper summaries.
- Check term coverage across the entire editable report, including repeated occurrences and aliases. Verify that each card uses the two section labels, explains the term in concrete terms, identifies the authors' use, and omits standalone expansion and source rows. Check keyboard focus, opening and closing, Escape, and the image viewer.
- Inspect every MathML element for parsing errors, empty expressions, leftover LaTeX or dollar delimiters, and abnormal dimensions. View representative screenshots of fractions, matrices, long subscripts, wide equations, table math, and pseudocode math. Inspect pseudocode layout in the browser and print preview.
- Inspect all source crop previews, then view complex figures, complete algorithm boxes, and long tables in the rendered page. Check the four English H2 labels, concise figure captions, desktop overflow, and print preview. Confirm that the report has no leftover navigation panels, metadata banners, or image placeholders.
- Record structural checks and visual checks separately outside the delivery folder. Correct failures before delivery.
