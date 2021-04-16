# org.das2.qds.TrimStrideWrapperWraps rank N qube dataset to present a dataset with the same rank that is a subset of
 wrapped dataset.

 Note this was used before trim() was a native operator for datasets, and it
 should be used when the zeroth dimension is trimmed with stride==1.
TrimStrideWrapper( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds )
construct a wrapper with no trimming by default.  setTrim is
 called to trim a dimension.

***
<a name="length"></a>
# length
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> k ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
i - a int
<br>j - a int
<br>k - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="property"></a>
# property
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object



### Parameters:
name - a String

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=property&unscoped_q=property">[search for examples]</a>

***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="setTrim"></a>
# setTrim
setTrim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> stop, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

trim the dimension.  Null indexes indicate the default should be 
 used.  Negative indeces are relative to the length of the dimension.

### Parameters:
dim - the index, between 0 and rank.
<br>start - index to start from, null for 0, or negative.
<br>stop - exclusive index to end from, null for qube[dim], or negative.
<br>stride - the step size, or null for 1.  TODO: I doubt this can be negative, but this needs verification.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTrim&unscoped_q=setTrim">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i0 - a int
<br>i1 - a int
<br>i2 - a int
<br>i3 - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
