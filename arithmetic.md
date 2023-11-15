The `arithmetic` operation allows the user to perform addition, subtraction, multiplication and division. Parameters can be input columns or constant numeric values. The operation does not check that inputs are numeric, if they are not the `dbt run` will fail.

| Parameter | Description |
| ----- | ---- |
| input_name | Name of the input model |
| output_name | Name of the output model |
| dest_schema | Name of the destination schema |
| operator | One of { add, mul, sub, div} |
| operands | List of operands; column names or constant values |
| output_column_name | Name of the result column |

Only division takes exactly two operands, the other three operations take two or more.