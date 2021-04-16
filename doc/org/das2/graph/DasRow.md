# org.das2.graph.DasRowDasRow object represents the vertical position on the canvas.
DasRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> top, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> bottom )
create a DasRow with the normal position and no offsets.

DasRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMin, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nMax, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> emMin, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> emMax, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ptMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ptMax )
create a DasRow

***
<a name="NULL"></a>
# NULL

placeholder for unassigned value.

***
<a name="bottom"></a>
# bottom
bottom(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the device location of the bottom (non-inclusive) of the row.

### Returns:
the device location of the bottom (non-inclusive) of the row.

<a href="https://github.com/autoplot/dev/search?q=bottom&unscoped_q=bottom">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> minStr, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> maxStr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a>

makes a new DasRow by parsing a string like "100%-5em+3pt" to get the offsets.
 The three qualifiers are "%", "em", and "pt", but "px" is allowed as well 
 as surely people will use that by mistake.  If an offset or the normal position
 is not specified, then 0 is used.

### Parameters:
canvas - the canvas for the layout, ignored when a parent DasRow is used.
<br>parent - if non-null, this DasRow is specified with respect to parent.
<br>minStr - a string like "0%+5em"
<br>maxStr - a string like "100%-7em"

### Returns:
a new DasRow.

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a><br>
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> iplot, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nplot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a><br>
***
<a name="createAttachedRow"></a>
# createAttachedRow
createAttachedRow( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> ptop, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> pbottom ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a>

create a row that is positioned relative to this row.

### Parameters:
ptop - the normal position
<br>pbottom - the normal position

### Returns:
the new row.

<a href="https://github.com/autoplot/dev/search?q=createAttachedRow&unscoped_q=createAttachedRow">[search for examples]</a>

***
<a name="createSubRow"></a>
# <del>createSubRow</del>
Deprecated: This created a row that was not attached to anything, so
 it was simply a convenience method that didn't save much effort.
***
<a name="getHeight"></a>
# getHeight
getHeight(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the height in points (pixels) of the row.

### Returns:
the height in points (pixels) of the row.

<a href="https://github.com/autoplot/dev/search?q=getHeight&unscoped_q=getHeight">[search for examples]</a>

***
<a name="top"></a>
# top
top(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the device location of the top of the row.

### Returns:
the device location of the top of the row.

<a href="https://github.com/autoplot/dev/search?q=top&unscoped_q=top">[search for examples]</a>

