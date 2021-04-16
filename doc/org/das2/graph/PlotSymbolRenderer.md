# org.das2.graph.PlotSymbolRenderer
PlotSymbolRenderer( )


***
<a name="PROP_PSYM"></a>
# PROP_PSYM



***
<a name="PROP_SYMSIZE"></a>
# PROP_SYMSIZE



***
<a name="PROP_COLOR"></a>
# PROP_COLOR



***
<a name="PROP_COLORBYDATASETID"></a>
# PROP_COLORBYDATASETID



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Add PropertyChangeListener.

### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Get the value of color

### Returns:
the value of color

<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getColorByDataSetId"></a>
# getColorByDataSetId
getColorByDataSetId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getColorByDataSetId&unscoped_q=getColorByDataSetId">[search for examples]</a>

***
<a name="getPsym"></a>
# getPsym
getPsym(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a>

Get the value of psym

### Returns:
the value of psym

<a href="https://github.com/autoplot/dev/search?q=getPsym&unscoped_q=getPsym">[search for examples]</a>

***
<a name="getSymSize"></a>
# getSymSize
getSymSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Get the value of symsize

### Returns:
the value of symsize

<a href="https://github.com/autoplot/dev/search?q=getSymSize&unscoped_q=getSymSize">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Remove PropertyChangeListener.

### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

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
<a name="setColor"></a>
# setColor
setColor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> newcolor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the value of color

### Parameters:
newcolor - new value of color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColor&unscoped_q=setColor">[search for examples]</a>

***
<a name="setColorBar"></a>
# setColorBar
setColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> colorBar ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
colorBar - a DasColorBar

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorBar&unscoped_q=setColorBar">[search for examples]</a>

***
<a name="setColorByDataSetId"></a>
# setColorByDataSetId
setColorByDataSetId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> newcolorByDataSetId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newcolorByDataSetId - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorByDataSetId&unscoped_q=setColorByDataSetId">[search for examples]</a>

***
<a name="setPsym"></a>
# setPsym
setPsym( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/PlotSymbol.html">org.das2.graph.PlotSymbol</a> newpsym ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the value of psym

### Parameters:
newpsym - new value of psym

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPsym&unscoped_q=setPsym">[search for examples]</a>

***
<a name="setSymSize"></a>
# setSymSize
setSymSize( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> newsymsize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the value of symsize

### Parameters:
newsymsize - new value of symsize

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSymSize&unscoped_q=setSymSize">[search for examples]</a>

