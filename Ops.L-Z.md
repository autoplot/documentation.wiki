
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


# normalize

QDataSet normalize( QDataSet ds )

normalize the data so that the max is 1, where we normalize by the biggest

### Parameters:
ds - 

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


# polarToCartesian

QDataSet polarToCartesian( QDataSet ds )

converts a rank 2 bundle of polar data, where ds[:,0] are the radii and ds[:,1] 
 are the angles.  Any additional bundled datasets are left alone.

### Parameters:
ds - 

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


# reduceBins

QDataSet reduceBins( QDataSet dep1 )

reduce each bin to its center.  If the spacing is
 log, then geometric centers are used.

### Parameters:
dep1 - rank 2 [N,2] bins dataset, where bins are min,max boundaries.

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


# removeFill

WritableDataSet removeFill( QDataSet ds )

remove the fill values from the rank 1 dataset, returning a smaller dataset.
 This was introduced to support the mash-up dialog.

### Parameters:
ds - 

### Returns:
WritableDataSet ???<COMMENT>???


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


# ripplesSpectrogramTimeSeries

QDataSet ripplesSpectrogramTimeSeries( int len )

return fake position data for testing
 result is rank 2 bundle [len,27]

### Parameters:
len - the number of records

### Returns:
QDataSet ???<COMMENT>???


# ripplesTimeSeries

QDataSet ripplesTimeSeries( int len )

return fake rank 1 data timeseries for testing

### Parameters:
len - number of records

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


# ripplesWaveformTimeSeries

QDataSet ripplesWaveformTimeSeries( int len )

return fake waveform data for testing
 result is rank 2 bundle [len,512]

### Parameters:
len - number of 512-element waveforms.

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


# safeName

java.lang.String safeName( java.lang.String suggest )

made a Java-style identifier from the provided string
 See Autoplot/src/scripts/safeName.jy which demonstrates this.

### Parameters:
suggest - a name, possibly containing spaces and illegal characters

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


# sawtooth

QDataSet sawtooth( QDataSet t )

generates a sawtooth from the tags, where a peak occurs with a period 2*PI.
 All values of T should be ge zero.  TODO: I think there should be a modp 
 function that is always positive. (-93 % 10 &rarr;7 though...)

### Parameters:
t - the independent values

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


# slices

QDataSet slices( QDataSet ds, java.lang.Object[] args )

slice each dimension in one call, so that chaining isn't required to slice multiple dimensions at once.

### Parameters:
ds - the dataset
<br>args - varargs list of integers that are slice indeces, or "" or ":" to mean don't slice

### Returns:
QDataSet ???<COMMENT>???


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


# square

QDataSet square( QDataSet t )

generates a square from the tags, where a the signal is 1 from 0-PI, 0 from PI-2*PI, etc.

### Parameters:
t - the independent values.

### Returns:
QDataSet ???<COMMENT>???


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


# timegen

QDataSet timegen( java.lang.String baseTime, java.lang.String cadence, int len0 )

returns rank 1 dataset with values that are times.

### Parameters:
baseTime - e.g. "2003-02-04T00:00"
<br>cadence - e.g. "4.3 sec" "1 day"
<br>len0 - the number of elements.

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


# windowFunction

QDataSet windowFunction( org.das2.qds.ops.Ops.FFTFilterType filt, int len )

return a dataset for the given filter type.  The result will be rank 1 and length len.

### Parameters:
filt - the type of the window.
<br>len - the length of the window.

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


