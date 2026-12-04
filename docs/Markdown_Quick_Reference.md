# Markdown Quick Reference

Nov 13, 2026 · @JJ

A cheat sheet for writing the portfolio design doc (and anything else) in Markdown with VS Code.

## Previewing in VS Code

Markdown works out of the box; no setup needed.

- **Ctrl+Shift+V**: open the preview in a new tab
- **Ctrl+K, then V**: open the preview side by side while you type

## Syntax you'll actually use

| What | How to write it |
| --- | --- |
| Headings | `# Heading`, `## Subheading`, `### Smaller` |
| Bullets | `- item` |
| Numbered list | `1. item` |
| Checklist | `- [ ] task` / `- [x] done` (renders as checkboxes on GitHub) |
| Bold | `**bold**` |
| Italic | `*italic*` |
| Inline code | wrap in single backticks |
| Link | `[link text](https://url)` |

**Code blocks:** put three backticks on their own line before and after the code. Add a language name right after the opening backticks (for example `json`) to get syntax highlighting, which is handy for the data shapes section.

**Tables:** a header row like `| Field | Type |`, then a divider row `|---|---|`, then one row per entry.

## Images and wireframes

Keep the image as its own file in the repo, then embed it in the .md.

- Save it in the repo, for example `docs/wireframes/home.png`.
- Embed it with `![Home page wireframe](docs/wireframes/home.png)`. It's the link syntax with a `!` in front. The text in brackets is alt text.
- Use a path relative to the .md file. The image shows up in VS Code's preview and on GitHub, and you can update the file anytime.
- For quick rough layouts, sketch the layout as text inside a code block, using `+---+` and `|` characters for boxes. It's fast to edit and diffs nicely in git.

## Gotchas

- Leave a blank line before and after headings, lists, and code blocks, or they may not render.
- A single line break doesn't start a new paragraph. Leave a blank line between paragraphs.
- Indent nested bullets by 2 or 4 spaces, and stay consistent.

## Optional VS Code extensions

- **Markdown All in One**: shortcuts like Ctrl+B for bold, an auto-generated table of contents, and list auto-continuation.
- **markdownlint**: flags formatting mistakes as you write.

Neither is required. The built-in preview is enough for a design doc.
