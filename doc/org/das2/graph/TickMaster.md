# org.das2.graph.TickMasterClass for managing ticks.  When a set of plots shares a common column and
 axis setting, they should all use the same ticks.  The other problem this
 should fix is when a stack of plots all have heights within a couple of pixels
 of one another, we should try to use the same ticks for them.

 DasAxis clients should offer their ticks to this master, which will decide
 which set of ticks to use.
TickMaster( )


***
<a name="getInstance"></a>
# getInstance
getInstance(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickMaster.html">org.das2.graph.TickMaster</a>



### Returns:
org.das2.graph.TickMaster


<a href="https://github.com/autoplot/dev/search?q=getInstance&unscoped_q=getInstance">[search for examples]</a>

***
<a name="offerTickV"></a>
# offerTickV
offerTickV( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> h, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a> ticks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

offer a set of ticks.  This can be called from off or on the event thread,
 but a new thread is started so the task is performed off the event thread.

### Parameters:
h - the axis
<br>ticks - null or the new ticks.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=offerTickV&unscoped_q=offerTickV">[search for examples]</a>

***
<a name="register"></a>
# register
register( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
h - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=register&unscoped_q=register">[search for examples]</a>

***
<a name="requestTickV"></a>
# requestTickV
requestTickV( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>

kludgy solution to problems where an axis didn't get the update from
 its parent.  This is only called as a last-ditch measure.

### Parameters:
h - a DasAxis

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=requestTickV&unscoped_q=requestTickV">[search for examples]</a>

