# org.das2.dataset.DataSetRebinner
***
<a name="rebin"></a>
# rebin
rebin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

create a new QDataSet in a rank 2 table with x and y tags described by x and y.

### Parameters:
ds - The input dataset, either a rank 2 or rank 3 dataset.  Note this may include rank 1 dataset and rank 2 bundles at some point.
<br>x - describes the column labels.  (Note this may become a QDataSet at some point).
<br>y - describes the row labels.
<br>z - describes the Z space for the rebinning, in particular log.

### Returns:
a rank 2 QDataSet with the given rows and columns.

<a href="https://github.com/autoplot/dev/search?q=rebin&unscoped_q=rebin">[search for examples]</a>

