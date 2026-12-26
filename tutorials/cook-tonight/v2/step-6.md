# Answer

First, a chart. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__chart__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7eysgc29ydCgtMiwxKSB9fQp7CiAgZGF0YTogewogICAgeDogImRpc2giLAogICAgY29sdW1uczogWwogICAgICBbImRpc2giLCB7ez0gc2hvdyh7e2YiJyR7RH0nIn19LCBTLCBEKSA6IHNjb3JlKEQsUykgfX1dLAogICAgICBbIllvdSBoYXZlICglKSIsIHt7PSBzaG93KFMsIFMsIEQpIDogc2NvcmUoRCxTKSB9fV0KICAgIF0sCiAgICB0eXBlOiAiYmFyIiwKICAgIGxhYmVsczogdHJ1ZQogIH0sCiAgYXhpczogeyByb3RhdGVkOiB0cnVlLCB4OiB7IHR5cGU6ICJjYXRlZ29yeSIgfSwgeTogeyBtYXg6IDExMCwgcGFkZGluZzogeyB0b3A6IDAgfSB9IH0sCiAgc2l6ZTogeyBoZWlnaHQ6IDI4MCB9LAogIGxlZ2VuZDogeyBzaG93OiBmYWxzZSB9Cn0=") }}
```

Then add a **Billboard.js** ingredient.
`sort(-2,1)` sorts the dishes by score, from the highest, and then by name.

Second, some words. Add another **Encode** ingredient (the predicate is fine as it is) with
```markdown
{{= base64("e3sKICAjc2hvdyB1bChAc3RyaW5nX2Zvcm1hdCgiKiolcyoqOiB5b3UgaGF2ZSBldmVyeXRoaW5nISIsIEQpKSA6IHJlYWR5KEQpLgogICNzaG93IHVsKEBzdHJpbmdfZm9ybWF0KCIqKiVzKio6IHlvdSBtaXNzICVzIiwgRCwgSSkpIDogYmVzdChEKSwgbWlzc2luZyhELEkpLgogICNzaG93ICJOb3RoaW5nIGZpdHM6IHRha2UgbW9yZSB0aW1lLCBvciBvcmRlciBhIHBpenphLiIgOiBub3QgYmVzdChfKS4KfX0=") }}
```
and a **Markdown** ingredient.

Go back to the form, change something, and click **OK** again. Everything follows.
