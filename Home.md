
A Vega-lite specification is a JSON object that describes a
single data source (`data`), a mark type (`marktype`), key-value
visual encodings of data variables (`encoding`), and data transformations including filters (`filter`) and aggregate functions. 
Vega-lite assumes a tabular data model: each data source is a set of records, where each record has values for the same set of variables.

Vega-lite specification is a JSON object that contains the following top-level properties: 

| Property             | Type          | Description    |
| :------------        |:-------------:| :------------- |
| [data](#data)        | Object        | An object describing data source |
| [filter](#filter)    | Array         | Array of predicates for filtering data.|
| [marktype](#marktype)| String        | The mark type (`bar`, `line`, `area`, `point`, `text`) |
| [encoding](#encoding)| Object        | key-value mapping between encoding channels and encoding object |
| [config](#config)    | Object        | Configuration object.|


__Note:__ Vega-lite is currently an alpha software.  The specification syntax is subject to change and will become more stable once we reach 1.0.  See our  [[Roadmap]] page for our development plan.  Sections that are likely to change are annotated with  __"pending revision"__ notes.

## Data

Akin to [Vega](/vega/vega)'s [data model](vega/vega/wiki/Data), the basic data model used by Vega is _tabular_ data, similar to a spreadsheet or database table. Individual data sets are assumed to contain a collection of records (or "rows"), which may contain any number of named data attributes (variables, or "columns").

Vega-lite currently supports single data source.  The data set can be specified either through including the data inline or providing a URL from which to load the data.

### Inline Data

When specifying inline values, the data object contains only one "values" object, which is an array of javascript Object that maps variable names to their values.  
For example, a data table with two rows and two columns (`a` and `b`) might look like this:

```js
{
  values: [{"a":0, "b":3}, {"a":1, "b":5}]]
}
```

### Data from URL

Alternatively, data can be specified from url using the following properties.  


| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| url           | String        | A URL from which to load the data set. Use the _formatType_ property to ensure the loaded data is correctly parsed. |
| formatType    | String        | Type of input data: `json`(default), `csv` |


__Pending Revision__: We are considering to support a subset of Vega transformations – notably map-based transforms for new value derivation [#37](https://github.com/vega/issues/37). 

## Filter

Vega-lite's `filter` property is an array of predicate objects for filtering data.
Each predicate object contains the following properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| operator      | String        | Operator `>`, `>=`, `=`, `!=`, `<`, `<=`, `notNull` |
| operands      | Array         | Array of operands for the operator (containing two operands for binary operator and one operand for unary operator). |


__Pending Revision__: We might replace Vega-lite's predicate objects with vega expression.  The `filter` property also might become a part of `data` property.  

 

## Marktype

Currently Vega-lite supports the following mark types `bar`, `line`, `area`, `point`, `text` (Text Table). 


## Encoding

Vega-lite's `encoding` object is a key-value mapping between encoding channels (`x`,`y`, `row`, `col`, `color`, `size`, `shape`, `text`, `detail`) and [encoding field objects](#Field).

Each encoding field object contains a reference to the variable by `name`, the variable's data `type`, its inline transformation including aggregation (`aggregate`), binning (`bin`), and time unit conversion (`timeUnit`).  In addition, the encoding field can contain optional configuration properties for `scale`, `axis`, and `legends` of the encoding channel.

Here are the list of properties for an encoding field object:


| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| name          | String        | A field/variable from which to pull a data value.  __<sup>1</sup>__  |
| type          | String        | Data Type (`Q` for quantitative, `O` for ordinal, `T` for temporal, and `N` for nominal).  __<sup>2</sup>__ |
| [bin](#bin)             | Object        | Binning properties.  See [Binning](#Binning) |
| [timeUnit](#timeunit)   | String        | Property for converting time unit (for ) |
| [aggregate](#aggregate) | String        | Aggregation function for the field (`mean`, `sum`, `median`, `min`, `max`, `count`)  __<sup>1</sup>__|
| [scale](#scale)         | Object        | Configuration object for the encoding's scale   |
| [axis](#axis)           | Object        | Configuration object for the encoding's axis    |
| [legends](#legends)     | Object        | Configuration object for the encoding's legends |

__<sup>1</sup>__ __Pending Revision__ 
`name` and `aggregate` properties will be renamed to `field` and `summary` to be consistent with the rest of Vega projects.  [#480](/vega/vega-lite/issues/480)

__<sup>2</sup>__ __Pending Revision__ 
We are considering other properties of variables including specifying primitive type. 


### bin

Each field can be binned by specifying a `bin` property object.  
If `bin` is `undefined`, no binning is applied. 

A quantitative field's `bin` property object contains the following properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| maxbins       | Integer       | The maximum number of allowable bins.  See [Datalib's binning documentation](https://github.com/vega/datalib/wiki/Statistics#dl_bins) for more information |


__Pending Revision__: We are revising how binning should be specified in Vega-lite and properties for binning.  Other properties in [Datalib's binning ](https://github.com/vega/datalib/wiki/Statistics#dl_bins) such as `min`, `max`, `maxbins`, `step`, `steps`, `minstep`, `div` will be added once this is revised. 

### timeUnit

`timeUnit` property can be specified for converting timeUnit for temporal field.  Current supported values for `timeUnit` are `year`, `month`, `day`, `date`, `hours`, `minutes`, `seconds`.

__In Roadmap__: Support for other values such as `year-month`, `year-month-day`, `hour-minute`.

__Pending Revision__: Time Unit Conversion might be consolidated with "calculated field" feature using vega/datalib's template syntax. 

### aggregate (to be renamed to "summarize")

Vega-lite supports the following aggregation function: 
`mean`, `sum`, `median`, `min`, `max`, `count`. __<sup>1</sup>__  

If at least one of the specified encoding channel contains aggregation, a summary data table (`aggregate`) will be computed from the source data table (after binning and time unit have been derived) and the resulting visualization shows data from this summary table.  In this case, all fields without aggregation function specified are treated as dimensions.  The summary statistics are grouped by these dimensions.

If none of the specified encoding channel contains aggregation, no additional data table is created.


__<sup>1</sup>__ __In Roadmap__: 
Other [summary functions supported in Vega's aggregate transform](https://github.com/vega/vega/wiki/Data-Transforms#-aggregate) will be added. [#448](../../issues/448)]


### Scale

Vega-lite's `scale` object supports the following Vega scale properties:


- [Vega Common Scale Properties](https://github.com/vega/vega/wiki/Scales#common-scale-properties)__<sup>2</sup>__: `type`__<sup>1</sup>__ and `reverse`


- [Vega Quantitative Scale Properties](https://github.com/vega/vega/wiki/Scales#quantitative-scale-properties)__<sup>2</sup>__: `nice` and `zero`


See [Vega's documentation](https://github.com/vega/vega/wiki/Scales#common-scale-properties) for more information about these properties.  


Moreover, Vega-lite has the following additional scale properties:

| Property      | Type          | Description    |
| :------------ |:-------------:| :------------- |
| useRawDomain  | Boolean       | Use the raw data instead of summary data for scale domain (Only for aggregated field).  Note that this option does not work with sum or count aggregate as they could have a substantially larger scale range. |

__<sup>1</sup>__ __In Roadmap__: 
Other applicable Vega scale properties will be added. [#181](../../issues/181)


__<sup>2</sup>__
Vega-lite automatically determines scale's `type` based on the field's data type.  
By default, scales of nominal and ordinal fields are ordinal scales.  
Scales of time fields are time scales if time unit conversion is not applied. 
Scales of quantitative fields are linear scales by default, but users can specify `type` property to use other types of quantitative scale.



### Axis

Vega-lite's `axis` object supports the following [Vega axis properties](https://github.com/vega/vega/wiki/Axes#axis-properties)<sup>1</sup>:
`format`, `grid`, `layer`, `orient`, `ticks`, `title`<sup>2</sup>, and `titleOffset`<sup>3</sup>.
See [Vega documentation](https://github.com/vega/vega/wiki/Axes#axis-properties) for more information.  

Moreover, Vega-lite supports the following additional axis properties.

| Property        | Type          | Description    |
| :------------   |:-------------:| :------------- |
| maxLabelLength  | Integer       | Max length for axis labels. Longer labels are truncated. (25 by default.) |
| labelAngle      | Integer       | Angle by which to rotate labels. Set to 0 to force horizontal.   |
| titleMaxLength  | Integer       | Max length for axis title when the title is automatically generated from the field\'s description.  If the   |
| titleOffset     | Integer       | Offset between the axis title and the axis.  |


<sup>1</sup> __In Roadmap__: 
Other applicable Vega axis properties will be added. [#181](../../issues/181)

<sup>2</sup>
If unspecified, axis's `title` is generated from the field's name and transformation function applied e.g, "field_name", "SUM(field_name)", "BIN(field_name)", "YEAR(field_name)".

<sup>3</sup> 
If unspecified, `titleOffset` is automatically determined. 
__TODO: add detail about default behavior__ 

### Legends

_(Coming Soon)_

__In Roadmap__: 
Other applicable Vega legends properties will be added. [#181](../../issues/181)

For now please see [legends json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L265) 

## Config

_(Coming Soon)_ 
For now please see [config json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L573) 