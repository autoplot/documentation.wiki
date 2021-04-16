# org.autoplot.scriptconsole.ScriptPanelSupportError annotations, saveAs, etc.
***
<a name="PROP_INTERRUPTABLE"></a>
# PROP_INTERRUPTABLE



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="annotateError"></a>
# annotateError
annotateError( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> ex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

march through the stack trace looking for any Jython references.

### Parameters:
ex - the exception

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=annotateError&unscoped_q=annotateError">[search for examples]</a>

annotateError( <a href="https://docs.oracle.com/javase/9/docs/api/PyException.html">PyException</a> ex, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset, <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getInterruptible"></a>
# getInterruptible
getInterruptible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/InteractiveInterpreter.html">InteractiveInterpreter</a>

return the interruptible InteractiveInterpreter that runs the script.

### Returns:
the interruptible

<a href="https://github.com/autoplot/dev/search?q=getInterruptible&unscoped_q=getInterruptible">[search for examples]</a>

***
<a name="getSaveFile"></a>
# getSaveFile
getSaveFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the save file name with a save file dialog.

### Returns:
response code, such as JFileChooser.APPROVE_OPTION or JFileChooser.CANCEL_OPTION
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/javax/swing/JFileChooser.md#showSaveDialog'>javax.swing.JFileChooser#showSaveDialog(java.awt.Component)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getSaveFile&unscoped_q=getSaveFile">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
