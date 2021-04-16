***
<a name="binsWithin"></a>
# binsWithin
binsWithin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> bounds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return non-zero where the bins of ds are within the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
rank 1 dataset containing non-zero where the condition is true.
### See Also:
<a href='Ops_w.md#within'>within(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=binsWithin&unscoped_q=binsWithin">[search for examples]</a>

***
<a name="binsWithout"></a>
# binsWithout
binsWithout( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> bounds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return non-zero where the bins of ds are outside of the bounds.

### Parameters:
ds - rank 2 bins dataset
<br>bounds - a rank 1 bounding box.

### Returns:
rank 1 dataset containing non-zero where the condition is true.
### See Also:
<a href='Ops_b.md#binsWithin'>binsWithin(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=binsWithout&unscoped_q=binsWithout">[search for examples]</a>

***
<a name="bitwiseAnd"></a>
# bitwiseAnd
bitwiseAnd( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

bitwise AND operator treats the data as (32-bit) integers, and 
 returns the bit-wise AND.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
bit-wise AND.

<a href="https://github.com/autoplot/dev/search?q=bitwiseAnd&unscoped_q=bitwiseAnd">[search for examples]</a>

bitwiseAnd( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="bitwiseOr"></a>
# bitwiseOr
bitwiseOr( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

bitwise OR operator treats the data as (32-bit) integers, and 
 returns the bit-wise OR.

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
bit-wise OR.

<a href="https://github.com/autoplot/dev/search?q=bitwiseOr&unscoped_q=bitwiseOr">[search for examples]</a>

bitwiseOr( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="bitwiseXor"></a>
# bitwiseXor
bitwiseXor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

bitwise XOR (exclusive or) operator treats the data as (32-bit) integers, and 
 returns the bit-wise XOR.  Note there is no bitwise not, and this is because
 there are no shorts, bytes.  So to implement bitwise not for a 16 bit number
 you would have bitwiseXor( ds, dataset(2**16-1) ).

### Parameters:
ds1 - a QDataSet
<br>ds2 - a QDataSet

### Returns:
bit-wise XOR.
### See Also:
<a href='Ops_n.md#not'>not(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bitwiseXor&unscoped_q=bitwiseXor">[search for examples]</a>

bitwiseXor( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="buckshotInterpolate"></a>
# buckshotInterpolate
buckshotInterpolate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xyz, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xinterp, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yinterp, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> zinterp ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

3-D interpolation performed by tesselating the space (with 4-point 
 tetrahedra) and doing interpolation.
 NOTE: this does not check units.

### Parameters:
xyz - rank 2 bundle of x,y,z data.
<br>data - rank 1 dependent data, a function of x,y,z.
<br>xinterp - the x locations to interpolate, rank 0, 1, or 2.
<br>yinterp - the y locations to interpolate
<br>zinterp - the z locations to interpolate

### Returns:
the interpolated data.

<a href="https://github.com/autoplot/dev/search?q=buckshotInterpolate&unscoped_q=buckshotInterpolate">[search for examples]</a>

buckshotInterpolate( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xy, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> xinterp, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> yinterp ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="bundle"></a>
# bundle
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

bundle the dataset, making an initial bundle, adding a bundle dimension.

### Parameters:
ds - a rank N dataset

### Returns:
rank N+1 bundle dataset

<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">[search for examples]</a>

bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds3 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds3, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds4 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds3, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds4, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds5 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds3, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds4, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds5, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds6 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds3, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds4, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds5, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds6, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds7 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="butterworth"></a>
# butterworth
butterworth( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> order, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> lowp ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Perform Butterworth filter for high pass or low pass.

### Parameters:
in - the rank 1 waveform
<br>order - the order of the filter (2,3,4)
<br>f - the frequency, e.g. Units.hertz.createDatum(10)
<br>lowp - true for low pass, false for high pass.

### Returns:
the dataset in the same form.

<a href="https://github.com/autoplot/dev/search?q=butterworth&unscoped_q=butterworth">[search for examples]</a>

butterworth( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> order, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> flow, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> fhigh, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> pass ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="bytarr"></a>
# bytarr
bytarr( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

create a dataset filled with zeros, stored in unsigned bytes.  Each
 element can contain numbers from 0 to 255.

### Parameters:
len0 - the zeroth dimension length

### Returns:
rank 1 dataset filled with zeros.
### See Also:
<a href='Ops_d.md#dblarr'>dblarr(int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=bytarr&unscoped_q=bytarr">[search for examples]</a>

bytarr( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
bytarr( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
