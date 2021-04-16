***
<a name="valid"></a>
# valid
valid( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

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
a rank N dataset with the same geometry, with zeros where the data
   is invalid and &gt;0 where the data is valid.

<a href="https://github.com/autoplot/dev/search?q=valid&unscoped_q=valid">[search for examples]</a>

***
<a name="variance"></a>
# variance
variance( Object o ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
o - a Object

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=variance&unscoped_q=variance">[search for examples]</a>

variance( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
