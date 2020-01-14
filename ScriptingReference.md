***
<a name="abs-org.das2.qds.QDataSet-"></a>
# abs
abs( QDataSet ds1 ) &rarr; QDataSet

element-wise abs.  For vectors, this returns the length of each element.
 Note Jython conflict needs to be resolved.  Note the result of this
 will have dimensionless units, and see magnitude for the more abstract
 operator.  
 For ratio-type units (Stevens) like "kms", the unit is preserved.

### Parameters:
ds1 - the dataset

### Returns:
dataset with the same geometry

### See Also:
<a href='Ops#magnitude(org.das2.qds.QDataSet)'>Ops#magnitude(org.das2.qds.QDataSet)</a> magnitude(ds), which preserves the sign.<br>

***
<a name="abs-java.lang.Object-"></a>
# abs
abs( java.lang.Object ds1 ) &rarr; QDataSet

promote the list, double, array etc to QDataSet before taking abs.

### Parameters:
ds1 - list, double, array, etc

### Returns:
the abs in a QDataSet


***
<a name="accum-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# accum
accum( QDataSet accumDs, QDataSet ds ) &rarr; QDataSet

return an array that is the running sum of each element in the array,
 starting with the value accum.
 Result[i]= accum + total( ds[0:i+1] )

### Parameters:
accumDs - the initial value of the running sum.  Last value of Rank 0 or Rank 1 dataset is used, or may be null.
<br>ds - each element is added to the running sum

### Returns:
the running of each element in the array.

### See Also:
<a href='#diff(org.das2.qds.QDataSet)'>#diff(org.das2.qds.QDataSet)</a> <br>

