***
<a name="labels"></a>
# <del>labels</del>
Deprecated: use labelsDataset
labels( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> labels ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="labelsDataset"></a>
# labelsDataset
labelsDataset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> labels, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> context ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

create a labels dataset for tagging rows of a dataset.  If the context
 has been used already, including "default", then the EnumerationUnit
 for the data will be preserved.  labelsDataset(['red','green','blue'],'default')
 will always return an equivalent (and comparable) result during a session.

 Example:
 <tt>dep1= labelsDataset( ['X','Y','Z'], 'GSM' )</tt>

### Parameters:
labels - array of string labels
<br>context - the namespace for the labels, to provide control over String&rarr;int mapping.

### Returns:
rank 1 QDataSet

<a href="https://github.com/autoplot/dev/search?q=labelsDataset&unscoped_q=labelsDataset">[search for examples]</a>

labelsDataset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> labels ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
labelsDataset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
labelsDataset( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> context ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="le"></a>
# le
le( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise function returns 1 where ds1&lt;=ds2.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=le&unscoped_q=le">[search for examples]</a>

le( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="lesserOf"></a>
# lesserOf
lesserOf( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise function returns the smaller of ds1 and ds2.
 If an element of ds1 or ds2 is fill, then the result is fill.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
the smaller of the two, in the units of ds1.

<a href="https://github.com/autoplot/dev/search?q=lesserOf&unscoped_q=lesserOf">[search for examples]</a>

lesserOf( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="link"></a>
# link
link( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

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

<a href="https://github.com/autoplot/dev/search?q=link&unscoped_q=link">[search for examples]</a>

link( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> y, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
link( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d0, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
link( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d0, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> d3, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
link( Object x, Object y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
link( Object x, Object y, Object z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
link( Object d0, Object d1, Object d2, Object z ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="linspace"></a>
# linspace
linspace( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a rank 1 dataset with <tt>len0</tt> linearly-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of linearly spaced data.

<a href="https://github.com/autoplot/dev/search?q=linspace&unscoped_q=linspace">[search for examples]</a>

linspace( Object omin, Object omax, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="log"></a>
# log
log( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise natural logarithm.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=log&unscoped_q=log">[search for examples]</a>

log( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
log( Object ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="log10"></a>
# log10
log10( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise base 10 logarithm.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=log10&unscoped_q=log10">[search for examples]</a>

log10( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
log10( Object ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="logspace"></a>
# logspace
logspace( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a rank 1 dataset with <tt>len0</tt> logarithmically-spaced values, the first
 is min and the last is max.

### Parameters:
min - double
<br>max - double
<br>len0 - number of elements in the result

### Returns:
rank 1 dataset of logarithmically spaced data.

<a href="https://github.com/autoplot/dev/search?q=logspace&unscoped_q=logspace">[search for examples]</a>

logspace( Object omin, Object omax, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="lonarr"></a>
# lonarr
lonarr( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

create a dataset filled with zeros, stored in 8-byte longs, suitable for
 storing cdf_tt2000 times..

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.
### See Also:
<a href='Ops_z.md#zeros'>zeros(int)</a> <br>
<a href='Ops_d.md#dblarr'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=lonarr&unscoped_q=lonarr">[search for examples]</a>

lonarr( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="lt"></a>
# lt
lt( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise function returns 1 where ds1&lt;ds2.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=lt&unscoped_q=lt">[search for examples]</a>

lt( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
