# The Log

Copy the following lines in the **Input** panel, and click its **Encode** button:
```
203.0.113.7 10:02:11 GET /books 200
203.0.113.7 10:03:40 GET /books/42 200
192.0.2.15 10:30:05 GET /books 200
192.0.2.15 10:31:12 POST /login 401
192.0.2.15 10:31:30 POST /login 200
203.0.113.99 11:15:00 GET /events 200
203.0.113.99 11:15:58 GET /old-page 404
198.51.100.23 12:40:01 POST /login 401
198.51.100.23 12:40:03 POST /login 401
198.51.100.23 12:40:04 POST /login 401
198.51.100.23 12:40:06 POST /login 401
198.51.100.23 12:40:09 POST /login 401
198.51.100.23 12:41:10 GET /admin 404
192.0.2.80 12:44:21 GET /books 200
192.0.2.80 12:46:37 GET /books/7 200
203.0.113.7 14:05:09 GET /events 200
192.0.2.15 15:20:44 GET /orders 200
192.0.2.15 15:22:01 POST /orders 200
```

The output is one encoded fact. The text is not in ASP, and it is not a CSV either: let's teach the recipe how to read it.
