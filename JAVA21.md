### Lambda expression

| Lambda Expression | Number |
|---|---|
| () -> true | 0 |
| x -> x.startsWith("test") | 1 |
| (String x) -> x.startsWith("test") | 1 |
| (x, y) -> { return x.startsWith("test"); } | 2 |
| (String x, String y) -> x.startsWith("test") | 2 |