# org.das2.datum.SIUnitsFinally introduce SI Units library, which preserves units through
 multiplication and division.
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
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a>



### Parameters:
id - a String

### Returns:
org.das2.datum.SIUnits


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> m, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> kg, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> A, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> K, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a> multiplier ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> m, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> kg, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> multiplier ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> m, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> kg, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> m, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> kg, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> A, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> K ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> m, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> k, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a> multiplier ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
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
<a name="fromClusterCDFSIConversion"></a>
# fromClusterCDFSIConversion
fromClusterCDFSIConversion( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> si, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a>

Cluster CDFs had "SI_Conversion" that showed how to convert to SI units.
 Parse this string. For example: SI_conversion=<code>"1.0e-3>V m^-1"</code>

### Parameters:
si - the string.
<br>id - a String
<br>desc - a String

### Returns:
the SIUnits

<a href="https://github.com/autoplot/dev/search?q=fromClusterCDFSIConversion&unscoped_q=fromClusterCDFSIConversion">[search for examples]</a>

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
<a name="multiply"></a>
# multiply
multiply( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a> s1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a> s2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a>



### Parameters:
s1 - a SIUnits
<br>s2 - a SIUnits

### Returns:
org.das2.datum.SIUnits


<a href="https://github.com/autoplot/dev/search?q=multiply&unscoped_q=multiply">[search for examples]</a>

multiply( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> desc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a> s1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a><br>
multiply( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Number.html">Number</a> b, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> bUnits ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
***
<a name="pow"></a>
# pow
pow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a> s1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pow ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/SIUnits.html">org.das2.datum.SIUnits</a>

apply the power to the exponent.  For example
 pow(Units.kg,2)&rarr; kg**2
 pow(Units.cm,2)&rarr; cm**2 == .01^2 * m^2.
 Units.kg

### Parameters:
s1 - the unit, e.g. SIUnits.si_Hz
<br>pow - the exponent e.g. -1

### Returns:
SI unit, e.g. SIUnits.si_s

<a href="https://github.com/autoplot/dev/search?q=pow&unscoped_q=pow">[search for examples]</a>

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

