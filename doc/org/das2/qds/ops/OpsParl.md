# org.das2.qds.ops.OpsParl
***
<a name="applyBinaryOp"></a>
# applyBinaryOp
applyBinaryOp( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/ops/OpsParl/BinaryOp.html">org.das2.qds.ops.OpsParl.BinaryOp</a> op ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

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

<a href="https://github.com/autoplot/dev/search?q=applyBinaryOp&unscoped_q=applyBinaryOp">[search for examples]</a>

***
<a name="applyBinaryOpNoIter"></a>
# applyBinaryOpNoIter
applyBinaryOpNoIter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/ops/OpsParl/BinaryOp.html">org.das2.qds.ops.OpsParl.BinaryOp</a> op ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

apply the binary operator element-for-element of the two datasets, minding
 dataset geometry, fill values, etc.  The two datasets are coerced to
 compatible geometry, if possible (e.g.Temperature[Time]+2deg), using 
 CoerceUtil.coerce.  Structural metadata such as DEPEND_0 are preserved 
 where this is reasonable, and dimensional metadata such as UNITS are
 dropped.
 
 This implementation avoids the use of DataSetIterators, which have been
 shown to be slow.  (But it's not known why.)

### Parameters:
ds1 - the first argument
<br>ds2 - the second argument
<br>op - binary operation for each pair of elements

### Returns:
the result with the same geometry as the pair.

<a href="https://github.com/autoplot/dev/search?q=applyBinaryOpNoIter&unscoped_q=applyBinaryOpNoIter">[search for examples]</a>

***
<a name="applyBinaryOpParl"></a>
# applyBinaryOpParl
applyBinaryOpParl( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/ops/OpsParl/BinaryOp.html">org.das2.qds.ops.OpsParl.BinaryOp</a> op ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

apply the binary operator element-for-element of the two datasets, minding
 dataset geometry, fill values, etc.  The two datasets are coerced to
 compatible geometry, if possible (e.g.Temperature[Time]+2deg), using 
 CoerceUtil.coerce.  Structural metadata such as DEPEND_0 are preserved 
 where this is reasonable, and dimensional metadata such as UNITS are
 dropped.
 
 This implementation runs the trivially parallelizable task on separate 
 threads.

### Parameters:
ds1 - the first argument
<br>ds2 - the second argument
<br>op - binary operation for each pair of elements

### Returns:
the result with the same geometry as the pair.

<a href="https://github.com/autoplot/dev/search?q=applyBinaryOpParl&unscoped_q=applyBinaryOpParl">[search for examples]</a>

***
<a name="eq"></a>
# eq
eq( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
rank n or m dataset.

<a href="https://github.com/autoplot/dev/search?q=eq&unscoped_q=eq">[search for examples]</a>

***
<a name="eq_noiter"></a>
# eq_noiter
eq_noiter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
rank n or m dataset.

<a href="https://github.com/autoplot/dev/search?q=eq_noiter&unscoped_q=eq_noiter">[search for examples]</a>

***
<a name="eq_parl"></a>
# eq_parl
eq_parl( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
rank n or m dataset.

<a href="https://github.com/autoplot/dev/search?q=eq_parl&unscoped_q=eq_parl">[search for examples]</a>

