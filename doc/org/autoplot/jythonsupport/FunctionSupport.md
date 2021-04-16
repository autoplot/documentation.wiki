# org.autoplot.jythonsupport.FunctionSupportCode to support writing Python Functions.
FunctionSupport( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> parameters )


FunctionSupport( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> parameters, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> defaults )


FunctionSupport( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> parameters, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> defaults, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> extraPositionalParameters, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> extraKeywordParameters )


***
<a name="args"></a>
# args
args( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> args, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> keywords ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

Processes the arguments for a jython method invocation in a way that
 mimics the way arguments are process for native python defined method.
 This algorithm is based on the description of the process given in
 section 5.3.4 of the version 2.4.4 Python Reference Manual.

 http://www.python.org/doc/2.4.4/ref/calls.html

### Parameters:
args - a PyObject[]
<br>keywords - a java.lang.String[]

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=args&unscoped_q=args">[search for examples]</a>

