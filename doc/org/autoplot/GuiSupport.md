# org.autoplot.GuiSupportExtra methods to support AutoplotUI.
GuiSupport( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> parent )


***
<a name="createCloneApplicationAction"></a>
# createCloneApplicationAction
createCloneApplicationAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>



### Returns:
javax.swing.Action


<a href="https://github.com/autoplot/dev/search?q=createCloneApplicationAction&unscoped_q=createCloneApplicationAction">[search for examples]</a>

***
<a name="createEZAccessMenu"></a>
# createEZAccessMenu
createEZAccessMenu( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a>



### Parameters:
plot - a Plot

### Returns:
javax.swing.JMenu


<a href="https://github.com/autoplot/dev/search?q=createEZAccessMenu&unscoped_q=createEZAccessMenu">[search for examples]</a>

***
<a name="createExamplesPopup"></a>
# createExamplesPopup
createExamplesPopup( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTextField.html">javax.swing.JTextField</a> tf, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> labels, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tooltips ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseAdapter.html">java.awt.event.MouseAdapter</a>

legacy code for adding examples to a text field.

### Parameters:
tf - a JTextField
<br>labels - a java.lang.String[]
<br>tooltips - a java.lang.String[]

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseAdapter.html">java.awt.event.MouseAdapter</a>


<a href="https://github.com/autoplot/dev/search?q=createExamplesPopup&unscoped_q=createExamplesPopup">[search for examples]</a>

***
<a name="createNewApplicationAction"></a>
# createNewApplicationAction
createNewApplicationAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>



### Returns:
javax.swing.Action


<a href="https://github.com/autoplot/dev/search?q=createNewApplicationAction&unscoped_q=createNewApplicationAction">[search for examples]</a>

***
<a name="createNewDOMAction"></a>
# createNewDOMAction
createNewDOMAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>



### Returns:
javax.swing.Action


<a href="https://github.com/autoplot/dev/search?q=createNewDOMAction&unscoped_q=createNewDOMAction">[search for examples]</a>

***
<a name="doCopyDataSetImage"></a>
# doCopyDataSetImage
doCopyDataSetImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doCopyDataSetImage&unscoped_q=doCopyDataSetImage">[search for examples]</a>

***
<a name="doCopyDataSetURL"></a>
# doCopyDataSetURL
doCopyDataSetURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy the current URI to the system clipboard.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doCopyDataSetURL&unscoped_q=doCopyDataSetURL">[search for examples]</a>

***
<a name="doPasteClipboardPlotElementsIntoPlot"></a>
# doPasteClipboardPlotElementsIntoPlot
doPasteClipboardPlotElementsIntoPlot( Object client, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/ApplicationController.html">org.autoplot.dom.ApplicationController</a> controller, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> state, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/PlotElement.html">org.autoplot.dom.PlotElement</a> pes, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> selected, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> targetPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

do not use, this is introduced for testing.

### Parameters:
client - just used as lock object
<br>controller - the drop target's controller.
<br>state - the DOM we are merging in.
<br>pes - the plotElements from state.
<br>selected - a boolean[]
<br>targetPlot - a Plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doPasteClipboardPlotElementsIntoPlot&unscoped_q=doPasteClipboardPlotElementsIntoPlot">[search for examples]</a>

***
<a name="doPasteDataSetURL"></a>
# doPasteDataSetURL
doPasteDataSetURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doPasteDataSetURL&unscoped_q=doPasteDataSetURL">[search for examples]</a>

***
<a name="editPlotElement"></a>
# editPlotElement
editPlotElement( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> applicationModel, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
applicationModel - a ApplicationModel
<br>parent - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=editPlotElement&unscoped_q=editPlotElement">[search for examples]</a>

***
<a name="getFileNameExtensionFilter"></a>
# getFileNameExtensionFilter
getFileNameExtensionFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ext ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/filechooser/FileFilter.html">javax.swing.filechooser.FileFilter</a>

get simple filter based on extension for use with JFileChooser.

### Parameters:
description - descriptions, like "png image file"
<br>ext - file extension, like ".png"

### Returns:
the FileFilter

<a href="https://github.com/autoplot/dev/search?q=getFileNameExtensionFilter&unscoped_q=getFileNameExtensionFilter">[search for examples]</a>

***
<a name="getFrameForComponent"></a>
# getFrameForComponent
getFrameForComponent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a>

attempt to get the Frame for the component, which may already be a Frame.

### Parameters:
parent - a Component

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a>


<a href="https://github.com/autoplot/dev/search?q=getFrameForComponent&unscoped_q=getFrameForComponent">[search for examples]</a>

***
<a name="getPrintAction"></a>
# getPrintAction
getPrintAction( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ext ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>

return an action which will send the canvas to the printer.

### Parameters:
app - app containing the canvas
<br>parent - the focus dialog
<br>ext - extention like "svg" or "pdf" or "png"

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>


<a href="https://github.com/autoplot/dev/search?q=getPrintAction&unscoped_q=getPrintAction">[search for examples]</a>

***
<a name="getStylePanel"></a>
# getStylePanel
getStylePanel( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/RenderType.html">org.autoplot.RenderType</a> renderType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/PlotStylePanel/StylePanel.html">org.autoplot.PlotStylePanel.StylePanel</a>

return a GUI controller for the RenderType.

### Parameters:
renderType - the render type, such as RenderType.colorScatter

### Returns:
the GUI controller.

<a href="https://github.com/autoplot/dev/search?q=getStylePanel&unscoped_q=getStylePanel">[search for examples]</a>

***
<a name="importBookmarks"></a>
# importBookmarks
importBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> bookmarksFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Maybe import the bookmarks in response to the "bookmarks:..." URI.

### Parameters:
bookmarksFile - URL which refers to a local, HTTP, HTTPS, or FTP resource.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=importBookmarks&unscoped_q=importBookmarks">[search for examples]</a>

***
<a name="pasteClipboardIntoPlot"></a>
# pasteClipboardIntoPlot
pasteClipboardIntoPlot( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/ApplicationController.html">org.autoplot.dom.ApplicationController</a> controller, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> newP ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

replace the plot with the plot stored in the clipboard.  This plot
 in the clipboard is simply a one-plot .vap file.

### Parameters:
app - component parent for dialogs.
<br>controller - the application controller where we
<br>newP - the plotElements are added to this plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=pasteClipboardIntoPlot&unscoped_q=pasteClipboardIntoPlot">[search for examples]</a>

***
<a name="pasteClipboardPlotElementsIntoPlot"></a>
# pasteClipboardPlotElementsIntoPlot
pasteClipboardPlotElementsIntoPlot( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/ApplicationController.html">org.autoplot.dom.ApplicationController</a> controller, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> targetPlot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

allow plot elements from the clipboard single-plot .vap into the target plot.
 This will just insert new plot elements which point at the same data source.
 This was added to make it easier to add reference lines (Fce, Fuh) to
 spectrograms of each B-field component.

### Parameters:
app - component parent for dialogs.
<br>controller - the application controller where we
<br>targetPlot - the plotElements are added to this plot

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=pasteClipboardPlotElementsIntoPlot&unscoped_q=pasteClipboardPlotElementsIntoPlot">[search for examples]</a>

***
<a name="pickFont"></a>
# pickFont
pickFont( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a>

show the pick font dialog.  The font chosen, is applied and returned, or null if cancel was pressed.

### Parameters:
parent - dialog parent.
<br>app - the applicationModel with canvas.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a>


<a href="https://github.com/autoplot/dev/search?q=pickFont&unscoped_q=pickFont">[search for examples]</a>

***
<a name="raiseApplicationWindow"></a>
# raiseApplicationWindow
raiseApplicationWindow( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a> frame ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

raise the application window
 http://stackoverflow.com/questions/309023/howto-bring-a-java-window-to-the-front
 This is not working for me on Ubuntu 10.04.

### Parameters:
frame - a Frame

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=raiseApplicationWindow&unscoped_q=raiseApplicationWindow">[search for examples]</a>

***
<a name="setClipboard"></a>
# setClipboard
setClipboard( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the system clipboard (cut-n-paste mouse buffer).

### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setClipboard&unscoped_q=setClipboard">[search for examples]</a>

***
<a name="setFont"></a>
# setFont
setFont( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a> nf ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Font.html">java.awt.Font</a>

encapsulates the goofy logic about setting the font.

### Parameters:
app - a ApplicationModel
<br>nf - a Font

### Returns:
the Font actually used.

<a href="https://github.com/autoplot/dev/search?q=setFont&unscoped_q=setFont">[search for examples]</a>

