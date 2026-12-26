# From JSON to Facts

For every country, the file has a lot of data. This is a part of what it says about Uruguay:
```json
{
  "name": { "common": "Uruguay" },
  "cca3": "URY",
  "subregion": "South America",
  "latlng": [-33, -56],
  "borders": ["ARG", "BRA"],
  "flag": "🇺🇾"
}
```

We need the code, the name, the position, the flag and the borders of the countries of South America, and nothing else.
**JSON Path Plus** is fine for simple queries, but here we want to choose and combine. Let's write some code.

Add a **Javascript** ingredient with the following content:
```javascript
const decode = text => new TextDecoder().decode(Uint8Array.from(atob(text), c => c.charCodeAt(0)));

return input.map(model => {
  const countries = JSON.parse(decode(model[0].terms[0].string))
    .filter(country => country.subregion === "South America" && country.borders.length > 0);

  return countries.flatMap(c => [
    `country("${c.cca3}","${c.name.common}","${c.flag}")`,
    `position("${c.cca3}",${Math.round(c.latlng[0])},${Math.round(c.latlng[1])})`,
    ...c.borders.map(other => `border("${c.cca3}","${other}")`)
  ]).map(str => ({ str }));
});
```

The code gets the models in `input`, and returns models: arrays of objects, each with an atom in `str`.
```asp
country("URY","Uruguay","🇺🇾").
position("URY",-33,-56).
border("URY","ARG").
border("URY","BRA").
```
