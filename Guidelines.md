# Starting the Website Everytime you Work

## 1. Start a Draft Branch

```powershell
git branch -D draft
git switch -c draft
```

## 2. Edit the Content

## 3. Start the Website Server

```powershell
docker compose run --rm --service-ports jekyll-site jekyll serve -H 0.0.0.0 -w --force_polling --config _config.yml,_config_docker.yml
```

Open http://localhost:4000. Save a file, wait a few seconds and refresh. Press `Ctrl+C` to stop.

## 4. Submit the Changes to Github

When the preview looks right, check which branch you were in,

```powershell
git branch --show-current
```
If it says draft, 

```powershell
git add -A
git commit -m "work in progress"
git status                      # commit anything still listed first
git switch master
git pull
git merge --squash draft        # combines all your draft work
git status                      # check which files will be submitted
git commit -m "Update website"
git push origin master
```
If it says master, 

```powershell
git add -A
git status
git commit -m "Update website"
git pull
git push origin master
```


# Website editing guide

This is a Jekyll website (Academic Pages template) that publishes itself whenever the `master` branch on GitHub changes. Edit and preview on your PC for as long as you like; nothing goes live until you push.

This guidelines were written entirely for my personal use and memory. I have used Claude's Sonnet 5.5 model and ChatGPT with GPT-6, to produce them, help with debugging, and any other necessary steps.

The steps given below are required if you need to first host the website locally, make all the changes in a draft build, and only publish the final changes to Github. Hosting the site locally allows you to preview changes in real time, and hide unnecessary edit history from the published site.

These steps are for Windows and PowerShell.

## 1. Install the tools (once)

- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), which saves installing Ruby and Node yourself. Open it and wait until it says it's running.

## 2. Download the project (once)

```powershell
cd $HOME\Documents
git clone https://github.com/Huzaifa-Naeem/Huzaifa-Naeem.github.io.git
cd Huzaifa-Naeem.github.io
git config core.autocrlf true
git switch -c draft
code .
```

`draft` is your private working branch. If this is your first time using Git, also set your identity:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

## 3. Preview the site on your PC

Run these in the project folder.

Build the JavaScript file (once, and again only if you edit files in `assets/js`):

```powershell
docker run --rm -v "${PWD}:/app" -w /app node:24 sh -c "npm install -g uglify-js && uglifyjs assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js"
```

Build the preview environment (once, takes a few minutes):

```powershell
docker compose build
```

Start the site (every time you work):

```powershell
docker compose run --rm --service-ports jekyll-site jekyll serve -H 0.0.0.0 -w --force_polling --config _config.yml,_config_docker.yml
```

Open http://localhost:4000. Save a file, wait a few seconds and refresh. Press `Ctrl+C` to stop.

The README says `docker compose up`, but `docker-compose.yaml` only runs `sleep infinity`, so that command alone won't start the site. Use the longer one above.

## 4. Edit your content

| To change | Edit |
| --- | --- |
| Name, bio, sidebar links | `_config.yml` (restart the preview afterwards) |
| Home page | `_pages/about.md` |
| Research page | `_pages/research.md` |
| CV page | `_pages/cv.md` |
| Top menu | `_data/navigation.yml` |
| Talks, teaching, publications | `_talks/`, `_teaching/`, `_publications/` |
| Blog posts | `_posts/`, named `YYYY-MM-DD-title.md` |
| PDFs | `files/` |
| Images | `images/` |


```powershell
git add -A
git commit -m "work in progress"
```

## 5. Submit only the final version

When the preview looks right, check which branch you were in,

```powershell
git branch --show-current
```
If it says draft, 

```powershell
git add -A
git commit -m "work in progress"
git status                      # commit anything still listed first
git switch master
git pull
git merge --squash draft        # combines all your draft work
git status                      # check which files will be submitted
git commit -m "Update website"
git push origin master
```
If it says master, 

```powershell
git add -A
git status
git commit -m "Update website"
git pull
git push origin master
```

GitHub receives one commit with your final changes, not your draft history. Git may open a browser to sign you in. You need write access to the repo.

Then check the **Actions** tab on GitHub. A green tick means the site has been deployed to https://huzaifa-naeem.github.io.

Before your next round of edits, start a fresh draft:

```powershell
git branch -D draft
git switch -c draft
```

Avoid editing on GitHub's website while you have a local draft, or you may get merge conflicts.

# A Basic Guide to Markdown

Markdown is a lightweight markup language used to format plain text. It allows you to create headings, bold and italic text, lists, links, tables, code blocks, and more without using complicated formatting tools.

It is commonly used on GitHub, Reddit, Stack Overflow, Notion, and in README files.

## 1. Headings

Use the hash symbol (`#`) to create headings. The number of hash symbols determines the heading level.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

## 2. Text Formatting

| Formatting | Markdown syntax | Result |
|---|---|---|
| Bold | `**text**` | **text** |
| Italic | `*text*` | *text* |
| Bold and italic | `***text***` | ***text*** |
| Strikethrough | `~~text~~` | ~~text~~ |
| Inline code | `` `code` `` | `code` |
| Underline | HTML `<u>text</u>` | <u>text</u> |

Example:

```markdown
This is **bold text**.
This is *italic text*.
This is ***bold and italic***.
This is ~~strikethrough~~.
This is `inline code`.
This is <u>underlined text</u>.
```

## 3. Paragraphs and Line Breaks

A blank line separates two paragraphs.

