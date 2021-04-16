# org.autoplot.jythonsupport.ui.Utilutility methods, for example getting parameters from a script.
Util( )


***
<a name="getParams"></a>
# getParams
getParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

get the parameters for the script.

### Parameters:
env - null, or a script context that can contain values such as dom and PWD.
<br>src - the script, all in one string.
<br>params - null or default values for the parameters.
<br>mon - a ProgressMonitor

### Returns:
list of parameters.
### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/autoplot/jythonsupport/ui/ParametersFormPanel.md#doVariables'>org.autoplot.jythonsupport.ui.ParametersFormPanel#doVariables(java.util.Map, java.lang.String, java.util.Map, javax.swing.JPanel)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getParams&unscoped_q=getParams">[search for examples]</a>

