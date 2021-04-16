# org.das2.datum.format.DatumFormatterFormats Datum objects for printing and parses strings to Datum objects.
***
<a name="axisFormat"></a>
# axisFormat
axisFormat( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> datums, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> context ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

format the set of Datums using a consistent and optimized format.
 First introduced to support DasAxis, where tighter coupling between
 the two is required to efficiently provide context.

### Parameters:
datums - a DatumVector
<br>context - visible range, context should be provided.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String[].html">java.lang.String[]</a>


<a href="https://github.com/autoplot/dev/search?q=axisFormat&unscoped_q=axisFormat">[search for examples]</a>

***
<a name="format"></a>
# format
format( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
datum - a Datum

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=format&unscoped_q=format">[search for examples]</a>

format( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="grannyFormat"></a>
# grannyFormat
grannyFormat( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Returns the datum formatted as a String with special formatting
 characters.  As with format, this should be out-of-context and should
 be tagged with the Units. 

 The default implementation just returns the result of
 {@link #format(org.das2.datum.Datum)}

### Parameters:
datum - a Datum

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=grannyFormat&unscoped_q=grannyFormat">[search for examples]</a>

grannyFormat( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
