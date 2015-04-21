Vegalite is a visualization grammar for visual analysis modeled after existing tools and grammars such as 
[Tableau’s VizQL](http://www.tableausoftware.com/products/technology), 
[Wilkinson’s Grammar of Graphics](http://books.google.com/books/about/The_Grammar_of_Graphics.html?id=_kRX4LoFfGQC)
and [Wickham’s ggplot2](http://ggplot2.org/)
, but built on top of [vega](http://vega.github.io).  

Vegalite specifications consist of a set of mappings between visual encoding channels and (potentially transformed) data variables. Like other high- level grammars, these specifications are incomplete, in the sense that they may omit details ranging from the type of scales used to visual elements such as fonts, line widths and so on. The Vegalite compiler uses a rule-based system to resolve these ambiguities and translate a Vegalite specification into a detailed specification in the lower-level Vega visualization grammar.

A Vegalite specification is a JSON object that describes a single data source (`data`), a mark type (`marktype`), key-value visual encodings of data variables (`enc`), and data transformations including filters (`filter`) and aggregate functions. Vegalite assumes a tabular data model: each data source is a set of records, where each record has values for the same set of variables.