The `syncsources` creates the `sources.yml` which dbt uses when looking up `source()` references in model definitions.

| Parameter | Description |
| ----- | ---- |
| source_schema | Name of the source schema in the warehouse |
| source_name | Name of the source, to be written in sources.yml |

dbt's `source` function takes two parameters the "name of the source" and the "name of the table". These correspond to the name of the schema (dataset) and table in the warehouse, but can be renamed. 

The operation creates the file `models/{source_schema}/sources.yml` containing

```
version: 2
sources:
  - name: {source_name, friendly name chosen by user}
    schema: {source_schema, name of the existing schema/dataset in the warehouse}
    tables:
    - identifier: {name of table in warehouse}
      name: {name of source table, defaults to the identifier}
    - ...
      
```