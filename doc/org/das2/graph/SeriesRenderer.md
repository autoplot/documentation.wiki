# org.das2.graph.SeriesRendererSeriesRender is a high-performance replacement for the SymbolLineRenderer.
 The SymbolLineRenderer is limited to about 30,000 points, beyond which 
 contracts for speed start breaking, degrading usability.  The goal of the
 SeriesRenderer is to plot 1,000,000 points without breaking the contracts.
 
 It should be said that five years after its introduction that it's still quite limited.
 
 The SeriesRenderer has a few additional features, such as error bars and 
 fill-to-reference.  These are implemented as "render elements" so that work 
 is encapsulated.
SeriesRenderer( )


***
<a name="PROP_SHOWLIMITS"></a>
# PROP_SHOWLIMITS



***
<a name="PROP_ADDITIONALCLIP"></a>
# PROP_ADDITIONALCLIP



***
<a name="PROP_DRAWERROR"></a>
# PROP_DRAWERROR



***
<a name="PROP_BACKGROUNDWIDTH"></a>
# PROP_BACKGROUNDWIDTH



***
<a name="PROP_FILLDIRECTION"></a>
# PROP_FILLDIRECTION



***
<a name="PROP_ERRORBARTYPE"></a>
# PROP_ERRORBARTYPE



***
<a name="PROP_STAMPPSYMS"></a>
# PROP_STAMPPSYMS



***
<a name="PROP_UPDATESPOINTSPERMILLISECOND"></a>
# PROP_UPDATESPOINTSPERMILLISECOND



***
<a name="PROP_RENDERPOINTSPERMILLISECOND"></a>
# PROP_RENDERPOINTSPERMILLISECOND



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
<a name="acceptsDataSet"></a>
# acceptsDataSet
acceptsDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dataSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
dataSet - a QDataSet

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=acceptsDataSet&unscoped_q=acceptsDataSet">[search for examples]</a>

