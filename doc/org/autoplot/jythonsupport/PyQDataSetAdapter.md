# org.autoplot.jythonsupport.PyQDataSetAdapterAdapt QDataSet results to PyQDataSet, which provides __getitem__
 and __setitem__.  (ds[0,0]=ds[0,0]+1)
PyQDataSetAdapter( )


***
<a name="adapt"></a>
# adapt
adapt( Object arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a Object

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=adapt&unscoped_q=adapt">[search for examples]</a>

***
<a name="adaptList"></a>
# adaptList
adaptList( <a href="https://docs.oracle.com/javase/9/docs/api/PyList.html">PyList</a> p ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

adapts list to QDataSet.  
 If this contains datums or rank 0 datasets with different units, then a bundle is returned.
 TODO: Consider: if element is a string, then enumeration units are used.

### Parameters:
p - a PyList

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=adaptList&unscoped_q=adaptList">[search for examples]</a>

adaptList( <a href="https://docs.oracle.com/javase/9/docs/api/PyList.html">PyList</a> p, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="adaptTuple"></a>
# adaptTuple
adaptTuple( <a href="https://docs.oracle.com/javase/9/docs/api/PyTuple.html">PyTuple</a> p ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
p - a PyTuple

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=adaptTuple&unscoped_q=adaptTuple">[search for examples]</a>

adaptTuple( <a href="https://docs.oracle.com/javase/9/docs/api/PyTuple.html">PyTuple</a> p, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="canAdapt"></a>
# canAdapt
canAdapt( Object arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
arg0 - a Object

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canAdapt&unscoped_q=canAdapt">[search for examples]</a>

