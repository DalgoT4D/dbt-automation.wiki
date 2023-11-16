An operation generates a dbt model from a user-specified configuration. A configuration may contain

- an input model
- an output model
- the names in the warehouse of the source table and its schema / dataset / namespace
- other parameters specific to the operation

The general format of the configuration YAML can be found [here](https://github.com/DalgoT4D/dbt-automation/blob/main/scripts/operations.yaml.template). Broadly, it looks like this:

```
version: 1
description: "A description of this workflow"
warehouse: <bigquery or postgres>
operations:
    - type: <name of operation>
      config:
         <operation-specific dictionary>
    - type: <name of operation>
      config:
         <operation-specific dictionary>
```

Current operations include:

1. [flattenairbyte](https://github.com/DalgoT4D/dbt-automation/wiki/flattenairbyte)
2. [flattenjson](https://github.com/DalgoT4D/dbt-automation/wiki/flattenjson)
3. [syncsources](https://github.com/DalgoT4D/dbt-automation/wiki/syncsources)
4. [castdatatypes](https://github.com/DalgoT4D/dbt-automation/wiki/castdatatypes)
5. [dropcolumns](https://github.com/DalgoT4D/dbt-automation/wiki/dropcolumns)
6. [renamecolumns](https://github.com/DalgoT4D/dbt-automation/wiki/renamecolumns)
7. [coalescecolumns](https://github.com/DalgoT4D/dbt-automation/wiki/coalescecolumns)
8. [concat](https://github.com/DalgoT4D/dbt-automation/wiki/concat)
9. [arithmetic](https://github.com/DalgoT4D/dbt-automation/wiki/arithmetic)
10. [regexextraction](https://github.com/DalgoT4D/dbt-automation/wiki/regexextraction)

