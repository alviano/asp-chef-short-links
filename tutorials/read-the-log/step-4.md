# Something Suspicious

Everybody types a wrong password now and then. But three times in ten seconds?

Add a **Search Models** ingredient with the following content:
```asp
at(Who, 3600*H+60*M+S, Path, Code) :- request(Who,H,M,S,_,Path,Code).

wrong(Who,T) :- at(Who,T,"/login",401).
burst(Who,T) :- wrong(Who,T), #count{T' : wrong(Who,T'), T <= T', T' <= T+10} >= 3.
suspect(Who) :- burst(Who,_).

% what else did they do?
report(H,M,S,Who,Path,Code) :- suspect(Who), request(Who,H,M,S,_,Path,Code).

hour(H) :- H = 10..15.
traffic(H,good,N) :- hour(H), N = #count{X,T,P : request(X,H,M,S,_,P,_), T = (M,S), not suspect(X)}.
traffic(H,bad,N) :- hour(H), N = #count{X,T,P : request(X,H,M,S,_,P,_), T = (M,S), suspect(X)}.

#show suspect/1.
#show report/6.
#show traffic/3.
```

One address is suspicious, and it is not the one that got the password wrong once:
```asp
suspect("198.51.100.23").
traffic(12,bad,6).
traffic(12,good,2).
```
