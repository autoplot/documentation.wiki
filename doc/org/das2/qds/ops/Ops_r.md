***
<a name="rand"></a>
# <del>rand</del>
Deprecated: use randu instead
rand( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
rand( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
rand( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="randn"></a>
# randn
randn(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a rank 0 dataset of random numbers of a Gaussian (normal) distribution.

### Returns:
a rank 0 dataset of random numbers of a Gaussian (normal) distribution.

<a href="https://github.com/autoplot/dev/search?q=randn&unscoped_q=randn">[search for examples]</a>

randn( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randn( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randn( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randn( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="randomSeed"></a>
# randomSeed
randomSeed(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

restart the random sequence used by randu and randn.  Note if there
 if there are multiple threads using random functions, this becomes 
 unpredictable.

### Returns:
the seed is returned.

<a href="https://github.com/autoplot/dev/search?q=randomSeed&unscoped_q=randomSeed">[search for examples]</a>

randomSeed( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a><br>
***
<a name="randomn"></a>
# randomn
randomn( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns a rank 0 dataset of random numbers of a Gaussian (normal) distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)
 System.currentTimeMillis() may be used for the seed.

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
rank 0 dataset

<a href="https://github.com/autoplot/dev/search?q=randomn&unscoped_q=randomn">[search for examples]</a>

randomn( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomn( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomn( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomn( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="randomu"></a>
# randomu
randomu( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns a rank 0 dataset of random numbers of a uniform distribution.
 System.currentTimeMillis() may be used for the seed.  Note this is unlike
 the IDL randomn function because the seed is not modified.  (Any long parameter in Jython
 and Java is read-only.)

### Parameters:
seed - basis for the random number (which will not be modified).

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

<a href="https://github.com/autoplot/dev/search?q=randomu&unscoped_q=randomu">[search for examples]</a>

randomu( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomu( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomu( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randomu( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> seed, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="randu"></a>
# randu
randu(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

### Returns:
a rank 0 dataset of random uniform numbers from 0 to 1 but not including 1.

<a href="https://github.com/autoplot/dev/search?q=randu&unscoped_q=randu">[search for examples]</a>

randu( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randu( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randu( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
randu( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="rebundle"></a>
# rebundle
rebundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> bundle1, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> names ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

unbundle the names from the bundle, and rebundle them in the order 
 specified.

### Parameters:
bundle1 - a bundle of datasets
<br>names - the bundled dataset names

### Returns:
the new bundle
### See Also:
<a href='Ops_u.md#unbundle'>unbundle(QDataSet, java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=rebundle&unscoped_q=rebundle">[search for examples]</a>

rebundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> bundle1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ii ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="reduceBins"></a>
# reduceBins
reduceBins( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dep1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

reduce each bin to its center.  If the spacing is
 log, then geometric centers are used.

### Parameters:
dep1 - rank 2 [N,2] bins dataset, where bins are min,max boundaries.

### Returns:
rank 1 N element dataset

<a href="https://github.com/autoplot/dev/search?q=reduceBins&unscoped_q=reduceBins">[search for examples]</a>

***
<a name="reduceMax"></a>
# reduceMax
reduceMax( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

reduce the dataset's rank by reporting the max of all the elements along a dimension.
 Only QUBEs are supported presently.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 dataset.

<a href="https://github.com/autoplot/dev/search?q=reduceMax&unscoped_q=reduceMax">[search for examples]</a>

reduceMax( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="reduceMean"></a>
# reduceMean
reduceMean( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

reduce the dataset's rank by reporting the mean of all the elements along a dimension.
 Only QUBEs are supported presently.  Note this does not contain code that would remove
 large offsets from zero when making the average, so the number of points is limited.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 qube dataset.

<a href="https://github.com/autoplot/dev/search?q=reduceMean&unscoped_q=reduceMean">[search for examples]</a>

reduceMean( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="reduceMedian"></a>
# reduceMedian
reduceMedian( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

reduce the dataset's rank by reporting the median of all the elements along a dimension.
 Only QUBEs are supported presently.  Note the weights reported are the totals of the data going in to each
 median, typically the number of measurements compared (when all weights are 0 or 1).

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.
<br>mon - progress monitor.

### Returns:
rank N-1 qube dataset

<a href="https://github.com/autoplot/dev/search?q=reduceMedian&unscoped_q=reduceMedian">[search for examples]</a>

***
<a name="reduceMin"></a>
# reduceMin
reduceMin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
ds - a QDataSet
<br>dim - a int

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=reduceMin&unscoped_q=reduceMin">[search for examples]</a>

reduceMin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="reduceSum"></a>
# reduceSum
reduceSum( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

reduce the dataset's rank by reporting the sum of all the valid elements along a dimension.  The property 
 "WEIGHTS" will contain the sum of the weights.
 Only QUBEs are supported presently.  This is like the function "total," but skips invalid values.

### Parameters:
ds - rank N qube dataset.
<br>dim - zero-based index number.

### Returns:
rank N-1 dataset.
### See Also:
<a href='Ops_t.md#total'>total(QDataSet, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=reduceSum&unscoped_q=reduceSum">[search for examples]</a>

***
<a name="reform"></a>
# reform
reform( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Reshape the dataset to remove the first dimension with length 1, reducing
 its rank by 1.  Dependencies are also preserved.  If no indeces are found, then the dataset is returned.

### Parameters:
ds - rank N dataset

### Returns:
the dataset, or rank N-1 dataset with the first 1-element dimension removed.

<a href="https://github.com/autoplot/dev/search?q=reform&unscoped_q=reform">[search for examples]</a>

reform( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nrec, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
reform( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
reform( Object ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="removeFill"></a>
# removeFill
removeFill( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

remove the fill values from the rank 1 dataset, returning a smaller dataset.
 This was introduced to support the mash-up dialog.

### Parameters:
ds - a QDataSet

### Returns:
dataset with the values removed.

<a href="https://github.com/autoplot/dev/search?q=removeFill&unscoped_q=removeFill">[search for examples]</a>

***
<a name="removeIndeces"></a>
# removeIndeces
removeIndeces( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vv, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> indeces ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

remove the data at the indeces from the rank 1 dataset.  This can be
 used for example like so:
 <pre>
 
 ds= ripples(20)
 ds= removeIndeces( ds, where( valid(ds).eq(0) ) )
 print ds.length()
 
 </pre>

### Parameters:
vv - a rank 1 dataset
<br>indeces - the indeces to remove.

### Returns:
a dataset with the values removed.
### See Also:
<a href='https://github.com/autoplot/dev/blob/master/rfe/20190208/demoRemoveIndeces.jy'>https://github.com/autoplot/dev/blob/master/rfe/20190208/demoRemoveIndeces.jy</a> <br>
<a href='Ops_r.md#removeValues'>removeValues(QDataSet, QDataSet)</a> which inserts fill.<br>
<a href='Ops_w.md#where'>where(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=removeIndeces&unscoped_q=removeIndeces">[search for examples]</a>

***
<a name="removeValues"></a>
# removeValues
removeValues( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> indeces ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

put fill data for these indeces

### Parameters:
ds - the rank 1 or greater dataset
<br>indeces - rank 1 indeces when ds is rank 1, or rank 2 [:,m] indeces for a rank m dataset.

### Returns:
the dataset with the data at the indeces made invalid.
### See Also:
<a href='Ops_p.md#putValues'>putValues(QDataSet, QDataSet, QDataSet)</a> <br>
<a href='Ops_w.md#where'>where(QDataSet)</a> <br>
<a href='Ops_r.md#removeIndeces'>removeIndeces(QDataSet, QDataSet)</a> which copies the data to remove the indeces.<br>

<a href="https://github.com/autoplot/dev/search?q=removeValues&unscoped_q=removeValues">[search for examples]</a>

removeValues( Object ds, Object indeces ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
***
<a name="removeValuesGreaterThan"></a>
# removeValuesGreaterThan
removeValuesGreaterThan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

remove values in the dataset which are greater than the value.  
 This is a convenient method for the common case where we want to
 filter data by values within the data, introduced to support
 the data mash up dialog.

### Parameters:
ds - rank N dataset
<br>v - the value, a rank 0 scalar or dataset with compatible geometry

### Returns:
the dataset with these

<a href="https://github.com/autoplot/dev/search?q=removeValuesGreaterThan&unscoped_q=removeValuesGreaterThan">[search for examples]</a>

removeValuesGreaterThan( Object ds, Object v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
***
<a name="removeValuesLessThan"></a>
# removeValuesLessThan
removeValuesLessThan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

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

<a href="https://github.com/autoplot/dev/search?q=removeValuesLessThan&unscoped_q=removeValuesLessThan">[search for examples]</a>

removeValuesLessThan( Object ds, Object v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
***
<a name="replicate"></a>
# replicate
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/short.html">short</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>

returns rank 1 dataset with value

### Parameters:
val - fill the dataset with this value.
<br>len0 - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=replicate&unscoped_q=replicate">[search for examples]</a>

replicate( <a href="https://docs.oracle.com/javase/9/docs/api/short.html">short</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/short.html">short</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
replicate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a><br>
replicate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> val, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a><br>
***
<a name="rescale"></a>
# rescale
rescale( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> min, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> max ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

calculate the range of data, then rescale it so that the smallest
 values becomes min and the largest values becomes max.

### Parameters:
data - rank 1 dataset (TODO: easily modify this to support rank N)
<br>min - rank 0 min
<br>max - rank 0 max

### Returns:
rescaled data.

<a href="https://github.com/autoplot/dev/search?q=rescale&unscoped_q=rescale">[search for examples]</a>

***
<a name="rescaleRange"></a>
# rescaleRange
rescaleRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dr, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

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

<a href="https://github.com/autoplot/dev/search?q=rescaleRange&unscoped_q=rescaleRange">[search for examples]</a>

***
<a name="rescaleRangeLogLin"></a>
# rescaleRangeLogLin
rescaleRangeLogLin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dr, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

like rescaleRange, but look at log/lin flag.

### Parameters:
dr - a QDataSet
<br>min - a double
<br>max - a double

### Returns:
two-element rank 1 QDataSet
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/QDataSet_S.md#SCALE_TYPE'>QDataSet#SCALE_TYPE</a> <br>

<a href="https://github.com/autoplot/dev/search?q=rescaleRangeLogLin&unscoped_q=rescaleRangeLogLin">[search for examples]</a>

***
<a name="reverse"></a>
# reverse
reverse( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns the reverse of the rank 1 dataset.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=reverse&unscoped_q=reverse">[search for examples]</a>

reverse( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="rgbColorDataset"></a>
# rgbColorDataset
rgbColorDataset( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> red, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> green, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> blue ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

create a dataset of RGB colors.  The output is
 int(red)*256*256 + int(green)*256 + int(blue)
 with the units of Units.rgbColor

### Parameters:
red - the red component, from 0 to 255
<br>green - the green component, from 0 to 255
<br>blue - the blue component, from 0 to 255

### Returns:
the rgb encoded colors.

<a href="https://github.com/autoplot/dev/search?q=rgbColorDataset&unscoped_q=rgbColorDataset">[search for examples]</a>

***
<a name="ripples"></a>
# ripples
ripples( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

rank 1 dataset for demos and testing.

### Parameters:
len0 - number of elements in the first index

### Returns:
rank 1 dataset for demos and testing.

<a href="https://github.com/autoplot/dev/search?q=ripples&unscoped_q=ripples">[search for examples]</a>

ripples( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
ripples( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
ripples( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="ripplesJoinSpectrogramTimeSeries"></a>
# ripplesJoinSpectrogramTimeSeries
ripplesJoinSpectrogramTimeSeries( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return fake position data for testing
 result is rank 3 bundle [3,len/3,27*]

### Parameters:
len - the total number of records.

### Returns:
an example join spectrogram time series.
### See Also:
<a href='Schemes_i.md#irregularJoin'>Schemes#irregularJoin()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=ripplesJoinSpectrogramTimeSeries&unscoped_q=ripplesJoinSpectrogramTimeSeries">[search for examples]</a>

***
<a name="ripplesPitchAngleDistribution"></a>
# ripplesPitchAngleDistribution
ripplesPitchAngleDistribution(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return an example of a QDataSet containing a pitch angle distribution.  This is
 a rank 2 dataset with angle in radians for DEPEND_0 and radius for DEPEND_1.

### Returns:
an example pitch angle distribution.

<a href="https://github.com/autoplot/dev/search?q=ripplesPitchAngleDistribution&unscoped_q=ripplesPitchAngleDistribution">[search for examples]</a>

***
<a name="ripplesSpectrogramTimeSeries"></a>
# ripplesSpectrogramTimeSeries
ripplesSpectrogramTimeSeries( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return fake position data for testing
 result is rank 2 bundle [len,27]

### Parameters:
len - the number of records

### Returns:
fake position data for testing

<a href="https://github.com/autoplot/dev/search?q=ripplesSpectrogramTimeSeries&unscoped_q=ripplesSpectrogramTimeSeries">[search for examples]</a>

***
<a name="ripplesTimeSeries"></a>
# ripplesTimeSeries
ripplesTimeSeries( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return fake rank 1 data timeseries for testing

### Parameters:
len - number of records

### Returns:
fake rank 1 data timeseries for testing

<a href="https://github.com/autoplot/dev/search?q=ripplesTimeSeries&unscoped_q=ripplesTimeSeries">[search for examples]</a>

***
<a name="ripplesVectorTimeSeries"></a>
# ripplesVectorTimeSeries
ripplesVectorTimeSeries( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return fake position data for testing.
 result is rank 2 bundle [len,3]

### Parameters:
len - number of records

### Returns:
vector time series.

<a href="https://github.com/autoplot/dev/search?q=ripplesVectorTimeSeries&unscoped_q=ripplesVectorTimeSeries">[search for examples]</a>

***
<a name="ripplesWaveformTimeSeries"></a>
# ripplesWaveformTimeSeries
ripplesWaveformTimeSeries( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return fake waveform data for testing
 result is rank 2 bundle [len,512]

### Parameters:
len - number of 512-element waveforms.

### Returns:
rank 2 waveform

<a href="https://github.com/autoplot/dev/search?q=ripplesWaveformTimeSeries&unscoped_q=ripplesWaveformTimeSeries">[search for examples]</a>

***
<a name="round"></a>
# round
round( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise round function.  0.5 is round up.

### Parameters:
ds1 - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=round&unscoped_q=round">[search for examples]</a>

round( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
round( Object x ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
round( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ndigits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
round( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ndigits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
round( Object ds1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ndigits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
