# org.das2.jythoncompletion.support.AsyncCompletionQueryDefines query processing of an asynchronous completion task.
 <br>
 The {@link #query(CompletionResultSet, Document, int)} abstract method
 needs to be implemented to define the asynchronous querying behavior.
 <br>
 In addition filtering of the result set computed during querying
 can be implemented by overriding the
 {@link #canFilter(JTextComponent)} and {@link #filter(CompletionResultSet)}.
AsyncCompletionQuery( )


***
<a name="isTaskCancelled"></a>
# isTaskCancelled
isTaskCancelled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Check whether the task corresponding to this query was cancelled.
 <br>
 Subclasses should check this flag and stop the query computation.

### Returns:
true if the task was cancelled or false if not.

<a href="https://github.com/autoplot/dev/search?q=isTaskCancelled&unscoped_q=isTaskCancelled">[search for examples]</a>

