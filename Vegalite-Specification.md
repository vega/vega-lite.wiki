Vegalite Encoding is a JSON file with the following format.
```
{
   marktype: __marktype__,
   enc: { 
     __encType__: __fieldDef__ // future we would support [fieldDef, …] for x,y, row, col too,
     ...
   },
   cfg: __config__
}
```

**marktype** = line, bar, …

**encType** = Visual Variable = `x`, `y`, `row`, `col`, `color`, `alpha`

## Field Definition (FieldDef)

**fieldDef** is a JSON with the following format

```
{
  name: __fieldName__,
  type: __O/Q/T/G__,
  bin: __true__ // should become __bin_props__,
  aggr: __aggrType:sum/min/max/…__,
  axis: __axis_props__,
  scale: __scale_props__
}
```

Terms we should be consistent about:
* **field** dsp, acc, ... (rather than column)
* **schema**
* **marktype** 
* **mark** x, y, col, alpha, ... (do not confuse with *marktype*)
* **aggregation function** sum, min, max, avg
* **binning** (not an aggregation function)
* **scale type** log, linear, ... -- see  [Vega Scale](https://github.com/trifacta/vega/wiki/Scales)
* **data type** int, long, string, ...
* **type** (of [level of measurement](https://en.wikipedia.org/wiki/Level_of_measurement)) ordinal, quantitative, time


