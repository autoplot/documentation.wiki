# org.autoplot.AppManagerCount the number of open applications and call exit when there are zero.
AppManager( )


***
<a name="addApplication"></a>
# addApplication
addApplication( Object app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
app - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addApplication&unscoped_q=addApplication">[search for examples]</a>

***
<a name="addCloseCallback"></a>
# addCloseCallback
addCloseCallback( Object app, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AppManager/CloseCallback.html">org.autoplot.AppManager.CloseCallback</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a close callback which can prevent a close.  The callback
 can open a dialog requesting that the user save a file, for example.

### Parameters:
app - to associate the callback.
<br>id - a String
<br>c - a AppManager.CloseCallback

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addCloseCallback&unscoped_q=addCloseCallback">[search for examples]</a>

***
<a name="closeApplication"></a>
# closeApplication
closeApplication( Object app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
app - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=closeApplication&unscoped_q=closeApplication">[search for examples]</a>

***
<a name="getApplication"></a>
# getApplication
getApplication( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; Object



### Parameters:
i - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getApplication&unscoped_q=getApplication">[search for examples]</a>

***
<a name="getApplicationCount"></a>
# getApplicationCount
getApplicationCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of running applications this AppManager is managing.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getApplicationCount&unscoped_q=getApplicationCount">[search for examples]</a>

***
<a name="getInstance"></a>
# getInstance
getInstance(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AppManager.html">org.autoplot.AppManager</a>



### Returns:
org.autoplot.AppManager


<a href="https://github.com/autoplot/dev/search?q=getInstance&unscoped_q=getInstance">[search for examples]</a>

***
<a name="getWindowListener"></a>
# getWindowListener
getWindowListener( Object app, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a> closeAction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/WindowListener.html">java.awt.event.WindowListener</a>



### Parameters:
app - a Object
<br>closeAction - a Action

### Returns:
java.awt.event.WindowListener


<a href="https://github.com/autoplot/dev/search?q=getWindowListener&unscoped_q=getWindowListener">[search for examples]</a>

getWindowListener( Object app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/WindowListener.html">java.awt.event.WindowListener</a><br>
***
<a name="isRunningApplication"></a>
# isRunningApplication
isRunningApplication( Object app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the application is registered.  This was introduced
 so that ScriptContext could check that it hasn't been closed.  (This 
 listens to window closing events.)

### Parameters:
app - a Object

### Returns:
true if the app is still registered.

<a href="https://github.com/autoplot/dev/search?q=isRunningApplication&unscoped_q=isRunningApplication">[search for examples]</a>

***
<a name="quit"></a>
# quit
quit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=quit&unscoped_q=quit">[search for examples]</a>

quit( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> status ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="requestClose"></a>
# requestClose
requestClose( Object app ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if close can be called, exiting the program.  If the callback throws an exception, then a warning is displayed.  I expect
 this will often occur in scripts.

### Parameters:
app - the app that is closing.

### Returns:
true if the callback okays the close.

<a href="https://github.com/autoplot/dev/search?q=requestClose&unscoped_q=requestClose">[search for examples]</a>

***
<a name="requestQuit"></a>
# requestQuit
requestQuit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if quit can be called, exiting the program.  If the callback throws an exception, then a warning is displayed.  I expect
 this will often occur in scripts.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=requestQuit&unscoped_q=requestQuit">[search for examples]</a>

