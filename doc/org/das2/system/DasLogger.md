# org.das2.system.DasLogger
DasLogger( )


***
<a name="DISABLE_RELOAD"></a>
# DISABLE_RELOAD



***
<a name="APPLICATION_LOG"></a>
# APPLICATION_LOG

messages having to do with the application-specific Das 2 Application

***
<a name="SYSTEM_LOG"></a>
# SYSTEM_LOG

system messages such as RequestProcessor activity

***
<a name="GUI_LOG"></a>
# GUI_LOG

events, gestures, user feedback

***
<a name="GRAPHICS_LOG"></a>
# GRAPHICS_LOG

renders, drawing

***
<a name="RENDERER_LOG"></a>
# RENDERER_LOG

renderer's logger

***
<a name="DATA_OPERATIONS_LOG"></a>
# DATA_OPERATIONS_LOG

rebinning  and dataset operators

***
<a name="DATA_TRANSFER_LOG"></a>
# DATA_TRANSFER_LOG

internet transactions, file I/O

***
<a name="FILESYSTEM_LOG"></a>
# FILESYSTEM_LOG

virtual file system activities

***
<a name="DASML_LOG"></a>
# DASML_LOG

das2 application description files

***
<a name="addHandlerToAll"></a>
# addHandlerToAll
addHandlerToAll( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Handler.html">java.util.logging.Handler</a> h ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
h - a Handler

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addHandlerToAll&unscoped_q=addHandlerToAll">[search for examples]</a>

***
<a name="getDebugLogger"></a>
# getDebugLogger
getDebugLogger(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a>

logger for messages to developers

### Returns:
java.util.logging.Logger


<a href="https://github.com/autoplot/dev/search?q=getDebugLogger&unscoped_q=getDebugLogger">[search for examples]</a>

***
<a name="getLogger"></a>
# getLogger
getLogger(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a>

logger for messages to end users

### Returns:
java.util.logging.Logger


<a href="https://github.com/autoplot/dev/search?q=getLogger&unscoped_q=getLogger">[search for examples]</a>

getLogger( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/system/LoggerId.html">org.das2.system.LoggerId</a> loggerId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a><br>
getLogger( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/system/LoggerId.html">org.das2.system.LoggerId</a> loggerId, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> identifier ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a><br>
***
<a name="printStatus"></a>
# printStatus
printStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=printStatus&unscoped_q=printStatus">[search for examples]</a>

***
<a name="reload"></a>
# reload
reload(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reload&unscoped_q=reload">[search for examples]</a>

***
<a name="removeAllHandlers"></a>
# removeAllHandlers
removeAllHandlers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeAllHandlers&unscoped_q=removeAllHandlers">[search for examples]</a>

***
<a name="setUpHandler"></a>
# setUpHandler
setUpHandler( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the one handler to all...

### Parameters:
name - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUpHandler&unscoped_q=setUpHandler">[search for examples]</a>

