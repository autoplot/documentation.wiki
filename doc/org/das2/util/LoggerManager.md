# org.das2.util.LoggerManagerCentral place that keeps track of loggers.  Note that both org.das.datum 
 and org.das2.datum have this same class, which is there to avoid coupling between the 
 packages.
LoggerManager( )


***
<a name="addHandlerToAll"></a>
# addHandlerToAll
addHandlerToAll( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Handler.html">java.util.logging.Handler</a> handler ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Add the handler to all loggers created by this manager, and all
 future.  Only call this once!  I would think that adding a handler to 
 the root would essentially add the handler to all loggers, but it doesn't 
 seem to.

### Parameters:
handler - e.g. GraphicalLogHandler

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addHandlerToAll&unscoped_q=addHandlerToAll">[search for examples]</a>

***
<a name="clearTimer"></a>
# clearTimer
clearTimer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

explicitly remove this timer.

### Returns:
void (returns nothing)

### See Also:
<a href='#resetTimer'>resetTimer()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=clearTimer&unscoped_q=clearTimer">[search for examples]</a>

***
<a name="getLogger"></a>
# getLogger
getLogger( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a>

return the requested logger, but add it to the list of known loggers.

### Parameters:
id - the name

### Returns:
the Logger

<a href="https://github.com/autoplot/dev/search?q=getLogger&unscoped_q=getLogger">[search for examples]</a>

***
<a name="getLoggers"></a>
# getLoggers
getLoggers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Set.html">java.util.Set</a>

return the list of known loggers.

### Returns:
the list of known loggers.

<a href="https://github.com/autoplot/dev/search?q=getLoggers&unscoped_q=getLoggers">[search for examples]</a>

***
<a name="isEnableTimers"></a>
# isEnableTimers
isEnableTimers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return enableTimers property.

### Returns:
enableTimers property.

<a href="https://github.com/autoplot/dev/search?q=isEnableTimers&unscoped_q=isEnableTimers">[search for examples]</a>

***
<a name="isUseTimeTaggingLoggers"></a>
# isUseTimeTaggingLoggers
isUseTimeTaggingLoggers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

are we keeping track of log message times, so we can sort loggers by 
 how recently messages were posted?

### Returns:
true if we are keeping track of log message times.

<a href="https://github.com/autoplot/dev/search?q=isUseTimeTaggingLoggers&unscoped_q=isUseTimeTaggingLoggers">[search for examples]</a>

***
<a name="logExitGuiEvent"></a>
# logExitGuiEvent
logExitGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

call this at the end of the GUI event to measure time to respond.

### Parameters:
e - the focus event.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=logExitGuiEvent&unscoped_q=logExitGuiEvent">[search for examples]</a>

logExitGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ChangeEvent.html">javax.swing.event.ChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
logExitGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ItemEvent.html">java.awt.event.ItemEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
logExitGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/FocusEvent.html">java.awt.event.FocusEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="logGuiEvent"></a>
# logGuiEvent
logGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

provide easy way to log all GUI events.

### Parameters:
e - a ActionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=logGuiEvent&unscoped_q=logGuiEvent">[search for examples]</a>

logGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ChangeEvent.html">javax.swing.event.ChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
logGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ItemEvent.html">java.awt.event.ItemEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
logGuiEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/FocusEvent.html">java.awt.event.FocusEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="logPropertyChangeEvent"></a>
# logPropertyChangeEvent
logPropertyChangeEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeEvent.html">java.beans.PropertyChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

log property change events.  (I realized I spend a lot of time debugging walking 
 through the property change fire event code, and I should just add a 
 log message to all propertyChange codes.)

### Parameters:
e - a PropertyChangeEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=logPropertyChangeEvent&unscoped_q=logPropertyChangeEvent">[search for examples]</a>

logPropertyChangeEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeEvent.html">java.beans.PropertyChangeEvent</a> e, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> source ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="markTime"></a>
# markTime
markTime(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

mark the time using the thread name.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=markTime&unscoped_q=markTime">[search for examples]</a>

markTime( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="readConfiguration"></a>
# readConfiguration
readConfiguration(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

A slightly more transparent logging configuration would provide feedback
 about what configuration file it's loading.  This will echo
 when the configuration file would be.
 
 The idea is when you are completely frustrated with not getting the logger
 to behave, you can add:
 org.das2.util.LoggerManager.readConfiguration() 
 to your code.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=readConfiguration&unscoped_q=readConfiguration">[search for examples]</a>

readConfiguration( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> configfile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="resetTimer"></a>
# resetTimer
resetTimer(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the timer.  The lifecycle is like so:<ul>
 <li>LoggerManager.setTimerLogfile("/tmp/mylogfile.txt") 
 <li>LoggerManager.resetTimer("big task");
 <li>LoggerManager.markTime("done loading");
 <li>LoggerManager.markTime("calculated data");
 <li>LoggerManager.clearTimer();  
 </ul>
 Note the timers are stored with weak references to the threads, so 
 clearTimer needn't be called.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetTimer&unscoped_q=resetTimer">[search for examples]</a>

resetTimer( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> task ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setEnableTimers"></a>
# setEnableTimers
setEnableTimers( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> enableTimers ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

if enableTimers is true, then resetTimer and markTime have 
 an effect.  Each thread can have a timer to measure the execution 
 time for a process.

### Parameters:
enableTimers - true to enable timers

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEnableTimers&unscoped_q=setEnableTimers">[search for examples]</a>

***
<a name="setTimerLogfile"></a>
# setTimerLogfile
setTimerLogfile( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

channel the logging information to here, setEnableTimers(false) to close.

### Parameters:
f - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTimerLogfile&unscoped_q=setTimerLogfile">[search for examples]</a>

***
<a name="setUseTimeTaggingLoggers"></a>
# setUseTimeTaggingLoggers
setUseTimeTaggingLoggers( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
t - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUseTimeTaggingLoggers&unscoped_q=setUseTimeTaggingLoggers">[search for examples]</a>

