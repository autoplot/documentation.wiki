# org.autoplot.cdf.TrArrayDataSetecho ArrayDataSet, but [0,3,2,1] transpose
TrArrayDataSet( )


***
<a name="getComponentType"></a>
# getComponentType
getComponentType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a>



### Returns:
java.lang.Class


<a href="https://github.com/autoplot/dev/search?q=getComponentType&unscoped_q=getComponentType">[search for examples]</a>

***
<a name="jvmMemory"></a>
# jvmMemory
jvmMemory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=jvmMemory&unscoped_q=jvmMemory">[search for examples]</a>

***
<a name="wrap"></a>
# wrap
wrap( Object array, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> copy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrArrayDataSet.html">org.autoplot.cdf.TrArrayDataSet</a>

return the array as ArrayDataSet  The array must be a 1-D array and the
 dimensions of the result are provided in qube.

### Parameters:
array - 1-D array
<br>qube - dimensions of the dataset
<br>copy - copy the data so that original data is not modified with putValue

### Returns:
ArrayDataSet

<a href="https://github.com/autoplot/dev/search?q=wrap&unscoped_q=wrap">[search for examples]</a>

