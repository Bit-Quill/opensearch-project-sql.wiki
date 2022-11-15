Both SQL plugin and OpenSearch limit how many results are returned without use of paging.

SQL plugin does not communicate to the client when these limits are hit. 
This leaves clients with the incorrect impression that all matching data was returned.

In addition, cursors are only implemented in the v1 engine. When a client issues a request for a cursor response, 
the request will fail if it uses features implemented only in the v2 engine.

# Use Cases

The following use cases should notify users when incomplete data is returned and can take send cursor requests.
* opensearchsql-cli
* workbench
* observability plugin
* JDBC driver
* ODBC driver

# Definitions
* `total_size` &mdash; number of documents that match given query. Also known as the size of the result set.
* `index.max_result_window` &mdash; maximum number of documents that OpenSearch will return without a scroll request. A cluster setting.
* `query.size_limit` &mdash; maximum number of rows that SQL plugin will return without a cursor request. An SQL plugin setting.
* Scroll API &mdash;  OpenSearch REST API to retrieve a large result set one subset at a time.

# Assumptions
1. Query is not an aggregation query.
2. `query.size_limit < index.max_result_window`  

# Desired behaviour

## Without cursor request, without LIMIT clause 

Sample query
```sql
SELECT <...> FROM <...> WHERE <...> 
```

## Without cursor request, with LIMIT clause

```sql
SELECT <...> FROM <...> WHERE <...> LIMIT X 
```
Returns up to `X` number of rows. If `X` is less than `index.max_window_size` all rows are returned.
If `X` is greater than `index.max_window_size`, only first `X` rows are returned and response indicates that more data is [available](#more-data-available-response). 

```sql
SELECT <...> FROM <...> WHERE <...> LIMIT X OFFSET Y
```

```sql
SELECT <...> FROM <...> WHERE <...> LIMIT ALL
```
Overrides `query.size_limit` and returns all available rows. 

## With cursor request

# More Data Available Response

# Additional Information

https://github.com/opensearch-project/sql/issues/703 -- discusses addition of `LIMIT ALL` behaviour.