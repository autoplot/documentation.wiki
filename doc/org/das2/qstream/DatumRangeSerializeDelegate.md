# org.das2.qstream.DatumRangeSerializeDelegateThis serialize delegate assumes the formatted object is a time range,
 and if it doesn't parse then it's a datum range.  Time Ranges
 may be explicitly declared with "time:" prefix.
DatumRangeSerializeDelegate( )


***
<a name="format"></a>
# format
format( Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
o - a Object

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=format&unscoped_q=format">[search for examples]</a>

***
<a name="parse"></a>
# parse
parse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> typeId, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; Object



### Parameters:
typeId - a String
<br>s - a String

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=parse&unscoped_q=parse">[search for examples]</a>

***
<a name="typeId"></a>
# typeId
typeId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
clas - a java.lang.Class

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=typeId&unscoped_q=typeId">[search for examples]</a>

***
<a name="xmlFormat"></a>
# xmlFormat
xmlFormat( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> doc, Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Parameters:
doc - a Document
<br>o - a Object

### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=xmlFormat&unscoped_q=xmlFormat">[search for examples]</a>

***
<a name="xmlParse"></a>
# xmlParse
xmlParse( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> e ) &rarr; Object



### Parameters:
e - a Element

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=xmlParse&unscoped_q=xmlParse">[search for examples]</a>

