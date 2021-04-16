# org.das2.qds.math.fft.ComplexArrayInterface for passing complex arrays to and from FFT routines.  The intent is
 that the complex array can be backed by data in any format.  Each elements is
 readable and writeable via get and set methods for the real and imaginary components.
ComplexArray( )


***
<a name="magnitude"></a>
# magnitude
magnitude( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> array ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

returns the magnitudes of each element in an array

### Parameters:
array - a ComplexArray.Double

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=magnitude&unscoped_q=magnitude">[search for examples]</a>

magnitude( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> array, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="magnitude2"></a>
# magnitude2
magnitude2( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> array, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

returns the magnitude of an element in an array.

### Parameters:
array - the complex array.
<br>i - the element index

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=magnitude2&unscoped_q=magnitude2">[search for examples]</a>

***
<a name="newArray"></a>
# newArray
newArray( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> real ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a>

Creates a new ComplexArray from an array of real numbers.  The complex
 components of each element in the resulting array is zero.

### Parameters:
real - a double[]

### Returns:
org.das2.qds.math.fft.ComplexArray.Double


<a href="https://github.com/autoplot/dev/search?q=newArray&unscoped_q=newArray">[search for examples]</a>

newArray( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> real, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> imag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a><br>
newArray( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> real ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Float.html">org.das2.qds.math.fft.ComplexArray.Float</a><br>
newArray( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> real, <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> imag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Float.html">org.das2.qds.math.fft.ComplexArray.Float</a><br>
***
<a name="newArrayCopy"></a>
# newArrayCopy
newArrayCopy( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> real ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a>

Creates a new ComplexArray from a float array representing real numbers, but
 copies the original array so that it is not modified.

### Parameters:
real - a double[]

### Returns:
org.das2.qds.math.fft.ComplexArray.Double


<a href="https://github.com/autoplot/dev/search?q=newArrayCopy&unscoped_q=newArrayCopy">[search for examples]</a>

***
<a name="realPart"></a>
# realPart
realPart( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> array ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

returns the real parts of each element in an array.

### Parameters:
array - a ComplexArray.Double

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=realPart&unscoped_q=realPart">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Float.html">org.das2.qds.math.fft.ComplexArray.Float</a> array ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

converts a ComplexArray into an array for debugging purposes.

### Parameters:
array - a ComplexArray.Float

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

toString( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a> array ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
