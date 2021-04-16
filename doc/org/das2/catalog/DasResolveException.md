# org.das2.catalog.DasResolveExceptionException thrown if a path can not be resolved.
 
 These are handled internally by the catalog package if possible, but some 
 paths just aren't resolvable no matter how many catalog branches are inspected.
DasResolveException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> msg, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sPath )
Construct a das2 catalog resolution exception

DasResolveException( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> msg, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Throwable.html">java.lang.Throwable</a> ex, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sPath )
Construct a das2 catalog resolution exception, and attache a cause.

