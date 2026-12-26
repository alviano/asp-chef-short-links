# Read It Here

Even better: let's read the text of the puzzles without leaving the page.

First a title. Add an **Encode** ingredient with the following content:
```markdown
{{= base64("KipOdW1iZXIge3s9IEkgOiB3aW5uZXIoSSxfLF8sXykgfX0qKiwgd2l0aCB7ez0gTiA6IHdpbm5lcihfLF8sTixfKSB9fSB2b3Rlcy4KCi0tLQ==") }}
```
and a **Markdown** ingredient.

Then add a **GitHub** ingredient. Set its **URL** to `*`, and the **Predicate** in its **Options** to `__url__`. The star means: take the URL from the atoms `__url__`, and replace it with the content of the file.

It is a text in Markdown, so add another **Markdown** ingredient, and set the **Predicate** in its **Options** to `__url__`.
