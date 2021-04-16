# org.das2.jythoncompletion.CompletionSupportsupport functions for Jython editor completions.
***
<a name="checkJavaSubClass"></a>
# checkJavaSubClass
checkJavaSubClass( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> editor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a>

is the carot within a subclass of an identifiable Java class?
 TODO: this is a proof-of-concept kludge right now, where it just looks for g.*

### Parameters:
editor - a JTextComponent

### Returns:
null or the CompletionContext for this.

<a href="https://github.com/autoplot/dev/search?q=checkJavaSubClass&unscoped_q=checkJavaSubClass">[search for examples]</a>

***
<a name="getCompletionContext"></a>
# getCompletionContext
getCompletionContext( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> editor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a>

get the completion context for the editor at the carot position.

### Parameters:
editor - the editor component containing the script and the carot position.

### Returns:
the completion context

<a href="https://github.com/autoplot/dev/search?q=getCompletionContext&unscoped_q=getCompletionContext">[search for examples]</a>

getCompletionContext( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pos, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a><br>
