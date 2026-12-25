# Three Weeks

Copy the following text in the **Input panel**:
```asp
week(1). available("Ada",(mon;tue;wed)). available("Bruno",(tue;thu)).
available("Chiara",(wed;thu;fri)). available("Dario",(mon;fri)).
§
§
week(3). available("Ada",(mon;tue)). available("Bruno",(mon;tue)).
available("Chiara",(thu;fri)). available("Dario",(thu;fri)).
```

The symbol `§` separates the models, so there are three of them, one for each week. In the second week the library is closed, and there is nothing to say.
