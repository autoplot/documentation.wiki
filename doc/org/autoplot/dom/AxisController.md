# org.autoplot.dom.AxisController
AxisController( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Plot.html">org.autoplot.dom.Plot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Axis.html">org.autoplot.dom.Axis</a> axis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> dasAxis )


***
<a name="bindTo"></a>
# bindTo
bindTo(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=bindTo&unscoped_q=bindTo">[search for examples]</a>

***
<a name="getDasAxis"></a>
# getDasAxis
getDasAxis(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a>



### Returns:
org.das2.graph.DasAxis


<a href="https://github.com/autoplot/dev/search?q=getDasAxis&unscoped_q=getDasAxis">[search for examples]</a>

***
<a name="removeBindings"></a>
# removeBindings
removeBindings(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeBindings&unscoped_q=removeBindings">[search for examples]</a>

***
<a name="removeReferences"></a>
# removeReferences
removeReferences(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove any references this object has before as it is deleted.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeReferences&unscoped_q=removeReferences">[search for examples]</a>

***
<a name="resetAxisRange"></a>
# resetAxisRange
resetAxisRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> newRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the axis range, without the units check.

### Parameters:
newRange - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetAxisRange&unscoped_q=resetAxisRange">[search for examples]</a>

***
<a name="resetAxisUnits"></a>
# resetAxisUnits
resetAxisUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> nu ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the axis units to a new unit which is convertible.

### Parameters:
nu - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetAxisUnits&unscoped_q=resetAxisUnits">[search for examples]</a>

***
<a name="setLabelAutomatically"></a>
# setLabelAutomatically
setLabelAutomatically( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the label, leaving its autoLabel property true.

### Parameters:
label - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLabelAutomatically&unscoped_q=setLabelAutomatically">[search for examples]</a>

***
<a name="setRangeAutomatically"></a>
# setRangeAutomatically
setRangeAutomatically( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> log ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the range without affecting the auto state.

### Parameters:
range - the new range
<br>log - true if the axis should be log.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRangeAutomatically&unscoped_q=setRangeAutomatically">[search for examples]</a>

***
<a name="valueIsAdjusting"></a>
# valueIsAdjusting
valueIsAdjusting(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if the Axis is adjusting, or the DasAxis which implements.

### Returns:
true if the Axis is adjusting, or the DasAxis which implements.

<a href="https://github.com/autoplot/dev/search?q=valueIsAdjusting&unscoped_q=valueIsAdjusting">[search for examples]</a>

