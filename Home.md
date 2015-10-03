
A Vega-lite specification is a JSON object that describes a
single data source (`data`), a mark type (`marktype`), key-value
visual encodings of data variables (`encoding`), and data transformations including filters (`filter`) and aggregate functions. 
Vega-lite assumes a tabular data model: each data source is a set of records, where each record has values for the same set of variables.

In the current version, Vega-lite specification<sup>1</sup> is a JSON object that contains the following top-level properties: 

| Property             | Type          | Description    |
| :------------        |:-------------:| :------------- |
| [data](Data)         | Object        | An object describing data source |
| [filter](#filter)<sup>2</sup>    | Array         | Array of predicates for filtering data.|
| marktype<sup>3</sup>             | String        | The mark type.  Currently Vega-lite supports `bar`, `line`, `area`, `point`, and `text` (text table). |
| [encoding](Encoding)| Object        | key-value mapping between encoding channels and encoding object |
| Config   | Object        | Configuration object.  (__Documentation Coming Soon__ -- for now please see [config json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L573)) |


<sup>1</sup>
Vega-lite is currently an alpha software.  The specification syntax is subject to change and will become more stable once we reach 1.0.  See our  [[Roadmap]] page for our development plan.  Sections that are likely to change are annotated with  __"Pending Revision"__ notes.

<sup>2</sup> __Pending Revision__:
The `filter` property also might become a part of `data` property.  

<sup>3</sup> __Pending Revision__:
The `marktype` property also might become a part of `encoding` property.  


## Filter

Vega-lite's `filter` property is an array of predicate objects for filtering data.
Each predicate object contains the following properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| operator      | String        | Operator `>`, `>=`, `=`, `!=`, `<`, `<=`, `notNull` |
| operands      | Array         | Array of operands for the operator (containing two operands for binary operator and one operand for unary operator). |


__Pending Revision__: We might replace Vega-lite's predicate objects with vega expression.  

 

