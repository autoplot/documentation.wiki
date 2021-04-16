# org.das2.datum.TimeLocationUnits
TimeLocationUnits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> offsetUnits, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a> basis )


***
<a name="getDatumFormatterFactory"></a>
# getDatumFormatterFactory
getDatumFormatterFactory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatterFactory.html">org.das2.datum.format.DatumFormatterFactory</a>



### Returns:
org.das2.datum.format.DatumFormatterFactory


<a href="https://github.com/autoplot/dev/search?q=getDatumFormatterFactory&unscoped_q=getDatumFormatterFactory">[search for examples]</a>

***
<a name="getFillDatum"></a>
# getFillDatum
getFillDatum(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getFillDatum&unscoped_q=getFillDatum">[search for examples]</a>

***
<a name="getFillDouble"></a>
# getFillDouble
getFillDouble(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getFillDouble&unscoped_q=getFillDouble">[search for examples]</a>

***
<a name="getTimeZone"></a>
# getTimeZone
getTimeZone(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getTimeZone&unscoped_q=getTimeZone">[search for examples]</a>

***
<a name="isFill"></a>
# isFill
isFill( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
value - a double

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFill&unscoped_q=isFill">[search for examples]</a>

***
<a name="isValid"></a>
# isValid
isValid( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

test if the double represents a valid datum in the context of this unit.

### Parameters:
value - a double

### Returns:
true if the data is not fill.

<a href="https://github.com/autoplot/dev/search?q=isValid&unscoped_q=isValid">[search for examples]</a>

***
<a name="parse"></a>
# parse
parse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
s - a String

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=parse&unscoped_q=parse">[search for examples]</a>

***
<a name="validMax"></a>
# validMax
validMax(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the maximum valid value.  Any value greater than this value is invalid.

### Returns:
the maximum valid value.

<a href="https://github.com/autoplot/dev/search?q=validMax&unscoped_q=validMax">[search for examples]</a>

***
<a name="validMin"></a>
# validMin
validMin(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the minimum valid value.  Any value less than this value is invalid.

### Returns:
the minimum valid value

<a href="https://github.com/autoplot/dev/search?q=validMin&unscoped_q=validMin">[search for examples]</a>

