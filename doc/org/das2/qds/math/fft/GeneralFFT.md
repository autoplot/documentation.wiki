# org.das2.qds.math.fft.GeneralFFTProvides forward and reverse FFT methods for any number of elements.  The FFTs
 are implemented using a modified version of the jnt.FFT package from NIST.  This
 version operates on ComplexArray objects that may be backed by das2 data sets
 avoiding unnecessary copies.
GeneralFFT( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> doublePrecision, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> real )
Initialize the FFT object by constructing wave tables that can be repeatly used.

***
<a name="invTransform"></a>
# invTransform
invTransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

perform the inverse transform on the array in situ.

### Parameters:
data - a ComplexArray.Double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=invTransform&unscoped_q=invTransform">[search for examples]</a>

invTransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Float.html">org.das2.qds.math.fft.ComplexArray.Float</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="newDoubleFFT"></a>
# newDoubleFFT
newDoubleFFT( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a>

creates an FFT object that operates on a ComplexArray.Double of n elements.

### Parameters:
n - a int

### Returns:
org.das2.qds.math.fft.GeneralFFT


<a href="https://github.com/autoplot/dev/search?q=newDoubleFFT&unscoped_q=newDoubleFFT">[search for examples]</a>

***
<a name="newFloatFFT"></a>
# newFloatFFT
newFloatFFT( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a>

creates an FFT object that operates on a ComplexArray.Float of n elements.

### Parameters:
n - a int

### Returns:
org.das2.qds.math.fft.GeneralFFT


<a href="https://github.com/autoplot/dev/search?q=newFloatFFT&unscoped_q=newFloatFFT">[search for examples]</a>

***
<a name="size"></a>
# size
size(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of points in the fft.

### Returns:
the number of points in the fft.

<a href="https://github.com/autoplot/dev/search?q=size&unscoped_q=size">[search for examples]</a>

***
<a name="transform"></a>
# transform
transform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

perform the forward transform on the array in situ.

### Parameters:
data - a ComplexArray.Double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=transform&unscoped_q=transform">[search for examples]</a>

transform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Float.html">org.das2.qds.math.fft.ComplexArray.Float</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
