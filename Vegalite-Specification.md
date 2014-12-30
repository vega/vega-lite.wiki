Vegalite Encoding is a JSON file with the following format.
```js
{
   marktype: __marktype__,
   enc: { 
     __encType__: __fieldDef__, // future: support [fieldDef, …] for x,y, row, col
     ...
   },
   cfg: __config__
}
```

**marktype** = line, bar, …

**encType** = Visual Variable = `x`, `y`, `row`, `col`, `color`, `alpha`

## Field Definition (FieldDef)

**fieldDef** is a JSON with the following format

```js
{
  name: __fieldName__,
  type: __O/Q/T/G__,
  bin: __true__ // should become __bin_props__,
  aggr: __aggrType:sum/min/max/avg/…__,
  axis: __axis_props__,
  scale: __scale_props__
}
```

* **type** (of [level of measurement](https://en.wikipedia.org/wiki/Level_of_measurement)) ordinal, quantitative, time

## Axis Properties

//TODO

## Scale Properties

* **type** log, linear, ... -- see  [Vega Scale](https://github.com/trifacta/vega/wiki/Scales)

//TODO

## Visualization Configs

- **weight**
- **font**

