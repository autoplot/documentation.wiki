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

# equalProperties

java.util.HashMap equalProperties( java.util.Map m1, java.util.Map m2 )

returns the subset of two groups of properties that are equal, so these
 may be preserved through operations.

### Parameters:
m1 - map of dataset properties, including DEPEND properties.
<br>m2 - map of dataset properties, including DEPEND properties.

### Returns:
java.util.HashMap ???<COMMENT>???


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

# subtract

QDataSet subtract( QDataSet ds1, QDataSet ds2 )

subtract one dataset from another.

### Parameters:
ds1 - a rank N dataset
<br>ds2 - a rank M dataset with compatible geometry

### Returns:
QDataSet ???<COMMENT>???


# subtract

QDataSet subtract( java.lang.Object ds1, java.lang.Object ds2 )

subtract one dataset from another, using dataset to convert the arguments.

### Parameters:
ds1 - QDataSet, array, string, scalar argument
<br>ds2 - QDataSet, array, string, scalar argument with compatible geometry

### Returns:
QDataSet ???<COMMENT>???


# negate

QDataSet negate( QDataSet ds1 )

return a dataset with each element negated.
 If units are specified, Units must be ratiometric units, like "5 km" 
 or dimensionless, and not ordinal or time location units.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#copysign'>@see</a>
<a href='#signum'>@see</a>

# negate

