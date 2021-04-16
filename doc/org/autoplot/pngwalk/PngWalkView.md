# org.autoplot.pngwalk.PngWalkViewThis is the abstract superclass for views in the PNGWalk tool.  Concrete
 subclasses will do the work of actually laying out a particular view and
 handling events on it.
***
<a name="PROP_THUMBNAILSIZE"></a>
# PROP_THUMBNAILSIZE



***
<a name="getMouseTarget"></a>
# getMouseTarget
getMouseTarget(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a>

return the component that will generate mouse events.  Some
 components have a JScrollPane, so simply adding a listener to the 
 PngWalkView doesn't work.  The base class implementation of this 
 simply returns the PngWalkView, but such components should override
 this method.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a>


<a href="https://github.com/autoplot/dev/search?q=getMouseTarget&unscoped_q=getMouseTarget">[search for examples]</a>

***
<a name="getMouseWheelListener"></a>
# getMouseWheelListener
getMouseWheelListener(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseWheelListener.html">java.awt.event.MouseWheelListener</a>

return the mouse wheel listener, which should be added to each panel so the sequence position is easily adjusted.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseWheelListener.html">java.awt.event.MouseWheelListener</a>


<a href="https://github.com/autoplot/dev/search?q=getMouseWheelListener&unscoped_q=getMouseWheelListener">[search for examples]</a>

***
<a name="getPopup"></a>
# getPopup
getPopup(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPopupMenu.html">javax.swing.JPopupMenu</a>



### Returns:
javax.swing.JPopupMenu


<a href="https://github.com/autoplot/dev/search?q=getPopup&unscoped_q=getPopup">[search for examples]</a>

***
<a name="getSequence"></a>
# getSequence
getSequence(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImageSequence.html">org.autoplot.pngwalk.WalkImageSequence</a>



### Returns:
org.autoplot.pngwalk.WalkImageSequence


<a href="https://github.com/autoplot/dev/search?q=getSequence&unscoped_q=getSequence">[search for examples]</a>

***
<a name="getThumbnailSize"></a>
# getThumbnailSize
getThumbnailSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getThumbnailSize&unscoped_q=getThumbnailSize">[search for examples]</a>

***
<a name="isShowCaptions"></a>
# isShowCaptions
isShowCaptions(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowCaptions&unscoped_q=isShowCaptions">[search for examples]</a>

***
<a name="propertyChange"></a>
# propertyChange
propertyChange( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeEvent.html">java.beans.PropertyChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Respond to property changes on the {@list WalkImageSequence} this view
 represents.  The default implementation just calls <code>repaint()</code>,
 (or <code>sequencChanged()</code> if appropriate) but subclasses may override.

### Parameters:
e - a PropertyChangeEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=propertyChange&unscoped_q=propertyChange">[search for examples]</a>

***
<a name="setSequence"></a>
# setSequence
setSequence( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImageSequence.html">org.autoplot.pngwalk.WalkImageSequence</a> sequence ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sequence - a WalkImageSequence

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSequence&unscoped_q=setSequence">[search for examples]</a>

***
<a name="setShowCaptions"></a>
# setShowCaptions
setShowCaptions( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showCaptions ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
showCaptions - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowCaptions&unscoped_q=setShowCaptions">[search for examples]</a>

***
<a name="setThumbnailSize"></a>
# setThumbnailSize
setThumbnailSize( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> thumbnailSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
thumbnailSize - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setThumbnailSize&unscoped_q=setThumbnailSize">[search for examples]</a>

