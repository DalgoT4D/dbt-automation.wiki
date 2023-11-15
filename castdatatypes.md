The `castdatatypes` operation casts columns in the input model to different data types. Columns not listed in the configuration are copied to the output model unchanged.

| Parameter | Description |
| ----- | ---- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the destination schema |
| columns | List of {columnname, columntype} |

The `columntype` is a standard SQL data type; for warehouse-specific types please list in `castdatatypes.py:WAREHOUSE_COLUMN_TYPES`