# org.das2.graph.SpectrogramRendererRenderer for spectrograms.  A setting for rebinning data controls how data is binned into pixel space,
 for example by nearest neighbor or interpolation.
SpectrogramRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> colorBar )


***
<a name="CONTROL_KEY_REBIN"></a>
# CONTROL_KEY_REBIN



***
<a name="PROP_REBINNER"></a>
# PROP_REBINNER



***
<a name="PROP_CADENCECHECK"></a>
# PROP_CADENCECHECK



***
<a name="acceptContext"></a>
# acceptContext
acceptContext( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
x - a int
<br>y - a int

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=acceptContext&unscoped_q=acceptContext">[search for examples]</a>

***
<a name="getConsumedDataSet"></a>
# getConsumedDataSet
getConsumedDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getConsumedDataSet&unscoped_q=getConsumedDataSet">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

***
<a name="getFillColor"></a>
# getFillColor
getFillColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Getter for property fillColor.

### Returns:
Value of property fillColor.

<a href="https://github.com/autoplot/dev/search?q=getFillColor&unscoped_q=getFillColor">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getListLabel"></a>
# getListLabel
getListLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getListLabel&unscoped_q=getListLabel">[search for examples]</a>

***
<a name="getRebinner"></a>
# getRebinner
getRebinner(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/SpectrogramRenderer/RebinnerEnum.html">org.das2.graph.SpectrogramRenderer.RebinnerEnum</a>

Getter for property rebinner.

### Returns:
Value of property rebinner.

<a href="https://github.com/autoplot/dev/search?q=getRebinner&unscoped_q=getRebinner">[search for examples]</a>

***
<a name="getZAxis"></a>
# getZAxis
getZAxis(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a>



### Returns:
org.das2.graph.DasAxis


<a href="https://github.com/autoplot/dev/search?q=getZAxis&unscoped_q=getZAxis">[search for examples]</a>

***
<a name="isCadenceCheck"></a>
# isCadenceCheck
isCadenceCheck(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCadenceCheck&unscoped_q=isCadenceCheck">[search for examples]</a>

***
<a name="isPrint300dpi"></a>
# isPrint300dpi
isPrint300dpi(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property draw300dpi.

### Returns:
Value of property draw300dpi.

<a href="https://github.com/autoplot/dev/search?q=isPrint300dpi&unscoped_q=isPrint300dpi">[search for examples]</a>

***
<a name="isSliceRebinnedData"></a>
# isSliceRebinnedData
isSliceRebinnedData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property sliceRebinnedData.

### Returns:
Value of property sliceRebinnedData.

<a href="https://github.com/autoplot/dev/search?q=isSliceRebinnedData&unscoped_q=isSliceRebinnedData">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="selectionArea"></a>
# selectionArea
selectionArea(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>

return the shape or null.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>


<a href="https://github.com/autoplot/dev/search?q=selectionArea&unscoped_q=selectionArea">[search for examples]</a>

***
<a name="setCadenceCheck"></a>
# setCadenceCheck
setCadenceCheck( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> cadenceCheck ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If true, then use a cadence estimate to determine and indicate data gaps.

### Parameters:
cadenceCheck - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCadenceCheck&unscoped_q=setCadenceCheck">[search for examples]</a>

***
<a name="setColorBar"></a>
# setColorBar
setColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
cb - a DasColorBar

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorBar&unscoped_q=setColorBar">[search for examples]</a>

***
<a name="setControl"></a>
# setControl
setControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setControl&unscoped_q=setControl">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

***
<a name="setFillColor"></a>
# setFillColor
setFillColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> fillColor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property fillColor.

### Parameters:
fillColor - New value of property fillColor.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillColor&unscoped_q=setFillColor">[search for examples]</a>

***
<a name="setPrint300dpi"></a>
# setPrint300dpi
setPrint300dpi( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> print300dpi ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property draw300dpi.

### Parameters:
print300dpi - New value of property draw300dpi.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrint300dpi&unscoped_q=setPrint300dpi">[search for examples]</a>

***
<a name="setRebinner"></a>
# setRebinner
setRebinner( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/SpectrogramRenderer/RebinnerEnum.html">org.das2.graph.SpectrogramRenderer.RebinnerEnum</a> rebinnerEnum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property rebinner.

### Parameters:
rebinnerEnum - New value of property rebinner.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRebinner&unscoped_q=setRebinner">[search for examples]</a>

***
<a name="setSliceRebinnedData"></a>
# setSliceRebinnedData
setSliceRebinnedData( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sliceRebinnedData ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property sliceRebinnedData.

### Parameters:
sliceRebinnedData - New value of property sliceRebinnedData.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSliceRebinnedData&unscoped_q=setSliceRebinnedData">[search for examples]</a>

***
<a name="updatePlotImage"></a>
# updatePlotImage
updatePlotImage( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
xAxis - a DasAxis
<br>yAxis - a DasAxis
<br>monitor - a ProgressMonitor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updatePlotImage&unscoped_q=updatePlotImage">[search for examples]</a>

