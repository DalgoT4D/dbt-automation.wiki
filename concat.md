The `concat` operation concatenates a list of existing columns and constant values using the `CONCAT` function.

| Parameter | Description |
| ----- | ---- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the destination schema |
| output_column_name | Name of the concatenated column |
| columns | List of {name, is_col} |

Each item in the `CONCAT` parameter list can either be a column in the input model (`is_col = True`) or a constant value (`is_col=False`).