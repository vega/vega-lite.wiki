Vega-lite's `filter` property is an array of predicate objects for filtering data.
Each predicate object contains the following properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| operator      | String        | Operator `>`, `>=`, `=`, `!=`, `<`, `<=`, `notNull` |
| operands      | Array         | Array of operands for the operator (containing two operands for binary operator and one operand for unary operator). |


__Pending Revision__: We might replace Vega-lite's predicate objects with vega expression.  
