# org.autoplot.ApplicationModelInternal model of the application to separate model from view.
 Note this is the legacy model that still remains from the first implementation
 of Autoplot, and represents the most simple application.
ApplicationModel( )


***
<a name="PROP_PROMPT"></a>
# PROP_PROMPT



***
<a name="PREF_RECENT"></a>
# PREF_RECENT



***
<a name="PROPERTY_RECENT"></a>
# PROPERTY_RECENT



***
<a name="PROPERTY_BOOKMARKS"></a>
# PROPERTY_BOOKMARKS



***
<a name="PROP_NAME"></a>
# PROP_NAME



***
<a name="PROP_VAPFILE"></a>
# PROP_VAPFILE



***
<a name="addDasPeersToApp"></a>
# addDasPeersToApp
addDasPeersToApp(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This needs to be called after the application model is initialized and
 preferably from the event thread.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDasPeersToApp&unscoped_q=addDasPeersToApp">[search for examples]</a>

***
<a name="addDasPeersToAppAndWait"></a>
# addDasPeersToAppAndWait
addDasPeersToAppAndWait(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

addDasPeers should be called from the event thread.  This is intended to support old code that
 was loose about this with minimal impact on code.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDasPeersToAppAndWait&unscoped_q=addDasPeersToAppAndWait">[search for examples]</a>

***
<a name="addException"></a>
# addException
addException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> exx ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Record exceptions the same way we would record successful plots.
 This checks the system property "enableLogExceptions" and
 if "true" the exception is logged.  
 See HOME/autoplot_data/bookmarks/exceptions.txt.

### Parameters:
suri - the URI we were trying to plot.
<br>exx - the exception we got instead.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addException&unscoped_q=addException">[search for examples]</a>

***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
propertyName - a String
<br>listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addRecent"></a>
# addRecent
addRecent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Add the URI to the recently used list, and to the user's
 autoplot_data/bookmarks/history.txt.  No interpretation is done
 and pngwalk: and script: uris are acceptable.

### Parameters:
suri - the URI to add.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addRecent&unscoped_q=addRecent">[search for examples]</a>

***
<a name="createState"></a>
# createState
createState( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> deep ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a>

creates an ApplicationState object representing the current state.

### Parameters:
deep - if true, do a deeper, more expensive gathering of state.  In the initial implementation, this calculates the embedded dataset.

### Returns:
ApplicationState object

<a href="https://github.com/autoplot/dev/search?q=createState&unscoped_q=createState">[search for examples]</a>

***
<a name="dataSource"></a>
# dataSource
dataSource(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSource.html">org.autoplot.datasource.DataSource</a>



### Returns:
org.autoplot.datasource.DataSource


<a href="https://github.com/autoplot/dev/search?q=dataSource&unscoped_q=dataSource">[search for examples]</a>

***
<a name="doAutoLayout"></a>
# doAutoLayout
doAutoLayout(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

trigger autolayout, which adjusts the margins so that labels aren't cut off.  Note
 LayoutListener has similar code.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doAutoLayout&unscoped_q=doAutoLayout">[search for examples]</a>

***
<a name="doOpenVap"></a>
# doOpenVap
doOpenVap( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/LinkedHashMap.html">java.util.LinkedHashMap</a> deltas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Load the vap file at f, apply additional modifications to the DOM, then
 sync the application to this.  Deltas with names in all caps (e.g. PWD or FILE) 
 will be applied to the vap, looking for %{PWD} or %{FILE}:
 <li>PWD will be set to the current working directory of the vap file.

### Parameters:
f - a .vap file.
<br>deltas - list property name, property value pairs to apply to the
   vap DOM after it's loaded.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doOpenVap&unscoped_q=doOpenVap">[search for examples]</a>

doOpenVap( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/LinkedHashMap.html">java.util.LinkedHashMap</a> deltas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="exit"></a>
# exit
exit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=exit&unscoped_q=exit">[search for examples]</a>

***
<a name="getCanvas"></a>
# getCanvas
getCanvas(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>



### Returns:
org.das2.graph.DasCanvas


<a href="https://github.com/autoplot/dev/search?q=getCanvas&unscoped_q=getCanvas">[search for examples]</a>

***
<a name="getDataSourceFilterController"></a>
# getDataSourceFilterController
getDataSourceFilterController(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceController.html">org.autoplot.dom.DataSourceController</a>

see ScriptPanelSupport

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DataSourceController.html">org.autoplot.dom.DataSourceController</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSourceFilterController&unscoped_q=getDataSourceFilterController">[search for examples]</a>

***
<a name="getDataSourceURL"></a>
# getDataSourceURL
getDataSourceURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDataSourceURL&unscoped_q=getDataSourceURL">[search for examples]</a>

***
<a name="getDocumentModel"></a>
# getDocumentModel
getDocumentModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a>

return the dom containing the state of this application

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a>


<a href="https://github.com/autoplot/dev/search?q=getDocumentModel&unscoped_q=getDocumentModel">[search for examples]</a>

***
<a name="getExceptionHandler"></a>
# getExceptionHandler
getExceptionHandler(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/ExceptionHandler.html">org.das2.util.ExceptionHandler</a>



### Returns:
org.das2.util.ExceptionHandler


<a href="https://github.com/autoplot/dev/search?q=getExceptionHandler&unscoped_q=getExceptionHandler">[search for examples]</a>

***
<a name="getLegacyBookmarks"></a>
# getLegacyBookmarks
getLegacyBookmarks(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

Read the default bookmarks in, or those from the user's "bookmarks" pref node.

### Returns:
the bookmarks of the legacy user.

<a href="https://github.com/autoplot/dev/search?q=getLegacyBookmarks&unscoped_q=getLegacyBookmarks">[search for examples]</a>

***
<a name="getName"></a>
# getName
getName(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getName&unscoped_q=getName">[search for examples]</a>

***
<a name="getPrompt"></a>
# getPrompt
getPrompt(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPrompt&unscoped_q=getPrompt">[search for examples]</a>

***
<a name="getRecent"></a>
# getRecent
getRecent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

Get the recent URIs, from autoplot_data/bookmarks/bookmarks.recent.xml

### Returns:
the recent URIs

<a href="https://github.com/autoplot/dev/search?q=getRecent&unscoped_q=getRecent">[search for examples]</a>

getRecent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filter, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> limit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
getRecent( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/regex/Pattern.html">java.util.regex.Pattern</a> p, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> limit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
***
<a name="getStylePanelMaybeCached"></a>
# getStylePanelMaybeCached
getStylePanelMaybeCached( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/PlotStylePanel/StylePanel.html">org.autoplot.PlotStylePanel.StylePanel</a>

return a GUI controller for the RenderType, using a cached instance if
 available.

### Parameters:
renderType - a RenderType

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/PlotStylePanel/StylePanel.html">org.autoplot.PlotStylePanel.StylePanel</a>


<a href="https://github.com/autoplot/dev/search?q=getStylePanelMaybeCached&unscoped_q=getStylePanelMaybeCached">[search for examples]</a>

***
<a name="getThumbnail"></a>
# getThumbnail
getThumbnail( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a>

return a thumbnail for the state.  TODO: multiple steps produces better result.  See http://www.philreeve.com/java_high_quality_thumbnails.php

### Parameters:
height - the height in pixels

### Returns:
the thumbnail, or null if one cannot be created

<a href="https://github.com/autoplot/dev/search?q=getThumbnail&unscoped_q=getThumbnail">[search for examples]</a>

***
<a name="getVapFile"></a>
# getVapFile
getVapFile(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getVapFile&unscoped_q=getVapFile">[search for examples]</a>

***
<a name="isApplet"></a>
# isApplet
isApplet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

An early version of Autoplot worked as an applet.  The applet mode
 is no longer supported.

### Returns:
true if this is an applet.

<a href="https://github.com/autoplot/dev/search?q=isApplet&unscoped_q=isApplet">[search for examples]</a>

***
<a name="isApplication"></a>
# isApplication
isApplication(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Return true if this is running as an application.

### Returns:
true if this is running as an application.

<a href="https://github.com/autoplot/dev/search?q=isApplication&unscoped_q=isApplication">[search for examples]</a>

***
<a name="isHeadless"></a>
# isHeadless
isHeadless(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Return true if the application is headless.

### Returns:
true if the application is headless.

<a href="https://github.com/autoplot/dev/search?q=isHeadless&unscoped_q=isHeadless">[search for examples]</a>

***
<a name="isRestoringState"></a>
# isRestoringState
isRestoringState(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isRestoringState&unscoped_q=isRestoringState">[search for examples]</a>

***
<a name="isSandboxed"></a>
# isSandboxed
isSandboxed(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isSandboxed&unscoped_q=isSandboxed">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
propertyName - a String
<br>listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="restoreState"></a>
# restoreState
restoreState( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> state ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the application state.

### Parameters:
state - a Application

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=restoreState&unscoped_q=restoreState">[search for examples]</a>

***
<a name="setApplet"></a>
# setApplet
setApplet( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
v - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setApplet&unscoped_q=setApplet">[search for examples]</a>

***
<a name="setCanvasSize"></a>
# setCanvasSize
setCanvasSize( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the canvas size, to the extent that this is possible.

### Parameters:
width - width in pixels
<br>height - height in pixels

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCanvasSize&unscoped_q=setCanvasSize">[search for examples]</a>

***
<a name="setDataSet"></a>
# setDataSet
setDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Just plot this dataset.  No capabilities, no URLs.  Metadata is set to
 allow inspection of dataset.

### Parameters:
ds - a dataset

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSet&unscoped_q=setDataSet">[search for examples]</a>

setDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> chNum, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
setDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> chNum, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> reset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
setDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> chNum, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setDataSource"></a>
# setDataSource
setDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSource.html">org.autoplot.datasource.DataSource</a> dataSource ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dataSource - a DataSource

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSource&unscoped_q=setDataSource">[search for examples]</a>

***
<a name="setDataSourceURL"></a>
# setDataSourceURL
setDataSourceURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Plot this URI, without checking to see if the URI is valid by 
 checking reject of the data source.
 When using the AutoplotUI, it is preferable to use AutoplotUI.plotUri, 
 which will have the effect of typing in the URI and hitting the "go" 
 arrow button.

### Parameters:
suri - the URI

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDataSourceURL&unscoped_q=setDataSourceURL">[search for examples]</a>

***
<a name="setExceptionHandler"></a>
# setExceptionHandler
setExceptionHandler( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/ExceptionHandler.html">org.das2.util.ExceptionHandler</a> eh ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the code that will handle uncaught exceptions.  This could be a
 GUI that shows the user the problem and submits bug reports.  This could
 also simply call exit with a non-zero return code for headless use.

### Parameters:
eh - a ExceptionHandler

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setExceptionHandler&unscoped_q=setExceptionHandler">[search for examples]</a>

***
<a name="setFocus"></a>
# setFocus
setFocus( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> chNum ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Just set the focus to the given dataSourceFilter index.  plotElements and dataSourceFilters
 are added until the index exists.  This is introduced to support code where we reenter
 Autoplot with the position switch, and we can to then call maybePlot so that completions can
 happen.

### Parameters:
chNum - the index of the DataSourceFilter to use.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFocus&unscoped_q=setFocus">[search for examples]</a>

***
<a name="setLocation"></a>
# setLocation
setLocation( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the location of the application container.  This will generally
 have some small offset from the canvas.

### Parameters:
x - the upper-left corner location.
<br>y - the upper-left corner location.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLocation&unscoped_q=setLocation">[search for examples]</a>

***
<a name="setName"></a>
# setName
setName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setName&unscoped_q=setName">[search for examples]</a>

***
<a name="setPrompt"></a>
# setPrompt
setPrompt( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> prompt ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the prompt used for command line sessions.  By default this is 
 "autoplot> ".

### Parameters:
prompt - the new one-line prompt

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrompt&unscoped_q=setPrompt">[search for examples]</a>

***
<a name="setResizeRequestListener"></a>
# setResizeRequestListener
setResizeRequestListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel/ResizeRequestListener.html">org.autoplot.ApplicationModel.ResizeRequestListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the code which will handle resize requests, for example if
 a .vap is loaded.

### Parameters:
listener - the listener.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setResizeRequestListener&unscoped_q=setResizeRequestListener">[search for examples]</a>

***
<a name="setRestoringState"></a>
# setRestoringState
setRestoringState( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRestoringState&unscoped_q=setRestoringState">[search for examples]</a>

***
<a name="setSandboxed"></a>
# setSandboxed
setSandboxed( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sandboxed ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

mark that the app is running in sandboxed mode, though note that
 this does not add the security manager.

### Parameters:
sandboxed - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSandboxed&unscoped_q=setSandboxed">[search for examples]</a>

***
<a name="setVapFile"></a>
# setVapFile
setVapFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> vapFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

handy property to contain the current file name.

### Parameters:
vapFile - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setVapFile&unscoped_q=setVapFile">[search for examples]</a>

***
<a name="showMessage"></a>
# showMessage
showMessage( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> messageType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Show a message to the scientist.  This will handle headless mode
 by printing to stderr.

### Parameters:
message - the message to show
<br>title - a title for the dialog
<br>messageType - JOptionPane.WARNING_MESSAGE, JOptionPane.INFORMATION_MESSAGE, JOptionPane.PLAIN_MESSAGE,

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showMessage&unscoped_q=showMessage">[search for examples]</a>

***
<a name="waitUntilIdle"></a>
# <del>waitUntilIdle</del>
Deprecated: use waitUntilIdle() instead.
waitUntilIdle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
