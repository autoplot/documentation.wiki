# org.das2.qds.SubsetDataSetExtracts a subset of the source dataset by using a rank 1 subset of indeces on each index.
SubsetDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> source )
create a subSetDataSet for the source, which is read for applyIndex calls
 which reduce each index.

***
<a name="applyIndex"></a>
# applyIndex
applyIndex( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> idim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> idx ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

apply the subset indexes to a given dimension.  For example,
 if a=[10,20,30,40] then applyIndex( 0, [1,2] ) would result in [20,30].

### Parameters:
idim - a int
<br>idx - the rank 1 index list, for example from where on a rank 1 dataset.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=applyIndex&unscoped_q=applyIndex">[search for examples]</a>

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> k ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="parseIndices"></a>
# parseIndices
parseIndices( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dimlen ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

parse the string spec into a list of indices.  The spec is a 
 comma-delineated list containing any combination of:<ul>
 <li>index, with negative indices relative to the end.
 <li>start:stop, with stop exclusive.
 <li>start:stop:stride, incrementing stride elements, including negative.
 <li>start-stopInclusive, where the trailing index is also included.
 </ul>
 If the spec starts with ~, then these indices are removed. For example:<ul>
 <li>~5, remove the 5th index.
 <li>~15:20, remove the 5 indices starting at 15.
 <li>~-1, remove the last index.
 </ul>
 Note if invert is present, then the indices cannot be reversed.

### Parameters:
spec - a String
<br>dimlen - a int

### Returns:
the list of integers.

<a href="https://github.com/autoplot/dev/search?q=parseIndices&unscoped_q=parseIndices">[search for examples]</a>

***
<a name="property"></a>
# property
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; Object



### Parameters:
name - a String
<br>i - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=property&unscoped_q=property">[search for examples]</a>

property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object<br>
***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="value"></a>
# value
value(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
