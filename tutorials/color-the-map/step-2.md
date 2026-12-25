# Download the Data

Leave the **Input panel** empty. The data comes from [world-countries](https://www.npmjs.com/package/world-countries), a public package with 250 countries.

The file never changes, so there is no need to download it every time.
Add a **Set HTTP Cache Policy** ingredient, and select `force-cache`.

Then add an **npm** ingredient with the following URL:
```
https://cdn.jsdelivr.net/npm/world-countries@5.1.0/dist/countries.json
```

The output is one atom, `__base64__("...")`, with the whole file in it. It is long: don't try to read it!
