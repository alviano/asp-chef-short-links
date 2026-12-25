# Who Is Affected?

Add a **Search Models** ingredient with the following content:
```asp
affected(X) :- needs(X,V), vulnerable(V).

% the app is what nobody uses
app(X) :- dep(X,_), not dep(_,X).

% what the app uses directly, and leads to a problem
check(D,V) :- app(A), dep(A,D), needs(D,V), vulnerable(V).
check(V,V) :- app(A), dep(A,V), vulnerable(V).

#show dep/2.
#show vulnerable/1.
#show affected/1.
#show check/2.
```

**Search Models** decodes the atoms `__base64__`, and runs their rules together with its own. So `needs` is there, even if we did not define it here.
```asp
affected("shop").
check("orders-api","log-kit").
check("orders-api","url-parser").
check("payments","url-parser").
```

So no, the shop is not safe. It must update `orders-api` and `payments`.