QDataSet negate( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# magnitude

QDataSet magnitude( QDataSet ds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#abs(org.das2.qds.QDataSet)'>@see</a>

# magnitude

QDataSet magnitude( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# total

double total( QDataSet ds )

return the total of all the elements in the dataset.  If there are 
 invalid measurements, then fill is returned.
 Does not support BINS or BUNDLE dimensions.

### Parameters:
ds - 

### Returns:
double ???<COMMENT>???

### See Also:
<a href='#total(org.das2.qds.QDataSet, int) total, which should be used instead.'>@see</a>

# total

double total( QDataSet ds, ProgressMonitor mon )

return the total of all the elements in the dataset.  If there are 
 invalid measurements, then fill is returned.
 Does not support BINS or BUNDLE dimensions.

### Parameters:
ds - 
<br>mon - progress monitor

### Returns:
double ???<COMMENT>???

### See Also:
<a href='#total(org.das2.qds.QDataSet, int, org.das2.util.monitor.ProgressMonitor) total, which should be used instead.'>@see</a>

# total

QDataSet total( QDataSet ds, int dim )

reduce the dataset's rank by totaling all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.  N=1,2,3,4
<br>dim - zero-based index number.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#total(org.das2.qds.QDataSet) total(ds) total, which is an earlier deprecated routine.'>@see</a>
<a href='#reduceSum(org.das2.qds.QDataSet, int) reduceSum, which skips invalid data.'>@see</a>

# total

QDataSet total( QDataSet ds, int dim, ProgressMonitor mon )

reduce the dataset's rank by totaling all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.  N=1,2,3,4
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
QDataSet ???<COMMENT>???


# reduceMax

QDataSet reduceMax( QDataSet ds, int dim )

reduce the dataset's rank by reporting the max of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
QDataSet ???<COMMENT>???


# reduceMax

QDataSet reduceMax( QDataSet ds, int dim, ProgressMonitor mon )

reduce the dataset's rank by reporting the max of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor

### Returns:
QDataSet ???<COMMENT>???


# reduceSum

QDataSet reduceSum( QDataSet ds, int dim )

reduce the dataset's rank by reporting the sum of all the valid elements along a dimension.  The property 
 "WEIGHTS" will contain the sum of the weights.
 Only QUBEs are supported presently.  This is like the function "total," but skips invalid values.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#total(org.das2.qds.QDataSet, int)'>@see</a>

# reduceMin

QDataSet reduceMin( QDataSet ds, int dim )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# reduceMin

QDataSet reduceMin( QDataSet ds, int dim, ProgressMonitor mon )

reduce the dataset's rank by reporting the min of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor

### Returns:
QDataSet ???<COMMENT>???


# reduceMean

QDataSet reduceMean( QDataSet ds, int dim )

reduce the dataset's rank by reporting the mean of all the elements along a dimension.
 Only QUBEs are supported presently.  Note this does not contain code that would remove
 large offsets from zero when making the average, so the number of points is limited.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
QDataSet ???<COMMENT>???


# reduceMean

QDataSet reduceMean( QDataSet ds, int dim, ProgressMonitor mon )

reduce the dataset's rank by reporting the mean of all the elements along a dimension.
 Only QUBEs are supported presently.  Note this does not contain code that would remove
 large offsets from zero when making the average, so the number of points is limited.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
QDataSet ???<COMMENT>???


# reduceMedian

QDataSet reduceMedian( QDataSet ds, int dim, ProgressMonitor mon )

reduce the dataset's rank by reporting the median of all the elements along a dimension.
 Only QUBEs are supported presently.  Note the weights reported are the totals of the data going in to each
 median, typically the number of measurements compared (when all weights are 0 or 1).

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
QDataSet ???<COMMENT>???


# reduceBins

QDataSet reduceBins( QDataSet dep1 )

reduce each bin to its center.  If the spacing is
 log, then geometric centers are used.

### Parameters:
dep1 - rank 2 [N,2] bins dataset, where bins are min,max boundaries.

### Returns:
QDataSet ???<COMMENT>???


# normalize

QDataSet normalize( QDataSet ds )

normalize the data so that the max is 1, where we normalize by the biggest

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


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

# collapse1

QDataSet collapse1( QDataSet ds )

this is introduced to mimic the in-line function which reduces the dimensionality by averaging over the first dimension
   collapse1( ds[30,20] ) &rarr; ds[30]

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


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

# trim

QDataSet trim( QDataSet ds, int st, int en )

trim the dataset to the indeces on the zeroth dimension.  Note
 the trim function can also be called directly.

### Parameters:
ds - the dataset to be trimmed.
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
QDataSet ???<COMMENT>???


# trim

QDataSet trim( QDataSet ds, DatumRange dr )

return the trim of the dataset ds where its DEPEND_0 (typically xtags) are
 within the range dr.

### Parameters:
ds - a rank 1 or greater dataset
<br>dr - a range in the same units as ds

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# trim

QDataSet trim( QDataSet ds, java.lang.Object odr )

return the trim of the dataset ds where its DEPEND_0 (typically xtags) are
 within the range dr.

### Parameters:
ds - a rank 1 or greater dataset
<br>odr - an object which can be interpretted as a range.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# trim

QDataSet trim( QDataSet ds, QDataSet st, QDataSet en )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#slice0(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# trim

QDataSet trim( int dim, QDataSet ds, int st, int en )

trim the qube dataset on any of its indices, for example ds[:,:,5:10]
 would use this operation.

### Parameters:
dim - the index (0, 1, 2, 3, or 4) on which to trim.
<br>ds - the dataset, which must be a qube.
<br>st - the first index, inclusive
<br>en - the last index, exclusive

### Returns:
QDataSet ???<COMMENT>???


# trim

QDataSet trim( int dim, QDataSet ds, QDataSet st, QDataSet en )

trim the qube dataset on any of its indices, for example ds[:,:,5:10]
 would use this operation.

### Parameters:
dim - the index (0, 1, 2, 3, or 4) on which to trim.
<br>ds - the dataset, which must be a qube.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
QDataSet ???<COMMENT>???


# trim1

QDataSet trim1( QDataSet ds, QDataSet st, QDataSet en )

return the trim of the dataset ds where its DEPEND_1 (typically ytags) are
 within the range dr.  For example,
 if ds was frequencies from 10 Hz to 1e8 Hz, trim1( ds, 100Hz, 1000Hz ) would
 return just the data in this range.

### Parameters:
ds - the dataset to be trimmed, with a rank 1 monotonic DEPEND_1.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#slice1(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# trim1

QDataSet trim1( QDataSet ds, int st, int en )

trim on the first (not zeroth) dimension.  This is to help with 
 unbundling the timeranges from an events dataset.

### Parameters:
ds - the dataset, rank 2 or greater
<br>st - the first index
<br>en - the last index, exclusive.

### Returns:
QDataSet ???<COMMENT>???


# sqrt

QDataSet sqrt( QDataSet ds )

element-wise sqrt.  See Ops.pow to square a number.

### Parameters:
ds - the dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#pow(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# sqrt

QDataSet sqrt( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# pow

QDataSet pow( QDataSet ds1, QDataSet pow )

element-wise pow (** in FORTRAN, ^ in IDL) of two datasets with the compatible
 geometry.

### Parameters:
ds1 - the base
<br>pow - the exponent

### Returns:
QDataSet ???<COMMENT>???


# pow

QDataSet pow( java.lang.Object ds1, java.lang.Object pow )

element-wise pow (** in FORTRAN, ^ in IDL) of two datasets with the same
 geometry.

### Parameters:
ds1 - the base
<br>pow - the exponent

### Returns:
QDataSet ???<COMMENT>???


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


# log

QDataSet log( QDataSet ds )

element-wise natural logarithm.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# log

QDataSet log( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# log10

QDataSet log10( QDataSet ds )

element-wise base 10 logarithm.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# log10

QDataSet log10( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# multiply

QDataSet multiply( QDataSet ds1, QDataSet ds2 )

element-wise multiply of two datasets with compatible geometry.
 Presently, either ds1 or ds2 should be dimensionless.
 TODO: units improvements.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#multiplyUnits'>@see</a>

# multiply

QDataSet multiply( java.lang.Object ds1, java.lang.Object ds2 )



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


# mod

QDataSet mod( QDataSet ds1, QDataSet ds2 )

element-wise mod of two datasets with compatible geometry.
 This should support Units.t2000 mod "24 hours" to get result in hours.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
QDataSet ???<COMMENT>???


# mod

QDataSet mod( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# modp

QDataSet modp( QDataSet ds1, QDataSet ds2 )

element-wise mod of two datasets with compatible geometry.  This returns
 a positive number for -18 % 10.  This is Python's behavior.
 This should support Units.t2000 mod "24 hours" to get result in hours.

### Parameters:
ds1 - the numerator
<br>ds2 - the divisor

### Returns:
QDataSet ???<COMMENT>???


# modp

QDataSet modp( java.lang.Object ds1, java.lang.Object ds2 )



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


# ne

QDataSet ne( QDataSet ds1, QDataSet ds2 )

element-wise not equal test.  1.0 is returned where elements are not equal.
 Fill is returned where either measurement is invalid.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# ne

QDataSet ne( java.lang.Object ds1, java.lang.Object ds2 )

element-wise equality test, converting arguments as necessary to
 like units.  These datasets can be nominal data as well.

### Parameters:
ds1 - 
<br>ds2 - 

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


# lesserOf

QDataSet lesserOf( QDataSet ds1, QDataSet ds2 )

element-wise function returns the smaller of ds1 and ds2.
 If an element of ds1 or ds2 is fill, then the result is fill.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# lesserOf

QDataSet lesserOf( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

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


# lt

QDataSet lt( QDataSet ds1, QDataSet ds2 )

element-wise function returns 1 where ds1&lt;ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# lt

QDataSet lt( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# le

QDataSet le( QDataSet ds1, QDataSet ds2 )

element-wise function returns 1 where ds1&lt;=ds2.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???


# le

QDataSet le( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# or

QDataSet or( QDataSet ds1, QDataSet ds2 )

element-wise logical or function.  
 returns 1 where ds1 is non-zero or ds2 is non-zero.

### Parameters:
ds1 - 
<br>ds2 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#bitwiseOr(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# or

QDataSet or( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# not

QDataSet not( QDataSet ds1 )

element-wise logical not function.  non-zero is true, zero is false.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#bitwiseXor(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# not

QDataSet not( java.lang.Object ds1 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# shortarr

QDataSet shortarr( int len0 )

create a dataset filled with zeros, stored in 2-byte signed shorts.
 Note that shortarr is equivalent to intarr in IDL, containing integer
 values from -32768 to 32767.

### Parameters:
len0 - the zeroth dimension length

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#zeros(int)'>@see</a>
<a href='#dblarr(int)'>@see</a>

# shortarr

QDataSet shortarr( int len0, int len1 )

create a rank 2 dataset filled with zeros, stored in 2-byte shorts.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.

### Returns:
QDataSet ???<COMMENT>???


# shortarr

QDataSet shortarr( int len0, int len1, int len2 )

create a rank 3 dataset filled with zeros, stored in 2-byte shorts.

### Parameters:
len0 - the length of the zeroth dimension.
<br>len1 - the length of the first dimension.
<br>len2 - the length of the second dimension.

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

# timegen

QDataSet timegen( java.lang.String baseTime, java.lang.String cadence, int len0 )

returns rank 1 dataset with values that are times.

### Parameters:
baseTime - e.g. "2003-02-04T00:00"
<br>cadence - e.g. "4.3 sec" "1 day"
<br>len0 - the number of elements.

### Returns:
QDataSet ???<COMMENT>???


# toTimeDataSet

QDataSet toTimeDataSet( QDataSet years, QDataSet mons, QDataSet days, QDataSet hour, QDataSet minute, QDataSet second, QDataSet nano )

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
QDataSet ???<COMMENT>???


# toTimeDataSet

QDataSet toTimeDataSet( java.lang.Object years, java.lang.Object mons, java.lang.Object days, java.lang.Object hour, java.lang.Object minute, java.lang.Object second, java.lang.Object nano )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# taggen

MutablePropertyDataSet taggen( double base, double dcadence, int len0, Units units )

creates tags.  First tag will be start and they will increase by cadence.  Units specifies
 the units of each tag.

### Parameters:
base - 
<br>dcadence - 
<br>len0 - 
<br>units - 

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# linspace

QDataSet linspace( double min, double max, int len0 )

return a rank 1 dataset with <tt>len0</tt> linearly-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
QDataSet ???<COMMENT>???


# linspace

QDataSet linspace( java.lang.Object omin, java.lang.Object omax, int len0 )

return a rank 1 dataset with <tt>len0</tt> linearly-spaced values, the first
 is min and the last is max.

### Parameters:
omin - rank 0 dataset
<br>omax - rank 0 dataset
<br>len0 - number of elements in the result

### Returns:
QDataSet ???<COMMENT>???


# logspace

QDataSet logspace( double min, double max, int len0 )

return a rank 1 dataset with <tt>len0</tt> logarithmically-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
QDataSet ???<COMMENT>???


# logspace

QDataSet logspace( java.lang.Object omin, java.lang.Object omax, int len0 )

return a rank 1 dataset with <tt>len0</tt> logarithmically-spaced values, the first
 is min and the last is max.

### Parameters:
omin - rank 0 dataset
<br>omax - rank 0 dataset
<br>len0 - number of elements in the result

### Returns:
QDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( short val, int len0 )

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( short val, int len0, int len1 )

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( short val, int len0, int len1, int len2 )

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( int val, int len0 )

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( int val, int len0, int len1 )

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( int val, int len0, int len1, int len2 )

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( long val, int len0 )

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( long val, int len0, int len1 )

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( long val, int len0, int len1, int len2 )

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( double val, int len0 )

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( double val, int len0, int len1 )

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( double val, int len0, int len1, int len2 )

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( double val, int len0, int len1, int len2, int len3 )

returns rank 4 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 
<br>len3 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( float val, int len0 )

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( float val, int len0, int len1 )

returns rank 2 dataset filled with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

WritableDataSet replicate( float val, int len0, int len1, int len2 )

returns rank 3 dataset with filled with value.

### Parameters:
val - fill the dataset with this value.
<br>len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# replicate

MutablePropertyDataSet replicate( QDataSet val, int len0 )

returns a rank N+1 dataset by repeating the rank N dataset, so
 all records will have the same value. E.g. result.value(i,j)= val.value(j)

### Parameters:
val - the rank N dataset
<br>len0 - the number of times to repeat

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# zeros

WritableDataSet zeros( int len0 )

return new dataset filled with zeros.

### Parameters:
len0 - 

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#fltarr(int) fltarr, which stores the data in 4-byte floats.'>@see</a>

# zeros

WritableDataSet zeros( int len0, int len1 )

return new dataset filled with zeros.

### Parameters:
len0 - 
<br>len1 - 

### Returns:
WritableDataSet ???<COMMENT>???


# zeros

WritableDataSet zeros( int len0, int len1, int len2 )

return new dataset filled with zeros.

### Parameters:
len0 - 
<br>len1 - 
<br>len2 - 

### Returns:
WritableDataSet ???<COMMENT>???


# zeros

WritableDataSet zeros( QDataSet ds )

return a new dataset filled with zeroes that has the same geometry as
 the given dataset.
 Only supports QUBE datasets.

### Parameters:
ds - 

### Returns:
WritableDataSet ???<COMMENT>???


# ones

QDataSet ones( int len0 )

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.

### Returns:
QDataSet ???<COMMENT>???


# ones

QDataSet ones( int len0, int len1 )

return a rank two dataset filled with ones.  This is currently mutable, but future versions may not be.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.

### Returns:
QDataSet ???<COMMENT>???


# ones

QDataSet ones( int len0, int len1, int len2 )

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.
<br>len2 - the length of the third index.

### Returns:
QDataSet ???<COMMENT>???


# ones

QDataSet ones( int len0, int len1, int len2, int len3 )

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.
<br>len1 - the length of the second index.
<br>len2 - the length of the third index.
<br>len3 - the length of the fourth index.

### Returns:
QDataSet ???<COMMENT>???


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


# rand

QDataSet rand(  )

returns a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# rand

QDataSet rand( int len0 )

returns a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the result.

### Returns:
QDataSet ???<COMMENT>???


# rand

QDataSet rand( int len0, int len1 )

returns a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
QDataSet ???<COMMENT>???


# rand

QDataSet rand( int len0, int len1, int len2 )

returns a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
QDataSet ???<COMMENT>???


# randu

QDataSet randu(  )

returns a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# randu

QDataSet randu( int len0 )

returns a rank 1 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the result.

### Returns:
QDataSet ???<COMMENT>???


# randu

QDataSet randu( int len0, int len1 )

returns a rank 2 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
QDataSet ???<COMMENT>???


# randu

QDataSet randu( int len0, int len1, int len2 )

returns a rank 3 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
QDataSet ???<COMMENT>???


# randu

QDataSet randu( int len0, int len1, int len2, int len3 )

return a rank 4 dataset of random uniform numbers from 0 to 1 but not including 1.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.
<br>len3 - the number of elements in the fourth index.

### Returns:
QDataSet ???<COMMENT>???


# randn

QDataSet randn(  )

return a rank 0 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# randn

QDataSet randn( int len0 )

return a rank 1 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.

### Returns:
QDataSet ???<COMMENT>???


# randn

QDataSet randn( int len0, int len1 )

return a rank 2 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.

### Returns:
QDataSet ???<COMMENT>???


# randn

QDataSet randn( int len0, int len1, int len2 )

return a rank 3 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.

### Returns:
QDataSet ???<COMMENT>???


# randn

QDataSet randn( int len0, int len1, int len2, int len3 )

return a rank 4 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
len0 - the number of elements in the first index.
<br>len1 - the number of elements in the second index.
<br>len2 - the number of elements in the third index.
<br>len3 - the number of elements in the fourth index.

### Returns:
QDataSet ???<COMMENT>???


# randomSeed

long randomSeed(  )

restart the random sequence used by randu and randn.  Note if there
 if there are multiple threads using random functions, this becomes 
 unpredictable.

### Parameters:

### Returns:
long ???<COMMENT>???


# randomSeed

long randomSeed( long seed )

reset the random sequence used by randu and randn to the given seed.

### Parameters:
seed - the new seed for the sequence.

### Returns:
long ???<COMMENT>???


# randomn

QDataSet randomn( long seed )

returns a rank 0 dataset of random numbers of a Gaussian (normal) distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
QDataSet ???<COMMENT>???


# randomn

QDataSet randomn( long seed, int len0 )

returns a rank 1 dataset of random numbers of a Gaussian (normal) distribution.
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index

### Returns:
QDataSet ???<COMMENT>???


# randomn

QDataSet randomn( long seed, int len0, int len1 )

returns a rank 2 dataset of random numbers of a Gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
QDataSet ???<COMMENT>???


# randomn

QDataSet randomn( long seed, int len0, int len1, int len2 )

returns a rank 3 dataset of random numbers of a gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
QDataSet ???<COMMENT>???


# randomn

QDataSet randomn( long seed, int len0, int len1, int len2, int len3 )

returns a rank 3 dataset of random numbers of a gaussian (normal) distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

### Returns:
QDataSet ???<COMMENT>???


# randomu

QDataSet randomu( long seed )

returns a rank 0 dataset of random numbers of a uniform distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
QDataSet ???<COMMENT>???


# randomu

QDataSet randomu( long seed, int len0 )

returns a rank 1 dataset of random numbers of a uniform distribution.
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index

### Returns:
QDataSet ???<COMMENT>???


# randomu

QDataSet randomu( long seed, int len0, int len1 )

returns a rank 2 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
QDataSet ???<COMMENT>???


# randomu

QDataSet randomu( long seed, int len0, int len1, int len2 )

returns a rank 3 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
QDataSet ???<COMMENT>???


# randomu

QDataSet randomu( long seed, int len0, int len1, int len2, int len3 )

returns a rank 3 dataset of random numbers of a uniform distribution.

### Parameters:
seed - basis for the random number (which will not be modified).
<br>len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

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


# ripples

QDataSet ripples( int len0 )

rank 1 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index

### Returns:
QDataSet ???<COMMENT>???


# ripples

QDataSet ripples( int len0, int len1 )

rank 2 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index

### Returns:
QDataSet ???<COMMENT>???


# ripples

QDataSet ripples( int len0, int len1, int len2 )

rank 3 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index

### Returns:
QDataSet ???<COMMENT>???


# ripples

QDataSet ripples( int len0, int len1, int len2, int len3 )

rank 4 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index
<br>len1 - number of elements in the second index
<br>len2 - number of elements in the third index
<br>len3 - number of elements in the fourth index

### Returns:
QDataSet ???<COMMENT>???


# ripplesTimeSeries

QDataSet ripplesTimeSeries( int len )

return fake rank 1 data timeseries for testing

### Parameters:
len - number of records

### Returns:
QDataSet ???<COMMENT>???


# ripplesWaveformTimeSeries

QDataSet ripplesWaveformTimeSeries( int len )

return fake waveform data for testing
 result is rank 2 bundle [len,512]

### Parameters:
len - number of 512-element waveforms.

### Returns:
QDataSet ???<COMMENT>???


# ripplesVectorTimeSeries

QDataSet ripplesVectorTimeSeries( int len )

return fake position data for testing.
 result is rank 2 bundle [len,3]

### Parameters:
len - number of records

### Returns:
QDataSet ???<COMMENT>???


# ripplesSpectrogramTimeSeries

QDataSet ripplesSpectrogramTimeSeries( int len )

return fake position data for testing
 result is rank 2 bundle [len,27]

### Parameters:
len - the number of records

### Returns:
QDataSet ???<COMMENT>???


# ripplesJoinSpectrogramTimeSeries

QDataSet ripplesJoinSpectrogramTimeSeries( int len )

return fake position data for testing
 result is rank 3 bundle [3,len/3,27*]

### Parameters:
len - the total number of records.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='Schemes#irregularJoin()'>@see</a>

# ripplesPitchAngleDistribution

QDataSet ripplesPitchAngleDistribution(  )

return an example of a QDataSet containing a pitch angle distribution.  This is
 a rank 2 dataset with angle in radians for DEPEND_0 and radius for DEPEND_1.

### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# sawtooth

QDataSet sawtooth( QDataSet t )

generates a sawtooth from the tags, where a peak occurs with a period 2*PI.
 All values of T should be ge zero.  TODO: I think there should be a modp 
 function that is always positive. (-93 % 10 &rarr;7 though...)

### Parameters:
t - the independent values

### Returns:
QDataSet ???<COMMENT>???


# square

QDataSet square( QDataSet t )

generates a square from the tags, where a the signal is 1 from 0-PI, 0 from PI-2*PI, etc.

### Parameters:
t - the independent values.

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


# ellipse

QDataSet ellipse( double xwidth, double ywidth )

return a dataset with X and Y forming a ellipse, introduced as a convenient way to indicate 
 planet location of any planet, according to Masafumi.

### Parameters:
xwidth - 
<br>ywidth - 

### Returns:
QDataSet ???<COMMENT>???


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


# maybeCopy

WritableDataSet maybeCopy( QDataSet ads0 )

Copy the dataset to an ArrayDataSet only if the dataset is not already an ArrayDataSet
 or BufferDataSet.
 Note this does not consider the mutability of the data.  If the dataset is not mutable, then the
 original data could be returned (probably).

### Parameters:
ads0 - a dataset.

### Returns:
WritableDataSet ???<COMMENT>???


# monotonicSubset

MutablePropertyDataSet monotonicSubset( QDataSet ds )

ensure that there are no non-monotonic or repeat records, by removing
 the first N-1 records of N repeated records.  
 
 Warning: this was extracted from AggregatingDataSource to support BufferDataSets,
 and is minimally implemented.
 
 When ds has property QDataSet.DEPEND_0, then this is used to identify the
 monotonic subset.  When ds is a set of timetags, then these are used.

### Parameters:
ds - MutablePropertyDataSet, which must be writable.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


# sin

QDataSet sin( QDataSet ds )

element-wise sin.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# sin

QDataSet sin( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# tan

QDataSet tan( QDataSet ds )

element-wise tan.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# tan

QDataSet tan( java.lang.Object ds )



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


