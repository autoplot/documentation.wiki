***
<a name="polarToCartesian"></a>
# polarToCartesian
polarToCartesian( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

converts a rank 2 bundle of polar data, where ds[:,0] are the radii and ds[:,1] 
 are the angles.  Any additional bundled datasets are left alone.

### Parameters:
ds - a QDataSet

### Returns:
bundle of X, Y, and remaining data.

<a href="https://github.com/autoplot/dev/search?q=polarToCartesian&unscoped_q=polarToCartesian">[search for examples]</a>

***
<a name="pow"></a>
# pow
pow( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> pow ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise pow (** in FORTRAN, ^ in IDL) of two datasets with the compatible
 geometry.

### Parameters:
ds1 - the base
<br>pow - the exponent

### Returns:
the value ds1**pow

<a href="https://github.com/autoplot/dev/search?q=pow&unscoped_q=pow">[search for examples]</a>

pow( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a><br>
pow( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
pow( Object ds1, Object pow ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="putBundleProperty"></a>
# putBundleProperty
putBundleProperty( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

Like putIndexedProperty, but manages the bundle for the client.  This
 was introduced to make it easier to work with bundles.  This
 converts types often seen in Jython and Java codes to the correct type.  For
 example,  ds= putBundleProperty( ds, 'UNITS', 0, 'seconds since 2012-01-01').  
 The dataset may be copied to make it mutable. If the bundle descriptor dataset 
 is not found, it is added, making the rank 2 dataset a bundle.

### Parameters:
ds - the rank 1 or rank 2 bundle dataset to which the property is to be set.
<br>name - the property name
<br>index - the property index
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.

<a href="https://github.com/autoplot/dev/search?q=putBundleProperty&unscoped_q=putBundleProperty">[search for examples]</a>

***
<a name="putIndexedProperty"></a>
# putIndexedProperty
putIndexedProperty( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

Like putProperty, but this inserts the value at the index.  This
 was introduced to make it easier to work with bundles.  This
 converts types often seen in Jython and Java codes to the correct type.  For
 example,  bds= putProperty( bds, 'UNITS', 0, 'seconds since 2012-01-01').  
 The dataset may be copied to make it mutable.

### Parameters:
ds - the dataset to which the property is to be set.
<br>name - the property name
<br>index - the property index
<br>value - the property value, which can converted to the proper type.

### Returns:
the dataset, possibly converted to a mutable dataset.

<a href="https://github.com/autoplot/dev/search?q=putIndexedProperty&unscoped_q=putIndexedProperty">[search for examples]</a>

***
<a name="putProperty"></a>
# putProperty
putProperty( Object ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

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
the dataset, possibly converted to a mutable dataset.

<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">[search for examples]</a>

putProperty( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a><br>
***
<a name="putValues"></a>
# putValues
putValues( Object ds, Object indeces, Object values ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a>



### Parameters:
ds - a Object
<br>indeces - a Object
<br>values - a Object

### Returns:
org.das2.qds.WritableDataSet


<a href="https://github.com/autoplot/dev/search?q=putValues&unscoped_q=putValues">[search for examples]</a>

putValues( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> indeces, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a><br>
