# org.autoplot.cefdatasource.DataSetOps
DataSetOps( )


***
<a name="collapse"></a>
# collapse
collapse( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

averages all the leaf-node data together to reduce rank by one.

### Parameters:
ds - rank 4 qube dataset.  (Future implementation will support lower ranks and non-qube datasets.)

### Returns:
DDataSet of rank 4-1.

<a href="https://github.com/autoplot/dev/search?q=collapse&unscoped_q=collapse">[search for examples]</a>

***
<a name="collapse2"></a>
# collapse2
collapse2( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

averages all the data from the third dimension together to reduce rank by one.

### Parameters:
ds - rank 4 dataset

### Returns:
DDataSet of rank 4-1.

<a href="https://github.com/autoplot/dev/search?q=collapse2&unscoped_q=collapse2">[search for examples]</a>

***
<a name="collapse3"></a>
# collapse3
collapse3( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

averages all the data from the third dimension together to reduce rank by one.

### Parameters:
ds - rank 3 dataset

### Returns:
DDataSet of rank 3-1.

<a href="https://github.com/autoplot/dev/search?q=collapse3&unscoped_q=collapse3">[search for examples]</a>

