# org.das2.qds.math.fft.jnt.RealDoubleFFT_EvenComputes FFT's of real, double precision data when n is even, by
 computing complex FFT.
RealDoubleFFT_Even( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n )
Create an FFT for transforming n points of real, double precision data.

***
<a name="backtransform"></a>
# backtransform
backtransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Compute the (unnomalized) inverse FFT of data, leaving it in place.

### Parameters:
data - a ComplexArray.Double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=backtransform&unscoped_q=backtransform">[search for examples]</a>

backtransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="inverse"></a>
# inverse
inverse( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Compute the (nomalized) inverse FFT of data, leaving it in place.

### Parameters:
data - a ComplexArray.Double
<br>i0 - a int
<br>stride - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=inverse&unscoped_q=inverse">[search for examples]</a>

inverse( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="normalization"></a>
# normalization
normalization(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Return the normalization factor.  
 Multiply the elements of the backtransform'ed data to get the normalized inverse.

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=normalization&unscoped_q=normalization">[search for examples]</a>

***
<a name="toWraparoundOrder"></a>
# toWraparoundOrder
toWraparoundOrder( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a>

Return data in wraparound order.
 i0 and stride are used to traverse data; the new array is in 
 packed (i0=0, stride=1) format.

### Parameters:
data - a ComplexArray.Double

### Returns:
org.das2.qds.math.fft.ComplexArray.Double

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/<a href="package-summary/html.md#wraparound">wraparound format</A>'><a href="package-summary.html#wraparound">wraparound format</A></a> <br>

<a href="https://github.com/autoplot/dev/search?q=toWraparoundOrder&unscoped_q=toWraparoundOrder">[search for examples]</a>

toWraparoundOrder( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="transform"></a>
# transform
transform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Compute the Fast Fourier Transform of data leaving the result in data.

### Parameters:
data - a ComplexArray.Double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=transform&unscoped_q=transform">[search for examples]</a>

transform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
