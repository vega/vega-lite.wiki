Vega-lite provides a higher-level grammar for visual analysis, comparable to ggplot or Tableau, that generates complete Vega specifications.

Vega-lite specifications consist of simple mappings of variables in a data set to visual encoding channels such as position (x,y), size, color and shape. These mappings are then translated into full visualization specifications using the Vega visualization grammar. These resulting visualizations can then be exported or further modified to customize the display.

This documentation outlines the syntax of Vega-lite specification, and how to embed Vega-lite visualizations in your applications. 

## Vega-lite Specification 

A Vega-lite specification is a JSON object that describes a
single data source (`data`), a mark type (`marktype`), key-value
visual encodings of data variables (`encoding`), and data transformations including filters (`filter`) and aggregate functions. 
Vega-lite assumes a tabular data model: each data source is a set of records, where each record has values for the same set of variables.

In the current version, Vega-lite specification<sup>1</sup> is a JSON object that contains the following top-level properties: 

| Property             | Type          | Description    |
| :------------        |:-------------:| :------------- |
| [data](Data)         | Object        | An object describing data source |
| [filter](Filter)<sup>2</sup>    | Array         | Array of predicates for filtering data.|
| marktype<sup>3</sup>             | String        | The mark type.  Currently Vega-lite supports `bar`, `line`, `area`, `point`, and `text` (text table). |
| [encoding](Encoding)| Object        | key-value mapping between encoding channels and encoding object |
| Config   | Object        | Configuration object.  (__Documentation Coming Soon__ -- for now please see [config json schema in schema.js](https://github.com/uwdata/vega-lite/blob/master/src/schema/schema.js#L573)) |


<sup>1</sup>
Vega-lite is currently an alpha software.  The specification syntax is subject to change and will become more stable once we reach 1.0.  See our  [[Roadmap]] page for our development plan.  Sections that are likely to change are annotated with  __"Pending Revision"__ notes.

<sup>2</sup> __Pending Revision__:
The `filter` property also might become a part of `data` property.  

<sup>3</sup> __Pending Revision__:
The `marktype` property also might become a part of `encoding` property.  

## Using Vega-lite

__(Coming Soon!)__ 