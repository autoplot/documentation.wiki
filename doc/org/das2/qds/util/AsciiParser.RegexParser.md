# org.das2.qds.util.AsciiParser.RegexParserparser uses a regular expression to match each record.
RegexParser( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/AsciiParser.html">org.das2.qds.util.AsciiParser</a> parser, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex )


***
<a name="fieldCount"></a>
# fieldCount
fieldCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=fieldCount&unscoped_q=fieldCount">[search for examples]</a>

fieldCount( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="fields"></a>
# fields
fields( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

show the fields found in the line.  This assumes the line 
 will match.

### Parameters:
line - a String

### Returns:
the groups.

<a href="https://github.com/autoplot/dev/search?q=fields&unscoped_q=fields">[search for examples]</a>

***
<a name="getNamedGroups"></a>
# getNamedGroups
getNamedGroups( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
regex - a String

### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=getNamedGroups&unscoped_q=getNamedGroups">[search for examples]</a>

***
<a name="readNextRecord"></a>
# readNextRecord
readNextRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
reader - a BufferedReader

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=readNextRecord&unscoped_q=readNextRecord">[search for examples]</a>

***
<a name="splitRecord"></a>
# splitRecord
splitRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fields ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
line - a String
<br>fields - a java.lang.String[]

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=splitRecord&unscoped_q=splitRecord">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="tryParseRecord"></a>
# tryParseRecord
tryParseRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> irec, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/DataSetBuilder.html">org.das2.qds.util.DataSetBuilder</a> builder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
line - a String
<br>irec - a int
<br>builder - a DataSetBuilder

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=tryParseRecord&unscoped_q=tryParseRecord">[search for examples]</a>

