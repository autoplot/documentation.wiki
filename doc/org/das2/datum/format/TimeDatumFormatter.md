# org.das2.datum.format.TimeDatumFormatterFormatter is configured with strings of SimpleDateFormat (yyyy-MM-DD)
 or % percent format (%Y-%m-%d) specifiers.  
 SimpleDateFormat is discouraged because most other parts of das2 use the
 shorter form.
 This does not support formats with seconds but no hours and minutes, like "$Y $j $S"
TimeDatumFormatter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> formatString )
Creates a new instance of TimeDatumFormatter

***
<a name="DEFAULT"></a>
# DEFAULT

yyyy-MM-dd'T'HH:mm:ss.SSS'Z

***
<a name="DAYS"></a>
# DAYS

yyyy-MM-dd

***
<a name="DAY_OF_YEAR"></a>
# DAY_OF_YEAR

yyyy-JJJ

***
<a name="DOY_DAYS"></a>
# DOY_DAYS

yyyy-MM-dd (JJJ)

***
<a name="YEARS"></a>
# YEARS

yyyy

***
<a name="MONTHS"></a>
# MONTHS

yyyy-MM

***
<a name="HOURS"></a>
# HOURS

yyyy-MM-dd HH:'00'

***
<a name="MINUTES"></a>
# MINUTES

HH:mm

***
<a name="SECONDS"></a>
# SECONDS

HH:mm:ss

***
<a name="MILLISECONDS"></a>
# MILLISECONDS

HH:mm:ss.SSS

***
<a name="MICROSECONDS"></a>
# MICROSECONDS

HH:mm:ss.SSSSSS

***
<a name="NANOSECONDS"></a>
# NANOSECONDS

HH:mm:ss.SSSSSSSSS

***
<a name="format"></a>
# format
format( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> datum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
datum - a Datum

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=format&unscoped_q=format">[search for examples]</a>

***
<a name="formatterForScale"></a>
# formatterForScale
formatterForScale( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> scale, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> context ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/TimeDatumFormatter.html">org.das2.datum.format.TimeDatumFormatter</a>

returns a TimeDatumFormatter suitable for the specified scale and context.
 Context may be null to indicate that the formatted string will be interpreted
 outside of any context.

### Parameters:
scale - the length we wish to represent, such as TimeUtil.HOUR
<br>context - the context for the formatter, or null if the formatted string
   will be interpreted outside of any context.

### Returns:
the formatter.

<a href="https://github.com/autoplot/dev/search?q=formatterForScale&unscoped_q=formatterForScale">[search for examples]</a>

formatterForScale( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> scale, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> context, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> useDOY ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/TimeDatumFormatter.html">org.das2.datum.format.TimeDatumFormatter</a><br>
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

