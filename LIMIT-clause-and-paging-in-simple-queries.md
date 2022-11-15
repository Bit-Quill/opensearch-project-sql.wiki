This document describes how LIMIT clause and cursor requests behave in the v2 SQL engine.

# Use Cases
The following use cases

## opensearchsql-cli

## opensearch-dashboards

## JDBC driver

## ODBC driver

# Definitions

* `total_size` &mdash; number of documents that match given query. Also known as size of the result set.
* `index.max_result_window` &mdash; maximum number of documents that OpenSearch will return without a scroll request. A cluster setting.
* `query.size_limit` &mdash; maximum number of rows that SQL plugin will return without a cursor request. An SQL plugin setting.

# Assumptions
1. Query is not an aggregation query.
2. 

# v1 behavior

# Desired Behavior

## Without cursor request, without LIMIT clause 

Sample query
```sql
SELECT <...> FROM <...> WHERE <...> 
```

## Without cursor request, with LIMIT clause
Sample query
```sql
SELECT <...> FROM <...> WHERE <...> LIMIT <...>
```
## With cursor request

# v1 engine considerations