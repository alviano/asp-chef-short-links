# Hang the Plan in the Kitchen

First, the title. Add an **Encode** ingredient with
```markdown
{{= base64("e3s9IEBzdHJpbmdfZm9ybWF0KCIjIyMgV2l0aCAlZCBpbiB0aGUga2l0Y2hlbiwgc3RhcnQgYXQgJXMiLCBOLCBDKSA6IGNvb2tzKE4pLCBiZWdpbihDKSB9fQ==") }}
```
and a **Markdown** ingredient.

Second, the timeline. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__vis__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgZ3JvdXBzOiBbCiAgICB7IGlkOiAnY29vaycsIGNvbnRlbnQ6ICdDb29rcycgfSwKICAgIHsgaWQ6ICdvdmVuJywgY29udGVudDogJ092ZW4nIH0sCiAgICB7IGlkOiAnc3RvdmUnLCBjb250ZW50OiAnU3RvdmUnIH0KICBdLAogIGl0ZW1zOiBbCiAgICB7ez0ge3tmInsgaWQ6ICcke1R9JywgZ3JvdXA6ICcke1B9JywgY29udGVudDogJyR7VH0nLCB0aXRsZTogJyR7RnJvbX0gLSAke1RvfScsIHN0YXJ0OiAnMjAyNi0xMi0zMVQke0Zyb219OjAwJywgZW5kOiAnMjAyNi0xMi0zMVQke1RvfTowMCcgfSJ9fSA6IHJvdyhULFAsRnJvbSxUbykgfX0KICBdLAogIG9wdGlvbnM6IHsgc2hvd01ham9yTGFiZWxzOiBmYWxzZSB9Cn0=") }}
```

Then add a **@vis.js/Timeline** ingredient.

Look at the row of the oven: from the turkey to dinner, it never rests. That is why a third cook does not help.
