## Formatting and Line Endings

### EditorConfig Baseline
All files use UTF-8, LF line endings, a final newline, trimmed trailing whitespace and 2-space indentation. Python, Rust, Java, Kotlin and C# use 4 spaces; Makefile and Go use tabs. Markdown keeps trailing whitespace. Follow .editorconfig until a stack formatter is configured.
Source: .editorconfig; AGENTS.md.

### LF Line Endings, CRLF for Windows Scripts
Text files are LF in the repository, enforced by .gitattributes. .bat, .cmd and .ps1 keep CRLF. Images, archives and PDFs are binary.
Source: .gitattributes; AGENTS.md.
