# org.autoplot.dom.ApplicationControllerThe ApplicationController, one per dom, is in charge of managing the 
 application as a whole, for example, adding and deleting plots,
 managing bindings, and managing focus.
ApplicationController( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> model, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> application )


***
<a name="VALUE_BLUR_FOCUS"></a>
# VALUE_BLUR_FOCUS

use this value to blur the focus.

***
<a name="PROP_STATUS"></a>
# PROP_STATUS



***
<a name="PROP_FOCUSURI"></a>
# PROP_FOCUSURI

property focusUri is the uri that has gained focus.  This can be the datasource uri, or the location of the .vap file.

***
<a name="PROP_PLOT_ELEMENT"></a>
# PROP_PLOT_ELEMENT



***
<a name="PROP_PLOT"></a>
# PROP_PLOT



***
<a name="PROP_CANVAS"></a>
# PROP_CANVAS



***
<a name="PROP_DATASOURCEFILTER"></a>
# PROP_DATASOURCEFILTER

focus dataSourceFilter.

***
<a name="PROP_PENDINGCHANGECOUNT"></a>
# PROP_PENDINGCHANGECOUNT



***
<a name="addActionListener"></a>
# addActionListener
addActionListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionListener.html">java.awt.event.ActionListener</a> list ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
list - a ActionListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addActionListener&unscoped_q=addActionListener">[search for examples]</a>

