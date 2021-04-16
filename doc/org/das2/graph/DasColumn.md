# org.das2.graph.DasColumnDasColumn object represents the horizontal position on the canvas.
DasColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMin, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMax )
create a DasColumn with the normal position and no offsets.

DasColumn( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMin, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMax, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> emMin, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> emMax, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ptMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ptMax )
create a DasColumn

***
<a name="NULL"></a>
# NULL

placeholder for unassigned value.

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> minStr, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> maxStr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a>

makes a new DasColumn by parsing a string like "100%-5em+3pt" to get the offsets.
 The three qualifiers are "%", "em", and "pt", but "px" is allowed as well 
 as surely people will use that by mistake.  If an offset or the normal position
 is not specified, then 0 is used.

### Parameters:
canvas - the canvas for the layout, ignored when a parent DasColumn is used.
<br>parent - if non-null, this DasColumn is specified with respect to parent.
<br>minStr - a string like "0%+5em"
<br>maxStr - a string like "100%-7em"

### Returns:
a new DasColumn

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a><br>
***
<a name="createAttachedColumn"></a>
# createAttachedColumn
createAttachedColumn( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> pleft, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> pright ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a>

create a column that is positioned relative to this column.

### Parameters:
pleft - the normal position
<br>pright - the normal position

### Returns:
the new row.

<a href="https://github.com/autoplot/dev/search?q=createAttachedColumn&unscoped_q=createAttachedColumn">[search for examples]</a>

***
<a name="getWidth"></a>
# getWidth
getWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the width in points (pixels) of the column.

### Returns:
the width in points (pixels) of the column.

<a href="https://github.com/autoplot/dev/search?q=getWidth&unscoped_q=getWidth">[search for examples]</a>

***
<a name="left"></a>
# left
left(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return pixel location of the left of the column.

### Returns:
pixel location of the left of the column.

<a href="https://github.com/autoplot/dev/search?q=left&unscoped_q=left">[search for examples]</a>

***
<a name="right"></a>
# right
right(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return pixel location the right (non-inclusive) of the column.

### Returns:
pixel location the right (non-inclusive) of the column.

<a href="https://github.com/autoplot/dev/search?q=right&unscoped_q=right">[search for examples]</a>

