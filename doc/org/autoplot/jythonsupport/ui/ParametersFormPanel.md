# org.autoplot.jythonsupport.ui.ParametersFormPanelGUI component for controlling script parameters.
ParametersFormPanel( )


***
<a name="doVariables"></a>
# doVariables
doVariables( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a> paramsPanel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a>

Populates the JPanel with options.  See org.autoplot.jythonsupport.ui.Util.createForm.

### Parameters:
env - environment variables such as PWD and dom.
<br>f - the file containing the script.
<br>params - map containing any settings for the variables.
<br>paramsPanel - a JPanel

### Returns:
the FormData from the initial view, since some clients will not show a GUI when there are no parameters.

<a href="https://github.com/autoplot/dev/search?q=doVariables&unscoped_q=doVariables">[search for examples]</a>

doVariables( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a> zparamsPanel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a><br>
doVariables( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a> zparamsPanel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a><br>
***
<a name="getFormData"></a>
# getFormData
getFormData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a>

return the current state of the form data.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a>


<a href="https://github.com/autoplot/dev/search?q=getFormData&unscoped_q=getFormData">[search for examples]</a>

***
<a name="redoVariables"></a>
# redoVariables
redoVariables( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a> paramsPanel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Repopulates the JPanel with options, to be used when the parameters can change the params that are read in.

### Parameters:
env - environment variables such as PWD and dom.
<br>src - the script loaded into a string.
<br>params - map containing any settings for the variables.
<br>paramsPanel - the GUI which needs to be revalidated.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=redoVariables&unscoped_q=redoVariables">[search for examples]</a>

***
<a name="resetVariables"></a>
# resetVariables
resetVariables( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/ParametersFormPanel/FormData.html">org.autoplot.jythonsupport.ui.ParametersFormPanel.FormData</a> fd, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

extract the data from the form into params. Note, strings and URIs are 
 quoted, not sure why.

### Parameters:
fd - form data containing GUI references
<br>params - map to contain the settings for each parameter, reading from the GUI.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetVariables&unscoped_q=resetVariables">[search for examples]</a>

