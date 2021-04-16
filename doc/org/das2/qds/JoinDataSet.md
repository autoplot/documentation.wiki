# org.das2.qds.JoinDataSetCreate a higher rank dataset with dim 0 being a JOIN dimension.  Join implies
 that the joined datasets occupy the same physical dimension, and this can
 be thought of as the "array of" index.  Note DEPEND_0 is treated as a
 special case of join.
 Note this dataset is mutable, and clients should not mutate it once the reference is made public.
JoinDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank )
Creates a new instance of JoinDataSet

JoinDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1 )
create a new JoinDataSet, and join the first dataset.
<blockquote><pre>
ds1= Ops.rand(30);
jds= new JoinDataSet( ds1 );
assert( ds1.rank()==1 );
assert( jds.rank()==2 );
assert( jds.slice(0).equals(ds1) );
</pre></blockquote>

***
<a name="copy"></a>
# copy
copy( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/JoinDataSet.html">org.das2.qds.JoinDataSet</a> joinDataSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/JoinDataSet.html">org.das2.qds.JoinDataSet</a>

copy the JoinDataSet without copying each dataset it contains.

### Parameters:
joinDataSet - another JoinDataSet

### Returns:
a copy of the dataset.

<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="deepCopy"></a>
# <del>deepCopy</del>
Deprecated: see WritableJoinDataSet
***
<a name="join"></a>
# join
join( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the dataset to this set of joined datasets.

### Parameters:
ds - rank N-1 dataset where N is the rank of this JoinDataSet.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=join&unscoped_q=join">[search for examples]</a>

join( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="joinAll"></a>
# joinAll
joinAll( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/JoinDataSet.html">org.das2.qds.JoinDataSet</a> ds1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy all the records into this JoinDataSet.  Note this is
 a shallow copy, and changes to one of the element datasets is visible
 in both JoinDataSets.
 TODO: this is probably under implemented, for example element properties.

### Parameters:
ds1 - a JoinDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=joinAll&unscoped_q=joinAll">[search for examples]</a>

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="property"></a>
# property
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; Object



### Parameters:
name - a String
<br>i0 - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=property&unscoped_q=property">[search for examples]</a>

property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object<br>
***
<a name="putProperty"></a>
# putProperty
putProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

We override putProperty here because we remove the JOIN_0 if DEPEND_0 is set.

### Parameters:
name - a String
<br>value - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">[search for examples]</a>

***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="slice"></a>
# slice
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> idx ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

slice the dataset by returning the joined dataset at this index.  If the
 dataset is a MutablePropertiesDataSet, then add the properties of this
 join dataset to it.  The result is made a mutable properties dataset if it 
 is not already, the danger here is that we may mutate the original data.
 Capabilities will fix this.

### Parameters:
idx - the index for the slice

### Returns:
the rank N-1 slice at the position.

<a href="https://github.com/autoplot/dev/search?q=slice&unscoped_q=slice">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> imin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> imax ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/JoinDataSet.html">org.das2.qds.JoinDataSet</a>



### Parameters:
imin - a int
<br>imax - a int

### Returns:
org.das2.qds.JoinDataSet


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i0 - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
