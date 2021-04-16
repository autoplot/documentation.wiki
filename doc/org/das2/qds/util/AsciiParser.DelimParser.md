# org.das2.qds.util.AsciiParser.DelimParserDelimParser splits the line on a regex (like "," or "\\s+") to create the fields.
 Trailing and leading whitespace is ignored.
DelimParser( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fieldCount, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim )


***
<a name="header"></a>
# header



***
<a name="fieldCount"></a>
# fieldCount
fieldCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=fieldCount&unscoped_q=fieldCount">[search for examples]</a>

fieldCount( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="getDelim"></a>
# getDelim
getDelim(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the delimiter, which is a regex.  Examples include "," "\t", and "\s+"

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getDelim&unscoped_q=getDelim">[search for examples]</a>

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
<a name="setGuessUnits"></a>
# setGuessUnits
setGuessUnits( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> guess ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

if true, then try to guess the units of the data coming in.  If most
 fields will be non-enumeration, then the flag is cleared.

### Parameters:
guess - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setGuessUnits&unscoped_q=setGuessUnits">[search for examples]</a>

***
<a name="setShowException"></a>
# setShowException
setShowException( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowException&unscoped_q=setShowException">[search for examples]</a>

***
<a name="setSkipField"></a>
# setSkipField
setSkipField( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ifield, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> skip ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ifield - a int
<br>skip - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSkipField&unscoped_q=setSkipField">[search for examples]</a>

***
<a name="splitRecord"></a>
# splitRecord
splitRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> input, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fields ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
input - a String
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

