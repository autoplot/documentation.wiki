# org.das2.datum.BasisModel a basis vector that defines a dimension.  For example, Units.us2000 has the
 getOffsetUnits() &rarr; Units.microseconds  and getBasis()&rarr; "since 2000-01-01T00:00".
Basis( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> offsetUnitsString )


***
<a name="physicalZero"></a>
# physicalZero

special basis representing physical zero for all combinations of physical units.

***
<a name="fahrenheit"></a>
# fahrenheit



***
<a name="kelvin"></a>
# kelvin



***
<a name="centigrade"></a>
# centigrade



***
<a name="since2000"></a>
# since2000



***
<a name="since2010"></a>
# since2010



***
<a name="since1980"></a>
# since1980



***
<a name="since1970"></a>
# since1970



***
<a name="since1958"></a>
# since1958



***
<a name="modifiedJulian"></a>
# modifiedJulian



***
<a name="julian"></a>
# julian



***
<a name="since0000"></a>
# since0000



***
<a name="getDescription"></a>
# getDescription
getDescription(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDescription&unscoped_q=getDescription">[search for examples]</a>

***
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

***
<a name="getOffset"></a>
# getOffset
getOffset( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a> basis, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the location of this basis in given basis, in the given units.

### Parameters:
basis - a Basis
<br>u - a Units

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>


<a href="https://github.com/autoplot/dev/search?q=getOffset&unscoped_q=getOffset">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="registerConverter"></a>
# registerConverter
registerConverter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Basis.html">org.das2.datum.Basis</a> toBasis, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

specify offset to another basis.  Register to

### Parameters:
toBasis - a Basis
<br>d - a double
<br>u - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=registerConverter&unscoped_q=registerConverter">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

