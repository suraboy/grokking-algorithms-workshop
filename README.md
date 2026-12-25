# Grokking Algorithms Workshop

Compare search and sorting algorithms through two small Go HTTP servers. Each exercise includes a JavaScript load test and a separate report with recorded results.

| Exercise | Implementations | Load test | Results |
| --- | --- | --- | --- |
| Search | [Binary and linear search](binary-search/main.go) | [Search script](binary-search/binary_search_vs_simple_search.js) | [Search report](binary-search/readme.md) |
| Sorting | [Selection sort and simple sort](selection-sort/main.go) | [Sorting script](selection-sort/selection-sort_vs_simple-sort.js) | [Sorting report](selection-sort/readme.md) |

## Run the sorting example

Install Go and start the server from the repository root. Both exercises listen on port 8080, so run one at a time.

~~~sh
go run selection-sort/main.go
~~~

In a second terminal, send the same comma-separated integers to each implementation:

~~~sh
curl 'http://localhost:8080/selection-sort?arr=7,2,9,1'
curl 'http://localhost:8080/simple-sort?arr=7,2,9,1'
~~~

Compare the responses, then try repeated values or an already sorted list. Stop the server with Ctrl+C before switching exercises.

## Compare search algorithms

**Memory warning:** The search example generates 400 million integers at startup. On a 64-bit system, the array alone takes about 3 GiB. For a small local experiment, reduce the argument to `GenerateSortedArray` in [binary-search/main.go](binary-search/main.go) to 10000 before starting the server.

~~~sh
go run binary-search/main.go
~~~

From a second terminal, look up the same target using both endpoints:

~~~sh
curl 'http://localhost:8080/binary-search?target=42'
curl 'http://localhost:8080/simple-search?target=42'
~~~

Binary search uses the sorted order to discard half of the remaining candidates at each step. Linear search checks one element at a time. HTTP timings also include request handling, so use the linked reports as examples of specific runs.
