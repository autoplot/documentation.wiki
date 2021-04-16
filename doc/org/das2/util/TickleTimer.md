# org.das2.util.TickleTimerTickleTimer is a timer that fires once it's been left alone for 
 a while.  The idea is the keyboard can be pecked away and 
 the change event will not be fired until the keyboard is idle.
 
 This is a copy of the TickleTimer used in Autoplot.

 java.util.Timer performs very similar functionality.
TickleTimer( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> delay, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener )


***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="getMessages"></a>
# getMessages
getMessages(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getMessages&unscoped_q=getMessages">[search for examples]</a>

***
<a name="isRunning"></a>
# isRunning
isRunning(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isRunning&unscoped_q=isRunning">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="setRunning"></a>
# setRunning
setRunning( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> running ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
running - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRunning&unscoped_q=setRunning">[search for examples]</a>

***
<a name="tickle"></a>
# tickle
tickle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=tickle&unscoped_q=tickle">[search for examples]</a>

tickle( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
