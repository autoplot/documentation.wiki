# org.das2.qds.util.FFTUtilUtilities for FFT operations, such as getting the frequencies for each bin
 and fftPower.
FFTUtil( )


***
<a name="fft"></a>
# fft
fft( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> weights ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Perform the fft to get real and imaginary components for intervals.

### Parameters:
fft - FFT code to use, such as GeneralFFT.newDoubleFFT(len)
<br>vds - QDataSet rank 1 dataset with depend 0 units TimeLocationUnits.
<br>weights - QDataSet rank 1 dataset containing weights, as in hanning.  null indicates no weights.

### Returns:
the rank 2 FFT

<a href="https://github.com/autoplot/dev/search?q=fft&unscoped_q=fft">[search for examples]</a>

fft( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a><br>
***
<a name="fftPower"></a>
# fftPower
fftPower( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
fft - a GeneralFFT
<br>vds - a QDataSet

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=fftPower&unscoped_q=fftPower">[search for examples]</a>

fftPower( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> weights ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
fftPower( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> weights, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> powxTags ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getFrequencyDomainTags"></a>
# getFrequencyDomainTags
getFrequencyDomainTags( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> fs, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
fs - the sampling frequency
<br>size - the size of the time domain data.

### Returns:
the frequencies of the bins

<a href="https://github.com/autoplot/dev/search?q=getFrequencyDomainTags&unscoped_q=getFrequencyDomainTags">[search for examples]</a>

getFrequencyDomainTags( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> timeDomainTags ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getFrequencyDomainTagsForPower"></a>
# getFrequencyDomainTagsForPower
getFrequencyDomainTagsForPower( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dep0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

get the frequency tags, for use when calculating the power in each
 channel.  This removes the DC channel, and folds over the negative 
 frequencies.  This also keeps a cache for performance.

### Parameters:
dep0 - the timetags.

### Returns:
the frequency tags.

<a href="https://github.com/autoplot/dev/search?q=getFrequencyDomainTagsForPower&unscoped_q=getFrequencyDomainTagsForPower">[search for examples]</a>

***
<a name="getTimeDomainTags"></a>
# getTimeDomainTags
getTimeDomainTags( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> frequencyDomainTags ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the time domain tags for inverse fft.

### Parameters:
frequencyDomainTags - a QDataSet

### Returns:
the time Domain Tags

<a href="https://github.com/autoplot/dev/search?q=getTimeDomainTags&unscoped_q=getTimeDomainTags">[search for examples]</a>

***
<a name="getWindow10PercentEdgeCosine"></a>
# getWindow10PercentEdgeCosine
getWindow10PercentEdgeCosine( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Window with ones in the middle, and then the last 10% taper with cos.

### Parameters:
size - the window size

### Returns:
window

<a href="https://github.com/autoplot/dev/search?q=getWindow10PercentEdgeCosine&unscoped_q=getWindow10PercentEdgeCosine">[search for examples]</a>

***
<a name="getWindowHanning"></a>
# getWindowHanning
getWindowHanning( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a "Hanning" (Hann) window of the given size.

### Parameters:
size - a int

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getWindowHanning&unscoped_q=getWindowHanning">[search for examples]</a>

***
<a name="getWindowUnity"></a>
# getWindowUnity
getWindowUnity( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Window that is all ones, also called a boxcar.

### Parameters:
size - the window size

### Returns:
window

<a href="https://github.com/autoplot/dev/search?q=getWindowUnity&unscoped_q=getWindowUnity">[search for examples]</a>

***
<a name="ifft"></a>
# ifft
ifft( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> weights ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Perform the inverse fft to get real and imaginary components for intervals.

### Parameters:
fft - FFT code to use, such as GeneralFFT.newDoubleFFT(len)
<br>vds - QDataSet rank 2 dataset with depend 0 units TimeLocationUnits and depend_1=['real','imaginary'].
<br>weights - QDataSet rank 1 dataset containing weights, as in hanning.  null indicates no weights.

### Returns:
the rank 2 FFT

<a href="https://github.com/autoplot/dev/search?q=ifft&unscoped_q=ifft">[search for examples]</a>

ifft( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/GeneralFFT.html">org.das2.qds.math.fft.GeneralFFT</a> fft, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/math/fft/ComplexArray/Double.html">org.das2.qds.math.fft.ComplexArray.Double</a><br>
***
<a name="window"></a>
# window
window( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns a rank 2 dataset from the rank 1 dataset, where the
 FFT would be run on each of the datasets.

### Parameters:
ds - rank 1 dataset of length N
<br>size - size of each FFT.

### Returns:
rank 2 dataset[N/size,size]

<a href="https://github.com/autoplot/dev/search?q=window&unscoped_q=window">[search for examples]</a>

