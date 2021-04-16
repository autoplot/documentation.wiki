# org.autoplot.scriptconsole.GuiExceptionHandlerThis is the original das2 Exception handler dialog, but modified to
 support submitting an error report to a server.

 The server is hard-coded to be https://jfaden.net/RTEReceiver/LargeUpload.jsp,
 TODO: add runtime property to set this.  This client will submit a file containing the
 report to the server.  The filename is a client-side calculated hash of the stack trace
 and timestamp.  The server is expecting a multi-part post, containing:
   "secret"="secret"
   "todo"="upload"
   "uploadfile"= the file to upload.
 TODO: refactor the error reporting stuff because it should be useful for headless
 applications as well.
GuiExceptionHandler( )


***
<a name="USER_ID"></a>
# USER_ID



***
<a name="EMAIL"></a>
# EMAIL



***
<a name="FOCUS_URI"></a>
# FOCUS_URI



***
<a name="PENDING_FOCUS_URI"></a>
# PENDING_FOCUS_URI



***
<a name="APP_COUNT"></a>
# APP_COUNT



***
<a name="INCLDOM"></a>
# INCLDOM



***
<a name="INCLSCREEN"></a>
# INCLSCREEN



***
<a name="APP_MODEL"></a>
# APP_MODEL



***
<a name="UNDO_REDO_SUPPORT"></a>
# UNDO_REDO_SUPPORT



***
<a name="THROWABLE"></a>
# THROWABLE



***
<a name="BUILD_INFO"></a>
# BUILD_INFO



***
<a name="LOG_RECORDS"></a>
# LOG_RECORDS



***
<a name="formatReport"></a>
# formatReport
formatReport( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> uncaught, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> userComments ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

data is a map containing the keys:<ul>
 <li>THROWABLE, the throwable
 <li>BUILD_INFO, string array of human-readable build information
 <li>LOG_RECORDS, list of log records.
 <li>USER_ID, user id.
 <li>EMAIL, email.
 <li>FOCUS_URI the current focus uri.
 <li>PENDING_FOCUS_URI the pending focus uri 
 <li>APP_COUNT the number of instances running.
 <li>INCLSCREEN Boolean.TRUE if the user should include a screen shot.
 <li>APP_MODEL the application object.
 </ul>

### Parameters:
data - map of data
<br>uncaught - true if the exception was uncaught
<br>userComments - additional comments from the user.

### Returns:
the formatted report.

<a href="https://github.com/autoplot/dev/search?q=formatReport&unscoped_q=formatReport">[search for examples]</a>

***
<a name="handle"></a>
# handle
handle( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
t - a Throwable

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=handle&unscoped_q=handle">[search for examples]</a>

***
<a name="handleUncaught"></a>
# handleUncaught
handleUncaught( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
t - a Throwable

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=handleUncaught&unscoped_q=handleUncaught">[search for examples]</a>

***
<a name="hashCode"></a>
# hashCode
hashCode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StackTraceElement.html">java.lang.StackTraceElement</a> ee ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

create a hashCode identifying the stack trace location.

### Parameters:
ee - the stack trace.

### Returns:
the hash

<a href="https://github.com/autoplot/dev/search?q=hashCode&unscoped_q=hashCode">[search for examples]</a>

hashCode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="safe"></a>
# safe
safe( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
s - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=safe&unscoped_q=safe">[search for examples]</a>

***
<a name="setApplicationModel"></a>
# setApplicationModel
setApplicationModel( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> appModel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
appModel - a ApplicationModel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setApplicationModel&unscoped_q=setApplicationModel">[search for examples]</a>

***
<a name="setFocusURI"></a>
# setFocusURI
setFocusURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
uri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFocusURI&unscoped_q=setFocusURI">[search for examples]</a>

***
<a name="setLogConsole"></a>
# setLogConsole
setLogConsole( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/scriptconsole/LogConsole.html">org.autoplot.scriptconsole.LogConsole</a> lc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
lc - a LogConsole

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLogConsole&unscoped_q=setLogConsole">[search for examples]</a>

***
<a name="setScriptPanel"></a>
# setScriptPanel
setScriptPanel( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/scriptconsole/JythonScriptPanel.html">org.autoplot.scriptconsole.JythonScriptPanel</a> scriptPanel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

indicate the script panel where errors can be shown.

### Parameters:
scriptPanel - a JythonScriptPanel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScriptPanel&unscoped_q=setScriptPanel">[search for examples]</a>

***
<a name="setUndoRedoSupport"></a>
# setUndoRedoSupport
setUndoRedoSupport( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/state/UndoRedoSupport.html">org.autoplot.state.UndoRedoSupport</a> undoRedoSupport ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
undoRedoSupport - a UndoRedoSupport

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUndoRedoSupport&unscoped_q=setUndoRedoSupport">[search for examples]</a>

***
<a name="submitFeedback"></a>
# submitFeedback
submitFeedback( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
t - a Throwable

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=submitFeedback&unscoped_q=submitFeedback">[search for examples]</a>

***
<a name="submitRuntimeException"></a>
# submitRuntimeException
submitRuntimeException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> t, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> uncaught ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
t - a Throwable
<br>uncaught - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=submitRuntimeException&unscoped_q=submitRuntimeException">[search for examples]</a>

