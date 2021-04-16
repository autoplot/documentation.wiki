# org.autoplot.datasource.TimeRangeToolEventsListThe EventsList tool makes it easy to browse around a list of events.  It
 takes a URI for a dataset which can be represented as an events list, 
 and fires off timeRangeSelection events when an event is selected.
TimeRangeToolEventsList( )
Creates new form TimeRangeToolEventsList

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
<a name="getDataSetSelector"></a>
# getDataSetSelector
getDataSetSelector(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a>

return the dataSetSelector, so that for example a button for bookmarks 
 can be added by clients that know about bookmarks.

### Returns:
the DataSetSelector component.

<a href="https://github.com/autoplot/dev/search?q=getDataSetSelector&unscoped_q=getDataSetSelector">[search for examples]</a>

***
<a name="makeCanonical"></a>
# makeCanonical
makeCanonical( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

make canonical rank 2 bundle dataset of min,max,color,text

### Parameters:
vds - a QDataSet

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=makeCanonical&unscoped_q=makeCanonical">[search for examples]</a>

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

