# Print the Tables

Add an **Encode** ingredient with the following content:
```markdown
{{= base64("IyMgVGhlIHRhYmxlcwoKe3sKICAjc2hvdyBtYXRyaXgoMCxULEBzdHJpbmdfZm9ybWF0KCJUYWJsZSAlZCIsVCkpIDogc2l0cyhfLFQpLgogICNzaG93IG1hdHJpeChJLFQsRykgOiBzaXRzKEcsVCksIEkgPSAjY291bnR7WCA6IHNpdHMoWCxUKSwgWCA8PSBHfS4KfX0KCnt7CiAgI3Nob3cgdWwoQHN0cmluZ19mb3JtYXQoIiVzIGRvZXMgbm90IGtub3cgYW55Ym9keSBhdCB0aGUgdGFibGUhIiwgRykpIDogYWxvbmUoRykuCn19") }}
```
and a **Markdown** ingredient.

`matrix(Row,Column,Value)` gives the value of a cell of the table, and row 0 is the header. The row of a guest is their position in alphabetical order.
