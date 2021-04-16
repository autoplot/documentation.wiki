# org.das2.event.HorizontalSlicerMouseModuleSlices spectrogram horizontally, e.g. showing one channel vs time.
HorizontalSlicerMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSetConsumer.html">org.das2.dataset.TableDataSetConsumer</a> dataSetConsumer, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xaxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yaxis )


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
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/HorizontalSlicerMouseModule.html">org.das2.event.HorizontalSlicerMouseModule</a>



### Parameters:
parent - a DasPlot

### Returns:
org.das2.event.HorizontalSlicerMouseModule


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/Renderer.html">org.das2.graph.Renderer</a> renderer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/HorizontalSlicerMouseModule.html">org.das2.event.HorizontalSlicerMouseModule</a><br>
***
<a name="getSlicer"></a>
# getSlicer
getSlicer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/HorizontalSpectrogramSlicer.html">org.das2.components.HorizontalSpectrogramSlicer</a>

return the slicer listening to the slices.  This returns the 
 first one found.

### Returns:
the slicer

<a href="https://github.com/autoplot/dev/search?q=getSlicer&unscoped_q=getSlicer">[search for examples]</a>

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
<a name="removeDataPointSelectionListener"></a>
# removeDataPointSelectionListener
removeDataPointSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataPointSelectionListener.html">org.das2.event.DataPointSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes DataPointSelectionListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeDataPointSelectionListener&unscoped_q=removeDataPointSelectionListener">[search for examples]</a>

