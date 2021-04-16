# org.das2.util.monitor.SubTaskMonitorcreates a ProgressMonitor that maps its progress to a parent's progress.
 For example, if a process takes a progress monitor, but is implemented in
 two steps that each take a progress monitor, then two subtask monitors can
 be created to monitor each step, and the client who passed in the monitor 
 will see the whole deal as one process.

 Note we would often abuse monitors, handing them off to several processes
 that would each take the monitor through its lifecycle.  Now we require the
 lifecycle be performed once, so that machines can use the monitors to monitor
 processes.  In this case, SubTaskMonitors should be used, and getSubtaskMonitor
 was added.  Note too that this class should not be called directly, because
 getSubtaskMonitor allows the source class to return a monitor of its own design.
***
<a name="canBeCancelled"></a>
# canBeCancelled
canBeCancelled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canBeCancelled&unscoped_q=canBeCancelled">[search for examples]</a>

***
<a name="cancel"></a>
# cancel
cancel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cancel&unscoped_q=cancel">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> max ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/monitor/SubTaskMonitor.html">org.das2.util.monitor.SubTaskMonitor</a>

create the subtask monitor.

### Parameters:
parent - parent monitor
<br>min - minium
<br>max - maximum

### Returns:
SubTaskMonitor

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> cancelChecked ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/monitor/SubTaskMonitor.html">org.das2.util.monitor.SubTaskMonitor</a><br>
create( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> cancelChecked ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/monitor/SubTaskMonitor.html">org.das2.util.monitor.SubTaskMonitor</a><br>
***
<a name="finished"></a>
# finished
finished(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=finished&unscoped_q=finished">[search for examples]</a>

***
<a name="getLabel"></a>
# getLabel
getLabel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLabel&unscoped_q=getLabel">[search for examples]</a>

***
<a name="getSubtaskMonitor"></a>
# getSubtaskMonitor
getSubtaskMonitor( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a>



### Parameters:
start - a int
<br>end - a int
<br>label - a String

### Returns:
org.das2.util.monitor.ProgressMonitor


<a href="https://github.com/autoplot/dev/search?q=getSubtaskMonitor&unscoped_q=getSubtaskMonitor">[search for examples]</a>

getSubtaskMonitor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a><br>
***
<a name="getTaskProgress"></a>
# getTaskProgress
getTaskProgress(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=getTaskProgress&unscoped_q=getTaskProgress">[search for examples]</a>

***
<a name="getTaskSize"></a>
# getTaskSize
getTaskSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=getTaskSize&unscoped_q=getTaskSize">[search for examples]</a>

***
<a name="isCancelled"></a>
# isCancelled
isCancelled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCancelled&unscoped_q=isCancelled">[search for examples]</a>

***
<a name="isFinished"></a>
# isFinished
isFinished(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFinished&unscoped_q=isFinished">[search for examples]</a>

***
<a name="isStarted"></a>
# isStarted
isStarted(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isStarted&unscoped_q=isStarted">[search for examples]</a>

***
<a name="setAdditionalInfo"></a>
# setAdditionalInfo
setAdditionalInfo( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAdditionalInfo&unscoped_q=setAdditionalInfo">[search for examples]</a>

***
<a name="setLabel"></a>
# setLabel
setLabel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
label - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLabel&unscoped_q=setLabel">[search for examples]</a>

***
<a name="setProgressMessage"></a>
# setProgressMessage
setProgressMessage( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

these messages are lost, unless doEchoToParent is set.

### Parameters:
message - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setProgressMessage&unscoped_q=setProgressMessage">[search for examples]</a>

***
<a name="setTaskProgress"></a>
# setTaskProgress
setTaskProgress( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> position ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
position - a long

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTaskProgress&unscoped_q=setTaskProgress">[search for examples]</a>

***
<a name="setTaskSize"></a>
# setTaskSize
setTaskSize( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> taskSize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
taskSize - a long

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTaskSize&unscoped_q=setTaskSize">[search for examples]</a>

***
<a name="started"></a>
# started
started(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=started&unscoped_q=started">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

