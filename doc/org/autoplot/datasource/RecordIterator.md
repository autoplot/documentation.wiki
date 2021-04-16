# org.autoplot.datasource.RecordIteratorIntroduce class to hold code for iterating through any dataset.  
 This will detect the time series browse capability and streaming.
 So if the data source is already streaming, then this is trivial.  If
 not, then it will request chunks of data from the time series browse
 and handle them one chunk at a time.  And additional trim can be used,
 see constrainDepend0.
RecordIterator( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange )
create a new RecordIterator for the given URI and time range.

RecordIterator( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> allowStream )
create a new RecordIterator for the given URI and time range.

***
<a name="collect"></a>
# collect
collect( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Iterator.html">java.util.Iterator</a> qds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

do the opposite function, collect all the records and return a dataset.

### Parameters:
qds - a java.util.Iterator

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=collect&unscoped_q=collect">[search for examples]</a>

***
<a name="constrainDepend0"></a>
# constrainDepend0
constrainDepend0( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

limit the data returned such that only data within the datum range
 provided are returned.

### Parameters:
dr - the timerange.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=constrainDepend0&unscoped_q=constrainDepend0">[search for examples]</a>

***
<a name="hasNext"></a>
# hasNext
hasNext(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hasNext&unscoped_q=hasNext">[search for examples]</a>

***
<a name="next"></a>
# next
next(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=next&unscoped_q=next">[search for examples]</a>

***
<a name="remove"></a>
# remove
remove(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=remove&unscoped_q=remove">[search for examples]</a>

***
<a name="resortFields"></a>
# resortFields
resortFields( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sort ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

get a subset or rearrange the fields of each record.

### Parameters:
sort - a int[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resortFields&unscoped_q=resortFields">[search for examples]</a>

