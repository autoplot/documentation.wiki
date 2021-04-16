# org.das2.qds.math.fft.jnt.ComplexDoubleFFT_MixedComputes FFT's of complex, double precision data of arbitrary length n.
 This class uses the Mixed Radix method; it has special methods to handle
 factors 2, 3, 4, 5, 6 and 7, as well as a general factor.
 <P>
 This method appears to be faster than the Radix2 method, when both methods apply,
 but requires extra storage (which ComplexDoubleFFT_Mixed manages itself).
 <P>
 See {@link ComplexDoubleFFT ComplexDoubleFFT} for details of data layout.
ComplexDoubleFFT_Mixed( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n )


***
<a name="backtransform"></a>
# backtransform
backtransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
data - a ComplexArray.Double
<br>i0 - a int
<br>stride - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=backtransform&unscoped_q=backtransform">[search for examples]</a>

***
<a name="transform"></a>
# transform
transform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> stride ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
data - a ComplexArray.Double
<br>i0 - a int
<br>stride - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=transform&unscoped_q=transform">[search for examples]</a>

