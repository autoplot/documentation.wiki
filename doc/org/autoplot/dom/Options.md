# org.autoplot.dom.OptionsBean for holding AP configuration options.  Note there are a few AutoplotUI prefs here that shouldn't be.
Options( )


***
<a name="PROP_COLOR"></a>
# PROP_COLOR



***
<a name="PROP_FILLCOLOR"></a>
# PROP_FILLCOLOR



***
<a name="VALUE_AUTORANGE_TYPE_RELUCTANT"></a>
# VALUE_AUTORANGE_TYPE_RELUCTANT

try to recycle old axis settings.  If the new range is near the 
 old range, then just use the old range.

***
<a name="PROP_SCRIPTVISIBLE"></a>
# PROP_SCRIPTVISIBLE



***
<a name="PROP_LOGCONSOLEVISIBLE"></a>
# PROP_LOGCONSOLEVISIBLE



***
<a name="PROP_DATAVISIBLE"></a>
# PROP_DATAVISIBLE

true when the data tab is visible.

***
<a name="PROP_LAYOUTVISIBLE"></a>
# PROP_LAYOUTVISIBLE

true when the layout tab is visible.

***
<a name="PROP_SERVERENABLED"></a>
# PROP_SERVERENABLED



***
<a name="PROP_CANVASFONT"></a>
# PROP_CANVASFONT



***
<a name="PROP_WIDTH"></a>
# PROP_WIDTH



***
<a name="PROP_HEIGHT"></a>
# PROP_HEIGHT



***
<a name="PROP_FOREGROUND"></a>
# PROP_FOREGROUND



***
<a name="PROP_BACKGROUND"></a>
# PROP_BACKGROUND



***
<a name="PROP_COLORTABLE"></a>
# PROP_COLORTABLE



***
<a name="PROP_OPPOSITEAXISVISIBLE"></a>
# PROP_OPPOSITEAXISVISIBLE



***
<a name="PROP_TICKLEN"></a>
# PROP_TICKLEN



***
<a name="PROP_LINE_THICKNESS"></a>
# PROP_LINE_THICKNESS



***
<a name="PROP_MULTILINETEXTALIGNMENT"></a>
# PROP_MULTILINETEXTALIGNMENT



***
<a name="PROP_FLIPCOLORBARLABEL"></a>
# PROP_FLIPCOLORBARLABEL



***
<a name="PROP_SPECIALEFFECTS"></a>
# PROP_SPECIALEFFECTS

property specialEffects
 enables/disables things like animated axes, etc.

***
<a name="PROP_DRAWANTIALIAS"></a>
# PROP_DRAWANTIALIAS



***
<a name="PROP_TEXTANTIALIAS"></a>
# PROP_TEXTANTIALIAS



***
<a name="PROP_DRAWGRID"></a>
# PROP_DRAWGRID



***
<a name="PROP_DRAWMINORGRID"></a>
# PROP_DRAWMINORGRID



***
<a name="PROP_OVERRENDERING"></a>
# PROP_OVERRENDERING

overRendering is a hint to the plots that the data outside the visible axis bounds should be rendered
 so that operations like pan are more fluid.

***
<a name="PROP_AUTORANGING"></a>
# PROP_AUTORANGING



***
<a name="PROP_AUTORANGETYPE"></a>
# PROP_AUTORANGETYPE



***
<a name="PROP_AUTOLABELLING"></a>
# PROP_AUTOLABELLING



***
<a name="PROP_AUTOLAYOUT"></a>
# PROP_AUTOLAYOUT



***
<a name="PROP_DAY_OF_YEAR"></a>
# PROP_DAY_OF_YEAR



***
<a name="PROP_USE_TIME_RANGE_EDITOR"></a>
# PROP_USE_TIME_RANGE_EDITOR

Use time range editor instead of Data Set Selector.

***
<a name="PROP_NEARESTNEIGHBOR"></a>
# PROP_NEARESTNEIGHBOR



***
<a name="PROP_MOUSEMODULE"></a>
# PROP_MOUSEMODULE



***
<a name="PROP_SLICEREBINNEDDATA"></a>
# PROP_SLICEREBINNEDDATA



***
<a name="PROP_PRINTINGTAG"></a>
# PROP_PRINTINGTAG



***
<a name="PROP_PRINTINGLOGLEVEL"></a>
# PROP_PRINTINGLOGLEVEL



***
<a name="PROP_DISPLAYLOGLEVEL"></a>
# PROP_DISPLAYLOGLEVEL



