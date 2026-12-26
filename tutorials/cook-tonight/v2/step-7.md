# Celebrate

If we have everything for a dish, we deserve a small party.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__confetti__`, and use this content:
```javascript
{{= base64("eyBwYXJ0aWNsZUNvdW50OiB7ez0gMTUwIDogcmVhZHkoXykgfX17ez0gMCA6IG5vdCByZWFkeShfKSB9fSwgc3ByZWFkOiA4MCwgb3JpZ2luOiB7IHk6IDAuNiB9IH0=") }}
```

Then add a **Confetti.js** ingredient.
Only one of the two queries gives a number: 150 pieces of confetti if there is a dish `ready`, and 0 otherwise.
