# The Verdict

Let's write the report. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__md__`, and use this content:
```markdown
{{= base64("IyMgSXQgd2FzIHt7PSAoWCwpIDogZ3VpbHR5KFgpIH19IQoKe3sKICAjc2hvdyB0aCgiV2hvIiwgIkNsYWltIiwgIklzIGl0IHRydWU/IikuCiAgI3Nob3cgdHIoWCwgUywgInllcyIpIDogc2F5cyhYLFMpLCBob25lc3QoWCkuCiAgI3Nob3cgdHIoWCwgUywgIm5vIikgOiBzYXlzKFgsUyksIG5vdCBob25lc3QoWCkuCiAgI3Nob3cgc29ydCgxKS4KfX0=") }}
```

Then add a **Markdown** ingredient, and set the **Predicate** in its **Options** to `__md__`.

In the title, the query shows `(X,)` and not `X`: the comma makes a tuple with one element, which is the way to show a constant like `carla`. (A string like `"Carla"` needs no comma.)
