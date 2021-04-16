# org.das2.components.BatchMasterBatchMaster is a object that runs through a batch file, controlling a time axis to produce a series of images.
BatchMaster( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas )
Creates a new instance of BatchMaster

***
<a name="timer"></a>
# timer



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
<a name="createPngs"></a>
# createPngs
createPngs( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasCanvas.html">org.das2.graph.DasCanvas</a> canvas, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> specFile, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pngFilenameTemplate ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/BatchMaster.html">org.das2.components.BatchMaster</a>

create the pngwalk using the class.

### Parameters:
canvas - the source for images
<br>specFile - flat text file containing one parsable time range per line. (For example, "1990-01-01T00:00 1990-01-02T00:00" or "1990-01-01")
<br>pngFilenameTemplate - (For example, "BEGIN_END.png")

### Returns:
BatchMaster object.

<a href="https://github.com/autoplot/dev/search?q=createPngs&unscoped_q=createPngs">[search for examples]</a>

***
<a name="createPngsTaskOutputDescriptor"></a>
# createPngsTaskOutputDescriptor
createPngsTaskOutputDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pngFilenameTemplate ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/BatchMaster/TaskOutputDescriptor.html">org.das2.components.BatchMaster.TaskOutputDescriptor</a>



### Parameters:
pngFilenameTemplate - BEGIN,END,RANGE substituted to form name

### Returns:
TaskOutputDescriptor describing the task.

<a href="https://github.com/autoplot/dev/search?q=createPngsTaskOutputDescriptor&unscoped_q=createPngsTaskOutputDescriptor">[search for examples]</a>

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

***
<a name="start"></a>
# start
start(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Starts the batch process.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=start&unscoped_q=start">[search for examples]</a>

