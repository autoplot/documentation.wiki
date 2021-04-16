# org.autoplot.netCDF.NetCdfVarDataSetwraps a netCDF variable (or HDF5 variable) to present it as a QDataSet.
***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/Variable.html">Variable</a> variable, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> constraint, <a href="https://docs.oracle.com/javase/9/docs/api/NetcdfDataset.html">NetcdfDataset</a> ncfile, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/netCDF/NetCdfVarDataSet.html">org.autoplot.netCDF.NetCdfVarDataSet</a>



### Parameters:
variable - a Variable
<br>constraint - a String
<br>ncfile - a NetcdfDataset
<br>mon - a ProgressMonitor

### Returns:
org.autoplot.netCDF.NetCdfVarDataSet


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="parseConstraint"></a>
# parseConstraint
parseConstraint( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> constraint, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> recCount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

returns [ start, stop, stride ] or [ start, -1, -1 ] for slice.  This is
 provided to reduce code and for uniform behavior.
 
 See CdfJavaDataSource, which is where this was copied from.

### Parameters:
constraint - a String
<br>recCount - the number of records for when negative indeces are used.

### Returns:
[ start, stop, stride ] or [ start, -1, -1 ] for slice.

<a href="https://github.com/autoplot/dev/search?q=parseConstraint&unscoped_q=parseConstraint">[search for examples]</a>

***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="slice"></a>
# slice
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
i - a int

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=slice&unscoped_q=slice">[search for examples]</a>

***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
start - a int
<br>end - a int

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> k ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> k, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
