# org.autoplot.html.AsciiTableStreamerGeneric class for converting a table of ASCII strings to QDataSet stream.
 This supports streaming sources by reporting QDataSet records as they arrive.
AsciiTableStreamer( )


***
<a name="addRecord"></a>
# addRecord
addRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> values ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
values - a java.util.List

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addRecord&unscoped_q=addRecord">[search for examples]</a>

***
<a name="hasHeader"></a>
# hasHeader
hasHeader(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the header has been set.

### Returns:
true if the header has been set.

<a href="https://github.com/autoplot/dev/search?q=hasHeader&unscoped_q=hasHeader">[search for examples]</a>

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
<a name="setHasNext"></a>
# setHasNext
setHasNext( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate that no more records will be added.  This can only be set to 
 false.

### Parameters:
t - this must be set to false.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHasNext&unscoped_q=setHasNext">[search for examples]</a>

