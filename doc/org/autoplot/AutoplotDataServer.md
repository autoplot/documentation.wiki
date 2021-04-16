# org.autoplot.AutoplotDataServerData server for U. Iowa P.W. Group converts URIs into streams of data.  These would typically
 be qstream or older das2stream format, but the code (apparently) supports .xls, .dat, and .bin as well.

 See also AutoplotServer, which serves images.
AutoplotDataServer( )


***
<a name="doService"></a>
# doService
doService( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> timeRange, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> step, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> stream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> format, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/PrintStream.html">java.io.PrintStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> ascii, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Set.html">java.util.Set</a> outEmpty, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Perform the data service.

### Parameters:
timeRange - the time range to send out, such as "May 2003", or "" for none, or null for none.
<br>suri - the data source to read in.  If this has TimeSeriesBrowse, then we can stream the data.
<br>step - step size, such as "24 hr" or "3600s".  If the URI contains $H, "3600s" is used.
<br>stream - if true, send data out as it is read.
<br>format - FORM_QDS, FORM_D2S, FORM_HAPI
<br>out - stream which receives the data.
<br>ascii - if true, use ascii types for qstreams and das2streams.
<br>outEmpty - for the streaming library, so we don't put progress out until we've output the initial header.
<br>mon - progress monitor to monitor the stream.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doService&unscoped_q=doService">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