***
<a name="accum-java.lang.Object-java.lang.Object-"></a>
# accum
accum( java.lang.Object accumDs, java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="accum-org.das2.qds.QDataSet-"></a>
# accum
accum( QDataSet ds ) &rarr; QDataSet

return an array that is the running sum of each element in the array,
 starting with the value accum.
 Result[i]= total( ds[0:i+1] )

### Parameters:
ds - each element is added to the running sum

### Returns:
the running of each element in the array.

### See Also:
<a href='#diff(org.das2.qds.QDataSet)'>#diff(org.das2.qds.QDataSet)</a> <br>

***
<a name="accum-java.lang.Object-"></a>
# accum
accum( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="acos-org.das2.qds.QDataSet-"></a>
# acos
acos( QDataSet ds ) &rarr; QDataSet

element-wise arccos.

### Parameters:
ds - 

### Returns:
QDataSet


***
<a name="acos-java.lang.Object-"></a>
# acos
acos( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="add-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# add
add( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

add the two datasets which have the compatible geometry and units.  For example,
<blockquote><pre>{@code
ds1=timegen('2014-10-15T07:23','60s',300)
ds2=dataset('30s')
print add(ds1,ds2)
}</pre></blockquote>
 The units handling is quite simple, and this will soon change.
 Note that the Jython operator + is overloaded to this method.

### Parameters:
ds1 - a rank N dataset
<br>ds2 - a rank M dataset with compatible geometry

### Returns:
the element-wise sum of the two datasets.

### See Also:
<a href='#addGen(org.das2.qds.QDataSet, org.das2.qds.QDataSet, java.util.Map)'>#addGen(org.das2.qds.QDataSet, org.das2.qds.QDataSet, java.util.Map)</a> addGen, which shows how units are resolved.<br>

***
<a name="add-java.lang.Object-java.lang.Object-"></a>
# add
add( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet

add the two datasets which have the compatible geometry and units.

### Parameters:
ds1 - QDataSet, array, string, scalar argument
<br>ds2 - QDataSet, array, string, scalar argument with compatible geometry.

### Returns:
the element-wise sum of the two datasets.

### See Also:
<a href='#dataset(java.lang.Object)'>#dataset(java.lang.Object)</a> <br>

***
<a name="and-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# and
and( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise logical and function.  non-zero is true, zero is false.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### See Also:
<a href='#bitwiseAnd(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#bitwiseAnd(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="and-java.lang.Object-java.lang.Object-"></a>
# and
and( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="append-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# append
append( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

append two datasets that are QUBEs.  DEPEND_0 and other metadata is
 handled as well.  So for example: 
<blockquote><pre>
ds1= findgen(10)
ds2= findgen(12)
print append(ds1,ds2)  ; dataSet[22] (dimensionless)
</pre></blockquote>     
 If both datasets are ArrayDataSets and of the same component type, then
 the result will have this type as well.  Otherwise DDataSet is returned.

### Parameters:
ds1 - null or rank N dataset
<br>ds2 - rank N dataset with compatible geometry.

### Returns:
QDataSet


***
<a name="appendEvents-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# appendEvents
appendEvents( QDataSet ev1, QDataSet ev2 ) &rarr; QDataSet

provide explicit method for appending two events scheme datasets.  This will probably be 
 deprecated, and this was added at 17:30 for a particular need.

### Parameters:
ev1 - 
<br>ev2 - 

### Returns:
QDataSet


***
<a name="applyBinaryOp-org.das2.qds.QDataSet-org.das2.qds.QDataSet-Ops.BinaryOp-"></a>
# applyBinaryOp
applyBinaryOp( QDataSet ds1, QDataSet ds2, org.das2.qds.ops.Ops.BinaryOp op ) &rarr; MutablePropertyDataSet

apply the binary operator element-for-element of the two datasets, minding
 dataset geometry, fill values, etc.  The two datasets are coerced to
 compatible geometry, if possible (e.g.Temperature[Time]+2deg), using 
 CoerceUtil.coerce.  Structural metadata such as DEPEND_0 are preserved 
 where this is reasonable, and dimensional metadata such as UNITS are
 dropped.

### Parameters:
ds1 - the first argument
<br>ds2 - the second argument
<br>op - binary operation for each pair of elements

### Returns:
the result with the same geometry as the pair.


***
<a name="applyBinaryOp-java.lang.Object-java.lang.Object-Ops.BinaryOp-"></a>
# applyBinaryOp
applyBinaryOp( java.lang.Object ds1, java.lang.Object ds2, org.das2.qds.ops.Ops.BinaryOp op ) &rarr; MutablePropertyDataSet

As with applyBinaryOp, but promote compatible objects to QDataSet first.

### Parameters:
ds1 - the first operand
<br>ds2 - the second operand
<br>op - binary operation for each pair of elements

### Returns:
the result with the same geometry as the pair.

### See Also:
<a href='#dataset(java.lang.Object)'>#dataset(java.lang.Object)</a> <br>

***
<a name="applyIndex-org.das2.qds.QDataSet-org.das2.qds.QDataSet-Number-"></a>
# applyIndex
applyIndex( QDataSet vv, QDataSet ds, java.lang.Number fillValue ) &rarr; WritableDataSet

apply the indeces, checking for out-of-bounds values.

### Parameters:
vv - values to return, a rank 1, N-element dataset.
<br>ds - the indeces.
<br>fillValue - the value to use when the index is out-of-bounds.

### Returns:
data a dataset with the geometry of ds and the units of values.

### See Also:
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> subset, which does the same thing.<br>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)</a> <br>

***
<a name="applyIndex-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# applyIndex
applyIndex( QDataSet ds, QDataSet r ) &rarr; WritableDataSet

apply the indeces

### Parameters:
ds - values to return, a rank 1, N-element dataset.
<br>r - the indeces.

### Returns:
data a dataset with the geometry of ds and the units of values.

### See Also:
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> subset, which does the same thing.<br>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)</a> <br>

***
<a name="applyIndex-java.lang.Object-org.das2.qds.QDataSet-"></a>
# applyIndex
applyIndex( java.lang.Object dso, QDataSet r ) &rarr; WritableDataSet

apply the indeces

### Parameters:
dso - values to return, a rank 1, N-element dataset.
<br>r - the indices.

### Returns:
data a dataset with the geometry of ds and the units of values.

### See Also:
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)</a> <br>

***
<a name="applyIndex-org.das2.qds.QDataSet-int-org.das2.qds.QDataSet-"></a>
# applyIndex
applyIndex( QDataSet ds, int dimension, QDataSet indices ) &rarr; MutablePropertyDataSet

apply the indeces to the given dimension.

### Parameters:
ds - 
<br>dimension - 
<br>indices - 

### Returns:
MutablePropertyDataSet

### See Also:
<a href='SubsetDataSet'>SubsetDataSet</a> <br>

***
<a name="applyUnaryOp-org.das2.qds.QDataSet-Ops.UnaryOp-"></a>
# applyUnaryOp
applyUnaryOp( QDataSet ds1, org.das2.qds.ops.Ops.UnaryOp op ) &rarr; MutablePropertyDataSet

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument
<br>op - the operation for each element.

### Returns:
the result the the same geometry.


***
<a name="applyUnaryOp-java.lang.Object-Ops.UnaryOp-"></a>
# applyUnaryOp
applyUnaryOp( java.lang.Object ds1, org.das2.qds.ops.Ops.UnaryOp op ) &rarr; MutablePropertyDataSet

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument which can be converted to a dataset.
<br>op - the operation for each element.

### Returns:
the result the the same geometry.


***
<a name="asin-org.das2.qds.QDataSet-"></a>
# asin
asin( QDataSet ds ) &rarr; QDataSet

element-wise arcsin.

### Parameters:
ds - 

### Returns:
QDataSet


***
<a name="asin-java.lang.Object-"></a>
# asin
asin( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="atan-org.das2.qds.QDataSet-"></a>
# atan
atan( QDataSet ds ) &rarr; QDataSet

element-wise atan.

### Parameters:
ds - 

### Returns:
QDataSet


***
<a name="atan-java.lang.Object-"></a>
# atan
atan( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="atan2-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# atan2
atan2( QDataSet y, QDataSet x ) &rarr; QDataSet

element-wise atan2, 4-quadrant atan.  Note different languages have different argument order.  
 Microsoft office uses atan2(x,y); IDL uses atan(y,x);  Matlab uses atan2(y,x); and  
 NumPy uses arctan2(y,x).

### Parameters:
y - the y values
<br>x - the x values

### Returns:
angles between -PI and PI


***
<a name="atan2-java.lang.Object-java.lang.Object-"></a>
# atan2
atan2( java.lang.Object dsy, java.lang.Object dsx ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="autoHistogram-org.das2.qds.QDataSet-"></a>
# autoHistogram
autoHistogram( QDataSet ds ) &rarr; QDataSet

AutoHistogram is a one-pass self-scaling histogram, useful in autoranging data.  
 The data is fed into the routine, and bins will grow as more and more data is added,
 to result in about 100 bins.  For example, if the initial binsize is 1.0 unit, and the data extent
 is 0-200, then bins are combined so that the new binsize is 2.0 units and 100 bins are used.

### Parameters:
ds - rank N dataset (all ranks are supported).

### Returns:
rank 1 dataset


***
<a name="binsWithin-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# binsWithin
binsWithin( QDataSet ds, QDataSet bounds ) &rarr; QDataSet

return non-zero where the bins of ds are within the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
rank 1 dataset containing non-zero where the condition is true.

### See Also:
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="binsWithout-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# binsWithout
binsWithout( QDataSet ds, QDataSet bounds ) &rarr; QDataSet

return non-zero where the bins of ds are outside of the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
rank 1 dataset containing non-zero where the condition is true.

### See Also:
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="bitwiseAnd-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bitwiseAnd
bitwiseAnd( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bitwise AND operator treats the data as (32-bit) integers, and 
 returns the bit-wise AND.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
bit-wise AND.


***
<a name="bitwiseAnd-java.lang.Object-java.lang.Object-"></a>
# bitwiseAnd
bitwiseAnd( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="bitwiseOr-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bitwiseOr
bitwiseOr( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bitwise OR operator treats the data as (32-bit) integers, and 
 returns the bit-wise OR.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
bit-wise OR.


***
<a name="bitwiseOr-java.lang.Object-java.lang.Object-"></a>
# bitwiseOr
bitwiseOr( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="bitwiseXor-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bitwiseXor
bitwiseXor( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bitwise XOR (exclusive or) operator treats the data as (32-bit) integers, and 
 returns the bit-wise XOR.  Note there is no bitwise not, and this is because
 there are no shorts, bytes.  So to implement bitwise not for a 16 bit number
 you would have bitwiseXor( ds, dataset(2**16-1) ).

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
bit-wise XOR.


***
<a name="bitwiseXor-java.lang.Object-java.lang.Object-"></a>
# bitwiseXor
bitwiseXor( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="buckshotInterpolate-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# buckshotInterpolate
buckshotInterpolate( QDataSet xyz, QDataSet data, QDataSet xinterp, QDataSet yinterp, QDataSet zinterp ) &rarr; QDataSet

3-D interpolation performed by tesselating the space (with 4-point 
 tetrahedra) and doing interpolation.
 NOTE: this does not check units.

### Parameters:
xyz - rank 2 bundle of x,y,z data.
<br>data - rank 1 dependent data, a function of x,y,z.
<br>xinterp - the x locations to interpolate, rank 0, 1, or 2.
<br>yinterp - the y locations to interpolate
<br>zinterp - the z locations to interpolate

### Returns:
the interpolated data.


***
<a name="buckshotInterpolate-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# buckshotInterpolate
buckshotInterpolate( QDataSet xy, QDataSet data, QDataSet xinterp, QDataSet yinterp ) &rarr; QDataSet

2-D interpolation performed by tessellating the space (with 3-point 
 triangles) and doing interpolation.
 NOTE: this does not check units.

### Parameters:
xy - rank 2 bundle of independent data x,y points.
<br>data - rank 1 dependent data, a function of x,y.
<br>xinterp - the x locations to interpolate
<br>yinterp - the y locations to interpolate

### Returns:
the interpolated data.


***
<a name="bundle-org.das2.qds.QDataSet-"></a>
# bundle
bundle( QDataSet ds ) &rarr; QDataSet

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
rank N+1 bundle dataset


***
<a name="bundle-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bundle
bundle( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bundle the two datasets, adding if necessary a bundle dimension.  This
 will try to bundle on the second dimension, unlike join.  This will also
 isolate the semantics of bundle dimensions as it's introduced.  Note the
 first argument can be null in order to simplify loops in client code.

### Parameters:
ds1 - null, rank N dataset with n records or rank N+1 bundle dataset
<br>ds2 - rank N dataset.

### Returns:
rank N+1 bundle dataset, presently with mutable properties.

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="bundle-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bundle
bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3 ) &rarr; QDataSet

bundle three datasets, giving them a common zeroth index, typically time.
 unlike join.  This bundles on the second dimension,
 unlike join.  This is just like bundle(ds1,ds2), in fact this just calls 
 bundle( bundle( ds1,ds2 ), ds3 )

### Parameters:
ds1 - rank 1 (for now) dataset with n records or rank 2 bundle dataset
<br>ds2 - rank 1 (for now) dataset with n records
<br>ds3 - rank 1 (for now) dataset with n records

### Returns:
rank 2 [n,3] bundle dataset

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="bundle-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# bundle
bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3, QDataSet ds4 ) &rarr; QDataSet

bundle four datasets, making them share their zeroth index, typically time,
 unlike join.  This is just like bundle(ds1,ds2), in fact this just calls
 bundle( bundle( bundle( ds1,ds2 ), ds3 ), ds4 )

### Parameters:
ds1 - rank 1 (for now) dataset with n records or rank 2 bundle dataset
<br>ds2 - rank 1 (for now) dataset with n records
<br>ds3 - rank 1 (for now) dataset with n records
<br>ds4 - rank 1 (for now) dataset with n records

### Returns:
rank 2 [n,4] bundle dataset

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="butterworth-org.das2.qds.QDataSet-int-Datum-boolean-"></a>
# butterworth
butterworth( QDataSet in, int order, Datum f, boolean lowp ) &rarr; QDataSet

Perform Butterworth filter for high pass or low pass.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>f - the frequency, e.g. Units.hertz.createDatum(10)
<br>lowp - true for low pass, false for high pass.

### Returns:
the dataset in the same form.


***
<a name="butterworth-org.das2.qds.QDataSet-int-Datum-Datum-boolean-"></a>
# butterworth
butterworth( QDataSet in, int order, Datum flow, Datum fhigh, boolean pass ) &rarr; QDataSet

Perform Butterworth filter for notch or band pass or band reject.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>flow - the lower band limit, e.g. Units.hertz.createDatum(10)
<br>fhigh - the higher band limit, e.g. Units.hertz.createDatum(20)
<br>pass - true for band pass, false for band reject.

### Returns:
the dataset in the same form.


***
<a name="bytarr-int-"></a>
# bytarr
bytarr( int len0 ) &rarr; QDataSet

create a dataset filled with zeros, stored in unsigned bytes.  Each
 element can contain numbers from 0 to 255.

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.

### See Also:
<a href='#dblarr(int)'>#dblarr(int)</a> <br>

***
<a name="bytarr-int-int-"></a>
# bytarr
bytarr( int len0, int len1 ) &rarr; QDataSet

create a rank 2 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
rank 2 dataset filled with zeros.


***
<a name="bytarr-int-int-int-"></a>
# bytarr
bytarr( int len0, int len1, int len2 ) &rarr; QDataSet

create a rank 3 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
rank 3 dataset filled with zeros.


***
<a name="ceil-org.das2.qds.QDataSet-"></a>
# ceil
ceil( QDataSet ds1 ) &rarr; QDataSet

element-wise ceil function.

### Parameters:
ds1 - 

### Returns:
QDataSet


***
<a name="ceil-java.lang.Object-"></a>
# ceil
ceil( java.lang.Object x ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="chirp-org.das2.qds.QDataSet-Datum-Datum-Datum-"></a>
# chirp
chirp( QDataSet t, Datum df0, Datum dt1, Datum df1 ) &rarr; QDataSet

scipy chirp function, used for testing.

### Parameters:
t - Times at which to evaluate the waveform.
<br>df0 - Frequency (e.g. Hz) at time t=0.
<br>dt1 - Time at which `f1` is specified.
<br>df1 - Frequency (e.g. Hz) of the waveform at time `t1`.

### Returns:
QDataSet


***
<a name="circle-org.das2.qds.QDataSet-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# circle
circle( QDataSet radius, QDataSet x, QDataSet y ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


***
<a name="circle-double-double-double-"></a>
# circle
circle( double radius, double x, double y ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a 
 convenient way to indicate planet location.  Note this is presently
 returned as Y[X], but should probably return a rank 2 dataset that is a 
 bundle.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


***
<a name="circle-org.das2.qds.QDataSet-"></a>
# circle
circle( QDataSet radius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


***
<a name="circle-double-"></a>
# circle
circle( double dradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
dradius - 

### Returns:
QDataSet that when plotted is a circle.


***
<a name="circle-String-"></a>
# circle
circle( java.lang.String sradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
sradius - string parsed into rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


***
<a name="clearWritable-WritableDataSet-"></a>
# clearWritable
clearWritable( WritableDataSet ds ) &rarr; void

assign zeros to all the values of the dataset.  The 
 dataset must be mutable.  This was used to verify Jython behavior.

### Parameters:
ds - 

### Returns:
void


***
<a name="collapse0-org.das2.qds.QDataSet-int-int-"></a>
# collapse0
collapse0( QDataSet fillDs, int st, int en ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
the averaged dataset


***
<a name="collapse0-org.das2.qds.QDataSet-"></a>
# collapse0
collapse0( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 

### Returns:
the averaged dataset


***
<a name="collapse0R4-org.das2.qds.QDataSet-ProgressMonitor-"></a>
# collapse0R4
collapse0R4( QDataSet ds, ProgressMonitor mon ) &rarr; QDataSet

Collapse the rank 4 dataset on the zeroth index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
rank 3 dataset

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

***
<a name="collapse1-org.das2.qds.QDataSet-"></a>
# collapse1
collapse1( QDataSet ds ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse1( ds[30,20] ) &rarr; ds[30]

### Parameters:
ds - 

### Returns:
the averaged dataset


***
<a name="collapse1R4-org.das2.qds.QDataSet-ProgressMonitor-"></a>
# collapse1R4
collapse1R4( QDataSet ds, ProgressMonitor mon ) &rarr; QDataSet

Collapse the rank 4 dataset on the first index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
rank 3 dataset

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

***
<a name="collapse2-org.das2.qds.QDataSet-"></a>
# collapse2
collapse2( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse2( ds[30,20,10,5] ) &rarr; ds[30,20,5]

### Parameters:
fillDs - 

### Returns:
the averaged dataset


***
<a name="collapse2R4-org.das2.qds.QDataSet-ProgressMonitor-"></a>
# collapse2R4
collapse2R4( QDataSet ds, ProgressMonitor mon ) &rarr; QDataSet

Collapse the rank 4 dataset on the second index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
rank 3 dataset

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

***
<a name="collapse3-org.das2.qds.QDataSet-"></a>
# collapse3
collapse3( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse3( ds[30,20,10,5] ) &rarr; ds[30,20,10]

### Parameters:
fillDs - 

### Returns:
the averaged dataset


***
<a name="collapse3R4-org.das2.qds.QDataSet-ProgressMonitor-"></a>
# collapse3R4
collapse3R4( QDataSet ds, ProgressMonitor mon ) &rarr; QDataSet

Collapse the rank 4 dataset on the third index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
rank 3 dataset

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

***
<a name="colorFromString-String-"></a>
# colorFromString
colorFromString( java.lang.String sval ) &rarr; java.awt.Color

return the color encoded as one of:<ul>
 <li>"red" or "RED" or X11 color names like "LightPink" 
 <li>#FF0000
 <li>255,0,0 or 1.0,0,0
 </ul>

### Parameters:
sval - the string representation

### Returns:
the color


***
<a name="complexConj-org.das2.qds.QDataSet-"></a>
# complexConj
complexConj( QDataSet ds ) &rarr; QDataSet

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]

### Returns:
ds[2] or ds[n,2]

### See Also:
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="complexDataset-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# complexDataset
complexDataset( QDataSet realPart, QDataSet imaginaryPart ) &rarr; QDataSet

create a complex dataset.

### Parameters:
realPart - the real component.
<br>imaginaryPart - the complex component.

### Returns:
complex dataset

### See Also:
<a href='org.das2.qds.examples.Schemes#rank2ComplexNumbers()'>org.das2.qds.examples.Schemes#rank2ComplexNumbers()</a> <br>

***
<a name="complexMultiply-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# complexMultiply
complexMultiply( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

perform complex multiplication, where the two datasets must have the same
 rank and must both end with a complex dimension.

### Parameters:
ds1 - ds[2] or ds[n,2] or ds[n,m,2]
<br>ds2 - ds[2] or ds[n,2] or ds[n,m,2]

### Returns:
ds[2] or ds[n,2] or ds[n,m,2]

### See Also:
<a href='#complexConj(org.das2.qds.QDataSet)'>#complexConj(org.das2.qds.QDataSet)</a> <br>

***
<a name="concatenate-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# concatenate
concatenate( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

concatenates the two datasets together, appending the datasets on the zeroth dimension.
 The two datasets must be QUBES have similar geometry on the higher dimensions.
 If one of the datasets is rank 0 and the geometry of the other is rank 1, then
 the lower rank dataset is promoted before appending.  If the first dataset
 is null and the second is non-null, then return the second dataset.

### Parameters:
ds1 - null or a dataset of length m.
<br>ds2 - dataset of length n to be concatenated.

### Returns:
a dataset length m+n.

### See Also:
<a href='#merge(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#merge(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> merge(ds1,ds2), which will interleave to preserve monotonic.<br>
<a href='#append(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#append(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="concatenate-java.lang.Object-java.lang.Object-"></a>
# concatenate
concatenate( java.lang.Object ds1, java.lang.Object ds2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="contour-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# contour
contour( QDataSet tds, QDataSet vv ) &rarr; QDataSet

contour the data in rank 2 table tds at rank 0 vv.  The result
 is a rank 2 bundle of [:,'x,y,z'] where i is the contour number.
 The result will have DEPEND_0 be an monotonically increasing sequence with
 jumps indicating new contours.

### Parameters:
tds - rank 2 table
<br>vv - rank 2 bundle

### Returns:
QDataSet


***
<a name="contour-java.lang.Object-java.lang.Object-"></a>
# contour
contour( java.lang.Object tds, java.lang.Object vv ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="convertPropertyValue-org.das2.qds.QDataSet-String-java.lang.Object-"></a>
# convertPropertyValue
convertPropertyValue( QDataSet context, java.lang.String name, java.lang.Object value ) &rarr; java.lang.Object

convert the object into the type needed for the property.

### Parameters:
context - the dataset to which we are assigning the value.
<br>name - the property name
<br>value - the value

### Returns:
the correct value.

### See Also:
<a href='org.autoplot.jythonsupport.PyQDataSet#convertPropertyValue'>org.autoplot.jythonsupport.PyQDataSet#convertPropertyValue</a> <br>

***
<a name="convertUnitsTo-org.das2.qds.QDataSet-Units-"></a>
# convertUnitsTo
convertUnitsTo( QDataSet ds, Units u ) &rarr; QDataSet

convert the dataset to the target units

### Parameters:
ds - the original dataset.
<br>u - units of the new dataset

### Returns:
a new dataset with all the same properties but with the new units.


***
<a name="convertUnitsTo-DatumRange-Units-"></a>
# convertUnitsTo
convertUnitsTo( DatumRange dr, Units u ) &rarr; DatumRange

convert the datumRange to the given units, which must be convertible.

### Parameters:
dr - the datum range, e.g. '5 to 50 MHz'
<br>u - the new units. e.g. 'Hz'

### Returns:
DatumRange in the new units, e.g. '5000000 to 50000000 Hz'


***
<a name="convertUnitsTo-Datum-Units-"></a>
# convertUnitsTo
convertUnitsTo( Datum d, Units u ) &rarr; Datum

convert the datum to the given units, which must be convertible.

### Parameters:
d - the datum, e.g. '5 MHz'
<br>u - the new units, e.g. 'Hz'

### Returns:
Datum in the new units, e.g. '5000000 Hz'


***
<a name="copy-org.das2.qds.QDataSet-"></a>
# copy
copy( QDataSet src ) &rarr; WritableDataSet

copy the dataset to make a new one that is writable.  When a join dataset is copied, a WritableJoinDataSet is used
 to copy each dataset.  This is a deep copy, so for example DEPEND_0 is copied as well.
 Note that BufferDataSets will be copied to BufferDataSets, and ArrayDataSets 
 will be copied to ArrayDataSets.

### Parameters:
src - 

### Returns:
a copy of src.


***
<a name="copyIndexedProperties-org.das2.qds.QDataSet-MutablePropertyDataSet-"></a>
# copyIndexedProperties
copyIndexedProperties( QDataSet srcds, MutablePropertyDataSet mds ) &rarr; void

copy over all the indexed properties into the mutable property dataset.
 This was introduced to support DataSetOps.unbundle, but should probably
 always be used.
 See https://sourceforge.net/p/autoplot/bugs/1704/

### Parameters:
srcds - the source dataset
<br>mds - the destination dataset

### Returns:
void


***
<a name="copyProperties-org.das2.qds.QDataSet-"></a>
# copyProperties
copyProperties( QDataSet ds ) &rarr; java.util.Map

copies the properties, copying depend datasets as well.  
 TODO: This is not thorough, and this needs to be reviewed.

### Parameters:
ds - the data from which the properties are extracted.

### Returns:
a map of the properties.

### See Also:
<a href='DataSetUtil#getProperties(org.das2.qds.QDataSet)'>DataSetUtil#getProperties(org.das2.qds.QDataSet)</a> <br>

***
<a name="copysign-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# copysign
copysign( QDataSet magnitude, QDataSet sign ) &rarr; QDataSet

Returns the first floating-point argument with the sign of the
 second floating-point argument.

### Parameters:
magnitude - 
<br>sign - 

### Returns:
QDataSet

### See Also:
<a href='#signum'>#signum</a> <br>
<a href='#negate'>#negate</a> <br>

***
<a name="copysign-java.lang.Object-java.lang.Object-"></a>
# copysign
copysign( java.lang.Object x, java.lang.Object y ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="cos-org.das2.qds.QDataSet-"></a>
# cos
cos( QDataSet ds ) &rarr; QDataSet

element-wise cos.

### Parameters:
ds - 

### Returns:
QDataSet


***
<a name="cos-java.lang.Object-"></a>
# cos
cos( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="cosh-org.das2.qds.QDataSet-"></a>
# cosh
cosh( QDataSet ds ) &rarr; QDataSet

element-wise cosh.

### Parameters:
ds - 

### Returns:
QDataSet


***
<a name="cosh-java.lang.Object-"></a>
# cosh
cosh( java.lang.Object ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


***
<a name="createEvent-String-int-String-"></a>
# createEvent
createEvent( java.lang.String timeRange, int rgbcolor, java.lang.String annotation ) &rarr; QDataSet

tool for creating ad-hoc events datasets.

### Parameters:
timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue),
<br>annotation - label for event, possibly including granny codes.

### Returns:
a rank 2 QDataSet with [[ startTime, stopTime, rgbColor, annotation  ]]


***
<a name="createEvent-org.das2.qds.QDataSet-String-int-String-"></a>
# createEvent
createEvent( QDataSet append, java.lang.String timeRange, int rgbcolor, java.lang.String annotation ) &rarr; QDataSet

tool for creating ad-hoc events datasets.

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue).
<br>annotation - label for event, possibly including granny codes.

### Returns:
a rank 2 QDataSet with [[ startTime, stopTime, rgbColor, annotation  ]]


***
<a name="createEvent-org.das2.qds.QDataSet-DatumRange-int-String-"></a>
# createEvent
createEvent( QDataSet append, DatumRange dr, int rgbcolor, java.lang.String annotation ) &rarr; QDataSet

tool for creating ad-hoc events datasets.  For example

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>dr - a datum range
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue)
<br>annotation - label for event, possibly including granny codes.

### Returns:
a rank 2 QDataSet with [[ startTime, stopTime, rgbColor, annotation  ]]


***
<a name="createEvents-org.das2.qds.QDataSet-"></a>
# createEvents
createEvents( QDataSet vds ) &rarr; QDataSet

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.

### Returns:
rank 2 QDataSet [ index; 4( time, stopTime, rgbColor, label ) ]


***
<a name="createEvents-org.das2.qds.QDataSet-Color-"></a>
# createEvents
createEvents( QDataSet vds, java.awt.Color deftColor ) &rarr; QDataSet

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.
<br>deftColor - the color to use as the default color.

### Returns:
rank 2 QDataSet [ index; 4( time, stopTime, rgbColor, label ) ]


***
<a name="cubicRoot-org.das2.qds.QDataSet-"></a>
# cubicRoot
cubicRoot( QDataSet coefficients ) &rarr; QDataSet

Solves each of a set of cubic equations of the form:
 a*x^3 + b*x^2 + c*x + d = 0.
 Takes a rank 2 dataset with each equation across the first dimension and
 coefficients of each equation across the second.

### Parameters:
coefficients - Set of all coefficients.

### Returns:
Roots of each equation. Double.NaN is returned for complex roots.


***
<a name="cubicRoot-double-double-double-double-"></a>
# cubicRoot
cubicRoot( double a, double b, double c, double d ) &rarr; double[]

Enter the coefficients for a cubic of the form:
 a*x^3 + b*x^2 + c*x + d = 0.
 Based on the method described at http://www.1728.org/cubic2.htm.

### Parameters:
a - Coefficient of x^3.
<br>b - Coefficient of x^2.
<br>c - Coefficient of x.
<br>d - Constant.

### Returns:
Array containing 3 roots. NaN will be returned for imaginary
 roots.


***
<a name="cumulativeMax-org.das2.qds.QDataSet-"></a>
# cumulativeMax
cumulativeMax( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the maximum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative maximum


***
<a name="cumulativeMin-org.das2.qds.QDataSet-"></a>
# cumulativeMin
cumulativeMin( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the minimum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative minimum


***
<a name="dataIntersection-int[]-int[]-"></a>
# dataIntersection
dataIntersection( int[] itE, int[] itB ) &rarr; int[]

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
itE - a bunch of values.
<br>itB - a bunch of values.

### Returns:
the set of values found in both.

### See Also:
<a href='#eventsConjunction(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#eventsConjunction(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>

***
<a name="dataIntersection-org.das2.qds.QDataSet-org.das2.qds.QDataSet-"></a>
# dataIntersection
dataIntersection( QDataSet tE, QDataSet tB ) &rarr; QDataSet

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
tE - a bunch of values.
<br>tB - a bunch of values.

### Returns:
the set of values found in both.


***
<a name="dataset-java.lang.Object-"></a>
# dataset
dataset( java.lang.Object arg0 ) &rarr; QDataSet

coerce Java objects like arrays Lists and scalars into a QDataSet.  
 This is introduced to mirror the useful Jython dataset command.  This is a nasty business that
 is surely going to cause all sorts of problems, so we should do it all in one place.
 See http://jfaden.net:8080/hudson/job/autoplot-test029/
 This supports:<ul>
   <li>int, float, double, etc to Rank 0 datasets
   <li>List&lt;Number&gt; to Rank 1 datasets.
   <li>Java arrays of Number to Rank 1-4 qubes datasets
   <li>Strings to rank 0 datasets with units ("5 s" or "2014-01-01T00:00")
   <li>Datums to rank 0 datasets
   <li>DatumRanges to rank 1 bins
 </ul>

### Parameters:
arg0 - null,QDataSet,Number,Datum,DatumRange,String,List,or array.

### Returns:
QDataSet


***
<a name="dataset-java.lang.Object-Units-"></a>
# dataset
dataset( java.lang.Object arg0, Units u ) &rarr; QDataSet

coerce Java objects like arrays Lists and scalars into a QDataSet.  
 This is introduced to mirror the useful Jython dataset command.  This is a nasty business that
 is surely going to cause all sorts of problems, so we should do it all in one place.
 See http://jfaden.net:8080/hudson/job/autoplot-test029/
 This supports:<ul>
   <li>int, float, double, etc to Rank 0 datasets
   <li>List&lt;Number&gt; to Rank 1 datasets.
   <li>Java arrays of Number to Rank 1-4 qubes datasets
   <li>Strings to rank 0 datasets with units ("5 s" or "2014-01-01T00:00")
   <li>Datums to rank 0 datasets
   <li>DatumRanges to rank 1 bins
 </ul>

### Parameters:
arg0 - null,QDataSet,Number,Datum,DatumRange,String,List,or array.
<br>u - units providing context

### Returns:
QDataSet

### See Also:
<a href='JythonOps#dataset(PyObject, org.das2.datum.Units)'>JythonOps#dataset(PyObject, org.das2.datum.Units)</a> <br>
