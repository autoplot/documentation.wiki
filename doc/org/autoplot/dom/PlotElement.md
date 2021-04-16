# org.autoplot.dom.PlotElementRepresents the method for painting data on to a plot, and filters that
 are applied to the data before plotting.
PlotElement( )


***
<a name="PROP_DATASOURCEFILTERID"></a>
# PROP_DATASOURCEFILTERID



***
<a name="PROP_STYLE"></a>
# PROP_STYLE



***
<a name="PROP_PLOT_DEFAULTS"></a>
# PROP_PLOT_DEFAULTS



***
<a name="PROP_RENDERTYPE"></a>
# PROP_RENDERTYPE



***
<a name="PROP_RENDERCONTROL"></a>
# PROP_RENDERCONTROL



***
<a name="PROP_CADENCECHECK"></a>
# PROP_CADENCECHECK



***
<a name="PROP_PLOTID"></a>
# PROP_PLOTID



***
<a name="PROP_PARENT"></a>
# PROP_PARENT

id of this plotElement's parent, which groups the plotElements into one abstract
 plot.  The parent and children must share the same dataSourceFilter.

***
<a name="PROP_COMPONENT"></a>
# PROP_COMPONENT



***
<a name="PROP_LEGENDLABEL"></a>
# PROP_LEGENDLABEL



***
<a name="PROP_DISPLAYLEGEND"></a>
# PROP_DISPLAYLEGEND



***
<a name="PROP_AUTOLABEL"></a>
# PROP_AUTOLABEL

true indicates the axis label hasn't been changed manually and may/should be set automatically.

***
<a name="PROP_AUTORENDERTYPE"></a>
# PROP_AUTORENDERTYPE

true indicates that the renderType hasn't been changed manually and may/should be set automatically.

***
<a name="PROP_AUTOCOMPONENT"></a>
# PROP_AUTOCOMPONENT



***
<a name="PROP_ACTIVE"></a>
# PROP_ACTIVE



***
<a name="childNodes"></a>
# childNodes
childNodes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=childNodes&unscoped_q=childNodes">[search for examples]</a>

