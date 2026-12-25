# The Same Result Again and Again

One of the volunteers brings cookies, and we want to choose them at random.
ASP is not good at throwing dice, but a line of Javascript is. Add a **Javascript** ingredient with the following content:
```javascript
return input.map(model => {
  const people = [...new Set(model.filter(atom => atom.predicate === "desk").map(atom => atom.terms[0].str))];
  const lucky = people[Math.floor(Math.random() * people.length)];
  return [...model, { str: `cookies(${lucky})` }];
});
```

Now run the recipe again: click the **skip** button of **Nop** twice, for example. The cookies are always on the same person! Is `Math.random` broken?

No. The input of the ingredient is the same as before, so its output is taken from a *cache*. Usually this is what you want, because nothing is computed twice.

Add an **Invalidate Cache** ingredient, and move it up, just before **Javascript**.
Click the **skip** button of **Nop** a few more times: now the choice changes. Remember this ingredient when the result depends on something outside the recipe: a random number, the time, a file on the web.
