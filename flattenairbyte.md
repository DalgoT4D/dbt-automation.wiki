## flattenairbyte

The `flattenairbyte` operation is for use on Airbyte's "raw" output tables. These tables contain three columns

- `_airbyte_ab_id`
- `_airbyte_emitted_at`
- `_airbyte_data`

where `_airbyte_data` contains the actual source data as a JSON dictionary. The `flattenairbyte` operation extracts this JSON into tabular form.

Paramters: The source and destination schemas in the warehouse

Depends on: A dbt repository containing a `sources.yml`

A `sources.yml` looks like:

```
version: 2
sources:
- name: papersurvey
  schema: papersurvey
  tables:
  - name: entries
    identifier: _airbyte_raw_entries
  - name: review
    identifier: _airbyte_raw_review
  - name: surveys
    identifier: _airbyte_raw_surveys
```

There may be many items in the top-level `sources` list; we find the first whose `schema` property matches our input schema and return all the `tables` listed within

For each table, we assume the existence of a column named `_airbyte_data` whose values are JSON dictionaries. Each dictionary across the rows of the raw table may contain different keys; the output column schema will be the union of all these keys. 

The output of the `flattenairbyte` operation will be a model with this union-ed column set. 
