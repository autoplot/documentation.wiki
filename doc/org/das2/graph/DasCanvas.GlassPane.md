# org.das2.graph.DasCanvas.GlassPaneJPanel that lives above all other components, and is capable of blocking keyboard and mouse input from
 all components underneath.
GlassPane( )


***
<a name="keyPressed"></a>
# keyPressed
keyPressed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Invoked when a key has been pressed.
 See the class description for {@link KeyEvent} for a definition of
 a key pressed event.

### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyPressed&unscoped_q=keyPressed">[search for examples]</a>

***
<a name="keyReleased"></a>
# keyReleased
keyReleased( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Invoked when a key has been released.
 See the class description for {@link KeyEvent} for a definition of
 a key released event.

### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyReleased&unscoped_q=keyReleased">[search for examples]</a>

***
<a name="keyTyped"></a>
# keyTyped
keyTyped( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Invoked when a key has been typed.
 See the class description for {@link KeyEvent} for a definition of
 a key typed event.

### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyTyped&unscoped_q=keyTyped">[search for examples]</a>

***
<a name="mouseClicked"></a>
# mouseClicked
mouseClicked( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseClicked&unscoped_q=mouseClicked">[search for examples]</a>

***
<a name="mouseDragged"></a>
# mouseDragged
mouseDragged( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseDragged&unscoped_q=mouseDragged">[search for examples]</a>

***
<a name="mouseEntered"></a>
# mouseEntered
mouseEntered( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseEntered&unscoped_q=mouseEntered">[search for examples]</a>

***
<a name="mouseExited"></a>
# mouseExited
mouseExited( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseExited&unscoped_q=mouseExited">[search for examples]</a>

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
<a name="mouseReleased"></a>
# mouseReleased
mouseReleased( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseReleased&unscoped_q=mouseReleased">[search for examples]</a>

***
<a name="setDragRenderer"></a>
# setDragRenderer
setDragRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DragRenderer.html">org.das2.event.DragRenderer</a> r, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Point.html">java.awt.Point</a> p2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the DragRenderer to be painted on the glasspane.

### Parameters:
r - DragRenderer, for example the CrossHairRenderer or BoxZoomGesturesRenderer
<br>p1 - the start point to render
<br>p2 - the current point to render

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDragRenderer&unscoped_q=setDragRenderer">[search for examples]</a>

