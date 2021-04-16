***
<a name="taggen"></a>
# taggen
taggen( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> base, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> dcadence, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>

creates tags.  First tag will be start and they will increase by cadence.  Units specifies
 the units of each tag.

### Parameters:
base - a double
<br>dcadence - a double
<br>len0 - a int
<br>units - a Units

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=taggen&unscoped_q=taggen">[search for examples]</a>

***
<a name="tan"></a>
# tan
tan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise tan.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=tan&unscoped_q=tan">[search for examples]</a>

tan( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
tan( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="tanh"></a>
# tanh
tanh( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

element-wise tanh.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=tanh&unscoped_q=tanh">[search for examples]</a>

tanh( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
tanh( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="timegen"></a>
# timegen
timegen( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> baseTime, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> cadence, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len0 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

returns rank 1 dataset with values that are times.

### Parameters:
baseTime - e.g. "2003-02-04T00:00"
<br>cadence - e.g. "4.3 sec" "1 day"
<br>len0 - the number of elements.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=timegen&unscoped_q=timegen">[search for examples]</a>

***
<a name="toDegrees"></a>
# toDegrees
toDegrees( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

convert the data to degrees by multiplying each element by 180/PI.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=toDegrees&unscoped_q=toDegrees">[search for examples]</a>

toDegrees( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="toRadians"></a>
# toRadians
toRadians( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

convert the data to radians by multiplying each element by PI/180.
 This does not check the units of the data, but a future version might.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=toRadians&unscoped_q=toRadians">[search for examples]</a>

toRadians( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="toTimeDataSet"></a>
# toTimeDataSet
toTimeDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> years, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> mons, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> days, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> hour, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> minute, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> second, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> nano ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return a rank 1 dataset of times.  All inputs should be rank 1 dataset (for now) or null.

### Parameters:
years - the years. (2010) Less than 100 is interpreted as 19xx.
<br>mons - the months (1..12), or null.  If null, then days are day of year.  These are interpreted as integers
<br>days - the day of month (1..28) or day of year.  This may be fractional.
<br>hour - null or the hours of the day.
<br>minute - null or the minutes of the day
<br>second - null or the seconds of the day
<br>nano - null or the nanoseconds (1e-9) of the day

### Returns:
rank 1 time data set.

<a href="https://github.com/autoplot/dev/search?q=toTimeDataSet&unscoped_q=toTimeDataSet">[search for examples]</a>

toTimeDataSet( Object years, Object mons, Object days, Object hour, Object minute, Object second, Object nano ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="total"></a>
# total
total( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the total of all the elements in the dataset.  If there are 
 invalid measurements, then fill is returned.
 Does not support BINS or BUNDLE dimensions.

### Parameters:
ds - a QDataSet

### Returns:
the unweighted total of the dataset, or -1e31 if fill was encountered.
### See Also:
<a href='Ops_t.md#total'>total(QDataSet, int)</a> total, which should be used instead.<br>

<a href="https://github.com/autoplot/dev/search?q=total&unscoped_q=total">[search for examples]</a>

total( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
total( Object ds1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
total( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
total( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="transpose"></a>
# transpose
transpose( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

transpose the rank 2 dataset.  result[i,j]= ds[j,i] for each i,j.

### Parameters:
ds - rank 2 dataset

### Returns:
rank 2 dataset

<a href="https://github.com/autoplot/dev/search?q=transpose&unscoped_q=transpose">[search for examples]</a>

transpose( Object ds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="trim"></a>
# trim
trim( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> st, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

trim the dataset to the indeces on the zeroth dimension.  Note
 the trim function can also be called directly.

### Parameters:
ds - the dataset to be trimmed.
<br>st - the start index
<br>en - the non-inclusive end index

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

trim( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
trim( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, Object odr ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
trim( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> st, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> st, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> st, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="trim1"></a>
# trim1
trim1( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> st, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the trim of the dataset ds where its DEPEND_1 (typically ytags) are
 within the range dr.  For example,
 if ds was frequencies from 10 Hz to 1e8 Hz, trim1( ds, 100Hz, 1000Hz ) would
 return just the data in this range.

### Parameters:
ds - the dataset to be trimmed, with a rank 1 monotonic DEPEND_1.
<br>st - rank 0 min value
<br>en - rank 0 max value

### Returns:
the subset of the data.
### See Also:
<a href='Ops_s.md#slice1'>slice1(QDataSet, QDataSet)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trim1&unscoped_q=trim1">[search for examples]</a>

trim1( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> st, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> en ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
