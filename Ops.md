# abs

abs( QDataSet ds1 ) &rarrow; QDataSet

element-wise abs.  For vectors, this returns the length of each element.
 Note Jython conflict needs to be resolved.  Note the result of this
 will have dimensionless units, and see magnitude for the more abstract
 operator.  
 For ratio-type units (Stevens) like "kms", the unit is preserved.

### Parameters:
ds1 - the dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Ops#magnitude(org.das2.qds.QDataSet) magnitude(ds), which preserves the sign.'>@see</a>

# abs

abs( java.lang.Object ds1 ) &rarrow; QDataSet

promote the list, double, array etc to QDataSet before taking abs.

### Parameters:
ds1 - list, double, array, etc

### Returns:
QDataSet ???<COMMENT>???


# accum

accum( QDataSet accumDs, QDataSet ds ) &rarrow; QDataSet

return an array that is the running sum of each element in the array,
 starting with the value accum.
 Result[i]= accum + total( ds[0:i+1] )

### Parameters:
accumDs - the initial value of the running sum.  Last value of Rank 0 or Rank 1 dataset is used, or may be null.
<br>ds - each element is added to the running sum

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#diff(org.das2.qds.QDataSet)'>@see</a>

# accum

accum( java.lang.Object accumDs, java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# accum

accum( QDataSet ds ) &rarrow; QDataSet

return an array that is the running sum of each element in the array,
 starting with the value accum.
 Result[i]= total( ds[0:i+1] )

### Parameters:
ds - each element is added to the running sum

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#diff(org.das2.qds.QDataSet)'>@see</a>

# accum

accum( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# acos

acos( QDataSet ds ) &rarrow; QDataSet

element-wise arccos.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# acos

acos( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# add

add( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#addGen(org.das2.qds.QDataSet, org.das2.qds.QDataSet, java.util.Map) addGen, which shows how units are resolved.'>@see</a>

# add

add( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet

add the two datasets which have the compatible geometry and units.

### Parameters:
ds1 - QDataSet, array, string, scalar argument
<br>ds2 - QDataSet, array, string, scalar argument with compatible geometry.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#dataset(java.lang.Object)'>@see</a>

# and

and( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

element-wise logical and function.  non-zero is true, zero is false.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#bitwiseAnd(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# and

and( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# append

append( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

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
QDataSet ???<COMMENT>???


# appendEvents

appendEvents( QDataSet ev1, QDataSet ev2 ) &rarrow; QDataSet

provide explicit method for appending two events scheme datasets.  This will probably be 
 deprecated, and this was added at 17:30 for a particular need.

### Parameters:
ev1 - 
<br>ev2 - 

### Returns:
QDataSet ???<COMMENT>???


# applyBinaryOp

applyBinaryOp( QDataSet ds1, QDataSet ds2, org.das2.qds.ops.Ops.BinaryOp op ) &rarrow; MutablePropertyDataSet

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
MutablePropertyDataSet ???<COMMENT>???


# applyBinaryOp

applyBinaryOp( java.lang.Object ds1, java.lang.Object ds2, org.das2.qds.ops.Ops.BinaryOp op ) &rarrow; MutablePropertyDataSet

As with applyBinaryOp, but promote compatible objects to QDataSet first.

### Parameters:
ds1 - the first operand
<br>ds2 - the second operand
<br>op - binary operation for each pair of elements

### Returns:
MutablePropertyDataSet ???<COMMENT>???

### See Also:
<a href='#dataset(java.lang.Object)'>@see</a>

# applyIndex

applyIndex( QDataSet vv, QDataSet ds, java.lang.Number fillValue ) &rarrow; WritableDataSet

apply the indeces, checking for out-of-bounds values.

### Parameters:
vv - values to return, a rank 1, N-element dataset.
<br>ds - the indeces.
<br>fillValue - the value to use when the index is out-of-bounds.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet) subset, which does the same thing.'>@see</a>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>@see</a>

# applyIndex

applyIndex( QDataSet ds, QDataSet r ) &rarrow; WritableDataSet

apply the indeces

### Parameters:
ds - values to return, a rank 1, N-element dataset.
<br>r - the indeces.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#subset(org.das2.qds.QDataSet, org.das2.qds.QDataSet) subset, which does the same thing.'>@see</a>
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>@see</a>

# applyIndex

applyIndex( java.lang.Object dso, QDataSet r ) &rarrow; WritableDataSet

apply the indeces

### Parameters:
dso - values to return, a rank 1, N-element dataset.
<br>r - the indices.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>@see</a>

# applyIndex

applyIndex( QDataSet ds, int dimension, QDataSet indices ) &rarrow; MutablePropertyDataSet

apply the indeces to the given dimension.

### Parameters:
ds - 
<br>dimension - 
<br>indices - 

### Returns:
MutablePropertyDataSet ???<COMMENT>???

### See Also:
<a href='SubsetDataSet'>@see</a>

# applyUnaryOp

applyUnaryOp( QDataSet ds1, org.das2.qds.ops.Ops.UnaryOp op ) &rarrow; MutablePropertyDataSet

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument
<br>op - the operation for each element.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# applyUnaryOp

applyUnaryOp( java.lang.Object ds1, org.das2.qds.ops.Ops.UnaryOp op ) &rarrow; MutablePropertyDataSet

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument which can be converted to a dataset.
<br>op - the operation for each element.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# asin

asin( QDataSet ds ) &rarrow; QDataSet

element-wise arcsin.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# asin

asin( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# atan

atan( QDataSet ds ) &rarrow; QDataSet

element-wise atan.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# atan

atan( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# atan2

atan2( QDataSet y, QDataSet x ) &rarrow; QDataSet

element-wise atan2, 4-quadrant atan.  Note different languages have different argument order.  
 Microsoft office uses atan2(x,y); IDL uses atan(y,x);  Matlab uses atan2(y,x); and  
 NumPy uses arctan2(y,x).

### Parameters:
y - the y values
<br>x - the x values

### Returns:
QDataSet ???<COMMENT>???


# atan2

atan2( java.lang.Object dsy, java.lang.Object dsx ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# autoHistogram

autoHistogram( QDataSet ds ) &rarrow; QDataSet

AutoHistogram is a one-pass self-scaling histogram, useful in autoranging data.  
 The data is fed into the routine, and bins will grow as more and more data is added,
 to result in about 100 bins.  For example, if the initial binsize is 1.0 unit, and the data extent
 is 0-200, then bins are combined so that the new binsize is 2.0 units and 100 bins are used.

### Parameters:
ds - rank N dataset (all ranks are supported).

### Returns:
QDataSet ???<COMMENT>???


# binsWithin

binsWithin( QDataSet ds, QDataSet bounds ) &rarrow; QDataSet

return non-zero where the bins of ds are within the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# binsWithout

binsWithout( QDataSet ds, QDataSet bounds ) &rarrow; QDataSet

return non-zero where the bins of ds are outside of the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# bitwiseAnd

bitwiseAnd( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

bitwise AND operator treats the data as (32-bit) integers, and 
 returns the bit-wise AND.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# bitwiseAnd

bitwiseAnd( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# bitwiseOr

bitwiseOr( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

bitwise OR operator treats the data as (32-bit) integers, and 
 returns the bit-wise OR.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# bitwiseOr

bitwiseOr( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# bitwiseXor

bitwiseXor( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

bitwise XOR (exclusive or) operator treats the data as (32-bit) integers, and 
 returns the bit-wise XOR.  Note there is no bitwise not, and this is because
 there are no shorts, bytes.  So to implement bitwise not for a 16 bit number
 you would have bitwiseXor( ds, dataset(2**16-1) ).

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# bitwiseXor

bitwiseXor( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# buckshotInterpolate

buckshotInterpolate( QDataSet xyz, QDataSet data, QDataSet xinterp, QDataSet yinterp, QDataSet zinterp ) &rarrow; QDataSet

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
QDataSet ???<COMMENT>???


# buckshotInterpolate

buckshotInterpolate( QDataSet xy, QDataSet data, QDataSet xinterp, QDataSet yinterp ) &rarrow; QDataSet

2-D interpolation performed by tessellating the space (with 3-point 
 triangles) and doing interpolation.
 NOTE: this does not check units.

### Parameters:
xy - rank 2 bundle of independent data x,y points.
<br>data - rank 1 dependent data, a function of x,y.
<br>xinterp - the x locations to interpolate
<br>yinterp - the y locations to interpolate

### Returns:
QDataSet ???<COMMENT>???


# bundle

bundle( QDataSet ds ) &rarrow; QDataSet

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
QDataSet ???<COMMENT>???


# bundle

bundle( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

bundle the two datasets, adding if necessary a bundle dimension.  This
 will try to bundle on the second dimension, unlike join.  This will also
 isolate the semantics of bundle dimensions as it's introduced.  Note the
 first argument can be null in order to simplify loops in client code.

### Parameters:
ds1 - null, rank N dataset with n records or rank N+1 bundle dataset
<br>ds2 - rank N dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# bundle

bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3 ) &rarrow; QDataSet

bundle three datasets, giving them a common zeroth index, typically time.
 unlike join.  This bundles on the second dimension,
 unlike join.  This is just like bundle(ds1,ds2), in fact this just calls 
 bundle( bundle( ds1,ds2 ), ds3 )

### Parameters:
ds1 - rank 1 (for now) dataset with n records or rank 2 bundle dataset
<br>ds2 - rank 1 (for now) dataset with n records
<br>ds3 - rank 1 (for now) dataset with n records

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# bundle

bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3, QDataSet ds4 ) &rarrow; QDataSet

bundle four datasets, making them share their zeroth index, typically time,
 unlike join.  This is just like bundle(ds1,ds2), in fact this just calls
 bundle( bundle( bundle( ds1,ds2 ), ds3 ), ds4 )

### Parameters:
ds1 - rank 1 (for now) dataset with n records or rank 2 bundle dataset
<br>ds2 - rank 1 (for now) dataset with n records
<br>ds3 - rank 1 (for now) dataset with n records
<br>ds4 - rank 1 (for now) dataset with n records

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#join(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# butterworth

butterworth( QDataSet in, int order, Datum f, boolean lowp ) &rarrow; QDataSet

Perform Butterworth filter for high pass or low pass.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>f - the frequency, e.g. Units.hertz.createDatum(10)
<br>lowp - true for low pass, false for high pass.

### Returns:
QDataSet ???<COMMENT>???


# butterworth

butterworth( QDataSet in, int order, Datum flow, Datum fhigh, boolean pass ) &rarrow; QDataSet

Perform Butterworth filter for notch or band pass or band reject.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>flow - the lower band limit, e.g. Units.hertz.createDatum(10)
<br>fhigh - the higher band limit, e.g. Units.hertz.createDatum(20)
<br>pass - true for band pass, false for band reject.

### Returns:
QDataSet ???<COMMENT>???


# bytarr

bytarr( int len0 ) &rarrow; QDataSet

create a dataset filled with zeros, stored in unsigned bytes.  Each
 element can contain numbers from 0 to 255.

### Parameters:
len0 - the zeroth dimension length

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#dblarr(int)'>@see</a>

# bytarr

bytarr( int len0, int len1 ) &rarrow; QDataSet

create a rank 2 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
QDataSet ???<COMMENT>???


# bytarr

bytarr( int len0, int len1, int len2 ) &rarrow; QDataSet

create a rank 3 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
QDataSet ???<COMMENT>???


# ceil

ceil( QDataSet ds1 ) &rarrow; QDataSet

element-wise ceil function.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???


# ceil

ceil( java.lang.Object x ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# chirp

chirp( QDataSet t, Datum df0, Datum dt1, Datum df1 ) &rarrow; QDataSet

scipy chirp function, used for testing.

### Parameters:
t - Times at which to evaluate the waveform.
<br>df0 - Frequency (e.g. Hz) at time t=0.
<br>dt1 - Time at which `f1` is specified.
<br>df1 - Frequency (e.g. Hz) of the waveform at time `t1`.

### Returns:
QDataSet ???<COMMENT>???


# circle

circle( QDataSet radius, QDataSet x, QDataSet y ) &rarrow; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# circle

circle( double radius, double x, double y ) &rarrow; QDataSet

return a dataset with X and Y forming a circle, introduced as a 
 convenient way to indicate planet location.  Note this is presently
 returned as Y[X], but should probably return a rank 2 dataset that is a 
 bundle.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# circle

circle( QDataSet radius ) &rarrow; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
radius - rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# circle

circle( double dradius ) &rarrow; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
dradius - 

### Returns:
QDataSet ???<COMMENT>???


# circle

circle( java.lang.String sradius ) &rarrow; QDataSet

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
sradius - string parsed into rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# clearWritable

clearWritable( WritableDataSet ds ) &rarrow; void

assign zeros to all the values of the dataset.  The 
 dataset must be mutable.  This was used to verify Jython behavior.

### Parameters:
ds - 

### Returns:
void ???<COMMENT>???


# collapse0

collapse0( QDataSet fillDs, int st, int en ) &rarrow; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
QDataSet ???<COMMENT>???


# collapse0

collapse0( QDataSet fillDs ) &rarrow; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse0R4

collapse0R4( QDataSet ds, ProgressMonitor mon ) &rarrow; QDataSet

Collapse the rank 4 dataset on the zeroth index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse1

collapse1( QDataSet ds ) &rarrow; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse1( ds[30,20] ) &rarr; ds[30]

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# collapse1R4

collapse1R4( QDataSet ds, ProgressMonitor mon ) &rarrow; QDataSet

Collapse the rank 4 dataset on the first index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse2

collapse2( QDataSet fillDs ) &rarrow; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse2( ds[30,20,10,5] ) &rarr; ds[30,20,5]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse2R4

collapse2R4( QDataSet ds, ProgressMonitor mon ) &rarrow; QDataSet

Collapse the rank 4 dataset on the second index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse3

collapse3( QDataSet fillDs ) &rarrow; QDataSet

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse3( ds[30,20,10,5] ) &rarr; ds[30,20,10]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse3R4

collapse3R4( QDataSet ds, ProgressMonitor mon ) &rarrow; QDataSet

Collapse the rank 4 dataset on the third index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# colorFromString

colorFromString( java.lang.String sval ) &rarrow; java.awt.Color

return the color encoded as one of:<ul>
 <li>"red" or "RED" or X11 color names like "LightPink" 
 <li>#FF0000
 <li>255,0,0 or 1.0,0,0
 </ul>

### Parameters:
sval - the string representation

### Returns:
java.awt.Color ???<COMMENT>???


# complexConj

complexConj( QDataSet ds ) &rarrow; QDataSet

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# complexDataset

complexDataset( QDataSet realPart, QDataSet imaginaryPart ) &rarrow; QDataSet

create a complex dataset.

### Parameters:
realPart - the real component.
<br>imaginaryPart - the complex component.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.examples.Schemes#rank2ComplexNumbers()'>@see</a>

# complexMultiply

complexMultiply( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

perform complex multiplication, where the two datasets must have the same
 rank and must both end with a complex dimension.

### Parameters:
ds1 - ds[2] or ds[n,2] or ds[n,m,2]
<br>ds2 - ds[2] or ds[n,2] or ds[n,m,2]

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#complexConj(org.das2.qds.QDataSet)'>@see</a>

# concatenate

concatenate( QDataSet ds1, QDataSet ds2 ) &rarrow; QDataSet

concatenates the two datasets together, appending the datasets on the zeroth dimension.
 The two datasets must be QUBES have similar geometry on the higher dimensions.
 If one of the datasets is rank 0 and the geometry of the other is rank 1, then
 the lower rank dataset is promoted before appending.  If the first dataset
 is null and the second is non-null, then return the second dataset.

### Parameters:
ds1 - null or a dataset of length m.
<br>ds2 - dataset of length n to be concatenated.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#merge(org.das2.qds.QDataSet, org.das2.qds.QDataSet) merge(ds1,ds2), which will interleave to preserve monotonic.'>@see</a>
<a href='#append(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# concatenate

concatenate( java.lang.Object ds1, java.lang.Object ds2 ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# contour

contour( QDataSet tds, QDataSet vv ) &rarrow; QDataSet

contour the data in rank 2 table tds at rank 0 vv.  The result
 is a rank 2 bundle of [:,'x,y,z'] where i is the contour number.
 The result will have DEPEND_0 be an monotonically increasing sequence with
 jumps indicating new contours.

### Parameters:
tds - rank 2 table
<br>vv - rank 2 bundle

### Returns:
QDataSet ???<COMMENT>???


# contour

contour( java.lang.Object tds, java.lang.Object vv ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# convertPropertyValue

convertPropertyValue( QDataSet context, java.lang.String name, java.lang.Object value ) &rarrow; java.lang.Object

convert the object into the type needed for the property.

### Parameters:
context - the dataset to which we are assigning the value.
<br>name - the property name
<br>value - the value

### Returns:
java.lang.Object ???<COMMENT>???

### See Also:
<a href='org.autoplot.jythonsupport.PyQDataSet#convertPropertyValue'>@see</a>

# convertUnitsTo

convertUnitsTo( QDataSet ds, Units u ) &rarrow; QDataSet

convert the dataset to the target units

### Parameters:
ds - the original dataset.
<br>u - units of the new dataset

### Returns:
QDataSet ???<COMMENT>???


# convertUnitsTo

convertUnitsTo( DatumRange dr, Units u ) &rarrow; DatumRange

convert the datumRange to the given units, which must be convertible.

### Parameters:
dr - the datum range, e.g. '5 to 50 MHz'
<br>u - the new units. e.g. 'Hz'

### Returns:
DatumRange ???<COMMENT>???


# convertUnitsTo

convertUnitsTo( Datum d, Units u ) &rarrow; Datum

convert the datum to the given units, which must be convertible.

### Parameters:
d - the datum, e.g. '5 MHz'
<br>u - the new units, e.g. 'Hz'

### Returns:
Datum ???<COMMENT>???


# copy

copy( QDataSet src ) &rarrow; WritableDataSet

copy the dataset to make a new one that is writable.  When a join dataset is copied, a WritableJoinDataSet is used
 to copy each dataset.  This is a deep copy, so for example DEPEND_0 is copied as well.
 Note that BufferDataSets will be copied to BufferDataSets, and ArrayDataSets 
 will be copied to ArrayDataSets.

### Parameters:
src - 

### Returns:
WritableDataSet ???<COMMENT>???


# copyIndexedProperties

copyIndexedProperties( QDataSet srcds, MutablePropertyDataSet mds ) &rarrow; void

copy over all the indexed properties into the mutable property dataset.
 This was introduced to support DataSetOps.unbundle, but should probably
 always be used.
 See https://sourceforge.net/p/autoplot/bugs/1704/

### Parameters:
srcds - the source dataset
<br>mds - the destination dataset

### Returns:
void ???<COMMENT>???


# copyProperties

copyProperties( QDataSet ds ) &rarrow; java.util.Map

copies the properties, copying depend datasets as well.  
 TODO: This is not thorough, and this needs to be reviewed.

### Parameters:
ds - the data from which the properties are extracted.

### Returns:
java.util.Map ???<COMMENT>???

### See Also:
<a href='DataSetUtil#getProperties(org.das2.qds.QDataSet)'>@see</a>

# copysign

copysign( QDataSet magnitude, QDataSet sign ) &rarrow; QDataSet

Returns the first floating-point argument with the sign of the
 second floating-point argument.

### Parameters:
magnitude - 
<br>sign - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#signum'>@see</a>
<a href='#negate'>@see</a>

# copysign

copysign( java.lang.Object x, java.lang.Object y ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# cos

cos( QDataSet ds ) &rarrow; QDataSet

element-wise cos.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# cos

cos( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# cosh

cosh( QDataSet ds ) &rarrow; QDataSet

element-wise cosh.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# cosh

cosh( java.lang.Object ds ) &rarrow; QDataSet



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# createEvent

createEvent( java.lang.String timeRange, int rgbcolor, java.lang.String annotation ) &rarrow; QDataSet

tool for creating ad-hoc events datasets.

### Parameters:
timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue),
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvent

createEvent( QDataSet append, java.lang.String timeRange, int rgbcolor, java.lang.String annotation ) &rarrow; QDataSet

tool for creating ad-hoc events datasets.

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue).
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvent

createEvent( QDataSet append, DatumRange dr, int rgbcolor, java.lang.String annotation ) &rarrow; QDataSet

tool for creating ad-hoc events datasets.  For example

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>dr - a datum range
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue)
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvents

createEvents( QDataSet vds ) &rarrow; QDataSet

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.

### Returns:
QDataSet ???<COMMENT>???


# createEvents

createEvents( QDataSet vds, java.awt.Color deftColor ) &rarrow; QDataSet

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.
<br>deftColor - the color to use as the default color.

### Returns:
QDataSet ???<COMMENT>???


# cubicRoot

cubicRoot( QDataSet coefficients ) &rarrow; QDataSet

Solves each of a set of cubic equations of the form:
 a*x^3 + b*x^2 + c*x + d = 0.
 Takes a rank 2 dataset with each equation across the first dimension and
 coefficients of each equation across the second.

### Parameters:
coefficients - Set of all coefficients.

### Returns:
QDataSet ???<COMMENT>???


# cubicRoot

cubicRoot( double a, double b, double c, double d ) &rarrow; double[]

Enter the coefficients for a cubic of the form:
 a*x^3 + b*x^2 + c*x + d = 0.
 Based on the method described at http://www.1728.org/cubic2.htm.

### Parameters:
a - Coefficient of x^3.
<br>b - Coefficient of x^2.
<br>c - Coefficient of x.
<br>d - Constant.

### Returns:
double[] ???<COMMENT>???


# cumulativeMax

cumulativeMax( QDataSet ds ) &rarrow; QDataSet

for each element i of ds, set the result[i] to the maximum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
QDataSet ???<COMMENT>???


# cumulativeMin

cumulativeMin( QDataSet ds ) &rarrow; QDataSet

for each element i of ds, set the result[i] to the minimum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
QDataSet ???<COMMENT>???


# dataIntersection

dataIntersection( int[] itE, int[] itB ) &rarrow; int[]

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
itE - a bunch of values.
<br>itB - a bunch of values.

### Returns:
int[] ???<COMMENT>???

### See Also:
<a href='#eventsConjunction(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# dataIntersection

dataIntersection( QDataSet tE, QDataSet tB ) &rarrow; QDataSet

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
tE - a bunch of values.
<br>tB - a bunch of values.

### Returns:
QDataSet ???<COMMENT>???


# dataset

dataset( java.lang.Object arg0 ) &rarrow; QDataSet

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
QDataSet ???<COMMENT>???


# dataset

dataset( java.lang.Object arg0, Units u ) &rarrow; QDataSet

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
QDataSet ???<COMMENT>???

### See Also:
<a href='JythonOps#dataset(PyObject, org.das2.datum.Units)'>@see</a>

