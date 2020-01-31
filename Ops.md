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
<a href='Ops#magnitude(org.das2.qds.QDataSet)'>Ops#magnitude(QDataSet)</a> magnitude(ds), which preserves the sign.<br>

<a href="https://github.com/autoplot/dev/search?q=abs&unscoped_q=abs">search for examples</a>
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
<a href='#diff(org.das2.qds.QDataSet)'>diff(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=accum&unscoped_q=accum">search for examples</a>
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
<a href='#diff(org.das2.qds.QDataSet)'>diff(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=accum&unscoped_q=accum">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=acos&unscoped_q=acos">search for examples</a>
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
<a href='#addGen(org.das2.qds.QDataSet, org.das2.qds.QDataSet, java.util.Map)'>addGen(QDataSet, QDataSet, java.util.Map)</a> addGen, which shows how units are resolved.<br>

<a href="https://github.com/autoplot/dev/search?q=add&unscoped_q=add">search for examples</a>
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
<a href='#bitwiseAnd(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>bitwiseAnd(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=and&unscoped_q=and">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=appendEvents&unscoped_q=appendEvents">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=applyBinaryOp&unscoped_q=applyBinaryOp">search for examples</a>
<a name="applyBinaryOp(java.lang.Object,java.lang.Object,Ops.BinaryOp)"></a>
***
<a name="applyIndex(org.das2.qds.QDataSet,org.das2.qds.QDataSet,Number)"></a>
# applyIndex
applyIndex( QDataSet vv, QDataSet ds, Number fillValue ) &rarr; WritableDataSet

apply the indeces, checking for out-of-bounds values.

### Parameters:
vv - values to return, a rank 1, N-element dataset.
<br>ds - the indeces.
<br>fillValue - the value to use when the index is out-of-bounds.

### Returns:
data a dataset with the geometry of ds and the units of values.

### See Also:
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>subset(QDataSet, QDataSet)</a> subset, which does the same thing.<br>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>applyIndex(QDataSet, int, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search for examples</a>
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
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>subset(QDataSet, QDataSet)</a> subset, which does the same thing.<br>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>applyIndex(QDataSet, int, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search for examples</a>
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

<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=applyUnaryOp&unscoped_q=applyUnaryOp">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=asin&unscoped_q=asin">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=atan&unscoped_q=atan">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=atan2&unscoped_q=atan2">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=autoHistogram&unscoped_q=autoHistogram">search for examples</a>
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
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>within(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=binsWithin&unscoped_q=binsWithin">search for examples</a>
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
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>binsWithin(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=binsWithout&unscoped_q=binsWithout">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=bitwiseAnd&unscoped_q=bitwiseAnd">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=bitwiseOr&unscoped_q=bitwiseOr">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=bitwiseXor&unscoped_q=bitwiseXor">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=buckshotInterpolate&unscoped_q=buckshotInterpolate">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=buckshotInterpolate&unscoped_q=buckshotInterpolate">search for examples</a>
***
<a name="bundle(org.das2.qds.QDataSet)"></a>
# bundle
bundle( QDataSet ds ) &rarr; QDataSet

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
rank N+1 bundle dataset


<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search for examples</a>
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
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>join(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search for examples</a>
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
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>join(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search for examples</a>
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
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>join(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=butterworth&unscoped_q=butterworth">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=butterworth&unscoped_q=butterworth">search for examples</a>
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
<a href='#dblarr(int)'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">search for examples</a>
***
<a name="ceil(org.das2.qds.QDataSet)"></a>
# ceil
ceil( QDataSet ds1 ) &rarr; QDataSet

element-wise ceil function.

### Parameters:
ds1 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=ceil&unscoped_q=ceil">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=chirp&unscoped_q=chirp">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search for examples</a>
***
<a name="circle(org.das2.qds.QDataSet)"></a>
# circle
circle( QDataSet radius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
radius - rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search for examples</a>
***
<a name="circle(double)"></a>
# circle
circle( double dradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
dradius - 

### Returns:
QDataSet that when plotted is a circle.


<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search for examples</a>
***
<a name="circle(String)"></a>
# circle
circle( java.lang.String sradius ) &rarr; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
sradius - string parsed into rank 0 dataset

### Returns:
QDataSet that when plotted is a circle.


<a href="https://github.com/autoplot/dev/search?q=circle&unscoped_q=circle">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=clearWritable&unscoped_q=clearWritable">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=collapse0&unscoped_q=collapse0">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=collapse0&unscoped_q=collapse0">search for examples</a>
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
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=collapse0R4&unscoped_q=collapse0R4">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=collapse1&unscoped_q=collapse1">search for examples</a>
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
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=collapse1R4&unscoped_q=collapse1R4">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=collapse2&unscoped_q=collapse2">search for examples</a>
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
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=collapse2R4&unscoped_q=collapse2R4">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=collapse3&unscoped_q=collapse3">search for examples</a>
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
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>org.das2.qds.OperationsProcessor#sprocess(java.lang.String, QDataSet, org.das2.util.monitor.ProgressMonitor)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=collapse3R4&unscoped_q=collapse3R4">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=colorFromString&unscoped_q=colorFromString">search for examples</a>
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
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>complexMultiply(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=complexConj&unscoped_q=complexConj">search for examples</a>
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

<a href="https://github.com/autoplot/dev/search?q=complexDataset&unscoped_q=complexDataset">search for examples</a>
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
<a href='#complexConj(org.das2.qds.QDataSet)'>complexConj(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=complexMultiply&unscoped_q=complexMultiply">search for examples</a>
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
<a href='#merge(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>merge(QDataSet, QDataSet)</a> merge(ds1,ds2), which will interleave to preserve monotonic.<br>
<a href='#append(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>append(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=concatenate&unscoped_q=concatenate">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=contour&unscoped_q=contour">search for examples</a>
<a name="contour(java.lang.Object,java.lang.Object)"></a>
***
<a name="convertPropertyValue(org.das2.qds.QDataSet,String,java.lang.Object)"></a>
# convertPropertyValue
convertPropertyValue( QDataSet context, java.lang.String name, Object value ) &rarr; java.lang.Object

convert the object into the type needed for the property.

### Parameters:
context - the dataset to which we are assigning the value.
<br>name - the property name
<br>value - the value

### Returns:
the correct value.

### See Also:
<a href='org.autoplot.jythonsupport.PyQDataSet#convertPropertyValue'>org.autoplot.jythonsupport.PyQDataSet#convertPropertyValue</a> <br>

<a href="https://github.com/autoplot/dev/search?q=convertPropertyValue&unscoped_q=convertPropertyValue">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=convertUnitsTo&unscoped_q=convertUnitsTo">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=copyIndexedProperties&unscoped_q=copyIndexedProperties">search for examples</a>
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
<a href='DataSetUtil#getProperties(org.das2.qds.QDataSet)'>DataSetUtil#getProperties(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=copyProperties&unscoped_q=copyProperties">search for examples</a>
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
<a href='#signum'>signum</a> <br>
<a href='#negate'>negate</a> <br>

<a href="https://github.com/autoplot/dev/search?q=copysign&unscoped_q=copysign">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=cos&unscoped_q=cos">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=cosh&unscoped_q=cosh">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=createEvent&unscoped_q=createEvent">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=createEvents&unscoped_q=createEvents">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=createEvents&unscoped_q=createEvents">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=cubicRoot&unscoped_q=cubicRoot">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=cubicRoot&unscoped_q=cubicRoot">search for examples</a>
***
<a name="cumulativeMax(org.das2.qds.QDataSet)"></a>
# cumulativeMax
cumulativeMax( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the maximum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative maximum


<a href="https://github.com/autoplot/dev/search?q=cumulativeMax&unscoped_q=cumulativeMax">search for examples</a>
***
<a name="cumulativeMin(org.das2.qds.QDataSet)"></a>
# cumulativeMin
cumulativeMin( QDataSet ds ) &rarr; QDataSet

for each element i of ds, set the result[i] to the minimum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
the cumulative minimum


<a href="https://github.com/autoplot/dev/search?q=cumulativeMin&unscoped_q=cumulativeMin">search for examples</a>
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
<a href='#eventsConjunction(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>eventsConjunction(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=dataIntersection&unscoped_q=dataIntersection">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dataIntersection&unscoped_q=dataIntersection">search for examples</a>
***
<a name="dataset(java.lang.Object)"></a>
# dataset
dataset( Object arg0 ) &rarr; QDataSet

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


<a href="https://github.com/autoplot/dev/search?q=dataset&unscoped_q=dataset">search for examples</a>
***
<a name="dataset(java.lang.Object,Units)"></a>
# dataset
dataset( Object arg0, Units u ) &rarr; QDataSet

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

<a href="https://github.com/autoplot/dev/search?q=dataset&unscoped_q=dataset">search for examples</a>
***
<a name="datum(java.lang.Object)"></a>
# datum
datum( Object arg0 ) &rarr; Datum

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


<a href="https://github.com/autoplot/dev/search?q=datum&unscoped_q=datum">search for examples</a>
***
<a name="datumRange(java.lang.Object)"></a>
# datumRange
datumRange( Object arg0 ) &rarr; DatumRange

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


<a href="https://github.com/autoplot/dev/search?q=datumRange&unscoped_q=datumRange">search for examples</a>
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
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#fltarr(int)'>fltarr(int)</a> <br>
<a href='#bytarr(int)'>bytarr(int)</a> <br>
<a href='#shortarr(int)'>shortarr(int)</a> <br>
<a href='#intarr(int)'>intarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search for examples</a>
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
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#fltarr(int)'>fltarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search for examples</a>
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
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#fltarr(int)'>fltarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=dblarr&unscoped_q=dblarr">search for examples</a>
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
<a href='#decimate(org.das2.qds.QDataSet, int)'>decimate(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=decimate&unscoped_q=decimate">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dependsOn&unscoped_q=dependsOn">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=detrend&unscoped_q=detrend">search for examples</a>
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
<a href='#accum(org.das2.qds.QDataSet)'>accum(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=diff&unscoped_q=diff">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dimensionCount&unscoped_q=dimensionCount">search for examples</a>
***
<a name="dindgen(int)"></a>
# dindgen
dindgen( int len0 ) &rarr; QDataSet

returns rank 1 dataset with values [0.,1.,2.,...]

### Parameters:
len0 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=dindgen&unscoped_q=dindgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=distance&unscoped_q=distance">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=distance&unscoped_q=distance">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=div&unscoped_q=div">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=divide&unscoped_q=divide">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=divp&unscoped_q=divp">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=ellipse&unscoped_q=ellipse">search for examples</a>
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

<a href="https://github.com/autoplot/dev/search?q=ensureMonotonic&unscoped_q=ensureMonotonic">search for examples</a>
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

<a href="https://github.com/autoplot/dev/search?q=ensureMonotonicAndIncreasingWithFill&unscoped_q=ensureMonotonicAndIncreasingWithFill">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=eq&unscoped_q=eq">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=equalProperties&unscoped_q=equalProperties">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=equivalent&unscoped_q=equivalent">search for examples</a>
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
<a href='#dataIntersection(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>dataIntersection(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=eventsConjunction&unscoped_q=eventsConjunction">search for examples</a>
***
<a name="exp(org.das2.qds.QDataSet)"></a>
# exp
exp( QDataSet ds ) &rarr; QDataSet

element-wise exponentiate e**x.

### Parameters:
ds - the dataset

### Returns:
dataset of the same geometry


<a href="https://github.com/autoplot/dev/search?q=exp&unscoped_q=exp">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=exp10&unscoped_q=exp10">search for examples</a>
<a name="exp10(java.lang.Object)"></a>
***
<a name="expandToFillGaps(org.das2.qds.QDataSet)"></a>
# expandToFillGaps
expandToFillGaps( QDataSet ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=expandToFillGaps&unscoped_q=expandToFillGaps">search for examples</a>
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
<a href='#expandWaveform(org.das2.qds.QDataSet)'>expandWaveform(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=expandToFillGaps&unscoped_q=expandToFillGaps">search for examples</a>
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
<a href='#expandToFillGaps(org.das2.qds.QDataSet)'>expandToFillGaps(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=expandWaveform&unscoped_q=expandWaveform">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=expm1&unscoped_q=expm1">search for examples</a>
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
<a href='DataSetUtil#rangeOfMonotonic(org.das2.qds.QDataSet)'>DataSetUtil#rangeOfMonotonic(QDataSet)</a> <br>
<a href='AutoRangeUtil#simpleRange in Autoplot.'>AutoRangeUtil#simpleRange in Autoplot.</a> in Autoplot.<br>

<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">search for examples</a>
***
<a name="extent445(org.das2.qds.QDataSet)"></a>
# extent445
extent445( QDataSet ds ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=extent445&unscoped_q=extent445">search for examples</a>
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
<a href='#extent(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>extent(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=extentSimple&unscoped_q=extentSimple">search for examples</a>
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
<a href='#extentSimple(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>extentSimple(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=extentSimple&unscoped_q=extentSimple">search for examples</a>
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
<a href='Ops#ifft(org.das2.qds.QDataSet)'>Ops#ifft(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=fft&unscoped_q=fft">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fft&unscoped_q=fft">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftFilter&unscoped_q=fftFilter">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search for examples</a>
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
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>fftPower(QDataSet, QDataSet, int, org.das2.util.monitor.ProgressMonitor)</a> <br>
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search for examples</a>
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
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>fftPower(QDataSet, QDataSet, int, org.das2.util.monitor.ProgressMonitor)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftPowerMultiThread&unscoped_q=fftPowerMultiThread">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=fftWindow&unscoped_q=fftWindow">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=findex&unscoped_q=findex">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=findgen&unscoped_q=findgen">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=finite&unscoped_q=finite">search for examples</a>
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
<a href='org.das2.qds.DataSetOps#flattenRank2(org.das2.qds.QDataSet)'>org.das2.qds.DataSetOps#flattenRank2(QDataSet)</a> <br>
<a href='#grid(org.das2.qds.QDataSet)'>grid(QDataSet)</a> <br>
<a href='#flattenWaveform(org.das2.qds.QDataSet)'>flattenWaveform(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=flatten&unscoped_q=flatten">search for examples</a>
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
<a href='#flatten(org.das2.qds.QDataSet)'>flatten(QDataSet)</a> <br>
<a href='DataSetOps#flattenWaveform(org.das2.qds.QDataSet)'>DataSetOps#flattenWaveform(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=flattenWaveform&unscoped_q=flattenWaveform">search for examples</a>
***
<a name="floor(org.das2.qds.QDataSet)"></a>
# floor
floor( QDataSet ds1 ) &rarr; QDataSet

element-wise floor function.

### Parameters:
ds1 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=floor&unscoped_q=floor">search for examples</a>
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
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#dblarr(int)'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search for examples</a>
***
<a name="fltarr(int,int)"></a>
# fltarr
fltarr( int len0, int len1 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search for examples</a>
***
<a name="fltarr(int,int,int)"></a>
# fltarr
fltarr( int len0, int len1, int len2 ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=fltarr&unscoped_q=fltarr">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=gamma&unscoped_q=gamma">search for examples</a>
***
<a name="gamma(java.lang.Object)"></a>
# gamma
gamma( Object n ) &rarr; QDataSet

return the gamma function for numbers greater than 0.  This will 
 soon work for any number where gamma has a result (Apache Math v3 is needed for this).

### Parameters:
n - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=gamma&unscoped_q=gamma">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=ge&unscoped_q=ge">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">search for examples</a>
***
<a name="getQubeDimsForArray(java.lang.Object)"></a>
# getQubeDimsForArray
getQubeDimsForArray( Object arg0 ) &rarr; int[]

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


<a href="https://github.com/autoplot/dev/search?q=getQubeDimsForArray&unscoped_q=getQubeDimsForArray">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=greaterOf&unscoped_q=greaterOf">search for examples</a>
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
<a href='#flatten(org.das2.qds.QDataSet)'>flatten(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=grid&unscoped_q=grid">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=gridIrregularY&unscoped_q=gridIrregularY">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=gt&unscoped_q=gt">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=guessLabel&unscoped_q=guessLabel">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=guessLabel&unscoped_q=guessLabel">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=guessName&unscoped_q=guessName">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=guessName&unscoped_q=guessName">search for examples</a>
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
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hanning&unscoped_q=hanning">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=hashcodes&unscoped_q=hashcodes">search for examples</a>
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
<a href='#hilbert(org.das2.qds.QDataSet)'>hilbert(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hilbert&unscoped_q=hilbert">search for examples</a>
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
<a href='#hilbert(org.das2.qds.QDataSet)'>hilbert(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hilbertSciPy&unscoped_q=hilbertSciPy">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">search for examples</a>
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
<a href='#histogram(org.das2.qds.QDataSet, double, double, double)'>histogram(QDataSet, double, double, double)</a> <br>
<a href='org.das2.qds.util.Reduction#histogram2D(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>org.das2.qds.util.Reduction#histogram2D(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=histogram2d&unscoped_q=histogram2d">search for examples</a>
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
<a href='Ops#fft(org.das2.qds.QDataSet)'>Ops#fft(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=ifft&unscoped_q=ifft">search for examples</a>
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


<a href="https://github.com/autoplot/dev/search?q=ifft&unscoped_q=ifft">search for examples</a>
***
<a name="imax(org.das2.qds.QDataSet)"></a>
# imax
imax( QDataSet ds ) &rarr; int

return the index of the maximum value.  This is to avoid inefficient 
 code like "where(slice.eq( max(slice) ))[0]"

### Parameters:
ds - rank 1 dataset

### Returns:
the index of the maximum value, or -1 if the data is all fill.


<a href="https://github.com/autoplot/dev/search?q=imax&unscoped_q=imax">search for examples</a>
***
<a name="imin(org.das2.qds.QDataSet)"></a>
# imin
imin( QDataSet ds ) &rarr; int

return the index of the minimum value.  This is to avoid inefficient 
 code like "where(slice.eq( min(slice) ))[0]"

### Parameters:
ds - rank 1 dataset

### Returns:
the index of the maximum value, or -1 if the data is all fill.


<a href="https://github.com/autoplot/dev/search?q=imin&unscoped_q=imin">search for examples</a>
***
<a name="indgen(int)"></a>
# indgen
indgen( int len0 ) &rarr; QDataSet

returns rank 1 dataset with values [0,1,2,...]
 This returns an immutable dataset, so that it can
 be used in Jython like so: for i in indgen(200000).  Note before
 February 2018, this would return a mutable dataset, and now
 this returns an IndexGenDataSet, which is immutable.

### Parameters:
len0 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=indgen&unscoped_q=indgen">search for examples</a>
***
<a name="indgen(int,int)"></a>
# indgen
indgen( int len0, int len1 ) &rarr; QDataSet

returns rank 2 dataset with values increasing [ [0,1,2], [ 3,4,5] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=indgen&unscoped_q=indgen">search for examples</a>
***
<a name="indgen(int,int,int)"></a>
# indgen
indgen( int len0, int len1, int len2 ) &rarr; QDataSet

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=indgen&unscoped_q=indgen">search for examples</a>
***
<a name="intarr(int)"></a>
# intarr
intarr( int len0 ) &rarr; QDataSet

create a dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#dblarr(int)'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=intarr&unscoped_q=intarr">search for examples</a>
***
<a name="intarr(int,int)"></a>
# intarr
intarr( int len0, int len1 ) &rarr; QDataSet

create a rank 2 dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
rank 2 dataset filled with zeros.


<a href="https://github.com/autoplot/dev/search?q=intarr&unscoped_q=intarr">search for examples</a>
***
<a name="intarr(int,int,int)"></a>
# intarr
intarr( int len0, int len1, int len2 ) &rarr; QDataSet

create a rank 3 dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
rank 3 dataset filled with zeros.


<a href="https://github.com/autoplot/dev/search?q=intarr&unscoped_q=intarr">search for examples</a>
***
<a name="interpolate(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# interpolate
interpolate( QDataSet vv, QDataSet findex ) &rarr; QDataSet

interpolate values from rank 1 dataset vv using fractional indeces 
 in rank N findex.  For example, findex=1.5 means interpolate
 the 1st and 2nd indeces with equal weight, 1.1 means
 90% of the first mixed with 10% of the second.  
 Only modest extrapolations where findex&gt;=-0.5 and findex&lt;=L-0.5 are allowed, where L is the number of points.
 The findex parameter must be dimensionless, to ensure that the caller is not passing in physical data.

 Note there is no check on CADENCE.
 Note nothing is done with DEPEND_0, presumably because was already calculated and used for findex.
 
 Here is an example use of this in Autoplot's Jython code:
 <pre>
 {@code
xx= [1,2,3,4]
yy= [2,4,5,4]
xxx= linspace(0,5,100)
yyy= interpolate( yy, findex(xx,xxx) )

plot( xx, yy, symbolSize=20 )
plot( addPlotElement(0), xxx, yyy )
 }
 </pre>

### Parameters:
vv - rank 1 dataset having length L that is the data to be interpolated.
<br>findex - rank N dataset of fractional indeces.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.

### Returns:
the result.

### See Also:
<a href='#interpolateMod interpolateMod, for data like longitude where 259 deg is 2 degrees away from 1 deg'>interpolateMod interpolateMod, for data like longitude where 259 deg is 2 degrees away from 1 deg</a> interpolateMod, for data like longitude where 259 deg is 2 degrees away from 1 deg<br>

<a href="https://github.com/autoplot/dev/search?q=interpolate&unscoped_q=interpolate">search for examples</a>
<a name="interpolate(java.lang.Object,java.lang.Object)"></a>
***
<a name="interpolate(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# interpolate
interpolate( QDataSet vv, QDataSet findex0, QDataSet findex1 ) &rarr; QDataSet

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  See also interpolateGrid.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank N dataset of fractional indeces for the zeroth index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex1 - rank N dataset of fractional indeces for the first index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.

### Returns:
rank N dataset

### See Also:
<a href='#findex findex, the 1-D findex command'>findex findex, the 1-D findex command</a> findex, the 1-D findex command<br>
<a href='#interpolateGrid(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>interpolateGrid(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=interpolate&unscoped_q=interpolate">search for examples</a>
<a name="interpolate(java.lang.Object,java.lang.Object,java.lang.Object)"></a>
***
<a name="interpolate(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# interpolate
interpolate( QDataSet vv, QDataSet findex0, QDataSet findex1, QDataSet findex2 ) &rarr; QDataSet

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  See also interpolateGrid.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank N dataset of fractional indeces for the zeroth index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex1 - rank N dataset of fractional indeces for the first index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex2 - rank N dataset of fractional indeces for the second index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.

### Returns:
rank N dataset

### See Also:
<a href='#findex findex, the 1-D findex command'>findex findex, the 1-D findex command</a> findex, the 1-D findex command<br>
<a href='#interpolateGrid'>interpolateGrid</a> <br>

<a href="https://github.com/autoplot/dev/search?q=interpolate&unscoped_q=interpolate">search for examples</a>
***
<a name="interpolateGrid(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# interpolateGrid
interpolateGrid( QDataSet vv, QDataSet findex0, QDataSet findex1 ) &rarr; QDataSet

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  Here the two rank1
 indexes form a grid and the result is rank 2.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank 1 dataset of fractional indeces for the zeroth index.
<br>findex1 - rank 1 dataset of fractional indeces for the first index.

### Returns:
rank 2 dataset

### See Also:
<a href='#findex findex, the 1-D findex command'>findex findex, the 1-D findex command</a> findex, the 1-D findex command<br>

<a href="https://github.com/autoplot/dev/search?q=interpolateGrid&unscoped_q=interpolateGrid">search for examples</a>
<a name="interpolateGrid(java.lang.Object,java.lang.Object,java.lang.Object)"></a>
***
<a name="interpolateMod(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# interpolateMod
interpolateMod( QDataSet vv, QDataSet mod, QDataSet findex ) &rarr; QDataSet

like interpolate, but the findex is recalculated when the two bracketed points are closer in the 
 modulo space than they would be in the linear space.

### Parameters:
vv - rank 1 dataset that is the data to be interpolated. (e.g. longitude from 0 to 360deg)
<br>mod - rank 0 dataset that is the mod of the space (e.g. 360deg), or rank 1 where the range is specified (e.g. -180 to 180).
<br>findex - rank N dataset of fractional indeces.  This must be dimensionless and is typically calculated by the findex command.

### Returns:
the result, a rank 1 dataset with one element for each findex.

### See Also:
<a href='#interpolate(QDataSet,QDataSet)'>interpolate(QDataSet,QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=interpolateMod&unscoped_q=interpolateMod">search for examples</a>
***
<a name="isAngleRange(org.das2.qds.QDataSet,boolean)"></a>
# isAngleRange
isAngleRange( QDataSet ds, boolean strict ) &rarr; java.lang.Double

return true if the dataset can be interpreted as radian degrees from 0 to PI or from 0 to 2*PI.

### Parameters:
ds - any QDataSet.
<br>strict - return null if it's not clear that the units are degrees.

### Returns:
the multiplier to make the dataset into radians, or null.


<a href="https://github.com/autoplot/dev/search?q=isAngleRange&unscoped_q=isAngleRange">search for examples</a>
***
<a name="isBundle(org.das2.qds.QDataSet)"></a>
# isBundle
isBundle( QDataSet zds ) &rarr; boolean

return true if the dataset is a bundle.  It is rank 2 or rank 1, and
 has the last dimension a bundle dimension.

### Parameters:
zds - the dataset

### Returns:
true if the dataset is a bundle.

### See Also:
<a href='org.das2.qds.examples.Schemes'>org.das2.qds.examples.Schemes</a> <br>

<a href="https://github.com/autoplot/dev/search?q=isBundle&unscoped_q=isBundle">search for examples</a>
***
<a name="isLegacyBundle(org.das2.qds.QDataSet)"></a>
# isLegacyBundle
isLegacyBundle( QDataSet zds ) &rarr; boolean

return true if DEPEND_1 is set and its units are EnumerationUnits.  This
 was the pre-bundle way of representing a bundle of datasets.  It might
 be supported indefinitely, because it has some nice rules about the data.
 For example, bundled data must be of the same units since there is no place to put
 the property, and each bundled item must be rank 1.

### Parameters:
zds - rank 1 or rank 2 dataset

### Returns:
return true if DEPEND_1 is set and its units are EnumerationUnits.


<a href="https://github.com/autoplot/dev/search?q=isLegacyBundle&unscoped_q=isLegacyBundle">search for examples</a>
***
<a name="isSafeName(String)"></a>
# isSafeName
isSafeName( java.lang.String name ) &rarr; boolean

returns true if the name is a Java-style identifier, starting
 with one of a-z, A-Z, or _; followed by a-z, A-Z, 0-9, or _; and
 note that only ASCII characters are allowed.

### Parameters:
name - 

### Returns:
true if the name is a safe identifier name.


<a href="https://github.com/autoplot/dev/search?q=isSafeName&unscoped_q=isSafeName">search for examples</a>
***
<a name="join(org.das2.qds.QDataSet)"></a>
# join
join( QDataSet ds2 ) &rarr; QDataSet

This one-argument join was used in a script that George had, so 
 it must have been a function at some point.

### Parameters:
ds2 - rank N dataset

### Returns:
rank N+1 dataset


<a href="https://github.com/autoplot/dev/search?q=join&unscoped_q=join">search for examples</a>
***
<a name="join(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# join
join( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

Join two rank N datasets to make a rank N+1 dataset, with the first dimension
 having two elements.  This is the anti-slice operator.
 
 If the first dataset is rank N+1 JoinDataset and the other is rank N, then the rank N dataset is
 added to the rank N+1 dataset.
 
 This is underimplemented right now, and can only join two rank N datasets or if the first dataset is the result of a join.

### Parameters:
ds1 - rank N dataset, or null
<br>ds2 - rank N dataset

### Returns:
rank N+1 dataset

### See Also:
<a href='#slices'>slices</a> <br>
<a href='#concatenate'>concatenate</a> <br>

<a href="https://github.com/autoplot/dev/search?q=join&unscoped_q=join">search for examples</a>
***
<a name="labels(java.lang.String[],String)"></a>
# labels
labels( java.lang.String[] labels, java.lang.String context ) &rarr; QDataSet

create a labels dataset for tagging rows of a dataset.  If the context
 has been used already, including "default", then the EnumerationUnit
 for the data will be preserved.  labels(["red","green","blue"],"default")
 will always return an equivalent (and comparable) result during a session.

 Example:
 <tt>dep1= labels( ["X","Y","Z"], "GSM" )</tt>

### Parameters:
labels - array of string labels
<br>context - the namespace for the labels, to provide control over String&rarr;int mapping.

### Returns:
rank 1 QDataSet

### See Also:
<a href='#labelsDataset(java.lang.String[])'>labelsDataset(java.lang.String[])</a> <br>

<a href="https://github.com/autoplot/dev/search?q=labels&unscoped_q=labels">search for examples</a>
***
<a name="labels(java.lang.String[])"></a>
# labels
labels( java.lang.String[] labels ) &rarr; QDataSet

create a labels dataset for tagging rows of a dataset.
 Example:
 <tt>dep1= labels( ["red","greed","blue"] )</tt>

### Parameters:
labels - array of string labels

### Returns:
rank 1 QDataSet

### See Also:
<a href='#labelsDataset(java.lang.String[])'>labelsDataset(java.lang.String[])</a> <br>

<a href="https://github.com/autoplot/dev/search?q=labels&unscoped_q=labels">search for examples</a>
***
<a name="labelsDataset(java.lang.String[],String)"></a>
# labelsDataset
labelsDataset( java.lang.String[] labels, java.lang.String context ) &rarr; QDataSet

create a labels dataset for tagging rows of a dataset.  If the context
 has been used already, including "default", then the EnumerationUnit
 for the data will be preserved.  labels(["red","green","blue"],"default")
 will always return an equivalent (and comparable) result during a session.

 Example:
 <tt>dep1= labels( ["X","Y","Z"], "GSM" )</tt>

### Parameters:
labels - array of string labels
<br>context - the namespace for the labels, to provide control over String&rarr;int mapping.

### Returns:
rank 1 QDataSet


<a href="https://github.com/autoplot/dev/search?q=labelsDataset&unscoped_q=labelsDataset">search for examples</a>
***
<a name="labelsDataset(java.lang.String[])"></a>
# labelsDataset
labelsDataset( java.lang.String[] labels ) &rarr; QDataSet

create a labels dataset for tagging rows of a dataset.
 Example: array of string labels
 <tt>dep1= labels( ["red","greed","blue"] )</tt>

### Parameters:
labels - 

### Returns:
rank 1 QDataSet


<a href="https://github.com/autoplot/dev/search?q=labelsDataset&unscoped_q=labelsDataset">search for examples</a>
***
<a name="le(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# le
le( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns 1 where ds1&lt;=ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=le&unscoped_q=le">search for examples</a>
<a name="le(java.lang.Object,java.lang.Object)"></a>
***
<a name="lesserOf(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# lesserOf
lesserOf( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns the smaller of ds1 and ds2.
 If an element of ds1 or ds2 is fill, then the result is fill.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
the smaller of the two, in the units of ds1.


<a href="https://github.com/autoplot/dev/search?q=lesserOf&unscoped_q=lesserOf">search for examples</a>
<a name="lesserOf(java.lang.Object,java.lang.Object)"></a>
***
<a name="link(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# link
link( QDataSet x, QDataSet y ) &rarr; QDataSet

link is the fundamental operator where we declare that one
 dataset is dependent on another.  For example link(x,y) creates
 a new dataset where y is the dependent variable of the independent
 variable x.  link is like the plot command, but doesn't plot.  For example
<blockquote><pre>
plot(X,Y) shows a plot of Y(X),
link(X,Y) returns the dataset Y(X).
</pre></blockquote>

### Parameters:
x - rank 1 dataset
<br>y - rank 1 or rank 2 bundle dataset

### Returns:
rank 1 dataset with DEPEND_0 set to x.


<a href="https://github.com/autoplot/dev/search?q=link&unscoped_q=link">search for examples</a>
***
<a name="link(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# link
link( QDataSet x, QDataSet y, QDataSet z ) &rarr; QDataSet

link is the fundamental operator where we declare that one
 dataset is dependent on another.  For example link(x,y,z) creates
 a new dataset where z is the dependent variable of the independent
 variables x and y.  link is like the plot command, but doesn't plot.  For example
<blockquote><pre>
   plot(x,y,z) shows a plot of Z(X,Y),
   link(x,y,z) returns the dataset Z(X,Y).
</pre></blockquote>
 Note if z is a rank 1 dataset, then a bundle dataset Nx3 is returned, and names are assigned to the datasets

### Parameters:
x - rank 1 dataset
<br>y - rank 1 dataset
<br>z - rank 1 or 2 dataset.

### Returns:
rank 1 or 2 dataset with DEPEND_0 and DEPEND_1 set to X and Y.


<a href="https://github.com/autoplot/dev/search?q=link&unscoped_q=link">search for examples</a>
***
<a name="link(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# link
link( QDataSet d0, QDataSet d1, QDataSet d2, QDataSet z ) &rarr; QDataSet

like bundle, but declare the last dataset is dependent on the first three.

### Parameters:
d0 - rank 1 dataset
<br>d1 - rank 1 dataset
<br>d2 - rank 1 dataset
<br>z - rank 1 or rank 3 dataset.

### Returns:
rank 2 bundle when z is rank 1, or a rank 3 dataset when z is rank 3.


<a href="https://github.com/autoplot/dev/search?q=link&unscoped_q=link">search for examples</a>
<a name="link(java.lang.Object,java.lang.Object)"></a>
<a name="link(java.lang.Object,java.lang.Object,java.lang.Object)"></a>
<a name="link(java.lang.Object,java.lang.Object,java.lang.Object,java.lang.Object)"></a>
***
<a name="linspace(double,double,int)"></a>
# linspace
linspace( double min, double max, int len0 ) &rarr; QDataSet

return a rank 1 dataset with <tt>len0</tt> linearly-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of linearly spaced data.


<a href="https://github.com/autoplot/dev/search?q=linspace&unscoped_q=linspace">search for examples</a>
***
<a name="linspace(java.lang.Object,java.lang.Object,int)"></a>
# linspace
linspace( Object omin, Object omax, int len0 ) &rarr; QDataSet

return a rank 1 dataset with <tt>len0</tt> linearly-spaced values, the first
 is min and the last is max.

### Parameters:
omin - rank 0 dataset
<br>omax - rank 0 dataset
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of linearly spaced data.


<a href="https://github.com/autoplot/dev/search?q=linspace&unscoped_q=linspace">search for examples</a>
***
<a name="log(org.das2.qds.QDataSet)"></a>
# log
log( QDataSet ds ) &rarr; QDataSet

element-wise natural logarithm.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=log&unscoped_q=log">search for examples</a>
<a name="log(java.lang.Object)"></a>
***
<a name="log10(org.das2.qds.QDataSet)"></a>
# log10
log10( QDataSet ds ) &rarr; QDataSet

element-wise base 10 logarithm.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=log10&unscoped_q=log10">search for examples</a>
<a name="log10(java.lang.Object)"></a>
***
<a name="logspace(double,double,int)"></a>
# logspace
logspace( double min, double max, int len0 ) &rarr; QDataSet

return a rank 1 dataset with <tt>len0</tt> logarithmically-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of logarithmically spaced data.


<a href="https://github.com/autoplot/dev/search?q=logspace&unscoped_q=logspace">search for examples</a>
***
<a name="logspace(java.lang.Object,java.lang.Object,int)"></a>
# logspace
logspace( Object omin, Object omax, int len0 ) &rarr; QDataSet

return a rank 1 dataset with <tt>len0</tt> logarithmically-spaced values, the first
 is min and the last is max.

### Parameters:
omin - rank 0 dataset
<br>omax - rank 0 dataset
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of logarithmically spaced data.


<a href="https://github.com/autoplot/dev/search?q=logspace&unscoped_q=logspace">search for examples</a>
***
<a name="lt(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# lt
lt( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise function returns 1 where ds1&lt;ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=lt&unscoped_q=lt">search for examples</a>
<a name="lt(java.lang.Object,java.lang.Object)"></a>
***
<a name="magnitude(org.das2.qds.QDataSet)"></a>
# magnitude
magnitude( QDataSet ds ) &rarr; QDataSet

return the magnitudes of vectors in a rank 1 or greater dataset (typically
 rank 2).  The last index should be the cartesian dimension.  For example,
<blockquote><pre><small>{@code
 ds= getDataSet('http://autoplot.org/data/autoplot.cdf?BGSM') # BGSM[Epoch=24,cart=3]
 m= magnitude(ds)
}</small></pre></blockquote>
 For rank 0, this just returns the absolute value, but with the same units.

### Parameters:
ds - dataset of Rank N.

### Returns:
dataset of Rank N-1.

### See Also:
<a href='#abs(org.das2.qds.QDataSet)'>abs(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=magnitude&unscoped_q=magnitude">search for examples</a>
<a name="magnitude(java.lang.Object)"></a>
***
<a name="maybeCopy(org.das2.qds.QDataSet)"></a>
# maybeCopy
maybeCopy( QDataSet ads0 ) &rarr; WritableDataSet

Copy the dataset to an ArrayDataSet only if the dataset is not already an ArrayDataSet
 or BufferDataSet.
 Note this does not consider the mutability of the data.  If the dataset is not mutable, then the
 original data could be returned (probably).

### Parameters:
ads0 - a dataset.

### Returns:
an ArrayDataSet or BufferDataSet


<a href="https://github.com/autoplot/dev/search?q=maybeCopy&unscoped_q=maybeCopy">search for examples</a>
***
<a name="mean(org.das2.qds.QDataSet)"></a>
# mean
mean( QDataSet ds ) &rarr; QDataSet

Mean function that returns the average of the valid elements of a rank N dataset

### Parameters:
ds - rank N dataset

### Returns:
rank 0 dataset

### See Also:
<a href='#mode'>mode</a> <br>
<a href='#median'>median</a> <br>
<a href='#variance(org.das2.qds.QDataSet)'>variance(QDataSet)</a> <br>
<a href='#meanAverageDeviation(org.das2.qds.QDataSet)'>meanAverageDeviation(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=mean&unscoped_q=mean">search for examples</a>
<a name="mean(java.lang.Object)"></a>
***
<a name="meanAverageDeviation(org.das2.qds.QDataSet)"></a>
# meanAverageDeviation
meanAverageDeviation( QDataSet ds ) &rarr; QDataSet

return the Mean Average Deviation (MAD) of the rank N dataset.  
 The result will contain the USER_PROPERTIES with a map containing 
 the mean and number of points.

### Parameters:
ds - the rank N dataset.

### Returns:
the rank 0 mean average deviation of the dataset.

### See Also:
<a href='#mean(org.das2.qds.QDataSet)'>mean(QDataSet)</a> <br>
<a href='BinAverage#binMeanAverageDeviation(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>BinAverage#binMeanAverageDeviation(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=meanAverageDeviation&unscoped_q=meanAverageDeviation">search for examples</a>
***
<a name="median(java.lang.Object)"></a>
# median
median( Object o ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=median&unscoped_q=median">search for examples</a>
***
<a name="median(org.das2.qds.QDataSet)"></a>
# median
median( QDataSet ds ) &rarr; QDataSet

Median function that sorts a rank N dataset and returns its median.  
 If lists are equal in size (even number of elements), always choose 
 first element of 'more' list

### Parameters:
ds - rank N dataset.

### Returns:
rank 0 dataset

### See Also:
<a href='#mean'>mean</a> <br>
<a href='#mode'>mode</a> <br>

<a href="https://github.com/autoplot/dev/search?q=median&unscoped_q=median">search for examples</a>
***
<a name="medianFilter(org.das2.qds.QDataSet,int)"></a>
# medianFilter
medianFilter( QDataSet ds, int size ) &rarr; QDataSet

1-D median filter with a boxcar of the given size.  The first size/2
 elements, and the last size/2 elements are copied from the input.

### Parameters:
ds - rank 1 or rank 2 dataset.  Future implementations may support higher rank data.
<br>size - the boxcar size

### Returns:
rank 1 or rank 2 dataset.

### See Also:
<a href='#smooth(org.das2.qds.QDataSet, int)'>smooth(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=medianFilter&unscoped_q=medianFilter">search for examples</a>
***
<a name="merge(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# merge
merge( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

Merge the two sorted rank N datasets, using their DEPEND_0 datasets, into one rank N dataset.  
 If neither dataset has DEPEND_0, then this will use the datasets themselves.  When ds1 occurs "before" ds2, then this 
 is the same as concatenate.
 When there is a collision where two data points are coincident, use ds1[j].  This is fuzzy, based on the depend_0 cadence of ds1.
 When ds1 is null (or None), use ds2.
 Thanks to: http://stackoverflow.com/questions/5958169/how-to-merge-two-sorted-arrays-into-a-sorted-array

### Parameters:
ds1 - rank N dataset, or null.
<br>ds2 - rank N dataset

### Returns:
dataset of rank N with elements interleaved.

### See Also:
<a href='#concatenate(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>concatenate(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=merge&unscoped_q=merge">search for examples</a>
***
<a name="mod(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# mod
mod( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise mod of two datasets with compatible geometry.
 This should support Units.t2000 mod "24 hours" to get result in hours.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
the remainder after the division


<a href="https://github.com/autoplot/dev/search?q=mod&unscoped_q=mod">search for examples</a>
<a name="mod(java.lang.Object,java.lang.Object)"></a>
***
<a name="mode(org.das2.qds.QDataSet)"></a>
# mode
mode( QDataSet ds ) &rarr; QDataSet

return the most frequently occurring element of the valid elements of a rank N dataset

### Parameters:
ds - rank N dataset.

### Returns:
the rank 0 dataset

### See Also:
<a href='#mean'>mean</a> <br>
<a href='#median'>median</a> <br>

<a href="https://github.com/autoplot/dev/search?q=mode&unscoped_q=mode">search for examples</a>
***
<a name="modp(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# modp
modp( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise mod of two datasets with compatible geometry.  This returns
 a positive number for -18 % 10.  This is Python's behavior.
 This should support Units.t2000 mod "24 hours" to get result in hours.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
the remainder after the division


<a href="https://github.com/autoplot/dev/search?q=modp&unscoped_q=modp">search for examples</a>
<a name="modp(java.lang.Object,java.lang.Object)"></a>
***
<a name="monotonicSubset(org.das2.qds.QDataSet)"></a>
# monotonicSubset
monotonicSubset( QDataSet ds ) &rarr; MutablePropertyDataSet

ensure that there are no non-monotonic or repeat records, by removing
 the first N-1 records of N repeated records.  
 
 Warning: this was extracted from AggregatingDataSource to support BufferDataSets,
 and is minimally implemented.
 
 When ds has property QDataSet.DEPEND_0, then this is used to identify the
 monotonic subset.  When ds is a set of timetags, then these are used.

### Parameters:
ds - MutablePropertyDataSet, which must be writable.

### Returns:
dataset, possibly with records removed.


<a href="https://github.com/autoplot/dev/search?q=monotonicSubset&unscoped_q=monotonicSubset">search for examples</a>
***
<a name="multiply(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# multiply
multiply( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise multiply of two datasets with compatible geometry.
 Presently, either ds1 or ds2 should be dimensionless.
 TODO: units improvements.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### See Also:
<a href='#multiplyUnits'>multiplyUnits</a> <br>

<a href="https://github.com/autoplot/dev/search?q=multiply&unscoped_q=multiply">search for examples</a>
<a name="multiply(java.lang.Object,java.lang.Object)"></a>
***
<a name="ne(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# ne
ne( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise not equal test.  1.0 is returned where elements are not equal.
 Fill is returned where either measurement is invalid.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=ne&unscoped_q=ne">search for examples</a>
<a name="ne(java.lang.Object,java.lang.Object)"></a>
***
<a name="negate(org.das2.qds.QDataSet)"></a>
# negate
negate( QDataSet ds1 ) &rarr; QDataSet

return a dataset with each element negated.
 If units are specified, Units must be ratiometric units, like "5 km" 
 or dimensionless, and not ordinal or time location units.

### Parameters:
ds1 - 

### Returns:
QDataSet

### See Also:
<a href='#copysign'>copysign</a> <br>
<a href='#signum'>signum</a> <br>

<a href="https://github.com/autoplot/dev/search?q=negate&unscoped_q=negate">search for examples</a>
<a name="negate(java.lang.Object)"></a>
***
<a name="neighborFill(org.das2.qds.QDataSet)"></a>
# neighborFill
neighborFill( QDataSet ds ) &rarr; QDataSet

fill in the missing values by copying nearest data points.  All data
 in the result will be copies of elements found in the result, but no
 regard is given to how far a point is shifted.  This was
 motivated by supporting fill in median.

### Parameters:
ds - 

### Returns:
dataset that does not contain fill.


<a href="https://github.com/autoplot/dev/search?q=neighborFill&unscoped_q=neighborFill">search for examples</a>
***
<a name="normalize(org.das2.qds.QDataSet)"></a>
# normalize
normalize( QDataSet ds ) &rarr; QDataSet

normalize the data so that the max is 1, where we normalize by the biggest

### Parameters:
ds - 

### Returns:
dataset with the same geometry as ds.


<a href="https://github.com/autoplot/dev/search?q=normalize&unscoped_q=normalize">search for examples</a>
***
<a name="not(org.das2.qds.QDataSet)"></a>
# not
not( QDataSet ds1 ) &rarr; QDataSet

element-wise logical not function.  non-zero is true, zero is false.

### Parameters:
ds1 - 

### Returns:
QDataSet

### See Also:
<a href='#bitwiseXor(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>bitwiseXor(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=not&unscoped_q=not">search for examples</a>
<a name="not(java.lang.Object)"></a>
***
<a name="ones(int)"></a>
# ones
ones( int len0 ) &rarr; QDataSet

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.

### Returns:
dataset filled with ones.


<a href="https://github.com/autoplot/dev/search?q=ones&unscoped_q=ones">search for examples</a>
***
<a name="ones(int,int)"></a>
# ones
ones( int len0, int len1 ) &rarr; QDataSet

return a rank two dataset filled with ones.  This is currently mutable, but future versions may not be.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.

### Returns:
dataset filled with ones.


<a href="https://github.com/autoplot/dev/search?q=ones&unscoped_q=ones">search for examples</a>
***
<a name="ones(int,int,int)"></a>
# ones
ones( int len0, int len1, int len2 ) &rarr; QDataSet

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.
<br>len2 - the length of the third index.

### Returns:
dataset filled with ones.


<a href="https://github.com/autoplot/dev/search?q=ones&unscoped_q=ones">search for examples</a>
***
<a name="ones(int,int,int,int)"></a>
# ones
ones( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.
<br>len2 - the length of the third index.
<br>len3 - the length of the fourth index.

### Returns:
dataset filled with ones.


<a href="https://github.com/autoplot/dev/search?q=ones&unscoped_q=ones">search for examples</a>
***
<a name="or(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# or
or( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

element-wise logical or function.  
 returns 1 where ds1 is non-zero or ds2 is non-zero.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet

### See Also:
<a href='#bitwiseOr(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>bitwiseOr(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=or&unscoped_q=or">search for examples</a>
<a name="or(java.lang.Object,java.lang.Object)"></a>
***
<a name="outerProduct(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# outerProduct
outerProduct( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

returns outerProduct of two rank 1 datasets, a rank 2 dataset with 
 elements R[i,j]= ds1[i] * ds2[j].

### Parameters:
ds1 - rank 1 dataset length m.
<br>ds2 - rank 1 dataset of length n.

### Returns:
rank 2 dataset that is m by n.


<a href="https://github.com/autoplot/dev/search?q=outerProduct&unscoped_q=outerProduct">search for examples</a>
<a name="outerProduct(java.lang.Object,java.lang.Object)"></a>
***
<a name="outerSum(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# outerSum
outerSum( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

returns outerSum of two rank 1 datasets, a rank 2 dataset with
 elements R[i,j]= ds1[i] + ds2[j].

### Parameters:
ds1 - a rank 1 dataset of length m
<br>ds2 - a rank 1 dataset of length n

### Returns:
a rank 2 dataset[m,n]


<a href="https://github.com/autoplot/dev/search?q=outerSum&unscoped_q=outerSum">search for examples</a>
<a name="outerSum(java.lang.Object,java.lang.Object)"></a>
***
<a name="polarToCartesian(org.das2.qds.QDataSet)"></a>
# polarToCartesian
polarToCartesian( QDataSet ds ) &rarr; QDataSet

converts a rank 2 bundle of polar data, where ds[:,0] are the radii and ds[:,1] 
 are the angles.  Any additional bundled datasets are left alone.

### Parameters:
ds - 

### Returns:
bundle of X, Y, and remaining data.


<a href="https://github.com/autoplot/dev/search?q=polarToCartesian&unscoped_q=polarToCartesian">search for examples</a>
***
<a name="pow(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# pow
pow( QDataSet ds1, QDataSet pow ) &rarr; QDataSet

element-wise pow (** in FORTRAN, ^ in IDL) of two datasets with the compatible
 geometry.

### Parameters:
ds1 - the base
<br>pow - the exponent

### Returns:
the value ds1**pow


<a href="https://github.com/autoplot/dev/search?q=pow&unscoped_q=pow">search for examples</a>
<a name="pow(java.lang.Object,java.lang.Object)"></a>
***
<a name="putBundleProperty(org.das2.qds.QDataSet,String,int,java.lang.Object)"></a>
# putBundleProperty
putBundleProperty( QDataSet ds, java.lang.String name, int index, Object value ) &rarr; MutablePropertyDataSet

Like putIndexedProperty, but manages the bundle for the client.  This
 was introduced to make it easier to work with bundles.  This
 converts types often seen in Jython and Java codes to the correct type.  For
 example, {@code ds= putBundleProperty( ds, 'UNITS', 0, 'seconds since 2012-01-01')}.  
 The dataset may be copied to make it mutable. If the bundle descriptor dataset 
 is not found, it is added, making the rank 2 dataset a bundle.

### Parameters:
ds - the rank 1 or rank 2 bundle dataset to which the property is to be set.
<br>name - the property name
<br>index - the property index
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.


<a href="https://github.com/autoplot/dev/search?q=putBundleProperty&unscoped_q=putBundleProperty">search for examples</a>
***
<a name="putIndexedProperty(org.das2.qds.QDataSet,String,int,java.lang.Object)"></a>
# putIndexedProperty
putIndexedProperty( QDataSet ds, java.lang.String name, int index, Object value ) &rarr; MutablePropertyDataSet

Like putProperty, but this inserts the value at the index.  This
 was introduced to make it easier to work with bundles.  This
 converts types often seen in Jython and Java codes to the correct type.  For
 example, {@code bds= putProperty( bds, 'UNITS', 0, 'seconds since 2012-01-01')}.  
 The dataset may be copied to make it mutable.

### Parameters:
ds - the dataset to which the property is to be set.
<br>name - the property name
<br>index - the property index
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.


<a href="https://github.com/autoplot/dev/search?q=putIndexedProperty&unscoped_q=putIndexedProperty">search for examples</a>
***
<a name="putProperty(java.lang.Object,String,java.lang.Object)"></a>
# putProperty
putProperty( Object ds, java.lang.String name, Object value ) &rarr; MutablePropertyDataSet

converts types often seen in Jython and Java codes to the correct type.  For
 example,
 <pre>ds= putProperty( [1400,2800], 'UNITS', 'seconds since 2012-01-01')</pre>
 will convert the string 'seconds since 2012-01-01' into a Unit before assigning
 it to the dataset.

### Parameters:
ds - the object which can be interpreted as a dataset, such as a number or array of numbers.
<br>name - the property name
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.


<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">search for examples</a>
***
<a name="putProperty(org.das2.qds.QDataSet,String,java.lang.Object)"></a>
# putProperty
putProperty( QDataSet ds, java.lang.String name, Object value ) &rarr; MutablePropertyDataSet

converts types often seen in Jython and Java codes to the correct type.  For
 example, ds= putProperty( ds, 'UNITS', 'seconds since 2012-01-01').  The dataset
 may be copied to make it mutable.

### Parameters:
ds - the dataset to which the property is to be set.
<br>name - the property name
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.


<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">search for examples</a>
***
<a name="putValues(java.lang.Object,java.lang.Object,java.lang.Object)"></a>
# putValues
putValues( Object ds, Object indeces, Object values ) &rarr; WritableDataSet



### Parameters:

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=putValues&unscoped_q=putValues">search for examples</a>
***
<a name="putValues(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# putValues
putValues( QDataSet ds, QDataSet indeces, QDataSet value ) &rarr; WritableDataSet

like putProperty, but this inserts values into the dataset.  If the dataset
 is not mutable, then this will make a copy of the data and return the copy.

### Parameters:
ds - the rank 1 or greater dataset
<br>indeces - rank 1 indeces when ds is rank 1, or rank 2 [:,m] indeces for a rank m dataset.
<br>value - null for fill, or the rank 0 value or rank 1 values to assign.

### Returns:
the dataset with the indeces assigned new values.

### See Also:
<a href='#where(org.das2.qds.QDataSet)'>where(QDataSet)</a> <br>
<a href='#removeValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>removeValues(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=putValues&unscoped_q=putValues">search for examples</a>
***
<a name="rand()"></a>
# rand
rand(  ) &rarr; QDataSet

returns a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=rand&unscoped_q=rand">search for examples</a>
***
<a name="rand(int)"></a>
# rand
rand( int len0 ) &rarr; QDataSet

returns a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the result.

### Returns:
a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=rand&unscoped_q=rand">search for examples</a>
***
<a name="rand(int,int)"></a>
# rand
rand( int len0, int len1 ) &rarr; QDataSet

returns a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=rand&unscoped_q=rand">search for examples</a>
***
<a name="rand(int,int,int)"></a>
# rand
rand( int len0, int len1, int len2 ) &rarr; QDataSet

returns a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=rand&unscoped_q=rand">search for examples</a>
***
<a name="randn()"></a>
# randn
randn(  ) &rarr; QDataSet

return a rank 0 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:

### Returns:
a rank 0 dataset of random numbers of a Gaussian (normal) distribution.


<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">search for examples</a>
***
<a name="randn(int)"></a>
# randn
randn( int len0 ) &rarr; QDataSet

return a rank 1 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.

### Returns:
a rank 1 dataset of random numbers of a Gaussian (normal) distribution.


<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">search for examples</a>
***
<a name="randn(int,int)"></a>
# randn
randn( int len0, int len1 ) &rarr; QDataSet

return a rank 2 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
a rank 2 dataset of random numbers of a Gaussian (normal) distribution.


<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">search for examples</a>
***
<a name="randn(int,int,int)"></a>
# randn
randn( int len0, int len1, int len2 ) &rarr; QDataSet

return a rank 3 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
a rank 3 dataset of random numbers of a Gaussian (normal) distribution.


<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">search for examples</a>
***
<a name="randn(int,int,int,int)"></a>
# randn
randn( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

return a rank 4 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.
<br>len3 - the number of elements in the fourth index.

### Returns:
a rank 4 dataset of random numbers of a Gaussian (normal) distribution.


<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">search for examples</a>
***
<a name="randomSeed()"></a>
# randomSeed
randomSeed(  ) &rarr; long

restart the random sequence used by randu and randn.  Note if there
 if there are multiple threads using random functions, this becomes 
 unpredictable.

### Parameters:

### Returns:
the seed is returned.


<a href="https://github.com/autoplot/dev/search?q=randomSeed&unscoped_q=randomSeed">search for examples</a>
***
<a name="randomSeed(long)"></a>
# randomSeed
randomSeed( long seed ) &rarr; long

reset the random sequence used by randu and randn to the given seed.

### Parameters:
seed - the new seed for the sequence.

### Returns:
the seed (which will be the same as the input).


<a href="https://github.com/autoplot/dev/search?q=randomSeed&unscoped_q=randomSeed">search for examples</a>
***
<a name="randomn(long)"></a>
# randomn
randomn( long seed ) &rarr; QDataSet

returns a rank 0 dataset of random numbers of a Gaussian (normal) distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
rank 0 dataset


<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">search for examples</a>
***
<a name="randomn(long,int)"></a>
# randomn
randomn( long seed, int len0 ) &rarr; QDataSet

returns a rank 1 dataset of random numbers of a Gaussian (normal) distribution.
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index

### Returns:
rank 1 dataset of normal distribution


<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">search for examples</a>
***
<a name="randomn(long,int,int)"></a>
# randomn
randomn( long seed, int len0, int len1 ) &rarr; QDataSet

returns a rank 2 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
rank 2 dataset of normal distribution


<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">search for examples</a>
***
<a name="randomn(long,int,int,int)"></a>
# randomn
randomn( long seed, int len0, int len1, int len2 ) &rarr; QDataSet

returns a rank 3 dataset of random numbers of a gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
rank 3 dataset of normal distribution


<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">search for examples</a>
***
<a name="randomn(long,int,int,int,int)"></a>
# randomn
randomn( long seed, int len0, int len1, int len2, int len3 ) &rarr; QDataSet

returns a rank 3 dataset of random numbers of a gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

### Returns:
rank 4 dataset of normal distribution


<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">search for examples</a>
***
<a name="randomu(long)"></a>
# randomu
randomu( long seed ) &rarr; QDataSet

returns a rank 0 dataset of random numbers of a uniform distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">search for examples</a>
***
<a name="randomu(long,int)"></a>
# randomu
randomu( long seed, int len0 ) &rarr; QDataSet

returns a rank 1 dataset of random numbers of a uniform distribution.
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">search for examples</a>
***
<a name="randomu(long,int,int)"></a>
# randomu
randomu( long seed, int len0, int len1 ) &rarr; QDataSet

returns a rank 2 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">search for examples</a>
***
<a name="randomu(long,int,int,int)"></a>
# randomu
randomu( long seed, int len0, int len1, int len2 ) &rarr; QDataSet

returns a rank 3 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">search for examples</a>
***
<a name="randomu(long,int,int,int,int)"></a>
# randomu
randomu( long seed, int len0, int len1, int len2, int len3 ) &rarr; QDataSet

returns a rank 3 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

### Returns:
rank 4 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">search for examples</a>
***
<a name="randu()"></a>
# randu
randu(  ) &rarr; QDataSet

returns a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">search for examples</a>
***
<a name="randu(int)"></a>
# randu
randu( int len0 ) &rarr; QDataSet

returns a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the result.

### Returns:
a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">search for examples</a>
***
<a name="randu(int,int)"></a>
# randu
randu( int len0, int len1 ) &rarr; QDataSet

returns a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">search for examples</a>
***
<a name="randu(int,int,int)"></a>
# randu
randu( int len0, int len1, int len2 ) &rarr; QDataSet

returns a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">search for examples</a>
***
<a name="randu(int,int,int,int)"></a>
# randu
randu( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

return a rank 4 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.
<br>len3 - the number of elements in the fourth index.

### Returns:
a rank 4 dataset of random uniform numbers from 0 to 1 but not including 1.


<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">search for examples</a>
***
<a name="reduceBins(org.das2.qds.QDataSet)"></a>
# reduceBins
reduceBins( QDataSet dep1 ) &rarr; QDataSet

reduce each bin to its center.  If the spacing is
 log, then geometric centers are used.

### Parameters:
dep1 - rank 2 [N,2] bins dataset, where bins are min,max boundaries.

### Returns:
rank 1 N element dataset


<a href="https://github.com/autoplot/dev/search?q=reduceBins&unscoped_q=reduceBins">search for examples</a>
***
<a name="reduceMax(org.das2.qds.QDataSet,int)"></a>
# reduceMax
reduceMax( QDataSet ds, int dim ) &rarr; QDataSet

reduce the dataset's rank by reporting the max of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 dataset.


<a href="https://github.com/autoplot/dev/search?q=reduceMax&unscoped_q=reduceMax">search for examples</a>
***
<a name="reduceMax(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# reduceMax
reduceMax( QDataSet ds, int dim, ProgressMonitor mon ) &rarr; QDataSet

reduce the dataset's rank by reporting the max of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor

### Returns:
rank N-1 dataset.


<a href="https://github.com/autoplot/dev/search?q=reduceMax&unscoped_q=reduceMax">search for examples</a>
***
<a name="reduceMean(org.das2.qds.QDataSet,int)"></a>
# reduceMean
reduceMean( QDataSet ds, int dim ) &rarr; QDataSet

reduce the dataset's rank by reporting the mean of all the elements along a dimension.
 Only QUBEs are supported presently.  Note this does not contain code that would remove
 large offsets from zero when making the average, so the number of points is limited.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 qube dataset.


<a href="https://github.com/autoplot/dev/search?q=reduceMean&unscoped_q=reduceMean">search for examples</a>
***
<a name="reduceMean(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# reduceMean
reduceMean( QDataSet ds, int dim, ProgressMonitor mon ) &rarr; QDataSet

reduce the dataset's rank by reporting the mean of all the elements along a dimension.
 Only QUBEs are supported presently.  Note this does not contain code that would remove
 large offsets from zero when making the average, so the number of points is limited.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
rank N-1 qube dataset


<a href="https://github.com/autoplot/dev/search?q=reduceMean&unscoped_q=reduceMean">search for examples</a>
***
<a name="reduceMedian(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# reduceMedian
reduceMedian( QDataSet ds, int dim, ProgressMonitor mon ) &rarr; QDataSet

reduce the dataset's rank by reporting the median of all the elements along a dimension.
 Only QUBEs are supported presently.  Note the weights reported are the totals of the data going in to each
 median, typically the number of measurements compared (when all weights are 0 or 1).

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
rank N-1 qube dataset


<a href="https://github.com/autoplot/dev/search?q=reduceMedian&unscoped_q=reduceMedian">search for examples</a>
***
<a name="reduceMin(org.das2.qds.QDataSet,int)"></a>
# reduceMin
reduceMin( QDataSet ds, int dim ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=reduceMin&unscoped_q=reduceMin">search for examples</a>
***
<a name="reduceMin(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# reduceMin
reduceMin( QDataSet ds, int dim, ProgressMonitor mon ) &rarr; QDataSet

reduce the dataset's rank by reporting the min of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor

### Returns:
rank N-1 dataset.


<a href="https://github.com/autoplot/dev/search?q=reduceMin&unscoped_q=reduceMin">search for examples</a>
***
<a name="reduceSum(org.das2.qds.QDataSet,int)"></a>
# reduceSum
reduceSum( QDataSet ds, int dim ) &rarr; QDataSet

reduce the dataset's rank by reporting the sum of all the valid elements along a dimension.  The property 
 "WEIGHTS" will contain the sum of the weights.
 Only QUBEs are supported presently.  This is like the function "total," but skips invalid values.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 dataset.

### See Also:
<a href='#total(org.das2.qds.QDataSet, int)'>total(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=reduceSum&unscoped_q=reduceSum">search for examples</a>
***
<a name="reform(org.das2.qds.QDataSet)"></a>
# reform
reform( QDataSet ds ) &rarr; QDataSet

Reshape the dataset to remove the first dimension with length 1, reducing
 its rank by 1.  Dependencies are also preserved.  If no indeces are found, then the dataset is returned.

### Parameters:
ds - rank N dataset

### Returns:
the dataset, or rank N-1 dataset with the first 1-element dimension removed.


<a href="https://github.com/autoplot/dev/search?q=reform&unscoped_q=reform">search for examples</a>
***
<a name="reform(org.das2.qds.QDataSet,int,int[])"></a>
# reform
reform( QDataSet ds, int nrec, int[] qube ) &rarr; QDataSet

allow reform record-by-record, which comes up often.

### Parameters:
ds - rank 2 or greater dataset of length nrec.
<br>nrec - number of records in ds
<br>qube - length nn array with the new geometry of each record.

### Returns:
ds of rank nn+1.


<a href="https://github.com/autoplot/dev/search?q=reform&unscoped_q=reform">search for examples</a>
***
<a name="reform(org.das2.qds.QDataSet,int[])"></a>
# reform
reform( QDataSet ds, int[] qube ) &rarr; QDataSet

change the dimensionality of the elements of the QUBE dataset.  For example,
 convert [1,2,3,4,5,6] to [[1,2],[3,4],[5,6]].

### Parameters:
ds - dataset
<br>qube - the dimensions of the result dataset.

### Returns:
a new dataset with the specified dimensions, and the properties (e.g. UNITS) of the input dataset.


<a href="https://github.com/autoplot/dev/search?q=reform&unscoped_q=reform">search for examples</a>
<a name="reform(java.lang.Object,int[])"></a>
***
<a name="removeFill(org.das2.qds.QDataSet)"></a>
# removeFill
removeFill( QDataSet ds ) &rarr; WritableDataSet

remove the fill values from the rank 1 dataset, returning a smaller dataset.
 This was introduced to support the mash-up dialog.

### Parameters:
ds - 

### Returns:
dataset with the values removed.


<a href="https://github.com/autoplot/dev/search?q=removeFill&unscoped_q=removeFill">search for examples</a>
***
<a name="removeIndeces(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# removeIndeces
removeIndeces( QDataSet vv, QDataSet indeces ) &rarr; QDataSet

remove the data at the indeces from the rank 1 dataset.  This can be
 used for example like so:
 <pre>
 {@code
 ds= ripples(20)
 ds= removeIndeces( ds, where( valid(ds).eq(0) ) )
 print ds.length()
 }
 </pre>

### Parameters:
vv - a rank 1 dataset
<br>indeces - the indeces to remove.

### Returns:
a dataset with the values removed.

### See Also:
<a href='https://github.com/autoplot/dev/blob/master/rfe/20190208/demoRemoveIndeces.jy'>https://github.com/autoplot/dev/blob/master/rfe/20190208/demoRemoveIndeces.jy</a> <br>
<a href='#removeValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>removeValues(QDataSet, QDataSet)</a> which inserts fill.<br>
<a href='#where(org.das2.qds.QDataSet)'>where(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=removeIndeces&unscoped_q=removeIndeces">search for examples</a>
***
<a name="removeValues(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# removeValues
removeValues( QDataSet ds, QDataSet indeces ) &rarr; WritableDataSet

put fill data for these indeces

### Parameters:
ds - the rank 1 or greater dataset
<br>indeces - rank 1 indeces when ds is rank 1, or rank 2 [:,m] indeces for a rank m dataset.

### Returns:
the dataset with the data at the indeces made invalid.

### See Also:
<a href='#putValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>putValues(QDataSet, QDataSet, QDataSet)</a> <br>
<a href='#where(org.das2.qds.QDataSet)'>where(QDataSet)</a> <br>
<a href='#removeIndeces(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>removeIndeces(QDataSet, QDataSet)</a> which copies the data to remove the indeces.<br>

<a href="https://github.com/autoplot/dev/search?q=removeValues&unscoped_q=removeValues">search for examples</a>
<a name="removeValues(java.lang.Object,java.lang.Object)"></a>
***
<a name="removeValuesGreaterThan(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# removeValuesGreaterThan
removeValuesGreaterThan( QDataSet ds, QDataSet v ) &rarr; WritableDataSet

remove values in the dataset which are greater than the value.  
 This is a convenient method for the common case where we want to
 filter data by values within the data, introduced to support
 the data mash up dialog.

### Parameters:
ds - rank N dataset
<br>v - the value, a rank 0 scalar or dataset with compatible geometry

### Returns:
the dataset with these


<a href="https://github.com/autoplot/dev/search?q=removeValuesGreaterThan&unscoped_q=removeValuesGreaterThan">search for examples</a>
<a name="removeValuesGreaterThan(java.lang.Object,java.lang.Object)"></a>
***
<a name="removeValuesLessThan(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# removeValuesLessThan
removeValuesLessThan( QDataSet ds, QDataSet v ) &rarr; WritableDataSet

remove values in the dataset which are less than the value.
 This is a convenient method for the common case where we want to
 filter data by values within the data, introduced to support
 the data mash up dialog.  Note that this inserts fill where data is 
 to be removed.

### Parameters:
ds - rank N dataset
<br>v - the value, a rank 0 scalar or dataset with compatible geometry

### Returns:
the dataset with these


<a href="https://github.com/autoplot/dev/search?q=removeValuesLessThan&unscoped_q=removeValuesLessThan">search for examples</a>
<a name="removeValuesLessThan(java.lang.Object,java.lang.Object)"></a>
***
<a name="replicate(short,int)"></a>
# replicate
replicate( short val, int len0 ) &rarr; WritableDataSet

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(short,int,int)"></a>
# replicate
replicate( short val, int len0, int len1 ) &rarr; WritableDataSet

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(short,int,int,int)"></a>
# replicate
replicate( short val, int len0, int len1, int len2 ) &rarr; WritableDataSet

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(int,int)"></a>
# replicate
replicate( int val, int len0 ) &rarr; WritableDataSet

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(int,int,int)"></a>
# replicate
replicate( int val, int len0, int len1 ) &rarr; WritableDataSet

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(int,int,int,int)"></a>
# replicate
replicate( int val, int len0, int len1, int len2 ) &rarr; WritableDataSet

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(long,int)"></a>
# replicate
replicate( long val, int len0 ) &rarr; WritableDataSet

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(long,int,int)"></a>
# replicate
replicate( long val, int len0, int len1 ) &rarr; WritableDataSet

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(long,int,int,int)"></a>
# replicate
replicate( long val, int len0, int len1, int len2 ) &rarr; WritableDataSet

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(double,int)"></a>
# replicate
replicate( double val, int len0 ) &rarr; WritableDataSet

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(double,int,int)"></a>
# replicate
replicate( double val, int len0, int len1 ) &rarr; WritableDataSet

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(double,int,int,int)"></a>
# replicate
replicate( double val, int len0, int len1, int len2 ) &rarr; WritableDataSet

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(double,int,int,int,int)"></a>
# replicate
replicate( double val, int len0, int len1, int len2, int len3 ) &rarr; WritableDataSet

returns rank 4 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(float,int)"></a>
# replicate
replicate( float val, int len0 ) &rarr; WritableDataSet

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(float,int,int)"></a>
# replicate
replicate( float val, int len0, int len1 ) &rarr; WritableDataSet

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(float,int,int,int)"></a>
# replicate
replicate( float val, int len0, int len1, int len2 ) &rarr; WritableDataSet

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="replicate(org.das2.qds.QDataSet,int)"></a>
# replicate
replicate( QDataSet val, int len0 ) &rarr; MutablePropertyDataSet

returns a rank N+1 dataset by repeating the rank N dataset, so
 all records will have the same value. E.g. result.value(i,j)= val.value(j)

### Parameters:
val - the rank N dataset
<br>len0 - the number of times to repeat

### Returns:
rank N+1 dataset.


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">search for examples</a>
***
<a name="rescale(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# rescale
rescale( QDataSet data, QDataSet min, QDataSet max ) &rarr; QDataSet

calculate the range of data, then rescale it so that the smallest
 values becomes min and the largest values becomes max.

### Parameters:
data - rank 1 dataset (TODO: easily modify this to support rank N)
<br>min - rank 0 min
<br>max - rank 0 max

### Returns:
rescaled data.


<a href="https://github.com/autoplot/dev/search?q=rescale&unscoped_q=rescale">search for examples</a>
***
<a name="rescaleRange(org.das2.qds.QDataSet,double,double)"></a>
# rescaleRange
rescaleRange( QDataSet dr, double min, double max ) &rarr; QDataSet

returns rank 1 QDataSet range relative to range "dr", where 0. is the minimum, and 1. is the maximum.
 For example rescaleRange(ds,1,2) is scanNext, rescaleRange(ds,0.5,1.5) is zoomOut.  This is similar
 to the DatumRange rescale functions.

### Parameters:
dr - a QDataSet with bins and with nonzero width.
<br>min - the new min normalized with respect to this range.  0. is this range's min, 1 is this range's max, -1 is
 min-width.
<br>max - the new max normalized with respect to this range.  0. is this range's min, 1 is this range's max, -1 is
 min-width.

### Returns:
new rank 1 QDataSet range.


<a href="https://github.com/autoplot/dev/search?q=rescaleRange&unscoped_q=rescaleRange">search for examples</a>
***
<a name="rescaleRangeLogLin(org.das2.qds.QDataSet,double,double)"></a>
# rescaleRangeLogLin
rescaleRangeLogLin( QDataSet dr, double min, double max ) &rarr; QDataSet

like rescaleRange, but look at log/lin flag.

### Parameters:
dr - 
<br>min - 
<br>max - 

### Returns:
two-element rank 1 QDataSet

### See Also:
<a href='org.das2.qds.QDataSet#SCALE_TYPE'>QDataSet#SCALE_TYPE</a> <br>

<a href="https://github.com/autoplot/dev/search?q=rescaleRangeLogLin&unscoped_q=rescaleRangeLogLin">search for examples</a>
***
<a name="reverse(org.das2.qds.QDataSet)"></a>
# reverse
reverse( QDataSet ds ) &rarr; QDataSet

returns the reverse of the rank 1 dataset.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=reverse&unscoped_q=reverse">search for examples</a>
<a name="reverse(java.lang.Object)"></a>
***
<a name="rgbColorDataset(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# rgbColorDataset
rgbColorDataset( QDataSet red, QDataSet green, QDataSet blue ) &rarr; QDataSet

create a dataset of RGB colors.  The output is
 int(red)*256*256 + int(green)*256 + int(blue)
 with the units of Units.rgbColor

### Parameters:
red - the red component, from 0 to 255
<br>green - the green component, from 0 to 255
<br>blue - the blue component, from 0 to 255

### Returns:
the rgb encoded colors.


<a href="https://github.com/autoplot/dev/search?q=rgbColorDataset&unscoped_q=rgbColorDataset">search for examples</a>
***
<a name="ripples(int)"></a>
# ripples
ripples( int len0 ) &rarr; QDataSet

rank 1 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index

### Returns:
rank 1 dataset for demos and testing.


<a href="https://github.com/autoplot/dev/search?q=ripples&unscoped_q=ripples">search for examples</a>
***
<a name="ripples(int,int)"></a>
# ripples
ripples( int len0, int len1 ) &rarr; QDataSet

rank 2 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
rank 2 dataset for demos and testing.


<a href="https://github.com/autoplot/dev/search?q=ripples&unscoped_q=ripples">search for examples</a>
***
<a name="ripples(int,int,int)"></a>
# ripples
ripples( int len0, int len1, int len2 ) &rarr; QDataSet

rank 3 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
rank 3 dataset for demos and testing.


<a href="https://github.com/autoplot/dev/search?q=ripples&unscoped_q=ripples">search for examples</a>
***
<a name="ripples(int,int,int,int)"></a>
# ripples
ripples( int len0, int len1, int len2, int len3 ) &rarr; QDataSet

rank 4 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

### Returns:
rank 4 dataset for demos and testing.


<a href="https://github.com/autoplot/dev/search?q=ripples&unscoped_q=ripples">search for examples</a>
***
<a name="ripplesJoinSpectrogramTimeSeries(int)"></a>
# ripplesJoinSpectrogramTimeSeries
ripplesJoinSpectrogramTimeSeries( int len ) &rarr; QDataSet

return fake position data for testing
 result is rank 3 bundle [3,len/3,27*]

### Parameters:
len - the total number of records.

### Returns:
an example join spectrogram time series.

### See Also:
<a href='Schemes#irregularJoin()'>Schemes#irregularJoin()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=ripplesJoinSpectrogramTimeSeries&unscoped_q=ripplesJoinSpectrogramTimeSeries">search for examples</a>
***
<a name="ripplesPitchAngleDistribution()"></a>
# ripplesPitchAngleDistribution
ripplesPitchAngleDistribution(  ) &rarr; QDataSet

return an example of a QDataSet containing a pitch angle distribution.  This is
 a rank 2 dataset with angle in radians for DEPEND_0 and radius for DEPEND_1.

### Parameters:

### Returns:
an example pitch angle distribution.


<a href="https://github.com/autoplot/dev/search?q=ripplesPitchAngleDistribution&unscoped_q=ripplesPitchAngleDistribution">search for examples</a>
***
<a name="ripplesSpectrogramTimeSeries(int)"></a>
# ripplesSpectrogramTimeSeries
ripplesSpectrogramTimeSeries( int len ) &rarr; QDataSet

return fake position data for testing
 result is rank 2 bundle [len,27]

### Parameters:
len - the number of records

### Returns:
fake position data for testing


<a href="https://github.com/autoplot/dev/search?q=ripplesSpectrogramTimeSeries&unscoped_q=ripplesSpectrogramTimeSeries">search for examples</a>
***
<a name="ripplesTimeSeries(int)"></a>
# ripplesTimeSeries
ripplesTimeSeries( int len ) &rarr; QDataSet

return fake rank 1 data timeseries for testing

### Parameters:
len - number of records

### Returns:
fake rank 1 data timeseries for testing


<a href="https://github.com/autoplot/dev/search?q=ripplesTimeSeries&unscoped_q=ripplesTimeSeries">search for examples</a>
***
<a name="ripplesVectorTimeSeries(int)"></a>
# ripplesVectorTimeSeries
ripplesVectorTimeSeries( int len ) &rarr; QDataSet

return fake position data for testing.
 result is rank 2 bundle [len,3]

### Parameters:
len - number of records

### Returns:
vector time series.


<a href="https://github.com/autoplot/dev/search?q=ripplesVectorTimeSeries&unscoped_q=ripplesVectorTimeSeries">search for examples</a>
***
<a name="ripplesWaveformTimeSeries(int)"></a>
# ripplesWaveformTimeSeries
ripplesWaveformTimeSeries( int len ) &rarr; QDataSet

return fake waveform data for testing
 result is rank 2 bundle [len,512]

### Parameters:
len - number of 512-element waveforms.

### Returns:
rank 2 waveform


<a href="https://github.com/autoplot/dev/search?q=ripplesWaveformTimeSeries&unscoped_q=ripplesWaveformTimeSeries">search for examples</a>
***
<a name="round(org.das2.qds.QDataSet)"></a>
# round
round( QDataSet ds1 ) &rarr; QDataSet

element-wise round function.  0.5 is round up.

### Parameters:
ds1 - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=round&unscoped_q=round">search for examples</a>
<a name="round(java.lang.Object)"></a>
***
<a name="round(org.das2.qds.QDataSet,int)"></a>
# round
round( QDataSet ds1, int ndigits ) &rarr; QDataSet

element-wise round function, which rounds to i decimal places.
 0.5 is round up.

### Parameters:
ds1 - the dataset.
<br>ndigits - round to this number of digits after the decimal point (e.g. 1=0.1 2=0.01 -1=10)

### Returns:
dataset with the same geometry with each value rounded.


<a href="https://github.com/autoplot/dev/search?q=round&unscoped_q=round">search for examples</a>
<a name="round(java.lang.Object,int)"></a>
***
<a name="safeName(String)"></a>
# safeName
safeName( java.lang.String suggest ) &rarr; java.lang.String

made a Java-style identifier from the provided string
 See Autoplot/src/scripts/safeName.jy which demonstrates this.

### Parameters:
suggest - a name, possibly containing spaces and illegal characters

### Returns:
a Java-style identifier


<a href="https://github.com/autoplot/dev/search?q=safeName&unscoped_q=safeName">search for examples</a>
***
<a name="saferName(String)"></a>
# saferName
saferName( java.lang.String suggest ) &rarr; java.lang.String

extra spaces and pipes cause problems in the Operations text field.  Provide so that data sources can provide
 safer names, while we test safe-name requirements on a broader test set.  Use of this method will allow us to see
 where changes are needed.  TODO: where is this used?

### Parameters:
suggest - a name, possibly containing pipes (|)

### Returns:
suggest, but with pipe converted to underscore.


<a href="https://github.com/autoplot/dev/search?q=saferName&unscoped_q=saferName">search for examples</a>
***
<a name="sawtooth(org.das2.qds.QDataSet)"></a>
# sawtooth
sawtooth( QDataSet t ) &rarr; QDataSet

generates a sawtooth from the tags, where a peak occurs with a period 2*PI.
 All values of T should be ge zero.  TODO: I think there should be a modp 
 function that is always positive. (-93 % 10 &rarr;7 though...)

### Parameters:
t - the independent values

### Returns:
/|/|/| sawtooth wave with a period of 2 PI.


<a href="https://github.com/autoplot/dev/search?q=sawtooth&unscoped_q=sawtooth">search for examples</a>
***
<a name="shortarr(int)"></a>
# shortarr
shortarr( int len0 ) &rarr; QDataSet

create a dataset filled with zeros, stored in 2-byte signed shorts.
 Note that shortarr is equivalent to intarr in IDL, containing integer
 values from -32768 to 32767.

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.

### See Also:
<a href='#zeros(int)'>zeros(int)</a> <br>
<a href='#dblarr(int)'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=shortarr&unscoped_q=shortarr">search for examples</a>
***
<a name="shortarr(int,int)"></a>
# shortarr
shortarr( int len0, int len1 ) &rarr; QDataSet

create a rank 2 dataset filled with zeros, stored in 2-byte shorts.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
rank 2 dataset filled with zeros.


<a href="https://github.com/autoplot/dev/search?q=shortarr&unscoped_q=shortarr">search for examples</a>
***
<a name="shortarr(int,int,int)"></a>
# shortarr
shortarr( int len0, int len1, int len2 ) &rarr; QDataSet

create a rank 3 dataset filled with zeros, stored in 2-byte shorts.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
rank 3 dataset filled with zeros.


<a href="https://github.com/autoplot/dev/search?q=shortarr&unscoped_q=shortarr">search for examples</a>
***
<a name="shuffle(org.das2.qds.QDataSet)"></a>
# shuffle
shuffle( QDataSet ds ) &rarr; QDataSet

returns a rank 1 dataset of indeces that shuffle the rank 1 dataset ds
<blockquote><pre>
s= shuffle( ds )
dsShuffled= ds[s]
</pre></blockquote>

### Parameters:
ds - rank 1 dataset

### Returns:
rank 1 dataset of integer indeces.

### See Also:
<a href='#sort(org.das2.qds.QDataSet)'>sort(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=shuffle&unscoped_q=shuffle">search for examples</a>
<a name="shuffle(java.lang.Object)"></a>
***
<a name="signum(org.das2.qds.QDataSet)"></a>
# signum
signum( QDataSet ds1 ) &rarr; QDataSet

Returns the signum function of the argument; zero if the argument is 
 zero, 1.0 if the argument is greater than zero, -1.0 if the argument 
 is less than zero.

### Parameters:
ds1 - 

### Returns:
QDataSet

### See Also:
<a href='#copysign'>copysign</a> <br>
<a href='#negate'>negate</a> <br>

<a href="https://github.com/autoplot/dev/search?q=signum&unscoped_q=signum">search for examples</a>
<a name="signum(java.lang.Object)"></a>
***
<a name="sin(org.das2.qds.QDataSet)"></a>
# sin
sin( QDataSet ds ) &rarr; QDataSet

element-wise sin.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=sin&unscoped_q=sin">search for examples</a>
<a name="sin(java.lang.Object)"></a>
***
<a name="sinh(org.das2.qds.QDataSet)"></a>
# sinh
sinh( QDataSet ds ) &rarr; QDataSet

element-wise sinh.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=sinh&unscoped_q=sinh">search for examples</a>
<a name="sinh(java.lang.Object)"></a>
***
<a name="size(org.das2.qds.QDataSet)"></a>
# size
size( QDataSet ds ) &rarr; int[]

returns the number of elements in each index.  E.g:
<blockquote><pre>
 ds= zeros(3,4)
 print size(ds) # returns "3,4"
 </pre></blockquote>
 Note datasets need not have the same number of elements in each record.
 This is often the case however, and a "qube" dataset has this property.

### Parameters:
ds - a qube dataset.

### Returns:
the array containing number of elements in each index.


<a href="https://github.com/autoplot/dev/search?q=size&unscoped_q=size">search for examples</a>
***
<a name="slice0(org.das2.qds.QDataSet,int)"></a>
# slice0
slice0( QDataSet ds, int idx ) &rarr; QDataSet



### Parameters:
ds - the rank N (N&gt;0) or more dataset
<br>idx - the index

### Returns:
rank N-1 dataset

### See Also:
<a href='org.das2.qds.QDataSet#slice(int)'>QDataSet#slice(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=slice0&unscoped_q=slice0">search for examples</a>
***
<a name="slice0(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# slice0
slice0( QDataSet ds, QDataSet sliceds ) &rarr; QDataSet

returns the slice at the given slice location.  The dataset
 must have monotonic DEPEND_0.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
the slice at the given location

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>trim(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=slice0&unscoped_q=slice0">search for examples</a>
***
<a name="slice1(org.das2.qds.QDataSet,int)"></a>
# slice1
slice1( QDataSet ds, int idx ) &rarr; QDataSet



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet

### See Also:
<a href='org.das2.qds.DataSetOps#slice1(org.das2.qds.QDataSet, int)'>org.das2.qds.DataSetOps#slice1(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=slice1&unscoped_q=slice1">search for examples</a>
***
<a name="slice1(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# slice1
slice1( QDataSet ds, QDataSet sliceds ) &rarr; QDataSet

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=slice1&unscoped_q=slice1">search for examples</a>
***
<a name="slice2(org.das2.qds.QDataSet,int)"></a>
# slice2
slice2( QDataSet ds, int idx ) &rarr; QDataSet



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet

### See Also:
<a href='org.das2.qds.DataSetOps#slice2(org.das2.qds.QDataSet, int)'>org.das2.qds.DataSetOps#slice2(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=slice2&unscoped_q=slice2">search for examples</a>
***
<a name="slice2(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# slice2
slice2( QDataSet ds, QDataSet sliceds ) &rarr; QDataSet

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=slice2&unscoped_q=slice2">search for examples</a>
***
<a name="slice3(org.das2.qds.QDataSet,int)"></a>
# slice3
slice3( QDataSet ds, int idx ) &rarr; QDataSet



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet

### See Also:
<a href='org.das2.qds.DataSetOps#slice3(org.das2.qds.QDataSet, int)'>org.das2.qds.DataSetOps#slice3(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=slice3&unscoped_q=slice3">search for examples</a>
***
<a name="slice3(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# slice3
slice3( QDataSet ds, QDataSet sliceds ) &rarr; QDataSet

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=slice3&unscoped_q=slice3">search for examples</a>
***
<a name="slices(org.das2.qds.QDataSet,java.lang.Object[])"></a>
# slices
slices( QDataSet ds, java.lang.Object[] args ) &rarr; QDataSet

slice each dimension in one call, so that chaining isn't required to slice multiple dimensions at once.

### Parameters:
ds - the dataset
<br>args - varargs list of integers that are slice indeces, or "" or ":" to mean don't slice

### Returns:
the dataset with slices performed.


<a href="https://github.com/autoplot/dev/search?q=slices&unscoped_q=slices">search for examples</a>
***
<a name="smooth(org.das2.qds.QDataSet,int)"></a>
# smooth
smooth( QDataSet ds, int size ) &rarr; QDataSet

run boxcar average over the dataset, returning a dataset of same geometry.  Points near the edge are simply copied from the
 source dataset.  The result dataset contains a property "weights" that is the weights for each point.  
 
 For rank 2 datasets, the smooth is done on the zeroth dimension, typically time.  Note IDL does the smooth 
 in both X and Y.

### Parameters:
ds - a rank 1 or rank 2 dataset of length N
<br>size - the number of adjacent bins to average

### Returns:
rank 1 or rank 2 dataset of length N

### See Also:
<a href='#smooth2d(org.das2.qds.QDataSet, int, int)'>smooth2d(QDataSet, int, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=smooth&unscoped_q=smooth">search for examples</a>
<a name="smooth(java.lang.Object,int)"></a>
***
<a name="smooth1(org.das2.qds.QDataSet,int)"></a>
# smooth1
smooth1( QDataSet ds, int size ) &rarr; QDataSet

smooth over the first dimension (not the zeroth).  For example,
 for ds[Time,Energy], this will smooth over energy.

### Parameters:
ds - rank 2 dataset.
<br>size - the boxcar size

### Returns:
smoothed dataset with the same geometry.


<a href="https://github.com/autoplot/dev/search?q=smooth1&unscoped_q=smooth1">search for examples</a>
***
<a name="smooth2d(org.das2.qds.QDataSet,int,int)"></a>
# smooth2d
smooth2d( QDataSet ds, int n0, int n1 ) &rarr; QDataSet

smooth in both the first and second dimensions.  Presently, this just calls smooth and then smooth1.

### Parameters:
ds - rank 2 data
<br>n0 - the boxcar size in the first dimension
<br>n1 - the boxcar size in the second dimension

### Returns:
data with the same geometry

### See Also:
<a href='#smooth(org.das2.qds.QDataSet, int)'>smooth(QDataSet, int)</a> <br>
<a href='#smooth1(org.das2.qds.QDataSet, int)'>smooth1(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=smooth2d&unscoped_q=smooth2d">search for examples</a>
***
<a name="smoothFit(org.das2.qds.QDataSet,org.das2.qds.QDataSet,int)"></a>
# smoothFit
smoothFit( QDataSet xx, QDataSet yy, int size ) &rarr; QDataSet

run boxcar average over the dataset, returning a dataset of same geometry.  
 Points near the edge are fit to a line and replaced.  The result dataset 
 contains a property "weights" that is the weights for each point.

### Parameters:
xx - a rank 1 dataset of size N
<br>yy - a rank 1 dataset of size N
<br>size - the number of adjacent bins to average.  If size is greater than yy.length, size is reset to yy.length.

### Returns:
rank 1 dataset of size N


<a href="https://github.com/autoplot/dev/search?q=smoothFit&unscoped_q=smoothFit">search for examples</a>
<a name="smoothFit(java.lang.Object,java.lang.Object,int)"></a>
***
<a name="sort(org.das2.qds.QDataSet)"></a>
# sort
sort( QDataSet ds ) &rarr; QDataSet

returns a rank 1 dataset of indeces that sort the rank 1 dataset ds.
 This is not the dataset sorted.  For example:
<blockquote><pre>
ds= randn(2000)
s= sort( ds )
dsSorted= ds[s]
</pre></blockquote>
 Note the result will have the property MONOTONIC==Boolean.TRUE if 
 the data was sorted already.

### Parameters:
ds - rank 1 dataset

### Returns:
rank 1 dataset of indeces that sort the input dataset.

### See Also:
<a href='#shuffle(org.das2.qds.QDataSet)'>shuffle(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=sort&unscoped_q=sort">search for examples</a>
<a name="sort(java.lang.Object)"></a>
***
<a name="sqrt(org.das2.qds.QDataSet)"></a>
# sqrt
sqrt( QDataSet ds ) &rarr; QDataSet

element-wise sqrt.  See Ops.pow to square a number.

### Parameters:
ds - the dataset

### Returns:
the square root of the dataset, which will contain NaN where the data is negative.

### See Also:
<a href='#pow(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>pow(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=sqrt&unscoped_q=sqrt">search for examples</a>
<a name="sqrt(java.lang.Object)"></a>
***
<a name="square(org.das2.qds.QDataSet)"></a>
# square
square( QDataSet t ) &rarr; QDataSet

generates a square from the tags, where a the signal is 1 from 0-PI, 0 from PI-2*PI, etc.

### Parameters:
t - the independent values.

### Returns:
square wave with a period of 2 PI.


<a href="https://github.com/autoplot/dev/search?q=square&unscoped_q=square">search for examples</a>
***
<a name="stddev(java.lang.Object)"></a>
# stddev
stddev( Object o ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=stddev&unscoped_q=stddev">search for examples</a>
***
<a name="stddev(org.das2.qds.QDataSet)"></a>
# stddev
stddev( QDataSet ds ) &rarr; QDataSet

standard deviation function.

### Parameters:
ds - rank N dataset.

### Returns:
rank 0 dataset with units matching those of the input.


<a href="https://github.com/autoplot/dev/search?q=stddev&unscoped_q=stddev">search for examples</a>
***
<a name="subset(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# subset
subset( QDataSet ds, QDataSet w ) &rarr; QDataSet

return the data at the indices given.  This will be a rank 1 QDataSet.
 Often the indices are created with the "where" function, for example:
 <code>
 QDataSet r= Ops.subset( ds, Ops.where( Ops.gt( ds, 1 ) ) )
 </code>
 will return the subset of ds where ds is greater than 1.

### Parameters:
ds - rank N array, N &gt; 0.
<br>w - rank 1 dataset of length l indexing a rank 1 array, or rank 2 ds[l,N] indexing a rank N array.

### Returns:
rank 1 indeces.

### See Also:
<a href='#applyIndex(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>applyIndex(QDataSet, QDataSet)</a> applyIndex, which does the same thing.<br>

<a href="https://github.com/autoplot/dev/search?q=subset&unscoped_q=subset">search for examples</a>
***
<a name="subtract(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# subtract
subtract( QDataSet ds1, QDataSet ds2 ) &rarr; QDataSet

subtract one dataset from another.

### Parameters:
ds1 - a rank N dataset
<br>ds2 - a rank M dataset with compatible geometry

### Returns:
the element-wise difference of the two datasets.


<a href="https://github.com/autoplot/dev/search?q=subtract&unscoped_q=subtract">search for examples</a>
<a name="subtract(java.lang.Object,java.lang.Object)"></a>
***
<a name="synchronize(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# synchronize
synchronize( QDataSet ds1, QDataSet ds ) &rarr; QDataSet

The first dataset's timetags are used to 
 synchronize the second dataset to a set of common timetags. Presently,
 only interpolation is used, but other methods may be introduced soon.
 Note that when one of the dataset's DEPEND_0 is not monotonic, a 
 monotonic subset of its points will be used.
 Ordinal units use the nearest neighbor interpolation.

### Parameters:
ds1 - the dataset providing timetags, or the timetags themselves.
<br>ds - the single datasets to synch up.

### Returns:
the single dataset evaluated at the other dataset's timetags.

### See Also:
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>synchronizeNN(QDataSet, QDataSet)</a> <br>
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>synchronize(QDataSet, QDataSet...)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=synchronize&unscoped_q=synchronize">search for examples</a>
***
<a name="synchronize(org.das2.qds.QDataSet,QDataSet[])"></a>
# synchronize
synchronize( QDataSet dsTarget, QDataSet[] dsSources ) &rarr; java.util.List

The first dataset's timetags are used to 
 synchronize the list of datasets to a set of common timetags. Presently,
 only interpolation is used, but other methods may be introduced soon.
 Note that when one of the dataset's DEPEND_0 is not monotonic, a 
 monotonic subset of its points will be used.
 Ordinal units use the nearest neighbor interpolation.

### Parameters:
dsTarget - the dataset providing timetags, or the timetags themselves.
<br>dsSources - the N datasets to synch up.

### Returns:
a list of N datasets, synchronized

### See Also:
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>synchronizeNN(QDataSet, QDataSet...)</a> <br>
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>synchronize(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=synchronize&unscoped_q=synchronize">search for examples</a>
***
<a name="synchronizeNN(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# synchronizeNN
synchronizeNN( QDataSet ds1, QDataSet ds ) &rarr; QDataSet

The first dataset's timetags are used to 
 synchronize the second dataset to a set of common timetags, using
 nearest neighbor interpolation. 
 Note that when one of the dataset's DEPEND_0 is not monotonic, a 
 monotonic subset of its points will be used.
 Ordinal units use the nearest neighbor interpolation.

### Parameters:
ds1 - the dataset providing timetags, or the timetags themselves.
<br>ds - the single datasets to synch up.

### Returns:
the single dataset evaluated at the other dataset's timetags.

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>synchronize(QDataSet, QDataSet)</a> <br>
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>synchronizeNN(QDataSet, QDataSet...)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=synchronizeNN&unscoped_q=synchronizeNN">search for examples</a>
***
<a name="synchronizeNN(org.das2.qds.QDataSet,QDataSet[])"></a>
# synchronizeNN
synchronizeNN( QDataSet ds1, QDataSet[] dss ) &rarr; java.util.List

The first dataset's timetags are used to 
 synchronize the list of datasets to a set of common timetags, using
 nearest neighbor interpolation.
 Note that when one of the dataset's DEPEND_0 is not monotonic, a 
 monotonic subset of its points will be used.

### Parameters:
ds1 - the dataset providing timetags, or the timetags themselves.
<br>dss - the N datasets, each either rank 1 or rank 2.

### Returns:
a list of N datasets, synchronized

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>synchronize(QDataSet, QDataSet...)</a> <br>
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>synchronizeNN(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=synchronizeNN&unscoped_q=synchronizeNN">search for examples</a>
***
<a name="synchronizeOne(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# synchronizeOne
synchronizeOne( QDataSet dsTarget, QDataSet dsSource ) &rarr; QDataSet

The first dataset's timetags are used to 
 synchronize the single dataset to common timetags. Presently,
 data from dsSource will be interpolated to create data at dsTarget timetag
 locations, but other methods may be introduced soon.
 Ordinal units use the nearest neighbor interpolation.

### Parameters:
dsTarget - the dataset providing timetags, or the timetags themselves.
<br>dsSource - the dataset to synch up.  Its timetags must be monotonically increasing and non-repeating.

### Returns:
the one dataset, synchronized.

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>synchronize(QDataSet, QDataSet...)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=synchronizeOne&unscoped_q=synchronizeOne">search for examples</a>
***
<a name="taggen(double,double,int,Units)"></a>
# taggen
taggen( double base, double dcadence, int len0, Units units ) &rarr; MutablePropertyDataSet

creates tags.  First tag will be start and they will increase by cadence.  Units specifies
 the units of each tag.

### Parameters:
base - 
<br>dcadence - 
<br>len0 - 
<br>units - 

### Returns:
MutablePropertyDataSet


<a href="https://github.com/autoplot/dev/search?q=taggen&unscoped_q=taggen">search for examples</a>
***
<a name="tan(org.das2.qds.QDataSet)"></a>
# tan
tan( QDataSet ds ) &rarr; QDataSet

element-wise tan.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=tan&unscoped_q=tan">search for examples</a>
<a name="tan(java.lang.Object)"></a>
***
<a name="tanh(org.das2.qds.QDataSet)"></a>
# tanh
tanh( QDataSet ds ) &rarr; QDataSet

element-wise tanh.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=tanh&unscoped_q=tanh">search for examples</a>
<a name="tanh(java.lang.Object)"></a>
***
<a name="timegen(String,String,int)"></a>
# timegen
timegen( java.lang.String baseTime, java.lang.String cadence, int len0 ) &rarr; QDataSet

returns rank 1 dataset with values that are times.

### Parameters:
baseTime - e.g. "2003-02-04T00:00"
<br>cadence - e.g. "4.3 sec" "1 day"
<br>len0 - the number of elements.

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=timegen&unscoped_q=timegen">search for examples</a>
***
<a name="toDegrees(org.das2.qds.QDataSet)"></a>
# toDegrees
toDegrees( QDataSet ds ) &rarr; QDataSet

convert the data to degrees by multiplying each element by 180/PI.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=toDegrees&unscoped_q=toDegrees">search for examples</a>
<a name="toDegrees(java.lang.Object)"></a>
***
<a name="toRadians(org.das2.qds.QDataSet)"></a>
# toRadians
toRadians( QDataSet ds ) &rarr; QDataSet

convert the data to radians by multiplying each element by PI/180.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - 

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=toRadians&unscoped_q=toRadians">search for examples</a>
<a name="toRadians(java.lang.Object)"></a>
***
<a name="toTimeDataSet(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# toTimeDataSet
toTimeDataSet( QDataSet years, QDataSet mons, QDataSet days, QDataSet hour, QDataSet minute, QDataSet second, QDataSet nano ) &rarr; QDataSet

return a rank 1 dataset of times.  All inputs should be rank 1 dataset (for now) or null.

### Parameters:
years - the years. (2010) Less than 100 is interpreted as 19xx.
<br>mons - the months (1..12), or null.  If null, then days are day of year.  These are interpreted as integers
<br>days - the day of month (1..28) or day of year.  This may be fractional.
<br>hour - null or the hours of the day.
<br>minute - null or the minutes of the day
<br>second - null or the seconds of the day
<br>nano - null or the nanoseconds (1e-9) of the day

### Returns:
rank 1 time data set.


<a href="https://github.com/autoplot/dev/search?q=toTimeDataSet&unscoped_q=toTimeDataSet">search for examples</a>
<a name="toTimeDataSet(java.lang.Object,java.lang.Object,java.lang.Object,java.lang.Object,java.lang.Object,java.lang.Object,java.lang.Object)"></a>
***
<a name="total(org.das2.qds.QDataSet)"></a>
# total
total( QDataSet ds ) &rarr; double

return the total of all the elements in the dataset.  If there are 
 invalid measurements, then fill is returned.
 Does not support BINS or BUNDLE dimensions.

### Parameters:
ds - 

### Returns:
the unweighted total of the dataset, or -1e31 if fill was encountered.

### See Also:
<a href='#total(org.das2.qds.QDataSet, int)'>total(QDataSet, int)</a> total, which should be used instead.<br>

<a href="https://github.com/autoplot/dev/search?q=total&unscoped_q=total">search for examples</a>
***
<a name="total(org.das2.qds.QDataSet,ProgressMonitor)"></a>
# total
total( QDataSet ds, ProgressMonitor mon ) &rarr; double

return the total of all the elements in the dataset.  If there are 
 invalid measurements, then fill is returned.
 Does not support BINS or BUNDLE dimensions.

### Parameters:
ds - 
<br>mon - progress monitor

### Returns:
the unweighted total of the dataset, or -1e31 if fill was encountered.

### See Also:
<a href='#total(org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>total(QDataSet, int, org.das2.util.monitor.ProgressMonitor)</a> total, which should be used instead.<br>

<a href="https://github.com/autoplot/dev/search?q=total&unscoped_q=total">search for examples</a>
***
<a name="total(org.das2.qds.QDataSet,int)"></a>
# total
total( QDataSet ds, int dim ) &rarr; QDataSet

reduce the dataset's rank by totaling all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.  N=1,2,3,4
<br>dim - zero-based index number.

### Returns:
rank N-1 dataset.

### See Also:
<a href='#total(org.das2.qds.QDataSet)'>total(QDataSet)</a> total(ds) total, which is an earlier deprecated routine.<br>
<a href='#reduceSum(org.das2.qds.QDataSet, int)'>reduceSum(QDataSet, int)</a> reduceSum, which skips invalid data.<br>

<a href="https://github.com/autoplot/dev/search?q=total&unscoped_q=total">search for examples</a>
***
<a name="total(org.das2.qds.QDataSet,int,ProgressMonitor)"></a>
# total
total( QDataSet ds, int dim, ProgressMonitor mon ) &rarr; QDataSet

reduce the dataset's rank by totaling all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.  N=1,2,3,4
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
the rank N-1 qube dataset.


<a href="https://github.com/autoplot/dev/search?q=total&unscoped_q=total">search for examples</a>
***
<a name="transpose(org.das2.qds.QDataSet)"></a>
# transpose
transpose( QDataSet ds ) &rarr; QDataSet

transpose the rank 2 dataset.  result[i,j]= ds[j,i] for each i,j.

### Parameters:
ds - rank 2 dataset

### Returns:
rank 2 dataset


<a href="https://github.com/autoplot/dev/search?q=transpose&unscoped_q=transpose">search for examples</a>
<a name="transpose(java.lang.Object)"></a>
***
<a name="trim(org.das2.qds.QDataSet,int,int)"></a>
# trim
trim( QDataSet ds, int st, int en ) &rarr; QDataSet

trim the dataset to the indeces on the zeroth dimension.  Note
 the trim function can also be called directly.

### Parameters:
ds - the dataset to be trimmed.
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim(org.das2.qds.QDataSet,DatumRange)"></a>
# trim
trim( QDataSet ds, DatumRange dr ) &rarr; QDataSet

return the trim of the dataset ds where its DEPEND_0 (typically xtags) are
 within the range dr.

### Parameters:
ds - a rank 1 or greater dataset
<br>dr - a range in the same units as ds

### Returns:
the subset of the data.

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>trim(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim(org.das2.qds.QDataSet,java.lang.Object)"></a>
# trim
trim( QDataSet ds, Object odr ) &rarr; QDataSet

return the trim of the dataset ds where its DEPEND_0 (typically xtags) are
 within the range dr.

### Parameters:
ds - a rank 1 or greater dataset
<br>odr - an object which can be interpretted as a range.

### Returns:
the subset of the data.

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>trim(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# trim
trim( QDataSet ds, QDataSet st, QDataSet en ) &rarr; QDataSet

return the trim of the dataset ds where its DEPEND_0 (typically xtags) are
 within the range dr.  For example,
 if ds was 7-days from 2014-01-01 through 2014-01-07, and st=2014-01-02
 and en=2014-01-03 then just the records collected on this one day would
 be returned.

### Parameters:
ds - the dataset to be trimmed, with a rank 1 monotonic DEPEND_0.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
the subset of the data.

### See Also:
<a href='#slice0(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>slice0(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim(int,org.das2.qds.QDataSet,int,int)"></a>
# trim
trim( int dim, QDataSet ds, int st, int en ) &rarr; QDataSet

trim the qube dataset on any of its indices, for example ds[:,:,5:10]
 would use this operation.

### Parameters:
dim - the index (0, 1, 2, 3, or 4) on which to trim.
<br>ds - the dataset, which must be a qube.
<br>st - the first index, inclusive
<br>en - the last index, exclusive

### Returns:
the trimmed dataset with same number of dimensions and fewer indeces in one dimension.


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim(int,org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# trim
trim( int dim, QDataSet ds, QDataSet st, QDataSet en ) &rarr; QDataSet

trim the qube dataset on any of its indices, for example ds[:,:,5:10]
 would use this operation.

### Parameters:
dim - the index (0, 1, 2, 3, or 4) on which to trim.
<br>ds - the dataset, which must be a qube.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
the trimmed dataset with same number of dimensions and fewer indeces in one dimension.


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">search for examples</a>
***
<a name="trim1(org.das2.qds.QDataSet,org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# trim1
trim1( QDataSet ds, QDataSet st, QDataSet en ) &rarr; QDataSet

return the trim of the dataset ds where its DEPEND_1 (typically ytags) are
 within the range dr.  For example,
 if ds was frequencies from 10 Hz to 1e8 Hz, trim1( ds, 100Hz, 1000Hz ) would
 return just the data in this range.

### Parameters:
ds - the dataset to be trimmed, with a rank 1 monotonic DEPEND_1.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
the subset of the data.

### See Also:
<a href='#slice1(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>slice1(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trim1&unscoped_q=trim1">search for examples</a>
***
<a name="trim1(org.das2.qds.QDataSet,int,int)"></a>
# trim1
trim1( QDataSet ds, int st, int en ) &rarr; QDataSet

trim on the first (not zeroth) dimension.  This is to help with 
 unbundling the timeranges from an events dataset.

### Parameters:
ds - the dataset, rank 2 or greater
<br>st - the first index
<br>en - the last index, exclusive.

### Returns:
the trimmed dataset.


<a href="https://github.com/autoplot/dev/search?q=trim1&unscoped_q=trim1">search for examples</a>
***
<a name="unbundle(org.das2.qds.QDataSet,String)"></a>
# unbundle
unbundle( QDataSet ds, java.lang.String name ) &rarr; QDataSet

Extract the named bundled dataset.  For example, extract B_x from bundle of components.

### Parameters:
ds - the bundle of datasets, often rank 2 with BUNDLE_1 property
<br>name - the name of the bundled dataset, or "ch_&lt;i&gt;" where i is the dataset number

### Returns:
the named dataset

### See Also:
<a href='#unbundle(org.das2.qds.QDataSet, int)'>unbundle(QDataSet, int)</a> <br>
<a href='DataSetOps#bundleNames(org.das2.qds.QDataSet)'>DataSetOps#bundleNames(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=unbundle&unscoped_q=unbundle">search for examples</a>
***
<a name="unbundle(org.das2.qds.QDataSet,int)"></a>
# unbundle
unbundle( QDataSet ds, int i ) &rarr; QDataSet

Extract a bundled dataset from a bundle of datasets.  The input should
 be a rank 2 dataset with the property BUNDLE_1 set to a bundle descriptor
 dataset.  See BundleDataSet for more semantics.  Note we support the case
 where DEPEND_1 has EnumerationUnits, and this is the same as slice1.

### Parameters:
ds - the bundle dataset.
<br>i - index of the dataset to extract. If the index is within a high-rank dataset, then the entire dataset is returned.

### Returns:
the i-th dataset from the bundle.


<a href="https://github.com/autoplot/dev/search?q=unbundle&unscoped_q=unbundle">search for examples</a>
***
<a name="unbundleBins(org.das2.qds.QDataSet,int)"></a>
# unbundleBins
unbundleBins( QDataSet ds, int i ) &rarr; QDataSet

convenient method for getting the times from an events dataset, this
 unbundles the startTimes at i and the stopTimes at i+1 to a bins dataset.
 The second column can be durations as well.

### Parameters:
ds - the bundle.
<br>i - the index, 0 for a canonical events dataset.

### Returns:
rank 2 bins dataset.


<a href="https://github.com/autoplot/dev/search?q=unbundleBins&unscoped_q=unbundleBins">search for examples</a>
***
<a name="uniq(org.das2.qds.QDataSet)"></a>
# uniq
uniq( QDataSet ds ) &rarr; QDataSet

Return the unique indeces from the rank 1 dataset.  If the 
 set is not monotonic, then return unique indeces from the monotonic
 portions.

### Parameters:
ds - rank 1 dataset, sorted, or mostly sorted.

### Returns:
the element indeces.

### See Also:
<a href='#sort(java.lang.Object)'>sort(java.lang.Object)</a> <br>
<a href='#uniq(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>uniq(QDataSet, QDataSet)</a> <br>
<a href='#uniqValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>uniqValues(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=uniq&unscoped_q=uniq">search for examples</a>
***
<a name="uniq(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# uniq
uniq( QDataSet ds, QDataSet sort ) &rarr; QDataSet

Return the unique indeces from the rank 1 dataset, using sort to resort the indeces.
 If sort is null, then
 the dataset is assumed to be monotonic, and only repeating values are
 coalesced.  If sort is non-null, then it is the result of the function
 "sort" and should be a rank 1 list of indeces that sort the data.

### Parameters:
ds - rank 1 dataset, sorted, or mostly sorted.
<br>sort - null, or the rank 1 dataset of indeces

### Returns:
the indeces of the unique elements.

### See Also:
<a href='#uniqValues uniqValues, which returns the values.'>uniqValues uniqValues, which returns the values.</a> uniqValues, which returns the values.<br>

<a href="https://github.com/autoplot/dev/search?q=uniq&unscoped_q=uniq">search for examples</a>
***
<a name="uniqValues(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# uniqValues
uniqValues( QDataSet ds, QDataSet sort ) &rarr; QDataSet

return the unique elements from the dataset.  If sort is null, then
 the dataset is assumed to be monotonic, and only repeating values are
 coalesced.  If sort is non-null, then it is the result of the function
 "sort" and should be a rank 1 list of indeces that sort the data.

 renamed uniqValues from uniq to avoid confusion with the IDL command.

 This needs example code and should not be used for now.  See VirboAutoplot/src/scripts/test/testUniq.jy

### Parameters:
ds - rank 1 dataset, sorted, or mostly sorted.
<br>sort - null, or the rank 1 dataset of indeces

### Returns:
the subset of the data which is uniq.

### See Also:
<a href='#uniq uniq, which returns the indeces.'>uniq uniq, which returns the indeces.</a> uniq, which returns the indeces.<br>
<a href='#uniq(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>uniq(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=uniqValues&unscoped_q=uniqValues">search for examples</a>
***
<a name="unwrap(org.das2.qds.QDataSet,double)"></a>
# unwrap
unwrap( QDataSet ds, double discont ) &rarr; QDataSet

SciPy's unwrap function, used in demo of hilbertSciPy, which unwraps
 a function that exists in a modulo space so that the differences are 
 minimal.

### Parameters:
ds - rank 1 dataset, containing values from 0 to discont
<br>discont - the discont, such as PI, TAU, 24, 60, 360, etc.

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=unwrap&unscoped_q=unwrap">search for examples</a>
***
<a name="valid(org.das2.qds.QDataSet)"></a>
# valid
valid( QDataSet ds ) &rarr; QDataSet

returns a dataset with zero where the data is invalid, and positive 
 non-zero where the data is valid.  (This just returns the weights
 plane of the dataset.)
<blockquote><pre>
r= where( valid( ds ) )
</pre></blockquote>

### Parameters:
ds - a rank N dataset that might have FILL_VALUE, VALID_MIN or VALID_MAX
   set.

### Returns:
a rank N dataset with the same geometry, with zeros where the data
   is invalid and &gt;0 where the data is valid.


<a href="https://github.com/autoplot/dev/search?q=valid&unscoped_q=valid">search for examples</a>
***
<a name="variance(java.lang.Object)"></a>
# variance
variance( Object o ) &rarr; QDataSet



### Parameters:

### Returns:
QDataSet


<a href="https://github.com/autoplot/dev/search?q=variance&unscoped_q=variance">search for examples</a>
***
<a name="variance(org.das2.qds.QDataSet)"></a>
# variance
variance( QDataSet ds ) &rarr; QDataSet

variance function is the square of the stddev.

### Parameters:
ds - rank 1 dataset.

### Returns:
Rank 0 QDataSet containing the variance.  The result is currently dimensionless, but this will change.

### See Also:
<a href='#stddev'>stddev</a> <br>

<a href="https://github.com/autoplot/dev/search?q=variance&unscoped_q=variance">search for examples</a>
***
<a name="where(org.das2.qds.QDataSet)"></a>
# where
where( QDataSet ds ) &rarr; QDataSet

returns a dataset containing the indeces of where the dataset is non-zero.
 For a rank 1 dataset, returns a rank 1 dataset with indeces for the values.
 For a higher rank dataset, returns a rank 2 qube dataset with ds.rank()
 elements in the first dimension.  Note when the dataset is all zeros (false),
 the result is a zero-length array, as opposed to IDL which would return
 a -1 scalar.
 
 Note fill values are not included in the list, so it is not necessary that
 where(A).length + where(not A).length != where( A.or(not(A) ).length

 Note this is different from the SciPy "where" and similar to Matlab "find."

### Parameters:
ds - of any rank M, M&gt;0.

### Returns:
a rank 1 or rank 2 dataset with N by M elements, where N is the number
 of non-zero elements found.

### See Also:
<a href='#putValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>putValues(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=where&unscoped_q=where">search for examples</a>
<a name="where(java.lang.Object)"></a>
***
<a name="windowFunction(Ops.FFTFilterType,int)"></a>
# windowFunction
windowFunction( org.das2.qds.ops.Ops.FFTFilterType filt, int len ) &rarr; QDataSet

return a dataset for the given filter type.  The result will be rank 1 and length len.

### Parameters:
filt - the type of the window.
<br>len - the length of the window.

### Returns:
rank 1 QDataSet with length len.


<a href="https://github.com/autoplot/dev/search?q=windowFunction&unscoped_q=windowFunction">search for examples</a>
***
<a name="within(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# within
within( QDataSet ds, QDataSet bounds ) &rarr; QDataSet

return non-zero where the data in ds are within the bounds.  In Jython,
<blockquote><pre>
print within( [0,1,2,3,4], '2 to 4' ) --> [ 0,0,1,1,0 ]
print within( ttag, 'orbit:rbspa-pp:172' )
</pre></blockquote>
 
 Note, before March 2, 2015, this would incorrectly return the where of the result.

### Parameters:
ds - rank N dataset where N &gt; 0
<br>bounds - a rank 1 bounding box.

### Returns:
rank N dataset containing non-zero where the condition is true.

### See Also:
<a href='#without(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>without(QDataSet, QDataSet)</a> <br>
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>binsWithin(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=within&unscoped_q=within">search for examples</a>
<a name="within(java.lang.Object,java.lang.Object)"></a>
***
<a name="without(org.das2.qds.QDataSet,org.das2.qds.QDataSet)"></a>
# without
without( QDataSet ds, QDataSet bounds ) &rarr; QDataSet

return non-zero where the data in ds are outside of the bounds.  In Jython,
<blockquote><pre>
print without( [0,1,2,3,4], '2 to 4' ) --> [ 1,1,0,0,1 ]
print without( ttag, 'orbit:rbspa-pp:172' )
</pre></blockquote>
 Note if bounds contain fill, then everything is fill.

### Parameters:
ds - rank N dataset where N &gt; 0
<br>bounds - a rank 1 bounding box.

### Returns:
rank N dataset containing non-zero where the condition is true.

### See Also:
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>within(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=without&unscoped_q=without">search for examples</a>
<a name="without(java.lang.Object,java.lang.Object)"></a>
***
<a name="zeros(int)"></a>
# zeros
zeros( int len0 ) &rarr; WritableDataSet

return new dataset filled with zeros.

### Parameters:
len0 - 

### Returns:
WritableDataSet

### See Also:
<a href='#fltarr(int)'>fltarr(int)</a> fltarr, which stores the data in 4-byte floats.<br>

<a href="https://github.com/autoplot/dev/search?q=zeros&unscoped_q=zeros">search for examples</a>
***
<a name="zeros(int,int)"></a>
# zeros
zeros( int len0, int len1 ) &rarr; WritableDataSet

return new dataset filled with zeros.

### Parameters:
len0 - 
<br>len1 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=zeros&unscoped_q=zeros">search for examples</a>
***
<a name="zeros(int,int,int)"></a>
# zeros
zeros( int len0, int len1, int len2 ) &rarr; WritableDataSet

return new dataset filled with zeros.

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=zeros&unscoped_q=zeros">search for examples</a>
***
<a name="zeros(org.das2.qds.QDataSet)"></a>
# zeros
zeros( QDataSet ds ) &rarr; WritableDataSet

return a new dataset filled with zeroes that has the same geometry as
 the given dataset.
 Only supports QUBE datasets.

### Parameters:
ds - 

### Returns:
a new dataset with filled with zeroes with the same geometry.


<a href="https://github.com/autoplot/dev/search?q=zeros&unscoped_q=zeros">search for examples</a>