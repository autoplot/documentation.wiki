***
<a name="hanning"></a>
# hanning
hanning( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Apply Hanning (Hann) windows to the data to prepare for FFT.  The 
 data is reformed into a rank 2 dataset [N,len].  Hanning windows taper 
 the ends of the interval to remove noise caused by the discontinuity.
 This is deprecated, and windowFunction should be used.

### Parameters:
ds - a QDataSet
<br>len - a int

### Returns:
data[N,len] with the hanning window applied.
### See Also:
<a href='Ops_w.md#windowFunction'>windowFunction(org.das2.qds.ops.Ops.FFTFilterType, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hanning&unscoped_q=hanning">[search for examples]</a>

***
<a name="hashcodes"></a>
# hashcodes
hashcodes( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a rank 1 hashcodes of each record the dataset, with one hashcodes value for each record.  The 
 value of hashcodes should repeat if the record repeats.  
 
 NOTE: This is under-implemented and should not be used
 without understanding the code.

### Parameters:
ds - dataset with rank greater than 0.

### Returns:
rank 1 dataset.

<a href="https://github.com/autoplot/dev/search?q=hashcodes&unscoped_q=hashcodes">[search for examples]</a>

***
<a name="hilbert"></a>
# hilbert
hilbert( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Perform the Hilbert function on the rank 1 dataset, similar to
 the hilbert function in IDL and Matlab.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
ds[n,2], complex array
### See Also:
<a href='Ops_h.md#hilbert'>hilbert(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hilbert&unscoped_q=hilbert">[search for examples]</a>

***
<a name="hilbertSciPy"></a>
# hilbertSciPy
hilbertSciPy( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Perform the Hilbert function on the rank 1 dataset, similar to
 the scipy.signal.hilbert function in SciPy.  The result is
 form differently than hilbert.

### Parameters:
ds - rank 1 dataset of length n.

### Returns:
ds[n,2], complex array
### See Also:
<a href='Ops_h.md#hilbert'>hilbert(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=hilbertSciPy&unscoped_q=hilbertSciPy">[search for examples]</a>

***
<a name="histogram"></a>
# histogram
histogram( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> binSize ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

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

<a href="https://github.com/autoplot/dev/search?q=histogram&unscoped_q=histogram">[search for examples]</a>

histogram( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> min, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> max, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> binsize ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
histogram( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> binsize ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
histogram( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> binCount ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="histogram2d"></a>
# histogram2d
histogram2d( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> bins, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xrange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yrange ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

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
<a href='Ops_h.md#histogram'>histogram(QDataSet, double, double, double)</a> <br>
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/das2/qds/util/Reduction_h.md#histogram2D'>org.das2.qds.util.Reduction#histogram2D(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=histogram2d&unscoped_q=histogram2d">[search for examples]</a>

