# org.das2.graph.CurveRendererOld renderer that really doesn't do anything that the SeriesRenderer can't do,
 but is much easier to understand.
CurveRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> xplane, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> yplane )
The dataset descriptor should return a rank 2 QDataSet with time for
 and a bundle descriptor for BUNDLE_1.  DataSetOps.unbundle is used
 to extract the xplane and yplane components.

CurveRenderer( )
Constructor for renderer which takes a dataset which is Y(DEPEND_0=X)

***
<a name="PROP_LINE_WIDTH"></a>
# PROP_LINE_WIDTH



***
<a name="PROP_COLOR"></a>
# PROP_COLOR



***
<a name="PROP_SYM_SIZE"></a>
# PROP_SYM_SIZE



***
<a name="PROP_SYM_CONNECTOR"></a>
# PROP_SYM_CONNECTOR



***
<a name="PROP_PSYM"></a>
# PROP_PSYM



***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getLineWidth"></a>
# getLineWidth
getLineWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Getter for property lineWidth.

### Returns:
Value of property lineWidth.

<a href="https://github.com/autoplot/dev/search?q=getLineWidth&unscoped_q=getLineWidth">[search for examples]</a>

***
<a name="getPsym"></a>
# getPsym
getPsym(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Psym.html">org.das2.graph.Psym</a>

Getter for property psym.

### Returns:
Value of property psym.

<a href="https://github.com/autoplot/dev/search?q=getPsym&unscoped_q=getPsym">[search for examples]</a>

***
<a name="getPsymConnector"></a>
# getPsymConnector
getPsymConnector(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a>



### Returns:
org.das2.graph.PsymConnector


<a href="https://github.com/autoplot/dev/search?q=getPsymConnector&unscoped_q=getPsymConnector">[search for examples]</a>

***
<a name="getSymSize"></a>
# getSymSize
getSymSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getSymSize&unscoped_q=getSymSize">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

setter for the property color.

### Parameters:
color - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColor&unscoped_q=setColor">[search for examples]</a>

***
<a name="setLineWidth"></a>
# setLineWidth
setLineWidth( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> lineWidth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property lineWidth.

### Parameters:
lineWidth - New value of property lineWidth.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineWidth&unscoped_q=setLineWidth">[search for examples]</a>

***
<a name="setPsym"></a>
# setPsym
setPsym( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Psym.html">org.das2.graph.Psym</a> psym ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property psym.

### Parameters:
psym - New value of property psym.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPsym&unscoped_q=setPsym">[search for examples]</a>

***
<a name="setPsymConnector"></a>
# setPsymConnector
setPsymConnector( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PsymConnector.html">org.das2.graph.PsymConnector</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the type of line connecting plot symbols (e.g. solid, none, dotted).

### Parameters:
p - a PsymConnector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPsymConnector&unscoped_q=setPsymConnector">[search for examples]</a>

***
<a name="setSymSize"></a>
# setSymSize
setSymSize( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> symSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the symbol size in pixels (ems)

### Parameters:
symSize - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSymSize&unscoped_q=setSymSize">[search for examples]</a>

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

