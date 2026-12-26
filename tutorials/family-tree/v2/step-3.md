# Draw the Tree

**TreeSpider** wants a list of nodes, each with the `id` of its parent. Only the root has no parent.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__tree__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgdHJlZV9kYXRhOiBbCiAgICB7ez0ge3tmInsgaWQ6ICcke1h9JywgbmFtZTogJyR7WH0nLCByb2xlOiAnVGhlIGJlZ2lubmluZycsIGxvY2F0aW9uOiAnJyB9In19IDogcGFyZW50KFgsXyksIG5vdCBwYXJlbnQoXyxYKSB9fSwKICAgIHt7PSB7e2YieyBpZDogJyR7WX0nLCBwYXJlbnRJZDogJyR7WH0nLCBuYW1lOiAnJHtZfScsIHJvbGU6ICdDaGlsZCBvZiAke1h9JywgbG9jYXRpb246ICcnIH0ifX0gOiBwYXJlbnQoWCxZKSB9fQogIF0sCiAgdHJlZV90eXBlOiAiZGVmYXVsdCIsCiAgY2hhcnRfaGVhZF90eXBlOiAibGFuZHNjYXBlIiwKICB3aWR0aDogIjEwMCUiLAogIGhlaWdodDogIjcwMHB4Igp9") }}
```

Then add a **TreeSpider** ingredient.

The queries between double curly brackets take the nodes from the facts. The buttons in the corner zoom in and out, and you can drag the tree to move it.
Gaia is at the bottom, on the left. But what is Luca to her?
