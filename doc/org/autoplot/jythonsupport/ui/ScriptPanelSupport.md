# org.autoplot.jythonsupport.ui.ScriptPanelSupport
ScriptPanelSupport( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorTextPane.html">org.autoplot.jythonsupport.ui.EditorTextPane</a> editor )


***
<a name="PROP_DIRTY"></a>
# PROP_DIRTY



***
<a name="PROP_FILE"></a>
# PROP_FILE



***
<a name="addCaretLabel"></a>
# addCaretLabel
addCaretLabel( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JLabel.html">javax.swing.JLabel</a> caretPositionLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

used by script panel.

### Parameters:
caretPositionLabel - a JLabel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addCaretLabel&unscoped_q=addCaretLabel">[search for examples]</a>

***
<a name="addFileLabel"></a>
# addFileLabel
addFileLabel( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JLabel.html">javax.swing.JLabel</a> fileNameLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

used by the script panel.

### Parameters:
fileNameLabel - a JLabel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addFileLabel&unscoped_q=addFileLabel">[search for examples]</a>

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
<a name="getFile"></a>
# getFile
getFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Returns:
java.io.File


<a href="https://github.com/autoplot/dev/search?q=getFile&unscoped_q=getFile">[search for examples]</a>

***
<a name="isDirty"></a>
# isDirty
isDirty(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDirty&unscoped_q=isDirty">[search for examples]</a>

***
<a name="loadFile"></a>
# loadFile
loadFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
file - a File

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=loadFile&unscoped_q=loadFile">[search for examples]</a>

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
<a name="setDirty"></a>
# setDirty
setDirty( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dirty ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dirty - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDirty&unscoped_q=setDirty">[search for examples]</a>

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
<a name="setReadOnly"></a>
# setReadOnly
setReadOnly(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the save status to read only.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReadOnly&unscoped_q=setReadOnly">[search for examples]</a>

