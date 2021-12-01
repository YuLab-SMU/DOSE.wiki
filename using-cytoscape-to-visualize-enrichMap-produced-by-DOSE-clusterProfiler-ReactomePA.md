`enrichMap` is very useful to generate a meaningful graph of clusters of enriched pathways.

Although we can use `fixed=FALSE` parameter and then nodes and edges can be moved around, some user prefer using Cytoscape to further customize the graph. 

DOSE/clusterProfiler/ReactomePA support this feature indirectly.

User can use:
```r
info <- enrichMap(x)
```
to store related information in `info`, which is a `list` of two `data.frame`s: `edge_data` and `vertex_data` for edge and node information respectively.

User can then export the `info` to two `csv` files and import them into Cytoscape to play with.

**NOTE: The `enrichMap()` was removed from the `enrichplot` package. If you want to use it, you need to install [doseplot](https://github.com/GuangchuangYu/doseplot)**
