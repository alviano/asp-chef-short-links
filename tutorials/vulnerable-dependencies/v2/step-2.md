# From JSON to Facts

Copy the following document in the **Input** panel, and click its **Encode** button.
A pair `["shop","web-ui"]` means that `shop` uses `web-ui`.
```json
{
  "links": [
    ["shop","web-ui"],
    ["shop","orders-api"],
    ["shop","payments"],
    ["web-ui","charts"],
    ["web-ui","templates"],
    ["charts","colors"],
    ["templates","text-tools"],
    ["orders-api","http-server"],
    ["orders-api","database"],
    ["http-server","log-kit"],
    ["payments","crypto-box"],
    ["payments","http-client"],
    ["http-client","url-parser"],
    ["database","url-parser"],
    ["url-parser","text-tools"]
  ],
  "vulnerable": ["log-kit","url-parser"]
}
```

Each **JSON Path Plus** ingredient runs one query on the document. We need two.

1. Add a **JSON Path Plus** ingredient, with query `$.links.*` and **Output predicate** `dep`. Activate **Echo**, because the next ingredient needs the document too.
2. Add another one, with query `$.vulnerable.*` and **Output predicate** `vulnerable`. Leave **Echo** off.

Each pair is now a fact with two arguments:
```asp
dep("shop","web-ui").
dep("http-server","log-kit").
vulnerable("log-kit").
vulnerable("url-parser").
```
