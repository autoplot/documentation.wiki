# org.das2.util.filesystem.ExpensiveOpCacheThis simply reduces invocations of an expensive operation by
 caching the result for a given number of milliseconds.  This was
 introduced to remove the number of HEAD requests to the server for
 a given file.
ExpensiveOpCache( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/ExpensiveOpCache/Op.html">org.das2.util.filesystem.ExpensiveOpCache.Op</a> op, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> limitMs )
Cache the result of op for no more than limitMs milliseconds.

***
<a name="doOp"></a>
# doOp
doOp( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key ) &rarr; Object

Do the operation if it has not been done, or if it has not been
 done recently.

### Parameters:
key - a String

### Returns:
the result of the operation

<a href="https://github.com/autoplot/dev/search?q=doOp&unscoped_q=doOp">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

