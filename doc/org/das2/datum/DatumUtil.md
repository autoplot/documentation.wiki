# org.das2.datum.DatumUtil
***
<a name="asOrderOneUnits"></a>
# asOrderOneUnits
asOrderOneUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

This method takes the input datum and gets it as close to order one as
 possible by trying all possible conversions.

### Parameters:
d - A datum that needs to have its units changed to order one units.

### Returns:
The order-one-ified Datum.

<a href="https://github.com/autoplot/dev/search?q=asOrderOneUnits&unscoped_q=asOrderOneUnits">[search for examples]</a>

***
<a name="bestFormatter"></a>
# bestFormatter
bestFormatter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> datums ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>



### Parameters:
datums - a DatumVector

### Returns:
org.das2.datum.format.DatumFormatter


<a href="https://github.com/autoplot/dev/search?q=bestFormatter&unscoped_q=bestFormatter">[search for examples]</a>

bestFormatter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minimum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maximum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nsteps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a><br>
***
<a name="bestTimeFormatter"></a>
# bestTimeFormatter
bestTimeFormatter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minimum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maximum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nsteps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>



### Parameters:
minimum - a Datum
<br>maximum - a Datum
<br>nsteps - a int

### Returns:
org.das2.datum.format.DatumFormatter


<a href="https://github.com/autoplot/dev/search?q=bestTimeFormatter&unscoped_q=bestTimeFormatter">[search for examples]</a>

