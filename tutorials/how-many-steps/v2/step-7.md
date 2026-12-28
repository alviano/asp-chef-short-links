# Walk Through the Plan

Let's see what is true after each action. Replace the rules of **Search Models** with these, that also show the state and the number of the steps:
```asp
__apply_template__("@dumbo/incremental STRIPS planning",
    (action, act), (init, start), (precondition, needs),
    (adds, makes), (deletes, undoes), (goal, wanted),
    (occurs, do), (holds, state)).
#const imax = 20.

#program base.
moment(0).
#program step(t).
moment(t).

#show do/2.
#show state/2.
#show moment/1.
```

Your own rules can be in the parts, together with those of the template.

Add a **Slider** ingredient, open its **Options**, and set

- **Label** to `Step of the plan`,
- **Minimum** and **Maximum** both to `moment`,
- **Predicate for the value** to `now`.

Then add an **Encode** ingredient, set the **Predicate** in its **Options** to `__md__`, and use this content:
```markdown
{{= base64("IyMgU3RlcCB7ez0gVCA6IG5vdyhUKSB9fSBvZiB7ez0gTSA6IE0gPSAjbWF4eyBUIDogbW9tZW50KFQpIH0gfX0KCnt7PSB7e2YiKioke0F9KioifX0gOiBub3coVCksIGRvKEEsVCkgfX17ez0gIlRoZSBzdGFydC4iIDogbm93KDApIH19Cgp7ewogICNzaG93IHRoKCJXaGF0IGlzIHRydWUgbm93IikuCiAgI3Nob3cgdHIoRikgOiBub3coVCksIHN0YXRlKEYsVCkuCiAgI3Nob3cgc29ydCgxKS4KfX0=") }}
```

Finally, add a **Markdown** ingredient, set the **Predicate** in its **Options** to `__md__`, and move the slider.
