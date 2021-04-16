# org.das2.dasml.ProcessorIntroduced to factor out all the dasml stuff from the graph package.
Processor( )


***
<a name="refPattern"></a>
# refPattern



***
<a name="intPattern"></a>
# intPattern



***
<a name="floatPattern"></a>
# floatPattern



***
<a name="createFormCanvas"></a>
# createFormCanvas
createFormCanvas( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>



### Parameters:
name - a String
<br>width - a int
<br>height - a int

### Returns:
DasCanvas with a name.

<a href="https://github.com/autoplot/dev/search?q=createFormCanvas&unscoped_q=createFormCanvas">[search for examples]</a>

***
<a name="createNamedAxis"></a>
# createNamedAxis
createNamedAxis( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a>

TODO

### Parameters:
name - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a>


<a href="https://github.com/autoplot/dev/search?q=createNamedAxis&unscoped_q=createNamedAxis">[search for examples]</a>

***
<a name="createNamedColorBar"></a>
# createNamedColorBar
createNamedColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a>



### Parameters:
name - a String

### Returns:
org.das2.graph.DasColorBar


<a href="https://github.com/autoplot/dev/search?q=createNamedColorBar&unscoped_q=createNamedColorBar">[search for examples]</a>

***
<a name="createNamedPlot"></a>
# createNamedPlot
createNamedPlot( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a>



### Parameters:
name - a String

### Returns:
org.das2.graph.DasPlot


<a href="https://github.com/autoplot/dev/search?q=createNamedPlot&unscoped_q=createNamedPlot">[search for examples]</a>

***
<a name="deregisterComponent"></a>
# deregisterComponent
deregisterComponent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
canvas - a DasCanvas

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deregisterComponent&unscoped_q=deregisterComponent">[search for examples]</a>

***
<a name="getDOMElement"></a>
# getDOMElement
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> axis, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>

TODO

### Parameters:
axis - a DasAxis
<br>document - a Document

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a>


<a href="https://github.com/autoplot/dev/search?q=getDOMElement&unscoped_q=getDOMElement">[search for examples]</a>

getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> column, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> colorbar, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> document ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
getDOMElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a> r, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> doc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a><br>
***
<a name="getForm"></a>
# getForm
getForm( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a>

TODO

### Parameters:
canvas - a DasCanvas

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a>


<a href="https://github.com/autoplot/dev/search?q=getForm&unscoped_q=getForm">[search for examples]</a>

***
<a name="parseValue"></a>
# parseValue
parseValue( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/NameContext.html">org.das2.NameContext</a> nameContext, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> valueString, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> type ) &rarr; Object

Parses the given <code>String</code> object in an attempt to
 produce the an object of the given type.

### Parameters:
nameContext - a NameContext
<br>valueString - the given <code>String</code>
<br>type - the given type

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=parseValue&unscoped_q=parseValue">[search for examples]</a>

***
<a name="processCanvasElement"></a>
# processCanvasElement
processCanvasElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>

Process a <code>&lt;canvas&gt;</code> element.

### Parameters:
element - The DOM tree node that represents the element
<br>form - a FormBase

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>


<a href="https://github.com/autoplot/dev/search?q=processCanvasElement&unscoped_q=processCanvasElement">[search for examples]</a>

***
<a name="processLinePlotElement"></a>
# processLinePlotElement
processLinePlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/SeriesRenderer.html">org.das2.graph.SeriesRenderer</a>



### Parameters:
element - a Element
<br>parent - a DasPlot
<br>form - a FormBase

### Returns:
org.das2.graph.SeriesRenderer


<a href="https://github.com/autoplot/dev/search?q=processLinePlotElement&unscoped_q=processLinePlotElement">[search for examples]</a>

***
<a name="processPlotElement"></a>
# processPlotElement
processPlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a>



### Parameters:
element - a Element
<br>form - a FormBase

### Returns:
org.das2.graph.DasPlot


<a href="https://github.com/autoplot/dev/search?q=processPlotElement&unscoped_q=processPlotElement">[search for examples]</a>

***
<a name="processSpectrogramElement"></a>
# processSpectrogramElement
processSpectrogramElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/SpectrogramRenderer.html">org.das2.graph.SpectrogramRenderer</a>



### Parameters:
element - a Element
<br>parent - a DasPlot
<br>form - a FormBase

### Returns:
org.das2.graph.SpectrogramRenderer


<a href="https://github.com/autoplot/dev/search?q=processSpectrogramElement&unscoped_q=processSpectrogramElement">[search for examples]</a>

***
<a name="processStackedHistogramElement"></a>
# processStackedHistogramElement
processStackedHistogramElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/FormBase.html">org.das2.dasml.FormBase</a> form ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a>



### Parameters:
element - a Element
<br>parent - a DasPlot
<br>form - a FormBase

### Returns:
org.das2.graph.Renderer


<a href="https://github.com/autoplot/dev/search?q=processStackedHistogramElement&unscoped_q=processStackedHistogramElement">[search for examples]</a>

***
<a name="registerComponent"></a>
# registerComponent
registerComponent( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
canvas - a DasCanvas

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=registerComponent&unscoped_q=registerComponent">[search for examples]</a>

