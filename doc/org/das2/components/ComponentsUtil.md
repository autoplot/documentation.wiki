# org.das2.components.ComponentsUtilUtilities for managing components.
ComponentsUtil( )


***
<a name="createPopupCanvas"></a>
# createPopupCanvas
createPopupCanvas( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> width, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> height ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a>



### Parameters:
parent - a Component
<br>title - a String
<br>width - a int
<br>height - a int

### Returns:
org.das2.graph.DasCanvas


<a href="https://github.com/autoplot/dev/search?q=createPopupCanvas&unscoped_q=createPopupCanvas">[search for examples]</a>

***
<a name="getPdfButtonAction"></a>
# getPdfButtonAction
getPdfButtonAction( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>



### Parameters:
canvas - a DasCanvas

### Returns:
javax.swing.Action


<a href="https://github.com/autoplot/dev/search?q=getPdfButtonAction&unscoped_q=getPdfButtonAction">[search for examples]</a>

***
<a name="verifyVisible"></a>
# verifyVisible
verifyVisible( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>

return null if the rectangle is visible, or a new rectangle where it
 should be moved if it is not.

### Parameters:
r - a Rectangle

### Returns:
null or a new suggested rectangle.

<a href="https://github.com/autoplot/dev/search?q=verifyVisible&unscoped_q=verifyVisible">[search for examples]</a>

