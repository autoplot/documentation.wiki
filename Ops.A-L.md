# abs

QDataSet abs( QDataSet ds1 )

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

QDataSet abs( java.lang.Object ds1 )

promote the list, double, array etc to QDataSet before taking abs.

### Parameters:
ds1 - list, double, array, etc

### Returns:
QDataSet ???<COMMENT>???


# accum

QDataSet accum( QDataSet accumDs, QDataSet ds )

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

QDataSet accum( java.lang.Object accumDs, java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# accum

QDataSet accum( QDataSet ds )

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

QDataSet accum( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# acos

QDataSet acos( QDataSet ds )

element-wise arccos.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# acos

QDataSet acos( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# add

QDataSet add( QDataSet ds1, QDataSet ds2 )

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

QDataSet add( java.lang.Object ds1, java.lang.Object ds2 )

add the two datasets which have the compatible geometry and units.

### Parameters:
ds1 - QDataSet, array, string, scalar argument
<br>ds2 - QDataSet, array, string, scalar argument with compatible geometry.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#dataset(java.lang.Object)'>@see</a>

# and

QDataSet and( QDataSet ds1, QDataSet ds2 )

element-wise logical and function.  non-zero is true, zero is false.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#bitwiseAnd(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# and

QDataSet and( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# append

QDataSet append( QDataSet ds1, QDataSet ds2 )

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

QDataSet appendEvents( QDataSet ev1, QDataSet ev2 )

provide explicit method for appending two events scheme datasets.  This will probably be 
 deprecated, and this was added at 17:30 for a particular need.

### Parameters:
ev1 - 
<br>ev2 - 

### Returns:
QDataSet ???<COMMENT>???


# applyBinaryOp

MutablePropertyDataSet applyBinaryOp( QDataSet ds1, QDataSet ds2, org.das2.qds.ops.Ops.BinaryOp op )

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

MutablePropertyDataSet applyBinaryOp( java.lang.Object ds1, java.lang.Object ds2, org.das2.qds.ops.Ops.BinaryOp op )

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

WritableDataSet applyIndex( QDataSet vv, QDataSet ds, java.lang.Number fillValue )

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

WritableDataSet applyIndex( QDataSet ds, QDataSet r )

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

WritableDataSet applyIndex( java.lang.Object dso, QDataSet r )

apply the indeces

### Parameters:
dso - values to return, a rank 1, N-element dataset.
<br>r - the indices.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#applyIndex(org.das2.qds.QDataSet, int, org.das2.qds.QDataSet)'>@see</a>

# applyIndex

MutablePropertyDataSet applyIndex( QDataSet ds, int dimension, QDataSet indices )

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

MutablePropertyDataSet applyUnaryOp( QDataSet ds1, org.das2.qds.ops.Ops.UnaryOp op )

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument
<br>op - the operation for each element.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# applyUnaryOp

MutablePropertyDataSet applyUnaryOp( java.lang.Object ds1, org.das2.qds.ops.Ops.UnaryOp op )

apply the unary operation (such as "cos") to the dataset.
 DEPEND_[0-3] is propagated.

### Parameters:
ds1 - the argument which can be converted to a dataset.
<br>op - the operation for each element.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# asin

QDataSet asin( QDataSet ds )

element-wise arcsin.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# asin

QDataSet asin( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# atan

QDataSet atan( QDataSet ds )

element-wise atan.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# atan

QDataSet atan( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# atan2

QDataSet atan2( QDataSet y, QDataSet x )

element-wise atan2, 4-quadrant atan.  Note different languages have different argument order.  
 Microsoft office uses atan2(x,y); IDL uses atan(y,x);  Matlab uses atan2(y,x); and  
 NumPy uses arctan2(y,x).

### Parameters:
y - the y values
<br>x - the x values

### Returns:
QDataSet ???<COMMENT>???


# atan2

QDataSet atan2( java.lang.Object dsy, java.lang.Object dsx )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# autoHistogram

QDataSet autoHistogram( QDataSet ds )

AutoHistogram is a one-pass self-scaling histogram, useful in autoranging data.  
 The data is fed into the routine, and bins will grow as more and more data is added,
 to result in about 100 bins.  For example, if the initial binsize is 1.0 unit, and the data extent
 is 0-200, then bins are combined so that the new binsize is 2.0 units and 100 bins are used.

### Parameters:
ds - rank N dataset (all ranks are supported).

### Returns:
QDataSet ???<COMMENT>???


# binsWithin

QDataSet binsWithin( QDataSet ds, QDataSet bounds )

return non-zero where the bins of ds are within the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# binsWithout

QDataSet binsWithout( QDataSet ds, QDataSet bounds )

return non-zero where the bins of ds are outside of the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# bitwiseAnd

QDataSet bitwiseAnd( QDataSet ds1, QDataSet ds2 )

bitwise AND operator treats the data as (32-bit) integers, and 
 returns the bit-wise AND.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# bitwiseAnd

QDataSet bitwiseAnd( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# bitwiseOr

QDataSet bitwiseOr( QDataSet ds1, QDataSet ds2 )

bitwise OR operator treats the data as (32-bit) integers, and 
 returns the bit-wise OR.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# bitwiseOr

QDataSet bitwiseOr( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# bitwiseXor

QDataSet bitwiseXor( QDataSet ds1, QDataSet ds2 )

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

QDataSet bitwiseXor( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# buckshotInterpolate

QDataSet buckshotInterpolate( QDataSet xyz, QDataSet data, QDataSet xinterp, QDataSet yinterp, QDataSet zinterp )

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

QDataSet buckshotInterpolate( QDataSet xy, QDataSet data, QDataSet xinterp, QDataSet yinterp )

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

QDataSet bundle( QDataSet ds )

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
QDataSet ???<COMMENT>???


# bundle

QDataSet bundle( QDataSet ds1, QDataSet ds2 )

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

QDataSet bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3 )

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

QDataSet bundle( QDataSet ds1, QDataSet ds2, QDataSet ds3, QDataSet ds4 )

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

QDataSet butterworth( QDataSet in, int order, Datum f, boolean lowp )

Perform Butterworth filter for high pass or low pass.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>f - the frequency, e.g. Units.hertz.createDatum(10)
<br>lowp - true for low pass, false for high pass.

### Returns:
QDataSet ???<COMMENT>???


# butterworth

QDataSet butterworth( QDataSet in, int order, Datum flow, Datum fhigh, boolean pass )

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

QDataSet bytarr( int len0 )

create a dataset filled with zeros, stored in unsigned bytes.  Each
 element can contain numbers from 0 to 255.

### Parameters:
len0 - the zeroth dimension length

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#dblarr(int)'>@see</a>

# bytarr

QDataSet bytarr( int len0, int len1 )

create a rank 2 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
QDataSet ???<COMMENT>???


# bytarr

QDataSet bytarr( int len0, int len1, int len2 )

create a rank 3 dataset filled with zeros, stored in unsigned bytes.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
QDataSet ???<COMMENT>???


# ceil

QDataSet ceil( QDataSet ds1 )

element-wise ceil function.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???


# ceil

QDataSet ceil( java.lang.Object x )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# chirp

QDataSet chirp( QDataSet t, Datum df0, Datum dt1, Datum df1 )

scipy chirp function, used for testing.

### Parameters:
t - Times at which to evaluate the waveform.
<br>df0 - Frequency (e.g. Hz) at time t=0.
<br>dt1 - Time at which `f1` is specified.
<br>df1 - Frequency (e.g. Hz) of the waveform at time `t1`.

### Returns:
QDataSet ???<COMMENT>???


# circle

QDataSet circle( QDataSet radius, QDataSet x, QDataSet y )

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
x - the x coordinate of the circle
<br>y - the y coordinate of the circle
<br>radius - rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# circle

QDataSet circle( double radius, double x, double y )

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

QDataSet circle( QDataSet radius )

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
radius - rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# circle

QDataSet circle( double dradius )

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
dradius - 

### Returns:
QDataSet ???<COMMENT>???


# circle

QDataSet circle( java.lang.String sradius )

return a dataset with X and Y forming a circle, introduced as a convenient way to indicate planet location.

### Parameters:
sradius - string parsed into rank 0 dataset

### Returns:
QDataSet ???<COMMENT>???


# clearWritable

void clearWritable( WritableDataSet ds )

assign zeros to all the values of the dataset.  The 
 dataset must be mutable.  This was used to verify Jython behavior.

### Parameters:
ds - 

### Returns:
void ???<COMMENT>???


# collapse0

QDataSet collapse0( QDataSet fillDs, int st, int en )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
QDataSet ???<COMMENT>???


# collapse0

QDataSet collapse0( QDataSet fillDs )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the zeroth dimension.
   collapse0( ds[30,20] ) &rarr; ds[20]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse0R4

QDataSet collapse0R4( QDataSet ds, ProgressMonitor mon )

Collapse the rank 4 dataset on the zeroth index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse1

QDataSet collapse1( QDataSet ds )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse1( ds[30,20] ) &rarr; ds[30]

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# collapse1R4

QDataSet collapse1R4( QDataSet ds, ProgressMonitor mon )

Collapse the rank 4 dataset on the first index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse2

QDataSet collapse2( QDataSet fillDs )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse2( ds[30,20,10,5] ) &rarr; ds[30,20,5]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse2R4

QDataSet collapse2R4( QDataSet ds, ProgressMonitor mon )

Collapse the rank 4 dataset on the second index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# collapse3

QDataSet collapse3( QDataSet fillDs )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse3( ds[30,20,10,5] ) &rarr; ds[30,20,10]

### Parameters:
fillDs - 

### Returns:
QDataSet ???<COMMENT>???


# collapse3R4

QDataSet collapse3R4( QDataSet ds, ProgressMonitor mon )

Collapse the rank 4 dataset on the third index.

### Parameters:
ds - rank 4 dataset
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.OperationsProcessor#sprocess(java.lang.String, org.das2.qds.QDataSet, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# colorFromString

java.awt.Color colorFromString( java.lang.String sval )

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

QDataSet complexConj( QDataSet ds )

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# complexDataset

QDataSet complexDataset( QDataSet realPart, QDataSet imaginaryPart )

create a complex dataset.

### Parameters:
realPart - the real component.
<br>imaginaryPart - the complex component.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.examples.Schemes#rank2ComplexNumbers()'>@see</a>

# complexMultiply

QDataSet complexMultiply( QDataSet ds1, QDataSet ds2 )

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

QDataSet concatenate( QDataSet ds1, QDataSet ds2 )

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

QDataSet concatenate( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# contour

QDataSet contour( QDataSet tds, QDataSet vv )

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

QDataSet contour( java.lang.Object tds, java.lang.Object vv )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# convertPropertyValue

java.lang.Object convertPropertyValue( QDataSet context, java.lang.String name, java.lang.Object value )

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

QDataSet convertUnitsTo( QDataSet ds, Units u )

convert the dataset to the target units

### Parameters:
ds - the original dataset.
<br>u - units of the new dataset

### Returns:
QDataSet ???<COMMENT>???


# convertUnitsTo

DatumRange convertUnitsTo( DatumRange dr, Units u )

convert the datumRange to the given units, which must be convertible.

### Parameters:
dr - the datum range, e.g. '5 to 50 MHz'
<br>u - the new units. e.g. 'Hz'

### Returns:
DatumRange ???<COMMENT>???


# convertUnitsTo

Datum convertUnitsTo( Datum d, Units u )

convert the datum to the given units, which must be convertible.

### Parameters:
d - the datum, e.g. '5 MHz'
<br>u - the new units, e.g. 'Hz'

### Returns:
Datum ???<COMMENT>???


# copy

WritableDataSet copy( QDataSet src )

copy the dataset to make a new one that is writable.  When a join dataset is copied, a WritableJoinDataSet is used
 to copy each dataset.  This is a deep copy, so for example DEPEND_0 is copied as well.
 Note that BufferDataSets will be copied to BufferDataSets, and ArrayDataSets 
 will be copied to ArrayDataSets.

### Parameters:
src - 

### Returns:
WritableDataSet ???<COMMENT>???


# copyIndexedProperties

void copyIndexedProperties( QDataSet srcds, MutablePropertyDataSet mds )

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

java.util.Map copyProperties( QDataSet ds )

copies the properties, copying depend datasets as well.  
 TODO: This is not thorough, and this needs to be reviewed.

### Parameters:
ds - the data from which the properties are extracted.

### Returns:
java.util.Map ???<COMMENT>???

### See Also:
<a href='DataSetUtil#getProperties(org.das2.qds.QDataSet)'>@see</a>

# copysign

QDataSet copysign( QDataSet magnitude, QDataSet sign )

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

QDataSet copysign( java.lang.Object x, java.lang.Object y )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# cos

QDataSet cos( QDataSet ds )

element-wise cos.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# cos

QDataSet cos( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# cosh

QDataSet cosh( QDataSet ds )

element-wise cosh.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# cosh

QDataSet cosh( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# createEvent

QDataSet createEvent( java.lang.String timeRange, int rgbcolor, java.lang.String annotation )

tool for creating ad-hoc events datasets.

### Parameters:
timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue),
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvent

QDataSet createEvent( QDataSet append, java.lang.String timeRange, int rgbcolor, java.lang.String annotation )

tool for creating ad-hoc events datasets.

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue).
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvent

QDataSet createEvent( QDataSet append, DatumRange dr, int rgbcolor, java.lang.String annotation )

tool for creating ad-hoc events datasets.  For example

### Parameters:
append - null or a dataset to append the result.  This events dataset must have [starttime, endtime, RBG color, string] for each record.
<br>dr - a datum range
<br>rgbcolor - an RGB color like 0xFF0000 (red), 0x00FF00 (green), or 0x0000FF (blue)
<br>annotation - label for event, possibly including granny codes.

### Returns:
QDataSet ???<COMMENT>???


# createEvents

QDataSet createEvents( QDataSet vds )

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.

### Returns:
QDataSet ???<COMMENT>???


# createEvents

QDataSet createEvents( QDataSet vds, java.awt.Color deftColor )

make canonical rank 2 bundle dataset of min,max,color,text
 This was originally part of EventsRenderer, but it became
 clear that this was generally useful.

### Parameters:
vds - dataset in a number of forms that can be converted to an events dataset.
<br>deftColor - the color to use as the default color.

### Returns:
QDataSet ???<COMMENT>???


# cubicRoot

QDataSet cubicRoot( QDataSet coefficients )

Solves each of a set of cubic equations of the form:
 a*x^3 + b*x^2 + c*x + d = 0.
 Takes a rank 2 dataset with each equation across the first dimension and
 coefficients of each equation across the second.

### Parameters:
coefficients - Set of all coefficients.

### Returns:
QDataSet ???<COMMENT>???


# cubicRoot

double[] cubicRoot( double a, double b, double c, double d )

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

QDataSet cumulativeMax( QDataSet ds )

for each element i of ds, set the result[i] to the maximum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
QDataSet ???<COMMENT>???


# cumulativeMin

QDataSet cumulativeMin( QDataSet ds )

for each element i of ds, set the result[i] to the minimum of ds[0:(i+1)]

### Parameters:
ds - rank 1 dataset

### Returns:
QDataSet ???<COMMENT>???


# dataIntersection

int[] dataIntersection( int[] itE, int[] itB )

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
itE - a bunch of values.
<br>itB - a bunch of values.

### Returns:
int[] ???<COMMENT>???

### See Also:
<a href='#eventsConjunction(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# dataIntersection

QDataSet dataIntersection( QDataSet tE, QDataSet tB )

return the values which occur in both rank 1 datasets.  Each dataset is sorted.

### Parameters:
tE - a bunch of values.
<br>tB - a bunch of values.

### Returns:
QDataSet ???<COMMENT>???


# dataset

QDataSet dataset( java.lang.Object arg0 )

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

QDataSet dataset( java.lang.Object arg0, Units u )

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

# datum

Datum datum( java.lang.Object arg0 )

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
Datum ???<COMMENT>???


# datumRange

DatumRange datumRange( java.lang.Object arg0 )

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
DatumRange ???<COMMENT>???


# dblarr

QDataSet dblarr( int len0 )

create a rank 1 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#fltarr(int)'>@see</a>
<a href='#bytarr(int)'>@see</a>
<a href='#shortarr(int)'>@see</a>
<a href='#intarr(int)'>@see</a>

# dblarr

QDataSet dblarr( int len0, int len1 )

create a rank 2 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#fltarr(int)'>@see</a>

# dblarr

QDataSet dblarr( int len0, int len1, int len2 )

create a rank 3 dataset filled with zeros, stored in 8-byte doubles.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#fltarr(int)'>@see</a>

# decimate

QDataSet decimate( QDataSet ds )

reduce the size of the data by keeping every 10th measurement.

### Parameters:
ds - a qube dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#decimate(org.das2.qds.QDataSet, int)'>@see</a>

# decimate

QDataSet decimate( QDataSet ds, int m )

reduce the size of the data by keeping every nth measurement (subsample).

### Parameters:
ds - rank 1 or more dataset.
<br>m - the decimation factor, e.g. 2 is every other measurement.

### Returns:
QDataSet ???<COMMENT>???


# decimate

QDataSet decimate( QDataSet ds, int m, int n )

reduce the size of the data by keeping every nth measurement (subsample).

### Parameters:
ds - rank 1 or more dataset.
<br>m - the decimation factor for the zeroth index, e.g. 2 is every other measurement.
<br>n - the decimation factor for the first index, e.g. 2 is every other measurement.

### Returns:
QDataSet ???<COMMENT>???


# dependsOn

MutablePropertyDataSet dependsOn( QDataSet ds, int dim, QDataSet dep )

declare that the dataset is a dependent parameter of an independent parameter.
 This isolates the QDataSet semantics, and verifies correctness.  See also link(x,y).

### Parameters:
ds - the dataset
<br>dim - dimension to declare dependence: 0,1,2.
<br>dep - the independent dataset.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# detrend

QDataSet detrend( QDataSet yy, int size )

remove D/C and low-frequency components from the data by subtracting
 out the smoothed data with a boxcar of the given size.  Points on the 
 end are zero.

### Parameters:
yy - rank 1 dataset
<br>size - size of the boxcar

### Returns:
QDataSet ???<COMMENT>???


# detrend

QDataSet detrend( java.lang.Object yy, int size )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# diff

QDataSet diff( QDataSet ds )

return array that is the differences between each successive pair in the dataset.
 Result[i]= ds[i+1]-ds[i], so that for an array with N elements, an array with
 N-1 elements is returned.  When the data has a DEPEND_0, the result
 will have a DEPEND_0 which contains the average of the corresponding points.

### Parameters:
ds - a rank 1 dataset with N elements.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#accum(org.das2.qds.QDataSet)'>@see</a>

# diff

QDataSet diff( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# dimensionCount

int dimensionCount( QDataSet dss )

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
int ???<COMMENT>???


# dindgen

QDataSet dindgen( int len0 )

returns rank 1 dataset with values [0.,1.,2.,...]

### Parameters:
len0 - 

### Returns:
QDataSet ???<COMMENT>???


# dindgen

QDataSet dindgen( int len0, int len1 )

returns rank 2 dataset with values increasing [ [0.,1.,2.], [ 3.,4.,5.] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet ???<COMMENT>???


# dindgen

QDataSet dindgen( int len0, int len1, int len2 )

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet ???<COMMENT>???


# dindgen

QDataSet dindgen( int len0, int len1, int len2, int len3 )

returns rank 4 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
QDataSet ???<COMMENT>???


# distance

QDataSet distance( int len0, double c0, double r0 )

return a table of distances d[len0] to the indeces c0; in units of r0.
 This is motivated by a need for more interesting datasets for testing.

### Parameters:
len0 - the length of the dataset
<br>c0 - the center point 0
<br>r0 - the units to normalize in the 0 direction

### Returns:
QDataSet ???<COMMENT>???


# distance

QDataSet distance( int len0, int len1, double c0, double c1, double r0, double r1 )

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
QDataSet ???<COMMENT>???


# div

QDataSet div( QDataSet ds1, QDataSet ds2 )

element-wise div of two datasets with compatible geometry.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# div

QDataSet div( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# divide

QDataSet divide( QDataSet ds1, QDataSet ds2 )

element-wise divide of two datasets with compatible geometry.  Either
 ds1 or ds2 should be dimensionless, or the units be convertible.
 TODO: units improvements.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
QDataSet ???<COMMENT>???


# divide

QDataSet divide( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# divp

QDataSet divp( QDataSet ds1, QDataSet ds2 )

This div goes with modp, where -18 divp 10 = -2 and -18 modp 10 = 8.
 the div operator always goes towards zero, but divp always goes to
 the more negative number so the remainder is positive.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# divp

QDataSet divp( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# ellipse

QDataSet ellipse( double xwidth, double ywidth )

return a dataset with X and Y forming a ellipse, introduced as a convenient way to indicate 
 planet location of any planet, according to Masafumi.

### Parameters:
xwidth - 
<br>ywidth - 

### Returns:
QDataSet ???<COMMENT>???


# ensureMonotonic

QDataSet ensureMonotonic( QDataSet ds )

possibly sort the data where the DEPEND_0 tags are
 monotonically increasing.  If the data is already monotonic,
 then nothing is done to the data.

### Parameters:
ds - the dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='DataSetUtil#isMonotonic'>@see</a>

# ensureMonotonicAndIncreasingWithFill

QDataSet ensureMonotonicAndIncreasingWithFill( QDataSet ds )

Return data where the DEPEND_0 tags are 
 monotonically increasing and non repeating. Instead of sorting the data, simply replace repeat records with
 a fill record.

### Parameters:
ds - the dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='DataSetUtil#isMonotonicAndIncreasingQuick'>@see</a>

# eq

QDataSet eq( QDataSet ds1, QDataSet ds2 )

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
QDataSet ???<COMMENT>???


# eq

QDataSet eq( java.lang.Object ds1, java.lang.Object ds2 )

element-wise equality test, converting arguments as necessary to
 like units.  These datasets can be nominal data as well.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# equalProperties

java.util.HashMap equalProperties( java.util.Map m1, java.util.Map m2 )

returns the subset of two groups of properties that are equal, so these
 may be preserved through operations.

### Parameters:
m1 - map of dataset properties, including DEPEND properties.
<br>m2 - map of dataset properties, including DEPEND properties.

### Returns:
java.util.HashMap ???<COMMENT>???


# equivalent

boolean equivalent( QDataSet ds1, QDataSet ds2 )

returns true iff the dataset values are equivalent.  Note this
 may promote rank, etc.  If the two datasets have enumerations, then we 
 create datums and check .equals.  This does not check TITLE, etc,  
 just that the units and values are equal.

### Parameters:
ds1 - the first dataset
<br>ds2 - the second dataset

### Returns:
boolean ???<COMMENT>???


# eventsConjunction

QDataSet eventsConjunction( QDataSet tE, QDataSet tB )

return an events list of when events are found in both events lists. 
 (This might have been better called "eventsIntersection")

### Parameters:
tE - rank 2 canonical events list
<br>tB - rank 2 canonical events list

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Schemes#eventsList()'>@see</a>
<a href='#dataIntersection(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# exp

QDataSet exp( QDataSet ds )

element-wise exponentiate e**x.

### Parameters:
ds - the dataset

### Returns:
QDataSet ???<COMMENT>???


# exp

QDataSet exp( java.lang.Object ds1 )

convert array, list, double, etc to QDataSet and return exp(d)

### Parameters:
ds1 - requires this be implemented

### Returns:
QDataSet ???<COMMENT>???


# exp10

QDataSet exp10( QDataSet ds )

element-wise exponentiate 10**x.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# exp10

QDataSet exp10( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# expandToFillGaps

QDataSet expandToFillGaps( QDataSet ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# expandToFillGaps

QDataSet expandToFillGaps( QDataSet ds, double factor )

Special function by the RPW Group at U. Iowa, which reassigns timetags so the small waveform 
 packets are visible, or bursty spectrograms are more easily viewed.

### Parameters:
ds - 
<br>factor - duty cycle factor (0.5=50% duty cycle)

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#expandWaveform(org.das2.qds.QDataSet)'>@see</a>

# expandWaveform

QDataSet expandWaveform( QDataSet ds )

special function needed by the RPW Group at U. Iowa, which reassigns timetags so the small waveform 
 packets are visible.

### Parameters:
ds - rank 2 waveform

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Schemes#rank2Waveform()'>@see</a>
<a href='#expandToFillGaps(org.das2.qds.QDataSet)'>@see</a>

# expm1

QDataSet expm1( QDataSet ds )

Returns <i>e</i><sup>x</sup>&nbsp;-1.  Note that for values of
 <i>x</i> near 0, the exact sum of
 <code>expm1(x)</code>&nbsp;+&nbsp;1 is much closer to the true
 result of <i>e</i><sup>x</sup> than <code>exp(x)</code>.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# expm1

QDataSet expm1( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# extent

QDataSet extent( QDataSet ds )

returns a two element, rank 1 dataset containing the extent of the data.
 Note this accounts for DELTA_PLUS, DELTA_MINUS properties.
 Note this accounts for BIN_PLUS, BIN_MINUS properties.
 The property QDataSet.SCALE_TYPE is set to lin or log.
 The property count is set to the number of valid measurements.
 TODO: this could use MONOTONIC, but it doesn't.  DELTA_PLUS, DELTA_MINUS make that more difficult.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='DataSetUtil#rangeOfMonotonic(org.das2.qds.QDataSet)'>@see</a>
<a href='AutoRangeUtil#simpleRange in Autoplot.'>@see</a>

# extent

QDataSet extent( QDataSet ds, QDataSet range )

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
QDataSet ???<COMMENT>???


# extent

QDataSet extent( QDataSet ds, QDataSet wds, QDataSet range )

returns a two element, rank 1 dataset containing the extent (min to max) of the data, allowing an external
 evaluation of the weightsDataSet.  If no valid data is found then [fill,fill] is returned.

### Parameters:
ds - the dataset to measure the extent rank 1 or rank 2 bins
<br>wds - a weights dataset, containing zero where the data is not valid, positive non-zero otherwise.  If null, then all finite data is treated as valid.
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
QDataSet ???<COMMENT>???


# extent445

QDataSet extent445( QDataSet ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# extentSimple

QDataSet extentSimple( QDataSet ds, QDataSet wds, QDataSet range )

like extent, but does not account for DELTA_PLUS, DELTA_MINUS,
 BIN_PLUS, BIN_MINUS, BIN_MIN or BIN_MAX properties.  This was introduced to provide
 a fast way to identify constant datasets and the extent that non-constant 
 datasets vary.

### Parameters:
ds - the dataset to measure the extent rank 1 or rank 2 bins
<br>wds - a weights dataset, containing zero where the data is not valid, positive non-zero otherwise.  If null, then all finite data is treated as valid.
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#extent(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# extentSimple

QDataSet extentSimple( QDataSet ds, QDataSet range )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#extentSimple(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# fft

QDataSet fft( QDataSet ds )

Performs an FFT on the provided rank 1 dataset.  A rank 2 dataset of 
 complex numbers is returned.  The data must not contain fill and
 must be uniformly spaced.  DEPEND_0 is used to identify frequencies
 if available.

### Parameters:
ds - a rank 1 dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Schemes#rank2ComplexNumbers()'>@see</a>
<a href='Ops#ifft(org.das2.qds.QDataSet)'>@see</a>

# fft

QDataSet fft( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon )

perform ffts on the waveform as we do with fftPower, but keep real and
 imaginary components.

### Parameters:
ds - the waveform rank 1,2,or 3 dataset.
<br>window - the window function, like ones(1024) or windowFunction( FFTFilterType.Hanning, 1024 ).  This is used to infer window size.
<br>stepFraction - step this fraction of the window size.  1 is no overlap, 2 is 50% overlap, 4 is 75% overlap, etc.
<br>mon - progress monitor.

### Returns:
QDataSet ???<COMMENT>???


# fftFilter

QDataSet fftFilter( QDataSet ds, int len, org.das2.qds.ops.Ops.FFTFilterType filt )

Apply windows to the data to prepare for FFT.  The data is reformed into a rank 2 dataset [N,len].
 The filter is applied to the data to remove noise caused by the discontinuity.
 This is deprecated, and windowFunction should be used so that the filter
 is applied to records just before each fft is performed to save space.

### Parameters:
ds - rank 1, 2, or 3 data
<br>len - size of the window.
<br>filt - FFTFilterType.Hanning or FFTFilterType.TenPercentEdgeCosine

### Returns:
QDataSet ???<COMMENT>???


# fftPower

QDataSet fftPower( QDataSet ds, int len, ProgressMonitor mon )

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
QDataSet ???<COMMENT>???


# fftPower

QDataSet fftPower( QDataSet ds, QDataSet window, ProgressMonitor mon )

perform the fft with the window, using no overlap.

### Parameters:
ds - rank 1,2 or 3 waveform dataset.
<br>window - the window
<br>mon - a ProgressMonitor for the process

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>@see</a>
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>@see</a>

# fftPower

QDataSet fftPower( QDataSet ds, int windowLen, int stepFraction, java.lang.String windowName, ProgressMonitor mon )

fftPower that matches the filter call (|fftPower(ds,len,stepFraction,windowName)).

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len
<br>windowLen - the length of the window.
<br>stepFraction - size, expressed as a fraction of the length (1 for no slide, 2 for half steps, 4 for quarters)
<br>windowName - name for the window, including "Hanning" "Hann" "TenPercentEdgeCosine", "Unity", "Boxcar"
<br>mon - a ProgressMonitor for the process

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#fftPower(org.das2.qds.QDataSet, org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor)'>@see</a>

# fftPower

QDataSet fftPower( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon )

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
QDataSet ???<COMMENT>???


# fftPower

QDataSet fftPower( QDataSet ds )

returns the power spectrum of the waveform.  Positive frequencies
 are returned for DEPEND_0, and square of the magnitude is returned for
 the values.

### Parameters:
ds - rank 1 waveform or rank 2 array of waveforms

### Returns:
QDataSet ???<COMMENT>???


# fftPowerMultiThread

QDataSet fftPowerMultiThread( QDataSet ds, int len, ProgressMonitor mon )

Experiment with multi-threaded FFTPower function.  This breaks up the task into four independent tasks
 that can be run in parallel.

### Parameters:
ds - rank 2 dataset ds(N,M) with M&gt;len
<br>len - the number of elements to have in each fft.
<br>mon - a ProgressMonitor for the process

### Returns:
QDataSet ???<COMMENT>???


# fftWindow

QDataSet fftWindow( QDataSet ds, int len )

perform ffts on the rank 1 dataset to make a rank2 spectrogram.

### Parameters:
ds - rank 1 dataset
<br>len - the window length

### Returns:
QDataSet ???<COMMENT>???


# findex

QDataSet findex( QDataSet uu, QDataSet vv )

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
QDataSet ???<COMMENT>???


# findex

QDataSet findex( java.lang.Object x, java.lang.Object y )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# findgen

QDataSet findgen( int len0 )

returns rank 1 dataset with values [0.,1.,2.,...]

### Parameters:
len0 - 

### Returns:
QDataSet ???<COMMENT>???


# findgen

QDataSet findgen( int len0, int len1 )

returns rank 2 dataset with values increasing [ [0.,1.,2.], [ 3.,4.,5.] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet ???<COMMENT>???


# findgen

QDataSet findgen( int len0, int len1, int len2 )

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet ???<COMMENT>???


# findgen

QDataSet findgen( int len0, int len1, int len2, int len3 )

returns rank 4 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
QDataSet ???<COMMENT>???


# finite

QDataSet finite( QDataSet ds )

returns 1 where the data is not NaN, Inf, etc  I needed this when I was working with
 the RBSP polar scatter script.  Note valid should be used to check for valid data, which
 also checks for NaN.

### Parameters:
ds - qdataset of any rank.

### Returns:
QDataSet ???<COMMENT>???


# flatten

QDataSet flatten( QDataSet ds )

flatten a rank N dataset, though currently rank 4 is not supported.
 The result for rank 2 is an n,3 dataset of [x,y,z], or if there are no tags, just [z].
 The last index will be the dependent variable, and the first indeces will
 be the independent variables sorted by dimension.

### Parameters:
ds - the rank N dataset (note only Rank 2 is supported for now).

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.DataSetOps#flattenRank2(org.das2.qds.QDataSet)'>@see</a>
<a href='#grid(org.das2.qds.QDataSet)'>@see</a>
<a href='#flattenWaveform(org.das2.qds.QDataSet)'>@see</a>

# flattenWaveform

QDataSet flattenWaveform( QDataSet ds )

flatten a rank 2 dataset where the y depend variable is just an offset from the xtag. 
 Note the new DEPEND_0 may have different units from ds.property(DEPEND_0).

### Parameters:
ds - rank 2 waveform with tags for DEPEND_0 and offsets for DEPEND_1

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#flatten(org.das2.qds.QDataSet)'>@see</a>
<a href='DataSetOps#flattenWaveform(org.das2.qds.QDataSet)'>@see</a>

# floor

QDataSet floor( QDataSet ds1 )

element-wise floor function.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???


# floor

QDataSet floor( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# fltarr

QDataSet fltarr( int len0 )

create a dataset filled with zeros, stored in 4-byte floats.

### Parameters:
len0 - the zeroth dimension length

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#dblarr(int)'>@see</a>

# fltarr

QDataSet fltarr( int len0, int len1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# fltarr

QDataSet fltarr( int len0, int len1, int len2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# gamma

double gamma( double n )

return the gamma function for numbers greater than 0.  This will 
 soon work for any number where gamma has a result (Apache Math v3 is needed for this).

### Parameters:
n - 

### Returns:
double ???<COMMENT>???


# gamma

QDataSet gamma( java.lang.Object n )

return the gamma function for numbers greater than 0.  This will 
 soon work for any number where gamma has a result (Apache Math v3 is needed for this).

### Parameters:
n - 

### Returns:
QDataSet ???<COMMENT>???


# ge

QDataSet ge( QDataSet ds1, QDataSet ds2 )

element-wise function returns 1 where ds1&gt;=ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# ge

QDataSet ge( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# getProperty

java.lang.Object getProperty( QDataSet ds, java.lang.String name )

retrieve a property from the dataset.  This was introduced for use
 in the Data Mash Up tool.

### Parameters:
ds - the dataset
<br>name - the property name

### Returns:
java.lang.Object ???<COMMENT>???


# getQubeDimsForArray

int[] getQubeDimsForArray( java.lang.Object arg0 )

return the length of each index of a n-D array.  In Java these are
 arrays of arrays, and no test is made to verify that the array is really
 a qube.  This was introduced when it appeared that Python/jpype was
 producing arrays without the getClass method.
 
 For example, if we have an array of 3 arrays, each having 5 elements, 
 then [ 3,5 ] is returned.

### Parameters:
arg0 - an array, or array of arrays, or array of array of arrays, etc.

### Returns:
int[] ???<COMMENT>???


# greaterOf

QDataSet greaterOf( QDataSet ds1, QDataSet ds2 )

element-wise function returns the greater of ds1 and ds2.
 If an element of ds1 or ds2 is fill, then the result is fill.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# greaterOf

QDataSet greaterOf( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# grid

QDataSet grid( QDataSet ds )

Opposite of the flatten function, takes rank 2 bundle (x,y,z) and 
 makes a table from it z(x,y). This presumes that the rank 1 X and
 Y data contain repeating elements for the rows and columns of the grid.

### Parameters:
ds - rank 2 bundle of X,Y, and Z data.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#flatten(org.das2.qds.QDataSet)'>@see</a>

# gridIrregularY

QDataSet gridIrregularY( QDataSet t, QDataSet y, QDataSet z, QDataSet ytags )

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
QDataSet ???<COMMENT>???


# gt

QDataSet gt( QDataSet ds1, QDataSet ds2 )

element-wise function returns 1 where ds1&gt;ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# gt

QDataSet gt( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# guessLabel

java.lang.String guessLabel( QDataSet ds )

get the label, using the NAME when LABEL is not available.

### Parameters:
ds - the dataset

### Returns:
java.lang.String ???<COMMENT>???


# guessLabel

java.lang.String guessLabel( QDataSet ds, java.lang.String deft )

get the label, using the NAME when LABEL is not available.

### Parameters:
ds - the dataset
<br>deft - the default label to use.

### Returns:
java.lang.String ???<COMMENT>???


# guessName

java.lang.String guessName( QDataSet ds )

guess a name for the dataset, looking for NAME and then safeName(LABEL).  The
 result will be a Java-style identifier suitable for the variable.

### Parameters:
ds - the dataset

### Returns:
java.lang.String ???<COMMENT>???


# guessName

java.lang.String guessName( QDataSet ds, java.lang.String deft )

guess a name for the dataset, looking for NAME and then safeName(LABEL).  The
 result will be a Java-style identifier suitable for the variable.

### Parameters:
ds - the dataset
<br>deft - the default name to use.

### Returns:
java.lang.String ???<COMMENT>???


# hanning

QDataSet hanning( QDataSet ds, int len )

Apply Hanning (Hann) windows to the data to prepare for FFT.  The 
 data is reformed into a rank 2 dataset [N,len].  Hanning windows taper 
 the ends of the interval to remove noise caused by the discontinuity.
 This is deprecated, and windowFunction should be used.

### Parameters:
ds, - rank 1, 2, or 3 data
<br>len - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)'>@see</a>

# hashcodes

QDataSet hashcodes( QDataSet ds )

return a rank 1 hashcodes of each record the dataset, with one hashcodes value for each record.  The 
 value of hashcodes should repeat if the record repeats.  
 
 NOTE: This is under-implemented and should not be used
 without understanding the code.

### Parameters:
ds - dataset with rank greater than 0.

### Returns:
QDataSet ???<COMMENT>???


# hilbert

QDataSet hilbert( QDataSet ds )

Perform the Hilbert function on the rank 1 dataset, similar to
 the hilbert function in IDL and Matlab.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#hilbert(org.das2.qds.QDataSet)'>@see</a>

# hilbertSciPy

QDataSet hilbertSciPy( QDataSet ds )

Perform the Hilbert function on the rank 1 dataset, similar to
 the scipy.signal.hilbert function in SciPy.  The result is
 form differently than hilbert.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#hilbert(org.das2.qds.QDataSet)'>@see</a>

# histogram

QDataSet histogram( QDataSet ds, double min, double max, double binSize )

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
QDataSet ???<COMMENT>???


# histogram

QDataSet histogram( QDataSet ds, Datum min, Datum max, Datum binsize )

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
QDataSet ???<COMMENT>???


# histogram

QDataSet histogram( QDataSet ds, java.lang.String min, java.lang.String max, java.lang.String binsize )

returns rank 1 dataset that is a histogram of the data.  This will use
 the units of ds to interpret min, max, and binsize.

### Parameters:
ds - rank N dataset
<br>min - the center of the first bin.  If min=-1 and max=-1, then automatically set the min and max.
<br>max - the center of the last bin.
<br>binsize - the size of each bin.

### Returns:
QDataSet ???<COMMENT>???


# histogram

QDataSet histogram( QDataSet ds, int binCount )

returns a histogram of the dataset, based on the extent and scaletype of the data.

### Parameters:
ds - 
<br>binCount - number of bins

### Returns:
QDataSet ???<COMMENT>???


# histogram2d

QDataSet histogram2d( QDataSet x, QDataSet y, int[] bins, QDataSet xrange, QDataSet yrange )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#histogram(org.das2.qds.QDataSet, double, double, double)'>@see</a>
<a href='org.das2.qds.util.Reduction#histogram2D(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# ifft

QDataSet ifft( QDataSet ds )

Performs an inverse FFT on the provided rank 2 dataset of complex numbers.  
 A rank 2 dataset of complex numbers is returned.

### Parameters:
ds - a rank 2 dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Ops#fft(org.das2.qds.QDataSet)'>@see</a>

# ifft

QDataSet ifft( QDataSet ds, QDataSet window, int stepFraction, ProgressMonitor mon )

create the inverse fft of the real and imaginary spec

### Parameters:
ds - rank 3 dataset of N,FFTLength,2
<br>window - 
<br>stepFraction - 
<br>mon - 

### Returns:
QDataSet ???<COMMENT>???


# imax

int imax( QDataSet ds )

return the index of the maximum value.  This is to avoid inefficient 
 code like "where(slice.eq( max(slice) ))[0]"

### Parameters:
ds - rank 1 dataset

### Returns:
int ???<COMMENT>???


# imin

int imin( QDataSet ds )

return the index of the minimum value.  This is to avoid inefficient 
 code like "where(slice.eq( min(slice) ))[0]"

### Parameters:
ds - rank 1 dataset

### Returns:
int ???<COMMENT>???


# indgen

QDataSet indgen( int len0 )

returns rank 1 dataset with values [0,1,2,...]
 This returns an immutable dataset, so that it can
 be used in Jython like so: for i in indgen(200000).  Note before
 February 2018, this would return a mutable dataset, and now
 this returns an IndexGenDataSet, which is immutable.

### Parameters:
len0 - 

### Returns:
QDataSet ???<COMMENT>???


# indgen

QDataSet indgen( int len0, int len1 )

returns rank 2 dataset with values increasing [ [0,1,2], [ 3,4,5] ]

### Parameters:
len0 - 
<br>len1 - 

### Returns:
QDataSet ???<COMMENT>???


# indgen

QDataSet indgen( int len0, int len1, int len2 )

returns rank 3 dataset with values increasing

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
QDataSet ???<COMMENT>???


# intarr

QDataSet intarr( int len0 )

create a dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the zeroth dimension length

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#dblarr(int)'>@see</a>

# intarr

QDataSet intarr( int len0, int len1 )

create a rank 2 dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
QDataSet ???<COMMENT>???


# intarr

QDataSet intarr( int len0, int len1, int len2 )

create a rank 3 dataset filled with zeros, stored in 4-byte ints.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

### Returns:
QDataSet ???<COMMENT>???


# interpolate

QDataSet interpolate( QDataSet vv, QDataSet findex )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#interpolateMod interpolateMod, for data like longitude where 259 deg is 2 degrees away from 1 deg'>@see</a>

# interpolate

QDataSet interpolate( java.lang.Object vv, java.lang.Object findex )



### Parameters:
vv - object that can be converted to rank 1 dataset, such as array. These are the rank 1 dataset that is the data to be interpolated.
<br>findex - object that can be converted to a rank N dataset, such as an array.  These are the rank N dataset of fractional indeces.

### Returns:
QDataSet ???<COMMENT>???


# interpolate

QDataSet interpolate( QDataSet vv, QDataSet findex0, QDataSet findex1 )

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  See also interpolateGrid.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank N dataset of fractional indeces for the zeroth index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex1 - rank N dataset of fractional indeces for the first index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#findex findex, the 1-D findex command'>@see</a>
<a href='#interpolateGrid(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# interpolate

QDataSet interpolate( java.lang.Object vv, java.lang.Object findex0, java.lang.Object findex1 )

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  See also interpolateGrid.

### Parameters:
vv - object convertible to rank 2 dataset.
<br>findex0 - object convertible to rank N dataset of fractional indeces for the zeroth index.
<br>findex1 - object convertible to rank N dataset of fractional indeces for the first index.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#findex findex, the 1-D findex command'>@see</a>

# interpolate

QDataSet interpolate( QDataSet vv, QDataSet findex0, QDataSet findex1, QDataSet findex2 )

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  See also interpolateGrid.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank N dataset of fractional indeces for the zeroth index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex1 - rank N dataset of fractional indeces for the first index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.
<br>findex2 - rank N dataset of fractional indeces for the second index.  This must be dimensionless, between -0.5 and L-0.5 and is typically calculated by the findex command.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#findex findex, the 1-D findex command'>@see</a>
<a href='#interpolateGrid'>@see</a>

# interpolateGrid

QDataSet interpolateGrid( QDataSet vv, QDataSet findex0, QDataSet findex1 )

interpolate values from rank 2 dataset vv using fractional indeces
 in rank N findex, using bilinear interpolation.  Here the two rank1
 indexes form a grid and the result is rank 2.

### Parameters:
vv - rank 2 dataset.
<br>findex0 - rank 1 dataset of fractional indeces for the zeroth index.
<br>findex1 - rank 1 dataset of fractional indeces for the first index.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#findex findex, the 1-D findex command'>@see</a>

# interpolateGrid

QDataSet interpolateGrid( java.lang.Object x, java.lang.Object y, java.lang.Object z )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# interpolateMod

QDataSet interpolateMod( QDataSet vv, QDataSet mod, QDataSet findex )

like interpolate, but the findex is recalculated when the two bracketed points are closer in the 
 modulo space than they would be in the linear space.

### Parameters:
vv - rank 1 dataset that is the data to be interpolated. (e.g. longitude from 0 to 360deg)
<br>mod - rank 0 dataset that is the mod of the space (e.g. 360deg), or rank 1 where the range is specified (e.g. -180 to 180).
<br>findex - rank N dataset of fractional indeces.  This must be dimensionless and is typically calculated by the findex command.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#interpolate(QDataSet,QDataSet)'>@see</a>

# isAngleRange

java.lang.Double isAngleRange( QDataSet ds, boolean strict )

return true if the dataset can be interpreted as radian degrees from 0 to PI or from 0 to 2*PI.

### Parameters:
ds - any QDataSet.
<br>strict - return null if it's not clear that the units are degrees.

### Returns:
java.lang.Double ???<COMMENT>???


# isBundle

boolean isBundle( QDataSet zds )

return true if the dataset is a bundle.  It is rank 2 or rank 1, and
 has the last dimension a bundle dimension.

### Parameters:
zds - the dataset

### Returns:
boolean ???<COMMENT>???

### See Also:
<a href='org.das2.qds.examples.Schemes'>@see</a>

# isLegacyBundle

boolean isLegacyBundle( QDataSet zds )

return true if DEPEND_1 is set and its units are EnumerationUnits.  This
 was the pre-bundle way of representing a bundle of datasets.  It might
 be supported indefinitely, because it has some nice rules about the data.
 For example, bundled data must be of the same units since there is no place to put
 the property, and each bundled item must be rank 1.

### Parameters:
zds - rank 1 or rank 2 dataset

### Returns:
boolean ???<COMMENT>???


# isSafeName

boolean isSafeName( java.lang.String name )

returns true if the name is a Java-style identifier, starting
 with one of a-z, A-Z, or _; followed by a-z, A-Z, 0-9, or _; and
 note that only ASCII characters are allowed.

### Parameters:
name - 

### Returns:
boolean ???<COMMENT>???


# join

QDataSet join( QDataSet ds2 )

This one-argument join was used in a script that George had, so 
 it must have been a function at some point.

### Parameters:
ds2 - rank N dataset

### Returns:
QDataSet ???<COMMENT>???


# join

QDataSet join( QDataSet ds1, QDataSet ds2 )

Join two rank N datasets to make a rank N+1 dataset, with the first dimension
 having two elements.  This is the anti-slice operator.
 
 If the first dataset is rank N+1 JoinDataset and the other is rank N, then the rank N dataset is
 added to the rank N+1 dataset.
 
 This is underimplemented right now, and can only join two rank N datasets or if the first dataset is the result of a join.

### Parameters:
ds1 - rank N dataset, or null
<br>ds2 - rank N dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#slices'>@see</a>
<a href='#concatenate'>@see</a>

# labels

QDataSet labels( java.lang.String[] labels, java.lang.String context )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#labelsDataset(java.lang.String[])'>@see</a>

# labels

QDataSet labels( java.lang.String[] labels )

create a labels dataset for tagging rows of a dataset.
 Example:
 <tt>dep1= labels( ["red","greed","blue"] )</tt>

### Parameters:
labels - array of string labels

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#labelsDataset(java.lang.String[])'>@see</a>

# labelsDataset

QDataSet labelsDataset( java.lang.String[] labels, java.lang.String context )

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
QDataSet ???<COMMENT>???


# labelsDataset

QDataSet labelsDataset( java.lang.String[] labels )

create a labels dataset for tagging rows of a dataset.
 Example: array of string labels
 <tt>dep1= labels( ["red","greed","blue"] )</tt>

### Parameters:
labels - 

### Returns:
QDataSet ???<COMMENT>???

