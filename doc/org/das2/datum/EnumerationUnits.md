# org.das2.datum.EnumerationUnitsUnits class for mapping arbitrary objects to Datums.  Nothing about the contract
 for a Datum requires that they correspond to physical quantities, and we can
 assign a mapping from numbers to objects using this class.  This allows 
 information such as "Cluster 1" or "Spin Flip" to be encoded.
 
 This is used to model ordinal or nominal data, as described in
 http://en.wikipedia.org/wiki/Level_of_measurement
EnumerationUnits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id )


EnumerationUnits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description )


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
<a name="convertDoubleTo"></a>
# convertDoubleTo
convertDoubleTo( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> toUnits, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
toUnits - a Units
<br>value - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=convertDoubleTo&unscoped_q=convertDoubleTo">[search for examples]</a>

***
<a name="create"></a>
# create
create( Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/EnumerationUnits.html">org.das2.datum.EnumerationUnits</a>

create the enumeration unit with the given context.

### Parameters:
o - a Object

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/EnumerationUnits.html">org.das2.datum.EnumerationUnits</a>


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="createDatum"></a>
# createDatum
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ival, Object sval, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> color ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

creates the datum, explicitly setting the ordinal.  Use with caution.

### Parameters:
ival - the integer value of the datum
<br>sval - the object to associate.  This can be an object for legacy reasons, but should be a String.
<br>color - RGB color to associate with this value.

### Returns:
the Datum, which may have been created already.

<a href="https://github.com/autoplot/dev/search?q=createDatum&unscoped_q=createDatum">[search for examples]</a>

createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ival, Object sval ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( Object object ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> value ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> value ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> value ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> resolution ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
createDatum( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> value ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
***
<a name="createDatumAndUnits"></a>
# createDatumAndUnits
createDatumAndUnits( Object object ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
object - a Object

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=createDatumAndUnits&unscoped_q=createDatumAndUnits">[search for examples]</a>

***
<a name="createDatumVector"></a>
# createDatumVector
createDatumVector( Object objects ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
objects - a java.lang.Object[]

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=createDatumVector&unscoped_q=createDatumVector">[search for examples]</a>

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
<a name="getColor"></a>
# getColor
getColor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return color suggestion for this value.  Note this color is not always used.

### Parameters:
d - the datum

### Returns:
the color suggestions

<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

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

return the datum for ""

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>


<a href="https://github.com/autoplot/dev/search?q=getFillDatum&unscoped_q=getFillDatum">[search for examples]</a>

***
<a name="getFillDouble"></a>
# getFillDouble
getFillDouble(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the double for ""

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>


<a href="https://github.com/autoplot/dev/search?q=getFillDouble&unscoped_q=getFillDouble">[search for examples]</a>

***
<a name="getHighestOrdinal"></a>
# getHighestOrdinal
getHighestOrdinal(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getHighestOrdinal&unscoped_q=getHighestOrdinal">[search for examples]</a>

***
<a name="getObject"></a>
# getObject
getObject( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; Object

return the object (typically a string) associated with this Datum

### Parameters:
datum - a Datum

### Returns:
the object associated with the Datum.

<a href="https://github.com/autoplot/dev/search?q=getObject&unscoped_q=getObject">[search for examples]</a>

***
<a name="getValues"></a>
# getValues
getValues(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

provides access to map of all values.

### Returns:
all the values

<a href="https://github.com/autoplot/dev/search?q=getValues&unscoped_q=getValues">[search for examples]</a>

***
<a name="hasFillDatum"></a>
# hasFillDatum
hasFillDatum(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if fill has been defined, which is the empty string or all spaces.

### Returns:
true if fill has been defined.

<a href="https://github.com/autoplot/dev/search?q=hasFillDatum&unscoped_q=hasFillDatum">[search for examples]</a>

***
<a name="isFill"></a>
# isFill
isFill( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
value - a Number

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFill&unscoped_q=isFill">[search for examples]</a>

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
<a name="parse"></a>
# parse
parse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
s - a String

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=parse&unscoped_q=parse">[search for examples]</a>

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

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

