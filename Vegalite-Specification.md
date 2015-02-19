Vegalite Specification is a javascript object with the following format.
```js
{
   marktype: __marktype__,
   enc: { 
     __encType__: __fieldDef__, // future: support [fieldDef, …] for x,y, row, col
     ...
   },
   filter: [__filter__, ...]
   cfg: __config__ // should this be splitted into marks (for marks properties and cfg)?
}
```

**marktype** = line, bar, …

**encType** = Visual Variable = `x`, `y`, `row`, `col`, `color`, `alpha`, `shape`, `detail`

## Field Definition (FieldDef)

**fieldDef** is a JSON with the following format

```js
{
  name: __fieldName__,
  type: __O/Q/T/G__,
  bin: __true__ // should become __bin_props__,
  aggr: __aggrType:sum/min/max/avg/…__,
  axis: __axis_props__,
  scale: __scale_props__,
  __special_props__
}
```
Common Field Properties

* **name** field name of the column (can be null for constant field)

Example:

If you want constant color, you do not have to specify name and type

```js
enc:{
  color: {color: …},
  … 
}
```

* **type** (of [level of measurement](https://en.wikipedia.org/wiki/Level_of_measurement)) ordinal, quantitative, time


## Axis Properties

//TODO

## Scale Properties

Supporting the following properties from [Vega Scale](https://github.com/trifacta/vega/wiki/Scales):

**type**, **reverse**, **zero**

//TO DISCUSS: domain, domainMin/Max, range, Ordinal Scale Properties ..?

* **includeZero**

//TODO

## Visualization Configs

### Config Specific for Bar Marks

- **barSize**
- **bandSize**

### Config Specific for Point / Square / Circle Marks

- **pointSize**
- **pointShape**
- **strokeWidth**

### Config Specific for Text Marks

- **textColor**
- **textAlign**
- **textBaseline**
- **textMargin**
- **font**
- **fontSize**
- **fontWeight**
- **fontStyle**

- **weight**
- **font**