# org.das2.qds.RecordIteratorMake any QDataSet into a table, then iterate over the records.  This
 was introduced to support the first Autoplot HAPI server, but will be
 useful elsewhere.
RecordIterator( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> src )
set up the iterator.  If the src is rank 1 with a DEPEND_0, then
 the two are bundled together.

***
<a name="TIME_STAMP"></a>
# TIME_STAMP



***
<a name="constrainDepend0"></a>
# constrainDepend0
constrainDepend0( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

limit the data returned such that only data within the datum range
 provided are returned.

### Parameters:
dr - a DatumRange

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

