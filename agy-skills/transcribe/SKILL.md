---
name: transcribe
description: Transcribe a document (PDF, scanned page, photo, screenshot, DOCX, slide deck, or other file) into a faithful Markdown file in the current working directory. Use whenever the user runs /transcribe <path>, or asks to transcribe, OCR, or copy out the text of a document. The one argument is the path to the source file, which can be anywhere on disk.
---

# Transcribe

Turn one document into a Markdown file that holds its full text, in its
original order and structure. A transcription is a copy, not a summary.

## Input

The argument is the path to the source file. It comes after the command, for
example `/transcribe ~/Downloads/contract.pdf`.

- Expand `~` and resolve relative paths against the current working directory.
- If no path is given, ask for it. Do not guess.
- If the file does not exist or cannot be read, stop and say so.

## Output location

Write the result to the current working directory (`pwd`), never next to the
source file:

```
<pwd>/<source basename without extension>.md
```

`~/Downloads/Q3 Report.pdf` becomes `./Q3 Report.md`. If that file already
exists, do not overwrite it: add `-1`, `-2`, and so on until the name is free.
A source that is already `.md` gets `.transcript.md`.

## Steps

1. Run `pwd` and record the output directory before you open the source.
2. Read the source. Pick the method by file type:
   - Images (PNG, JPG, HEIC, TIFF, WebP) and scanned PDFs: look at each page
     and transcribe what you see.
   - PDFs with a text layer: extract the text (`pdftotext -layout` if present),
     then check it against the rendered pages. Fix reading order, broken
     columns, and hyphenation that the extraction got wrong.
   - DOCX, ODT, RTF, HTML, EPUB, PPTX: convert with `pandoc -t gfm` if present,
     then check the result against the source.
   - Plain text formats: read them directly.
   - If no tool works for the format, say which tool is missing. Do not invent
     content.
3. Work through every page. For long documents, transcribe in page order and
   write the file as you go, so a long run never loses finished pages.
4. Write the Markdown file to the output path.
5. Read the written file back once and compare its page count and headings
   with the source.
6. Report the output path, the page count, and every `[illegible]` or
   `[unclear: ...]` marker you placed.

## Transcription rules

- Copy the text word for word. Keep the original language, spelling, errors,
  numbers, and punctuation. Do not translate, correct, paraphrase, or
  summarize.
- Keep structure with Markdown: headings as `#` levels, lists as lists, tables
  as GitHub tables, bold and italic as in the source, footnotes as `[^n]`.
- Mark page breaks with `<!-- page N -->` on its own line.
- Mathematics goes in `$...$` or `$$...$$` LaTeX.
- For figures, charts, stamps, signatures, and logos, write a short note in
  brackets, for example `[Figure: bar chart of monthly revenue]` or
  `[Signature]`. Transcribe any text inside them.
- Handwriting: transcribe it and mark it `[handwritten: ...]` when it differs
  from the printed text.
- Text you cannot read: `[illegible]`. Text you are not sure of:
  `[unclear: best guess]`. Never fill a gap with plausible text.
- Drop repeated running headers, footers, and page numbers unless they carry
  content.

## File header

Start the file with this block, then the transcription:

```markdown
---
source: <absolute path of the source file>
transcribed: <YYYY-MM-DD>
pages: <count>
---
```