***
<a name="createValid"></a>
# createValid
createValid( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

create a dimensionless datum by parsing the string.
 See TimeUtil.createValid( String stime ).

### Parameters:
s - a String

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>


<a href="https://github.com/autoplot/dev/search?q=createValid&unscoped_q=createValid">[search for examples]</a>

***
<a name="datumStringSplit"></a>
# datumStringSplit
datumStringSplit( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

splits the datum into a magnitude part and a unit part.  When times
 are detected, "UTC" will be the units part.
 Here is a list to test against, and the motivation:
 <ul>
 <li> 2014-05-29T00:00 ISO8601 times, cannot contain spaces.
 <li> 5.e4 Hz          registered known units
 <li> 5.6 foos         units from the wild
 <li> 5.7 bytes/sec    mix of MKS and units from the wild.
 <li> 5.7Hz            no space
 <li> 5.7T             no space, contains T.
 <li> +5.7E+2Hz        more challenging double.
 <li> $57              unit before number
 </ul>
 Note: units cannot start with E or e then a number or plus or minus.
 Datums cannot contain commas, semicolons, or quotes.
 NaN is Double.NaN.
 
 TODO: only $ is supported as a prefix.  Others should be considered for
 completeness.

### Parameters:
s - the string-formatted datum

### Returns:
the magnitude and the units, or [null,s] when it is not parseable.

<a href="https://github.com/autoplot/dev/search?q=datumStringSplit&unscoped_q=datumStringSplit">[search for examples]</a>

***
<a name="divp"></a>
# divp
divp( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> amount, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> delta ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

this is the divide that rounds down to the next integer, so divp("-25hr","24hr") is -2.
 Note that the result must be dimensionless, other forms are not supported.
 TODO: study inconsistencies with QDataset Ops divp

### Parameters:
amount - a Datum
<br>delta - a Datum

### Returns:
the dimensionless amount.

<a href="https://github.com/autoplot/dev/search?q=divp&unscoped_q=divp">[search for examples]</a>

***
<a name="doubleValues"></a>
# doubleValues
doubleValues( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datums, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
datums - a org.das2.datum.Datum[]
<br>units - a Units

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=doubleValues&unscoped_q=doubleValues">[search for examples]</a>

doubleValues( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datums, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> unitsArray ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="fractionalDigits"></a>
# fractionalDigits
fractionalDigits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> resolution ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
resolution - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=fractionalDigits&unscoped_q=fractionalDigits">[search for examples]</a>

***
<a name="limitLogResolutionFormatter"></a>
# limitLogResolutionFormatter
limitLogResolutionFormatter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minimum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maximum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nsteps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>



### Parameters:
minimum - a Datum
<br>maximum - a Datum
<br>nsteps - a int

### Returns:
org.das2.datum.format.DatumFormatter


<a href="https://github.com/autoplot/dev/search?q=limitLogResolutionFormatter&unscoped_q=limitLogResolutionFormatter">[search for examples]</a>

***
<a name="limitResolutionFormatter"></a>
# limitResolutionFormatter
limitResolutionFormatter( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> minimum, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> maximum, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nsteps ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>



### Parameters:
minimum - a Datum
<br>maximum - a Datum
<br>nsteps - a int

### Returns:
org.das2.datum.format.DatumFormatter


<a href="https://github.com/autoplot/dev/search?q=limitResolutionFormatter&unscoped_q=limitResolutionFormatter">[search for examples]</a>

***
<a name="lookupDatum"></a>
# lookupDatum
lookupDatum( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Attempts to resolve strings commonly encountered.  This was introduced to create a standard 
 method for resolving Strings in ASCII files to a Datum.
 This follows the rules that:
 <ul>
 <li> Things that appear to be times are parsed to a TimeLocationUnit.
 <li> a double followed by whitespace then a unit is parsed as lookupUnit then parse(double)
 </ul>
 Here is a list to test against, and the motivation:
 <ul>
 <li> 2014-05-29T00:00 ISO8601 times, cannot contain spaces.
 <li> 5.e4 Hz          registered known units
 <li> 5.6 foos         units from the wild
 <li> 5.7 bytes/sec    mix of MKS and units from the wild.
 <li> 5.7Hz            no space
 <li> 5.7T             no space, (contains T which is also in ISO8601 times)
 <li> 5.7eggs          e could be mistaken for exponent.
 <li> +5.7E+2Hz        more challenging double.
 <li> $57              unit before number
 </ul>

### Parameters:
s - a String

### Returns:
a Datum containing the value.
### See Also:
<a href='Units.md#parse'>Units#parse(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=lookupDatum&unscoped_q=lookupDatum">[search for examples]</a>

***
<a name="modp"></a>
# modp
modp( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> amount, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> delta ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

return the modulo within the delta.  The result will always
 be a positive number.  For example:
 <table><tr><td>modp('-3days','7days')</td><td>4days</td></tr>
 <tr><td>modp('10days','7days')</td><td>3days</td></tr>
 </table>
 A typical use might be:
 <pre>%{code
 t= t + modp(t-phaseStart,span)
 }</pre>
 TODO: study inconsistencies with QDataset Ops modp.

### Parameters:
amount - a Datum
<br>delta - a Datum

### Returns:
the amount.

<a href="https://github.com/autoplot/dev/search?q=modp&unscoped_q=modp">[search for examples]</a>

***
<a name="numericalResolutionLimit"></a>
# numericalResolutionLimit
numericalResolutionLimit( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

return the numeric resolution of the Datum.  Note some Datum implementations
 have additional information which allows the measurement resolution
 to be reflected as well, and this should be much smaller.

### Parameters:
datum - a datum

### Returns:
a datum in the offset units.

<a href="https://github.com/autoplot/dev/search?q=numericalResolutionLimit&unscoped_q=numericalResolutionLimit">[search for examples]</a>

***
<a name="parse"></a>
# parse
parse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

attempt to parse the string as a datum.  Note that if the
 units aren't specified, then of course the Datum will be
 assumed to be dimensionless.  This also requires the the
 unit be registered already, and lookup should be used if
 the unit should be registered automatically.  
 Strings containing the unit UTC are parsed as times.  
 Strings containing an ISO8601 string like $Y-$m-$dT$H:$M are parsed as strings.

### Parameters:
s - the string representing the Datum, e.g. "5 Hz" (but not 5Hz).

### Returns:
the Datum

<a href="https://github.com/autoplot/dev/search?q=parse&unscoped_q=parse">[search for examples]</a>

***
<a name="parseValid"></a>
# parseValid
parseValid( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

parse the string which contains a valid representation of a
 a Datum.  A runtime exception is thrown when the string 
 cannot be parsed.

### Parameters:
s - the string representing the Datum, e.g. "5 Hz"

### Returns:
the Datum

<a href="https://github.com/autoplot/dev/search?q=parseValid&unscoped_q=parseValid">[search for examples]</a>

***
<a name="splitDatumString"></a>
# splitDatumString
splitDatumString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Split the string to separate magnitude component from units component.
 "5" &rarr; [ "5", "" ]
 "5 m" &rarr; [ "5", "m" ]
 "5m" &rarr; [ "5", "m" ]
 "4.5m^2" &rarr; [ "4.5", "m^2" ] 
 "4.5e6m^2" &rarr; [ "4.5e6", "m^2" ]
 "-1" &rarr; [ "-1", "" ]
 "-1s" &rarr; [ "-1", "s" ]
 "-1.0e-6s" &rarr; [ "-1e-6", "s" ]
 "5 Deg N" &rarr;  [ "5", "Deg N" ]
 " 10 days" &rarr; [ "10", "days" ]
 See http://jfaden.net:8080/hudson/job/autoplot-test037/ws/splitDatumString.jy

### Parameters:
s - the string to break up

### Returns:
two element array

<a href="https://github.com/autoplot/dev/search?q=splitDatumString&unscoped_q=splitDatumString">[search for examples]</a>

***
<a name="zeros"></a>
# zeros
zeros( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> count ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return "0" for 0, "0.0" for 1, "0.00" for 2, and so on.  This can be used
 in factory.newFormatter(formatString).

### Parameters:
count - number of decimal places following the decimal.

### Returns:
string for newFormatter.
### See Also:
<a href='DatumFormatterFactory.md#newFormatter'>DatumFormatterFactory#newFormatter(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=zeros&unscoped_q=zeros">[search for examples]</a>

