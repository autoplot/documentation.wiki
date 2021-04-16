# org.das2.jythoncompletion.Utilities
Utilities( )


***
<a name="getLineNumberForOffset"></a>
# getLineNumberForOffset
getLineNumberForOffset( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTextArea.html">javax.swing.JTextArea</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the line number that contains the offset.

### Parameters:
a - a JTextArea
<br>offset - a int

### Returns:
the line number, zero is the first line.

<a href="https://github.com/autoplot/dev/search?q=getLineNumberForOffset&unscoped_q=getLineNumberForOffset">[search for examples]</a>

***
<a name="getRowEnd"></a>
# getRowEnd
getRowEnd( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> editor, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the offset of the last character of the line.

### Parameters:
editor - a JTextComponent
<br>pos - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getRowEnd&unscoped_q=getRowEnd">[search for examples]</a>

getRowEnd( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTextArea.html">javax.swing.JTextArea</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="getRowStart"></a>
# getRowStart
getRowStart( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> editor, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the offset of the first character of the line.
 See javax.swing.text.Utilities, it's the same thing.

### Parameters:
editor - a JTextComponent
<br>pos - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getRowStart&unscoped_q=getRowStart">[search for examples]</a>

getRowStart( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTextArea.html">javax.swing.JTextArea</a> a, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="getWordAt"></a>
# getWordAt
getWordAt( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTextPane.html">javax.swing.JTextPane</a> logTextArea, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> caret ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

look for adjacent whitespace to identify the word at the location.

### Parameters:
logTextArea - a JTextPane
<br>caret - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getWordAt&unscoped_q=getWordAt">[search for examples]</a>

