***
<a name="ellipse"></a>
# ellipse
ellipse( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xwidth, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ywidth ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a dataset with X and Y forming a ellipse, introduced as a convenient way to indicate 
 planet location of any planet, according to Masafumi.

### Parameters:
xwidth - a double
<br>ywidth - a double

### Returns:
QDataSet that when plotted is an ellipse.

<a href="https://github.com/autoplot/dev/search?q=ellipse&unscoped_q=ellipse">[search for examples]</a>

***
<a name="ensureMonotonic"></a>
# ensureMonotonic
ensureMonotonic( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

possibly sort the data where the DEPEND_0 tags are
 monotonically increasing.  If the data is already monotonic,
 then nothing is done to the data.

### Parameters:
ds - the dataset

### Returns:
the dataset, sorted if necessary.
### See Also:
<a href='DataSetUtil_i.md#isMonotonic'>DataSetUtil#isMonotonic</a> <br>

<a href="https://github.com/autoplot/dev/search?q=ensureMonotonic&unscoped_q=ensureMonotonic">[search for examples]</a>

***
<a name="ensureMonotonicAndIncreasingWithFill"></a>
# ensureMonotonicAndIncreasingWithFill
ensureMonotonicAndIncreasingWithFill( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Return data where the DEPEND_0 tags are 
 monotonically increasing and non repeating. Instead of sorting the data, simply replace repeat records with
 a fill record.

### Parameters:
ds - the dataset

### Returns:
the dataset, sorted if necessary.
 TODO: It's surprising that monotonic doesn't imply non-repeating, and this really needs to be revisited.
### See Also:
<a href='DataSetUtil_i.md#isMonotonicAndIncreasingQuick'>DataSetUtil#isMonotonicAndIncreasingQuick</a> <br>

<a href="https://github.com/autoplot/dev/search?q=ensureMonotonicAndIncreasingWithFill&unscoped_q=ensureMonotonicAndIncreasingWithFill">[search for examples]</a>

***
<a name="eq"></a>
# eq
eq( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise equality test.  1.0 is returned where the two datasets are
 equal.  Fill is returned where either measurement is invalid.

### Parameters:
ds1 - rank n dataset
<br>ds2 - rank m dataset with compatible geometry.

### Returns:
rank n or m dataset.

<a href="https://github.com/autoplot/dev/search?q=eq&unscoped_q=eq">[search for examples]</a>

eq( Object ds1, Object ds2 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="equalProperties"></a>
# equalProperties
equalProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> m1, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> m2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/HashMap.html">java.util.HashMap</a>

returns the subset of two groups of properties that are equal, so these
 may be preserved through operations.

### Parameters:
m1 - map of dataset properties, including DEPEND properties.
<br>m2 - map of dataset properties, including DEPEND properties.

### Returns:
the subset of two groups of properties that are equal

<a href="https://github.com/autoplot/dev/search?q=equalProperties&unscoped_q=equalProperties">[search for examples]</a>

***
<a name="equivalent"></a>
# equivalent
equivalent( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true iff the dataset values are equivalent.  Note this
 may promote rank, etc.  If the two datasets have enumerations, then we 
 create datums and check .equals.  This does not check TITLE, etc,  
 just that the units and values are equal.

### Parameters:
ds1 - the first dataset
<br>ds2 - the second dataset

### Returns:
true if the dataset values are equivalent.

<a href="https://github.com/autoplot/dev/search?q=equivalent&unscoped_q=equivalent">[search for examples]</a>

equivalent( Object ds1, Object ds2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="eventsConjunction"></a>
# eventsConjunction
eventsConjunction( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tE, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tB ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return an events list of when events are found in both events lists. 
 (This might have been better called "eventsIntersection")

### Parameters:
tE - rank 2 canonical events list
<br>tB - rank 2 canonical events list

### Returns:
rank 2 canonical events list
### See Also:
<a href='Schemes_e.md#eventsList'>Schemes#eventsList()</a> <br>
<a href='Ops_d.md#dataIntersection'>dataIntersection(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=eventsConjunction&unscoped_q=eventsConjunction">[search for examples]</a>

***
<a name="exp"></a>
# exp
exp( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise exponentiate e**x.

### Parameters:
ds - the dataset

### Returns:
dataset of the same geometry

<a href="https://github.com/autoplot/dev/search?q=exp&unscoped_q=exp">[search for examples]</a>

exp( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
exp( Object ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="exp10"></a>
# exp10
exp10( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise exponentiate 10**x.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=exp10&unscoped_q=exp10">[search for examples]</a>

exp10( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
exp10( Object ds1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="expandToFillGaps"></a>
# expandToFillGaps
expandToFillGaps( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
ds - a QDataSet

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=expandToFillGaps&unscoped_q=expandToFillGaps">[search for examples]</a>

expandToFillGaps( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> factor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="expandWaveform"></a>
# expandWaveform
expandWaveform( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

special function needed by the RPW Group at U. Iowa, which reassigns timetags so the small waveform 
 packets are visible.

### Parameters:
ds - rank 2 waveform

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

### See Also:
<a href='Schemes_r.md#rank2Waveform'>Schemes#rank2Waveform()</a> <br>
<a href='Ops_e.md#expandToFillGaps'>expandToFillGaps(QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=expandWaveform&unscoped_q=expandWaveform">[search for examples]</a>

***
<a name="expm1"></a>
# expm1
expm1( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

Returns <i>e</i><sup>x</sup>&nbsp;-1.  Note that for values of
 <i>x</i> near 0, the exact sum of
 <code>expm1(x)</code>&nbsp;+&nbsp;1 is much closer to the true
 result of <i>e</i><sup>x</sup> than <code>exp(x)</code>.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=expm1&unscoped_q=expm1">[search for examples]</a>

expm1( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
expm1( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="extent"></a>
# extent
extent( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns a two element, rank 1 dataset containing the extent of the data.
 Note this accounts for DELTA_PLUS, DELTA_MINUS properties.
 Note this accounts for BIN_PLUS, BIN_MINUS properties.
 The property QDataSet.SCALE_TYPE is set to lin or log.
 The property count is set to the number of valid measurements.
 TODO: this could use MONOTONIC, but it doesn't.  DELTA_PLUS, DELTA_MINUS make that more difficult.

### Parameters:
ds - the dataset to measure the extent

### Returns:
two element, rank 1 "bins" dataset.
### See Also:
<a href='DataSetUtil_r.md#rangeOfMonotonic'>DataSetUtil#rangeOfMonotonic(QDataSet)</a> <br>
<a href='AutoRangeUtil_s.md#simpleRange in Autoplot.'>AutoRangeUtil#simpleRange in Autoplot.</a> in Autoplot.<br>

<a href="https://github.com/autoplot/dev/search?q=extent&unscoped_q=extent">[search for examples]</a>

extent( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> range ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
extent( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> wds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> range ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="extent445"></a>
# extent445
extent445( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
ds - a QDataSet

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=extent445&unscoped_q=extent445">[search for examples]</a>

***
<a name="extentSimple"></a>
# extentSimple
extentSimple( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> wds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> range ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

like extent, but does not account for DELTA_PLUS, DELTA_MINUS,
 BIN_PLUS, BIN_MINUS, BIN_MIN or BIN_MAX properties.  This was introduced to provide
 a fast way to identify constant datasets and the extent that non-constant 
 datasets vary.

### Parameters:
ds - the dataset to measure the extent rank 1 or rank 2 bins
<br>wds - a weights dataset, containing zero where the data is not valid, positive non-zero otherwise.  If null, then all finite data is treated as valid.
<br>range - if non-null, return the union of this range and the extent.  This must not contain fill!

### Returns:
two element, rank 1 "bins" dataset.
### See Also:
<a href='Ops_e.md#extent'>extent(QDataSet, QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=extentSimple&unscoped_q=extentSimple">[search for examples]</a>

extentSimple( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> range ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
