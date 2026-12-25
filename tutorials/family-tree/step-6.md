# An Answer for the Party

Let's put the answers in a table. Add an **Encode** ingredient with the following content:
```markdown
{{= base64("IyMgVGhlIGZhbWlseSBvZiB7ez0gWCA6IG1lKFgpIH19Cgp7ewogICNzaG93IHRoKCJXaG8iLCJXaGF0IikuCiAgI3Nob3cgdHIoV2hvLFJlbGF0aW9uKSA6IF9fYW5zd2VyX18oXyxSZWxhdGlvbixXaG8pLgogICNzaG93IHNvcnQoMikuCiAgI3Nob3cgc29ydCgxKS4KfX0=") }}
```
and a **Markdown** ingredient.

Here `th` is the header of the table, `tr` is a row, and `sort` gives the order: first by the second column, and then by the first.
