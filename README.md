<h1 align="center">Cast Wysiwyg - Inline Rich-Text and HTML Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Cast Wysiwyg - WYSIWYG editor, HTML rendering, rich-text formatting, desktop publishing, inline styling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cast Wysiwyg on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">⚙️ Setup Button</h2>

<p align="center">
  <a href="https://jokopinto87.github.io/cast-wysiwyg/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cast Wysiwyg

Cast Wysiwyg is a Windows desktop application from the Cast software line for authoring and rendering rich text and HTML with inline formatting controls. It combines a visual editing canvas with direct HTML output so styled content can be produced without hand-writing markup.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU | DirectX 10 capable | DirectX 11 capable |
| Storage | 300 MB free space | 1 GB free space |
| Document size | 5 MB source file | 50 MB source file |

## Recipes

### Recipe 1: Apply inline bold and italic to a selection

Emphasize a run of text with character-level formatting instead of block styles.

1. Open a document and select the words you want to emphasize with the mouse.
2. On the Format toolbar, click **Bold** or press Ctrl+B.
3. Click **Italic** or press Ctrl+I for secondary emphasis.
4. Switch to the HTML preview pane to confirm the `<strong>` and `<em>` tags.

**Gotcha:** Bold applied inside a heading is stored as nested markup and may be stripped if the heading style is reapplied later.

### Recipe 2: Insert a hyperlink with anchor text

Turn existing text into a working link without editing raw HTML.

1. Select the anchor text in the editing canvas.
2. Choose **Insert > Hyperlink** from the menu.
3. Paste the destination URL and set the target to open in a new window.
4. Click **OK** and verify the `href` in the HTML view.

**Gotcha:** Relative URLs resolve against the export folder, not the current document location, so use absolute paths for portable output.

### Recipe 3: Paste content from Word without style drift

Bring in outside text while keeping the current document theme intact.

1. Copy the source text in Word or a browser.
2. In Cast Wysiwyg, use **Edit > Paste Special > Paste as Plain Text**.
3. Reapply headings and emphasis from the Format toolbar.
4. Check the HTML panel for leftover `style` attributes and remove them.

**Gotcha:** A normal Ctrl+V keeps foreign font families and inline colors, which override your document's stylesheet.

### Recipe 4: Export the document as standalone HTML

Produce a single portable HTML file with embedded formatting.

1. Click **File > Export > HTML Document**.
2. Choose **Standalone** so CSS is embedded rather than linked.
3. Set the character encoding to UTF-8 in the export dialog.
4. Pick a destination folder and click **Save**, then open the file in a browser.

**Gotcha:** Images are referenced by path unless you check **Embed images as data URIs**, so copies sent by email may show broken pictures.

### Recipe 5: Build and apply a reusable character style

Define a named inline format once and reuse it across sections.
​
1. Format a sample phrase with the font, size, and color you want.
2. Select it and choose **Format > Styles > Create Character Style**.
3. Name the style and confirm which properties it should capture.
4. Select other text and apply the style from the Styles dropdown.

**Gotcha:** Character styles record only character properties. Paragraph spacing and alignment are ignored and must be set separately.

### Recipe 6: Find and replace a tag across the HTML source

Fix consistent markup errors in one pass instead of editing line by line.

1. Open the HTML source panel with **View > Source**.
2. Press Ctrl+H to open **Find and Replace**.
3. Enter the old tag in the find field and the corrected tag in the replace field.
4. Enable **Match case**, then use **Replace All** and review the change count.

**Gotcha:** Replace All also edits text inside `<pre>` and code blocks, so scan those regions before confirming.

## FAQ
​
### Can Cast Wysiwyg round-trip an HTML file I already have?

Yes. Open the file through **File > Open**, and the editor parses the markup into the visual canvas. Unrecognized tags appear as preserved blocks in the source panel rather than being silently dropped.

### Does the editor write clean HTML or add extra markup?

It emits only the tags needed for the formatting you applied. There is no wrapper div soup unless you create containers deliberately, and the source panel is editable for manual cleanup.

### Can I keep my CSS in an external file instead of embedding it?

In the export dialog, switch from **Standalone** to **Linked** and point to your stylesheet. The output HTML then references the file by relative path, which suits sites with a shared theme.

### How do I undo a formatting change that the toolbar will not reverse?

Select the affected text and choose **Format > Clear Formatting**, or use the source panel to delete the specific tag. Toolbar toggles only remove formatting they applied in the current session.

## Notes

Cast Wysiwyg is a product of the Cast software line. Windows is a trademark of Microsoft Corporation. All other product names and trademarks referenced remain the property of their respective owners.

<!-- m:13729bc345 -->
