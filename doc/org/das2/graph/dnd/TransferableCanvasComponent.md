# org.das2.graph.dnd.TransferableCanvasComponent
TransferableCanvasComponent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> axis )


TransferableCanvasComponent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot )


TransferableCanvasComponent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb )


***
<a name="CANVAS_COMPONENT_FLAVOR"></a>
# CANVAS_COMPONENT_FLAVOR



***
<a name="AXIS_FLAVOR"></a>
# AXIS_FLAVOR



***
<a name="PLOT_FLAVOR"></a>
# PLOT_FLAVOR



***
<a name="COLORBAR_FLAVOR"></a>
# COLORBAR_FLAVOR



***
<a name="getTransferData"></a>
# getTransferData
getTransferData( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a> flavor ) &rarr; Object

Returns an object which represents the data to be transferred.  The class
 of the object returned is defined by the representation class of the flavor.

### Parameters:
flavor - the requested flavor for the data

### Returns:
java.lang.Object

### See Also:
<a href='DataFlavor.md#getRepresentationClass'>DataFlavor#getRepresentationClass</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getTransferData&unscoped_q=getTransferData">[search for examples]</a>

***
<a name="getTransferDataFlavors"></a>
# getTransferDataFlavors
getTransferDataFlavors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a>

Returns an array of DataFlavor objects indicating the flavors the data
 can be provided in.  The array should be ordered according to preference
 for providing the data (from most richly descriptive to least descriptive).

### Returns:
an array of data flavors in which this data can be transferred

<a href="https://github.com/autoplot/dev/search?q=getTransferDataFlavors&unscoped_q=getTransferDataFlavors">[search for examples]</a>

***
<a name="isDataFlavorSupported"></a>
# isDataFlavorSupported
isDataFlavorSupported( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a> flavor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Returns whether or not the specified data flavor is supported for
 this object.

### Parameters:
flavor - the requested flavor for the data

### Returns:
boolean indicating whether or not the data flavor is supported

<a href="https://github.com/autoplot/dev/search?q=isDataFlavorSupported&unscoped_q=isDataFlavorSupported">[search for examples]</a>

