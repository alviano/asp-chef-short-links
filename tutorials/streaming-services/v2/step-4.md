# What You Cannot Avoid

We are going to compute something from the bundles, but we need them also later.
Add a **Store** ingredient to put them aside, and write `bundles` in its **Name**.

Then add an **Input Intersection** ingredient. It keeps only the atoms that are in all the models:
```asp
subscribe("Pixel").
```

You need Pixel, whatever you do. Can you see why? Look for "Salt and Stone" in the first table.

Note the difference with **Intersection**, which runs a program: this one works on the models that are already there.
