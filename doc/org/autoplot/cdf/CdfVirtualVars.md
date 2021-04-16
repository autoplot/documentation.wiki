# org.autoplot.cdf.CdfVirtualVarsImplementations of the CDF virtual variables seen in CDAWeb, but implemented in QDataSet.
 These should reflect a subset of those functions, with the IDL implementations at
 http://spdf.gsfc.nasa.gov/CDAWlib.html
 see ftp://cdaweb.gsfc.nasa.gov/pub/CDAWlib/unix/CDAWlib.tar.gz, routine read_myCDF.pro
CdfVirtualVars( )


***
<a name="convPos"></a>
# convPos
convPos( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> args, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> coordSys ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
args - a java.util.List
<br>coordSys - a String

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=convPos&unscoped_q=convPos">[search for examples]</a>

***
<a name="execute"></a>
# execute
execute( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> metadata, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> function, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> args, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Implementations of CDF virtual functions.  These are a subset of those in the CDAWeb library, plus a couple
 extra that they will presumably add to the library at some point.

### Parameters:
metadata - the metadata for the new result dataset, CDF semantics such as FILLVAL=-1e31
<br>function - the function name, which is case insensitive.  See code isSupported for list of function names.
<br>args - list of QDataSets that are the arguments to the function
<br>mon - monitor for the function

### Returns:
the computed variable.
### See Also:
<a href='#isSupported'>isSupported(java.lang.String)</a> <br>
<a href='https://spdf.gsfc.nasa.gov/istp_guide/vattributes.html'>https://spdf.gsfc.nasa.gov/istp_guide/vattributes.html</a> <br>

<a href="https://github.com/autoplot/dev/search?q=execute&unscoped_q=execute">[search for examples]</a>

***
<a name="isSupported"></a>
# isSupported
isSupported( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> function ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the function is supported.

### Parameters:
function - the function name, such as "compute_magnitude"

### Returns:
true if the function is supported.

<a href="https://github.com/autoplot/dev/search?q=isSupported&unscoped_q=isSupported">[search for examples]</a>

