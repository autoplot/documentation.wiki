# org.das2.graph.EventsRenderer.TextSpecifier
***
<a name="getText"></a>
# getText
getText( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the text for the given datum.  null may be returned, indicating the
 default String.valueOf(d) should be used.

### Parameters:
range - the range of the event
<br>d - the Datum associated with the range

### Returns:
the string for the datum and range shown in a popup.

<a href="https://github.com/autoplot/dev/search?q=getText&unscoped_q=getText">[search for examples]</a>

