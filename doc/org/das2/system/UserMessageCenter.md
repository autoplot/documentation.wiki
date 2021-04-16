# org.das2.system.UserMessageCenter
***
<a name="getDefault"></a>
# getDefault
getDefault(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/system/UserMessageCenter.html">org.das2.system.UserMessageCenter</a>



### Returns:
org.das2.system.UserMessageCenter


<a href="https://github.com/autoplot/dev/search?q=getDefault&unscoped_q=getDefault">[search for examples]</a>

***
<a name="notifyUser"></a>
# notifyUser
notifyUser( Object source, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Notify the user of the message, coalescing redundant messages from the same
 source, etc.

### Parameters:
source - a Object
<br>message - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=notifyUser&unscoped_q=notifyUser">[search for examples]</a>

notifyUser( Object source, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
