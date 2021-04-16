# org.das2.qds.IndexListDataSetIteratorIterator that uses a rank 2 list of indeces.  For example,
 to iterate over 10 points of a rank 2 dataset, this would be constructed
 with a dataset[10,2].
IndexListDataSetIterator( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> indeces )
Create the iterator

***
<a name="createEmptyDs"></a>
# createEmptyDs
createEmptyDs(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/DDataSet.html">org.das2.qds.DDataSet</a>



### Returns:
org.das2.qds.DDataSet


<a href="https://github.com/autoplot/dev/search?q=createEmptyDs&unscoped_q=createEmptyDs">[search for examples]</a>

***
<a name="getValue"></a>
# getValue
getValue( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

get the value from ds at the current iterator position.

### Parameters:
ds - a dataset with compatible geometry as the iterator's geometry.

### Returns:
the value of ds at the current iterator position.

<a href="https://github.com/autoplot/dev/search?q=getValue&unscoped_q=getValue">[search for examples]</a>

***
<a name="hasNext"></a>
# hasNext
hasNext(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hasNext&unscoped_q=hasNext">[search for examples]</a>

***
<a name="index"></a>
# index
index( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
dim - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=index&unscoped_q=index">[search for examples]</a>

***
<a name="length"></a>
# length
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
dim - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

***
<a name="next"></a>
# next
next(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=next&unscoped_q=next">[search for examples]</a>

***
<a name="putValue"></a>
# putValue
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/WritableDataSet.html">org.das2.qds.WritableDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

replace the value in ds at the current iterator position.

### Parameters:
ds - a writable dataset with compatible geometry as the iterator's geometry.
<br>v - the value to insert.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putValue&unscoped_q=putValue">[search for examples]</a>

***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

