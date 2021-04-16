# org.autoplot.datasource.DataSourceFormatEditorPanelsimilar to DataSourceEditorPanel, this one is arguments for output.
***
<a name="getPanel"></a>
# getPanel
getPanel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a>

return the editor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a>


<a href="https://github.com/autoplot/dev/search?q=getPanel&unscoped_q=getPanel">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the URI configured by the editor.  This should be the fully-qualified
 URI, with the "vap+<ext>:" scheme.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="setURI"></a>
# setURI
setURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

initialize the editor to edit this URI.  This may be incomplete, and the editor
 should make it valid so getUri is valid.

### Parameters:
uri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setURI&unscoped_q=setURI">[search for examples]</a>

