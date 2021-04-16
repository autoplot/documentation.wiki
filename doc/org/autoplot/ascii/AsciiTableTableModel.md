# org.autoplot.ascii.AsciiTableTableModelYou will need to:
 <tt>
 model.setParser(parser);
 this.jTable1.setModel(model);
 model.setFile(file);
 jTable1.setDefaultRenderer(Object.class, new ColSpanTableCellRenderer());
 AsciiParser.DelimParser p;
 try {
    p = parser.setDelimParser(f, AsciiParser.DELIM_COMMA);
    model.setRecParser(p);
 }
 </tt>
AsciiTableTableModel( )


***
<a name="PROP_FILE"></a>
# PROP_FILE



***
<a name="PROP_RECPARSER"></a>
# PROP_RECPARSER



***
<a name="PROP_PARSER"></a>
# PROP_PARSER



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="getColumnCount"></a>
# getColumnCount
getColumnCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getColumnCount&unscoped_q=getColumnCount">[search for examples]</a>

***
<a name="getFile"></a>
# getFile
getFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getFile&unscoped_q=getFile">[search for examples]</a>

***
<a name="getLine"></a>
# getLine
getLine( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> skip ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
skip - a int

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLine&unscoped_q=getLine">[search for examples]</a>

***
<a name="getParser"></a>
# getParser
getParser(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/AsciiParser.html">org.das2.qds.util.AsciiParser</a>



### Returns:
org.das2.qds.util.AsciiParser


<a href="https://github.com/autoplot/dev/search?q=getParser&unscoped_q=getParser">[search for examples]</a>

***
<a name="getRecParser"></a>
# getRecParser
getRecParser(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/AsciiParser/RecordParser.html">org.das2.qds.util.AsciiParser.RecordParser</a>



### Returns:
org.das2.qds.util.AsciiParser.RecordParser


<a href="https://github.com/autoplot/dev/search?q=getRecParser&unscoped_q=getRecParser">[search for examples]</a>

***
<a name="getRowCount"></a>
# getRowCount
getRowCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getRowCount&unscoped_q=getRowCount">[search for examples]</a>

***
<a name="getValueAt"></a>
# getValueAt
getValueAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> column ) &rarr; Object



### Parameters:
row - a int
<br>column - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getValueAt&unscoped_q=getValueAt">[search for examples]</a>

***
<a name="isColSpan"></a>
# isColSpan
isColSpan( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
row - a int
<br>column - a int

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isColSpan&unscoped_q=isColSpan">[search for examples]</a>

***
<a name="isRecord"></a>
# isRecord
isRecord( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the row is believed to be a record.  If it is not,
 then the entire line is returned for each column, and the
 ColSpanTableCellRenderer should be used.

### Parameters:
row - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isRecord&unscoped_q=isRecord">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="setFile"></a>
# setFile
setFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
file - a File

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFile&unscoped_q=setFile">[search for examples]</a>

***
<a name="setParser"></a>
# setParser
setParser( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/AsciiParser.html">org.das2.qds.util.AsciiParser</a> parser ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
parser - a AsciiParser

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParser&unscoped_q=setParser">[search for examples]</a>

***
<a name="setRecParser"></a>
# setRecParser
setRecParser( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/AsciiParser/RecordParser.html">org.das2.qds.util.AsciiParser.RecordParser</a> recParser ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
recParser - a AsciiParser.RecordParser

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRecParser&unscoped_q=setRecParser">[search for examples]</a>

