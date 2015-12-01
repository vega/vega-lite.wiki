**Help us develop Vega-Lite and its applications!**

Interested in helping to improve Vega-Lite?
Here are some ways to contribute.

- Find a bug? Report it as [an issue](https://github.com/uwdata/vega-lite/issues).
Before submitting a bug report or feature request, check to make sure it hasn't already been submitted.
When filing a a new issue, please include sufficient details that others can reproduce the bug.

- Fix [bugs](https://github.com/uwdata/vega-lite/labels/bugs) and send a pull request!

- Help us extend Vega-Lite. There are a number of issues that we have labeled as [help-wanted issues](https://github.com/uwdata/vega-lite/issues?q=is%3Aopen+label%3A%22help-wanted%22) that could benefit from your help!
A number of [issues with “easy” labels](https://github.com/uwdata/vega-lite/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Ahelp-wanted+label%3Aeasy) are probably simple to begin with. 

- If you have time for a small, self-contained project or need an idea for a class project at school, we also list a number of self-contained project ideas below.

- If you have any questions, please feel free to post a question in our [discussion group]
(https://groups.google.com/forum/#!forum/vega-lite).

## Develop New Examples
Developing Vega-Lite examples is a great way to learn about Vega-Lite.  
It will also help other people to learn about Vega-Lite.  

Please see [our github issue for some ideas.](https://github.com/vega/vega-lite/issues/770)

## More types of Graphics
- [Box Plots #220](https://github.com/uwdata/vega-lite/issues/220)
- [Gantt Chart #686](https://github.com/vega/vega-lite/issues/686)
- Bullet Graph (Using Layering)
- Horizon Chart (Simple first with 2 or 3 layer) 
- Polar Coordinate ([#408](https://github.com/uwdata/vega-lite/issues/408))
- Tree Map
- Violin Plots
- Geographic Data and Map - [#74](https://github.com/uwdata/vega-lite/issues/74)
  - (Basic) extend Vega-Lite to support geographic coordinate (latitude and longitude) and geographic projection and support TopoJSON and GeoJSON for rendering map geometry.  
  - (Advance) Adding Zooming and Panning Interaction using vega2 could be very helpful.
  - Extend [DataLib](http://github.com/vega/datalib) for converting commonly used geographic information (such as Address, State, Country)
- Jittering [#396](https://github.com/vega/vega-lite/issues/396)

## Testing and Improving
- Testing and improving temporal data support
- Testing and improving text encoding

## Labeling Tooltips
- Implement Labeling
- It would be great to have a tooltip plug-in.  

## Advanced Topic

- Augment Vega-Lite with constraint-based layout for building dashboard
- Optimizing Layout and Aesthetics
  - See if we can apply dynamic Opacity Optimization (e.g. [for Scatter Plots](www.autodeskresearch.com/publications/overplotting
)) to vega-lite 
  - See if we can apply [Arc-length based aspect ratio optimization](www.justintalbot.com/2011/08/arc-length-based-aspect-ratio-selection/) to Vega-Lite

- [#33](https://github.com/uwdata/vega-lite/issues/33) — **Chart Nesting** -- currently row/column faceting generate children cells using cross operator.  Implementing nesting operator would produce more efficient layout.  (See [Tableau’s VizQL](http://www.tableausoftware.com/products/technology) and
[Wilkinson’s Grammar of Graphics](http://books.google.com/books/about/The_Grammar_of_Graphics.html?id=_kRX4LoFfGQC))

- Implement wrapped/table layout for small multiples ([#393](https://github.com/uwdata/vega-lite/issues/393))

<!--
## Interactions
- Leverage [vega2](https://github.com/uwdata/vega/tree/v2)’s interaction to include basic interactions including selecting data point legends (and highlights), brushing area (for points), brushing axis. (for bar?).
- Create data management toolkit for view coordination in vega-lite-based applications such as
[PoleStar](https://github.com/uwdata/polestar) and
[Voyager](https://github.com/uwdata/voyager)
-->

## Utility

- Add command line utility.  Simply add a node script that compiles vega-lite specs into vega specs and use vega’s command line to produce images. [#34](https://github.com/uwdata/vega-lite/issues/34)

## Extend Vega

Some features will require you to implement new transformation in vega first.

- For example, add more binning techniques such as [hexagonal binning](http://bl.ocks.org/mbostock/4248145).

## Help Improve Vega-Lite Applications

Vega-Lite grammar enables a number of applications including user interface tools ([PoleStar](https://github.com/uwdata/polestar) and [Voyager](https://github.com/uwdata/voyager)) and visualization recommender ([Compass](https://github.com/uwdata/compass)).  Look at their contribute pages if you are interested!

- [PoleStar: Contribute](https://github.com/uwdata/polestar/wiki/Contribute)
- [Voyager: Contribute](https://github.com/uwdata/voyager/wiki/Contribute)
- [Compass: Contribute](https://github.com/uwdata/compass/wiki/Contribute)