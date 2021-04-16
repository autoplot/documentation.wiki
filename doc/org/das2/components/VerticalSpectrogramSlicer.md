# org.das2.components.VerticalSpectrogramSlicer
***
<a name="addAction"></a>
# addAction
addAction( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a> a ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a button

### Parameters:
a - the action for the button.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addAction&unscoped_q=addAction">[search for examples]</a>

***
<a name="clear"></a>
# clear
clear( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

clear the current dataset to avoid units errors.  If the
 new dataset can be used, use it.

### Parameters:
tds - the new dataset

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clear&unscoped_q=clear">[search for examples]</a>

***
<a name="createSlicer"></a>
# createSlicer
createSlicer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSetConsumer.html">org.das2.dataset.TableDataSetConsumer</a> dataSetConsumer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/VerticalSpectrogramSlicer.html">org.das2.components.VerticalSpectrogramSlicer</a>



### Parameters:
plot - a DasPlot
<br>dataSetConsumer - a TableDataSetConsumer

### Returns:
org.das2.components.VerticalSpectrogramSlicer


<a href="https://github.com/autoplot/dev/search?q=createSlicer&unscoped_q=createSlicer">[search for examples]</a>

createSlicer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSetConsumer.html">org.das2.dataset.TableDataSetConsumer</a> dataSetConsumer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/VerticalSpectrogramSlicer.html">org.das2.components.VerticalSpectrogramSlicer</a><br>
***
<a name="dataPointSelected"></a>
# dataPointSelected
dataPointSelected( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataPointSelectionEvent.html">org.das2.event.DataPointSelectionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

show the slice at the data point selected.

### Parameters:
e - the selection event containing the data point.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dataPointSelected&unscoped_q=dataPointSelected">[search for examples]</a>

***
<a name="dispose"></a>
# dispose
dispose(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

dispose of the popup slicer.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dispose&unscoped_q=dispose">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

provide access to the dataset

### Returns:
the dataset.

<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getMarkColor"></a>
# getMarkColor
getMarkColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

the color for the mark (vertical bar) indicating slice position

### Returns:
the mark color

<a href="https://github.com/autoplot/dev/search?q=getMarkColor&unscoped_q=getMarkColor">[search for examples]</a>

***
<a name="setMarkColor"></a>
# setMarkColor
setMarkColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> markColor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the color for the mark (vertical bar) indicating slice position
 Color(230,230,230) is the default.

### Parameters:
markColor - the color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setMarkColor&unscoped_q=setMarkColor">[search for examples]</a>

***
<a name="showPopup"></a>
# showPopup
showPopup(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showPopup&unscoped_q=showPopup">[search for examples]</a>

