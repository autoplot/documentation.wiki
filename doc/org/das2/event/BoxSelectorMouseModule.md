# org.das2.event.BoxSelectorMouseModuleGeneral purpose mouse module for getting data point selections.  The client
 provides the DragRenderer, generally a vertical line, horizontal line or a
 crosshair.

 Three properties control when BoxSelectionEvents are to be fired:
 <ul>
 <li> dragEvents,     as the mouse is dragged,
 <li> keyEvents,      when a key is pressed.  (The key is the "keyChar" plane of the event)
 <li> releaseEvents,  when the mouse is released.  (false by default)
 </ul>
 This is intended to be used as a base class for other slicers which need a
 range to be selected in X, Y, or both.
BoxSelectorMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvasComponent.html">org.das2.graph.DasCanvasComponent</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetConsumer.html">org.das2.dataset.DataSetConsumer</a> consumer, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DragRenderer.html">org.das2.event.DragRenderer</a> dragRenderer, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label )
create a new BoxSelectorMouseModule

***
<a name="addBoxSelectionListener"></a>
# addBoxSelectionListener
addBoxSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/BoxSelectionListener.html">org.das2.event.BoxSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Registers BoxSelectionListener to receive events.

### Parameters:
listener - The listener to register.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addBoxSelectionListener&unscoped_q=addBoxSelectionListener">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/BoxSelectorMouseModule.html">org.das2.event.BoxSelectorMouseModule</a>

create a BoxSelectorMouseModule

### Parameters:
parent - the plot component
<br>label - the label for this mouseModule.

### Returns:
new  BoxSelectorMouseModule

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="isDragEvents"></a>
# isDragEvents
isDragEvents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property dragEvents.

### Returns:
Value of property dragEvents.

<a href="https://github.com/autoplot/dev/search?q=isDragEvents&unscoped_q=isDragEvents">[search for examples]</a>

***
<a name="isKeyEvents"></a>
# isKeyEvents
isKeyEvents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property keyEvents.

### Returns:
Value of property keyEvents.

<a href="https://github.com/autoplot/dev/search?q=isKeyEvents&unscoped_q=isKeyEvents">[search for examples]</a>

***
<a name="isReleaseEvents"></a>
# isReleaseEvents
isReleaseEvents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property releaseEvents.

### Returns:
Value of property releaseEvents.

<a href="https://github.com/autoplot/dev/search?q=isReleaseEvents&unscoped_q=isReleaseEvents">[search for examples]</a>

***
<a name="keyPressed"></a>
# keyPressed
keyPressed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyPressed&unscoped_q=keyPressed">[search for examples]</a>

***
<a name="mouseMoved"></a>
# mouseMoved
mouseMoved( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseMoved&unscoped_q=mouseMoved">[search for examples]</a>

***
<a name="mousePressed"></a>
# mousePressed
mousePressed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mousePressed&unscoped_q=mousePressed">[search for examples]</a>

***
<a name="mouseRangeSelected"></a>
# mouseRangeSelected
mouseRangeSelected( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseDragEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseRangeSelected&unscoped_q=mouseRangeSelected">[search for examples]</a>

***
<a name="mouseReleased"></a>
# mouseReleased
mouseReleased( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseReleased&unscoped_q=mouseReleased">[search for examples]</a>

***
<a name="removeBoxSelectionListener"></a>
# removeBoxSelectionListener
removeBoxSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/BoxSelectionListener.html">org.das2.event.BoxSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes BoxSelectionListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeBoxSelectionListener&unscoped_q=removeBoxSelectionListener">[search for examples]</a>

***
<a name="setDragEvents"></a>
# setDragEvents
setDragEvents( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dragEvents ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property dragEvents.

### Parameters:
dragEvents - New value of property dragEvents.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDragEvents&unscoped_q=setDragEvents">[search for examples]</a>

***
<a name="setKeyEvents"></a>
# setKeyEvents
setKeyEvents( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> keyEvents ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property keyEvents.

### Parameters:
keyEvents - New value of property keyEvents.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setKeyEvents&unscoped_q=setKeyEvents">[search for examples]</a>

***
<a name="setReleaseEvents"></a>
# setReleaseEvents
setReleaseEvents( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> releaseEvents ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property releaseEvents.

### Parameters:
releaseEvents - New value of property releaseEvents.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReleaseEvents&unscoped_q=setReleaseEvents">[search for examples]</a>

***
<a name="setTweakable"></a>
# setTweakable
setTweakable( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

allow the last selection to be tweaked.  It's the client's responsibility
 to draw the current selection.

### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTweakable&unscoped_q=setTweakable">[search for examples]</a>

