# org.das2.qds.DDataSetrank 0,1,2,3 or 4 dataset backed by double array (8 byte real numbers).
***
<a name="version"></a>
# version



***
<a name="accumValue"></a>
# <del>accumValue</del>
Deprecated: use addValue
accumValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addValue"></a>
# addValue
addValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add this value to the current value.

### Parameters:
i0 - the index
<br>value - the value, which is cast to this internal type.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addValue&unscoped_q=addValue">[search for examples]</a>

addValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
addValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addValues"></a>
# addValues
addValues( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> wds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add all valid values of ds to this dataset.
 This does not reconcile rank, see CoerceUtil.

### Parameters:
ds - a QDataSet
<br>wds - a QDataSet

### Returns:
void (returns nothing)

### See Also:
<a href='CoerceUtil.md#coerce'>CoerceUtil#coerce(QDataSet, QDataSet, boolean, QDataSet[])</a> <br>

<a href="https://github.com/autoplot/dev/search?q=addValues&unscoped_q=addValues">[search for examples]</a>

***
<a name="capability"></a>
# capability
capability( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clazz ) &rarr; Object

TODO: this is untested, but is left in to demonstrate how the capability
 method should be implemented.  Clients should use this instead of
 casting the class to the capability class.

### Parameters:
clazz - the class, such as WritableDataSet.class

### Returns:
null or the capability if exists, such as WritableDataSet

<a href="https://github.com/autoplot/dev/search?q=capability&unscoped_q=capability">[search for examples]</a>

***
<a name="copyElements"></a>
# copyElements
copyElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> srcpos, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a> dest, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> destpos, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nrec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy elements of src DDataSet into dest DDataSet, with System.arraycopy.
 src and dst must have the same geometry, except for dim 0.  Allows for
 aliasing when higher dimension element count matches.

### Parameters:
src - source dataset
<br>srcpos - source dataset first dimension index.
<br>dest - destination dataset
<br>destpos - destination dataset first dimension index.
<br>nrec - number of records to copy.  Note this is different than the other copyElements!

### Returns:
void (returns nothing)

### See Also:
<a href='#copyElements'>copyElements(org.das2.qds.DDataSet, int, org.das2.qds.DDataSet, int, int, boolean)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=copyElements&unscoped_q=copyElements">[search for examples]</a>

copyElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> srcpos, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a> dest, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> destpos, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> checkAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

Makes an array from array of dimension sizes.  The result will have
 rank qube.length().

### Parameters:
qube - array specifying the rank and size of each dimension

### Returns:
the array as a QDataSet

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="createRank0"></a>
# createRank0
createRank0(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

create a rank 1 dataset backed by array of doubles.

### Returns:
rank 0 dataset backed by double.

<a href="https://github.com/autoplot/dev/search?q=createRank0&unscoped_q=createRank0">[search for examples]</a>

***
<a name="createRank1"></a>
# createRank1
createRank1( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

create a rank 1 dataset backed by array of doubles.

### Parameters:
len0 - length of the dimension

### Returns:
rank 1 qube dataset of backed by array of doubles.

<a href="https://github.com/autoplot/dev/search?q=createRank1&unscoped_q=createRank1">[search for examples]</a>

***
<a name="createRank1Bins"></a>
# createRank1Bins
createRank1Bins( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

convenient method for creating DatumRanges bins datasets.

### Parameters:
min - the minumum value
<br>max - the maximum value
<br>u - the ratiometric or time location units

### Returns:
the rank1 bins dataset

<a href="https://github.com/autoplot/dev/search?q=createRank1Bins&unscoped_q=createRank1Bins">[search for examples]</a>

***
<a name="createRank2"></a>
# createRank2
createRank2( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

create a rank 2 qube dataset backed by array of doubles.

### Parameters:
len0 - length of the dimension
<br>len1 - length of the dimension

### Returns:
rank 2 qube dataset of backed by array of doubles.

<a href="https://github.com/autoplot/dev/search?q=createRank2&unscoped_q=createRank2">[search for examples]</a>

***
<a name="createRank3"></a>
# createRank3
createRank3( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

create a rank 3 qube dataset backed by array of doubles.

### Parameters:
len0 - length of the dimension
<br>len1 - length of the dimension
<br>len2 - length of the dimension

### Returns:
rank 3 qube dataset of backed by array of doubles.

<a href="https://github.com/autoplot/dev/search?q=createRank3&unscoped_q=createRank3">[search for examples]</a>

***
<a name="createRank4"></a>
# createRank4
createRank4( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

create a rank 4 qube dataset backed by array of doubles.

### Parameters:
len0 - length of the dimension
<br>len1 - length of the dimension
<br>len2 - length of the dimension
<br>len3 - length of the dimension

### Returns:
rank 4 qube dataset of backed by array of doubles.

<a href="https://github.com/autoplot/dev/search?q=createRank4&unscoped_q=createRank4">[search for examples]</a>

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
<a name="slice"></a>
# slice
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

the slice operator is better implemented here.  Presently, we
 use System.arraycopy to copy out the data, but this could be
 re-implemented along with an offset parameter so the original data
 can be used to back the data.

### Parameters:
i - the index

### Returns:
a rank N-1 slice of the data.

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
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

Wraps an array from array of dimension sizes.  The result will have
 rank qube.length().  For rank 0, data is 1-element array.

### Parameters:
data - array containing the data, with the last dimension contiguous in memory.
<br>qube - array specifying the rank and size of each dimension

### Returns:
the array as a QDataSet

<a href="https://github.com/autoplot/dev/search?q=wrap&unscoped_q=wrap">[search for examples]</a>

wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nx, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ny ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a><br>
wrap( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xx, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> xunits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a><br>
***
<a name="wrapRank2"></a>
# wrapRank2
wrapRank2( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

creates a DDataSet by wrapping an existing array, and aliasing it to rank2.
 Note the last index is packed closest in memory.

### Parameters:
back - a double[]
<br>n1 - the size of the second dimension.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=wrapRank2&unscoped_q=wrapRank2">[search for examples]</a>

***
<a name="wrapRank3"></a>
# wrapRank3
wrapRank3( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> back, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>

creates a DDataSet by wrapping an existing array, and aliasing it to rank2.
 Note the last index is packed closest in memory.  The first index length
 is calculated from the size of the array.

### Parameters:
back - a double[]
<br>n1 - the size of the second index.
<br>n2 - the size of the third index.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=wrapRank3&unscoped_q=wrapRank3">[search for examples]</a>

