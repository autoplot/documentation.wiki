# org.das2.qds.TagGenDataSetreturn a value based on the scale and offset.  For example, this
 is used to create timetags:
 <blockquote><pre>
   TagGenDataSet( 1440, 60, 0, Units.t2000 )
 </pre></blockquote>
 These are the 1440 minutely timetags in the first day of 2000-01-01.
TagGenDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> length, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scale, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> offset )
create new dimensionless TagGenDataSet

TagGenDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> length, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scale, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> offset, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units )
create new TagGenDataSet

***
<a name="slice"></a>
# slice
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
i - a int

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=slice&unscoped_q=slice">[search for examples]</a>

***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
start - a int
<br>end - a int

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

