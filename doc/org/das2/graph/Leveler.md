# org.das2.graph.LevelerManages a set of rows or columns, making sure they fill a space without
 overlapping.  This is an ancient class that would manage a set of rows to support a 
 PaPCo- or Autoplot-like application.
Leveler( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent )


Leveler( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row )


***
<a name="addRow"></a>
# addRow
addRow( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nposition, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> weight ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a>



### Parameters:
nposition - a double
<br>weight - a double

### Returns:
org.das2.graph.DasRow


<a href="https://github.com/autoplot/dev/search?q=addRow&unscoped_q=addRow">[search for examples]</a>

addRow( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nposition ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a><br>
addRow(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a><br>
***
<a name="deleteRow"></a>
# deleteRow
deleteRow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
row - a DasRow

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deleteRow&unscoped_q=deleteRow">[search for examples]</a>

***
<a name="getPosition"></a>
# getPosition
getPosition( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
row - a DasRow

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getPosition&unscoped_q=getPosition">[search for examples]</a>

***
<a name="getRows"></a>
# getRows
getRows(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

returns a copy of the List of the Row objects.

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getRows&unscoped_q=getRows">[search for examples]</a>

***
<a name="getWeight"></a>
# getWeight
getWeight( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
row - a DasRow

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getWeight&unscoped_q=getWeight">[search for examples]</a>

***
<a name="rowCount"></a>
# rowCount
rowCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rowCount&unscoped_q=rowCount">[search for examples]</a>

***
<a name="setBottomMargin"></a>
# setBottomMargin
setBottomMargin( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nmargin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
nmargin - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBottomMargin&unscoped_q=setBottomMargin">[search for examples]</a>

***
<a name="setInsideMargin"></a>
# setInsideMargin
setInsideMargin( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
n - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setInsideMargin&unscoped_q=setInsideMargin">[search for examples]</a>

***
<a name="setTopMargin"></a>
# setTopMargin
setTopMargin( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> nmargin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
nmargin - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTopMargin&unscoped_q=setTopMargin">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="whichRow"></a>
# whichRow
whichRow( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a>



### Parameters:
y - a int

### Returns:
org.das2.graph.DasRow


<a href="https://github.com/autoplot/dev/search?q=whichRow&unscoped_q=whichRow">[search for examples]</a>

