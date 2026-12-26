# Ask

A form is described by a JSON object. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__survey__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgZWxlbWVudHM6IFsKICAgIHsgdHlwZTogImNoZWNrYm94IiwgbmFtZTogImZyaWRnZSIsIHRpdGxlOiAiV2hhdCBkbyB5b3UgaGF2ZT8iLCBjb2xDb3VudDogNCwKICAgICAgY2hvaWNlczogWyB7ez0ge3tmIicke0l9JyJ9fSA6IHVzZXMoXyxJKSB9fSBdIH0sCiAgICB7IHR5cGU6ICJyYWRpb2dyb3VwIiwgbmFtZTogIm1pbnV0ZXMiLCB0aXRsZTogIkhvdyBtdWNoIHRpbWUgZG8geW91IGhhdmU/IiwgY29sQ291bnQ6IDMsCiAgICAgIGNob2ljZXM6IFsgeyB2YWx1ZTogMTUsIHRleHQ6ICJBIHF1YXJ0ZXIgb2YgYW4gaG91ciIgfSwgeyB2YWx1ZTogMzAsIHRleHQ6ICJIYWxmIGFuIGhvdXIiIH0sIHsgdmFsdWU6IDYwLCB0ZXh0OiAiT25lIGhvdXIiIH0gXSB9LAogICAgeyB0eXBlOiAiYm9vbGVhbiIsIG5hbWU6ICJ2ZWdldGFyaWFuIiwgdGl0bGU6ICJWZWdldGFyaWFuPyIgfQogIF0KfQ==") }}
```

Then add a **@preview/SurveyJS** ingredient. The form is here!

Note that we did not write the list of ingredients: the query between double curly brackets takes it from the facts.
If you add a dish, the form asks also for its ingredients.

Now answer. Select *eggs*, *cheese*, *tomatoes* and *onions*, then *Half an hour*, then *Yes*, and click **OK**.
The output has a new atom, `__output__("...")`, with your answers in it.
