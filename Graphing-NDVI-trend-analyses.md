We have baked dynamic graphs of the NDVI break detection algorithms into the core release of `forma-clj`.  (*Sing a song of sixpence.*) To view the graphs, simply use and enter the `forma.presentation` namespace:

```clojure
(use 'forma.presentation)
(in-ns 'forma.presentation)
``` 

The graphs are compiled into a single wrapper function, called `presentation-view` which accepts keyword arguments to call a particular graph.  For example,

```clojure
(presentation-view :hp-filter)
```
![](https://dl.dropbox.com/u/5365589/hp.png)
![](https://dl.dropbox.com/u/5365589/slider.png)

The other acceptable arguments are:

1. `:hp-filter` NDVI timeseries with slider to control temporal smoothing parameter in the HP-filter.

2. `:deseas` Deseasonalized NDVI timeseries with slider to control temporal smoothing parameter in the HP-filter.

3. `:harmonic-plot` NDVI timeseries with slider to control temporal smoothing parameter in the HP-filter, with the target series for the HP-filter being the NDVI, deseasonalized by harmonic decomposition.

4 `:break-plot` NDVI timeseries with break detection overlay, along with three sliders that control three parameters: p-value, window length, and HP-filter parameter.
