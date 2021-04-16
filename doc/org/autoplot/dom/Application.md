# org.autoplot.dom.ApplicationRepresents a state of the application as a whole, with its one canvas and
 multiple plots, axes, and bindings.
Application( )


***
<a name="DEFAULT_TIME_RANGE"></a>
# DEFAULT_TIME_RANGE

default time range indicates when the range is not being used.  This should never been seen by the user.

***
<a name="PROP_DATASOURCEFILTERS"></a>
# PROP_DATASOURCEFILTERS



***
<a name="PROP_PLOT_ELEMENTS"></a>
# PROP_PLOT_ELEMENTS



***
<a name="PROP_PLOTS"></a>
# PROP_PLOTS



***
<a name="PROP_CANVASES"></a>
# PROP_CANVASES



***
<a name="PROP_ANNOTATIONS"></a>
# PROP_ANNOTATIONS



***
<a name="PROP_TIMERANGE"></a>
# PROP_TIMERANGE

all time axes should hang off of this.

***
<a name="PROP_EVENTSLISTURI"></a>
# PROP_EVENTSLISTURI



***
<a name="PROP_BINDINGS"></a>
# PROP_BINDINGS



***
<a name="PROP_CONNECTORS"></a>
# PROP_CONNECTORS



***
<a name="childNodes"></a>
# childNodes
childNodes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=childNodes&unscoped_q=childNodes">[search for examples]</a>

