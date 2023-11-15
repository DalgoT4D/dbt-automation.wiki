The `renamecolumns` operation renames specified columns. All other columns are copied to the target model unchanged

| Parameter | Description |
| ----- | ----- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the output schema |
| columns | Dictionary of {old_name -> new_name} |