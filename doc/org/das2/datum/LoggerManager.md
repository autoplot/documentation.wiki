# org.das2.datum.LoggerManagerCentral place that keeps track of loggers.  Note that both org.das2.util 
 and org.das2.datum have this same class, which is there to avoid coupling between the 
 packages.
LoggerManager( )


***
<a name="getLogger"></a>
# getLogger
getLogger( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a>

return the requested logger, but add it to the list of known loggers.

### Parameters:
id - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/logging/Logger.html">java.util.logging.Logger</a>


<a href="https://github.com/autoplot/dev/search?q=getLogger&unscoped_q=getLogger">[search for examples]</a>

***
<a name="getLoggers"></a>
# getLoggers
getLoggers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Set.html">java.util.Set</a>

return the list of known loggers.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Set.html">java.util.Set</a>


<a href="https://github.com/autoplot/dev/search?q=getLoggers&unscoped_q=getLoggers">[search for examples]</a>