***
<a name="PROP_LOGMESSAGETIMEOUTSEC"></a>
# PROP_LOGMESSAGETIMEOUTSEC



***
<a name="PROP_SCANENABLED"></a>
# PROP_SCANENABLED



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
<a name="getAutorangeType"></a>
# getAutorangeType
getAutorangeType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getAutorangeType&unscoped_q=getAutorangeType">[search for examples]</a>

***
<a name="getBackground"></a>
# getBackground
getBackground(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getBackground&unscoped_q=getBackground">[search for examples]</a>

***
<a name="getCanvasFont"></a>
# getCanvasFont
getCanvasFont(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getCanvasFont&unscoped_q=getCanvasFont">[search for examples]</a>

***
<a name="getColor"></a>
# getColor
getColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Getter for property color.

### Returns:
Value of property color.

<a href="https://github.com/autoplot/dev/search?q=getColor&unscoped_q=getColor">[search for examples]</a>

***
<a name="getColortable"></a>
# getColortable
getColortable(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar/Type.html">org.das2.graph.DasColorBar.Type</a>



### Returns:
org.das2.graph.DasColorBar.Type


<a href="https://github.com/autoplot/dev/search?q=getColortable&unscoped_q=getColortable">[search for examples]</a>

***
<a name="getController"></a>
# getController
getController(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/OptionsPrefsController.html">org.autoplot.dom.OptionsPrefsController</a>



### Returns:
org.autoplot.dom.OptionsPrefsController


<a href="https://github.com/autoplot/dev/search?q=getController&unscoped_q=getController">[search for examples]</a>

***
<a name="getDisplayLogLevel"></a>
# getDisplayLogLevel
getDisplayLogLevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Level.html">java.util.logging.Level</a>



### Returns:
java.util.logging.Level


<a href="https://github.com/autoplot/dev/search?q=getDisplayLogLevel&unscoped_q=getDisplayLogLevel">[search for examples]</a>

***
<a name="getFillColor"></a>
# getFillColor
getFillColor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>

Getter for property fillColor.

### Returns:
Value of property fillColor.

<a href="https://github.com/autoplot/dev/search?q=getFillColor&unscoped_q=getFillColor">[search for examples]</a>

***
<a name="getForeground"></a>
# getForeground
getForeground(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a>



### Returns:
java.awt.Color


<a href="https://github.com/autoplot/dev/search?q=getForeground&unscoped_q=getForeground">[search for examples]</a>

***
<a name="getHeight"></a>
# getHeight
getHeight(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getHeight&unscoped_q=getHeight">[search for examples]</a>

***
<a name="getLineThickness"></a>
# getLineThickness
getLineThickness(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLineThickness&unscoped_q=getLineThickness">[search for examples]</a>

***
<a name="getLogMessageTimeoutSec"></a>
# getLogMessageTimeoutSec
getLogMessageTimeoutSec(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getLogMessageTimeoutSec&unscoped_q=getLogMessageTimeoutSec">[search for examples]</a>

***
<a name="getMouseModule"></a>
# getMouseModule
getMouseModule(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/MouseModuleType.html">org.autoplot.MouseModuleType</a>



### Returns:
org.autoplot.MouseModuleType


<a href="https://github.com/autoplot/dev/search?q=getMouseModule&unscoped_q=getMouseModule">[search for examples]</a>

***
<a name="getMultiLineTextAlignment"></a>
# getMultiLineTextAlignment
getMultiLineTextAlignment(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a>



### Returns:
float


<a href="https://github.com/autoplot/dev/search?q=getMultiLineTextAlignment&unscoped_q=getMultiLineTextAlignment">[search for examples]</a>

***
<a name="getPrintingLogLevel"></a>
# getPrintingLogLevel
getPrintingLogLevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Level.html">java.util.logging.Level</a>



### Returns:
java.util.logging.Level


<a href="https://github.com/autoplot/dev/search?q=getPrintingLogLevel&unscoped_q=getPrintingLogLevel">[search for examples]</a>

***
<a name="getPrintingTag"></a>
# getPrintingTag
getPrintingTag(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPrintingTag&unscoped_q=getPrintingTag">[search for examples]</a>

***
<a name="getTicklen"></a>
# getTicklen
getTicklen(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getTicklen&unscoped_q=getTicklen">[search for examples]</a>

***
<a name="getWidth"></a>
# getWidth
getWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getWidth&unscoped_q=getWidth">[search for examples]</a>

***
<a name="isAutolabelling"></a>
# isAutolabelling
isAutolabelling(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutolabelling&unscoped_q=isAutolabelling">[search for examples]</a>

***
<a name="isAutolayout"></a>
# isAutolayout
isAutolayout(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutolayout&unscoped_q=isAutolayout">[search for examples]</a>

***
<a name="isAutoranging"></a>
# isAutoranging
isAutoranging(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isAutoranging&unscoped_q=isAutoranging">[search for examples]</a>

***
<a name="isDataVisible"></a>
# isDataVisible
isDataVisible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDataVisible&unscoped_q=isDataVisible">[search for examples]</a>

***
<a name="isDayOfYear"></a>
# isDayOfYear
isDayOfYear(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDayOfYear&unscoped_q=isDayOfYear">[search for examples]</a>

***
<a name="isDrawAntiAlias"></a>
# isDrawAntiAlias
isDrawAntiAlias(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDrawAntiAlias&unscoped_q=isDrawAntiAlias">[search for examples]</a>

***
<a name="isDrawGrid"></a>
# isDrawGrid
isDrawGrid(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDrawGrid&unscoped_q=isDrawGrid">[search for examples]</a>

***
<a name="isDrawMinorGrid"></a>
# isDrawMinorGrid
isDrawMinorGrid(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDrawMinorGrid&unscoped_q=isDrawMinorGrid">[search for examples]</a>

***
<a name="isFlipColorbarLabel"></a>
# isFlipColorbarLabel
isFlipColorbarLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFlipColorbarLabel&unscoped_q=isFlipColorbarLabel">[search for examples]</a>

***
<a name="isLayoutVisible"></a>
# isLayoutVisible
isLayoutVisible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLayoutVisible&unscoped_q=isLayoutVisible">[search for examples]</a>

***
<a name="isLogConsoleVisible"></a>
# isLogConsoleVisible
isLogConsoleVisible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLogConsoleVisible&unscoped_q=isLogConsoleVisible">[search for examples]</a>

***
<a name="isNearestNeighbor"></a>
# isNearestNeighbor
isNearestNeighbor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isNearestNeighbor&unscoped_q=isNearestNeighbor">[search for examples]</a>

***
<a name="isOppositeAxisVisible"></a>
# isOppositeAxisVisible
isOppositeAxisVisible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOppositeAxisVisible&unscoped_q=isOppositeAxisVisible">[search for examples]</a>

***
<a name="isOverRendering"></a>
# isOverRendering
isOverRendering(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOverRendering&unscoped_q=isOverRendering">[search for examples]</a>

***
<a name="isScanEnabled"></a>
# isScanEnabled
isScanEnabled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isScanEnabled&unscoped_q=isScanEnabled">[search for examples]</a>

***
<a name="isScriptVisible"></a>
# isScriptVisible
isScriptVisible(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isScriptVisible&unscoped_q=isScriptVisible">[search for examples]</a>

***
<a name="isServerEnabled"></a>
# isServerEnabled
isServerEnabled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isServerEnabled&unscoped_q=isServerEnabled">[search for examples]</a>

***
<a name="isSliceRebinnedData"></a>
# isSliceRebinnedData
isSliceRebinnedData(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isSliceRebinnedData&unscoped_q=isSliceRebinnedData">[search for examples]</a>

***
<a name="isSpecialEffects"></a>
# isSpecialEffects
isSpecialEffects(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isSpecialEffects&unscoped_q=isSpecialEffects">[search for examples]</a>

***
<a name="isTextAntiAlias"></a>
# isTextAntiAlias
isTextAntiAlias(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isTextAntiAlias&unscoped_q=isTextAntiAlias">[search for examples]</a>

***
<a name="isUseTimeRangeEditor"></a>
# isUseTimeRangeEditor
isUseTimeRangeEditor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isUseTimeRangeEditor&unscoped_q=isUseTimeRangeEditor">[search for examples]</a>

***
<a name="setAutolabelling"></a>
# setAutolabelling
setAutolabelling( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> autolabelling ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autolabelling - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutolabelling&unscoped_q=setAutolabelling">[search for examples]</a>

***
<a name="setAutolayout"></a>
# setAutolayout
setAutolayout( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> autolayout ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autolayout - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutolayout&unscoped_q=setAutolayout">[search for examples]</a>

***
<a name="setAutorangeType"></a>
# setAutorangeType
setAutorangeType( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> autorangeType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
autorangeType - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutorangeType&unscoped_q=setAutorangeType">[search for examples]</a>

***
<a name="setAutoranging"></a>
# setAutoranging
setAutoranging( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> newautoranging ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newautoranging - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAutoranging&unscoped_q=setAutoranging">[search for examples]</a>

***
<a name="setBackground"></a>
# setBackground
setBackground( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> background ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
background - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setBackground&unscoped_q=setBackground">[search for examples]</a>

***
<a name="setCanvasFont"></a>
# setCanvasFont
setCanvasFont( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> canvasFont ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
canvasFont - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCanvasFont&unscoped_q=setCanvasFont">[search for examples]</a>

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
<a name="setColortable"></a>
# setColortable
setColortable( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar/Type.html">org.das2.graph.DasColorBar.Type</a> colortable ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
colortable - a DasColorBar.Type

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColortable&unscoped_q=setColortable">[search for examples]</a>

***
<a name="setDataVisible"></a>
# setDataVisible
setDataVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dataVisible ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dataVisible - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataVisible&unscoped_q=setDataVisible">[search for examples]</a>

***
<a name="setDayOfYear"></a>
# setDayOfYear
setDayOfYear( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dayOfYear ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dayOfYear - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDayOfYear&unscoped_q=setDayOfYear">[search for examples]</a>

***
<a name="setDisplayLogLevel"></a>
# setDisplayLogLevel
setDisplayLogLevel( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Level.html">java.util.logging.Level</a> displayLogLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
displayLogLevel - a Level

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDisplayLogLevel&unscoped_q=setDisplayLogLevel">[search for examples]</a>

***
<a name="setDrawAntiAlias"></a>
# setDrawAntiAlias
setDrawAntiAlias( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawAntiAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
drawAntiAlias - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawAntiAlias&unscoped_q=setDrawAntiAlias">[search for examples]</a>

***
<a name="setDrawGrid"></a>
# setDrawGrid
setDrawGrid( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawGrid ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
drawGrid - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawGrid&unscoped_q=setDrawGrid">[search for examples]</a>

***
<a name="setDrawMinorGrid"></a>
# setDrawMinorGrid
setDrawMinorGrid( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawMinorGrid ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
drawMinorGrid - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawMinorGrid&unscoped_q=setDrawMinorGrid">[search for examples]</a>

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
<a name="setFlipColorbarLabel"></a>
# setFlipColorbarLabel
setFlipColorbarLabel( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> flipColorbarLabel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
flipColorbarLabel - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFlipColorbarLabel&unscoped_q=setFlipColorbarLabel">[search for examples]</a>

***
<a name="setForeground"></a>
# setForeground
setForeground( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> foreground ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
foreground - a Color

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setForeground&unscoped_q=setForeground">[search for examples]</a>

***
<a name="setHeight"></a>
# setHeight
setHeight( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the initial height of the canvases in pixels

### Parameters:
height - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHeight&unscoped_q=setHeight">[search for examples]</a>

***
<a name="setLayoutVisible"></a>
# setLayoutVisible
setLayoutVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> layoutVisible ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
layoutVisible - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLayoutVisible&unscoped_q=setLayoutVisible">[search for examples]</a>

***
<a name="setLineThickness"></a>
# setLineThickness
setLineThickness( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> lineThickness ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

lineThickness is the thickness of axes and ticks.

### Parameters:
lineThickness - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLineThickness&unscoped_q=setLineThickness">[search for examples]</a>

***
<a name="setLogConsoleVisible"></a>
# setLogConsoleVisible
setLogConsoleVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> logConsoleVisible ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
logConsoleVisible - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLogConsoleVisible&unscoped_q=setLogConsoleVisible">[search for examples]</a>

***
<a name="setLogMessageTimeoutSec"></a>
# setLogMessageTimeoutSec
setLogMessageTimeoutSec( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> logMessageTimeoutSec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
logMessageTimeoutSec - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLogMessageTimeoutSec&unscoped_q=setLogMessageTimeoutSec">[search for examples]</a>

***
<a name="setMouseModule"></a>
# setMouseModule
setMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/MouseModuleType.html">org.autoplot.MouseModuleType</a> mouseModule ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
mouseModule - a MouseModuleType

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setMouseModule&unscoped_q=setMouseModule">[search for examples]</a>

***
<a name="setMultiLineTextAlignment"></a>
# setMultiLineTextAlignment
setMultiLineTextAlignment( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> multiLineTextAlignment ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
multiLineTextAlignment - a float

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setMultiLineTextAlignment&unscoped_q=setMultiLineTextAlignment">[search for examples]</a>

***
<a name="setNearestNeighbor"></a>
# setNearestNeighbor
setNearestNeighbor( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> nearestNeighbor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
nearestNeighbor - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setNearestNeighbor&unscoped_q=setNearestNeighbor">[search for examples]</a>

***
<a name="setOppositeAxisVisible"></a>
# setOppositeAxisVisible
setOppositeAxisVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> oppositeAxisVisible ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
oppositeAxisVisible - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOppositeAxisVisible&unscoped_q=setOppositeAxisVisible">[search for examples]</a>

***
<a name="setOverRendering"></a>
# setOverRendering
setOverRendering( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> overRendering ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
overRendering - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOverRendering&unscoped_q=setOverRendering">[search for examples]</a>

***
<a name="setPrintingLogLevel"></a>
# setPrintingLogLevel
setPrintingLogLevel( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Level.html">java.util.logging.Level</a> printingLogLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
printingLogLevel - a Level

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrintingLogLevel&unscoped_q=setPrintingLogLevel">[search for examples]</a>

***
<a name="setPrintingTag"></a>
# setPrintingTag
setPrintingTag( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> printingTag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
printingTag - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrintingTag&unscoped_q=setPrintingTag">[search for examples]</a>

***
<a name="setScanEnabled"></a>
# setScanEnabled
setScanEnabled( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> scanEnabled ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
scanEnabled - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScanEnabled&unscoped_q=setScanEnabled">[search for examples]</a>

***
<a name="setScriptVisible"></a>
# setScriptVisible
setScriptVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> scriptVisible ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
scriptVisible - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScriptVisible&unscoped_q=setScriptVisible">[search for examples]</a>

***
<a name="setServerEnabled"></a>
# setServerEnabled
setServerEnabled( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> serverEnabled ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
serverEnabled - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setServerEnabled&unscoped_q=setServerEnabled">[search for examples]</a>

***
<a name="setSliceRebinnedData"></a>
# setSliceRebinnedData
setSliceRebinnedData( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sliceRebinnedData ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sliceRebinnedData - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSliceRebinnedData&unscoped_q=setSliceRebinnedData">[search for examples]</a>

***
<a name="setSpecialEffects"></a>
# setSpecialEffects
setSpecialEffects( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> specialEffects ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
specialEffects - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSpecialEffects&unscoped_q=setSpecialEffects">[search for examples]</a>

***
<a name="setTextAntiAlias"></a>
# setTextAntiAlias
setTextAntiAlias( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> textAntiAlias ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
textAntiAlias - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTextAntiAlias&unscoped_q=setTextAntiAlias">[search for examples]</a>

***
<a name="setTicklen"></a>
# setTicklen
setTicklen( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ticklen ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ticklen - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTicklen&unscoped_q=setTicklen">[search for examples]</a>

***
<a name="setUseTimeRangeEditor"></a>
# setUseTimeRangeEditor
setUseTimeRangeEditor( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> useTimeRangeEditor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
useTimeRangeEditor - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUseTimeRangeEditor&unscoped_q=setUseTimeRangeEditor">[search for examples]</a>

***
<a name="setWidth"></a>
# setWidth
setWidth( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the initial width of the canvases in pixels

### Parameters:
width - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setWidth&unscoped_q=setWidth">[search for examples]</a>

***
<a name="syncTo"></a>
# syncTo
syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

synchronizes to another node, except unlike other nodes where this is
 thorough by default, this is the minimal set of properties that 
 will provide a usable display.  These include the colors and the fonts,
 and the timeRange editor mode, flip colorbar label, the ticklen, and last
 scanEnabled.

### Parameters:
n - the node
<br>exclude - the properties to exclude.

### Returns:
void (returns nothing)

### See Also:
<a href='https://sourceforge.net/p/autoplot/bugs/2175/'>https://sourceforge.net/p/autoplot/bugs/2175/</a> <br>

<a href="https://github.com/autoplot/dev/search?q=syncTo&unscoped_q=syncTo">[search for examples]</a>

syncTo( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="syncToAll"></a>
# syncToAll
syncToAll( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> exclude ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

synchronizes any property having to do with the appearance of the
 plot.  This includes user preferences like the axis grid, and also performance
 switches which may have a minor effect on appearance such as overrendering.
 This was introduced to support createPngWalk, which should have an appearance
 as close as possible to the vap.

### Parameters:
n - the node
<br>exclude - the properties to exclude.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=syncToAll&unscoped_q=syncToAll">[search for examples]</a>

