# org.autoplot.dom.AnnotationControllerimplements the annotation
AnnotationController( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a> annotation, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAnnotation.html">org.das2.graph.DasAnnotation</a> dasAnnotation )


***
<a name="getCanvas"></a>
# getCanvas
getCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a>

return the canvas where this annotation lives.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a>


<a href="https://github.com/autoplot/dev/search?q=getCanvas&unscoped_q=getCanvas">[search for examples]</a>

***
<a name="getDasAnnotation"></a>
# getDasAnnotation
getDasAnnotation(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAnnotation.html">org.das2.graph.DasAnnotation</a>

provide direct access to the annotation

### Returns:
the implementing das2 annotation

<a href="https://github.com/autoplot/dev/search?q=getDasAnnotation&unscoped_q=getDasAnnotation">[search for examples]</a>

***
<a name="getFontConverter"></a>
# getFontConverter
getFontConverter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> dcc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/Converter.html">Converter</a>

converts forward from relative font spec to point size, used by
 the annotation and axis nodes.

### Parameters:
dcc - the canvas component.

### Returns:
the converter that converts between strings like "1em" and the font.

<a href="https://github.com/autoplot/dev/search?q=getFontConverter&unscoped_q=getFontConverter">[search for examples]</a>

