# org.autoplot.cdf.TrFDataSethacked DDataSet implementation does transpose for column major files.
 rank 1,2,or 3 dataset backed by double array.  Note this is not
 simply a transpose of DDataSet, as the name implies.  The zeroth index is 
 the same, and the remaining index are reversed.
 
 Mutable datasets warning: No dataset should be mutable once it is accessible to the
 rest of the system.  This would require clients make defensive copies which would 
 seriously degrade performance.
***
<a name="version"></a>
# version



***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

append the second dataset onto this dataset.  Not thread safe!!!
 TODO: this really should return a new dataset.  Presumably this is to avoid copies, but currently it copies anyway!

### Parameters:
ds - a TrFDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

***
<a name="capability"></a>
# capability
capability( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clazz ) &rarr; Object

TODO: this is untested, but is left in to demonstrate how the capability
 method should be implemented.  Clients should use this instead of
 casting the class to the capability class.

### Parameters:
clazz - a java.lang.Class

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=capability&unscoped_q=capability">[search for examples]</a>

***
<a name="copy"></a>
# copy
copy( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

copies the dataset into a writeable dataset, and all of its depend datasets as well.
 An optimized copy is used when the argument is a DDataSet.

### Parameters:
ds - a QDataSet

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="copyElements"></a>
# copyElements
copyElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> srcpos, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a> dest, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> destpos, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy elements of src DDataSet into dest DDataSet, with System.arraycopy.
 src and dst must have the same geometry, except for dim 0.  Allows for
 aliasing when higher dimension element count matches.

### Parameters:
src - a TrFDataSet
<br>srcpos - a int
<br>dest - a TrFDataSet
<br>destpos - a int
<br>len - number of records to copy.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=copyElements&unscoped_q=copyElements">[search for examples]</a>

copyElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> srcpos, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a> dest, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> destpos, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> checkAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

Makes an array from array of dimension sizes.  The result will have
 rank qube.length().

### Parameters:
qube - array specifying the rank and size of each dimension

### Returns:
DDataSet

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="createRank1"></a>
# createRank1
createRank1( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>



### Parameters:
len0 - a int

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=createRank1&unscoped_q=createRank1">[search for examples]</a>

***
<a name="createRank2"></a>
# createRank2
createRank2( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>



### Parameters:
len0 - a int
<br>len1 - a int

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=createRank2&unscoped_q=createRank2">[search for examples]</a>

***
<a name="createRank3"></a>
# createRank3
createRank3( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>



### Parameters:
len0 - a int
<br>len1 - a int
<br>len2 - a int

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=createRank3&unscoped_q=createRank3">[search for examples]</a>

***
<a name="createRank4"></a>
# createRank4
createRank4( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>



### Parameters:
len0 - a int
<br>len1 - a int
<br>len2 - a int
<br>len3 - a int

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=createRank4&unscoped_q=createRank4">[search for examples]</a>

***
<a name="join"></a>
# <del>join</del>
Deprecated: use append instead.
***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="maybeCopy"></a>
# maybeCopy
maybeCopy( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

Copy the dataset to a DDataSet only if the dataset is not already a DDataSet.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=maybeCopy&unscoped_q=maybeCopy">[search for examples]</a>

***
<a name="putLength"></a>
# putLength
putLength( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Shorten the dataset by changing it's dim 0 length parameter.  The same backing array is used, 
 so the element that remain ill be the same.
 can only shorten!

### Parameters:
len - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putLength&unscoped_q=putLength">[search for examples]</a>

***
<a name="putProperty"></a>
# putProperty
putProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>value - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">[search for examples]</a>

***
<a name="putValue"></a>
# putValue
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
value - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putValue&unscoped_q=putValue">[search for examples]</a>

putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

trim operator copies the data into a new dataset.

### Parameters:
start - a int
<br>end - a int

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

***
<a name="value"></a>
# value
value(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="wrap"></a>
# wrap
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

Wraps an array from array of dimension sizes.  The result will have
 rank qube.length().

### Parameters:
data - array containing the data, with the last dimension contiguous in memory.
<br>qube - array specifying the rank and size of each dimension

### Returns:
DDataSet

<a href="https://github.com/autoplot/dev/search?q=wrap&unscoped_q=wrap">[search for examples]</a>

wrap( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nx, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ny ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a><br>
***
<a name="wrapRank2"></a>
# wrapRank2
wrapRank2( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

creates a DDataSet by wrapping an existing array, and aliasing it to rank2.
 Note the last index is packed closest in memory.

### Parameters:
back - a float[]
<br>n1 - the size of the second dimension.

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=wrapRank2&unscoped_q=wrapRank2">[search for examples]</a>

***
<a name="wrapRank3"></a>
# wrapRank3
wrapRank3( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/cdf/TrFDataSet.html">org.autoplot.cdf.TrFDataSet</a>

creates a DDataSet by wrapping an existing array, and aliasing it to rank2.
 Note the last index is packed closest in memory.  The first index length
 is calculated from the size of the array.

### Parameters:
back - a float[]
<br>n1 - the size of the second index.
<br>n2 - the size of the third index.

### Returns:
org.autoplot.cdf.TrFDataSet


<a href="https://github.com/autoplot/dev/search?q=wrapRank3&unscoped_q=wrapRank3">[search for examples]</a>

