# org.autoplot.datasource.DataSourceEditorPanelUtilUtilities for URLs.
DataSourceEditorPanelUtil( )


***
<a name="getDataSourceEditorPanel"></a>
# getDataSourceEditorPanel
getDataSourceEditorPanel( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceEditorPanel.html">org.autoplot.datasource.DataSourceEditorPanel</a>

get an editor for the URI.  This must be inserted into the GUI, using getPanel.

### Parameters:
parent - a JPanel
<br>uri - a String

### Returns:
the editor panel.

<a href="https://github.com/autoplot/dev/search?q=getDataSourceEditorPanel&unscoped_q=getDataSourceEditorPanel">[search for examples]</a>

getDataSourceEditorPanel( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceEditorPanel.html">org.autoplot.datasource.DataSourceEditorPanel</a><br>
getDataSourceEditorPanel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceEditorPanel.html">org.autoplot.datasource.DataSourceEditorPanel</a><br>
***
<a name="getEditorByExt"></a>
# getEditorByExt
getEditorByExt( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> extension ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceEditorPanel.html">org.autoplot.datasource.DataSourceEditorPanel</a>

return the editor by the extension, like "cdf"

### Parameters:
extension - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceEditorPanel.html">org.autoplot.datasource.DataSourceEditorPanel</a>


<a href="https://github.com/autoplot/dev/search?q=getEditorByExt&unscoped_q=getEditorByExt">[search for examples]</a>

