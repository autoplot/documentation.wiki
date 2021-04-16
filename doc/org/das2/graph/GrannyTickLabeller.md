# org.das2.graph.GrannyTickLabellerTickLabeller based on the formatting and bounding-box capabilities of the
 GrannyTextRenderer.  This class by default creates a DatumFormatter for
 the tickDescriptor it receives, and then uses the grannyFormat method to
 get the label.  This object is useful as-is, but provides an easy way to
 get complex labels (e.g. TCAs) by overriding init and getLabel.
GrannyTickLabeller( )


***
<a name="PROP_FORMATTER"></a>
# PROP_FORMATTER



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="finished"></a>
# finished
finished(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=finished&unscoped_q=finished">[search for examples]</a>

***
<a name="getFormatter"></a>
# getFormatter
getFormatter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a>

the formatter.

### Returns:
the formatter

<a href="https://github.com/autoplot/dev/search?q=getFormatter&unscoped_q=getFormatter">[search for examples]</a>

***
<a name="init"></a>
# init
init( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a> ticks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

sets the ticks and DatumFormatter before drawing.

### Parameters:
ticks - a TickVDescriptor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=init&unscoped_q=init">[search for examples]</a>

***
<a name="labelMajorTick"></a>
# labelMajorTick
labelMajorTick( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> g, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> tickNumber, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/Line2D.html">java.awt.geom.Line2D</a> tickLine ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a>



### Parameters:
g - a Graphics
<br>tickNumber - a int
<br>tickLine - a Line2D

### Returns:
java.awt.Rectangle


<a href="https://github.com/autoplot/dev/search?q=labelMajorTick&unscoped_q=labelMajorTick">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="setFormatter"></a>
# setFormatter
setFormatter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a> df ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

override the formatter in the TickVDescriptor.

### Parameters:
df - the formatter to use

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFormatter&unscoped_q=setFormatter">[search for examples]</a>

