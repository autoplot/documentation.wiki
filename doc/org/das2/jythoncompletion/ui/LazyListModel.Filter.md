# org.das2.jythoncompletion.ui.LazyListModel.FilterInterface for those that wish to filter content of the list.
 This filter is expected to always return the same result for
 the same object - e.g. either always exclude or include it.
***
<a name="accept"></a>
# accept
accept( Object obj ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
obj - a Object

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=accept&unscoped_q=accept">[search for examples]</a>

***
<a name="scheduleUpdate"></a>
# scheduleUpdate
scheduleUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Runnable.html">java.lang.Runnable</a> run ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

This method is called when the list needs update. It's goal is
 usually to do SwingUtilities.invokeLater, even more rafined 
 methods are allowed.

### Parameters:
run - a Runnable

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=scheduleUpdate&unscoped_q=scheduleUpdate">[search for examples]</a>

