# Show the Board

Let's draw the board as a table. Add an **Encode** ingredient with the following content:
```markdown
{{= base64("IyMgV2hhdCB3ZSBrbm93IGZvciBzdXJlCgp7ewogICNzaG93IG1hdHJpeCgwLEMsQykgOiBjbG9zZWQoKF8sQykpLgogICNzaG93IG1hdHJpeChSLEMsTikgOiBudW1iZXIoKFIsQyksTikuCiAgI3Nob3cgbWF0cml4KFIsQywi4pyFIikgOiBzYWZlKChSLEMpKS4KICAjc2hvdyBtYXRyaXgoUixDLCLwn5KjIikgOiBtaW5lKChSLEMpKS4KICAjc2hvdyBtYXRyaXgoUixDLCLinZQiKSA6IGNsb3NlZCgoUixDKSksIG5vdCBzYWZlKChSLEMpKSwgbm90IG1pbmUoKFIsQykpLgp9fQ==") }}
```

Then add a **Markdown** ingredient.

What is between double curly brackets is a query on the model, and `matrix(Row,Column,Value)` gives the value of a cell of the table. Row 0 is the header.
