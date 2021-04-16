# org.das2.util.DasProgressMonitorInputStream
DasProgressMonitorInputStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor )
Creates a new instance of DasProgressMonitorInputStream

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
<a name="addRunWhenClosedRunnable"></a>
# addRunWhenClosedRunnable
addRunWhenClosedRunnable( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Runnable.html">java.lang.Runnable</a> run ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

should an action be needed when the transaction is complete, for example
 closing a network connection, this can be used.

### Parameters:
run - a Runnable

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addRunWhenClosedRunnable&unscoped_q=addRunWhenClosedRunnable">[search for examples]</a>

***
<a name="close"></a>
# close
close(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

close resources needed and set the monitor finished flag.  If
 and runWhenClosedRunnables have been added, call them.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=close&unscoped_q=close">[search for examples]</a>

***
<a name="getStreamLength"></a>
# getStreamLength
getStreamLength(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>

the length of the stream in bytes.  Note often the length is not known,
 and it is by default 1000000.

### Returns:
length of the stream in bytes, or 10000000.

<a href="https://github.com/autoplot/dev/search?q=getStreamLength&unscoped_q=getStreamLength">[search for examples]</a>

***
<a name="read"></a>
# read
read(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=read&unscoped_q=read">[search for examples]</a>

read( <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
read( <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> b, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> off, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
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
<a name="setEnableProgressPosition"></a>
# setEnableProgressPosition
setEnableProgressPosition( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

disable/enable setting of progress position, true by default.  Transfer 
 rate will still be reported. This is introduced in case another agent 
 (the das2Stream reader, in particular) can set the progress position 
 more accurately.

### Parameters:
value - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setEnableProgressPosition&unscoped_q=setEnableProgressPosition">[search for examples]</a>

***
<a name="setStreamLength"></a>
# setStreamLength
setStreamLength( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> streamLength ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the length of the stream in bytes.

### Parameters:
streamLength - the length of the stream in bytes.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStreamLength&unscoped_q=setStreamLength">[search for examples]</a>

