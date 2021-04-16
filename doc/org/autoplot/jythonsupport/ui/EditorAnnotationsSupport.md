# org.autoplot.jythonsupport.ui.EditorAnnotationsSupportannotations support for the editor, marking program counter position 
 and errors.
***
<a name="ANNO_ERROR"></a>
# ANNO_ERROR

error marked in the code

***
<a name="ANNO_PROGRAM_COUNTER"></a>
# ANNO_PROGRAM_COUNTER

current interpreter position

***
<a name="ANNO_WARNING"></a>
# ANNO_WARNING

warning in the code

***
<a name="ANNO_CODE_HINT"></a>
# ANNO_CODE_HINT

warning in the code

***
<a name="ANNO_USAGE"></a>
# ANNO_USAGE

usage of a symbol in the code

***
<a name="annotateChars"></a>
# annotateChars
annotateChars( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

annotate the characters on the line.  This was introduced to highlite the location of symbol names.

### Parameters:
line - the line number, where 1 is the first line.
<br>i0 - the column number, where 1 is the first column.
<br>i1 - the last column number, exclusive.
<br>name - annotation type, such as "usage" or "error" see constants.
<br>text - the tooltip text.
<br>interp - null or the interpreter.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=annotateChars&unscoped_q=annotateChars">[search for examples]</a>

annotateChars( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="annotateError"></a>
# annotateError
annotateError( <a href="https://docs.oracle.com/javase/9/docs/api/PyException.html">PyException</a> ex, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

mark the error in the editor by looking at the python exception to get the line number.

### Parameters:
ex - the python exception
<br>offset - line offset from beginning of file where execution began.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=annotateError&unscoped_q=annotateError">[search for examples]</a>

***
<a name="annotateLine"></a>
# annotateLine
annotateLine( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

highlite the line by setting the background to color.  null clears the highlite.

### Parameters:
line - the line number to highlite.  1 is the first line.
<br>name - the name of the style, including "error" and "programCounter"
<br>text - annotation to display when hovering. Currently ignored.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=annotateLine&unscoped_q=annotateLine">[search for examples]</a>

annotateLine( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lline, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ltext, <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="clearAnnotations"></a>
# clearAnnotations
clearAnnotations(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove all annotations

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clearAnnotations&unscoped_q=clearAnnotations">[search for examples]</a>

clearAnnotations( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getExpressionLookup"></a>
# getExpressionLookup
getExpressionLookup(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorAnnotationsSupport/ExpressionLookup.html">org.autoplot.jythonsupport.ui.EditorAnnotationsSupport.ExpressionLookup</a>



### Returns:
org.autoplot.jythonsupport.ui.EditorAnnotationsSupport.ExpressionLookup


<a href="https://github.com/autoplot/dev/search?q=getExpressionLookup&unscoped_q=getExpressionLookup">[search for examples]</a>

***
<a name="getForInterp"></a>
# getForInterp
getForInterp( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorAnnotationsSupport/ExpressionLookup.html">org.autoplot.jythonsupport.ui.EditorAnnotationsSupport.ExpressionLookup</a>



### Parameters:
interp - a PythonInterpreter

### Returns:
org.autoplot.jythonsupport.ui.EditorAnnotationsSupport.ExpressionLookup


<a href="https://github.com/autoplot/dev/search?q=getForInterp&unscoped_q=getForInterp">[search for examples]</a>

***
<a name="getLinePosition"></a>
# getLinePosition
getLinePosition( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> line ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the position of the line in chars.  The second is exclusive.

### Parameters:
line - the line number 1 is the first line.

### Returns:
[st,en]

<a href="https://github.com/autoplot/dev/search?q=getLinePosition&unscoped_q=getLinePosition">[search for examples]</a>

***
<a name="getPreferredSize"></a>
# getPreferredSize
getPreferredSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>

The editor component should delegate to these.

### Returns:
the preferred size

<a href="https://github.com/autoplot/dev/search?q=getPreferredSize&unscoped_q=getPreferredSize">[search for examples]</a>

***
<a name="getSymbolAt"></a>
# getSymbolAt
getSymbolAt( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorTextPane.html">org.autoplot.jythonsupport.ui.EditorTextPane</a> editor, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> position ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the symbol (e.g. variable name) at the caret position, or "".

### Parameters:
editor - the code editor
<br>position - typically editor.getCarotPosition

### Returns:
the symbol (e.g. variable name) at the current caret location

<a href="https://github.com/autoplot/dev/search?q=getSymbolAt&unscoped_q=getSymbolAt">[search for examples]</a>

***
<a name="getToolTipText"></a>
# getToolTipText
getToolTipText( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> me ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

The editor component should delegate to these.

### Parameters:
me - a MouseEvent

### Returns:
the text

<a href="https://github.com/autoplot/dev/search?q=getToolTipText&unscoped_q=getToolTipText">[search for examples]</a>

***
<a name="scrollToOffset"></a>
# scrollToOffset
scrollToOffset( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

scroll to make sure offset is visible.

### Parameters:
offset - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=scrollToOffset&unscoped_q=scrollToOffset">[search for examples]</a>

***
<a name="setExpressionLookup"></a>
# setExpressionLookup
setExpressionLookup( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorAnnotationsSupport/ExpressionLookup.html">org.autoplot.jythonsupport.ui.EditorAnnotationsSupport.ExpressionLookup</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a EditorAnnotationsSupport.ExpressionLookup

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setExpressionLookup&unscoped_q=setExpressionLookup">[search for examples]</a>