***
<a name="copy"></a>
# copy
copy(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>

return a copy of this application state.

### Returns:
a copy of this application state.

<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="diffs"></a>
# diffs
diffs( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

List the differences between the two nodes.
 These should always be from this to that.
 TODO: somehow this ends up working, although PlotElement and Style don't follow this rule.

### Parameters:
node - a DomNode

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=diffs&unscoped_q=diffs">[search for examples]</a>

***
<a name="getAnnotations"></a>
# getAnnotations
getAnnotations(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a>



### Returns:
org.autoplot.dom.Annotation[]


<a href="https://github.com/autoplot/dev/search?q=getAnnotations&unscoped_q=getAnnotations">[search for examples]</a>

getAnnotations( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a><br>
***
<a name="getBindings"></a>
# getBindings
getBindings(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a>



### Returns:
org.autoplot.dom.BindingModel[]


<a href="https://github.com/autoplot/dev/search?q=getBindings&unscoped_q=getBindings">[search for examples]</a>

getBindings( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a><br>
***
<a name="getCanvases"></a>
# getCanvases
getCanvases(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a>



### Returns:
org.autoplot.dom.Canvas[]


<a href="https://github.com/autoplot/dev/search?q=getCanvases&unscoped_q=getCanvases">[search for examples]</a>

getCanvases( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a><br>
***
<a name="getConnectors"></a>
# getConnectors
getConnectors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Connector.html">org.autoplot.dom.Connector</a>



### Returns:
org.autoplot.dom.Connector[]


<a href="https://github.com/autoplot/dev/search?q=getConnectors&unscoped_q=getConnectors">[search for examples]</a>

getConnectors( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Connector.html">org.autoplot.dom.Connector</a><br>
***
<a name="getController"></a>
# getController
getController(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/ApplicationController.html">org.autoplot.dom.ApplicationController</a>



### Returns:
org.autoplot.dom.ApplicationController


<a href="https://github.com/autoplot/dev/search?q=getController&unscoped_q=getController">[search for examples]</a>

***
<a name="getDataSourceFilters"></a>
# getDataSourceFilters
getDataSourceFilters(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a>



### Returns:
org.autoplot.dom.DataSourceFilter[]


<a href="https://github.com/autoplot/dev/search?q=getDataSourceFilters&unscoped_q=getDataSourceFilters">[search for examples]</a>

getDataSourceFilters( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a><br>
***
<a name="getElementById"></a>
# getElementById
getElementById( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>

return the DomNode referenced by id.  This was introduced because
 it is often difficult to identify the index of a plot in the plots array
 but its id is known, and this avoids the import of DomUtil.

### Parameters:
id - an id, such as "plot_2"

### Returns:
the node
### See Also:
<a href='DomUtil.md#getElementById'>DomUtil#getElementById(org.autoplot.dom.DomNode, java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getElementById&unscoped_q=getElementById">[search for examples]</a>

***
<a name="getEventsListUri"></a>
# getEventsListUri
getEventsListUri(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getEventsListUri&unscoped_q=getEventsListUri">[search for examples]</a>

***
<a name="getOptions"></a>
# getOptions
getOptions(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Options.html">org.autoplot.dom.Options</a>



### Returns:
org.autoplot.dom.Options


<a href="https://github.com/autoplot/dev/search?q=getOptions&unscoped_q=getOptions">[search for examples]</a>

***
<a name="getPlotElements"></a>
# getPlotElements
getPlotElements(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a>



### Returns:
org.autoplot.dom.PlotElement[]


<a href="https://github.com/autoplot/dev/search?q=getPlotElements&unscoped_q=getPlotElements">[search for examples]</a>

getPlotElements( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a><br>
***
<a name="getPlots"></a>
# getPlots
getPlots(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>



### Returns:
org.autoplot.dom.Plot[]


<a href="https://github.com/autoplot/dev/search?q=getPlots&unscoped_q=getPlots">[search for examples]</a>

getPlots( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
***
<a name="getTimeRange"></a>
# getTimeRange
getTimeRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getTimeRange&unscoped_q=getTimeRange">[search for examples]</a>

***
<a name="setAnnotations"></a>
# setAnnotations
setAnnotations( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a> annotations ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
annotations - a org.autoplot.dom.Annotation[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAnnotations&unscoped_q=setAnnotations">[search for examples]</a>

setAnnotations( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a> annotation ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setBindings"></a>
# setBindings
setBindings( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a> bindings ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
bindings - a org.autoplot.dom.BindingModel[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBindings&unscoped_q=setBindings">[search for examples]</a>

setBindings( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a> newBinding ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setCanvases"></a>
# setCanvases
setCanvases( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a> canvases ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
canvases - a org.autoplot.dom.Canvas[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCanvases&unscoped_q=setCanvases">[search for examples]</a>

setCanvases( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a> newCanvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setConnectors"></a>
# setConnectors
setConnectors( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Connector.html">org.autoplot.dom.Connector</a> connectors ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
connectors - a org.autoplot.dom.Connector[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setConnectors&unscoped_q=setConnectors">[search for examples]</a>

setConnectors( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Connector.html">org.autoplot.dom.Connector</a> newConnector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setDataSourceFilters"></a>
# setDataSourceFilters
setDataSourceFilters( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dataSourceFilters ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dataSourceFilters - a org.autoplot.dom.DataSourceFilter[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSourceFilters&unscoped_q=setDataSourceFilters">[search for examples]</a>

setDataSourceFilters( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> newDataSourceFilter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setEventsListUri"></a>
# setEventsListUri
setEventsListUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> eventsListUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
eventsListUri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEventsListUri&unscoped_q=setEventsListUri">[search for examples]</a>

***
<a name="setOptions"></a>
# setOptions
setOptions( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Options.html">org.autoplot.dom.Options</a> options ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
options - a Options

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOptions&unscoped_q=setOptions">[search for examples]</a>

***
<a name="setPlotElements"></a>
# setPlotElements
setPlotElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pele ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pele - a org.autoplot.dom.PlotElement[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotElements&unscoped_q=setPlotElements">[search for examples]</a>

setPlotElements( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pele ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setPlots"></a>
# setPlots
setPlots( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plots ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
plots - a org.autoplot.dom.Plot[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlots&unscoped_q=setPlots">[search for examples]</a>

setPlots( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> newPlots ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setTimeRange"></a>
# setTimeRange
setTimeRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
timeRange - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTimeRange&unscoped_q=setTimeRange">[search for examples]</a>

***
<a name="syncTo"></a>
# syncTo
syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
n - a DomNode

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=syncTo&unscoped_q=syncTo">[search for examples]</a>

syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
