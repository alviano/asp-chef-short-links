# Mock

We don't have a note yet. Let's pretend, and start with a fixed text.

Leave the **Input panel** empty, and add an **Encode** ingredient with the following content:
```asp
puzzle("Aquarium", "https://github.com/alviano/asp-chef-short-links/blob/main/tutorials/aquarium/step-1.md").
puzzle("Fortress", "https://github.com/alviano/asp-chef-short-links/blob/main/tutorials/fortress/step-1.md").
puzzle("Billy the Kid", "https://github.com/alviano/asp-chef-short-links/blob/main/tutorials/billy-the-kid/step-1.md").

vote("Ada", "Fortress").
vote("Bruno", "Aquarium").
vote("Chiara", "Fortress").
vote("Dario", "Billy the Kid").
vote("Elena", "Aquarium").
vote("Fabio", "Fortress").
```

The three puzzles are files on GitHub (you may know them, they are other tutorials).

The text is encoded in one atom. Add a **Decode Input** ingredient: it reads the text as if it were in the **Input panel**, and gives facts.
```asp
vote("Ada","Fortress").
```
