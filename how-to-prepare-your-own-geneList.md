geneList contains three features:
<ol>
<li>numeric vector: fold change or other type of numerical variable</li>
<li>named vector: every number has a name, the corresponding gene ID</li>
<li>sorted vector: number should be sorted in decreasing order</li>
</ol>

If you import your data from a <em>csv</em> file, the file should contains two columns, one for gene ID (no duplicated ID allowed) and another one for fold change.

```r
d = read.csv(your_csv_file)
## assume 1st column is ID
## 2nd column is FC

## feature 1: numeric vector
geneList = d[,2]
## feature 2: named vector
names(geneList) = as.character(d[,1])
## feature 3: decreasing order
geneList = sort(geneList, decreasing = TRUE)
```