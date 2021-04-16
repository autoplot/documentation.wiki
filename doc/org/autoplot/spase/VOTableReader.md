# org.autoplot.spase.VOTableReaderConvert VOTable into QDataSet.  This will return a bundle of parameters.
VOTableReader( )


***
<a name="getDataSet"></a>
# getDataSet
getDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Get the dataset.  If no records were read, then a zero-length dataset is
 returned.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="readHeader"></a>
# readHeader
readHeader( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return just the header for the data.  This is just the BUNDLE_1 property of the dataset 
 that would have been read for the readTable command.

### Parameters:
s - String reference to a local file.
<br>monitor - progress monitor for the read.

### Returns:
the header.  For example h.property( QDataSet.LABEL, 1 )

<a href="https://github.com/autoplot/dev/search?q=readHeader&unscoped_q=readHeader">[search for examples]</a>

***
<a name="readTable"></a>
# readTable
readTable( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read the table from the stream s.

### Parameters:
s - String reference to a local file.
<br>monitor - progress monitor will provide line number updates.

### Returns:
the bundle dataset loaded.

<a href="https://github.com/autoplot/dev/search?q=readTable&unscoped_q=readTable">[search for examples]</a>

readTable( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
