# org.autoplot.EventsListToolUtil
EventsListToolUtil( )


***
<a name="deflts"></a>
# deflts
deflts( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a> sel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sel - a DataSetSelector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=deflts&unscoped_q=deflts">[search for examples]</a>

***
<a name="getEventsList"></a>
# getEventsList
getEventsList( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/TimeRangeToolEventsList.html">org.autoplot.datasource.TimeRangeToolEventsList</a>

find the GUI for this application, creating one if necessary.

### Parameters:
t - the app.

### Returns:
the single TimeRangeToolEventsList for the app.

<a href="https://github.com/autoplot/dev/search?q=getEventsList&unscoped_q=getEventsList">[search for examples]</a>

***
<a name="setEventsListURI"></a>
# setEventsListURI
setEventsListURI( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> t, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the location of the events list we should use.  <code>show(t)</code> 
 should be called to show the GUI.

### Parameters:
t - the app
<br>uri - the location of the events list.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEventsListURI&unscoped_q=setEventsListURI">[search for examples]</a>

***
<a name="show"></a>
# show
show( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this must be called on the event thread.

### Parameters:
t - a AutoplotUI

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=show&unscoped_q=show">[search for examples]</a>

