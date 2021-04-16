# org.autoplot.datasource.DataSourceUtilDataSource utilities.
***
<a name="DEFAULT_TIME_RANGE"></a>
# DEFAULT_TIME_RANGE

used in Autoplot's Application object and in the DataSetSelector.

***
<a name="addMakeAggregationForScheme"></a>
# addMakeAggregationForScheme
addMakeAggregationForScheme( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> scheme, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceUtil/URIMap.html">org.autoplot.datasource.DataSourceUtil.URIMap</a> map ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

register a map which might modify a URI so that it uses aggregation. 
 This was introduced for "vap+inline" URIs which must be taken apart and
 then each of the getDataSet calls is aggregated.

### Parameters:
scheme - the scheme where this should be used, e.g. "vap+inline"
<br>map - the map, which might return the input URI or an aggregated one.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addMakeAggregationForScheme&unscoped_q=addMakeAggregationForScheme">[search for examples]</a>

***
<a name="findAggregations"></a>
# findAggregations
findAggregations( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> files, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> remove ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
files - a java.util.List
<br>remove - a boolean

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=findAggregations&unscoped_q=findAggregations">[search for examples]</a>

findAggregations( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> files, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> remove, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> loose ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="getMessage"></a>
# getMessage
getMessage( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> ex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a one-line string representation of the exception.  This was introduced
 when a NullPointerException was represented as "null", and it was somewhat
 unclear about what was going on.

### Parameters:
ex - an exception

### Returns:
a 1-line string representation of the error, for the end user.

<a href="https://github.com/autoplot/dev/search?q=getMessage&unscoped_q=getMessage">[search for examples]</a>

***
<a name="getTimeSeriesBrowse"></a>
# getTimeSeriesBrowse
getTimeSeriesBrowse( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSource.html">org.autoplot.datasource.DataSource</a> dss ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/capability/TimeSeriesBrowse.html">org.autoplot.datasource.capability.TimeSeriesBrowse</a>

for IDL, where I can't look up a class

### Parameters:
dss - a DataSource

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/capability/TimeSeriesBrowse.html">org.autoplot.datasource.capability.TimeSeriesBrowse</a>


<a href="https://github.com/autoplot/dev/search?q=getTimeSeriesBrowse&unscoped_q=getTimeSeriesBrowse">[search for examples]</a>

***
<a name="getXPathFactory"></a>
# getXPathFactory
getXPathFactory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/xml/xpath/XPathFactory.html">javax.xml.xpath.XPathFactory</a>

Matlab uses net.sf.saxon.xpath.XPathEvaluator by default, so we explicitly look for the Java 6 one.

### Returns:
com.sun.org.apache.xpath.internal.jaxp.XPathFactoryImpl, probably.

<a href="https://github.com/autoplot/dev/search?q=getXPathFactory&unscoped_q=getXPathFactory">[search for examples]</a>

***
<a name="guessNameFor"></a>
# guessNameFor
guessNameFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns a variable name generated from the URI.  This was written for Jython scripting.  A future
 version of this might attempt to load the resource, and use the name from the result.

### Parameters:
uri - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=guessNameFor&unscoped_q=guessNameFor">[search for examples]</a>

guessNameFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> otherURIs, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> otherNames ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="guessRenderType"></a>
# guessRenderType
guessRenderType( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> fillds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
fillds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

### See Also:
<a href='https://git.uiowa.edu/jbf/autoplot/-/blob/master/doc/Autoplot org/autoplot/AutoplotUtil/guessRenderType/.md'>Autoplot org.autoplot.AutoplotUtil.guessRenderType.</a> org.autoplot.AutoplotUtil.guessRenderType.<br>

<a href="https://github.com/autoplot/dev/search?q=guessRenderType&unscoped_q=guessRenderType">[search for examples]</a>

***
<a name="isConstant"></a>
# isConstant
isConstant( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> others, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> st, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> en ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the characters in the range st to en do not change.

### Parameters:
others - a java.lang.String[]
<br>st - a int
<br>en - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isConstant&unscoped_q=isConstant">[search for examples]</a>

***
<a name="isHtmlStream"></a>
# isHtmlStream
isHtmlStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the text appears to be html.  Right now the test is
 for "<htm" "<HTM" or "<!doc" "<!DOC".

### Parameters:
text - the text.

### Returns:
true if the stream appears to be html.

<a href="https://github.com/autoplot/dev/search?q=isHtmlStream&unscoped_q=isHtmlStream">[search for examples]</a>

***
<a name="isJavaDouble"></a>
# isJavaDouble
isJavaDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> myString ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

from java.lang.Double javadoc, this tests if a number is a double.

### Parameters:
myString - a String

### Returns:
true if the number is a double.

<a href="https://github.com/autoplot/dev/search?q=isJavaDouble&unscoped_q=isJavaDouble">[search for examples]</a>

***
<a name="isJavaIdentifier"></a>
# isJavaIdentifier
isJavaIdentifier( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the string is a java identifier.

### Parameters:
label - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=isJavaIdentifier&unscoped_q=isJavaIdentifier">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="makeAggregation"></a>
# makeAggregation
makeAggregation( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surls ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

attempt to make an aggregation from the URLs.  If one cannot be created
 (for example if the filenames are not consistent), then the original
 URI is returned.

### Parameters:
surl - a String
<br>surls - a java.lang.String[]

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=makeAggregation&unscoped_q=makeAggregation">[search for examples]</a>

makeAggregation( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="makeAggregationForGroup"></a>
# makeAggregationForGroup
makeAggregationForGroup( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> others ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

attempt to create a String that uses an aggregation template
 instead of the particular time.  This also return null when things 
 go wrong.  For example, 
 file:/tmp/20091102.dat -> file:/tmp/$Y$m$d.dat?timerange=20091102
 Also, look for version numbers.  If multiple periods are found, then use 
 $(v,sep) otherwise use numeric $v.
<blockquote><pre><small>
ss= [ "1991_095/1993/19930303.dat","1991_095/1993/19930304.dat","1991_095/1991/19930305.dat" ]
y= makeAggregationForGroup("1991_095/1993/19930303.dat",ss)       // 1991_095/$Y/$Y$m$d.dat?timerange=2009-11-02
</small></pre></blockquote>

### Parameters:
surl - the URI.
<br>others - other URIs in the group, used to reject solutions which would not produce unique results.

### Returns:
null or the string with aggregations ($Y.dat) instead of filename (1999.dat), or the original filename.
### See Also:
<a href='https://github.com/autoplot/dev/blob/master/bugs/sf/0484/makeAggregationForGroup_001.jy'>https://github.com/autoplot/dev/blob/master/bugs/sf/0484/makeAggregationForGroup_001.jy</a> <br>

<a href="https://github.com/autoplot/dev/search?q=makeAggregationForGroup&unscoped_q=makeAggregationForGroup">[search for examples]</a>

***
<a name="newURL"></a>
# newURL
newURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> context, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> spec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

interprets spec within the context of URL context.

### Parameters:
context - the context for the spec.  null may be used to
    indicate no context.
<br>spec - if spec is a fully specified URL, then it is used, otherwise
    it is appended to context.  If spec refers to the name of a file,
    but doesn't start with "file:/", "file:/" is appended.

### Returns:
the URL.

<a href="https://github.com/autoplot/dev/search?q=newURL&unscoped_q=newURL">[search for examples]</a>

***
<a name="openBrowser"></a>
# openBrowser
openBrowser( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

open the URL in a browser.   Borrowed from http://www.centerkey.com/java/browser/.  
 See also openBrowser in Autoplot,
 which this replaces.
 
 Java 6 introduced standard code for doing this.  The old code is still 
 used in case there's a problem.

### Parameters:
url - the URL

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=openBrowser&unscoped_q=openBrowser">[search for examples]</a>

***
<a name="parseConstraint"></a>
# parseConstraint
parseConstraint( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> constraint, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> qubeDims ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

returns the [ start, stop, stride ] or [ start, -1, -1 ] for slice, but also
 supports slice notations like [:,1]. This is
 provided to reduce code and for uniform behavior.
 
 Examples:
 <ul>
 <li>[::1,:]
 <li>[:,2]
 </ul>

### Parameters:
constraint - a String
<br>qubeDims - the dimension of the data.

### Returns:
the [startRecord,stopRecordExclusive,stride]

<a href="https://github.com/autoplot/dev/search?q=parseConstraint&unscoped_q=parseConstraint">[search for examples]</a>

parseConstraint( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> constraint, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> recCount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a><br>
***
<a name="setTimeRange"></a>
# setTimeRange
setTimeRange( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

With the URI, establish if it has time series browse and set the timerange
 to the given timerange if it does.  For example, modify the bookmark so that the
 timerange is the current axis timerange before using it.

### Parameters:
uri - An Autoplot URI, which must resolve to a DataSource.
<br>timeRange - the timerange to use.  If this is null or a non-timerange, then the URI is returned unchanged.
<br>mon - the monitor

### Returns:
A URI that would yield data from the same dataset but for a different time.

<a href="https://github.com/autoplot/dev/search?q=setTimeRange&unscoped_q=setTimeRange">[search for examples]</a>

***
<a name="showMessageDialog"></a>
# showMessageDialog
showMessageDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> msg, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> messageType, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> causeBy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this will make the exception available.  (Someday. TODO: where is this used?)

### Parameters:
parent - a Component
<br>msg - a String
<br>title - a String
<br>messageType - a int
<br>causeBy - a Exception

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showMessageDialog&unscoped_q=showMessageDialog">[search for examples]</a>

***
<a name="strjoin"></a>
# strjoin
strjoin( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Collection.html">java.util.Collection</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
c - a java.util.Collection
<br>delim - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=strjoin&unscoped_q=strjoin">[search for examples]</a>

strjoin( <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> dims, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
strjoin( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dims, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="toJavaIdentifier"></a>
# toJavaIdentifier
toJavaIdentifier( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> label ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

make a valid Java identifier from the label.  Data sources may wish
 to allow labels to be used to identify data sources, and this contains
 the standard logic.  Strings are replaced with underscores, invalid
 chars removed, etc.

### Parameters:
label - a String

### Returns:
valid Java identifier.

<a href="https://github.com/autoplot/dev/search?q=toJavaIdentifier&unscoped_q=toJavaIdentifier">[search for examples]</a>

***
<a name="transfer"></a>
# transfer
transfer( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/ReadableByteChannel.html">java.nio.channels.ReadableByteChannel</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/channels/WritableByteChannel.html">java.nio.channels.WritableByteChannel</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

transfers the data from one channel to another.  src and dest are
 closed after the operation is complete.

### Parameters:
src - a ReadableByteChannel
<br>dest - a WritableByteChannel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=transfer&unscoped_q=transfer">[search for examples]</a>

transfer( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
transfer( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> dest, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> close ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="trimScatterToTimeRange"></a>
# trimScatterToTimeRange
trimScatterToTimeRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tsbData, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

We've loaded the data, but it needs to be trimmed to exactly what the TSB requests, because a time axis
 is not visible.  This was introduced to support where TSB returns data that needs to be trimmed.

### Parameters:
tsbData - a QDataSet
<br>timeRange - the range where the data was requested.

### Returns:
the trimmed data
### See Also:
<a href='https://sourceforge.net/p/autoplot/bugs/1559/'>https://sourceforge.net/p/autoplot/bugs/1559/</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trimScatterToTimeRange&unscoped_q=trimScatterToTimeRange">[search for examples]</a>

***
<a name="unescape"></a>
# unescape
unescape( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

remove escape sequences like %20 to create a human-editable string
 This contains a kludge that looks for single spaces that are the result of
 cut-n-pasting on Linux.  If there is a space and a "%3A", then single spaces
 are removed.
 <code>&amp;amp;</code> is replaced with <code>&</code>.

### Parameters:
s - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=unescape&unscoped_q=unescape">[search for examples]</a>

***
<a name="unescapeParam"></a>
# unescapeParam
unescapeParam( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Carefully remove pluses from URIs that mean to interpret pluses
 as spaces.  Note this is not done automatically because some data sources
 need the pluses, like vap+inline:ripples(20)+linspace(0.,10.,20).
 This should be done carefully, because we realize that some pluses may
 intentionally exist in URIs, such as &where=energy.gt(1e+3).  While this
 is discouraged, it will inevitably happen.  
 
 <table>
 <tr><td>&where=energy.gt(1e+3)</td><td>&where=energy.gt(1e+3)</td><tr>
 <tr><td>&where=energy.within(1e+3+to+1e+5)</td><td>&where=energy.gt(1e+3 to 1e+5)</td><tr>
 </table>

### Parameters:
s - the parameter string, such as

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=unescapeParam&unscoped_q=unescapeParam">[search for examples]</a>

***
<a name="unquote"></a>
# unquote
unquote( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

remove quotes from string, which pops up a lot in metadata

### Parameters:
s - the string.

### Returns:
the string without quotes.

<a href="https://github.com/autoplot/dev/search?q=unquote&unscoped_q=unquote">[search for examples]</a>

***
<a name="urlWithinContext"></a>
# urlWithinContext
urlWithinContext( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> context, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

presents the spec for the url within a context.

### Parameters:
context - the context.
<br>url - the URL.

### Returns:
the part made relative, if possible, to context.

<a href="https://github.com/autoplot/dev/search?q=urlWithinContext&unscoped_q=urlWithinContext">[search for examples]</a>

