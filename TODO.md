Welcome to the vegalite wiki!



# Known Limitations


- UI for Count (Number of Records)

- Missing support for faceting / small multiples
     - concat  –– x and y should be array
     - X,Y constant should be parameterized
     - cross/nest
          - how to differentiate
          - put them on row/col

- Missing support for stacked graphs
- Missing helpful transforms (filter, sort)
     - sort — apply sort transform first (and then use “index” to sort axis)
- Missing automatic sort to ensure correct line/area point sequence
- Missing support for layers of marks (should be easy to add!)
- Lots of config options (default sizing, alpha, etc) missing from UI
     [ ]default sizing

Future
- overflow mode when the cardinality is too high
- type inference or not?
- conversion type <—> bit (O=1, Q=2, T=4)
- dynamicly assign default property based on width/height

