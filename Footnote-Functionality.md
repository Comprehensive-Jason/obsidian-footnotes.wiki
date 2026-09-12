# What are footnotes in Obsidian?

Footnotes provide additional information or references for a body of text. In Obsidian, a footnote has two parts: a footnote *reference* (the `[^1]` in your text) and a corresponding footnote *definition* (the `[^1]: ...` line that holds the footnote's text).

<img width="1240" alt="footnote reference and definition" src="https://github.com/user-attachments/assets/0aa3eaff-c9b1-4ec8-9fdb-b94dfd1a7072" />


---
Footnote names can be numbers or words (`[^1]`, `[^smith2024]`, `[^注]`), but they **can't contain spaces, tabs, backticks, brackets, or `#`**: Obsidian can't render or find such footnotes, and the plugin refuses those characters.

In Obsidian (and other Markdown editors), the name only says *which* reference belongs to *which* definition. In Reading view, every reference and its definition are numbered in order of appearance, whatever you named them.

**Source mode:**

<img src="https://github.com/MichaBrugger/obsidian-footnotes/assets/68677082/ff13c3f8-cb87-4a3e-840f-bc9295ee9ac7g" width="600" /><br>


**Reading view:**

<img src="https://github.com/MichaBrugger/obsidian-footnotes/assets/68677082/2c39ebc5-3e16-480b-b523-4b082a5c1157" width="600" /><br>

---

# Inline footnotes

Obsidian also lets you create *inline footnotes* by typing the following:

![image](https://github.com/MichaBrugger/obsidian-footnotes/assets/68677082/3e9774e9-94e6-491d-a3b3-9edfb48f3e0b)

Inline footnotes can contain spaces.
In Reading view, they are gathered at the bottom of the page alongside the other footnotes.

![image](https://github.com/MichaBrugger/obsidian-footnotes/assets/68677082/2790e581-726f-401d-9541-c92ae2b62cbf)

The plugin's **Insert inline footnote** and **Insert inline footnote from clipboard** commands write them for you, and a second press of the inline hotkey hops the cursor out past the closing bracket. See the [README](https://github.com/MichaBrugger/obsidian-footnotes#inline-footnotes).

# Where the plugin won't create a footnote

A footnote reference inside code, math, a comment, the frontmatter, or another footnote's definition would not be a footnote to Obsidian, so the plugin refuses there and tells you why. A `[^1]:` line typed directly under a paragraph, with no blank line above it, is plain text to Obsidian too; the plugin's linter inserts the missing blank line (the **Fix definitions hidden by a missing blank line** rule) or alerts you about it.

# More info about footnotes

- [Obsidian Help on Footnotes](https://help.obsidian.md/Editing+and+formatting/Basic+formatting+syntax#Footnotes)
- [Markdown Guide on Footnotes](https://www.markdownguide.org/extended-syntax/#footnotes)
