# org.das2.graph.DataGeneralPathBuilderintroduce class to handle the task of creating GeneralPaths from a
 series of data points.  We notice that creating the GeneralPath is 
 plenty fast, and it's rendering it that is slow, so this will allow for
 future optimizations.
DataGeneralPathBuilder( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xaxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yaxis )


***
<a name="PROP_HISTOGRAM_MODE"></a>
# PROP_HISTOGRAM_MODE



***
<a name="addDataPoint"></a>
# addDataPoint
addDataPoint( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> valid, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a data point to the curve.

### Parameters:
valid - if invalid, then break the line at this point.
<br>x - the x value
<br>y - the y value

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDataPoint&unscoped_q=addDataPoint">[search for examples]</a>

addDataPoint( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> valid, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="finishThought"></a>
# finishThought
finishThought(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=finishThought&unscoped_q=finishThought">[search for examples]</a>

***
<a name="getCadenceDouble"></a>
# getCadenceDouble
getCadenceDouble(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the x cadence used as a double.  This is should interpreted with
 the xaxis units and with isCadenceRatiometric.

### Returns:
the cadence as a double, or 1e38 if there is no cadence.

<a href="https://github.com/autoplot/dev/search?q=getCadenceDouble&unscoped_q=getCadenceDouble">[search for examples]</a>

***
<a name="getGeneralPath"></a>
# getGeneralPath
getGeneralPath(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/GeneralPath.html">java.awt.geom.GeneralPath</a>

get the generalPath for drawing.  This may affect the
 path, when histogramMode is true.

### Returns:
the generalPath for drawing.

<a href="https://github.com/autoplot/dev/search?q=getGeneralPath&unscoped_q=getGeneralPath">[search for examples]</a>

***
<a name="getPathIterator"></a>
# getPathIterator
getPathIterator(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/PathIterator.html">java.awt.geom.PathIterator</a>

get the path iterator.

### Returns:
the path iterator.

<a href="https://github.com/autoplot/dev/search?q=getPathIterator&unscoped_q=getPathIterator">[search for examples]</a>

***
<a name="getPenPosition"></a>
# getPenPosition
getPenPosition(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/Point2D.html">java.awt.geom.Point2D</a>

this is added so that the fill-to-zero code can add the returns.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/Point2D.html">java.awt.geom.Point2D</a>


<a href="https://github.com/autoplot/dev/search?q=getPenPosition&unscoped_q=getPenPosition">[search for examples]</a>

***
<a name="getXUnits"></a>
# getXUnits
getXUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>

return the units of the xaxis.

### Returns:
the units of the xaxis.

<a href="https://github.com/autoplot/dev/search?q=getXUnits&unscoped_q=getXUnits">[search for examples]</a>

***
<a name="getYUnits"></a>
# getYUnits
getYUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>

return the units of the yaxis.

### Returns:
the units of the yaxis.

<a href="https://github.com/autoplot/dev/search?q=getYUnits&unscoped_q=getYUnits">[search for examples]</a>

***
<a name="insertLineTo"></a>
# insertLineTo
insertLineTo( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

allow client to insert a point.  This is used when trying to implement the fill-to-zero.

### Parameters:
x - pixel position
<br>y - pixel position

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=insertLineTo&unscoped_q=insertLineTo">[search for examples]</a>

***
<a name="isCadenceRatiometric"></a>
# isCadenceRatiometric
isCadenceRatiometric(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the spacing in x has been identified as ratiometric 
 (linearly spaced on a log axis).  Note this
 is for the data, which is not necessarily the x axis setting.

### Returns:
true if the data has been marked as ratiometric.

<a href="https://github.com/autoplot/dev/search?q=isCadenceRatiometric&unscoped_q=isCadenceRatiometric">[search for examples]</a>

***
<a name="isHistogramMode"></a>
# isHistogramMode
isHistogramMode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isHistogramMode&unscoped_q=isHistogramMode">[search for examples]</a>

***
<a name="setCadence"></a>
# setCadence
setCadence( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> sw ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the limit where two points are considered adjacent, or null
 if no check should be done.

### Parameters:
sw - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCadence&unscoped_q=setCadence">[search for examples]</a>

***
<a name="setHistogramFillFlag"></a>
# setHistogramFillFlag
setHistogramFillFlag(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

kludge to tell the builder to subtract a half cadence from the next point

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHistogramFillFlag&unscoped_q=setHistogramFillFlag">[search for examples]</a>

***
<a name="setHistogramMode"></a>
# setHistogramMode
setHistogramMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> histogramMode ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
histogramMode - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHistogramMode&unscoped_q=setHistogramMode">[search for examples]</a>

***
<a name="setName"></a>
# setName
setName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the name of this DataGeneralPathBuilder when logging.

### Parameters:
name - "" or the name of the general path object in log messages.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setName&unscoped_q=setName">[search for examples]</a>

