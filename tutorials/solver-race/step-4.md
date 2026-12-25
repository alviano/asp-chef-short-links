# A Stopwatch

ASP knows nothing about time, but **Javascript** does. We need to press the button twice: before and after **Optimize**.

Add a **Javascript** ingredient with the following content, and move it up, before **Set Timeout**:
```javascript
return input.map(model => [...model, { str: `begin(${Date.now() % 1000000000})` }]);
```

The atom `begin(...)` has the time in milliseconds. It goes through all the ingredients, because each of them passes on what it gets... unless a `#show` hides it. So add this line at the end of the program in **Optimize**:
```asp
#show begin/1.
```

Add another **Javascript** ingredient, this time at the end of the recipe:
```javascript
return input.map(model => {
  const begin = model.find(atom => atom.predicate === "begin").terms[0].number;
  return [...model, { str: `milliseconds(${Date.now() % 1000000000 - begin})` }];
});
```

One last thing. When nothing changes, an ingredient is not executed again, and the first Javascript would always give the time of the first run.
Add an **Invalidate Cache** ingredient, and move it up, before the first **Javascript**: now every run starts the stopwatch again.
