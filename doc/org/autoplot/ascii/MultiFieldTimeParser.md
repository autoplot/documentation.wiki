# org.autoplot.ascii.MultiFieldTimeParserParse the record by recombining the separated fields, then parsing
 the combined string.

 2010/03/11: Indeterminate field length is used when one field is in a record.
 2010/03/11: The last field, if just one digit type (%S), can contain fractional part.
MultiFieldTimeParser( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> firstColumn, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> timeFormats, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/TimeParser.html">org.das2.datum.TimeParser</a> parser, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units )


***
<a name="parseField"></a>
# parseField
parseField( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> field, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> columnIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Either the field is accumulated in a string, and the entire string is parsed for the last field.

### Parameters:
field - the contents of the field.
<br>columnIndex - the index of the column in the table.

### Returns:
0 or the value for the time unit if it's the last field.

<a href="https://github.com/autoplot/dev/search?q=parseField&unscoped_q=parseField">[search for examples]</a>

