# org.das2.datum.UnitsConverterUnits Converter object performs scale/offset conversions, but can
 also be used any double-to-double conversion, and contains an
 implementation to chain multiple conversions together.
***
<a name="IDENTITY"></a>
# IDENTITY

No conversion, where convert trivially returns the value.

***
<a name="LOOSE_IDENTITY"></a>
# LOOSE_IDENTITY

Allow conversion, but this is a flag that indicates the result 
 should be dimensionless because the Ratiometric units were
 not convertible.

***
<a name="TERA"></a>
# TERA



***
<a name="GIGA"></a>
# GIGA



***
<a name="MEGA"></a>
# MEGA



***
<a name="KILO"></a>
# KILO



***
<a name="MILLI"></a>
# MILLI



***
<a name="CENTI"></a>
# CENTI



***
<a name="MICRO"></a>
# MICRO



***
<a name="NANO"></a>
# NANO



***
<a name="PICO"></a>
# PICO



***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/UnitsConverter.html">org.das2.datum.UnitsConverter</a> that ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/UnitsConverter.html">org.das2.datum.UnitsConverter</a>



### Parameters:
that - a UnitsConverter

### Returns:
org.das2.datum.UnitsConverter


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

***
<a name="convert"></a>
# convert
convert( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

convert the value in the source units to the target units.

### Parameters:
value - value in source units.

### Returns:
value in target units.

<a href="https://github.com/autoplot/dev/search?q=convert&unscoped_q=convert">[search for examples]</a>

convert( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> number ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a><br>
***
<a name="getConverter"></a>
# getConverter
getConverter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> fromUnits, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> toUnits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/UnitsConverter.html">org.das2.datum.UnitsConverter</a>

lookup the UnitsConverter object that takes numbers from fromUnits to toUnits.
 This will chain together UnitsConverters registered via units.registerConverter.

### Parameters:
fromUnits - a Units
<br>toUnits - a Units

### Returns:
UnitsConverter object

<a href="https://github.com/autoplot/dev/search?q=getConverter&unscoped_q=getConverter">[search for examples]</a>

***
<a name="getInverse"></a>
# getInverse
getInverse(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/UnitsConverter.html">org.das2.datum.UnitsConverter</a>



### Returns:
org.das2.datum.UnitsConverter


<a href="https://github.com/autoplot/dev/search?q=getInverse&unscoped_q=getInverse">[search for examples]</a>

