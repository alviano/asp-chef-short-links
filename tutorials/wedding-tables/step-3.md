# Both Ways

If Ada knows Bruno, then Bruno knows Ada. But there is no fact `knows("Bruno","Ada")`, and we do not want to write everything twice.

Add a **Symmetric Closure** ingredient. Set the input predicate (the first field) to `knows`, and the closure predicate (the second field) to `friend`.

The output has a new atom `__base64__("...")`. It is a small *program*, encoded, with two rules that define `friend`. It will be run by the next ingredient that searches for models.
