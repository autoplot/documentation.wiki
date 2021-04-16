# org.das2.qds.SparseDataSetDataSet for storing sparse data.  This is used initially to describe bundles.
 This returns 0 where no data has been set.  For example,
<blockquote><pre>
sp= SparseDataSet.createQube([2,4])
sp[2,2]= 1
print sp[0,0]
</pre></blockquote>
***
<a name="createQube"></a>
# createQube
createQube( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/SparseDataSet.html">org.das2.qds.SparseDataSet</a>

create the qube dataset with the given dimensions.  This
 was introduced because setQube cannot be called from Jython scripts.

### Parameters:
qube - the index dimensions.

### Returns:
SparseDataSet with the given rank and dimensions based on qube.

<a href="https://github.com/autoplot/dev/search?q=createQube&unscoped_q=createQube">[search for examples]</a>

***
<a name="createRank"></a>
# createRank
createRank( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/SparseDataSet.html">org.das2.qds.SparseDataSet</a>

create the dataset with the given rank.  The length of any dimension is explicitly set with the setLength
 method or implicitly by the highest index assigned a value.  Note Jython scripts are unable to call the setLength method.

### Parameters:
rank - number of indeces

### Returns:
a dataset that is empty.
### See Also:
<a href='#createRankLen'>createRankLen(int, int)</a> <br>
<a href='#createQube'>createQube(int[])</a> <br>

<a href="https://github.com/autoplot/dev/search?q=createRank&unscoped_q=createRank">[search for examples]</a>

***
<a name="createRankLen"></a>
# createRankLen
createRankLen( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/SparseDataSet.html">org.das2.qds.SparseDataSet</a>

create the dataset with the given rank and initial length.  This
 was introduced because setLength cannot be called from Jython scripts.
 Each record will have length(i) based on the highest index assigned.

### Parameters:
rank - the result's rank.
<br>len0 - the number of records in the result.

### Returns:
SparseDataSet with the given rank.
### See Also:
<a href='#createQube'>createQube(int[])</a> <br>

<a href="https://github.com/autoplot/dev/search?q=createRankLen&unscoped_q=createRankLen">[search for examples]</a>

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="putValue"></a>
# putValue
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
d - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putValue&unscoped_q=putValue">[search for examples]</a>

putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="setLength"></a>
# setLength
setLength( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> length ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the length of the zeroth dimension.  Other dimensions have length set implicitly by the highest value set.
 If this is not set explicitly, then it will be implicit as well.

### Parameters:
length - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLength&unscoped_q=setLength">[search for examples]</a>

***
<a name="setQube"></a>
# setQube
setQube( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> qube ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

make this a qube dataset, where all the lengths are the same.

### Parameters:
qube - a int[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setQube&unscoped_q=setQube">[search for examples]</a>

***
<a name="value"></a>
# value
value(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
