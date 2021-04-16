# org.das2.graph.DataLoader
***
<a name="isActive"></a>
# isActive
isActive(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isActive&unscoped_q=isActive">[search for examples]</a>

***
<a name="isFullResolution"></a>
# isFullResolution
isFullResolution(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isFullResolution&unscoped_q=isFullResolution">[search for examples]</a>

***
<a name="isReloadDataSet"></a>
# isReloadDataSet
isReloadDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isReloadDataSet&unscoped_q=isReloadDataSet">[search for examples]</a>

***
<a name="setActive"></a>
# setActive
setActive( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> active ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
active - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setActive&unscoped_q=setActive">[search for examples]</a>

***
<a name="setFullResolution"></a>
# setFullResolution
setFullResolution( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFullResolution&unscoped_q=setFullResolution">[search for examples]</a>

***
<a name="setReloadDataSet"></a>
# setReloadDataSet
setReloadDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> reloadDataSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
reloadDataSet - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setReloadDataSet&unscoped_q=setReloadDataSet">[search for examples]</a>

***
<a name="update"></a>
# update
update(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

an update message sent by the Renderer to indicate that something might have changed.  
 Presently, the axis will send an update message to the plot, the plot will send an
 update message to the renderer, who will send an update message to the loader.  
 THIS WILL PROBABLY CHANGE.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=update&unscoped_q=update">[search for examples]</a>

