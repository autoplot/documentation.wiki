# org.autoplot.dom.CanvasControllerController for canvases.
CanvasController( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a> canvas )


***
<a name="addColumn"></a>
# addColumn
addColumn(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Column.html">org.autoplot.dom.Column</a>

add a column to the application to the right of the other columns.

### Returns:
the column

<a href="https://github.com/autoplot/dev/search?q=addColumn&unscoped_q=addColumn">[search for examples]</a>

***
<a name="addColumns"></a>
# addColumns
addColumns( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> count ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

add columns to the current plot.

### Parameters:
count - number of columns to add

### Returns:
a list of the new Columns.

<a href="https://github.com/autoplot/dev/search?q=addColumns&unscoped_q=addColumns">[search for examples]</a>

***
<a name="addRow"></a>
# addRow
addRow(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Row.html">org.autoplot.dom.Row</a>

add a row to the application, below.

### Returns:
the row

<a href="https://github.com/autoplot/dev/search?q=addRow&unscoped_q=addRow">[search for examples]</a>

***
<a name="addRows"></a>
# addRows
addRows( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> count ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

add rows below the current plot.

### Parameters:
count - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=addRows&unscoped_q=addRows">[search for examples]</a>

addRows( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> count, Object dir ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="getDasCanvas"></a>
# getDasCanvas
getDasCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>



### Returns:
org.das2.graph.DasCanvas


<a href="https://github.com/autoplot/dev/search?q=getDasCanvas&unscoped_q=getDasCanvas">[search for examples]</a>

***
<a name="getDropTargetListener"></a>
# getDropTargetListener
getDropTargetListener(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/dnd/DropTargetListener.html">java.awt.dnd.DropTargetListener</a>



### Returns:
java.awt.dnd.DropTargetListener


<a href="https://github.com/autoplot/dev/search?q=getDropTargetListener&unscoped_q=getDropTargetListener">[search for examples]</a>

***
<a name="getRowFor"></a>
# getRowFor
getRowFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Row.html">org.autoplot.dom.Row</a>



### Parameters:
domPlot - a Plot

### Returns:
org.autoplot.dom.Row


<a href="https://github.com/autoplot/dev/search?q=getRowFor&unscoped_q=getRowFor">[search for examples]</a>

***
<a name="indicateSelection"></a>
# indicateSelection
indicateSelection( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> selectedItems ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

flash the selected plots and plotElements, by temporarily 
 adding a painter to the canvas.

### Parameters:
selectedItems - the items to flash.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=indicateSelection&unscoped_q=indicateSelection">[search for examples]</a>

***
<a name="maybeAddColumn"></a>
# maybeAddColumn
maybeAddColumn( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Column.html">org.autoplot.dom.Column</a>

add a column with the spec (e.g. "30%+1em,60%-4em").  If another column with 
 the same spec is found, then just return that column.

### Parameters:
spec - spec like "30%+1em,60%-4em"

### Returns:
a column that implements.

<a href="https://github.com/autoplot/dev/search?q=maybeAddColumn&unscoped_q=maybeAddColumn">[search for examples]</a>

***
<a name="maybeAddRow"></a>
# maybeAddRow
maybeAddRow( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Row.html">org.autoplot.dom.Row</a>

add a row with the spec (e.g. "30%+1em,60%-4em").  If another row with 
 the same spec is found, then just return that row.

### Parameters:
spec - spec like "30%+1em,60%-4em"

### Returns:
a row that implements.

<a href="https://github.com/autoplot/dev/search?q=maybeAddRow&unscoped_q=maybeAddRow">[search for examples]</a>

***
<a name="setColumn"></a>
# setColumn
setColumn( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

support legacy column property of canvas

### Parameters:
column - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColumn&unscoped_q=setColumn">[search for examples]</a>

***
<a name="setDimensions"></a>
# setDimensions
setDimensions( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the height and width in one atomic operation.

### Parameters:
width - a int
<br>height - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDimensions&unscoped_q=setDimensions">[search for examples]</a>

***
<a name="setDropTargetListener"></a>
# setDropTargetListener
setDropTargetListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/dnd/DropTargetListener.html">java.awt.dnd.DropTargetListener</a> list ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
list - a DropTargetListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDropTargetListener&unscoped_q=setDropTargetListener">[search for examples]</a>

***
<a name="setRow"></a>
# setRow
setRow( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

support legacy row property of canvas

### Parameters:
row - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRow&unscoped_q=setRow">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

