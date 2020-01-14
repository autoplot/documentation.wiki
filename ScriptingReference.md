***
<a name="abs(org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=abs&unscoped_q=abs">search</a>

<a name="abs(java.lang.Object)"></a>
***
<a name="accum(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=accum&unscoped_q=accum">search</a>

<a name="accum(java.lang.Object,java.lang.Object)"></a>
***
<a name="accum(org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=accum&unscoped_q=accum">search</a>

<a name="accum(java.lang.Object)"></a>
***
<a name="acos(org.das2.qds.QDataSet)"></a>
# acos
acos( QDataSet ds ) &rarr; QDataSet

element-wise arccos.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=acos&unscoped_q=acos">search</a>

<a name="acos(java.lang.Object)"></a>
***
<a name="add(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=add&unscoped_q=add">search</a>

<a name="add(java.lang.Object,java.lang.Object)"></a>
***
<a name="and(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=and&unscoped_q=and">search</a>

<a name="and(java.lang.Object,java.lang.Object)"></a>
***
<a name="append(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">search</a>

***
<a name="appendEvents(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# appendEvents
appendEvents( QDataSet ev1, QDataSet ev2 ) &rarr; QDataSet

provide explicit method for appending two events scheme datasets.  This will probably be 
 deprecated, and this was added at 17:30 for a particular need.

### Parameters:
ev1 - 
<br>ev2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=appendEvents&unscoped_q=appendEvents">search</a>

***
<a name="applyBinaryOp(org.das2.qds.QDataSet,org.das2.qds.QDataSet,Ops.BinaryOp)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=applyBinaryOp&unscoped_q=applyBinaryOp">search</a>

<a name="applyBinaryOp(java.lang.Object,java.lang.Object,Ops.BinaryOp)"></a>
***
<a name="applyIndex(org.das2.qds.QDataSet,org.das2.qds.QDataSet,Number)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search</a>

***
<a name="applyIndex(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search</a>

<a name="applyIndex(java.lang.Object,org.das2.qds.QDataSet)"></a>
***
<a name="applyIndex(org.das2.qds.QDataSet,int,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search</a>

***
<a name="applyUnaryOp(org.das2.qds.QDataSet,Ops.UnaryOp)"></a>
# applyUnaryOp
applyUnaryOp( QDataSet ds1, org.das2.qds.ops.Ops.UnaryOp op ) &rarr; MutablePropertyDataSet

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument
<br>op - the operation for each element.

### Returns:
the result the the same geometry.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=applyUnaryOp&unscoped_q=applyUnaryOp">search</a>

<a name="applyUnaryOp(java.lang.Object,Ops.UnaryOp)"></a>
***
<a name="asin(org.das2.qds.QDataSet)"></a>
# asin
asin( QDataSet ds ) &rarr; QDataSet

element-wise arcsin.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=asin&unscoped_q=asin">search</a>

<a name="asin(java.lang.Object)"></a>
***
<a name="atan(org.das2.qds.QDataSet)"></a>
# atan
atan( QDataSet ds ) &rarr; QDataSet

element-wise atan.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=atan&unscoped_q=atan">search</a>

<a name="atan(java.lang.Object)"></a>
***
<a name="atan2(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=atan2&unscoped_q=atan2">search</a>

<a name="atan2(java.lang.Object,java.lang.Object)"></a>
***
<a name="autoHistogram(org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=autoHistogram&unscoped_q=autoHistogram">search</a>

***
<a name="binsWithin(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=binsWithin&unscoped_q=binsWithin">search</a>

***
<a name="binsWithout(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=binsWithout&unscoped_q=binsWithout">search</a>

