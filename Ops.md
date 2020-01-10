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


# sinh

QDataSet sinh( QDataSet ds )

element-wise sinh.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# sinh

QDataSet sinh( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# tanh

QDataSet tanh( QDataSet ds )

element-wise tanh.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# tanh

QDataSet tanh( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# toRadians

QDataSet toRadians( QDataSet ds )

convert the data to radians by multiplying each element by PI/180.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# toRadians

QDataSet toRadians( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# toDegrees

QDataSet toDegrees( QDataSet ds )

convert the data to degrees by multiplying each element by 180/PI.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# toDegrees

QDataSet toDegrees( java.lang.Object ds )



### Parameters:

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


# subset

QDataSet subset( QDataSet ds, QDataSet w )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#applyIndex(org.das2.qds.QDataSet, org.das2.qds.QDataSet) applyIndex, which does the same thing.'>@see</a>

# where

QDataSet where( QDataSet ds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#putValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# where

QDataSet where( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# within

QDataSet within( QDataSet ds, QDataSet bounds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#without(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# within

QDataSet within( java.lang.Object ds, java.lang.Object bounds )

return non-zero where the data in ds are within the bounds.  In Jython,
<blockquote><pre>
print within( [0,1,2,3,4], '2 to 4' ) --> [ 0,0,1,1,0 ]
print within( ttag, 'orbit:rbspa-pp:172' )
</pre></blockquote>
 
 Note, before March 2, 2015, this would incorrectly return the where of the result.

### Parameters:
ds - object which can be converted to rank N dataset where N &gt; 0
<br>bounds - a rank 1 bounding box, DatumRange, or two-element array.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#without(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#where(java.lang.Object) where, which is often used with this.'>@see</a>
<a href='#binsWithin(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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

# without

QDataSet without( QDataSet ds, QDataSet bounds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#within(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# without

QDataSet without( java.lang.Object ds, java.lang.Object bounds )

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

# sort

QDataSet sort( QDataSet ds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#shuffle(org.das2.qds.QDataSet)'>@see</a>

# sort

QDataSet sort( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# uniq

QDataSet uniq( QDataSet ds )

Return the unique indeces from the rank 1 dataset.  If the 
 set is not monotonic, then return unique indeces from the monotonic
 portions.

### Parameters:
ds - rank 1 dataset, sorted, or mostly sorted.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#sort(java.lang.Object)'>@see</a>
<a href='#uniq(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#uniqValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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


# uniq

QDataSet uniq( QDataSet ds, QDataSet sort )

Return the unique indeces from the rank 1 dataset, using sort to resort the indeces.
 If sort is null, then
 the dataset is assumed to be monotonic, and only repeating values are
 coalesced.  If sort is non-null, then it is the result of the function
 "sort" and should be a rank 1 list of indeces that sort the data.

### Parameters:
ds - rank 1 dataset, sorted, or mostly sorted.
<br>sort - null, or the rank 1 dataset of indeces

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#uniqValues uniqValues, which returns the values.'>@see</a>

# uniqValues

QDataSet uniqValues( QDataSet ds, QDataSet sort )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#uniq uniq, which returns the indeces.'>@see</a>
<a href='#uniq(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# getProperty

java.lang.Object getProperty( QDataSet ds, java.lang.String name )

retrieve a property from the dataset.  This was introduced for use
 in the Data Mash Up tool.

### Parameters:
ds - the dataset
<br>name - the property name

### Returns:
java.lang.Object ???<COMMENT>???


# putProperty

MutablePropertyDataSet putProperty( java.lang.Object ds, java.lang.String name, java.lang.Object value )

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
MutablePropertyDataSet ???<COMMENT>???


# putProperty

MutablePropertyDataSet putProperty( QDataSet ds, java.lang.String name, java.lang.Object value )

converts types often seen in Jython and Java codes to the correct type.  For
 example, ds= putProperty( ds, 'UNITS', 'seconds since 2012-01-01').  The dataset
 may be copied to make it mutable.

### Parameters:
ds - the dataset to which the property is to be set.
<br>name - the property name
<br>value - the property value, which can converted to the proper type.

### Returns:
MutablePropertyDataSet ???<COMMENT>???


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

# putIndexedProperty

MutablePropertyDataSet putIndexedProperty( QDataSet ds, java.lang.String name, int index, java.lang.Object value )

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
MutablePropertyDataSet ???<COMMENT>???


# putBundleProperty

MutablePropertyDataSet putBundleProperty( QDataSet ds, java.lang.String name, int index, java.lang.Object value )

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
MutablePropertyDataSet ???<COMMENT>???


# putValues

WritableDataSet putValues( java.lang.Object ds, java.lang.Object indeces, java.lang.Object values )



### Parameters:

### Returns:
WritableDataSet ???<COMMENT>???


# putValues

WritableDataSet putValues( QDataSet ds, QDataSet indeces, QDataSet value )

like putProperty, but this inserts values into the dataset.  If the dataset
 is not mutable, then this will make a copy of the data and return the copy.

### Parameters:
ds - the rank 1 or greater dataset
<br>indeces - rank 1 indeces when ds is rank 1, or rank 2 [:,m] indeces for a rank m dataset.
<br>value - null for fill, or the rank 0 value or rank 1 values to assign.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#where(org.das2.qds.QDataSet)'>@see</a>
<a href='#removeValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# removeValues

WritableDataSet removeValues( QDataSet ds, QDataSet indeces )

put fill data for these indeces

### Parameters:
ds - the rank 1 or greater dataset
<br>indeces - rank 1 indeces when ds is rank 1, or rank 2 [:,m] indeces for a rank m dataset.

### Returns:
WritableDataSet ???<COMMENT>???

### See Also:
<a href='#putValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#where(org.das2.qds.QDataSet)'>@see</a>
<a href='#removeIndeces(org.das2.qds.QDataSet, org.das2.qds.QDataSet) which copies the data to remove the indeces.'>@see</a>

# removeValues

WritableDataSet removeValues( java.lang.Object ds, java.lang.Object indeces )



### Parameters:

### Returns:
WritableDataSet ???<COMMENT>???


# removeValuesGreaterThan

WritableDataSet removeValuesGreaterThan( QDataSet ds, QDataSet v )

remove values in the dataset which are greater than the value.  
 This is a convenient method for the common case where we want to
 filter data by values within the data, introduced to support
 the data mash up dialog.

### Parameters:
ds - rank N dataset
<br>v - the value, a rank 0 scalar or dataset with compatible geometry

### Returns:
WritableDataSet ???<COMMENT>???


# removeValuesGreaterThan

WritableDataSet removeValuesGreaterThan( java.lang.Object ds, java.lang.Object v )



### Parameters:

### Returns:
WritableDataSet ???<COMMENT>???


# removeValuesLessThan

WritableDataSet removeValuesLessThan( QDataSet ds, QDataSet v )

remove values in the dataset which are less than the value.
 This is a convenient method for the common case where we want to
 filter data by values within the data, introduced to support
 the data mash up dialog.  Note that this inserts fill where data is 
 to be removed.

### Parameters:
ds - rank N dataset
<br>v - the value, a rank 0 scalar or dataset with compatible geometry

### Returns:
WritableDataSet ???<COMMENT>???


# removeValuesLessThan

WritableDataSet removeValuesLessThan( java.lang.Object ds, java.lang.Object v )



### Parameters:

### Returns:
WritableDataSet ???<COMMENT>???


# removeFill

WritableDataSet removeFill( QDataSet ds )

remove the fill values from the rank 1 dataset, returning a smaller dataset.
 This was introduced to support the mash-up dialog.

### Parameters:
ds - 

### Returns:
WritableDataSet ???<COMMENT>???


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

# removeIndeces

QDataSet removeIndeces( QDataSet vv, QDataSet indeces )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='https://github.com/autoplot/dev/blob/master/rfe/20190208/demoRemoveIndeces.jy'>@see</a>
<a href='#removeValues(org.das2.qds.QDataSet, org.das2.qds.QDataSet) which inserts fill.'>@see</a>
<a href='#where(org.das2.qds.QDataSet)'>@see</a>

# reverse

QDataSet reverse( QDataSet ds )

returns the reverse of the rank 1 dataset.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# reverse

QDataSet reverse( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# shuffle

QDataSet shuffle( QDataSet ds )

returns a rank 1 dataset of indeces that shuffle the rank 1 dataset ds
<blockquote><pre>
s= shuffle( ds )
dsShuffled= ds[s]
</pre></blockquote>

### Parameters:
ds - rank 1 dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#sort(org.das2.qds.QDataSet)'>@see</a>

# shuffle

QDataSet shuffle( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# slice0

QDataSet slice0( QDataSet ds, int idx )



### Parameters:
ds - the rank N (N&gt;0) or more dataset
<br>idx - the index

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.QDataSet#slice(int)'>@see</a>

# slice0

QDataSet slice0( QDataSet ds, QDataSet sliceds )

returns the slice at the given slice location.  The dataset
 must have monotonic DEPEND_0.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#trim(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# slice1

QDataSet slice1( QDataSet ds, int idx )



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.DataSetOps#slice1(org.das2.qds.QDataSet, int)'>@see</a>

# slice1

QDataSet slice1( QDataSet ds, QDataSet sliceds )

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet ???<COMMENT>???


# slice2

QDataSet slice2( QDataSet ds, int idx )



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.DataSetOps#slice2(org.das2.qds.QDataSet, int)'>@see</a>

# slice2

QDataSet slice2( QDataSet ds, QDataSet sliceds )

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

### Returns:
QDataSet ???<COMMENT>???


# slice3

QDataSet slice3( QDataSet ds, int idx )



### Parameters:
ds - 
<br>idx - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.DataSetOps#slice3(org.das2.qds.QDataSet, int)'>@see</a>

# slice3

QDataSet slice3( QDataSet ds, QDataSet sliceds )

returns the slice at the given slice location.

### Parameters:
ds - ripples(20,20).  Presently this must be a simple table.
<br>sliceds - dataset("10.3")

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


# windowFunction

QDataSet windowFunction( org.das2.qds.ops.Ops.FFTFilterType filt, int len )

return a dataset for the given filter type.  The result will be rank 1 and length len.

### Parameters:
filt - the type of the window.
<br>len - the length of the window.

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

# complexConj

QDataSet complexConj( QDataSet ds )

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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

# unwrap

QDataSet unwrap( QDataSet ds, double discont )

SciPy's unwrap function, used in demo of hilbertSciPy, which unwraps
 a function that exists in a modulo space so that the differences are 
 minimal.

### Parameters:
ds - rank 1 dataset, containing values from 0 to discont
<br>discont - the discont, such as PI, TAU, 24, 60, 360, etc.

### Returns:
QDataSet ???<COMMENT>???


# isAngleRange

java.lang.Double isAngleRange( QDataSet ds, boolean strict )

return true if the dataset can be interpreted as radian degrees from 0 to PI or from 0 to 2*PI.

### Parameters:
ds - any QDataSet.
<br>strict - return null if it's not clear that the units are degrees.

### Returns:
java.lang.Double ???<COMMENT>???


# polarToCartesian

QDataSet polarToCartesian( QDataSet ds )

converts a rank 2 bundle of polar data, where ds[:,0] are the radii and ds[:,1] 
 are the angles.  Any additional bundled datasets are left alone.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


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


# fftWindow

QDataSet fftWindow( QDataSet ds, int len )

perform ffts on the rank 1 dataset to make a rank2 spectrogram.

### Parameters:
ds - rank 1 dataset
<br>len - the window length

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

# rescale

QDataSet rescale( QDataSet data, QDataSet min, QDataSet max )

calculate the range of data, then rescale it so that the smallest
 values becomes min and the largest values becomes max.

### Parameters:
data - rank 1 dataset (TODO: easily modify this to support rank N)
<br>min - rank 0 min
<br>max - rank 0 max

### Returns:
QDataSet ???<COMMENT>???


# rescaleRange

QDataSet rescaleRange( QDataSet dr, double min, double max )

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
QDataSet ???<COMMENT>???


# rescaleRangeLogLin

QDataSet rescaleRangeLogLin( QDataSet dr, double min, double max )

like rescaleRange, but look at log/lin flag.

### Parameters:
dr - 
<br>min - 
<br>max - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='org.das2.qds.QDataSet#SCALE_TYPE'>@see</a>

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


# outerProduct

QDataSet outerProduct( QDataSet ds1, QDataSet ds2 )

returns outerProduct of two rank 1 datasets, a rank 2 dataset with 
 elements R[i,j]= ds1[i] * ds2[j].

### Parameters:
ds1 - rank 1 dataset length m.
<br>ds2 - rank 1 dataset of length n.

### Returns:
QDataSet ???<COMMENT>???


# outerProduct

QDataSet outerProduct( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# outerSum

QDataSet outerSum( QDataSet ds1, QDataSet ds2 )

returns outerSum of two rank 1 datasets, a rank 2 dataset with
 elements R[i,j]= ds1[i] + ds2[j].

### Parameters:
ds1 - a rank 1 dataset of length m
<br>ds2 - a rank 1 dataset of length n

### Returns:
QDataSet ???<COMMENT>???


# outerSum

QDataSet outerSum( java.lang.Object ds1, java.lang.Object ds2 )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# round

QDataSet round( QDataSet ds1 )

element-wise round function.  0.5 is round up.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???


# round

QDataSet round( java.lang.Object x )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# round

QDataSet round( QDataSet ds1, int ndigits )

element-wise round function, which rounds to i decimal places.
 0.5 is round up.

### Parameters:
ds1 - the dataset.
<br>ndigits - round to this number of digits after the decimal point (e.g. 1=0.1 2=0.01 -1=10)

### Returns:
QDataSet ???<COMMENT>???


# round

QDataSet round( java.lang.Object ds1, int ndigits )

element-wise round function, which rounds to i decimal places.
 0.5 is round up.

### Parameters:
ds1 - the dataset.
<br>ndigits - round to this number of digits after the decimal point (e.g. 1=0.1 2=0.01 -1=10)

### Returns:
QDataSet ???<COMMENT>???


# signum

QDataSet signum( QDataSet ds1 )

Returns the signum function of the argument; zero if the argument is 
 zero, 1.0 if the argument is greater than zero, -1.0 if the argument 
 is less than zero.

### Parameters:
ds1 - 

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#copysign'>@see</a>
<a href='#negate'>@see</a>

# signum

QDataSet signum( java.lang.Object x )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# valid

QDataSet valid( QDataSet ds )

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
QDataSet ???<COMMENT>???


# clearWritable

void clearWritable( WritableDataSet ds )

assign zeros to all the values of the dataset.  The 
 dataset must be mutable.  This was used to verify Jython behavior.

### Parameters:
ds - 

### Returns:
void ???<COMMENT>???


# finite

QDataSet finite( QDataSet ds )

returns 1 where the data is not NaN, Inf, etc  I needed this when I was working with
 the RBSP polar scatter script.  Note valid should be used to check for valid data, which
 also checks for NaN.

### Parameters:
ds - qdataset of any rank.

### Returns:
QDataSet ???<COMMENT>???


# smooth1

QDataSet smooth1( QDataSet ds, int size )

smooth over the first dimension (not the zeroth).  For example,
 for ds[Time,Energy], this will smooth over energy.

### Parameters:
ds - rank 2 dataset.
<br>size - the boxcar size

### Returns:
QDataSet ???<COMMENT>???


# smooth2d

QDataSet smooth2d( QDataSet ds, int n0, int n1 )

smooth in both the first and second dimensions.  Presently, this just calls smooth and then smooth1.

### Parameters:
ds - rank 2 data
<br>n0 - the boxcar size in the first dimension
<br>n1 - the boxcar size in the second dimension

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#smooth(org.das2.qds.QDataSet, int)'>@see</a>
<a href='#smooth1(org.das2.qds.QDataSet, int)'>@see</a>

# smooth

QDataSet smooth( QDataSet ds, int size )

run boxcar average over the dataset, returning a dataset of same geometry.  Points near the edge are simply copied from the
 source dataset.  The result dataset contains a property "weights" that is the weights for each point.  
 
 For rank 2 datasets, the smooth is done on the zeroth dimension, typically time.  Note IDL does the smooth 
 in both X and Y.

### Parameters:
ds - a rank 1 or rank 2 dataset of length N
<br>size - the number of adjacent bins to average

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#smooth2d(org.das2.qds.QDataSet, int, int)'>@see</a>

# smooth

QDataSet smooth( java.lang.Object ds, int size )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# smoothFit

QDataSet smoothFit( QDataSet xx, QDataSet yy, int size )

run boxcar average over the dataset, returning a dataset of same geometry.  
 Points near the edge are fit to a line and replaced.  The result dataset 
 contains a property "weights" that is the weights for each point.

### Parameters:
xx - a rank 1 dataset of size N
<br>yy - a rank 1 dataset of size N
<br>size - the number of adjacent bins to average.  If size is greater than yy.length, size is reset to yy.length.

### Returns:
QDataSet ???<COMMENT>???


# smoothFit

QDataSet smoothFit( java.lang.Object xx, java.lang.Object yy, int size )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


# mean

QDataSet mean( QDataSet ds )

Mean function that returns the average of the valid elements of a rank N dataset

### Parameters:
ds - rank N dataset

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#mode'>@see</a>
<a href='#median'>@see</a>
<a href='#variance(org.das2.qds.QDataSet)'>@see</a>
<a href='#meanAverageDeviation(org.das2.qds.QDataSet)'>@see</a>

# mean

QDataSet mean( java.lang.Object o )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# mode

QDataSet mode( QDataSet ds )

return the most frequently occurring element of the valid elements of a rank N dataset

### Parameters:
ds - rank N dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#mean'>@see</a>
<a href='#median'>@see</a>

# median

QDataSet median( java.lang.Object o )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# median

QDataSet median( QDataSet ds )

Median function that sorts a rank N dataset and returns its median.  
 If lists are equal in size (even number of elements), always choose 
 first element of 'more' list

### Parameters:
ds - rank N dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#mean'>@see</a>
<a href='#mode'>@see</a>

# stddev

QDataSet stddev( java.lang.Object o )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# stddev

QDataSet stddev( QDataSet ds )

standard deviation function.

### Parameters:
ds - rank N dataset.

### Returns:
QDataSet ???<COMMENT>???


# variance

QDataSet variance( java.lang.Object o )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


# variance

QDataSet variance( QDataSet ds )

variance function is the square of the stddev.

### Parameters:
ds - rank 1 dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#stddev'>@see</a>

# meanAverageDeviation

QDataSet meanAverageDeviation( QDataSet ds )

return the Mean Average Deviation (MAD) of the rank N dataset.  
 The result will contain the USER_PROPERTIES with a map containing 
 the mean and number of points.

### Parameters:
ds - the rank N dataset.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#mean(org.das2.qds.QDataSet)'>@see</a>
<a href='BinAverage#binMeanAverageDeviation(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# neighborFill

QDataSet neighborFill( QDataSet ds )

fill in the missing values by copying nearest data points.  All data
 in the result will be copies of elements found in the result, but no
 regard is given to how far a point is shifted.  This was
 motivated by supporting fill in median.

### Parameters:
ds - 

### Returns:
QDataSet ???<COMMENT>???


# medianFilter

QDataSet medianFilter( QDataSet ds, int size )

1-D median filter with a boxcar of the given size.  The first size/2
 elements, and the last size/2 elements are copied from the input.

### Parameters:
ds - rank 1 or rank 2 dataset.  Future implementations may support higher rank data.
<br>size - the boxcar size

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#smooth(org.das2.qds.QDataSet, int)'>@see</a>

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


# synchronizeOne

QDataSet synchronizeOne( QDataSet dsTarget, QDataSet dsSource )

The first dataset's timetags are used to 
 synchronize the single dataset to common timetags. Presently,
 data from dsSource will be interpolated to create data at dsTarget timetag
 locations, but other methods may be introduced soon.
 Ordinal units use the nearest neighbor interpolation.

### Parameters:
dsTarget - the dataset providing timetags, or the timetags themselves.
<br>dsSource - the dataset to synch up.  Its timetags must be monotonically increasing and non-repeating.

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>@see</a>

# synchronize

QDataSet synchronize( QDataSet ds1, QDataSet ds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>@see</a>

# synchronize

java.util.List synchronize( QDataSet dsTarget, QDataSet[] dsSources )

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
java.util.List ???<COMMENT>???

### See Also:
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>@see</a>
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# synchronizeNN

QDataSet synchronizeNN( QDataSet ds1, QDataSet ds )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>@see</a>

# synchronizeNN

java.util.List synchronizeNN( QDataSet ds1, QDataSet[] dss )

The first dataset's timetags are used to 
 synchronize the list of datasets to a set of common timetags, using
 nearest neighbor interpolation.
 Note that when one of the dataset's DEPEND_0 is not monotonic, a 
 monotonic subset of its points will be used.

### Parameters:
ds1 - the dataset providing timetags, or the timetags themselves.
<br>dss - the N datasets, each either rank 1 or rank 2.

### Returns:
java.util.List ???<COMMENT>???

### See Also:
<a href='#synchronize(org.das2.qds.QDataSet, org.das2.qds.QDataSet...)'>@see</a>
<a href='#synchronizeNN(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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


# rgbColorDataset

QDataSet rgbColorDataset( QDataSet red, QDataSet green, QDataSet blue )

create a dataset of RGB colors.  The output is
 int(red)*256*256 + int(green)*256 + int(blue)
 with the units of Units.rgbColor

### Parameters:
red - the red component, from 0 to 255
<br>green - the green component, from 0 to 255
<br>blue - the blue component, from 0 to 255

### Returns:
QDataSet ???<COMMENT>???


# size

int[] size( QDataSet ds )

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
int[] ???<COMMENT>???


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


# slices

QDataSet slices( QDataSet ds, java.lang.Object[] args )

slice each dimension in one call, so that chaining isn't required to slice multiple dimensions at once.

### Parameters:
ds - the dataset
<br>args - varargs list of integers that are slice indeces, or "" or ":" to mean don't slice

### Returns:
QDataSet ???<COMMENT>???


# reform

QDataSet reform( QDataSet ds )

Reshape the dataset to remove the first dimension with length 1, reducing
 its rank by 1.  Dependencies are also preserved.  If no indeces are found, then the dataset is returned.

### Parameters:
ds - rank N dataset

### Returns:
QDataSet ???<COMMENT>???


# reform

QDataSet reform( QDataSet ds, int nrec, int[] qube )

allow reform record-by-record, which comes up often.

### Parameters:
ds - rank 2 or greater dataset of length nrec.
<br>nrec - number of records in ds
<br>qube - length nn array with the new geometry of each record.

### Returns:
QDataSet ???<COMMENT>???


# reform

QDataSet reform( QDataSet ds, int[] qube )

change the dimensionality of the elements of the QUBE dataset.  For example,
 convert [1,2,3,4,5,6] to [[1,2],[3,4],[5,6]].

### Parameters:
ds - dataset
<br>qube - the dimensions of the result dataset.

### Returns:
QDataSet ???<COMMENT>???


# reform

QDataSet reform( java.lang.Object ds, int[] qube )



### Parameters:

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

# unbundle

QDataSet unbundle( QDataSet ds, java.lang.String name )

Extract the named bundled dataset.  For example, extract B_x from bundle of components.

### Parameters:
ds - the bundle of datasets, often rank 2 with BUNDLE_1 property
<br>name - the name of the bundled dataset, or "ch_&lt;i&gt;" where i is the dataset number

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#unbundle(org.das2.qds.QDataSet, int)'>@see</a>
<a href='DataSetOps#bundleNames(org.das2.qds.QDataSet)'>@see</a>

# unbundle

QDataSet unbundle( QDataSet ds, int i )

Extract a bundled dataset from a bundle of datasets.  The input should
 be a rank 2 dataset with the property BUNDLE_1 set to a bundle descriptor
 dataset.  See BundleDataSet for more semantics.  Note we support the case
 where DEPEND_1 has EnumerationUnits, and this is the same as slice1.

### Parameters:
ds - the bundle dataset.
<br>i - index of the dataset to extract. If the index is within a high-rank dataset, then the entire dataset is returned.

### Returns:
QDataSet ???<COMMENT>???


# unbundleBins

QDataSet unbundleBins( QDataSet ds, int i )

convenient method for getting the times from an events dataset, this
 unbundles the startTimes at i and the stopTimes at i+1 to a bins dataset.
 The second column can be durations as well.

### Parameters:
ds - the bundle.
<br>i - the index, 0 for a canonical events dataset.

### Returns:
QDataSet ???<COMMENT>???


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

# link

QDataSet link( QDataSet x, QDataSet y )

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
QDataSet ???<COMMENT>???


# link

QDataSet link( QDataSet x, QDataSet y, QDataSet z )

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
QDataSet ???<COMMENT>???


# link

QDataSet link( QDataSet d0, QDataSet d1, QDataSet d2, QDataSet z )

like bundle, but declare the last dataset is dependent on the first three.

### Parameters:
d0 - rank 1 dataset
<br>d1 - rank 1 dataset
<br>d2 - rank 1 dataset
<br>z - rank 1 or rank 3 dataset.

### Returns:
QDataSet ???<COMMENT>???


# link

QDataSet link( java.lang.Object x, java.lang.Object y )



### Parameters:
x - object which can be converted to a QDataSet
<br>y - object which can be converted to a QDataSet

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# link

QDataSet link( java.lang.Object x, java.lang.Object y, java.lang.Object z )



### Parameters:
x - object which can be converted to a QDataSet
<br>y - object which can be converted to a QDataSet
<br>z - object which can be converted to a QDataSet

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

# link

QDataSet link( java.lang.Object d0, java.lang.Object d1, java.lang.Object d2, java.lang.Object z )



### Parameters:
d0 - object which can be converted to a QDataSet
<br>d1 - object which can be converted to a QDataSet
<br>d2 - object which can be converted to a QDataSet
<br>z - object which can be converted to a QDataSet

### Returns:
QDataSet ???<COMMENT>???

### See Also:
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>
<a href='#link(org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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

# merge

QDataSet merge( QDataSet ds1, QDataSet ds2 )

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
QDataSet ???<COMMENT>???

### See Also:
<a href='#concatenate(org.das2.qds.QDataSet, org.das2.qds.QDataSet)'>@see</a>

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


# saferName

java.lang.String saferName( java.lang.String suggest )

extra spaces and pipes cause problems in the Operations text field.  Provide so that data sources can provide
 safer names, while we test safe-name requirements on a broader test set.  Use of this method will allow us to see
 where changes are needed.  TODO: where is this used?

### Parameters:
suggest - a name, possibly containing pipes (|)

### Returns:
java.lang.String ???<COMMENT>???


# isSafeName

boolean isSafeName( java.lang.String name )

returns true if the name is a Java-style identifier, starting
 with one of a-z, A-Z, or _; followed by a-z, A-Z, 0-9, or _; and
 note that only ASCII characters are allowed.

### Parameters:
name - 

### Returns:
boolean ???<COMMENT>???


# safeName

java.lang.String safeName( java.lang.String suggest )

made a Java-style identifier from the provided string
 See Autoplot/src/scripts/safeName.jy which demonstrates this.

### Parameters:
suggest - a name, possibly containing spaces and illegal characters

### Returns:
java.lang.String ???<COMMENT>???


# transpose

QDataSet transpose( QDataSet ds )

transpose the rank 2 dataset.  result[i,j]= ds[j,i] for each i,j.

### Parameters:
ds - rank 2 dataset

### Returns:
QDataSet ???<COMMENT>???


# transpose

QDataSet transpose( java.lang.Object ds )



### Parameters:

### Returns:
QDataSet ???<COMMENT>???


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


