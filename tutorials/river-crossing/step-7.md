# Say It in Words

Let's add a caption under the picture.
Add an **Encode** ingredient with the following content (the predicate is fine as it is):
```markdown
{{= base64("e3sKICAjc2hvdyAiQXQgdGhlIGJlZ2lubmluZywgYWxsIGFyZSBvbiB0aGUgbGVmdC4iIDogbm93KDApLgogICNzaG93IEBzdHJpbmdfZm9ybWF0KCIqKkNyb3NzaW5nICVkLioqIFRoZSBmYXJtZXIgdGFrZXMgdGhlICVzIHRvIHRoZSAlcy4iLCBULCBYLCBTKSA6IG5vdyhUKSwgY2FycnkoWCxUKSwgYXQoWCxTLFQpLgogICNzaG93IEBzdHJpbmdfZm9ybWF0KCIqKkNyb3NzaW5nICVkLioqIFRoZSBmYXJtZXIgZ29lcyB0byB0aGUgJXMgYWxvbmUuIiwgVCwgUykgOiBub3coVCksIFQgPiAwLCBub3QgY2FycnkoXyxUKSwgYXQoZmFybWVyLFMsVCkuCn19") }}
```

Then add a **Markdown** ingredient.

Only one of the three `#show` directives applies at each step, because of the atoms `now` and `carry` in their conditions.