***
<a name="bitwiseAnd(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# bitwiseAnd
bitwiseAnd( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bitwise AND operator treats the data as (32-bit) integers, and 
 returns the bit-wise AND.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
bit-wise AND.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bitwiseAnd&unscoped_q=bitwiseAnd">search</a>

<a name="bitwiseAnd(java.lang.Object,java.lang.Object)"></a>
***
<a name="bitwiseOr(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# bitwiseOr
bitwiseOr( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

bitwise OR operator treats the data as (32-bit) integers, and 
 returns the bit-wise OR.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
bit-wise OR.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bitwiseOr&unscoped_q=bitwiseOr">search</a>

<a name="bitwiseOr(java.lang.Object,java.lang.Object)"></a>
***
<a name="bitwiseXor(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bitwiseXor&unscoped_q=bitwiseXor">search</a>

<a name="bitwiseXor(java.lang.Object,java.lang.Object)"></a>
***
<a name="buckshotInterpolate(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=buckshotInterpolate&unscoped_q=buckshotInterpolate">search</a>

***
<a name="buckshotInterpolate(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=buckshotInterpolate&unscoped_q=buckshotInterpolate">search</a>

***
<a name="bundle(org.das2.qds.QDataSet)"></a>
# bundle
bundle( QDataSet ds ) &rarr; QDataSet

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
rank N+1 bundle dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search</a>

***
<a name="bundle(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search</a>

***
<a name="bundle(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search</a>

***
<a name="bundle(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search</a>

***
<a name="butterworth(org.das2.qds.QDataSet,int,Datum,boolean)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=butterworth&unscoped_q=butterworth">search</a>

***
<a name="butterworth(org.das2.qds.QDataSet,int,Datum,Datum,boolean)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=butterworth&unscoped_q=butterworth">search</a>

***
<a name="bytarr(int)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search</a>

***
<a name="bytarr(int,int)"></a>
# bytarr
bytarr( int len0, int len1 ) &rarr; QDataSet

create a rank 2 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
rank 2 dataset filled with zeros.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search</a>

***
<a name="bytarr(int,int,int)"></a>
# bytarr
bytarr( int len0, int len1, int len2 ) &rarr; QDataSet

create a rank 3 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
rank 3 dataset filled with zeros.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search</a>

***
<a name="ceil(org.das2.qds.QDataSet)"></a>
# ceil
ceil( QDataSet ds1 ) &rarr; QDataSet

element-wise ceil function.

### Parameters:
ds1 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=ceil&unscoped_q=ceil">search</a>

<a name="ceil(java.lang.Object)"></a>
***
<a name="chirp(org.das2.qds.QDataSet,Datum,Datum,Datum)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=chirp&unscoped_q=chirp">search</a>

***
<a name="circle(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# circle
circle( QDataSet radius, QDataSet x, QDataSet y ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search</a>

***
<a name="circle(double,double,double)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search</a>

***
<a name="circle(org.das2.qds.QDataSet)"></a>
# circle
circle( QDataSet radius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search</a>

***
<a name="circle(double)"></a>
# circle
circle( double dradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
dradius - 

### Returns:
QDataSet that when plotted is a circle.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search</a>

***
<a name="circle(String)"></a>
# circle
circle( java.lang.String sradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
sradius - string parsed into rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search</a>

***
<a name="clearWritable(WritableDataSet)"></a>
# clearWritable
clearWritable( WritableDataSet ds ) &rarr; void

assign zeros to all the values of the dataset.  The 
 dataset must be mutable.  This was used to verify Jython behavior.

### Parameters:
ds - 

### Returns:
void

### Examples:
<a href="https://github.com/autoplot/dev/search?q=clearWritable&unscoped_q=clearWritable">search</a>

***
<a name="collapse0(org.das2.qds.QDataSet,int,int)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse0&unscoped_q=collapse0">search</a>

***
<a name="collapse0(org.das2.qds.QDataSet)"></a>
# collapse0
collapse0( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 

### Returns:
the averaged dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse0&unscoped_q=collapse0">search</a>

***
<a name="collapse0R4(org.das2.qds.QDataSet,ProgressMonitor)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse0R4&unscoped_q=collapse0R4">search</a>

***
<a name="collapse1(org.das2.qds.QDataSet)"></a>
# collapse1
collapse1( QDataSet ds ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse1( ds[30,20] ) &rarr; ds[30]

### Parameters:
ds - 

### Returns:
the averaged dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse1&unscoped_q=collapse1">search</a>

***
<a name="collapse1R4(org.das2.qds.QDataSet,ProgressMonitor)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse1R4&unscoped_q=collapse1R4">search</a>

***
<a name="collapse2(org.das2.qds.QDataSet)"></a>
# collapse2
collapse2( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse2( ds[30,20,10,5] ) &rarr; ds[30,20,5]

### Parameters:
fillDs - 

### Returns:
the averaged dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse2&unscoped_q=collapse2">search</a>

***
<a name="collapse2R4(org.das2.qds.QDataSet,ProgressMonitor)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse2R4&unscoped_q=collapse2R4">search</a>

***
<a name="collapse3(org.das2.qds.QDataSet)"></a>
# collapse3
collapse3( QDataSet fillDs ) &rarr; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse3( ds[30,20,10,5] ) &rarr; ds[30,20,10]

### Parameters:
fillDs - 

### Returns:
the averaged dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse3&unscoped_q=collapse3">search</a>

***
<a name="collapse3R4(org.das2.qds.QDataSet,ProgressMonitor)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=collapse3R4&unscoped_q=collapse3R4">search</a>

***
<a name="colorFromString(String)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=colorFromString&unscoped_q=colorFromString">search</a>

***
<a name="complexConj(org.das2.qds.QDataSet)"></a>
# complexConj
complexConj( QDataSet ds ) &rarr; QDataSet

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]

### Returns:
ds[2] or ds[n,2]

### See Also:
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=complexConj&unscoped_q=complexConj">search</a>

***
<a name="complexDataset(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=complexDataset&unscoped_q=complexDataset">search</a>

***
<a name="complexMultiply(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=complexMultiply&unscoped_q=complexMultiply">search</a>

***
<a name="concatenate(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=concatenate&unscoped_q=concatenate">search</a>

<a name="concatenate(java.lang.Object,java.lang.Object)"></a>
***
<a name="contour(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=contour&unscoped_q=contour">search</a>

<a name="contour(java.lang.Object,java.lang.Object)"></a>
***
<a name="convertPropertyValue(org.das2.qds.QDataSet,String,java.lang.Object)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=convertPropertyValue&unscoped_q=convertPropertyValue">search</a>

***
<a name="convertUnitsTo(org.das2.qds.QDataSet,Units)"></a>
# convertUnitsTo
convertUnitsTo( QDataSet ds, Units u ) &rarr; QDataSet

convert the dataset to the target units

### Parameters:
ds - the original dataset.
<br>u - units of the new dataset

### Returns:
a new dataset with all the same properties but with the new units.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search</a>

***
<a name="convertUnitsTo(DatumRange,Units)"></a>
# convertUnitsTo
convertUnitsTo( DatumRange dr, Units u ) &rarr; DatumRange

convert the datumRange to the given units, which must be convertible.

### Parameters:
dr - the datum range, e.g. '5 to 50 MHz'
<br>u - the new units. e.g. 'Hz'

### Returns:
DatumRange in the new units, e.g. '5000000 to 50000000 Hz'

### Examples:
<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search</a>

***
<a name="convertUnitsTo(Datum,Units)"></a>
# convertUnitsTo
convertUnitsTo( Datum d, Units u ) &rarr; Datum

convert the datum to the given units, which must be convertible.

### Parameters:
d - the datum, e.g. '5 MHz'
<br>u - the new units, e.g. 'Hz'

### Returns:
Datum in the new units, e.g. '5000000 Hz'

### Examples:
<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search</a>

***
<a name="copy(org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">search</a>

***
<a name="copyIndexedProperties(org.das2.qds.QDataSet,MutablePropertyDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=copyIndexedProperties&unscoped_q=copyIndexedProperties">search</a>

***
<a name="copyProperties(org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=copyProperties&unscoped_q=copyProperties">search</a>

***
<a name="copysign(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=copysign&unscoped_q=copysign">search</a>

<a name="copysign(java.lang.Object,java.lang.Object)"></a>
***
<a name="cos(org.das2.qds.QDataSet)"></a>
# cos
cos( QDataSet ds ) &rarr; QDataSet

element-wise cos.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cos&unscoped_q=cos">search</a>

<a name="cos(java.lang.Object)"></a>
***
<a name="cosh(org.das2.qds.QDataSet)"></a>
# cosh
cosh( QDataSet ds ) &rarr; QDataSet

element-wise cosh.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cosh&unscoped_q=cosh">search</a>

<a name="cosh(java.lang.Object)"></a>
***
<a name="createEvent(String,int,String)"></a>
# createEvent
createEvent( java.lang.String timeRange, int rgbcolor, java.lang.String annotation ) &rarr; QDataSet

tool for creating ad-hoc events datasets.

### Parameters:
timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue),
<br>annotation - label for event, possibly including granny codes.

### Returns:
a rank 2 QDataSet with [[ startTime, stopTime, rgbColor, annotation  ]]

### Examples:
<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search</a>

***
<a name="createEvent(org.das2.qds.QDataSet,String,int,String)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search</a>

***
<a name="createEvent(org.das2.qds.QDataSet,DatumRange,int,String)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search</a>

***
<a name="createEvents(org.das2.qds.QDataSet)"></a>
# createEvents
createEvents( QDataSet vds ) &rarr; QDataSet

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.

### Returns:
rank 2 QDataSet [ index; 4( time, stopTime, rgbColor, label ) ]

### Examples:
<a href="https://github.com/autoplot/dev/search?q=createEvents&unscoped_q=createEvents">search</a>

***
<a name="createEvents(org.das2.qds.QDataSet,Color)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=createEvents&unscoped_q=createEvents">search</a>

***
<a name="cubicRoot(org.das2.qds.QDataSet)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cubicRoot&unscoped_q=cubicRoot">search</a>

***
<a name="cubicRoot(double,double,double,double)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cubicRoot&unscoped_q=cubicRoot">search</a>

***
<a name="cumulativeMax(org.das2.qds.QDataSet)"></a>
# cumulativeMax
cumulativeMax( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the maximum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative maximum

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cumulativeMax&unscoped_q=cumulativeMax">search</a>

***
<a name="cumulativeMin(org.das2.qds.QDataSet)"></a>
# cumulativeMin
cumulativeMin( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the minimum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative minimum

### Examples:
<a href="https://github.com/autoplot/dev/search?q=cumulativeMin&unscoped_q=cumulativeMin">search</a>

***
<a name="dataIntersection(int[],int[])"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=dataIntersection&unscoped_q=dataIntersection">search</a>

***
<a name="dataIntersection(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# dataIntersection
dataIntersection( QDataSet tE, QDataSet tB ) &rarr; QDataSet

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
tE - a bunch of values.
<br>tB - a bunch of values.

### Returns:
the set of values found in both.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dataIntersection&unscoped_q=dataIntersection">search</a>

***
<a name="dataset(java.lang.Object)"></a>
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

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dataset&unscoped_q=dataset">search</a>

***
<a name="dataset(java.lang.Object,Units)"></a>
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
### Examples:
<a href="https://github.com/autoplot/dev/search?q=dataset&unscoped_q=dataset">search</a>

***
<a name="datum(java.lang.Object)"></a>
# datum
datum( java.lang.Object arg0 ) &rarr; Datum

coerce Java objects like numbers and strings into a Datum.
 This is introduced to mirror the useful Jython dataset command.  This is a nasty business that
 is surely going to cause all sorts of problems, so we should do it all in one place.
 See http://jfaden.net:8080/hudson/job/autoplot-test029/
 This supports:<ul>
   <li>int, float, double, etc to Rank 0 datasets
   <li>Strings to rank 0 datasets with units ("5 s" or "2014-01-01T00:00")
   <li>rank 0 datasets 
 </ul>

### Parameters:
arg0 - null,QDataSet,Number,Datum, or String.

### Returns:
Datum

### Examples:
<a href="https://github.com/autoplot/dev/search?q=datum&unscoped_q=datum">search</a>

***
<a name="datumRange(java.lang.Object)"></a>
# datumRange
datumRange( java.lang.Object arg0 ) &rarr; DatumRange

coerce Java objects like arrays and strings into a DatumRange.
 This is introduced to mirror the useful Jython dataset command.  This is a nasty business that
 is surely going to cause all sorts of problems, so we should do it all in one place.
 See http://jfaden.net:8080/hudson/job/autoplot-test029/
 This supports:<ul>
   <li>2-element rank 1 QDataSet
   <li>Strings like ("5 to 15 s" or "2014-01-01")
   <li>2-element arrays and lists
 </ul>

### Parameters:
arg0 - null, QDataSet, String, array or List.

### Returns:
DatumRange

### Examples:
<a href="https://github.com/autoplot/dev/search?q=datumRange&unscoped_q=datumRange">search</a>

***
<a name="dblarr(int)"></a>
# dblarr
dblarr( int len0 ) &rarr; QDataSet

create a rank 1 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.

### Returns:
rank 1 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>#zeros(int)</a> <br>
<a href='#fltarr(int)'>#fltarr(int)</a> <br>
<a href='#bytarr(int)'>#bytarr(int)</a> <br>
<a href='#shortarr(int)'>#shortarr(int)</a> <br>
<a href='#intarr(int)'>#intarr(int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search</a>

***
<a name="dblarr(int,int)"></a>
# dblarr
dblarr( int len0, int len1 ) &rarr; QDataSet

create a rank 2 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
rank 2 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>#zeros(int)</a> <br>
<a href='#fltarr(int)'>#fltarr(int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search</a>

***
<a name="dblarr(int,int,int)"></a>
# dblarr
dblarr( int len0, int len1, int len2 ) &rarr; QDataSet

create a rank 3 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
rank 3 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>#zeros(int)</a> <br>
<a href='#fltarr(int)'>#fltarr(int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search</a>

***
<a name="decimate(org.das2.qds.QDataSet)"></a>
# decimate
decimate( QDataSet ds ) &rarr; QDataSet

reduce the size of the data by keeping every 10th measurement.

### Parameters:
ds - a qube dataset.

### Returns:
a decimated qube dataset.

### See Also:
<a href='#decimate(org.das2.qds.QDataSet, int)'>#decimate(org.das2.qds.QDataSet, int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search</a>

***
<a name="decimate(org.das2.qds.QDataSet,int)"></a>
# decimate
decimate( QDataSet ds, int m ) &rarr; QDataSet

reduce the size of the data by keeping every nth measurement (subsample).

### Parameters:
ds - rank 1 or more dataset.
<br>m - the decimation factor, e.g. 2 is every other measurement.

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search</a>

***
<a name="decimate(org.das2.qds.QDataSet,int,int)"></a>
# decimate
decimate( QDataSet ds, int m, int n ) &rarr; QDataSet

reduce the size of the data by keeping every nth measurement (subsample).

### Parameters:
ds - rank 1 or more dataset.
<br>m - the decimation factor for the zeroth index, e.g. 2 is every other measurement.
<br>n - the decimation factor for the first index, e.g. 2 is every other measurement.

### Returns:
new dataset which is ds.length()/m by ds.length(0)/n.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search</a>

***
<a name="dependsOn(org.das2.qds.QDataSet,int,org.das2.qds.QDataSet)"></a>
# dependsOn
dependsOn( QDataSet ds, int dim, QDataSet dep ) &rarr; MutablePropertyDataSet

declare that the dataset is a dependent parameter of an independent parameter.
 This isolates the QDataSet semantics, and verifies correctness.  See also link(x,y).

### Parameters:
ds - the dataset
<br>dim - dimension to declare dependence: 0,1,2.
<br>dep - the independent dataset.

### Returns:
the dataset, which may be a copy if the data was not mutable.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dependsOn&unscoped_q=dependsOn">search</a>

***
<a name="detrend(org.das2.qds.QDataSet,int)"></a>
# detrend
detrend( QDataSet yy, int size ) &rarr; QDataSet

remove D/C and low-frequency components from the data by subtracting
 out the smoothed data with a boxcar of the given size.  Points on the 
 end are zero.

### Parameters:
yy - rank 1 dataset
<br>size - size of the boxcar

### Returns:
dataset

### Examples:
<a href="https://github.com/autoplot/dev/search?q=detrend&unscoped_q=detrend">search</a>

<a name="detrend(java.lang.Object,int)"></a>
***
<a name="diff(org.das2.qds.QDataSet)"></a>
# diff
diff( QDataSet ds ) &rarr; QDataSet

return array that is the differences between each successive pair in the dataset.
 Result[i]= ds[i+1]-ds[i], so that for an array with N elements, an array with
 N-1 elements is returned.  When the data has a DEPEND_0, the result
 will have a DEPEND_0 which contains the average of the corresponding points.

### Parameters:
ds - a rank 1 dataset with N elements.

### Returns:
a rank 1 dataset with N-1 elements.

### See Also:
<a href='#accum(org.das2.qds.QDataSet)'>#accum(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=diff&unscoped_q=diff">search</a>

<a name="diff(java.lang.Object)"></a>
***
<a name="dimensionCount(org.das2.qds.QDataSet)"></a>
# dimensionCount
dimensionCount( QDataSet dss ) &rarr; int

returns the number of physical dimensions of a dataset.
 <ul>
 <li>JOIN, BINS   do not increase dataset dimensionality.
 <li>DEPEND       increases dimensionality by dimensionality of DEPEND ds.
 <li>BUNDLE       increases dimensionality by N, where N is the number of bundled datasets.
 </ul>
 Note this includes implicit dimensions taken by the primary dataset:
 <ul>
   <li>Z(time,freq)&rarr;3
   <li>rand(20,20)&rarr;3
   <li>B_gsm(20,[X,Y,Z])&rarr;4
 </ul>

### Parameters:
dss - the dataset

### Returns:
the number of dimensions occupied by the data.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dimensionCount&unscoped_q=dimensionCount">search</a>

***
<a name="dindgen(int)"></a>
# dindgen
dindgen( int len0 ) &rarr; QDataSet

returns rank 1 dataset with values [0.,1.,2.,...]

### Parameters:
len0 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search</a>

***
<a name="dindgen(int,int)"></a>
# dindgen
dindgen( int len0, int len1 ) &rarr; QDataSet

returns rank 2 dataset with values increasing [ [0.,1.,2.], [ 3.,4.,5.] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search</a>

***
<a name="dindgen(int,int,int)"></a>
# dindgen
dindgen( int len0, int len1, int len2 ) &rarr; QDataSet

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search</a>

***
<a name="dindgen(int,int,int,int)"></a>
# dindgen
dindgen( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

returns rank 4 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search</a>

***
<a name="distance(int,double,double)"></a>
# distance
distance( int len0, double c0, double r0 ) &rarr; QDataSet

return a table of distances d[len0] to the indeces c0; in units of r0.
 This is motivated by a need for more interesting datasets for testing.

### Parameters:
len0 - the length of the dataset
<br>c0 - the center point 0
<br>r0 - the units to normalize in the 0 direction

### Returns:
rank 2 table

### Examples:
<a href="https://github.com/autoplot/dev/search?q=distance&unscoped_q=distance">search</a>

***
<a name="distance(int,int,double,double,double,double)"></a>
# distance
distance( int len0, int len1, double c0, double c1, double r0, double r1 ) &rarr; QDataSet

return a table of distances d[len0,len1] to the indeces c0,c1; in units of r0, r1.
 This is motivated by a need for more interesting datasets for testing.

### Parameters:
len0 - the length of the dataset
<br>len1 - the length of each row of the dataset
<br>c0 - the center point 0
<br>c1 - the center point 1
<br>r0 - the units to normalize in the 0 direction
<br>r1 - the units to normalize in the 1 direction

### Returns:
rank 2 table

### Examples:
<a href="https://github.com/autoplot/dev/search?q=distance&unscoped_q=distance">search</a>

***
<a name="div(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# div
div( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise div of two datasets with compatible geometry.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=div&unscoped_q=div">search</a>

<a name="div(java.lang.Object,java.lang.Object)"></a>
***
<a name="divide(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# divide
divide( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise divide of two datasets with compatible geometry.  Either
 ds1 or ds2 should be dimensionless, or the units be convertible.
 TODO: units improvements.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
the ds1/ds2

### Examples:
<a href="https://github.com/autoplot/dev/search?q=divide&unscoped_q=divide">search</a>

<a name="divide(java.lang.Object,java.lang.Object)"></a>
***
<a name="divp(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# divp
divp( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

This div goes with modp, where -18 divp 10 = -2 and -18 modp 10 = 8.
 the div operator always goes towards zero, but divp always goes to
 the more negative number so the remainder is positive.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=divp&unscoped_q=divp">search</a>

<a name="divp(java.lang.Object,java.lang.Object)"></a>
***
<a name="ellipse(double,double)"></a>
# ellipse
ellipse( double xwidth, double ywidth ) &rarr; QDataSet

return a dataset with X and Y forming a ellipse, introduced as a convenient way to indicate 
 planet location of any planet, according to Masafumi.

### Parameters:
xwidth - 
<br>ywidth - 

### Returns:
QDataSet that when plotted is an ellipse.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=ellipse&unscoped_q=ellipse">search</a>

***
<a name="ensureMonotonic(org.das2.qds.QDataSet)"></a>
# ensureMonotonic
ensureMonotonic( QDataSet ds ) &rarr; QDataSet

possibly sort the data where the DEPEND_0 tags are
 monotonically increasing.  If the data is already monotonic,
 then nothing is done to the data.

### Parameters:
ds - the dataset

### Returns:
the dataset, sorted if necessary.

### See Also:
<a href='DataSetUtil#isMonotonic'>DataSetUtil#isMonotonic</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=ensureMonotonic&unscoped_q=ensureMonotonic">search</a>

***
<a name="ensureMonotonicAndIncreasingWithFill(org.das2.qds.QDataSet)"></a>
# ensureMonotonicAndIncreasingWithFill
ensureMonotonicAndIncreasingWithFill( QDataSet ds ) &rarr; QDataSet

Return data where the DEPEND_0 tags are 
 monotonically increasing and non repeating. Instead of sorting the data, simply replace repeat records with
 a fill record.

### Parameters:
ds - the dataset

### Returns:
the dataset, sorted if necessary.
 TODO: It's surprising that monotonic doesn't imply non-repeating, and this really needs to be revisited.

### See Also:
<a href='DataSetUtil#isMonotonicAndIncreasingQuick'>DataSetUtil#isMonotonicAndIncreasingQuick</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=ensureMonotonicAndIncreasingWithFill&unscoped_q=ensureMonotonicAndIncreasingWithFill">search</a>

***
<a name="eq(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# eq
eq( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
rank n or m dataset.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=eq&unscoped_q=eq">search</a>

<a name="eq(java.lang.Object,java.lang.Object)"></a>
***
<a name="equalProperties(java.util.Map,java.util.Map)"></a>
# equalProperties
equalProperties( java.util.Map m1, java.util.Map m2 ) &rarr; java.util.HashMap

returns the subset of two groups of properties that are equal, so these
 may be preserved through operations.

### Parameters:
m1 - map of dataset properties, including DEPEND properties.
<br>m2 - map of dataset properties, including DEPEND properties.

### Returns:
the subset of two groups of properties that are equal

### Examples:
<a href="https://github.com/autoplot/dev/search?q=equalProperties&unscoped_q=equalProperties">search</a>

***
<a name="equivalent(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# equivalent
equivalent( QDataSet ds1, QDataSet ds2 ) &rarr; boolean

returns true iff the dataset values are equivalent.  Note this
 may promote rank, etc.  If the two datasets have enumerations, then we 
 create datums and check .equals.  This does not check TITLE, etc,  
 just that the units and values are equal.

### Parameters:
ds1 - the first dataset
<br>ds2 - the second dataset

### Returns:
true if the dataset values are equivalent.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=equivalent&unscoped_q=equivalent">search</a>

***
<a name="eventsConjunction(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# eventsConjunction
eventsConjunction( QDataSet tE, QDataSet tB ) &rarr; QDataSet

return an events list of when events are found in both events lists. 
 (This might have been better called "eventsIntersection")

### Parameters:
tE - rank 2 canonical events list
<br>tB - rank 2 canonical events list

### Returns:
rank 2 canonical events list

### See Also:
<a href='Schemes#eventsList()'>Schemes#eventsList()</a> <br>
<a href='#dataIntersection(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#dataIntersection(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=eventsConjunction&unscoped_q=eventsConjunction">search</a>

***
<a name="exp(org.das2.qds.QDataSet)"></a>
# exp
exp( QDataSet ds ) &rarr; QDataSet

element-wise exponentiate e**x.

### Parameters:
ds - the dataset

### Returns:
dataset of the same geometry

### Examples:
<a href="https://github.com/autoplot/dev/search?q=exp&unscoped_q=exp">search</a>

<a name="exp(java.lang.Object)"></a>
***
<a name="exp10(org.das2.qds.QDataSet)"></a>
# exp10
exp10( QDataSet ds ) &rarr; QDataSet

element-wise exponentiate 10**x.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=exp10&unscoped_q=exp10">search</a>

<a name="exp10(java.lang.Object)"></a>
***
<a name="expandToFillGaps(org.das2.qds.QDataSet)"></a>
# expandToFillGaps
expandToFillGaps( QDataSet ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=expandToFillGaps&unscoped_q=expandToFillGaps">search</a>

***
<a name="expandToFillGaps(org.das2.qds.QDataSet,double)"></a>
# expandToFillGaps
expandToFillGaps( QDataSet ds, double factor ) &rarr; QDataSet

Special function by the RPW Group at U. Iowa, which reassigns timetags so the small waveform 
 packets are visible, or bursty spectrograms are more easily viewed.

### Parameters:
ds - 
<br>factor - duty cycle factor (0.5=50% duty cycle)

### Returns:
QDataSet

### See Also:
<a href='#expandWaveform(org.das2.qds.QDataSet)'>#expandWaveform(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=expandToFillGaps&unscoped_q=expandToFillGaps">search</a>

***
<a name="expandWaveform(org.das2.qds.QDataSet)"></a>
# expandWaveform
expandWaveform( QDataSet ds ) &rarr; QDataSet

special function needed by the RPW Group at U. Iowa, which reassigns timetags so the small waveform 
 packets are visible.

### Parameters:
ds - rank 2 waveform

### Returns:
QDataSet

### See Also:
<a href='Schemes#rank2Waveform()'>Schemes#rank2Waveform()</a> <br>
<a href='#expandToFillGaps(org.das2.qds.QDataSet)'>#expandToFillGaps(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=expandWaveform&unscoped_q=expandWaveform">search</a>

***
<a name="expm1(org.das2.qds.QDataSet)"></a>
# expm1
expm1( QDataSet ds ) &rarr; QDataSet

Returns <i>e</i><sup>x</sup>&nbsp;-1.  Note that for values of
 <i>x</i> near 0, the exact sum of
 <code>expm1(x)</code>&nbsp;+&nbsp;1 is much closer to the true
 result of <i>e</i><sup>x</sup> than <code>exp(x)</code>.

### Parameters:
ds - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=expm1&unscoped_q=expm1">search</a>

<a name="expm1(java.lang.Object)"></a>
***
<a name="extent(org.das2.qds.QDataSet)"></a>
# extent
extent( QDataSet ds ) &rarr; QDataSet

returns a two element, rank 1 dataset containing the extent of the data.
 Note this accounts for DELTA_PLUS, DELTA_MINUS properties.
 Note this accounts for BIN_PLUS, BIN_MINUS properties.
 The property QDataSet.SCALE_TYPE is set to lin or log.
 The property count is set to the number of valid measurements.
 TODO: this could use MONOTONIC, but it doesn't.  DELTA_PLUS, DELTA_MINUS make that more difficult.

### Parameters:
ds - 

### Returns:
two element, rank 1 "bins" dataset.

### See Also:
<a href='DataSetUtil#rangeOfMonotonic(org.das2.qds.QDataSet)'>DataSetUtil#rangeOfMonotonic(org.das2.qds.QDataSet)</a> <br>
<a href='AutoRangeUtil#simpleRange in Autoplot.'>AutoRangeUtil#simpleRange in Autoplot.</a> in Autoplot.<br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search</a>

***
<a name="extent(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# extent
extent( QDataSet ds, QDataSet range ) &rarr; QDataSet

returns a two element, rank 1 dataset containing the extent (min to max) of the data.
 Note this accounts for DELTA_PLUS, DELTA_MINUS properties.  
 Note this accounts for BIN_PLUS, BIN_MINUS properties.
 If no valid data is found then [fill,fill] is returned.
 The property QDataSet.SCALE_TYPE is set to lin or log.
 The property count is set to the number of valid measurements.
 2010-10-14: add branch for monotonic datasets.

### Parameters:
ds - the dataset to measure the extent
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
two element, rank 1 "bins" dataset.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search</a>

***
<a name="extent(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# extent
extent( QDataSet ds, QDataSet wds, QDataSet range ) &rarr; QDataSet

returns a two element, rank 1 dataset containing the extent (min to max) of the data, allowing an external
 evaluation of the weightsDataSet.  If no valid data is found then [fill,fill] is returned.

### Parameters:
ds - the dataset to measure the extent rank 1 or rank 2 bins
<br>wds - a weights dataset, containing zero where the data is not valid, positive non-zero otherwise.  If null, then all finite data is treated as valid.
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
two element, rank 1 "bins" dataset.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search</a>

***
<a name="extent445(org.das2.qds.QDataSet)"></a>
# extent445
extent445( QDataSet ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=extent445&unscoped_q=extent445">search</a>

***
<a name="extentSimple(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# extentSimple
extentSimple( QDataSet ds, QDataSet wds, QDataSet range ) &rarr; QDataSet

like extent, but does not account for DELTA_PLUS, DELTA_MINUS,
 BIN_PLUS, BIN_MINUS, BIN_MIN or BIN_MAX properties.  This was introduced to provide
 a fast way to identify constant datasets and the extent that non-constant 
 datasets vary.

### Parameters:
ds - the dataset to measure the extent rank 1 or rank 2 bins
<br>wds - a weights dataset, containing zero where the data is not valid, positive non-zero otherwise.  If null, then all finite data is treated as valid.
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
two element, rank 1 "bins" dataset.

### See Also:
<a href='#extent(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#extent(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=extentSimple&unscoped_q=extentSimple">search</a>

***
<a name="extentSimple(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# extentSimple
extentSimple( QDataSet ds, QDataSet range ) &rarr; QDataSet

This is introduced to study effect of 
 https://sourceforge.net/p/autoplot/feature-requests/445/
 Do not use this in scripts!!!
 This is very interesting:

 Ops.extent: 53ms
 simpleRange: 77ms
 study445FastRange: 4ms
 
 Ops.extent: 76ms 
 simpleRange: 114ms 
 study445FastRange: 12ms
 
 This is likely showing that DataSetIterator is slow...

### Parameters:
ds - the dataset
<br>range - null, or rank 1 bins dataset

### Returns:
rank 1, two-element range, or when all data is fill result[0] will be Double.POSITIVE_INFINITY.

### See Also:
<a href='#extentSimple(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>#extentSimple(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=extentSimple&unscoped_q=extentSimple">search</a>

***
<a name="fft(org.das2.qds.QDataSet)"></a>
# fft
fft( QDataSet ds ) &rarr; QDataSet

Performs an FFT on the provided rank 1 dataset.  A rank 2 dataset of 
 complex numbers is returned.  The data must not contain fill and
 must be uniformly spaced.  DEPEND_0 is used to identify frequencies
 if available.

### Parameters:
ds - a rank 1 dataset.

### Returns:
a rank 2 dataset of complex numbers.

### See Also:
<a href='Schemes#rank2ComplexNumbers()'>Schemes#rank2ComplexNumbers()</a> <br>
<a href='Ops#ifft(org.das2.qds.QDataSet)'>Ops#ifft(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=fft&unscoped_q=fft">search</a>

***
<a name="fft(org.das2.qds.QDataSet,org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# fft
fft( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon ) &rarr; QDataSet

perform ffts on the waveform as we do with fftPower, but keep real and
 imaginary components.

### Parameters:
ds - the waveform rank 1,2,or 3 dataset.
<br>window - the window function, like ones(1024) or windowFunction( FFTFilterType.Hanning, 1024 ).  This is used to infer window size.
<br>stepFraction - step this fraction of the window size.  1 is no overlap, 2 is 50% overlap, 4 is 75% overlap, etc.
<br>mon - progress monitor.

### Returns:
result[ntime,nwindow,2]

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fft&unscoped_q=fft">search</a>

***
<a name="fftFilter(org.das2.qds.QDataSet,int,Ops.FFTFilterType)"></a>
# fftFilter
fftFilter( QDataSet ds, int len, org.das2.qds.ops.Ops.FFTFilterType filt ) &rarr; QDataSet

Apply windows to the data to prepare for FFT.  The data is reformed into a rank 2 dataset [N,len].
 The filter is applied to the data to remove noise caused by the discontinuity.
 This is deprecated, and windowFunction should be used so that the filter
 is applied to records just before each fft is performed to save space.

### Parameters:
ds - rank 1, 2, or 3 data
<br>len - size of the window.
<br>filt - FFTFilterType.Hanning or FFTFilterType.TenPercentEdgeCosine

### Returns:
data[N,len] with the window applied.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftFilter&unscoped_q=fftFilter">search</a>

***
<a name="fftPower(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# fftPower
fftPower( QDataSet ds, int len, ProgressMonitor mon ) &rarr; QDataSet

create a power spectrum on the dataset by breaking it up and
 doing FFTs on each segment.  A unity (or "boxcar") window is used.

 data may be rank 1, rank 2, or rank 3.

 Looks for DEPEND_1.USER_PROPERTIES.FFT_Translation, which should
 be a rank 0 or rank 1 QDataSet.  If it is rank 1, then it should correspond
 to the DEPEND_0 dimension.

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len
<br>len - the number of elements to have in each fft.
<br>mon - a ProgressMonitor for the process

### Returns:
rank 2 FFT spectrum

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search</a>

***
<a name="fftPower(org.das2.qds.QDataSet,org.das2.qds.QDataSet,ProgressMonitor)"></a>
# fftPower
fftPower( QDataSet ds, QDataSet window, ProgressMonitor mon ) &rarr; QDataSet

perform the fft with the window, using no overlap.

### Parameters:
ds - rank 1,2 or 3 waveform dataset.
<br>window - the window
<br>mon - a ProgressMonitor for the process

### Returns:
rank 2 fft spectrum

### See Also:
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)</a> <br>
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search</a>

***
<a name="fftPower(org.das2.qds.QDataSet,int,int,String,ProgressMonitor)"></a>
# fftPower
fftPower( QDataSet ds, int windowLen, int stepFraction, java.lang.String windowName, ProgressMonitor mon ) &rarr; QDataSet

fftPower that matches the filter call (|fftPower(ds,len,stepFraction,windowName)).

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len
<br>windowLen - the length of the window.
<br>stepFraction - size, expressed as a fraction of the length (1 for no slide, 2 for half steps, 4 for quarters)
<br>windowName - name for the window, including "Hanning" "Hann" "TenPercentEdgeCosine", "Unity", "Boxcar"
<br>mon - a ProgressMonitor for the process

### Returns:
rank 2 fft spectrum

### See Also:
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search</a>

***
<a name="fftPower(org.das2.qds.QDataSet,org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# fftPower
fftPower( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon ) &rarr; QDataSet

create a power spectrum on the dataset by breaking it up and
 doing FFTs on each segment.

 data may be rank 1, rank 2, or rank 3.

 Looks for DEPEND_1.USER_PROPERTIES.FFT_Translation, which should
 be a rank 0 or rank 1 QDataSet.  If it is rank 1, then it should correspond
 to the DEPEND_0 dimension.  This is used to indicate that the waveform
 collected with respect to a carrier tone, and the result should be translated.

 No normalization is done with non-unity windows.  TODO: This probably should be done.  
 I verified this is not done, see 
 sftp://jbf@jfaden.net/home/jbf/ct/autoplot/script/bugs/1317/testWindowFunctionNormalization.jy

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len, rank 3 with the same cadence, or rank 1.
<br>window - window to apply to the data before performing FFT (Hann,Unity,etc.)
<br>stepFraction - size, expressed as a fraction of the length (1 for no slide, 2 for half steps, 4 for quarters)
<br>mon - a ProgressMonitor for the process

### Returns:
rank 2 FFT spectrum, or rank 3 if the rank 3 input has differing cadences.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search</a>

***
<a name="fftPower(org.das2.qds.QDataSet)"></a>
# fftPower
fftPower( QDataSet ds ) &rarr; QDataSet

returns the power spectrum of the waveform.  Positive frequencies
 are returned for DEPEND_0, and square of the magnitude is returned for
 the values.

### Parameters:
ds - rank 1 waveform or rank 2 array of waveforms

### Returns:
rank 1 dataset, or rank 2 for rank 2 input.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search</a>

***
<a name="fftPowerMultiThread(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# fftPowerMultiThread
fftPowerMultiThread( QDataSet ds, int len, ProgressMonitor mon ) &rarr; QDataSet

Experiment with multi-threaded FFTPower function.  This breaks up the task into four independent tasks
 that can be run in parallel.

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len
<br>len - the number of elements to have in each fft.
<br>mon - a ProgressMonitor for the process

### Returns:
rank 2 FFT spectrum

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftPowerMultiThread&unscoped_q=fftPowerMultiThread">search</a>

***
<a name="fftWindow(org.das2.qds.QDataSet,int)"></a>
# fftWindow
fftWindow( QDataSet ds, int len ) &rarr; QDataSet

perform ffts on the rank 1 dataset to make a rank2 spectrogram.

### Parameters:
ds - rank 1 dataset
<br>len - the window length

### Returns:
rank 2 dataset.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fftWindow&unscoped_q=fftWindow">search</a>

***
<a name="findex(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# findex
findex( QDataSet uu, QDataSet vv ) &rarr; QDataSet

returns the "floating point index" of each element of vv within the monotonically
 increasing dataset uu.  This handy number is the index of the lower bound plus the
 fractional position between the two bounds.  For example, findex([100,110,120],111.2) is
 1.12 because it is just after the 1st element (110) and is 12% of the way from 110 to 120.
 The result dataset will have the same geometry as vv.  The result will be negative
 when the element of vv is below the smallest element of uu.  The result will be greater
 than or equal to the length of uu minus one when it is greater than all elements.
 When the monotonic dataset contains repeat values, the index of the first is returned.

 Paul Ricchiazzi wrote this routine first for IDL as a fast replacement for the interpol routine, but
 it is useful in other situations as well.

### Parameters:
uu - rank 1 monotonically increasing dataset, non-repeating, containing no fill values.
<br>vv - rank N dataset with values in the same physical dimension as uu.  Fill is allowed.

### Returns:
rank N dataset with the same geometry as vv.  It will have DEPEND_0=vv when vv is rank 1.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=findex&unscoped_q=findex">search</a>

<a name="findex(java.lang.Object,java.lang.Object)"></a>
***
<a name="findgen(int)"></a>
# findgen
findgen( int len0 ) &rarr; QDataSet

returns rank 1 dataset with values [0.,1.,2.,...]

### Parameters:
len0 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search</a>

***
<a name="findgen(int,int)"></a>
# findgen
findgen( int len0, int len1 ) &rarr; QDataSet

returns rank 2 dataset with values increasing [ [0.,1.,2.], [ 3.,4.,5.] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search</a>

***
<a name="findgen(int,int,int)"></a>
# findgen
findgen( int len0, int len1, int len2 ) &rarr; QDataSet

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search</a>

***
<a name="findgen(int,int,int,int)"></a>
# findgen
findgen( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

returns rank 4 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search</a>

***
<a name="finite(org.das2.qds.QDataSet)"></a>
# finite
finite( QDataSet ds ) &rarr; QDataSet

returns 1 where the data is not NaN, Inf, etc  I needed this when I was working with
 the RBSP polar scatter script.  Note valid should be used to check for valid data, which
 also checks for NaN.

### Parameters:
ds - qdataset of any rank.

### Returns:
1 where the data is not Nan or Inf, 0 otherwise.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=finite&unscoped_q=finite">search</a>

***
<a name="flatten(org.das2.qds.QDataSet)"></a>
# flatten
flatten( QDataSet ds ) &rarr; QDataSet

flatten a rank N dataset, though currently rank 4 is not supported.
 The result for rank 2 is an n,3 dataset of [x,y,z], or if there are no tags, just [z].
 The last index will be the dependent variable, and the first indeces will
 be the independent variables sorted by dimension.

### Parameters:
ds - the rank N dataset (note only Rank 2 is supported for now).

### Returns:
rank 2 dataset bundle

### See Also:
<a href='org.das2.qds.DataSetOps#flattenRank2(org.das2.qds.QDataSet)'>org.das2.qds.DataSetOps#flattenRank2(org.das2.qds.QDataSet)</a> <br>
<a href='#grid(org.das2.qds.QDataSet)'>#grid(org.das2.qds.QDataSet)</a> <br>
<a href='#flattenWaveform(org.das2.qds.QDataSet)'>#flattenWaveform(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=flatten&unscoped_q=flatten">search</a>

***
<a name="flattenWaveform(org.das2.qds.QDataSet)"></a>
# flattenWaveform
flattenWaveform( QDataSet ds ) &rarr; QDataSet

flatten a rank 2 dataset where the y depend variable is just an offset from the xtag. 
 Note the new DEPEND_0 may have different units from ds.property(DEPEND_0).

### Parameters:
ds - rank 2 waveform with tags for DEPEND_0 and offsets for DEPEND_1

### Returns:
rank 1 waveform

### See Also:
<a href='#flatten(org.das2.qds.QDataSet)'>#flatten(org.das2.qds.QDataSet)</a> <br>
<a href='DataSetOps#flattenWaveform(org.das2.qds.QDataSet)'>DataSetOps#flattenWaveform(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=flattenWaveform&unscoped_q=flattenWaveform">search</a>

***
<a name="floor(org.das2.qds.QDataSet)"></a>
# floor
floor( QDataSet ds1 ) &rarr; QDataSet

element-wise floor function.

### Parameters:
ds1 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=floor&unscoped_q=floor">search</a>

<a name="floor(java.lang.Object)"></a>
***
<a name="fltarr(int)"></a>
# fltarr
fltarr( int len0 ) &rarr; QDataSet

create a dataset filled with zeros, stored in 4-byte floats.

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>#zeros(int)</a> <br>
<a href='#dblarr(int)'>#dblarr(int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search</a>

***
<a name="fltarr(int,int)"></a>
# fltarr
fltarr( int len0, int len1 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search</a>

***
<a name="fltarr(int,int,int)"></a>
# fltarr
fltarr( int len0, int len1, int len2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search</a>

***
<a name="gamma(double)"></a>
# gamma
gamma( double n ) &rarr; double

return the gamma function for numbers greater than 0.  This will 
 soon work for any number where gamma has a result (Apache Math v3 is needed for this).

### Parameters:
n - 

### Returns:
double

### Examples:
<a href="https://github.com/autoplot/dev/search?q=gamma&unscoped_q=gamma">search</a>

***
<a name="gamma(java.lang.Object)"></a>
# gamma
gamma( java.lang.Object n ) &rarr; QDataSet

return the gamma function for numbers greater than 0.  This will 
 soon work for any number where gamma has a result (Apache Math v3 is needed for this).

### Parameters:
n - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=gamma&unscoped_q=gamma">search</a>

***
<a name="ge(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# ge
ge( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns 1 where ds1&gt;=ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=ge&unscoped_q=ge">search</a>

<a name="ge(java.lang.Object,java.lang.Object)"></a>
***
<a name="getProperty(org.das2.qds.QDataSet,String)"></a>
# getProperty
getProperty( QDataSet ds, java.lang.String name ) &rarr; java.lang.Object

retrieve a property from the dataset.  This was introduced for use
 in the Data Mash Up tool.

### Parameters:
ds - the dataset
<br>name - the property name

### Returns:
the property or null (None) if the dataset doesn't have the property.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">search</a>

***
<a name="getQubeDimsForArray(java.lang.Object)"></a>
# getQubeDimsForArray
getQubeDimsForArray( java.lang.Object arg0 ) &rarr; int[]

return the length of each index of a n-D array.  In Java these are
 arrays of arrays, and no test is made to verify that the array is really
 a qube.  This was introduced when it appeared that Python/jpype was
 producing arrays without the getClass method.
 
 For example, if we have an array of 3 arrays, each having 5 elements, 
 then [ 3,5 ] is returned.

### Parameters:
arg0 - an array, or array of arrays, or array of array of arrays, etc.

### Returns:
the n dimensions of each index of the array.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=getQubeDimsForArray&unscoped_q=getQubeDimsForArray">search</a>

***
<a name="greaterOf(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# greaterOf
greaterOf( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns the greater of ds1 and ds2.
 If an element of ds1 or ds2 is fill, then the result is fill.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
the bigger of the two, in the units of ds1.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=greaterOf&unscoped_q=greaterOf">search</a>

<a name="greaterOf(java.lang.Object,java.lang.Object)"></a>
***
<a name="grid(org.das2.qds.QDataSet)"></a>
# grid
grid( QDataSet ds ) &rarr; QDataSet

Opposite of the flatten function, takes rank 2 bundle (x,y,z) and 
 makes a table from it z(x,y). This presumes that the rank 1 X and
 Y data contain repeating elements for the rows and columns of the grid.

### Parameters:
ds - rank 2 bundle of X,Y, and Z data.

### Returns:
rank 2 table.

### See Also:
<a href='#flatten(org.das2.qds.QDataSet)'>#flatten(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=grid&unscoped_q=grid">search</a>

***
<a name="gridIrregularY(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# gridIrregularY
gridIrregularY( QDataSet t, QDataSet y, QDataSet z, QDataSet ytags ) &rarr; QDataSet

This finds sweeps of Y and interpolates T->Y->Z to make a regular 
 spectrogram T,yTags->Z[T,yTags] 
 This function was once known as "LvT" because it was used to create a spectrogram
 of Flux(Time,Lshell) by interpolating along sweeps.

### Parameters:
t - the rank 1 x values (often time)
<br>y - the rank 1 y values (for example, L)
<br>z - the rank 1 z values at each y.
<br>ytags - the rank 1 y tags for the result.

### Returns:
the rank 2 spectrogram.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=gridIrregularY&unscoped_q=gridIrregularY">search</a>

***
<a name="gt(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# gt
gt( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns 1 where ds1&gt;ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=gt&unscoped_q=gt">search</a>

<a name="gt(java.lang.Object,java.lang.Object)"></a>
***
<a name="guessLabel(org.das2.qds.QDataSet)"></a>
# guessLabel
guessLabel( QDataSet ds ) &rarr; java.lang.String

get the label, using the NAME when LABEL is not available.

### Parameters:
ds - the dataset

### Returns:
the human-readable label.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=guessLabel&unscoped_q=guessLabel">search</a>

***
<a name="guessLabel(org.das2.qds.QDataSet,String)"></a>
# guessLabel
guessLabel( QDataSet ds, java.lang.String deft ) &rarr; java.lang.String

get the label, using the NAME when LABEL is not available.

### Parameters:
ds - the dataset
<br>deft - the default label to use.

### Returns:
the human-readable label.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=guessLabel&unscoped_q=guessLabel">search</a>

***
<a name="guessName(org.das2.qds.QDataSet)"></a>
# guessName
guessName( QDataSet ds ) &rarr; java.lang.String

guess a name for the dataset, looking for NAME and then safeName(LABEL).  The
 result will be a Java-style identifier suitable for the variable.

### Parameters:
ds - the dataset

### Returns:
the name or null if there is no NAME or LABEL

### Examples:
<a href="https://github.com/autoplot/dev/search?q=guessName&unscoped_q=guessName">search</a>

***
<a name="guessName(org.das2.qds.QDataSet,String)"></a>
# guessName
guessName( QDataSet ds, java.lang.String deft ) &rarr; java.lang.String

guess a name for the dataset, looking for NAME and then safeName(LABEL).  The
 result will be a Java-style identifier suitable for the variable.

### Parameters:
ds - the dataset
<br>deft - the default name to use.

### Returns:
the name, or deft if there is no NAME or LABEL.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=guessName&unscoped_q=guessName">search</a>

***
<a name="hanning(org.das2.qds.QDataSet,int)"></a>
# hanning
hanning( QDataSet ds, int len ) &rarr; QDataSet

Apply Hanning (Hann) windows to the data to prepare for FFT.  The 
 data is reformed into a rank 2 dataset [N,len].  Hanning windows taper 
 the ends of the interval to remove noise caused by the discontinuity.
 This is deprecated, and windowFunction should be used.

### Parameters:
ds, - rank 1, 2, or 3 data
<br>len - 

### Returns:
data[N,len] with the hanning window applied.

### See Also:
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=hanning&unscoped_q=hanning">search</a>

***
<a name="hashcodes(org.das2.qds.QDataSet)"></a>
# hashcodes
hashcodes( QDataSet ds ) &rarr; QDataSet

return a rank 1 hashcodes of each record the dataset, with one hashcodes value for each record.  The 
 value of hashcodes should repeat if the record repeats.  
 
 NOTE: This is under-implemented and should not be used
 without understanding the code.

### Parameters:
ds - dataset with rank greater than 0.

### Returns:
rank 1 dataset.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=hashcodes&unscoped_q=hashcodes">search</a>

***
<a name="hilbert(org.das2.qds.QDataSet)"></a>
# hilbert
hilbert( QDataSet ds ) &rarr; QDataSet

Perform the Hilbert function on the rank 1 dataset, similar to
 the hilbert function in IDL and Matlab.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
ds[n,2], complex array

### See Also:
<a href='#hilbert(org.das2.qds.QDataSet)'>#hilbert(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=hilbert&unscoped_q=hilbert">search</a>

***
<a name="hilbertSciPy(org.das2.qds.QDataSet)"></a>
# hilbertSciPy
hilbertSciPy( QDataSet ds ) &rarr; QDataSet

Perform the Hilbert function on the rank 1 dataset, similar to
 the scipy.signal.hilbert function in SciPy.  The result is
 form differently than hilbert.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
ds[n,2], complex array

### See Also:
<a href='#hilbert(org.das2.qds.QDataSet)'>#hilbert(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=hilbertSciPy&unscoped_q=hilbertSciPy">search</a>

***
<a name="histogram(org.das2.qds.QDataSet,double,double,double)"></a>
# histogram
histogram( QDataSet ds, double min, double max, double binSize ) &rarr; QDataSet

returns a rank 1 dataset that is a histogram of the data.  Note there
 will also be in the properties:
   count, the total number of valid values.
   nonZeroMin, the smallest non-zero, positive number

### Parameters:
ds - rank N dataset
<br>min - the min of the first bin.  If min=-1 and max=-1, then automatically set the min and max.
<br>max - the max of the last bin.
<br>binSize - the size of each bin.

### Returns:
a rank 1 dataset with each bin's count.  DEPEND_0 indicates the bin locations.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search</a>

***
<a name="histogram(org.das2.qds.QDataSet,Datum,Datum,Datum)"></a>
# histogram
histogram( QDataSet ds, Datum min, Datum max, Datum binsize ) &rarr; QDataSet

returns a rank 1 dataset that is a histogram of the data.  Note there
 will also be in the properties:
   count, the total number of valid values.
   nonZeroMin, the smallest non-zero, positive number

### Parameters:
ds - rank N dataset
<br>min - the center of the first bin.  If min=-1 and max=-1, then automatically set the min and max.
<br>max - the center of the last bin.
<br>binsize - the size of each bin.

### Returns:
a rank 1 dataset with each bin's count.  DEPEND_0 indicates the bin locations.

### Examples:
<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search</a>

***
<a name="histogram(org.das2.qds.QDataSet,String,String,String)"></a>
# histogram
histogram( QDataSet ds, java.lang.String min, java.lang.String max, java.lang.String binsize ) &rarr; QDataSet

returns rank 1 dataset that is a histogram of the data.  This will use
 the units of ds to interpret min, max, and binsize.

### Parameters:
ds - rank N dataset
<br>min - the center of the first bin.  If min=-1 and max=-1, then automatically set the min and max.
<br>max - the center of the last bin.
<br>binsize - the size of each bin.

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search</a>

***
<a name="histogram(org.das2.qds.QDataSet,int)"></a>
# histogram
histogram( QDataSet ds, int binCount ) &rarr; QDataSet

returns a histogram of the dataset, based on the extent and scaletype of the data.

### Parameters:
ds - 
<br>binCount - number of bins

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search</a>

***
<a name="histogram2d(org.das2.qds.QDataSet,org.das2.qds.QDataSet,int[],org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# histogram2d
histogram2d( QDataSet x, QDataSet y, int[] bins, QDataSet xrange, QDataSet yrange ) &rarr; QDataSet

make a 2-D histogram of the data in x and y.  For example
<blockquote><pre>
x= randn(10000)+1
y= randn(10000)+4
zz= histogram2d( x,y, [30,30], dataset([0,8]), dataset([-2,6]) )
plot( zz )
</pre></blockquote>
 The result will be a rank 2 dataset with DEPEND_0 and DEPEND_1 indicating
 the bin locations.  If the xrange or yrange is dimensionless, then 
 use the units of x or y.

### Parameters:
x - the x values
<br>y - the y values
<br>bins - number of bins in x and y
<br>xrange - a rank 1 2-element bounds dataset, so that Units can be specified.
<br>yrange - a rank 1 2-element bounds dataset, so that Units can be specified.

### Returns:
a rank 2 dataset

### See Also:
<a href='#histogram(org.das2.qds.QDataSet, double, double, double)'>#histogram(org.das2.qds.QDataSet, double, double, double)</a> <br>
<a href='org.das2.qds.util.Reduction#histogram2D(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>org.das2.qds.util.Reduction#histogram2D(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=histogram2d&unscoped_q=histogram2d">search</a>

***
<a name="ifft(org.das2.qds.QDataSet)"></a>
# ifft
ifft( QDataSet ds ) &rarr; QDataSet

Performs an inverse FFT on the provided rank 2 dataset of complex numbers.  
 A rank 2 dataset of complex numbers is returned.

### Parameters:
ds - a rank 2 dataset.

### Returns:
a rank 2 dataset of complex numbers.

### See Also:
<a href='Ops#fft(org.das2.qds.QDataSet)'>Ops#fft(org.das2.qds.QDataSet)</a> <br>
### Examples:
<a href="https://github.com/autoplot/dev/search?q=ifft&unscoped_q=ifft">search</a>

***
<a name="ifft(org.das2.qds.QDataSet,org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# ifft
ifft( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon ) &rarr; QDataSet

create the inverse fft of the real and imaginary spec

### Parameters:
ds - rank 3 dataset of N,FFTLength,2
<br>window - 
<br>stepFraction - 
<br>mon - 

### Returns:
QDataSet

### Examples:
<a href="https://github.com/autoplot/dev/search?q=ifft&unscoped_q=ifft">search</a>
