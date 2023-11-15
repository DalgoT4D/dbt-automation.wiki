The `coalescecolumns` operation takes a list of columns in the input model and applies the `COALESCE` operation to them. Columns not listed in the config are copied to the destination unchanged.

| Parameter | Description |
| ----- | ---- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the destination schema |
| columns | List of columns to coalesce |
| output_column_name | Name of the coalesced output column |

