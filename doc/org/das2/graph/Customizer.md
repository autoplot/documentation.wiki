# org.das2.graph.CustomizerInterface to allow customizations to plots to be injected at the end of the DasPlot constructor.
 The caller needs to be very cautious using this, especially when calling any non-final methods.
***
<a name="customize"></a>
# customize
customize( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Perform any action(s) to change the default behavior of a newly constructed plot.

### Parameters:
plot - the plot being customized

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=customize&unscoped_q=customize">[search for examples]</a>

