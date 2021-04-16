# org.das2.components.DasTimeRangeSelector
DasTimeRangeSelector( )
Creates a new instance of DasTimeRangeSelector

DasTimeRangeSelector( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> startTime, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> endTime )


DasTimeRangeSelector( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range )


***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Adds a PropertyChangeListener to the listener list.

### Parameters:
l - The listener to add.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="addTimeRangeSelectionListener"></a>
# addTimeRangeSelectionListener
addTimeRangeSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/TimeRangeSelectionListener.html">org.das2.event.TimeRangeSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Registers TimeRangeSelectionListener to receive events.

### Parameters:
listener - The listener to register.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addTimeRangeSelectionListener&unscoped_q=addTimeRangeSelectionListener">[search for examples]</a>

***
<a name="enableFavorites"></a>
# enableFavorites
enableFavorites( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> group ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

adds a droplist of recently entered times.  This should be a spacecraft string, or null.

### Parameters:
group - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=enableFavorites&unscoped_q=enableFavorites">[search for examples]</a>

***
<a name="getEndTime"></a>
# getEndTime
getEndTime(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getEndTime&unscoped_q=getEndTime">[search for examples]</a>

***
<a name="getMaximumSize"></a>
# getMaximumSize
getMaximumSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>



### Returns:
java.awt.Dimension


<a href="https://github.com/autoplot/dev/search?q=getMaximumSize&unscoped_q=getMaximumSize">[search for examples]</a>

***
<a name="getMinimumSize"></a>
# getMinimumSize
getMinimumSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dimension.html">java.awt.Dimension</a>



### Returns:
java.awt.Dimension


<a href="https://github.com/autoplot/dev/search?q=getMinimumSize&unscoped_q=getMinimumSize">[search for examples]</a>

***
<a name="getRange"></a>
# getRange
getRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getRange&unscoped_q=getRange">[search for examples]</a>

***
<a name="getStartTime"></a>
# getStartTime
getStartTime(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getStartTime&unscoped_q=getStartTime">[search for examples]</a>

***
<a name="isWithin"></a>
# isWithin
isWithin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> s1, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> s2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
s1 - a Datum
<br>s2 - a Datum

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isWithin&unscoped_q=isWithin">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes a PropertyChangeListener from the listener list.

### Parameters:
l - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="removeTimeRangeSelectionListener"></a>
# removeTimeRangeSelectionListener
removeTimeRangeSelectionListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/TimeRangeSelectionListener.html">org.das2.event.TimeRangeSelectionListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes TimeRangeSelectionListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeTimeRangeSelectionListener&unscoped_q=removeTimeRangeSelectionListener">[search for examples]</a>

***
<a name="setEndTime"></a>
# setEndTime
setEndTime( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> s2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s2 - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEndTime&unscoped_q=setEndTime">[search for examples]</a>

***
<a name="setRange"></a>
# setRange
setRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
range - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRange&unscoped_q=setRange">[search for examples]</a>

***
<a name="setStartTime"></a>
# setStartTime
setStartTime( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> s1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s1 - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStartTime&unscoped_q=setStartTime">[search for examples]</a>

***
<a name="timeRangeSelected"></a>
# timeRangeSelected
timeRangeSelected( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/TimeRangeSelectionEvent.html">org.das2.event.TimeRangeSelectionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a TimeRangeSelectionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=timeRangeSelected&unscoped_q=timeRangeSelected">[search for examples]</a>

