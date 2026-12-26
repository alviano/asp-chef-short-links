# Links from Data

**Open URLs** makes a button for every link that it finds, encoded, in the predicate `__url__`.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__url__`, and use this content:
```markdown
{{= base64("e3s9IFUgOiB3aW5uZXIoXyxfLF8sVSkgfX0=") }}
```

This is not a link: it is a query, that gives a link. **Markdown** and the charts expand queries by themselves, but not all the operations do.
Add an **Expand Mustache Queries** ingredient, and set the **Predicate** in its **Options** to `__url__`. Now the atom has the link itself.

Then add an **Open URLs** ingredient.

There are two buttons, one for each model. Try them!
