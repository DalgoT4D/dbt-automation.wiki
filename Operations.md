An operation generates a dbt model from a user-specified configuration. A configuration may contain

- an input model
- an output model
- the names in the warehouse of the source table and its schema / dataset / namespace
- other parameters specific to the operation

Current operations include:

1. [flattenairbyte](https://github.com/DalgoT4D/dbt-automation/wiki/flattenairbyte)
2. flattenjson
3. syncsources
4. castdatatypes
5. dropcolumns
6. renamecolumns
7. coalescecolumns
8. concat
9. arithmetic
10. regexextraction