***
<a name="addAnnotation"></a>
# addAnnotation
addAnnotation( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a> annotation ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a>

experiment with Jython-friendly method where the annotation is 
 instantiated within the script.  This allows code like:

<blockquote><pre><small>
 ann= Annotation( text='Feature', pointAtX=datum(tt), pointAtY=datum('100nT'), showArrow=True )
</small></pre></blockquote>

### Parameters:
annotation - a Annotation

### Returns:
the annotation, configured.

<a href="https://github.com/autoplot/dev/search?q=addAnnotation&unscoped_q=addAnnotation">[search for examples]</a>

addAnnotation( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a><br>
addAnnotation( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Row.html">org.autoplot.dom.Row</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Column.html">org.autoplot.dom.Column</a> column, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a><br>
***
<a name="addCanvas"></a>
# addCanvas
addCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>

add a canvas to the application.  Currently, only one canvas is supported, so this
 will have unanticipated effects if called more than once.

 This must be public to provide access to org.autoplot.ApplicationModel

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>


<a href="https://github.com/autoplot/dev/search?q=addCanvas&unscoped_q=addCanvas">[search for examples]</a>

***
<a name="addConnector"></a>
# addConnector
addConnector( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> upperPlot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> lowerPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

adds a context overview plotId below the plotId.

### Parameters:
upperPlot - the upper plot
<br>lowerPlot - the lower plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addConnector&unscoped_q=addConnector">[search for examples]</a>

***
<a name="addDas2PeerChangeListener"></a>
# addDas2PeerChangeListener
addDas2PeerChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

kludgy way to decouple the context menus from the DOM tree.

### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDas2PeerChangeListener&unscoped_q=addDas2PeerChangeListener">[search for examples]</a>

***
<a name="addDataSourceFilter"></a>
# addDataSourceFilter
addDataSourceFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a>

add a DataSourceFilter to the dom.

### Returns:
the new DataSourceFilter

<a href="https://github.com/autoplot/dev/search?q=addDataSourceFilter&unscoped_q=addDataSourceFilter">[search for examples]</a>

***
<a name="addPlot"></a>
# addPlot
addPlot( Object direction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

add a plot to the canvas.  Direction is with respect to the current
 focus plot, and currently only LayoutConstants.ABOVE and LayoutConstants.BELOW
 are supported.

### Parameters:
direction - LayoutConstants.ABOVE, LayoutConstants.BELOW, or null.  
 Null indicates the layout will be done elsewhere, and the new plot will
 be on top of the old.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>


<a href="https://github.com/autoplot/dev/search?q=addPlot&unscoped_q=addPlot">[search for examples]</a>

addPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> focus, Object direction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
addPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Row.html">org.autoplot.dom.Row</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Column.html">org.autoplot.dom.Column</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
addPlot( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> xpos, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ypos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
***
<a name="addPlotElement"></a>
# addPlotElement
addPlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a>

add a plotElement to the application, attaching it to the given Plot and DataSourceFilter.

### Parameters:
domPlot - if null, create a Plot, if non-null, add the plotElement to this plot.
<br>dsf - if null, create a DataSourceFilter.  If non-null, connect the plotElement to this data source.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a>


<a href="https://github.com/autoplot/dev/search?q=addPlotElement&unscoped_q=addPlotElement">[search for examples]</a>

addPlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a><br>
***
<a name="addPlots"></a>
# addPlots
addPlots( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nrow, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ncol, Object dir ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

adds a block of plots to the canvas below the focus plot.  A plotElement
 is added for each plot as well.

### Parameters:
nrow - number of rows
<br>ncol - number of columns
<br>dir - LayoutConstants.ABOVE or LayoutConstants.BELOW or null.  Null means use the current row.

### Returns:
a list of the newly added plots.

<a href="https://github.com/autoplot/dev/search?q=addPlots&unscoped_q=addPlots">[search for examples]</a>

***
<a name="bind"></a>
# bind
bind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, Object dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp, <a href="https://docs.oracle.com/javase/9/docs/api/Converter.html">Converter</a> converter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

binds two bean properties together.  Bindings are bidirectional, but
 the initial copy is from src to dst.  In MVC terms, src should be the model
 and dst should be a view.  The properties must fire property
 change events for the binding mechanism to work.  A converter object can be 
 provided that converts the object type between the two nodes.

 BeansBinding library is apparently not thread-safe.
 
 Example:
<blockquote><pre><small>
 model= getApplicationModel()
 bind( model.getPlotDefaults(), "title", model.getPlotDefaults().getXAxis(), "label" )
</small></pre></blockquote>

### Parameters:
src - java bean such as model.getPlotDefaults()
<br>srcProp - a property name such as "title"
<br>dst - java bean such as model.getPlotDefaults().getXAxis()
<br>dstProp - a property name such as "label"
<br>converter - a converter object for the binding.  (e.g. Color name to Color object)

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=bind&unscoped_q=bind">[search for examples]</a>

bind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, Object dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="cancelAllPendingTasks"></a>
# cancelAllPendingTasks
cancelAllPendingTasks(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

go through the monitors we keep track of, and cancel each one.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cancelAllPendingTasks&unscoped_q=cancelAllPendingTasks">[search for examples]</a>

***
<a name="copyPlot"></a>
# copyPlot
copyPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> srcPlot, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> bindx, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> bindy, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> addPlotElement ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

Copy the plot and its axis settings, optionally binding the axes. Whether
 the axes are bound or not, the duplicate plot is initially synchronized to
 the source plot.

### Parameters:
srcPlot - The plot to be copied
<br>bindx - If true, X axes are bound.  If the srcPlot x axis is bound to the
    application timerange, then bind to that instead (kludge--handle higher)
<br>bindy - If true, Y axes are bound
<br>addPlotElement - add a plotElement attached to the new plot as well.

### Returns:
The duplicate plot

<a href="https://github.com/autoplot/dev/search?q=copyPlot&unscoped_q=copyPlot">[search for examples]</a>

***
<a name="copyPlotAndPlotElements"></a>
# copyPlotAndPlotElements
copyPlotAndPlotElements( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> bindx, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> bindy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

copy plot and plotElements into a new plot.

### Parameters:
domPlot - copy this plot.
<br>dsf - if non-null, then use this dataSourceFilter
<br>bindx - If true, X axes are bound.  If the srcPlot x axis is bound to the
    application timerange, then bind to that instead (kludge--handle higher)
<br>bindy - If true, Y axes are bound

### Returns:
the new plot

<a href="https://github.com/autoplot/dev/search?q=copyPlotAndPlotElements&unscoped_q=copyPlotAndPlotElements">[search for examples]</a>

***
<a name="delete"></a>
# delete
delete( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the named plot, plotElement, annotation, or dataSource

### Parameters:
id - node name like "plot_5", see dom.plots[0].id.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=delete&unscoped_q=delete">[search for examples]</a>

delete( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="deleteAnnotation"></a>
# deleteAnnotation
deleteAnnotation( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Annotation.html">org.autoplot.dom.Annotation</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the annotation

### Parameters:
c - the annotation

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deleteAnnotation&unscoped_q=deleteAnnotation">[search for examples]</a>

***
<a name="deleteBinding"></a>
# <del>deleteBinding</del>
Deprecated: see removeBinding(binding)
***
<a name="deleteConnector"></a>
# deleteConnector
deleteConnector( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Connector.html">org.autoplot.dom.Connector</a> connector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the connector between two plot X axes.

### Parameters:
connector - a Connector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deleteConnector&unscoped_q=deleteConnector">[search for examples]</a>

***
<a name="deleteDataSourceFilter"></a>
# deleteDataSourceFilter
deleteDataSourceFilter( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the dsf and any parents that deleting it leaves orphaned. (??? maybe they should be called children...)

### Parameters:
dsf - a DataSourceFilter

### Returns:
void (returns nothing)

### See Also:
<a href='DomUtil.md#deleteDataSourceFilter'>DomUtil#deleteDataSourceFilter(org.autoplot.dom.Application, org.autoplot.dom.DataSourceFilter)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=deleteDataSourceFilter&unscoped_q=deleteDataSourceFilter">[search for examples]</a>

***
<a name="deletePlot"></a>
# deletePlot
deletePlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the plot from the application.
 TODO: this should really call the plot.controller.deleteDasPeer()

### Parameters:
domPlot - a Plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deletePlot&unscoped_q=deletePlot">[search for examples]</a>

***
<a name="deletePlotElement"></a>
# deletePlotElement
deletePlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pelement ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

delete the plot element completely, or if it is the last, then empty the data source.
 Earlier versions of this would throw an exception if the last plotElement was deleted.

### Parameters:
pelement - a PlotElement

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deletePlotElement&unscoped_q=deletePlotElement">[search for examples]</a>

***
<a name="doplot"></a>
# doplot
doplot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pele, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> secondaryUri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> teriaryUri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> primaryUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a>



### Parameters:
plot - a Plot
<br>pele - a PlotElement
<br>secondaryUri - a String
<br>teriaryUri - a String
<br>primaryUri - a String

### Returns:
org.autoplot.dom.PlotElement


<a href="https://github.com/autoplot/dev/search?q=doplot&unscoped_q=doplot">[search for examples]</a>

doplot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pele, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> secondaryUri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> primaryUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a><br>
doplot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pele, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> primaryUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a><br>
***
<a name="fillEditPlotMenu"></a>
# fillEditPlotMenu
fillEditPlotMenu( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a> editPlotMenu, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> domPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
editPlotMenu - a JMenu
<br>domPlot - a Plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=fillEditPlotMenu&unscoped_q=fillEditPlotMenu">[search for examples]</a>

***
<a name="findBinding"></a>
# findBinding
findBinding( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a>

Find the binding, if it exists.  All bindingImpls are symmetric, so the src and dst order is ignored in this
 search.

### Parameters:
src - the node (e.g. an Axis)
<br>srcProp - the property name (e.g. "range")
<br>dst - the other node
<br>dstProp - the other node's property name (e.g. "range")

### Returns:
the BindingModel or null if it doesn't exist.

<a href="https://github.com/autoplot/dev/search?q=findBinding&unscoped_q=findBinding">[search for examples]</a>

***
<a name="findBindings"></a>
# findBindings
findBindings( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

returns a list of bindings of the node for the property

### Parameters:
src - a DomNode
<br>srcProp - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=findBindings&unscoped_q=findBindings">[search for examples]</a>

findBindings( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="getApplication"></a>
# getApplication
getApplication(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a>



### Returns:
org.autoplot.dom.Application


<a href="https://github.com/autoplot/dev/search?q=getApplication&unscoped_q=getApplication">[search for examples]</a>

***
<a name="getApplicationModel"></a>
# getApplicationModel
getApplicationModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a>



### Returns:
org.autoplot.ApplicationModel


<a href="https://github.com/autoplot/dev/search?q=getApplicationModel&unscoped_q=getApplicationModel">[search for examples]</a>

***
<a name="getBindingsFor"></a>
# getBindingsFor
getBindingsFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a>



### Parameters:
node - a DomNode

### Returns:
org.autoplot.dom.BindingModel[]


<a href="https://github.com/autoplot/dev/search?q=getBindingsFor&unscoped_q=getBindingsFor">[search for examples]</a>

***
<a name="getCanvas"></a>
# getCanvas
getCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a>

focus canvas.  Note there is only one canvas allowed (for now).

### Returns:
the focus canvas.

<a href="https://github.com/autoplot/dev/search?q=getCanvas&unscoped_q=getCanvas">[search for examples]</a>

***
<a name="getColumn"></a>
# getColumn
getColumn(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a>

get the DasColumn implementation for the marginRow.

### Returns:
the DasColumn implementation for the marginColumn.

<a href="https://github.com/autoplot/dev/search?q=getColumn&unscoped_q=getColumn">[search for examples]</a>

***
<a name="getDasCanvas"></a>
# getDasCanvas
getDasCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>

return the das canvas.

### Returns:
the das canvas.

<a href="https://github.com/autoplot/dev/search?q=getDasCanvas&unscoped_q=getDasCanvas">[search for examples]</a>

***
<a name="getDataSourceFilter"></a>
# getDataSourceFilter
getDataSourceFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a>

return focus dataSourceFilter.

### Returns:
the focus dataSourceFilter.

<a href="https://github.com/autoplot/dev/search?q=getDataSourceFilter&unscoped_q=getDataSourceFilter">[search for examples]</a>

***
<a name="getDataSourceFilterFor"></a>
# getDataSourceFilterFor
getDataSourceFilterFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> element ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a>

return the DataSourceFilter for the plotElement, or null if none exists.

### Parameters:
element - a PlotElement

### Returns:
the DataSourceFilter to which the plot element refers, or null.
### See Also:
<a href='#getFirstPlotFor'>getFirstPlotFor(org.autoplot.dom.DataSourceFilter)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getDataSourceFilterFor&unscoped_q=getDataSourceFilterFor">[search for examples]</a>

***
<a name="getElementById"></a>
# getElementById
getElementById( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>

return the dom element (plot,axis,etc) with this id.

### Parameters:
id - a String

### Returns:
the DomNode with this id.

<a href="https://github.com/autoplot/dev/search?q=getElementById&unscoped_q=getElementById">[search for examples]</a>

***
<a name="getFirstPlotFor"></a>
# getFirstPlotFor
getFirstPlotFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

find the first plot that is connected to this data, following vap+internal
 links.  This is used, for example, to get a timerange to control the DSF.

### Parameters:
dsf - a DataSourceFilter

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>


<a href="https://github.com/autoplot/dev/search?q=getFirstPlotFor&unscoped_q=getFirstPlotFor">[search for examples]</a>

***
<a name="getFocusUri"></a>
# getFocusUri
getFocusUri(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFocusUri&unscoped_q=getFocusUri">[search for examples]</a>

***
<a name="getMonitorFactory"></a>
# getMonitorFactory
getMonitorFactory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/system/MonitorFactory.html">org.das2.system.MonitorFactory</a>

return the source of monitors.

### Returns:
the source of monitors.

<a href="https://github.com/autoplot/dev/search?q=getMonitorFactory&unscoped_q=getMonitorFactory">[search for examples]</a>

***
<a name="getNextPlotHoriz"></a>
# getNextPlotHoriz
getNextPlotHoriz( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p, Object dir ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>



### Parameters:
p - a Plot
<br>dir - a Object

### Returns:
org.autoplot.dom.Plot


<a href="https://github.com/autoplot/dev/search?q=getNextPlotHoriz&unscoped_q=getNextPlotHoriz">[search for examples]</a>

***
<a name="getPendingChangeCount"></a>
# getPendingChangeCount
getPendingChangeCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the number of pending changes.  0 means the application is idle.

### Returns:
get the number of pending changes.

<a href="https://github.com/autoplot/dev/search?q=getPendingChangeCount&unscoped_q=getPendingChangeCount">[search for examples]</a>

***
<a name="getPlot"></a>
# getPlot
getPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p, Object dir ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>



### Parameters:
p - a Plot
<br>dir - a Object

### Returns:
org.autoplot.dom.Plot


<a href="https://github.com/autoplot/dev/search?q=getPlot&unscoped_q=getPlot">[search for examples]</a>

getPlot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
***
<a name="getPlotAbove"></a>
# getPlotAbove
getPlotAbove( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

return a plot that is immediately above the given plot.  This
 encapsulates the layout model, and implementation should change.

### Parameters:
p - a Plot

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>


<a href="https://github.com/autoplot/dev/search?q=getPlotAbove&unscoped_q=getPlotAbove">[search for examples]</a>

***
<a name="getPlotBelow"></a>
# getPlotBelow
getPlotBelow( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

return a plot that is immediately below the given plot.  This
 encapsulates the layout model, and implementation should change.

### Parameters:
p - a Plot

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>


<a href="https://github.com/autoplot/dev/search?q=getPlotBelow&unscoped_q=getPlotBelow">[search for examples]</a>

***
<a name="getPlotElement"></a>
# getPlotElement
getPlotElement(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a>

return the focus plot element

### Returns:
the focus plot element

<a href="https://github.com/autoplot/dev/search?q=getPlotElement&unscoped_q=getPlotElement">[search for examples]</a>

***
<a name="getPlotElementsFor"></a>
# getPlotElementsFor
getPlotElementsFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the PlotElements for the plot, if any.

### Parameters:
plot - a Plot

### Returns:
list of PlotElements.

<a href="https://github.com/autoplot/dev/search?q=getPlotElementsFor&unscoped_q=getPlotElementsFor">[search for examples]</a>

getPlotElementsFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="getPlotFor"></a>
# getPlotFor
getPlotFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>

return the Plot corresponding to the das2 component.

### Parameters:
c - Das2 component such as DasPlot or DasAxis.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>


<a href="https://github.com/autoplot/dev/search?q=getPlotFor&unscoped_q=getPlotFor">[search for examples]</a>

getPlotFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> element ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a><br>
***
<a name="getPlotsFor"></a>
# getPlotsFor
getPlotsFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dsf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the Plot using the DataSourceFilter, checking for ticksURI
 as well.  This does not
 return indirect (via vap+internal) references.

### Parameters:
dsf - the data source filter.

### Returns:
return the PlotElements for the data source filter, if any.

<a href="https://github.com/autoplot/dev/search?q=getPlotsFor&unscoped_q=getPlotsFor">[search for examples]</a>

***
<a name="getRow"></a>
# getRow
getRow(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a>

get the DasRow implementation for the marginRow.

### Returns:
the DasRow implementation for the marginRow.

<a href="https://github.com/autoplot/dev/search?q=getRow&unscoped_q=getRow">[search for examples]</a>

***
<a name="getStatus"></a>
# getStatus
getStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

clients can get status here.

### Returns:
the last status message.
### See Also:
<a href='#waitUntilIdle'>waitUntilIdle()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getStatus&unscoped_q=getStatus">[search for examples]</a>

***
<a name="isHeadless"></a>
# isHeadless
isHeadless(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if running in headless environment

### Returns:
true if running in headless environment

<a href="https://github.com/autoplot/dev/search?q=isHeadless&unscoped_q=isHeadless">[search for examples]</a>

***
<a name="isTimeSeriesBrowse"></a>
# isTimeSeriesBrowse
isTimeSeriesBrowse( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the plot has the time series browse capability, meaning
 something will go off and load more data if the time range is changed.
 Note the TSB may be connected to the plot's context property, and 
 the x-axis is not a time axis.

### Parameters:
p - the plot.

### Returns:
true if the plot has the time series browse.

<a href="https://github.com/autoplot/dev/search?q=isTimeSeriesBrowse&unscoped_q=isTimeSeriesBrowse">[search for examples]</a>

***
<a name="maybeGetApplicatonGUI"></a>
# maybeGetApplicatonGUI
maybeGetApplicatonGUI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a>

contain the logic which returns a reference to the AutoplotUI, so that 
 this nasty bit of code is contained.

### Returns:
null or the application

<a href="https://github.com/autoplot/dev/search?q=maybeGetApplicatonGUI&unscoped_q=maybeGetApplicatonGUI">[search for examples]</a>

***
<a name="peekBindingSupport"></a>
# peekBindingSupport
peekBindingSupport(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingSupport.html">org.autoplot.dom.BindingSupport</a>

for debugging in scripts.

### Returns:
the BindingSupport object.

<a href="https://github.com/autoplot/dev/search?q=peekBindingSupport&unscoped_q=peekBindingSupport">[search for examples]</a>

***
<a name="plotUri"></a>
# plotUri
plotUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> resetPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

provide method for plotting a URI without any axis resetting.

### Parameters:
suri - the URI to plot
<br>resetPlot - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=plotUri&unscoped_q=plotUri">[search for examples]</a>

***
<a name="removeActionListener"></a>
# removeActionListener
removeActionListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionListener.html">java.awt.event.ActionListener</a> list ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
list - a ActionListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeActionListener&unscoped_q=removeActionListener">[search for examples]</a>

***
<a name="removeBinding"></a>
# removeBinding
removeBinding( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/BindingModel.html">org.autoplot.dom.BindingModel</a> binding ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the binding and its implementation.

### Parameters:
binding - a BindingModel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeBinding&unscoped_q=removeBinding">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

resets the dom to the initial state by deleting added 
 plotElements, plots and data sources.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="setCanvas"></a>
# setCanvas
setCanvas( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Canvas.html">org.autoplot.dom.Canvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set focus canvas, which must be the one of the canvas the application
 knows about.

### Parameters:
canvas - the new focus canvas.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCanvas&unscoped_q=setCanvas">[search for examples]</a>

***
<a name="setDataSourceFilter"></a>
# setDataSourceFilter
setDataSourceFilter( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceFilter.html">org.autoplot.dom.DataSourceFilter</a> dataSourceFilter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the focus dataSourceFilter.

### Parameters:
dataSourceFilter - the focus dataSourceFilter.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSourceFilter&unscoped_q=setDataSourceFilter">[search for examples]</a>

***
<a name="setFocusUri"></a>
# setFocusUri
setFocusUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> focusUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
focusUri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFocusUri&unscoped_q=setFocusUri">[search for examples]</a>

***
<a name="setPendingChangeCount"></a>
# setPendingChangeCount
setPendingChangeCount( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pendingChangeCount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pendingChangeCount - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPendingChangeCount&unscoped_q=setPendingChangeCount">[search for examples]</a>

***
<a name="setPlot"></a>
# setPlot
setPlot( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This can take a while and should not be called on the event thread.

### Parameters:
plot - a Plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlot&unscoped_q=setPlot">[search for examples]</a>

***
<a name="setPlotElement"></a>
# setPlotElement
setPlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> plotElement ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the focus plot element

### Parameters:
plotElement - the new focus plot element.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotElement&unscoped_q=setPlotElement">[search for examples]</a>

***
<a name="setStatus"></a>
# setStatus
setStatus( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> status ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

clients can send messages to here.  The message may be conventionally 
 prefixed with "busy:" "error:" or "warning:" (And these will be displayed
 as icons, for example, in the view.)

### Parameters:
status - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStatus&unscoped_q=setStatus">[search for examples]</a>

***
<a name="showBindings"></a>
# showBindings
showBindings(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

show the bindings, for debugging purposes.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showBindings&unscoped_q=showBindings">[search for examples]</a>

***
<a name="unbind"></a>
# unbind
unbind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, Object dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

unbind the binding between a dom node and another object.

### Parameters:
src - a DomNode
<br>srcProp - the property name.
<br>dst - a Object
<br>dstProp - the property name.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=unbind&unscoped_q=unbind">[search for examples]</a>

unbind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="waitUntilIdle"></a>
# waitUntilIdle
waitUntilIdle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

block the calling thread until the application is idle.

### Returns:
void (returns nothing)

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/isPendingChanges/.md'>isPendingChanges.</a> <br>

<a href="https://github.com/autoplot/dev/search?q=waitUntilIdle&unscoped_q=waitUntilIdle">[search for examples]</a>

