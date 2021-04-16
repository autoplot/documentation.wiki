# org.das2.dataset.VectorDataSetInterface definition for datasets comprised of a y value
 for each x tag such that y(x).
***
<a name="getDatum"></a>
# getDatum
getDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Returns the Y value for the given index into the x tags as a
 <code>Datum</code>.

### Parameters:
i - index of the x tag for the requested value.

### Returns:
the value at index location i as a <code>Datum</code>

<a href="https://github.com/autoplot/dev/search?q=getDatum&unscoped_q=getDatum">[search for examples]</a>

***
<a name="getDouble"></a>
# getDouble
getDouble( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Returns the Y value for the given index into the x tags as a
 <code>double</code> with the given units.

### Parameters:
i - index of the x tag for the requested value.
<br>units - the units the returned value should be coverted to.

### Returns:
the value at index location i as a <code>double</code>.

<a href="https://github.com/autoplot/dev/search?q=getDouble&unscoped_q=getDouble">[search for examples]</a>

***
<a name="getInt"></a>
# getInt
getInt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Returns the Y value for the given index into the x tags as a
 <code>int</code> with the given units.

### Parameters:
i - index of the x tag for the requested value.
<br>units - the units the returned value should be coverted to.

### Returns:
the value at index location i as a <code>int</code>.

<a href="https://github.com/autoplot/dev/search?q=getInt&unscoped_q=getInt">[search for examples]</a>

