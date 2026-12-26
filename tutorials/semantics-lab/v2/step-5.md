# Supported Models

In a *supported* model, every true atom needs a rule with a true body. Nobody asks where the body comes from.

We must start again from the facts of the program:

1. add a **Restore** ingredient at the end of the recipe;
2. choose `program` in **Stored models**.

The facts are back in the output. Now repeat the same steps, with another semantics:

3. add a **Meta Supported Models** ingredient;
4. add a **Search Models** ingredient, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**;
5. add a **Merge** ingredient with predicate `supported`;
6. add a **Store** ingredient, with **Name** `supported`.

This time there are four models, and Ann and Bob are in two of them:
"Ann comes because Bob comes, and Bob comes because Ann comes" is good enough.