```markdown
This is the first paragraph.

This is the second paragraph.
```

To create a line break without starting a new paragraph, use two trailing spaces or the HTML `<br>` tag.

```markdown
First line.  
Second line.
```

## 4. Lists

### A. Unordered Lists

Use hyphens (`-`), asterisks (`*`), or plus signs (`+`).

```markdown
- Physics
- Mathematics
- Computer Science
```

### B. Ordered Lists

Use numbers followed by periods.

```markdown
1. Classical Mechanics
2. Electrodynamics
3. Quantum Mechanics
4. General Relativity
```

### C. Nested Lists

Indent nested items using spaces (usually four).

```markdown
- Physics
    - Classical Mechanics
    - Quantum Mechanics
    - Electrodynamics
- Mathematics
    - Calculus
    - Linear Algebra
```

## 5. Links

Use square brackets for the link text and parentheses for the URL.

```markdown
[Google](https://www.google.com)

[GitHub](https://github.com)
```

You can also add a title that appears when hovering over a link.

```markdown
[Google](https://www.google.com "Search Engine")
```

## 6. Images

The syntax for inserting an image is similar to that of a hyperlink, but with an exclamation mark (`!`) at the beginning.

```markdown
![Alternative text](image-url)
```

For example:

```markdown
![A galaxy](https://example.com/galaxy.jpg)
```

Here:

- `!` indicates that an image is being inserted.
- `Alternative text` describes the image.
- `image-url` specifies the image location.

## 7. Blockquotes

Use the greater-than symbol (`>`) to create a blockquote.

```markdown
> Physics is the study of nature and its fundamental laws.
```

You can also nest blockquotes.

```markdown
> First level
>> Second level
>>> Third level
```

## 8. Code Blocks

Use three backticks before and after a block of code.

You can specify the programming language immediately after the opening backticks to enable syntax highlighting.

### Python Example

````markdown
```python
def calculate_square(x):
    return x**2

print(calculate_square(5))
```
````

Other commonly supported language identifiers include:

- `python`
- `cpp`
- `javascript`
- `java`
- `html`
- `css`
- `latex`
- `bash`
- `powershell`

## 9. Horizontal Rules

Use three or more hyphens (`---`), asterisks (`***`), or underscores (`___`) to create a horizontal divider.

```markdown
First section.

---

Second section.
```

## 10. Tables

Use vertical bars (`|`) to separate columns and hyphens (`-`) to separate the header from the table contents.

```markdown
| Name | Subject | Marks |
|---|---|---|
| Ali | Physics | 85 |
| Ahmed | Mathematics | 92 |
| Sara | Chemistry | 89 |
```

### Text Alignment in Tables

You can control the alignment of each column using colons (`:`).

```markdown
| Left | Center | Right |
|:---|:---:|---:|
| A | B | C |
| 10 | 20 | 30 |
```

- `:---` Left alignment
- `:---:` Center alignment
- `---:` Right alignment

## 11. Task Lists (Checkboxes)

Markdown supports task lists, particularly on GitHub.

```markdown
- [x] Learn basic Markdown
- [x] Understand headings
- [ ] Learn advanced Markdown
- [ ] Create a GitHub README
```

Here:

- `[x]` represents a completed task.
- `[ ]` represents an incomplete task.

## 12. Escaping Special Characters

Sometimes you want to display a Markdown character without triggering its formatting behaviour.

Use a backslash (`\`) before the character.

```markdown
\*This is not italicized\*

\# This is not a heading

\**This is not bold**
```

## 13. Mathematical Expressions

Standard Markdown does not universally support mathematical notation, but many platforms, including GitHub, support LaTeX-style mathematical expressions.

### Inline Mathematics

```markdown
The famous equation is $E = mc^2$.
```

### Display Mathematics

```markdown
$$
E = mc^2
$$
```

You can also write more complicated expressions:

```markdown
$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$
```

Note that mathematical rendering depends on the Markdown platform being used.

## 14. Quick Reference Sheet

| Purpose | Syntax |
|---|---|
| Heading 1 | `# Heading` |
| Heading 2 | `## Heading` |
| Heading 3 | `### Heading` |
| Bold | `**text**` |
| Italic | `*text*` |
| Bold + Italic | `***text***` |
| Strikethrough | `~~text~~` |
| Inline code | `` `code` `` |
| Unordered list | `- Item` |
| Ordered list | `1. Item` |
| Link | `[text](URL)` |
| Image | `![alt](URL)` |
| Blockquote | `> quote` |
| Code block | Three backticks + language |
| Horizontal rule | `---` |
| Checkbox | `- [ ] Task` |
| Completed checkbox | `- [x] Task` |
| Inline equation | `$x^2$` |
| Display equation | `$$x^2$$` |
| Escape character | `\*` |

## 15. Recommended Resources

1. [Markdown Guide – Basic Syntax](https://www.markdownguide.org/basic-syntax/) — A comprehensive beginner-friendly reference.
2. [Markdown Guide – Extended Syntax](https://www.markdownguide.org/extended-syntax/) — Advanced features such as tables, task lists, and footnotes.
3. [GitHub – Writing on GitHub](https://docs.github.com/en/get-started/writing-on-github) — Practical Markdown usage on GitHub.

## Final Recommendation

Start with headings, text formatting, lists, links, tables, and code blocks. These cover the vast majority of everyday Markdown usage, particularly when writing GitHub README files and project documentation.