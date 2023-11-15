The `regexextraction` operation matches a regex against an input column and extracts matches into an output column.

| Parameter | Description |
| ----- | ---- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the destination schema |
| columns | Dictionary of { column_name : regex pattern } |

The output columns have the same names as the input columns.