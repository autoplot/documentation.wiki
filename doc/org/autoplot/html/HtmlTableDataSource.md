# org.autoplot.html.HtmlTableDataSourceData source for extracting data from HTML tables.  This has been used
 for looking at real estate sales and weather history.
HtmlTableDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="PARAM_COLUMN"></a>
# PARAM_COLUMN

the parameter name (not label) to plot

***
<a name="PARAM_TABLE"></a>
# PARAM_TABLE



***
<a name="PARAM_UNITS"></a>
# PARAM_UNITS



***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getTable"></a>
# getTable
getTable( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read the table from the file.

### Parameters:
mon - a ProgressMonitor

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getTable&unscoped_q=getTable">[search for examples]</a>

***
<a name="getTables"></a>
# getTables
getTables(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return a list of the tables, with column and human readable description after.

### Returns:
a list of the tables, with column and human readable description after.

<a href="https://github.com/autoplot/dev/search?q=getTables&unscoped_q=getTables">[search for examples]</a>

