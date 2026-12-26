# Some Rules in Prolog

ASP can answer, of course. But this is a good chance to meet Prolog, where it is easy to go up the tree, count the steps, and build a text.

**@preview/SWI Prolog** reads a program from the predicate `__program__`, and a query from `__query__`. Let's start with the program.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__program__`, and use this content:
```prolog
% everybody, without repetitions
person(X) :- findall(P, (parent(P,_) ; parent(_,P)), All), sort(All, People), member(X, People).

% up(X,A,N): A is N generations above X
up(X,X,0).
up(X,A,N) :- parent(P,X), up(P,A,M), N is M+1.

% go up from both, until the first common ancestor
related(X,Y,R) :- person(Y), Y \== X, once((up(X,C,A), up(Y,C,B))), relation(A,B,R).

relation(1,0,'parent') :- !.
relation(0,1,'child') :- !.
relation(2,0,'grandparent') :- !.
relation(0,2,'grandchild') :- !.
relation(1,1,'sibling') :- !.
relation(2,1,'uncle or aunt') :- !.
relation(1,2,'nephew or niece') :- !.
relation(A,0,R) :- !, format(atom(R), 'ancestor, ~w generations above', [A]).
relation(0,B,R) :- !, format(atom(R), 'descendant, ~w generations below', [B]).
relation(A,1,R) :- !, N is A-1, format(atom(R), 'uncle or aunt, ~w generations above', [N]).
relation(1,B,R) :- !, N is B-1, format(atom(R), 'nephew or niece, ~w generations below', [N]).
relation(A,B,R) :- D is min(A,B)-1, T is abs(A-B),
    format(atom(R), 'cousin of degree ~w, ~w times removed', [D,T]).
```

This is plain Prolog. There are no facts for `parent`, and there is no need to write them: the operation adds the atoms of the model to the program.
