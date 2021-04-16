# org.das2.event.HorizontalDragRangeSelectorMouseModuleWith the HorizontalDragRangeRenderer and VerticalSpectrogramAverager,
 this shows the average over an interval.
HorizontalDragRangeSelectorMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetConsumer.html">org.das2.dataset.DataSetConsumer</a> dataSetConsumer, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> axis )


***
<a name="addDataRangeSelectionListener"></a>
# addDataRangeSelectionListener
addDataRangeSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataRangeSelectionListener.html">org.das2.event.DataRangeSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Registers DataRangeSelectionListener to receive events.

### Parameters:
listener - The listener to register.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDataRangeSelectionListener&unscoped_q=addDataRangeSelectionListener">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/HorizontalDragRangeSelectorMouseModule.html">org.das2.event.HorizontalDragRangeSelectorMouseModule</a>



### Parameters:
parent - a DasPlot

### Returns:
org.das2.event.HorizontalDragRangeSelectorMouseModule


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="getDataRangeSelectionListener"></a>
# getDataRangeSelectionListener
getDataRangeSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataRangeSelectionListener.html">org.das2.event.DataRangeSelectionListener</a>

allow a peek at the listener.

### Parameters:
index - a int

### Returns:
the listener at the index.

<a href="https://github.com/autoplot/dev/search?q=getDataRangeSelectionListener&unscoped_q=getDataRangeSelectionListener">[search for examples]</a>

***
<a name="getDataRangeSelectionListenerCount"></a>
# getDataRangeSelectionListenerCount
getDataRangeSelectionListenerCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

allow a peek at the listeners.

### Returns:
the number of listeners.

<a href="https://github.com/autoplot/dev/search?q=getDataRangeSelectionListenerCount&unscoped_q=getDataRangeSelectionListenerCount">[search for examples]</a>

***
<a name="mouseRangeSelected"></a>
# mouseRangeSelected
mouseRangeSelected( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/MouseDragEvent.html">org.das2.event.MouseDragEvent</a> e0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e0 - a MouseDragEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseRangeSelected&unscoped_q=mouseRangeSelected">[search for examples]</a>

***
<a name="removeDataRangeSelectionListener"></a>
# removeDataRangeSelectionListener
removeDataRangeSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataRangeSelectionListener.html">org.das2.event.DataRangeSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes DataRangeSelectionListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeDataRangeSelectionListener&unscoped_q=removeDataRangeSelectionListener">[search for examples]</a>

