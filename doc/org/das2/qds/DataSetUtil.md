# org.das2.qds.DataSetUtilUtilities for QDataSet, such as conversions from various forms
 to QDataSet, and doing a units conversion.  
 
 TODO: DataSetUtil, DataSetOps, and org.virbo.dsops.Ops have become blurred 
 over the years.  These should either be combined or new mission statements 
 need to be created.
DataSetUtil( )


***
<a name="PROPERTY_TYPE_STRING"></a>
# PROPERTY_TYPE_STRING



***
<a name="PROPERTY_TYPE_NUMBER"></a>
# PROPERTY_TYPE_NUMBER



***
<a name="PROPERTY_TYPE_BOOLEAN"></a>
# PROPERTY_TYPE_BOOLEAN



***
<a name="PROPERTY_TYPE_MAP"></a>
# PROPERTY_TYPE_MAP



***
<a name="PROPERTY_TYPE_QDATASET"></a>
# PROPERTY_TYPE_QDATASET



***
<a name="PROPERTY_TYPE_CACHETAG"></a>
# PROPERTY_TYPE_CACHETAG



***
<a name="PROPERTY_TYPE_UNITS"></a>
# PROPERTY_TYPE_UNITS



***
<a name="addContext"></a>
# addContext
addContext( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> cds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

adds the rank 0 dataset (a Datum) to the dataset's properties, after all
 the other CONTEXT_&lt;i&gt; properties.

### Parameters:
ds - a MutablePropertyDataSet
<br>cds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addContext&unscoped_q=addContext">[search for examples]</a>

addContext( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> props, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> cds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addQube"></a>
# addQube
addQube( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add QUBE property to dataset, maybe verifying that it is a qube.  This is
 intended to reduce code that builds datasets, not to verify that a dataset
 is a qube.

### Parameters:
ds - the dataset

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addQube&unscoped_q=addQube">[search for examples]</a>

***
<a name="as2DArrayOfDoubles"></a>
# as2DArrayOfDoubles
as2DArrayOfDoubles( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

convert the QDataSet to an array.  Units and fill are ignored...

### Parameters:
d - the rank 2 dataset

### Returns:
2-D array of doubles

<a href="https://github.com/autoplot/dev/search?q=as2DArrayOfDoubles&unscoped_q=as2DArrayOfDoubles">[search for examples]</a>

***
<a name="asArrayOfDoubles"></a>
# asArrayOfDoubles
asArrayOfDoubles( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

convert the QDataSet to an array.  Units and fill are ignored...

### Parameters:
d - the rank 1 dataset.

### Returns:
an array of doubles

<a href="https://github.com/autoplot/dev/search?q=asArrayOfDoubles&unscoped_q=asArrayOfDoubles">[search for examples]</a>

***
<a name="asDataSet"></a>
# asDataSet
asDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> dv ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the rank 1 dataset equivalent to the DatumVector

### Parameters:
dv - a DatumVector

### Returns:
rank 1 QDataSet.

<a href="https://github.com/autoplot/dev/search?q=asDataSet&unscoped_q=asDataSet">[search for examples]</a>

asDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
asDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DRank0DataSet.html">org.das2.qds.DRank0DataSet</a><br>
asDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DRank0DataSet.html">org.das2.qds.DRank0DataSet</a><br>
asDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DRank0DataSet.html">org.das2.qds.DRank0DataSet</a><br>
asDataSet( Object arr ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
asDataSet( Object x, Object y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
asDataSet( Object x, Object y, Object z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="asDatum"></a>
# asDatum
asDatum( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
ds - a RankZeroDataSet

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=asDatum&unscoped_q=asDatum">[search for examples]</a>

asDatum( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
***
<a name="asDatumRange"></a>
# asDatumRange
asDatumRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sloppy ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the DatumRange equivalent of this 2-element, rank 1 bins dataset.

### Parameters:
ds - a rank 1, 2-element bins dataset.
<br>sloppy - true indicates we don't check BINS_0 property.

### Returns:
an equivalent DatumRange

<a href="https://github.com/autoplot/dev/search?q=asDatumRange&unscoped_q=asDatumRange">[search for examples]</a>

asDatumRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a><br>
***
<a name="asDatumVector"></a>
# asDatumVector
asDatumVector( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>

return DatumVector, which is a 1-d array of Datums.

### Parameters:
ds - a rank 1 QDataSet

### Returns:
a DatumVector

<a href="https://github.com/autoplot/dev/search?q=asDatumVector&unscoped_q=asDatumVector">[search for examples]</a>

***
<a name="bestFormatter"></a>
# bestFormatter
bestFormatter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> datums ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>

return a DatumFormatter that can accurately format all of the datums
 in the dataset.  The goal is to identify a formatter which is also 
 efficient, and doesn't waste an excess of digits.  This sort of code
 is often needed, and is also found in: <ul>
 <li>QStream--where ASCII mode needs efficient representation
 </ul>
 TODO: make one code for this.
 TODO: there also needs to be an optional external context ('2017-03-15') so that 'HH:mm' is a valid response.
 See sftp://jbf@jfaden.net/home/jbf/ct/autoplot/script/development/bestDataSetFormatter.jy

### Parameters:
datums - a rank 1 dataset, or if rank&gt;1, then return the formatter for a slice.

### Returns:
DatumFormatter for the dataset.

<a href="https://github.com/autoplot/dev/search?q=bestFormatter&unscoped_q=bestFormatter">[search for examples]</a>

***
<a name="binarySearch"></a>
# binarySearch
binarySearch( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> low, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> high ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

perform a binary search for key within ds, constraining the search to between low and high.

### Parameters:
ds - a rank 1 monotonic dataset.
<br>key - the value to find.
<br>low - a int
<br>high - a int

### Returns:
a positive index of the found value or -index-1 the insertion point.

<a href="https://github.com/autoplot/dev/search?q=binarySearch&unscoped_q=binarySearch">[search for examples]</a>

***
<a name="bundleNames"></a>
# bundleNames
bundleNames( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name for each column of the bundle.  This simply
 calls SemanticOps.getComponentNames.

### Parameters:
ds - dataset, presumably with BUNDLE_1 property.

### Returns:
array of names.

<a href="https://github.com/autoplot/dev/search?q=bundleNames&unscoped_q=bundleNames">[search for examples]</a>

***
<a name="bundleWeightsDataSet"></a>
# bundleWeightsDataSet
bundleWeightsDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

special weightsDataSet for when there is a bundle, and each
 component could have its own FILL_VALID and VALID_MAX.  Each component
 gets its own weights dataset in a JoinDataSet.

### Parameters:
ds - rank 2 bundle dataset

### Returns:
dataset with the same geometry but a weightsDataSet of each bundled dataset.

<a href="https://github.com/autoplot/dev/search?q=bundleWeightsDataSet&unscoped_q=bundleWeightsDataSet">[search for examples]</a>

***
<a name="canonizeFill"></a>
# canonizeFill
canonizeFill( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

Iterate through the dataset, changing all points outside of validmin,
 validmax and with zero weight to fill=-1e31.  VALID_MIN and VALID_MAX 
 properties are cleared, and FILL_VALUE is set to -1e31.
 If the dataset is writable, then the dataset is modified.

### Parameters:
ds - rank N QUBE dataset.

### Returns:
ds with same geometry as ds.

<a href="https://github.com/autoplot/dev/search?q=canonizeFill&unscoped_q=canonizeFill">[search for examples]</a>

***
<a name="checkListOfIndeces"></a>
# checkListOfIndeces
checkListOfIndeces( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> indices ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

verify that the indeces really are indeces, and a warning may be printed
 if the indeces don't appear to match the array by
 looking at the MAX_VALUE property of the indeces.

### Parameters:
ds - the dataset.
<br>indices - the indeces which refer to a subset of dataset.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkListOfIndeces&unscoped_q=checkListOfIndeces">[search for examples]</a>

***
<a name="checkQube"></a>
# checkQube
checkQube( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

check to see if a dataset really is a qube, even if there is a
 rank 2 dep1.  Note this ignores BUNDLE_1 property if there is a DEPEND_1.
 This was motivated by the fftPower routine, which returned a rank 2 DEPEND_1,
 but is typically constant, and RBSP/ECT datasets that often have rank 2 
 DEPEND_1s that are constant.  This
 will putProperty(QDataSet.QUBE,Boolean.TRUE) when the dataset really is
 a qube, or Boolean.FALSE if is clearly not a qube.

### Parameters:
ds - any dataset

### Returns:
true if the dataset really is a qube.

<a href="https://github.com/autoplot/dev/search?q=checkQube&unscoped_q=checkQube">[search for examples]</a>

***
<a name="closest"></a>
# closest
closest( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> guess ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the index of the closest value in ds to d, using guess as a starting point.  This
 implementation ignores guess, but wise clients will supply it as a parameter.

### Parameters:
ds - a rank 1, monotonic dataset.
<br>d - the value to find.
<br>guess - a guess at a close index, or -1 if no guess should be made.  In this case, a binary search is performed.

### Returns:
index of the closest.

<a href="https://github.com/autoplot/dev/search?q=closest&unscoped_q=closest">[search for examples]</a>

***
<a name="closestIndex"></a>
# closestIndex
closestIndex( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the index of the closest index in the data. 
 This supports rank 1 datasets, and rank 2 bins datasets where the bin is min,max.

### Parameters:
ds - tags dataset
<br>datum - the location to find

### Returns:
the index of the closest point.

<a href="https://github.com/autoplot/dev/search?q=closestIndex&unscoped_q=closestIndex">[search for examples]</a>

closestIndex( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="contextAsString"></a>
# contextAsString
contextAsString( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

provide the context as a string, for example to label a plot.  The dataset CONTEXT_i properties are inspected,
 each of which must be one of:<ul>
 <li>rank 0 dataset
 <li>rank 1 bins dataset
 <li>rank 1 bundle
 </ul>
 Here a comma is used as the delimiter.

### Parameters:
ds - the dataset containing context properties which are rank 0 datums or rank 1 datum ranges.

### Returns:
a string describing the context.

<a href="https://github.com/autoplot/dev/search?q=contextAsString&unscoped_q=contextAsString">[search for examples]</a>

contextAsString( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="convertTo"></a>
# convertTo
convertTo( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

convert the dataset to the given units.

### Parameters:
ds - the dataset
<br>u - new Units

### Returns:
equivalent dataset with the new units.

<a href="https://github.com/autoplot/dev/search?q=convertTo&unscoped_q=convertTo">[search for examples]</a>

***
<a name="copyDimensionProperties"></a>
# copyDimensionProperties
copyDimensionProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> source, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Copy over all the dimension properties, including:
       UNITS, FORMAT, SCALE_TYPE,
       TYPICAL_MIN, TYPICAL_MAX,
       VALID_MIN, VALID_MAX, FILL_VALUE,
       NAME, LABEL, TITLE,
       USER_PROPERTIES
 These are dimension properties, as opposed to structural
 see dimensionProperties() for a list of dimension properties.
 TODO: This DOES NOT support join datasets yet.

### Parameters:
source - a QDataSet
<br>dest - a MutablePropertyDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=copyDimensionProperties&unscoped_q=copyDimensionProperties">[search for examples]</a>

***
<a name="correlativeProperties"></a>
# correlativeProperties
correlativeProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

properties that go along with the zeroth index.  These are all QDataSets with dimensions compatible with the datasets.
 If you trim the dataset, then these must be trimmed as well.

### Returns:
the properties that go along with the zeroth index

<a href="https://github.com/autoplot/dev/search?q=correlativeProperties&unscoped_q=correlativeProperties">[search for examples]</a>

***
<a name="courserCadence"></a>
# courserCadence
courserCadence( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a> yTagWidth0, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a> yTagWidth1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a>

return the courser cadence of the two cadences.  Das2's AverageTableRebinner needs to get the coursest of all the ytags.

### Parameters:
yTagWidth0 - rank 0 dataset that is one cadence (e.g. 84 sec)
<br>yTagWidth1 - rank 0 dataset that is the second cadence (e.g. 70 sec)

### Returns:
the courser of the two cadences.  (e.g. 84 sec)

<a href="https://github.com/autoplot/dev/search?q=courserCadence&unscoped_q=courserCadence">[search for examples]</a>

***
<a name="dimensionProperties"></a>
# dimensionProperties
dimensionProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the list of properties that pertain to the dimension that dataset
 values exist.  These are the properties that survive through most operations.
 For example, if you flattened the dataset, what properties 
 would still exist?  If you shuffled the data?  These are not structural
 properties like DEPEND_0, BUNDLE_1, etc.
 Note that BUNDLE_1 will carry dimension properties as well.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String[].html">java.lang.String[]</a>


<a href="https://github.com/autoplot/dev/search?q=dimensionProperties&unscoped_q=dimensionProperties">[search for examples]</a>

***
<a name="firstValidPoint"></a>
# firstValidPoint
firstValidPoint( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns the first valid point found in a dataset, or null if
 no such point is found.

### Parameters:
ds - non-bundle dataset.

### Returns:
rank zero dataset containing the first valid point, or null.

<a href="https://github.com/autoplot/dev/search?q=firstValidPoint&unscoped_q=firstValidPoint">[search for examples]</a>

***
<a name="format"></a>
# format
format( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a human-readable string representing the dataset

### Parameters:
ds - the dataset to represent

### Returns:
a human-readable string

<a href="https://github.com/autoplot/dev/search?q=format&unscoped_q=format">[search for examples]</a>

format( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showContext ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="gcd"></a>
# gcd
gcd( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> limit ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the greatest common divisor, which is the unit for which 
 all elements in the dataset are integer multiples of the result.
 This works on continuous data, however, so limit is used to determine 
 the fuzz allowed.  TODO: this needs review and is not for production use.

### Parameters:
ds - any dataset
<br>d - rank 0 dataset, first factor for the dataset, error is used to detect non-zero significance.
<br>limit - rank 0 dataset, the resolution for which data is considered equal, and this
 limit should be greater than numerical precision.

### Returns:
the greatest common divisor.

<a href="https://github.com/autoplot/dev/search?q=gcd&unscoped_q=gcd">[search for examples]</a>

gcd( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> limit ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getCadenceWaveform"></a>
# getCadenceWaveform
getCadenceWaveform( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a>

return the cadence between measurements of a waveform dataset.  This is
 different than the cadence typically quoted, which is the cadence between
 waveform records.

### Parameters:
ds - a QDataSet

### Returns:
the cadence, possibly null.

<a href="https://github.com/autoplot/dev/search?q=getCadenceWaveform&unscoped_q=getCadenceWaveform">[search for examples]</a>

***
<a name="getDimensionProperties"></a>
# getDimensionProperties
getDimensionProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return just the properties attached to the dataset, like 
 UNITS and SCALE_TYPE, and not like DEPEND_x, etc.

### Parameters:
ds - the dataset
<br>def - default values or null.

### Returns:
a map of all the properties.
### See Also:
<a href='#dimensionProperties'>dimensionProperties()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getDimensionProperties&unscoped_q=getDimensionProperties">[search for examples]</a>

***
<a name="getNextIndex"></a>
# getNextIndex
getNextIndex( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the first column that is after the given datum.  Note the
 if the datum identifies (==) an xtag, then the previous column is
 returned.

### Parameters:
ds - the dataset
<br>datum - a datum in the same units of the dataset.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getNextIndex&unscoped_q=getNextIndex">[search for examples]</a>

***
<a name="getNextIndexStrict"></a>
# getNextIndexStrict
getNextIndexStrict( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Integer.html">java.lang.Integer</a>

Returns the index of the value which is greater than the
 value less of the datum.  Note for rank 2 bins, the first bin which
 has an beginning less than the datum.

### Parameters:
ds - rank 1 monotonic tags, or rank 2 bins.
<br>datum - a datum of the same or convertible units.

### Returns:
the index, or null (None).

<a href="https://github.com/autoplot/dev/search?q=getNextIndexStrict&unscoped_q=getNextIndexStrict">[search for examples]</a>

***
<a name="getNextInterval"></a>
# getNextInterval
getNextInterval( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the next interval (typically time) containing data, centered on data, with the
 roughly the same width.

### Parameters:
ds - the dataset
<br>dr0 - the current interval

### Returns:
the next interval

<a href="https://github.com/autoplot/dev/search?q=getNextInterval&unscoped_q=getNextInterval">[search for examples]</a>

***
<a name="getPreviousIndex"></a>
# getPreviousIndex
getPreviousIndex( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the first index that is before the given datum, or zero
 if no data is found before the datum.
 PARV!
 if the datum identifies (==) an xtag, then the previous column is
 returned.

### Parameters:
ds - the dataset
<br>datum - a datum in the same units of the dataset.

### Returns:
the index

<a href="https://github.com/autoplot/dev/search?q=getPreviousIndex&unscoped_q=getPreviousIndex">[search for examples]</a>

***
<a name="getPreviousIndexStrict"></a>
# getPreviousIndexStrict
getPreviousIndexStrict( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Integer.html">java.lang.Integer</a>

Returns the index of the value which is less than the
 value less of the datum.  Note for rank 2 bins, the first bin which
 has an end less than the datum.

### Parameters:
ds - rank 1 monotonic tags, or rank 2 bins.
<br>datum - a datum of the same or convertible units.

### Returns:
the index, or null (None).

<a href="https://github.com/autoplot/dev/search?q=getPreviousIndexStrict&unscoped_q=getPreviousIndexStrict">[search for examples]</a>

***
<a name="getPreviousInterval"></a>
# getPreviousInterval
getPreviousInterval( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the previous interval (typically time) containing data, centered on data, with the
 roughly the same width.

### Parameters:
ds - the dataset
<br>dr0 - the current interval

### Returns:
the previous interval

<a href="https://github.com/autoplot/dev/search?q=getPreviousInterval&unscoped_q=getPreviousInterval">[search for examples]</a>

***
<a name="getProperties"></a>
# getProperties
getProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> names, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return the properties listed, using the defaults if provided.
 See dimensionProperties(), globalProperties().

### Parameters:
ds - dataset source of the properties.
<br>names - array of names
<br>def - defaults, or null if no defaults are to be used.

### Returns:
map of the properties.

<a href="https://github.com/autoplot/dev/search?q=getProperties&unscoped_q=getProperties">[search for examples]</a>

getProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
getProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object deflt ) &rarr; Object



### Parameters:
ds - a QDataSet
<br>name - a String
<br>deflt - a Object

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getPropertyClass"></a>
# getPropertyClass
getPropertyClass( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a>

return the class for the property, to support Jython.

### Parameters:
name - the property name, e.g. QDataSet.TITLE

### Returns:
String.class
### See Also:
<a href='#getPropertyType'>getPropertyType(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getPropertyClass&unscoped_q=getPropertyClass">[search for examples]</a>

***
<a name="getPropertyType"></a>
# getPropertyType
getPropertyType( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the type of the property, as a string to support use in Jython:
 String,Number,Boolean,Map,QDataSet,CacheTag,Units

### Parameters:
name - the property name

### Returns:
the property type or null if the name is not recognized
### See Also:
<a href='#getPropertyClass'>getPropertyClass(java.lang.String)</a> <br>
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/QDataSet.md'>QDataSet</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getPropertyType&unscoped_q=getPropertyType">[search for examples]</a>

***
<a name="getStringValue"></a>
# getStringValue
getStringValue( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the value, which gets units from index i. from rank 1 bundle dataset.

### Parameters:
ds - the dataset providing units and format information.
<br>value - double value from the dataset
<br>i - the index of the value

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getStringValue&unscoped_q=getStringValue">[search for examples]</a>

getStringValue( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
getStringValue( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getUserProperty"></a>
# getUserProperty
getUserProperty( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object

return the "User" property, which allow for extensions of the data model that
 aren't used.  This returns the property "name" under the name USER_PROPERTIES,
 which must either be null or a Map&lt;String,Object&gt;.

### Parameters:
ds - The dataset containing the property.
<br>name - The name of the user property.

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=getUserProperty&unscoped_q=getUserProperty">[search for examples]</a>

***
<a name="globalProperties"></a>
# globalProperties
globalProperties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

properties that describe the dataset itself, rather than those of a dimension
 or structural properties.

### Returns:
the properties that describe the dataset itself

<a href="https://github.com/autoplot/dev/search?q=globalProperties&unscoped_q=globalProperties">[search for examples]</a>

***
<a name="guessCadence"></a>
# guessCadence
guessCadence( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the cadence for the given x tags.  The goal will be a rank 0
 dataset that describes the intervals, but this will also return a rank 1
 dataset when multiple cadences are found.  The yds values for each xds value can 
 also be set, specifying where the x values can be ignored because of fill.  When this
 is.
 TODO: this needs review.

### Parameters:
xds - the x tags, which may not contain fill values for non-null result.
<br>yds - the y values, which if non-null is only used for fill values.  This is only used if it is rank 1.

### Returns:
rank 0 or rank 1 dataset.

<a href="https://github.com/autoplot/dev/search?q=guessCadence&unscoped_q=guessCadence">[search for examples]</a>

guessCadence( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> zds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="guessCadenceNew"></a>
# guessCadenceNew
guessCadenceNew( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a>

returns a rank 0 dataset indicating the cadence of the dataset.  Using a
 dataset as the result allows the result to indicate SCALE_TYPE and UNITS.
 History:<ul>
    <li>2011-02-21: keep track of repeat values, allowing zero to be considered either mono increasing or mono decreasing
    <li>2011-02-21: deal with interleaved fill values, keeping track of last valid value.
 </ul>

### Parameters:
xds - the x tags, which may not contain fill values for non-null result.
<br>yds - the y values, which if non-null is only used for fill values.  This
   is only used if it is rank 1.

### Returns:
null or the cadence in a rank 0 dataset.  The following may be
    properties of the result:<ul>
    <li>SCALE_TYPE  may be "log"
    <li>UNITS       will be a ratiometric unit when the SCALE_TYPE is log, and
       will be the offset unit for interval units like Units.t2000.
    </ul>

<a href="https://github.com/autoplot/dev/search?q=guessCadenceNew&unscoped_q=guessCadenceNew">[search for examples]</a>

***
<a name="indexGenDataSet"></a>
# indexGenDataSet
indexGenDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

creates a dataset of integers 0,1,2,...,n-1.

### Parameters:
n - the bound

### Returns:
the dataset

<a href="https://github.com/autoplot/dev/search?q=indexGenDataSet&unscoped_q=indexGenDataSet">[search for examples]</a>

***
<a name="inferBins"></a>
# inferBins
inferBins( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

This is the one code to infer bin boundaries when only the 
 centers are available.  This uses centers of adjacent data, and
 extrapolates to get the edge boundaries to create an acceptable limit.
 When the data is log-spaced, the centers are done in the ratiometric
 space.  Small (&lt;1000 element) datasets will be sorted if necessary.

### Parameters:
yds - rank 1 dataset.

### Returns:
rank 2 bins dataset.

<a href="https://github.com/autoplot/dev/search?q=inferBins&unscoped_q=inferBins">[search for examples]</a>

***
<a name="inferBinsRank2"></a>
# inferBinsRank2
inferBinsRank2( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ydss ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

infer the bins for the rank 2 ytags.  This was first used with Juno
 high-rate data, where the ytags follow the FCE implied by the magnetic 
 field detector.

### Parameters:
ydss - rank 2 dataset[n,m]

### Returns:
two-element array of rank 2 datasets[n,m], where 0 is the min and 1 is the max.

<a href="https://github.com/autoplot/dev/search?q=inferBinsRank2&unscoped_q=inferBinsRank2">[search for examples]</a>

***
<a name="isConstant"></a>
# isConstant
isConstant( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if each record of DEPEND_0 is the same.  Rank 0 datasets
 are trivially constant.
 TODO: ds.slice(i) can be slow because equivalent does so much with the metadata.

### Parameters:
ds - any dataset

### Returns:
true if the dataset doesn't change with DEPEND_0 or is rank 0.

<a href="https://github.com/autoplot/dev/search?q=isConstant&unscoped_q=isConstant">[search for examples]</a>

isConstant( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="isDimensionProperty"></a>
# isDimensionProperty
isDimensionProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the property name is a valid dimension property
 like "UNITS" or "FORMAT".  See dimensionProperties().

### Parameters:
name - property name to test

### Returns:
true if the property is a dimension property.

<a href="https://github.com/autoplot/dev/search?q=isDimensionProperty&unscoped_q=isDimensionProperty">[search for examples]</a>

***
<a name="isInheritedProperty"></a>
# isInheritedProperty
isInheritedProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> prop ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the property is one that is global and is relevant throughout the
 dataset, such as a title or the units.
    property( "TITLE",0,0 ) often returns property("TITLE"), but
    property( "DEPEND_0",0,0 ) should never return property("DEPEND_0").
 This is false, for example, for DEPEND_1.

### Parameters:
prop - the property name.

### Returns:
true if the property is inherited

<a href="https://github.com/autoplot/dev/search?q=isInheritedProperty&unscoped_q=isInheritedProperty">[search for examples]</a>

***
<a name="isLogSpacing"></a>
# isLogSpacing
isLogSpacing( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the data appears to have log spacing.  The 
 data is assumed to be monotonically increasing or decreasing.

### Parameters:
ds - rank 1 dataset.

### Returns:
true if the data is roughly log spaced.

<a href="https://github.com/autoplot/dev/search?q=isLogSpacing&unscoped_q=isLogSpacing">[search for examples]</a>

***
<a name="isMonotonic"></a>
# isMonotonic
isMonotonic( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the dataset is monotonically increasing.
 If the dataset has the MONOTONIC property set to Boolean.TRUE, believe it.
 The data can contain repeated values. 
 An empty dataset is not monotonic.
 We now use a weights dataset to more thoroughly check for fill.
 The dataset may contain fill data, only the non-fill portions are considered.

### Parameters:
ds - the rank 1 dataset with physical units.

### Returns:
true when the dataset is monotonically increasing.
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/QDataSet.md#MONOTONIC'>QDataSet#MONOTONIC</a> <br>
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/ArrayDataSet.md#monotonicSubset'>org.das2.qds.ArrayDataSet#monotonicSubset(org.das2.qds.ArrayDataSet)</a> <br>
<a href='#isMonotonicAndIncreasing'>isMonotonicAndIncreasing(QDataSet)</a> <br>
<a href='Ops.md#ensureMonotonic'>Ops#ensureMonotonic</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isMonotonic&unscoped_q=isMonotonic">[search for examples]</a>

***
<a name="isMonotonicAndIncreasing"></a>
# isMonotonicAndIncreasing
isMonotonicAndIncreasing( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the dataset is monotonically increasing 
 and does not contain repeat values.
 An empty dataset is not monotonic.
 The dataset may contain fill data, only the non-fill portions are considered.

### Parameters:
ds - the rank 1 dataset with physical units.

### Returns:
true when the dataset is monotonically increasing.
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/QDataSet.md#MONOTONIC'>QDataSet#MONOTONIC</a> <br>
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/ArrayDataSet.md#monotonicSubset'>org.das2.qds.ArrayDataSet#monotonicSubset(org.das2.qds.ArrayDataSet)</a> <br>
<a href='#isMonotonic'>isMonotonic(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isMonotonicAndIncreasing&unscoped_q=isMonotonicAndIncreasing">[search for examples]</a>

***
<a name="isMonotonicAndIncreasingQuick"></a>
# isMonotonicAndIncreasingQuick
isMonotonicAndIncreasingQuick( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

quickly determine, with high accuracy, if data is monotonic.  This should
 be a constant-time operation, and be extremely unlikely to fail.

### Parameters:
ds - a QDataSet

### Returns:
true if the data does pass quick tests for monotonic increasing.
### See Also:
<a href='#isMonotonicAndIncreasing'>isMonotonicAndIncreasing(QDataSet)</a> <br>
<a href='QDataSet.md#MONOTONIC'>QDataSet#MONOTONIC</a> <br>
<a href='Ops.md#ensureMonotonicAndIncreasingWithFill'>Ops#ensureMonotonicAndIncreasingWithFill(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isMonotonicAndIncreasingQuick&unscoped_q=isMonotonicAndIncreasingQuick">[search for examples]</a>

***
<a name="isMonotonicQuick"></a>
# isMonotonicQuick
isMonotonicQuick( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

quickly determine, with high accuracy, if data is monotonic (repeated values
 allowed).  This should
 be a constant-time operation, and be extremely unlikely to fail.

### Parameters:
ds - a QDataSet

### Returns:
true if the data does pass quick tests for monotonic.
### See Also:
<a href='#isMonotonicAndIncreasing'>isMonotonicAndIncreasing(QDataSet)</a> <br>
<a href='QDataSet.md#MONOTONIC'>QDataSet#MONOTONIC</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isMonotonicQuick&unscoped_q=isMonotonicQuick">[search for examples]</a>

***
<a name="isQube"></a>
# isQube
isQube( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

test to see that the dataset is a qube.  
 TODO: this all needs review.

### Parameters:
ds - QDataSet of any rank.

### Returns:
true if the dataset is a qube.

<a href="https://github.com/autoplot/dev/search?q=isQube&unscoped_q=isQube">[search for examples]</a>

***
<a name="kmeansCadence"></a>
# kmeansCadence
kmeansCadence( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

use K-means algorithm to find N means in a rank 1 dataset.

### Parameters:
xds - dataset containing data from N normal distributions
<br>n - number of divisions.

### Returns:
dataset containing the index for each point.

<a href="https://github.com/autoplot/dev/search?q=kmeansCadence&unscoped_q=kmeansCadence">[search for examples]</a>

***
<a name="makeValid"></a>
# makeValid
makeValid( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

throw out DEPEND and PLANE to make dataset valid.

### Parameters:
ds - a MutablePropertyDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=makeValid&unscoped_q=makeValid">[search for examples]</a>

***
<a name="maybeCopyRenderType"></a>
# maybeCopyRenderType
maybeCopyRenderType( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> source, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy over the render type, if it is still appropriate.  This nasty bit of code was introduced
 to support LANL data, where high-rank data is preferably plotted as a spectrogram, but can be
 plotted as a stack of lineplots.

### Parameters:
source - a QDataSet
<br>dest - a MutablePropertyDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=maybeCopyRenderType&unscoped_q=maybeCopyRenderType">[search for examples]</a>

***
<a name="nLargest"></a>
# nLargest
nLargest( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> set, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the value of the nth biggest item.  This keeps n values in memory.

### Parameters:
set - rank 1 dataset containing comparable data.
<br>n - the number of items to find

### Returns:
the n largest elements, sorted.

<a href="https://github.com/autoplot/dev/search?q=nLargest&unscoped_q=nLargest">[search for examples]</a>

***
<a name="product"></a>
# product
product( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns 1 for zero-length qube, the product otherwise.

### Parameters:
qube - int array

### Returns:
the product of the elements of the array

<a href="https://github.com/autoplot/dev/search?q=product&unscoped_q=product">[search for examples]</a>

***
<a name="propertyNames"></a>
# propertyNames
propertyNames(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Return the names of non-structural properties of the dataset, like the UNITS and CADENCE.
 These are the dimensionProperties, plus others specific to the dataset, such as CADENCE and
 DELTA_PLUS.

### Returns:
the names of non-structural properties of the dataset, like the UNITS and CADENCE.

<a href="https://github.com/autoplot/dev/search?q=propertyNames&unscoped_q=propertyNames">[search for examples]</a>

***
<a name="putProperties"></a>
# putProperties
putProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy all properties into the dataset by iterating through the map.  Properties
 that are equal to null are not copied, since null is equivalent to the
 property not found.

### Parameters:
properties - the properties
<br>ds - the mutable property dataset, which is still mutable.

### Returns:
void (returns nothing)

### See Also:
<a href='#getProperties'>getProperties(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=putProperties&unscoped_q=putProperties">[search for examples]</a>

***
<a name="qubeDims"></a>
# qubeDims
qubeDims( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

provides a convenient way of indexing qubes, returning an int[] of 
 length ds.rank() containing each dimension's length,
 or null if the dataset is not a qube.

### Parameters:
ds - a QDataSet

### Returns:
int[] of length ds.rank() containing each dimension's length, or null if the dataset is not a qube.

<a href="https://github.com/autoplot/dev/search?q=qubeDims&unscoped_q=qubeDims">[search for examples]</a>

***
<a name="rangeOfMonotonic"></a>
# rangeOfMonotonic
rangeOfMonotonic( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the indeces of the min and max elements of the monotonic dataset.
 This uses DataSetUtil.isMonotonic() which would be slow if MONOTONIC is
 not set.

### Parameters:
ds - monotonic, rank 1 dataset.

### Returns:
the indeces [min,max] note max is inclusive.
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/ops/Ops.md#extent which returns the range containing any data.'>org.das2.qds.ops.Ops#extent which returns the range containing any data.</a> which returns the range containing any data.<br>
<a href='#isMonotonic'>isMonotonic(QDataSet)</a> which must be true<br>

<a href="https://github.com/autoplot/dev/search?q=rangeOfMonotonic&unscoped_q=rangeOfMonotonic">[search for examples]</a>

***
<a name="repeatingSignal"></a>
# repeatingSignal
repeatingSignal( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return 0 or the number of values after which the signal repeats.  For example,
 <code>
 ds= dataset([1,2,3,4,1,2,3,4,1,2,3,4,1,2,3,4,1,2])
 assert repeatingSignal(ds)==4
 </code>
 if the data contains fill, then it is also not repeating.

### Parameters:
yds - the rank 1 dataset.

### Returns:
the number of samples before a repeat, or 0 if the signal is not repeating.
### See Also:
<a href='#guessCadenceNew'>guessCadenceNew</a> <br>

<a href="https://github.com/autoplot/dev/search?q=repeatingSignal&unscoped_q=repeatingSignal">[search for examples]</a>

***
<a name="replicateDataSet"></a>
# replicateDataSet
replicateDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

creates a dataset with the given cadence, start and length.

### Parameters:
n - the number of elements
<br>value - the value for each element

### Returns:
the dataset

<a href="https://github.com/autoplot/dev/search?q=replicateDataSet&unscoped_q=replicateDataSet">[search for examples]</a>

***
<a name="samePopulation"></a>
# samePopulation
samePopulation( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the two datasets appear to be from the same population.

### Parameters:
ds1 - first dataset
<br>ds2 - second dataset

### Returns:
true if the two datasets appear to be from the same population

<a href="https://github.com/autoplot/dev/search?q=samePopulation&unscoped_q=samePopulation">[search for examples]</a>

***
<a name="sliceProperties"></a>
# sliceProperties
sliceProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return properties attached to the slice at index.  Note the slice
 implementations use this, and this only returns properties from
 dimensionProperties().
 
 http://autoplot.org//QDataSet#20150514
 
 Note this does not look at BUNDLE_1 properties.  TODO: consider this.

### Parameters:
ds - the dataset to slice.
<br>index - index to slice at.
<br>result - a map to insert the new properties, or null if a new one should be created.

### Returns:
a map of properties attached to the slice at index

<a href="https://github.com/autoplot/dev/search?q=sliceProperties&unscoped_q=sliceProperties">[search for examples]</a>

***
<a name="statsString"></a>
# statsString
statsString( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a human readable statistical representation of the dataset.  Currently
 this is the mean, stddev ad number of points.

### Parameters:
ds - the data

### Returns:
return a human readable statistical representation

<a href="https://github.com/autoplot/dev/search?q=statsString&unscoped_q=statsString">[search for examples]</a>

***
<a name="sum"></a>
# sum
sum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns 0 for zero-length qube, the sum otherwise.

### Parameters:
qube - int array

### Returns:
the sum of the elements of the array

<a href="https://github.com/autoplot/dev/search?q=sum&unscoped_q=sum">[search for examples]</a>

***
<a name="tagGenDataSet"></a>
# tagGenDataSet
tagGenDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> cadence ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

creates a dataset with the given cadence, start and length.
 This is danger code, because the CADENCE must be reset if the UNITS are reset.
 use tagGenDataSet( int n, final double start, final double cadence, Units units ) if
 units are going to be specified.

### Parameters:
n - the number of elements
<br>start - the value for the first element.
<br>cadence - the step size between elements

### Returns:
the dataset

<a href="https://github.com/autoplot/dev/search?q=tagGenDataSet&unscoped_q=tagGenDataSet">[search for examples]</a>

tagGenDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> cadence, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a><br>
***
<a name="toBundleDs"></a>
# toBundleDs
toBundleDs( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> labels ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

make a proper bundle ds from a simple bundle containing ordinal units
 This assumes that labels is a unique set of labels.
 See http://autoplot.org/QDataSet#DataSet_Properties under BUNDLE_1.
 See DataSetOps.unbundle

### Parameters:
labels - a QDataSet

### Returns:
a BundleDescriptor to be set as BUNDLE_i.  See BundleDataSet

<a href="https://github.com/autoplot/dev/search?q=toBundleDs&unscoped_q=toBundleDs">[search for examples]</a>

***
<a name="toSparkline"></a>
# toSparkline
toSparkline( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> extent, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> bar ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Make a unicode spark line http://www.ssec.wisc.edu/~tomw/java/unicode.html.
 This should be for human consumption, because future versions may include data
 reduction and doubling up characters.
 See commented code in MetadataPanel.histStr. (I knew I had done this before...)

### Parameters:
ds - the rank N (typically 1) dataset
<br>extent - None or the range, see Ops.extent(ds)
<br>bar - true indicates bars should be used instead of scatter

### Returns:
string that is a sparkline.

<a href="https://github.com/autoplot/dev/search?q=toSparkline&unscoped_q=toSparkline">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

provide a string representation of the dataset.  This is intended for
 human consumption, but does follow rules outlined in 
 http://autoplot.org//developer.datasetToString

### Parameters:
ds - any dataset.

### Returns:
a short, human-readable representation of the dataset.
### See Also:
<a href='#format'>format(QDataSet, boolean)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

toString( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="totalLength"></a>
# totalLength
totalLength( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the total number of values in the dataset.  For qubes this is the product
 of the dimension lengths, for other datasets we create a dataset of lengths
 and total all the elements.

### Parameters:
ds - a QDataSet

### Returns:
the number of values in the dataset.

<a href="https://github.com/autoplot/dev/search?q=totalLength&unscoped_q=totalLength">[search for examples]</a>

***
<a name="trimProperties"></a>
# trimProperties
trimProperties( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stop ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

help out implementations of the QDataSet.trim() command.  This does the dimension properties
 and geometric properties like DEPEND_0  and DELTA_PLUS.  This also
 checks for indexed properties, which are NAME__i.

### Parameters:
ds - the dataset with properties to trim.
<br>start - start index of trim operation
<br>stop - exclusive stop index of the trim operation.

### Returns:
the properties of ds, trimmed to the indices.

<a href="https://github.com/autoplot/dev/search?q=trimProperties&unscoped_q=trimProperties">[search for examples]</a>

***
<a name="validPoints"></a>
# validPoints
validPoints( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return just the valid points of the dataset.

### Parameters:
ds - a dataset rank &gt; 0.

### Returns:
the valid points of the dataset in a rank 1 dataset.

<a href="https://github.com/autoplot/dev/search?q=validPoints&unscoped_q=validPoints">[search for examples]</a>

***
<a name="validate"></a>
# validate
validate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> problems ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the dataset is valid, false otherwise.  If problems is
 non-null, then problems will be indicated here.

### Parameters:
ds - rank N dataset.
<br>problems - insert problem descriptions here, if null then ignore

### Returns:
true if the dataset is valid, false otherwise

<a href="https://github.com/autoplot/dev/search?q=validate&unscoped_q=validate">[search for examples]</a>

validate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> problems ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
validate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> zds, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> problems ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/RankZeroDataSet.html">org.das2.qds.RankZeroDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> tu ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

get the value of the rank 0 dataset in the specified units.
 For example, value( ds, Units.km )

### Parameters:
ds - a RankZeroDataSet
<br>tu - target units

### Returns:
the double in target units.

<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

***
<a name="weightsDataSet"></a>
# weightsDataSet
weightsDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Provide consistent valid logic to operators by providing a QDataSet
 with &gt;0.0 where the data is valid, and 0.0 where the data is invalid.
 VALID_MIN, VALID_MAX and FILL_VALUE properties are used.  
 
 Note, when FILL_VALUE is not specified, -1e31 is used.  This is to
 support legacy logic.
 
 For convenience, the property SUGGEST_FILL is set to the fill value used.

### Parameters:
ds - the dataset

### Returns:
a dataset with the same geometry with zero or positive weights.

<a href="https://github.com/autoplot/dev/search?q=weightsDataSet&unscoped_q=weightsDataSet">[search for examples]</a>

***
<a name="xTagBinarySearch"></a>
# xTagBinarySearch
xTagBinarySearch( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> low, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> high ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the index of a tag, or the  <tt>(-(<i>insertion point</i>) - 1)</tt>.  (See Arrays.binarySearch)

### Parameters:
ds - monotonically increasing data.
<br>datum - value we are looking for
<br>low - inclusive lower bound of the search
<br>high - inclusive upper bound of the search

### Returns:
the index of a tag, or the  <tt>(-(<i>insertion point</i>) - 1)</tt>

<a href="https://github.com/autoplot/dev/search?q=xTagBinarySearch&unscoped_q=xTagBinarySearch">[search for examples]</a>

