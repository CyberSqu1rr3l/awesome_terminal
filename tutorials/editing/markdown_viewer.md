# Markdown Viewing
Use this cheat-sheet to render, preview, and convert Markdown documents directly from the terminal.

> [!NOTE]
> The examples use `grip` for GitHub-style Markdown rendering and `pandoc` for document conversion. Install the required utilities with `sudo apt install grip pandoc`.

## Viewing Markdown Documents
### a. Render Markdown using Grip
Render a Markdown document using GitHub-style formatting and start a local web server.
```sh
grip example.md
```

### b. Render Markdown and open it in a web browser
Render a Markdown document and automatically open the preview in the default web browser.
```sh
grip -b example.md
```

### c. Render Markdown using a custom port
Start the local web server on a specified port instead of the default port, i.e. 6419.
```sh
grip example.md 8080
```

### d. View Markdown using Markdown Viewer
Open a local Markdown document in a web browser using the Markdown Viewer browser extension. Install the extension and enable access to local file URLs if required.
```sh
xdg-open "file://$(realpath example.md)"
```

### e. Export Markdown as an HTML document
Render a Markdown document using GitHub-style formatting and export the result as a standalone HTML file.
```sh
grip example.md --export example.html
```

## Converting Markdown Documents
### a. Convert Markdown to PDF
Convert a Markdown document into a PDF document using Pandoc's default Markdown parser and PDF engine.
```sh
pandoc README.md -o README.pdf
```

> [!IMPORTANT]
> Pandoc typically requires a PDF engine to generate PDF documents. Install the dependencies for the default LaTeX-based PDF engine with `sudo apt install texlive-latex-base texlive-latex-recommended texlive-latex-extra`.

### b. Convert GitHub Flavored Markdown to PDF
Explicitly specify GFM as the input format to interpret GitHub-specific Markdown syntax.
```sh
pandoc --from=gfm --to=pdf -o README.pdf README.md
```
> [!TIP]
> *GitHub Flavored Markdown* (GFM) extends standard Markdown with additional features such as tables, task lists, strikethrough text, and fenced code blocks.

### c. Convert Markdown to HTML
Convert a Markdown document into a standalone HTML document that can be opened directly in a web browser.
```sh
pandoc README.md --standalone -o README.html
```

### d. Convert Markdown to DOCX
Convert a Markdown document into a Microsoft Word document.
```sh
pandoc README.md -o README.docx
```

### e. Convert Markdown to plain text
Remove Markdown formatting and convert the document into a plain text file.
```sh
pandoc README.md --to=plain -o README.txt
```

## Customizing PDF Documents
### a. Specify the paper size
Convert a Markdown document to PDF using the standard A4 paper size.
```sh
pandoc README.md -V papersize=a4 -o README.pdf
```

### b. Specify the page margins
Set the page margins to 20 mm on all sides.
```sh
pandoc README.md -V geometry:margin=20mm -o README.pdf
```

### c. Specify the font size
Set the base font size of the generated PDF document to 12 points.
```sh
pandoc README.md -V fontsize=12pt -o README.pdf
```

### d. Generate a table of contents
Automatically generate a table of contents based on the document's headings.
```sh
pandoc README.md --toc -o README.pdf
```

### e. Insert manual page breaks
Insert the LaTeX command `\newpage` into the Markdown document wherever a new page should begin.

For example, replace custom HTML comments (`<!-- pagebreak -->`) with LaTeX page breaks before passing the document to Pandoc.
```sh
sed 's/<!-- pagebreak -->/\\newpage/g' README.md | \
    pandoc --from=markdown+raw_tex -o README.pdf
```

> [!IMPORTANT]
> Raw LaTeX commands such as `\newpage` require an input format that supports raw LaTeX. Use `--from=markdown+raw_tex` when inserting manual page breaks into PDF documents.

### f. Use an alternative PDF engine
Use XeLaTeX instead of the default PDF engine for improved Unicode and system font support. Install XeLaTeX with `sudo apt install texlive-xetex` first.

```sh
pandoc README.md --pdf-engine=xelatex -o README.pdf
```

## Markdown Viewer Reference

| Utility         | Description                                  |
|-----------------|----------------------------------------------|
| Grip            | GitHub-style Markdown rendering by default   |
| Markdown Viewer | Markdown rendering directly in a web browser |
| Pandoc          | Markdown rendering through HTML conversion   |

## Pandoc Parameter Reference

| Parameter              | Description                              | Example                    |
|------------------------|------------------------------------------|----------------------------|
| `-f`, `--from`         | Specify the input format                 | `--from=gfm`               |
| `-t`, `--to`           | Specify the output format                | `--to=pdf`                 |
| `-o`, `--output`       | Specify the output file                  | `-o README.pdf`            |
| `-s`, `--standalone`   | Generate a standalone document           | `--standalone`             |
| `-V`, `--variable`     | Set a document template variable         | `-V papersize=a4`          |
| `--toc`                | Generate a table of contents             | `--toc`                    |
| `--toc-depth`          | Specify the table of contents depth      | `--toc-depth=3`            |
| `--number-sections`    | Automatically number document sections   | `--number-sections`        |
| `--pdf-engine`         | Specify the PDF generation engine        | `--pdf-engine=xelatex`     |
| `--list-input-formats` | List supported input formats             | `--list-input-formats`     |
| `--list-output-formats`| List supported output formats            | `--list-output-formats`    |

## Markdown Format Reference

| Format              | Identifier          | Description                           |
|---------------------|---------------------|---------------------------------------|
| Pandoc Markdown     | `markdown`          | Pandoc's extended Markdown syntax     |
| GitHub Flavored     | `gfm`               | GitHub-specific Markdown syntax       |
| CommonMark          | `commonmark`        | Standardized Markdown syntax          |
| CommonMark with GFM | `commonmark_x`      | CommonMark with additional extensions |
| Strict Markdown     | `markdown_strict`   | Original Markdown syntax              |
| MultiMarkdown       | `markdown_mmd`      | Extended Markdown syntax              |
| PHP Markdown Extra  | `markdown_phpextra` | PHP Markdown Extra syntax             |
