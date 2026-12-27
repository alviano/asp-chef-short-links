# A Grammar

ASP doesn't read sentences, but Prolog was born for this. Its rules with `-->` are a grammar: how a sentence is made, and what it means.

**@preview/SWI Prolog** reads a program from the predicate `__program__`. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__program__`, and use this content:
```prolog
:- use_module(library(base64)).
:- use_module(library(dcg/basics)).

% S is what we understand of a line of the notebook
statement(S) :-
    notebook(Encoded), base64_encoded(Text, Encoded, []),
    split_string(Text, "\n", " ", Lines), member(Line, Lines), Line \== "",
    ( string_codes(Line, Codes), phrase(sentence(Read), Codes) -> S = Read ; S = unread(Line) ).

sentence(says(Who, What)) --> name(Who), " says ", claim(What), ".".

claim(guilty(X))   --> name(X), " did it".
claim(innocent(X)) --> name(X), " is innocent".
claim(liar(X))     --> name(X), " is lying".

% a name is a word, and Anna is the constant anna
name(X) --> string_without(` .`, Codes), { Codes \= [], atom_codes(Word, Codes), downcase_atom(Word, X) }.
```

Read `sentence` aloud: a sentence is a name, then " says ", then a claim, then a dot. Its meaning is `says(Who, What)`.

The program uses two libraries of SWI-Prolog: one for Base64, and one with small grammars that are ready to use. The atom `notebook("...")` is not in the program, and there is no need to write it: the operation adds the atoms of the model.
