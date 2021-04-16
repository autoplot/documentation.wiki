# org.das2.datum.UnitsConverter.ScaleOffset
ScaleOffset( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scale, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> offset )
Creates a new UnitsConverter.ScaleOffset.  This
 converter multiplies by scale and adds offset, so
 offset is in the target Units.  For example,
 deg C to deg F would be 
 {@code new UnitsConverter.ScaleOffset( 9./5, 32 )}.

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



### Parameters:
value - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=convert&unscoped_q=convert">[search for examples]</a>

***
<a name="equals"></a>
# equals
equals( Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
o - a Object

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=equals&unscoped_q=equals">[search for examples]</a>

***
<a name="getInverse"></a>
# getInverse
getInverse(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/UnitsConverter.html">org.das2.datum.UnitsConverter</a>



### Returns:
org.das2.datum.UnitsConverter


<a href="https://github.com/autoplot/dev/search?q=getInverse&unscoped_q=getInverse">[search for examples]</a>

***
<a name="hashCode"></a>
# hashCode
hashCode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=hashCode&unscoped_q=hashCode">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

