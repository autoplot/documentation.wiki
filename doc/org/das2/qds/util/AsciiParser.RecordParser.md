# org.das2.qds.util.AsciiParser.RecordParser
***
<a name="fieldCount"></a>
# fieldCount
fieldCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

indicate the number of fields this RecordParser is 
 expecting on each line.

### Returns:
the field count.

<a href="https://github.com/autoplot/dev/search?q=fieldCount&unscoped_q=fieldCount">[search for examples]</a>

fieldCount( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="readNextRecord"></a>
# readNextRecord
readNextRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the next record in a String, or null of no more records exist.

### Parameters:
reader - a BufferedReader

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=readNextRecord&unscoped_q=readNextRecord">[search for examples]</a>

***
<a name="splitRecord"></a>
# splitRecord
splitRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fields ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

attempts to extract fields from the record, returning true if
 the record could be split.

### Parameters:
line - the line from the file.
<br>fields - array to store the fields.  fieldCount() should be used
 to determine the length of the array.

### Returns:
true if the line is a record that can be split into fields.

<a href="https://github.com/autoplot/dev/search?q=splitRecord&unscoped_q=splitRecord">[search for examples]</a>

***
<a name="tryParseRecord"></a>
# tryParseRecord
tryParseRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> irec, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/DataSetBuilder.html">org.das2.qds.util.DataSetBuilder</a> builder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the line appears to be a record.  If it is a record,
 then the record is inserted into the builder.

### Parameters:
line - the line from the file.
<br>irec - the record number
<br>builder - the builder into which the data is inserted.

### Returns:
true if the line appeared to be a record.

<a href="https://github.com/autoplot/dev/search?q=tryParseRecord&unscoped_q=tryParseRecord">[search for examples]</a>

