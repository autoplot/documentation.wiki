# org.das2.dataset.DataSetUtil
DataSetUtil( )


***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds2, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> ct ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>

provides convenient method for appending datasets together.  The first
 dataset may be null, in which case the second is trivially returned.
 Presently a builder is used to create the new dataset, but in the future
 more efficient methods will be used.  If both ds1 and ds2 are null, then
 null is returned.

### Parameters:
ds1 - the first data set.  May be null.
<br>ds2 - the second data set.  This data set should be after ds1, and
    may be null.
<br>ct - the cache tag for the second dataset.  May be null, in which
    case guessCacheTag is used to identify the dataset cache tag.

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

append( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a><br>
***
<a name="closestColumn"></a>
# closestColumn
closestColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> table, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a DataSet
<br>datum - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=closestColumn&unscoped_q=closestColumn">[search for examples]</a>

closestColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
closestColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> table, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xdatum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> guessIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="getAllPlaneIds"></a>
# getAllPlaneIds
getAllPlaneIds( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns all planes, including the default plane "".  This is to take care of
 inconsistent behavior of the ds.getPlaneIds() implementations.

### Parameters:
ds - a DataSet

### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=getAllPlaneIds&unscoped_q=getAllPlaneIds">[search for examples]</a>

***
<a name="getNextColumn"></a>
# getNextColumn
getNextColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the first column that is after the given datum.  Note the
 if the datum identifies (==) an xtag, then the previous column is
 returned.

### Parameters:
ds - a DataSet
<br>datum - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getNextColumn&unscoped_q=getNextColumn">[search for examples]</a>

***
<a name="getPreviousColumn"></a>
# getPreviousColumn
getPreviousColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the first column that is before the given datum.  Note the
 if the datum identifies (==) an xtag, then the previous column is
 returned.

### Parameters:
ds - a DataSet
<br>datum - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getPreviousColumn&unscoped_q=getPreviousColumn">[search for examples]</a>

***
<a name="getWeightsDataSet"></a>
# getWeightsDataSet
getWeightsDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
ds - a DataSet

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=getWeightsDataSet&unscoped_q=getWeightsDataSet">[search for examples]</a>

***
<a name="getXTagArrayDouble"></a>
# getXTagArrayDouble
getXTagArrayDouble( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
vds - a DataSet
<br>units - a Units

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=getXTagArrayDouble&unscoped_q=getXTagArrayDouble">[search for examples]</a>

***
<a name="getXTags"></a>
# getXTags
getXTags( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
ds - a DataSet

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getXTags&unscoped_q=getXTags">[search for examples]</a>

***
<a name="guessCacheTag"></a>
# guessCacheTag
guessCacheTag( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a>



### Parameters:
ds - a DataSet

### Returns:
org.das2.datum.CacheTag


<a href="https://github.com/autoplot/dev/search?q=guessCacheTag&unscoped_q=guessCacheTag">[search for examples]</a>

***
<a name="guessSizeBytes"></a>
# guessSizeBytes
guessSizeBytes( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

Give an estimate of the size of the data set, or PROPERTY_SIZE_BYTES if available.
 Generally this would be used as a penalty against the dataset, and it's probably
 better to overestimate the dataset size.

### Parameters:
ds - a DataSet

### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=guessSizeBytes&unscoped_q=guessSizeBytes">[search for examples]</a>

***
<a name="guessXTagWidth"></a>
# guessXTagWidth
guessXTagWidth( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> table ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Provide a reasonable xTagWidth either by returning the specified xTagWidth property,
 or by statistically looking at the X tags.

### Parameters:
table - a DataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=guessXTagWidth&unscoped_q=guessXTagWidth">[search for examples]</a>

***
<a name="log10"></a>
# log10
log10( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/VectorDataSet.html">org.das2.dataset.VectorDataSet</a>



### Parameters:
ds - a VectorDataSet

### Returns:
org.das2.dataset.VectorDataSet


<a href="https://github.com/autoplot/dev/search?q=log10&unscoped_q=log10">[search for examples]</a>

***
<a name="xRange"></a>
# xRange
xRange( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

returns the xrange of the dataset.  This assumes that the xtags
 are monotonic.

### Parameters:
ds - a DataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>


<a href="https://github.com/autoplot/dev/search?q=xRange&unscoped_q=xRange">[search for examples]</a>

***
<a name="xTagBinarySearch"></a>
# xTagBinarySearch
xTagBinarySearch( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> low, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> high ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the index of a tag, or the  <tt>(-(<i>insertion point</i>) - 1)</tt>.  (See Arrays.binarySearch)

### Parameters:
ds - a DataSet
<br>datum - a Datum
<br>low - a int
<br>high - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=xTagBinarySearch&unscoped_q=xTagBinarySearch">[search for examples]</a>

***
<a name="yRange"></a>
# yRange
yRange( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Parameters:
ds - a DataSet

### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=yRange&unscoped_q=yRange">[search for examples]</a>

***
<a name="zRange"></a>
# zRange
zRange( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

guess a range that characterizes the data.  The DataSet property name
 DataSet.PROPERTY_Z_RANGE can be used by the dataset to explicitly 
 set this.

### Parameters:
ds - a DataSet

### Returns:
a DatumRange useful for setting axis range.

<a href="https://github.com/autoplot/dev/search?q=zRange&unscoped_q=zRange">[search for examples]</a>

