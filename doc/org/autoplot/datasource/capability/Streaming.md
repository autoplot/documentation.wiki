# org.autoplot.datasource.capability.Streamingallows the records to be read in as they are available.  Note
 when the Iterator hasNext method may block until more records are 
 available.
***
<a name="streamDataSet"></a>
# streamDataSet
streamDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Iterator.html">java.util.Iterator</a>

provide an iterator that will provide access to each slice of the data
 set.  It should be understood that each record returned should be
 join-able to the previous records.

### Parameters:
mon - the monitor.  assert monitor.finished()==(!result.hasNext())

### Returns:
a dataset iterator.

<a href="https://github.com/autoplot/dev/search?q=streamDataSet&unscoped_q=streamDataSet">[search for examples]</a>

