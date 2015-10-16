## 0.8 Migrating to Vega 2 (Producing Working Vega 2 Spec)

- Migrate to Vega 2 [#459](../issues/459)
- Formula Transform/Calculated Field [#451](../issues/451)

## 0.9 Syntax Revision & Freeze

- Revise syntax to be consistent with Vega and Datalib [#480](../issues/480)
- Other revisions so we can freeze majority of 1.0 syntax (with some look-ahead toward post 1.0 features) – [See issues in milestone 0.9](https://github.com/vega/vega-lite/issues?q=is%3Aopen+is%3Aissue+milestone%3A%220.9+Syntax+Revision+%26+Freeze%22)

- Add test for comparing Vega output.  [#437](../issues/437)

## 0.10 Optimizing Vega Output

- Eliminate Stats [#648](../issues/648)
- Make Stats Optional Input for the compile function [#465](../issues/465)
- Make Data Type Specification Optional [#512](/vega/vega-lite/issues/512) and Revise Data Type specification
- Eliminate Constant Value produced in the layout [#618](../issues/618)
  - Eliminate fixed domain value for binned field [#614](../issues/614)

## 1.0 

- Better Bin Scale/Axis [#354](../issues/354)
- Handling Null Values 
- Dealing with Empty Groups (in facet [#523](../issues/523), in area [#307](../issues/307))
- Layering [#585](../issues/585) (Or 1.1?)
- Support all applicable Vega scale, legend, and axis properties [#181](../issues/181)
- Eliminate fractional widths [#37](../issues/37)

- Migrating editor to vega-editor [#487](../issues/487)
- Quick Start Guides [#548](../issues/548) & Complete Documentation

- ~~Post-aggregation Filtering [#117](/vega/vega-lite/issues/117)~~

## Post 1.0 Major Features

### Composition
- Nesting
- Juxtaposing

### Interactions