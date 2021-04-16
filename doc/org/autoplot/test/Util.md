# org.autoplot.test.Util
Util( )


***
<a name="pushContextMenu"></a>
# pushContextMenu
pushContextMenu( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> items ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenuItem.html">javax.swing.JMenuItem</a>

push the context menu item identified by the items.  This is a
 list of regular expressions identifying the levels.

### Parameters:
c - the focus plot
<br>items - labels, eg [ "Plot Style", "Series" ]

### Returns:
the JMenuItem found, which has been pushed.

<a href="https://github.com/autoplot/dev/search?q=pushContextMenu&unscoped_q=pushContextMenu">[search for examples]</a>

***
<a name="reportLogger"></a>
# reportLogger
reportLogger( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

print a report about the logger to stderr.

### Parameters:
l - a Logger

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reportLogger&unscoped_q=reportLogger">[search for examples]</a>

***
<a name="waitUntilBusy"></a>
# waitUntilBusy
waitUntilBusy( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> timeout, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

wait until dom.controller.pendingChanges becomes true.

### Parameters:
timeout - timeout in milliseconds.
<br>dom - the application.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=waitUntilBusy&unscoped_q=waitUntilBusy">[search for examples]</a>

