# org.das2.datum.LocationUnitsUnits for describing locations, Stevens' Interval Scale.
LocationUnits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> offsetUnits, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a> basis )
Creates a new instance of LocationUnit

***
<a name="add"></a>
# add
add( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> b, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> bUnits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
a - a Number
<br>b - a Number
<br>bUnits - a Units

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=add&unscoped_q=add">[search for examples]</a>

***
<a name="divide"></a>
# divide
divide( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> b, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> bUnits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
a - a Number
<br>b - a Number
<br>bUnits - a Units

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=divide&unscoped_q=divide">[search for examples]</a>

***
<a name="getBasis"></a>
# getBasis
getBasis(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a>

return the basis for the unit, such as "since 2000-01-01T00:00Z" or "north of Earth's equator"

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a>


<a href="https://github.com/autoplot/dev/search?q=getBasis&unscoped_q=getBasis">[search for examples]</a>

***
<a name="getOffsetUnits"></a>
# getOffsetUnits
getOffsetUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>

return the physical units of the basis vector, such as "microseconds" or "degrees"

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>


<a href="https://github.com/autoplot/dev/search?q=getOffsetUnits&unscoped_q=getOffsetUnits">[search for examples]</a>

***
<a name="multiply"></a>
# multiply
multiply( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> b, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> bUnits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
a - a Number
<br>b - a Number
<br>bUnits - a Units

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=multiply&unscoped_q=multiply">[search for examples]</a>

***
<a name="subtract"></a>
# subtract
subtract( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> b, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> bUnits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
a - a Number
<br>b - a Number
<br>bUnits - a Units

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=subtract&unscoped_q=subtract">[search for examples]</a>

