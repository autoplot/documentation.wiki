# org.das2.qds.math.matrix.CompositeMatrixAll of the elementary row and column operations are applied to both
 underlying matrices.  Reads are done from the first matrix.  Writes
 are not allowed (except those that are side effects of elementary
 matrix operations).
CompositeMatrix( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/matrix/Matrix.html">org.das2.qds.math.matrix.Matrix</a> m1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/matrix/Matrix.html">org.das2.qds.math.matrix.Matrix</a> m2 )


***
<a name="get"></a>
# get
get( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> col ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
row - a int
<br>col - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=get&unscoped_q=get">[search for examples]</a>

***
<a name="rowTimes"></a>
# rowTimes
rowTimes( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
row - a int
<br>s - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=rowTimes&unscoped_q=rowTimes">[search for examples]</a>

***
<a name="rowTimesAddTo"></a>
# rowTimesAddTo
rowTimesAddTo( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> srcRow, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dstRow ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
srcRow - a int
<br>s - a double
<br>dstRow - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=rowTimesAddTo&unscoped_q=rowTimesAddTo">[search for examples]</a>

***
<a name="set"></a>
# set
set( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> col, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
row - a int
<br>col - a int
<br>d - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=set&unscoped_q=set">[search for examples]</a>

***
<a name="swapRows"></a>
# swapRows
swapRows( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
row1 - a int
<br>row2 - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=swapRows&unscoped_q=swapRows">[search for examples]</a>

