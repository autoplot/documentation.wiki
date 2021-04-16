***
<a name="ones"></a>
# ones
ones( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return new dataset filled with ones.

### Parameters:
len0 - the length of the first index.

### Returns:
dataset filled with ones.

<a href="https://github.com/autoplot/dev/search?q=ones&unscoped_q=ones">[search for examples]</a>

ones( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
ones( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
ones( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="or"></a>
# or
or( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise logical or function.  
 returns 1 where ds1 is non-zero or ds2 is non-zero.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

### See Also:
<a href='Ops_b.md#bitwiseOr'>bitwiseOr(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=or&unscoped_q=or">[search for examples]</a>

or( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="outerProduct"></a>
# outerProduct
outerProduct( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns outerProduct of two rank 1 datasets, a rank 2 dataset with 
 elements R[i,j]= ds1[i] * ds2[j].

### Parameters:
ds1 - rank 1 dataset length m.
<br>ds2 - rank 1 dataset of length n.

### Returns:
rank 2 dataset that is m by n.

<a href="https://github.com/autoplot/dev/search?q=outerProduct&unscoped_q=outerProduct">[search for examples]</a>

outerProduct( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="outerSum"></a>
# outerSum
outerSum( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns outerSum of two rank 1 datasets, a rank 2 dataset with
 elements R[i,j]= ds1[i] + ds2[j].

### Parameters:
ds1 - a rank 1 dataset of length m
<br>ds2 - a rank 1 dataset of length n

### Returns:
a rank 2 dataset[m,n]

<a href="https://github.com/autoplot/dev/search?q=outerSum&unscoped_q=outerSum">[search for examples]</a>

outerSum( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
