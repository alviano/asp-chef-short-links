# Choose One

You have seen all the options, and the choice is yours.
Add a **Select Model** ingredient, and write the number of the bundle that you prefer. Let's say `3`, the cheapest.

Finally, let's write it in words. Add an **Encode** ingredient with the following content:
```markdown
{{= base64("IyMgWW91ciBzdWJzY3JpcHRpb25zCgp7eyAjc2hvdyB1bChTKSA6IHN1YnNjcmliZShTKS4gfX0KCkluIHRvdGFsLCAqKnt7PSBUIDogdG90YWwoVCkgfX0g4oKsKiogcGVyIG1vbnRoLg==") }}
```
and a **Markdown** ingredient.

Change the number in **Select Model**, and the text follows.
