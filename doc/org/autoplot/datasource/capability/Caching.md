# org.autoplot.datasource.capability.CachingCaching allows datasets to cache other URIs along with the one requested.
 For example, a Jython script is executed resulting in four datasets being
 calculated.  Since the URI must only correspond to one dataset, only one of
 the datasets is used, but instead of throwing out the result, we keep them
 around in case the client wants to plot a related URI.
***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset any internal storage, and any subsequent calls should return false
 to satisfies.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="resetURI"></a>
# resetURI
resetURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the DataSource's URI to this new one.  This must be a URI where
 satisifies() is true.

### Parameters:
surl - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetURI&unscoped_q=resetURI">[search for examples]</a>

***
<a name="satisfies"></a>
# satisfies
satisfies( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the DataSource is able to quickly resolve the data set.

### Parameters:
surl - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=satisfies&unscoped_q=satisfies">[search for examples]</a>

