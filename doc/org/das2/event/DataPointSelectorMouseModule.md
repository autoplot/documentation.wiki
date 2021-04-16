# org.das2.event.DataPointSelectorMouseModuleGeneral purpose mouse module for getting data point selections.  The client
 provides the DragRenderer, generally a vertical line, horizontal line or a
 crosshair.

 Three properties control when DataPointSelectionEvents are to be fired:
   dragEvents     as the mouse is dragged,
   keyEvents      when a key is pressed.  (The key is the "keyChar" plane of the event)
   releaseEvents  when the mouse is released.  (false by default)
DataPointSelectorMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetConsumer.html">org.das2.dataset.DataSetConsumer</a> consumer, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DragRenderer.html">org.das2.event.DragRenderer</a> dragRenderer, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label )


***
<a name="addDataPointSelectionListener"></a>
# addDataPointSelectionListener
addDataPointSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataPointSelectionListener.html">org.das2.event.DataPointSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Registers DataPointSelectionListener to receive events.

### Parameters:
listener - The listener to register.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDataPointSelectionListener&unscoped_q=addDataPointSelectionListener">[search for examples]</a>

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
<a name="mousePointSelected"></a>
# mousePointSelected
mousePointSelected( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MousePointSelectionEvent.html">org.das2.event.MousePointSelectionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MousePointSelectionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mousePointSelected&unscoped_q=mousePointSelected">[search for examples]</a>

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
<a name="removeDataPointSelectionListener"></a>
# removeDataPointSelectionListener
removeDataPointSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataPointSelectionListener.html">org.das2.event.DataPointSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes DataPointSelectionListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeDataPointSelectionListener&unscoped_q=removeDataPointSelectionListener">[search for examples]</a>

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

