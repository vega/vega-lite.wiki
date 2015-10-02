<!--__TODO: Intro__-->

## Vega-lite Specification

A Vega-lite specification is a JSON object that describes a
single data source (`data`), a mark type (`marktype`), key-value
visual encodings of data variables (`encoding`), and data transformations including filters (`filter`) and aggregate functions. 
Vega-lite assumes a tabular data model: each data source is a set of records, where each record has values for the same set of variables.

Vega-lite specification contains the following top-level properties: 

| Property             | Type          | Description    |
| :------------        |:-------------:| :------------- |
| [data](#data)        | Object        | An object describing data source |
| [filter](#filter)    | Array         | Array of predicates for filtering data.|
| [marktype](#marktype)| String        | The mark type (`bar`, `line`, `area`, `point`, `text`) |
| [encoding](#encoding)| Object        | key-value mapping between encoding channels and encoding object |
| [config](#config)    | Object        | Configuration object.|


__Note:__ Vega-lite is currently an alpha software.  The specification syntax is subject to change and will become more stable once we reach 1.0.  See our development [[Roadmap]] here.

## Data

Similar to [Vega](/vega/vega), the basic data model used by Vega is _tabular_ data, similar to a spreadsheet or database table. Individual data sets are assumed to contain a collection of records (or "rows"), which may contain any number of named data attributes (variables, or "columns").

Vega-lite currently supports single data source.  The data set can be specified either through including the data inline or providing a URL from which to load the data.

### Inline Data

When specifying inline values, the data object contains only one "values" object, which is an array of javascript Object that maps variable names to their values.  
For example, a data table with two rows and two columns might look like this:

```js
{
  values: [{"x":0, "y":3}, {"x":1, "y":5}]]
}
```

### Data from URL

Alternatively, data can be specified from url using the following properties.  


| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| url           | String        | A URL from which to load the data set. Use the _formatType_ property to ensure the loaded data is correctly parsed. |
| formatType    | String        | Type of input data: `json`(default), `csv` |


## Filter

Vega-lite's `filter` property is an array of predicate objects for filtering data.
Each predicate object contains the following properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| operator      | String        | Operator `>`, `>=`, `=`, `!=`, `<`, `<=`, `notNull` |
| operands      | Array         | Array of operands for the operator (containing two operands for binary operator and one operand for unary operator). |


 

## Marktype

Currently Vega-lite supports the following mark types `bar`, `line`, `area`, `point`, `text` (Text Table). 


## Encoding

`encoding` object is a key-value mapping between encoding channel (`x`,`y`, `row`, `col`, `color`, `size`, `shape`, `text`, `detail`) and [encoding field objects](#Field).

Each encoding field object contains a reference to the variable by `name`, its inline transformation including aggregation (`aggregate`), binning (`bin`), and time unit conversion (`timeUnit`).  In addition, the encoding field can contain optional configuration properties for `scale`, `axis`, and `legends` of the encoding channel.

Here are the list of properties for a field object:


| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| name          | String        | A variable name. |
| bin           | Object        | Binning properties.  See [Binning](#Binning) |
| timeUnit      | String        | Time Unit |
| aggregate     | String        | Aggregation function for the field (`mean`, `sum`, `median`, `min`, `max`, `count`) |


### Binning

_(Coming Soon)_

### Time Unit Conversion

_(Coming Soon)_

### Aggregation

Vega-lite supports the following aggregation function: 
`mean`, `sum`, `median`, `min`, `max`, `count`.  

If at least one of the specified encoding channel contains aggregation, an aggregate data table will be computed from the original data table (after binning and time unit conversion) and  the resulting visualization shows aggregate data.  In this case, a field without aggregation function specified are treated as dimensions.  Data in the aggregate table are group by these dimensions.

If none of the specified encoding channel contains aggregation, no additional data table is created.

<!-- After we test all of them, we should just point to datalib and say that we supports all aggregation in datalib. -->

### Scale

_(Coming Soon)_

For now please see [scale json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L91) 

### Axis

_(Coming Soon)_

For now please see [axis json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L145) 

### Legends

_(Coming Soon)_

For now please see [legends json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L265) 

## Config

_(Coming Soon)_ 
For now please see [config json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L573) 