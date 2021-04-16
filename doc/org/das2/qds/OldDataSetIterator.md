# org.das2.qds.OldDataSetIteratorIterator that provides access to each dataset point, hiding rank when
 when it is not needed.
 
 TODO: Rank2 and Rank3 have problems with zero length indeces.
***
<a name="create"></a>
# create
create( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/OldDataSetIterator.html">org.das2.qds.OldDataSetIterator</a>



### Parameters:
ds - a QDataSet

### Returns:
org.das2.qds.OldDataSetIterator


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="getIndex"></a>
# getIndex
getIndex( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> idim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the idimth index0 that the cursor is pointing at, after 
 the next() was called.

### Parameters:
idim - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getIndex&unscoped_q=getIndex">[search for examples]</a>

***
<a name="hasNext"></a>
# hasNext
hasNext(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if more data is available.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hasNext&unscoped_q=hasNext">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="next"></a>
# next
next(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the next point.

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=next&unscoped_q=next">[search for examples]</a>

***
<a name="putValue"></a>
# putValue
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/OldDataSetIterator.html">org.das2.qds.OldDataSetIterator</a> it, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ds - a WritableDataSet
<br>it - a OldDataSetIterator
<br>v - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putValue&unscoped_q=putValue">[search for examples]</a>

