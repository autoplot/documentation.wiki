# org.das2.graph.TickVDescriptorA TickVDescriptor describes the position that ticks
 should be drawn, so that a fairly generic tick drawing routine
 can be used for multiple types of axes.
TickVDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> minorTicks, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ticks, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units )


TickVDescriptor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ticks )
create the tickVDescriptor for a bunch of given ticks.  The first two ticks are used
 to derive minor ticks, using the DomainDivider code.

***
<a name="bestTickVLinear"></a>
# bestTickVLinear
bestTickVLinear( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> min, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMax, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>

return a set of linear ticks, within the given constraints.

### Parameters:
min - the minimum
<br>max - the maximum
<br>nTicksMin - the minimum number of ticks.
<br>nTicksMax - the maximum number of ticks.
<br>fin - final, useful when debugging.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=bestTickVLinear&unscoped_q=bestTickVLinear">[search for examples]</a>

***
<a name="bestTickVLogNew"></a>
# bestTickVLogNew
bestTickVLogNew( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minD, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maxD, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMax, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>

return a set of log ticks, within the given constraints.

### Parameters:
minD - the minimum
<br>maxD - the maximum
<br>nTicksMin - the minimum number of ticks.
<br>nTicksMax - the maximum number of ticks.
<br>fin - final, useful when debugging.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=bestTickVLogNew&unscoped_q=bestTickVLogNew">[search for examples]</a>

***
<a name="bestTickVTime"></a>
# bestTickVTime
bestTickVTime( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minD, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maxD, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMax, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>



### Parameters:
minD - a Datum
<br>maxD - a Datum
<br>nTicksMin - a int
<br>nTicksMax - a int
<br>fin - a boolean

### Returns:
org.das2.graph.TickVDescriptor


<a href="https://github.com/autoplot/dev/search?q=bestTickVTime&unscoped_q=bestTickVTime">[search for examples]</a>

***
<a name="bestTickVTimeOrdinal"></a>
# bestTickVTimeOrdinal
bestTickVTimeOrdinal( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minD, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maxD, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nTicksMax, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>

return a set of ticks counting off ordinal time ranges, such as months, years, days, etc.

### Parameters:
minD - the minimum
<br>maxD - the maximum
<br>nTicksMin - the minimum number of ticks.
<br>nTicksMax - the maximum number of ticks.
<br>fin - final, useful when debugging.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=bestTickVTimeOrdinal&unscoped_q=bestTickVTimeOrdinal">[search for examples]</a>

***
<a name="enclosingRange"></a>
# enclosingRange
enclosingRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> minor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

Defining method for getting the range close to the given range,
 but containing at least one minor(or major) tick interval.

### Parameters:
dr - a DatumRange
<br>minor - find the range from the minor ticks.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

### See Also:
<a href='DomainDivider.md'>DomainDivider</a> <br>

<a href="https://github.com/autoplot/dev/search?q=enclosingRange&unscoped_q=enclosingRange">[search for examples]</a>

***
<a name="findTick"></a>
# findTick
findTick( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xDatum, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> direction, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> minor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Locates the next or previous tick starting at xDatum.

### Parameters:
xDatum - find the tick closest to this.
<br>direction - -1 previous, 1 next, 0 closest
<br>minor - find closest minor tick, major if false.

### Returns:
the closest tick.  If there is no tick in the given direction, then
   the behavior is undefined.

<a href="https://github.com/autoplot/dev/search?q=findTick&unscoped_q=findTick">[search for examples]</a>

***
<a name="getFormatter"></a>
# getFormatter
getFormatter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>



### Returns:
org.das2.datum.format.DatumFormatter


<a href="https://github.com/autoplot/dev/search?q=getFormatter&unscoped_q=getFormatter">[search for examples]</a>

***
<a name="getMajorTicks"></a>
# getMajorTicks
getMajorTicks(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getMajorTicks&unscoped_q=getMajorTicks">[search for examples]</a>

***
<a name="getMinorTicks"></a>
# getMinorTicks
getMinorTicks(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getMinorTicks&unscoped_q=getMinorTicks">[search for examples]</a>

***
<a name="isDayOfYear"></a>
# isDayOfYear
isDayOfYear(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDayOfYear&unscoped_q=isDayOfYear">[search for examples]</a>

***
<a name="newTickVDescriptor"></a>
# newTickVDescriptor
newTickVDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> majorTicks, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> minorTicks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>



### Parameters:
majorTicks - a DatumVector
<br>minorTicks - a DatumVector

### Returns:
org.das2.graph.TickVDescriptor


<a href="https://github.com/autoplot/dev/search?q=newTickVDescriptor&unscoped_q=newTickVDescriptor">[search for examples]</a>

newTickVDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> majorTicks, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> minorTicks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a><br>
***
<a name="setDayOfYear"></a>
# setDayOfYear
setDayOfYear( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dayOfYear ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dayOfYear - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDayOfYear&unscoped_q=setDayOfYear">[search for examples]</a>

***
<a name="setFormatter"></a>
# setFormatter
setFormatter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a> datumFormatter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
datumFormatter - a DatumFormatter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFormatter&unscoped_q=setFormatter">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Returns a String representation of the TickVDescriptor.

### Returns:
a String representation of the TickVDescriptor.

<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

