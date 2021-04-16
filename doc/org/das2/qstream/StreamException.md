# org.das2.qstream.StreamExceptionThis odd class seems to communication information in two directions.
 First, in the streamException method of StreamHandler it is used to communicate that
 something went wrong in the source.  For example, a data file was not found.
 Second, each of the StreamHandler methods can throe StreamExceptions, so they
 could communicate that the client had a problem.
 TODO: this should probably be split up into two exceptions...
StreamException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message )
Creates a new instance of StreamException

StreamException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> cause )


StreamException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> message, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> cause )


***
<a name="NO_DATA_IN_INTERVAL"></a>
# NO_DATA_IN_INTERVAL



***
<a name="EMPTY_RESPONSE_FROM_READER"></a>
# EMPTY_RESPONSE_FROM_READER



