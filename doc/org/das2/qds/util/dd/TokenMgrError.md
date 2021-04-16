# org.das2.qds.util.dd.TokenMgrErrorToken Manager Error.
TokenMgrError( )
No arg constructor.

TokenMgrError( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> reason )
Constructor with message and reason.

TokenMgrError( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> EOFSeen, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lexState, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> errorLine, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> errorColumn, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> errorAfter, <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a> curChar, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> reason )
Full Constructor.

***
<a name="getMessage"></a>
# getMessage
getMessage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

You can also modify the body of this method to customize your error messages.
 For example, cases like LOOP_DETECTED and INVALID_LEXICAL_STATE are not
 of end-users concern, so you can return something like :

     "Internal Error : Please file a bug report .... "

 from this method for such cases in the release version of your parser.

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getMessage&unscoped_q=getMessage">[search for examples]</a>

