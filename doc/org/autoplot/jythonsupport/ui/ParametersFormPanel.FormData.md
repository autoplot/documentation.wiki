# org.autoplot.jythonsupport.ui.ParametersFormPanel.FormDatarepresent the data on the form.
FormData( )


***
<a name="count"></a>
# count



***
<a name="implement"></a>
# implement
implement( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> param, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Convert the parameter to Jython types.
<blockquote><pre>
 T (TimeRange)
 A (String)
 F (Double or Integer)
 R (URI)
 L (URL) a resource URL (local file or web file).
 D Datum
 S DatumRange
 </pre></blockquote>

### Parameters:
interp - the interpreter
<br>param - the param name
<br>value - the param value

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=implement&unscoped_q=implement">[search for examples]</a>

