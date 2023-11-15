The `dropcolumns` operation drops columns from a model.

| Parameter | Description |
| -------- | --------- |
| input_name | Name of the input model |
| dest_schema | Name of the target schema |
| output_name | Name of the output model |
| columns | List of columns to drop |

All columns in the input model which are not listed in `columns` will be copied over to the target model unchanged