***
<a name="clone"></a>
# clone
clone(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=clone&unscoped_q=clone">[search for examples]</a>

***
<a name="copy"></a>
# copy
copy(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a>



### Returns:
org.autoplot.dom.DomNode


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="diffs"></a>
# diffs
diffs( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
node - a DomNode

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=diffs&unscoped_q=diffs">[search for examples]</a>

***
<a name="getComponent"></a>
# getComponent
getComponent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getComponent&unscoped_q=getComponent">[search for examples]</a>

***
<a name="getController"></a>
# getController
getController(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElementController.html">org.autoplot.dom.PlotElementController</a>



### Returns:
org.autoplot.dom.PlotElementController


<a href="https://github.com/autoplot/dev/search?q=getController&unscoped_q=getController">[search for examples]</a>

***
<a name="getDataSourceFilterId"></a>
# getDataSourceFilterId
getDataSourceFilterId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDataSourceFilterId&unscoped_q=getDataSourceFilterId">[search for examples]</a>

***
<a name="getLegendLabel"></a>
# getLegendLabel
getLegendLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLegendLabel&unscoped_q=getLegendLabel">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getPlotDefaults"></a>
# getPlotDefaults
getPlotDefaults(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a>



### Returns:
org.autoplot.dom.Plot


<a href="https://github.com/autoplot/dev/search?q=getPlotDefaults&unscoped_q=getPlotDefaults">[search for examples]</a>

***
<a name="getPlotId"></a>
# getPlotId
getPlotId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPlotId&unscoped_q=getPlotId">[search for examples]</a>

***
<a name="getRenderControl"></a>
# getRenderControl
getRenderControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getRenderControl&unscoped_q=getRenderControl">[search for examples]</a>

***
<a name="getRenderType"></a>
# getRenderType
getRenderType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a>



### Returns:
org.autoplot.RenderType


<a href="https://github.com/autoplot/dev/search?q=getRenderType&unscoped_q=getRenderType">[search for examples]</a>

***
<a name="getStyle"></a>
# getStyle
getStyle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElementStyle.html">org.autoplot.dom.PlotElementStyle</a>



### Returns:
org.autoplot.dom.PlotElementStyle


<a href="https://github.com/autoplot/dev/search?q=getStyle&unscoped_q=getStyle">[search for examples]</a>

***
<a name="isActive"></a>
# isActive
isActive(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isActive&unscoped_q=isActive">[search for examples]</a>

***
<a name="isAutoComponent"></a>
# isAutoComponent
isAutoComponent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutoComponent&unscoped_q=isAutoComponent">[search for examples]</a>

***
<a name="isAutoLabel"></a>
# isAutoLabel
isAutoLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutoLabel&unscoped_q=isAutoLabel">[search for examples]</a>

***
<a name="isAutoRenderType"></a>
# isAutoRenderType
isAutoRenderType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutoRenderType&unscoped_q=isAutoRenderType">[search for examples]</a>

***
<a name="isCadenceCheck"></a>
# isCadenceCheck
isCadenceCheck(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCadenceCheck&unscoped_q=isCadenceCheck">[search for examples]</a>

***
<a name="isDisplayLegend"></a>
# isDisplayLegend
isDisplayLegend(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDisplayLegend&unscoped_q=isDisplayLegend">[search for examples]</a>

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
<a name="setAutoComponent"></a>
# setAutoComponent
setAutoComponent( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> autoComponent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autoComponent - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutoComponent&unscoped_q=setAutoComponent">[search for examples]</a>

***
<a name="setAutoLabel"></a>
# setAutoLabel
setAutoLabel( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> autolabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autolabel - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutoLabel&unscoped_q=setAutoLabel">[search for examples]</a>

***
<a name="setAutoRenderType"></a>
# setAutoRenderType
setAutoRenderType( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> autoRenderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autoRenderType - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutoRenderType&unscoped_q=setAutoRenderType">[search for examples]</a>

***
<a name="setCadenceCheck"></a>
# setCadenceCheck
setCadenceCheck( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> cadenceCheck ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
cadenceCheck - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCadenceCheck&unscoped_q=setCadenceCheck">[search for examples]</a>

***
<a name="setComponent"></a>
# setComponent
setComponent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
component - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setComponent&unscoped_q=setComponent">[search for examples]</a>

***
<a name="setComponentAutomatically"></a>
# setComponentAutomatically
setComponentAutomatically( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the property, and also set the autoComponent property.  Note setComponent will clear the property.
 TODO: this should probably be in the controller.

### Parameters:
component - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setComponentAutomatically&unscoped_q=setComponentAutomatically">[search for examples]</a>

***
<a name="setDataSourceFilterId"></a>
# setDataSourceFilterId
setDataSourceFilterId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dataSourceFilterId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dataSourceFilterId - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSourceFilterId&unscoped_q=setDataSourceFilterId">[search for examples]</a>

***
<a name="setDisplayLegend"></a>
# setDisplayLegend
setDisplayLegend( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> displayLegend ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
displayLegend - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDisplayLegend&unscoped_q=setDisplayLegend">[search for examples]</a>

***
<a name="setLegendLabel"></a>
# setLegendLabel
setLegendLabel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> legendLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
legendLabel - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLegendLabel&unscoped_q=setLegendLabel">[search for examples]</a>

***
<a name="setLegendLabelAutomatically"></a>
# setLegendLabelAutomatically
setLegendLabelAutomatically( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> legendLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
legendLabel - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLegendLabelAutomatically&unscoped_q=setLegendLabelAutomatically">[search for examples]</a>

***
<a name="setParent"></a>
# setParent
setParent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
parent - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParent&unscoped_q=setParent">[search for examples]</a>

***
<a name="setPlotDefaults"></a>
# setPlotDefaults
setPlotDefaults( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
plot - a Plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotDefaults&unscoped_q=setPlotDefaults">[search for examples]</a>

***
<a name="setPlotId"></a>
# setPlotId
setPlotId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> plotId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
plotId - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotId&unscoped_q=setPlotId">[search for examples]</a>

***
<a name="setRenderControl"></a>
# setRenderControl
setRenderControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> renderUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
renderUri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRenderControl&unscoped_q=setRenderControl">[search for examples]</a>

***
<a name="setRenderType"></a>
# setRenderType
setRenderType( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
renderType - a RenderType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRenderType&unscoped_q=setRenderType">[search for examples]</a>

***
<a name="setRenderTypeAutomatically"></a>
# setRenderTypeAutomatically
setRenderTypeAutomatically( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
renderType - a RenderType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRenderTypeAutomatically&unscoped_q=setRenderTypeAutomatically">[search for examples]</a>

***
<a name="setStyle"></a>
# setStyle
setStyle( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElementStyle.html">org.autoplot.dom.PlotElementStyle</a> style ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
style - a PlotElementStyle

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStyle&unscoped_q=setStyle">[search for examples]</a>

***
<a name="syncTo"></a>
# syncTo
syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
n - a DomNode

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=syncTo&unscoped_q=syncTo">[search for examples]</a>

syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

