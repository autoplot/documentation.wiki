# org.das2.qstream.SerializeRegistry
SerializeRegistry( )


***
<a name="getByName"></a>
# getByName
getByName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/SerializeDelegate.html">org.das2.qstream.SerializeDelegate</a>

return the delegate without using a class instance.

### Parameters:
name - class name like "org.das2.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/SerializeDelegate.html">org.das2.qstream.SerializeDelegate</a>


<a href="https://github.com/autoplot/dev/search?q=getByName&unscoped_q=getByName">[search for examples]</a>

***
<a name="getDelegate"></a>
# getDelegate
getDelegate( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/SerializeDelegate.html">org.das2.qstream.SerializeDelegate</a>

returns a delegate or null if the class is not supported.

### Parameters:
clas - the class

### Returns:
the delegate which can be used to format and parse the class

<a href="https://github.com/autoplot/dev/search?q=getDelegate&unscoped_q=getDelegate">[search for examples]</a>

***
<a name="register"></a>
# register
register( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clas, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/SerializeDelegate.html">org.das2.qstream.SerializeDelegate</a> sd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Clients like SerializeUtil are able to register methods for
 serializing additional classes.

### Parameters:
clas - the class
<br>sd - the delegate

### Returns:
void (returns nothing)

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/org/autoplot/state/SerializeUtil in the Autoplot project/.md'>org.autoplot.state.SerializeUtil in the Autoplot project.</a> in the Autoplot project.<br>

<a href="https://github.com/autoplot/dev/search?q=register&unscoped_q=register">[search for examples]</a>

