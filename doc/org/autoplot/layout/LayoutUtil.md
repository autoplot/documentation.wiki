# org.autoplot.layout.LayoutUtilutility methods for adjusting canvas layout.
LayoutUtil( )


***
<a name="autolayout"></a>
# autolayout
autolayout( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> marginRow, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> marginColumn ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

resets the layout on the canvas so that labels are not clipped (somewhat).
 Child row and columns are inspected as well, and it's assumed that adjusting
 this row and column (Autoplot's margin row and column), that everyone will be correctly adjusted.
 
 We calculate bounds on each component dependent on the row and column, then
 the region outside the canvas determines how much the row and column should
 be brought in.

### Parameters:
canvas - a DasCanvas
<br>marginRow - a DasRow
<br>marginColumn - a DasColumn

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=autolayout&unscoped_q=autolayout">[search for examples]</a>

***
<a name="getChildBounds"></a>
# getChildBounds
getChildBounds( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> col ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>

look for attached columns, get the bounds of all attachments.  For 
 example, this includes the bounds of a colorbar attached to the plot.

### Parameters:
col - a DasColumn

### Returns:
the bounds of all children, or null.

<a href="https://github.com/autoplot/dev/search?q=getChildBounds&unscoped_q=getChildBounds">[search for examples]</a>

getChildBounds( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a><br>
***
<a name="getChildColumns"></a>
# getChildColumns
getChildColumns( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasDevicePosition.html">org.das2.graph.DasDevicePosition</a> col ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

Return a list of DasColumns where the parent is the given column.

### Parameters:
col - the column

### Returns:
list of columns.

<a href="https://github.com/autoplot/dev/search?q=getChildColumns&unscoped_q=getChildColumns">[search for examples]</a>

***
<a name="normalizeRows"></a>
# normalizeRows
normalizeRows( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

preserve pixel locations of the rows, with corrections to the marginRow.

### Parameters:
canvas - a Canvas

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=normalizeRows&unscoped_q=normalizeRows">[search for examples]</a>

normalizeRows( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> em, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> marginRow, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> rows ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
