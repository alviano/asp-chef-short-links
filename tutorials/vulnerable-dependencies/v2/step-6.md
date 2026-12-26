# A List to Work With

Who has to fix the problem wants a table, to sort, filter and download.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__tab__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgbGF5b3V0OiAiZml0Q29sdW1ucyIsCiAgY29sdW1uczogWwogICAgeyB0aXRsZTogIlVwZGF0ZSB0aGlzIGRlcGVuZGVuY3kgb2YgdGhlIGFwcCIsIGZpZWxkOiAiZGlyZWN0IiwgaGVhZGVyRmlsdGVyOiB0cnVlIH0sCiAgICB7IHRpdGxlOiAiYmVjYXVzZSBpdCBsZWFkcyB0byIsIGZpZWxkOiAicHJvYmxlbSIsIGhlYWRlckZpbHRlcjogdHJ1ZSB9CiAgXSwKICBkYXRhOiBbCiAgICB7ez0ge3tmInsgZGlyZWN0OiAnJHtEfScsIHByb2JsZW06ICcke1Z9JyB9In19IDogY2hlY2soRCxWKSB9fQogIF0sCiAgZG93bmxvYWQ6IFsgeyBjb2xvcjogInN1Y2Nlc3MiLCBsYWJlbDogIkRvd25sb2FkIGFzIENTViIsIGZvcm1hdDogImNzdiIsIGZpbGVuYW1lOiAidG8tdXBkYXRlLmNzdiIgfSBdCn0=") }}
```

Then add a **Tabulator** ingredient.

The rows come from the query between double curly brackets. The rest is the configuration of Tabulator, as in its documentation, and `download` adds the button.
