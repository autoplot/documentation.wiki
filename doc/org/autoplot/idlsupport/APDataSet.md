# org.autoplot.idlsupport.APDataSetExtension to QDataSetBridge, which supports reading in data from Autoplot URIs.
APDataSet( )
1.4.1 clean up Das2Server source so that monitor is only called once.

***
<a name="loadDataSet"></a>
# loadDataSet
loadDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the dataset in one load.

### Parameters:
uri - the URI to load.

### Returns:
0 if everything went okay, non-zero if there was an error
### See Also:
<a href='QDataSetBridge.md#getException'>QDataSetBridge#getException()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=loadDataSet&unscoped_q=loadDataSet">[search for examples]</a>

loadDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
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
<a name="setDataSetURI"></a>
# setDataSetURI
setDataSetURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the data source URI.

### Parameters:
suri - the dataset URI, such as vap+dat:http://autoplot.org/data/autoplot.dat

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetURI&unscoped_q=setDataSetURI">[search for examples]</a>

***
<a name="setDataSetURL"></a>
# <del>setDataSetURL</del>
Deprecated: use setDataSetURI, which takes the same argument.
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