***
<a name="drawListIcon"></a>
# drawListIcon
drawListIcon( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics2D
<br>x - a int
<br>y - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=drawListIcon&unscoped_q=drawListIcon">[search for examples]</a>

***
<a name="getBackgroundThick"></a>
# getBackgroundThick
getBackgroundThick(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getBackgroundThick&unscoped_q=getBackgroundThick">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Getter for property color.

### Returns:
Value of property color.

<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getColorByDataSetId"></a>
# getColorByDataSetId
getColorByDataSetId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property colorByDataSetId.

### Returns:
Value of property colorByDataSetId.

<a href="https://github.com/autoplot/dev/search?q=getColorByDataSetId&unscoped_q=getColorByDataSetId">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

***
<a name="getDOMElement"></a>
# getDOMElement
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>



### Parameters:
document - a Document

### Returns:
org.w3c.dom.Element


<a href="https://github.com/autoplot/dev/search?q=getDOMElement&unscoped_q=getDOMElement">[search for examples]</a>

***
<a name="getDataSetSizeLimit"></a>
# getDataSetSizeLimit
getDataSetSizeLimit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Getter for property dataSetSizeLimit.

### Returns:
Value of property dataSetSizeLimit.

<a href="https://github.com/autoplot/dev/search?q=getDataSetSizeLimit&unscoped_q=getDataSetSizeLimit">[search for examples]</a>

***
<a name="getErrorBarType"></a>
# getErrorBarType
getErrorBarType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/ErrorBarType.html">org.das2.graph.ErrorBarType</a>



### Returns:
org.das2.graph.ErrorBarType


<a href="https://github.com/autoplot/dev/search?q=getErrorBarType&unscoped_q=getErrorBarType">[search for examples]</a>

***
<a name="getFillColor"></a>
# getFillColor
getFillColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Getter for property fillReference.

### Returns:
Value of property fillReference.

<a href="https://github.com/autoplot/dev/search?q=getFillColor&unscoped_q=getFillColor">[search for examples]</a>

***
<a name="getFillDirection"></a>
# getFillDirection
getFillDirection(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFillDirection&unscoped_q=getFillDirection">[search for examples]</a>

***
<a name="getFillStyle"></a>
# getFillStyle
getFillStyle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/FillStyle.html">org.das2.graph.FillStyle</a>

how each plot symbol is filled.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/FillStyle.html">org.das2.graph.FillStyle</a>


<a href="https://github.com/autoplot/dev/search?q=getFillStyle&unscoped_q=getFillStyle">[search for examples]</a>

***
<a name="getFirstIndex"></a>
# getFirstIndex
getFirstIndex(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getFirstIndex&unscoped_q=getFirstIndex">[search for examples]</a>

***
<a name="getLastIndex"></a>
# getLastIndex
getLastIndex(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getLastIndex&unscoped_q=getLastIndex">[search for examples]</a>

***
<a name="getLineWidth"></a>
# getLineWidth
getLineWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getLineWidth&unscoped_q=getLineWidth">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>

get an Icon representing the trace.  This will be an ImageIcon.
 TODO: cache the result to support use in legend.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getListLabel"></a>
# getListLabel
getListLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getListLabel&unscoped_q=getListLabel">[search for examples]</a>

***
<a name="getPsym"></a>
# getPsym
getPsym(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a>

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
<a name="getReference"></a>
# getReference
getReference(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Getter for property reference.

### Returns:
Value of property reference.

<a href="https://github.com/autoplot/dev/search?q=getReference&unscoped_q=getReference">[search for examples]</a>

***
<a name="getRenderPointsPerMillisecond"></a>
# getRenderPointsPerMillisecond
getRenderPointsPerMillisecond(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getRenderPointsPerMillisecond&unscoped_q=getRenderPointsPerMillisecond">[search for examples]</a>

***
<a name="getSymSize"></a>
# getSymSize
getSymSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Getter for property symsize.

### Returns:
Value of property symsize.

<a href="https://github.com/autoplot/dev/search?q=getSymSize&unscoped_q=getSymSize">[search for examples]</a>

***
<a name="getUpdatesPointsPerMillisecond"></a>
# getUpdatesPointsPerMillisecond
getUpdatesPointsPerMillisecond(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getUpdatesPointsPerMillisecond&unscoped_q=getUpdatesPointsPerMillisecond">[search for examples]</a>

***
<a name="isAdditionalClip"></a>
# isAdditionalClip
isAdditionalClip(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAdditionalClip&unscoped_q=isAdditionalClip">[search for examples]</a>

***
<a name="isAntiAliased"></a>
# isAntiAliased
isAntiAliased(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property antiAliased.

### Returns:
Value of property antiAliased.

<a href="https://github.com/autoplot/dev/search?q=isAntiAliased&unscoped_q=isAntiAliased">[search for examples]</a>

***
<a name="isCadenceCheck"></a>
# isCadenceCheck
isCadenceCheck(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCadenceCheck&unscoped_q=isCadenceCheck">[search for examples]</a>

***
<a name="isDrawError"></a>
# isDrawError
isDrawError(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDrawError&unscoped_q=isDrawError">[search for examples]</a>

***
<a name="isFillToReference"></a>
# isFillToReference
isFillToReference(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property fillToReference.

### Returns:
Value of property fillToReference.

<a href="https://github.com/autoplot/dev/search?q=isFillToReference&unscoped_q=isFillToReference">[search for examples]</a>

***
<a name="isHistogram"></a>
# isHistogram
isHistogram(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isHistogram&unscoped_q=isHistogram">[search for examples]</a>

***
<a name="isResetDebugCounters"></a>
# isResetDebugCounters
isResetDebugCounters(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property resetDebugCounters.

### Returns:
Value of property resetDebugCounters.

<a href="https://github.com/autoplot/dev/search?q=isResetDebugCounters&unscoped_q=isResetDebugCounters">[search for examples]</a>

***
<a name="isShowLimits"></a>
# isShowLimits
isShowLimits(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowLimits&unscoped_q=isShowLimits">[search for examples]</a>

***
<a name="isSimplifyPaths"></a>
# isSimplifyPaths
isSimplifyPaths(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property simplifyPaths.

### Returns:
Value of property simplifyPaths.

<a href="https://github.com/autoplot/dev/search?q=isSimplifyPaths&unscoped_q=isSimplifyPaths">[search for examples]</a>

***
<a name="isStampPsyms"></a>
# isStampPsyms
isStampPsyms(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isStampPsyms&unscoped_q=isStampPsyms">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

render the dataset by delegating to internal components such as the symbol connector and error bars.

### Parameters:
g - the graphics context.
<br>xAxis - the x axis
<br>yAxis - the y axis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="selectionArea"></a>
# selectionArea
selectionArea(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>

like accept context, but provides a shape to indicate selection.  This
 should be roughly the same as the locus of points where acceptContext is
 true.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Shape.html">java.awt.Shape</a>


<a href="https://github.com/autoplot/dev/search?q=selectionArea&unscoped_q=selectionArea">[search for examples]</a>

***
<a name="setActive"></a>
# setActive
setActive( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> active ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
active - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setActive&unscoped_q=setActive">[search for examples]</a>

***
<a name="setAdditionalClip"></a>
# setAdditionalClip
setAdditionalClip( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> additionalClip ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
additionalClip - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAdditionalClip&unscoped_q=setAdditionalClip">[search for examples]</a>

***
<a name="setAntiAliased"></a>
# setAntiAliased
setAntiAliased( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> antiAliased ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property antiAliased.

### Parameters:
antiAliased - New value of property antiAliased.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAntiAliased&unscoped_q=setAntiAliased">[search for examples]</a>

***
<a name="setBackgroundThick"></a>
# setBackgroundThick
setBackgroundThick( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> backgroundThick ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the width of background lines, for example "2em" is twice the 
 thickness of the line.

### Parameters:
backgroundThick - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBackgroundThick&unscoped_q=setBackgroundThick">[search for examples]</a>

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
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property color.

### Parameters:
color - New value of property color.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColor&unscoped_q=setColor">[search for examples]</a>

***
<a name="setColorBar"></a>
# setColorBar
setColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property colorBar.

### Parameters:
cb - New value of property colorBar.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorBar&unscoped_q=setColorBar">[search for examples]</a>

***
<a name="setColorByDataSetId"></a>
# setColorByDataSetId
setColorByDataSetId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> colorByDataSetId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

The dataset plane to use to get colors.  If this is null or "", then
 no coloring is done. (Note the default plane cannot be used to color.)

### Parameters:
colorByDataSetId - New value of property colorByDataSetId.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorByDataSetId&unscoped_q=setColorByDataSetId">[search for examples]</a>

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
<a name="setDataSetSizeLimit"></a>
# setDataSetSizeLimit
setDataSetSizeLimit( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dataSetSizeLimit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property dataSetSizeLimit.

### Parameters:
dataSetSizeLimit - New value of property dataSetSizeLimit.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSetSizeLimit&unscoped_q=setDataSetSizeLimit">[search for examples]</a>

***
<a name="setDrawError"></a>
# setDrawError
setDrawError( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawError ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
drawError - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawError&unscoped_q=setDrawError">[search for examples]</a>

***
<a name="setErrorBarType"></a>
# setErrorBarType
setErrorBarType( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/ErrorBarType.html">org.das2.graph.ErrorBarType</a> errorBarType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
errorBarType - a ErrorBarType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setErrorBarType&unscoped_q=setErrorBarType">[search for examples]</a>

***
<a name="setFillColor"></a>
# setFillColor
setFillColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> color ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property fillReference.

### Parameters:
color - the color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillColor&unscoped_q=setFillColor">[search for examples]</a>

***
<a name="setFillDirection"></a>
# setFillDirection
setFillDirection( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fillDirection ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
fillDirection - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillDirection&unscoped_q=setFillDirection">[search for examples]</a>

***
<a name="setFillStyle"></a>
# setFillStyle
setFillStyle( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/FillStyle.html">org.das2.graph.FillStyle</a> fillStyle ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

how each plot symbol is filled.

### Parameters:
fillStyle - a FillStyle

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillStyle&unscoped_q=setFillStyle">[search for examples]</a>

***
<a name="setFillToReference"></a>
# setFillToReference
setFillToReference( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> fillToReference ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property fillToReference.

### Parameters:
fillToReference - New value of property fillToReference.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillToReference&unscoped_q=setFillToReference">[search for examples]</a>

***
<a name="setHistogram"></a>
# setHistogram
setHistogram( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHistogram&unscoped_q=setHistogram">[search for examples]</a>

***
<a name="setLineWidth"></a>
# setLineWidth
setLineWidth( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the width of the connecting lines.

### Parameters:
f - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineWidth&unscoped_q=setLineWidth">[search for examples]</a>

***
<a name="setListIconSymSize"></a>
# setListIconSymSize
setListIconSymSize( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> newSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newSize - a float

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setListIconSymSize&unscoped_q=setListIconSymSize">[search for examples]</a>

***
<a name="setPsym"></a>
# setPsym
setPsym( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> psym ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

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



### Parameters:
p - a PsymConnector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPsymConnector&unscoped_q=setPsymConnector">[search for examples]</a>

***
<a name="setReference"></a>
# setReference
setReference( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> reference ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property reference.

### Parameters:
reference - New value of property reference.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReference&unscoped_q=setReference">[search for examples]</a>

***
<a name="setRenderPointsPerMillisecond"></a>
# setRenderPointsPerMillisecond
setRenderPointsPerMillisecond( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> newrenderPointsPerMillisecond ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newrenderPointsPerMillisecond - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRenderPointsPerMillisecond&unscoped_q=setRenderPointsPerMillisecond">[search for examples]</a>

***
<a name="setResetDebugCounters"></a>
# setResetDebugCounters
setResetDebugCounters( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> resetDebugCounters ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property resetDebugCounters.

### Parameters:
resetDebugCounters - New value of property resetDebugCounters.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setResetDebugCounters&unscoped_q=setResetDebugCounters">[search for examples]</a>

***
<a name="setShowLimits"></a>
# setShowLimits
setShowLimits( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showLimits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

if the dataset contains metadata describing nominal and warning ranges, display them.  Currently
 this is found in CDF metadata, but should become part of QDataSet.

### Parameters:
showLimits - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowLimits&unscoped_q=setShowLimits">[search for examples]</a>

***
<a name="setSimplifyPaths"></a>
# setSimplifyPaths
setSimplifyPaths( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> simplifyPaths ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property simplifyPaths.

### Parameters:
simplifyPaths - New value of property simplifyPaths.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSimplifyPaths&unscoped_q=setSimplifyPaths">[search for examples]</a>

***
<a name="setStampPsyms"></a>
# setStampPsyms
setStampPsyms( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> newstampPsyms ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newstampPsyms - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStampPsyms&unscoped_q=setStampPsyms">[search for examples]</a>

***
<a name="setSymSize"></a>
# setSymSize
setSymSize( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> symSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property symsize.

### Parameters:
symSize - New value of property symsize.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSymSize&unscoped_q=setSymSize">[search for examples]</a>

***
<a name="setUpdatesPointsPerMillisecond"></a>
# setUpdatesPointsPerMillisecond
setUpdatesPointsPerMillisecond( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> newupdatesPointsPerMillisecond ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newupdatesPointsPerMillisecond - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUpdatesPointsPerMillisecond&unscoped_q=setUpdatesPointsPerMillisecond">[search for examples]</a>

***
<a name="updatePlotImage"></a>
# updatePlotImage
updatePlotImage( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Do the same as updatePlotImage, but use AffineTransform to implement axis transform.  This is the
 main updatePlotImage method, which will delegate to internal components of the plot, such as connector
 and error bar elements.

### Parameters:
xAxis - the x axis
<br>yAxis - the y axis
<br>monitor - progress monitor is used to provide feedback

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updatePlotImage&unscoped_q=updatePlotImage">[search for examples]</a>

