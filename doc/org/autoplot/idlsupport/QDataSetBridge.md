# org.autoplot.idlsupport.QDataSetBridgeSee http://autoplot.org/IDL and http://autoplot.org/Matlab which show how this is used in the environments.
***
<a name="PROP_FILTER"></a>
# PROP_FILTER



***
<a name="clearFillValue"></a>
# clearFillValue
clearFillValue(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

don't use fill value.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clearFillValue&unscoped_q=clearFillValue">[search for examples]</a>

***
<a name="clearMemory"></a>
# clearMemory
clearMemory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

clear existing data from memory, in case the bridge object is not cleared
 from in IDL or Matlab memory.

### Returns:
void (returns nothing)

### See Also:
<a href='#reportMemory'>reportMemory()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=clearMemory&unscoped_q=clearMemory">[search for examples]</a>

***
<a name="clearPreferredUnits"></a>
# clearPreferredUnits
clearPreferredUnits(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

clear any preference for units.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clearPreferredUnits&unscoped_q=clearPreferredUnits">[search for examples]</a>

***
<a name="depend"></a>
# depend
depend( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
dim - a int

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=depend&unscoped_q=depend">[search for examples]</a>

***
<a name="doGetDataSet"></a>
# doGetDataSet
doGetDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

performs the read.  Note no progress status is available and this blocks until the read is done.
 doGetDataSet(mon) should be called if progress is needed.
 2011-01-01: getStatus or getStatusMessage should be called afterwards to check the result of the load, this will no longer throw an exception.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doGetDataSet&unscoped_q=doGetDataSet">[search for examples]</a>

doGetDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="dumpStack"></a>
# dumpStack
dumpStack(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpStack&unscoped_q=dumpStack">[search for examples]</a>

***
<a name="dumpStackInNSeconds"></a>
# dumpStackInNSeconds
dumpStackInNSeconds( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

desperate method for debugging where JPype/Python would hang, in hopes that
 this might show where it's hanging.

### Parameters:
n - number of seconds.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dumpStackInNSeconds&unscoped_q=dumpStackInNSeconds">[search for examples]</a>

***
<a name="freeMemory"></a>
# freeMemory
freeMemory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the total memory and free memory available to the Java process,
 in megabytes (1e6 bytes).

### Returns:
an integer array [ used, total ]

<a href="https://github.com/autoplot/dev/search?q=freeMemory&unscoped_q=freeMemory">[search for examples]</a>

***
<a name="getException"></a>
# getException
getException(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a>

return the Exception from the last doGetDataSet call.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a>


<a href="https://github.com/autoplot/dev/search?q=getException&unscoped_q=getException">[search for examples]</a>

***
<a name="getFilter"></a>
# getFilter
getFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the filter that is applied to the data immediately after it is loaded.

### Returns:
the filter string, empty string means no filters.

<a href="https://github.com/autoplot/dev/search?q=getFilter&unscoped_q=getFilter">[search for examples]</a>

***
<a name="getProgressMonitor"></a>
# getProgressMonitor
getProgressMonitor(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a>

returns an object that can be used to monitor the progress of a download.
 
 mon= qds->getProgressMonitor();
 qds->doGetDataSet( mon )
 while ( ! mon->isFinished() ) do begin
    print, strtrim( mon->getTaskProgress(), 2 ) + "  " + strtrim( mon->getTaskSize(), 2 )
    wait, 0.2   ; don't overload the thread
 endwhile

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a>


<a href="https://github.com/autoplot/dev/search?q=getProgressMonitor&unscoped_q=getProgressMonitor">[search for examples]</a>

***
<a name="getStatus"></a>
# getStatus
getStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns 0 for last get operation successful

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getStatus&unscoped_q=getStatus">[search for examples]</a>

***
<a name="getStatusMessage"></a>
# getStatusMessage
getStatusMessage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns "" for last operation successful, or non-empty indicating the problem.  Note
 getException will return the Java exception for deeper inspection.

### Returns:
"" or the error message

<a href="https://github.com/autoplot/dev/search?q=getStatusMessage&unscoped_q=getStatusMessage">[search for examples]</a>

***
<a name="hasProperty"></a>
# hasProperty
hasProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
name - a String
<br>propname - a String
<br>i - a int

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hasProperty&unscoped_q=hasProperty">[search for examples]</a>

hasProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
hasProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
hasProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="isQube"></a>
# isQube
isQube(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isQube&unscoped_q=isQube">[search for examples]</a>

***
<a name="labelsAlias"></a>
# labelsAlias
labelsAlias( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

get the string values of the data instead of the numbers.  This provides
 a means to decode times and nominal data such as labels data sets.

### Parameters:
name - a String
<br>result - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=labelsAlias&unscoped_q=labelsAlias">[search for examples]</a>

***
<a name="length"></a>
# length
length( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the length of the zeroth dimension of the dataset

### Parameters:
name - a String

### Returns:
the length of the zeroth dimension

<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="lengths"></a>
# lengths
lengths( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the lengths of the dimensions of the specified dataset.

### Parameters:
name - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int[].html">int[]</a>


<a href="https://github.com/autoplot/dev/search?q=lengths&unscoped_q=lengths">[search for examples]</a>

lengths(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
lengths( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
lengths( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="name"></a>
# name
name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=name&unscoped_q=name">[search for examples]</a>

***
<a name="nameFor"></a>
# nameFor
nameFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> dep0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name used to refer to the dataset.  
 This may add to the list of datasets.

### Parameters:
dep0 - the dataset

### Returns:
the name for the dataset.

<a href="https://github.com/autoplot/dev/search?q=nameFor&unscoped_q=nameFor">[search for examples]</a>

***
<a name="names"></a>
# names
names(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=names&unscoped_q=names">[search for examples]</a>

***
<a name="plane"></a>
# plane
plane( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> iplane ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
iplane - a int

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=plane&unscoped_q=plane">[search for examples]</a>

***
<a name="properties"></a>
# properties
properties( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

get the properties for the named dataset

### Parameters:
name - a String
<br>i - the index

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=properties&unscoped_q=properties">[search for examples]</a>

properties( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
properties(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
properties( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a><br>
***
<a name="property"></a>
# property
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; Object

returns one of String, int, double, float, int[], double, float[]

### Parameters:
name - a String
<br>propname - a String
<br>i - a int

### Returns:
the property

<a href="https://github.com/autoplot/dev/search?q=property&unscoped_q=property">[search for examples]</a>

property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname ) &rarr; Object<br>
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname ) &rarr; Object<br>
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propname, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; Object<br>
***
<a name="propertyAsDouble"></a>
# propertyAsDouble
propertyAsDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
property - a String

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=propertyAsDouble&unscoped_q=propertyAsDouble">[search for examples]</a>

propertyAsDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="propertyAsString"></a>
# propertyAsString
propertyAsString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the default dataset property value as a string.

### Parameters:
property - property name

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=propertyAsString&unscoped_q=propertyAsString">[search for examples]</a>

propertyAsString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="rank"></a>
# rank
rank( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of dimensions of the specified dataset.

### Parameters:
name - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="readLogConfiguration"></a>
# readLogConfiguration
readLogConfiguration(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

load the configuration from autoplot_data/config/logging.properties

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=readLogConfiguration&unscoped_q=readLogConfiguration">[search for examples]</a>

***
<a name="reportMemory"></a>
# reportMemory
reportMemory(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

print the Java memory stats to stderr.

### Returns:
void (returns nothing)

### See Also:
<a href='#clearMemory'>clearMemory()</a> <br>

<a href="https://github.com/autoplot/dev/search?q=reportMemory&unscoped_q=reportMemory">[search for examples]</a>

***
<a name="setDebug"></a>
# setDebug
setDebug( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> debug ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

turn on/off debug messages

### Parameters:
debug - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDebug&unscoped_q=setDebug">[search for examples]</a>

***
<a name="setFillDouble"></a>
# setFillDouble
setFillDouble( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the value to return when the data is invalid, when the data is known to be stored as doubles
 (8-byte numbers).  Python JPype doesn't allow for operator overloading, so this should be used.

### Parameters:
d - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillDouble&unscoped_q=setFillDouble">[search for examples]</a>

***
<a name="setFillValue"></a>
# setFillValue
setFillValue( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the value to return when the data is invalid.  Note in IDL, where I echoed which was being called:
 IDL> apds.setFillValue, 89.
 % setFillValue(float)
 IDL> apds.setFillValue, 89.d
 % setFillValue(double)

### Parameters:
d - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFillValue&unscoped_q=setFillValue">[search for examples]</a>

setFillValue( <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setFilter"></a>
# setFilter
setFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the filter that is applied to the data immediately after it is loaded.

### Parameters:
filter - filter string like "|histogram()" or "" for no filters.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFilter&unscoped_q=setFilter">[search for examples]</a>

***
<a name="setPreferredUnits"></a>
# setPreferredUnits
setPreferredUnits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sunit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the preferred units for the data.  The code will convert
 to these units when a converter is found.
 If a preference is indicated when it is convertible to an existing
 preference, the existing preference is removed.
 See clearPreferredUnits to remove all preferences.
 Example units strings (capitalization matters):
<blockquote><pre><small>
    seconds since 2010-01-01T00:00
    days since 2010-01-01T00:00
    Hz
    kHz
    MHz
</small></pre></blockquote>

### Parameters:
sunit - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPreferredUnits&unscoped_q=setPreferredUnits">[search for examples]</a>

***
<a name="slice"></a>
# slice
slice( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

accessor for non-qube

### Parameters:
name - a String
<br>i - a int
<br>result - a double[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=slice&unscoped_q=slice">[search for examples]</a>

slice( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; Object<br>
slice( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; Object<br>
***
<a name="slice1"></a>
# slice1
slice1( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; Object

slice on the first dimension, which is useful for extracting 
 data component by component.

### Parameters:
index - a int

### Returns:
array of floats or doubles.

<a href="https://github.com/autoplot/dev/search?q=slice1&unscoped_q=slice1">[search for examples]</a>

slice1( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object<br>
***
<a name="svalues"></a>
# svalues
svalues( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>result - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=svalues&unscoped_q=svalues">[search for examples]</a>

svalues( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
svalues(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
svalues( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="values"></a>
# values
values( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>result - a double[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=values&unscoped_q=values">[search for examples]</a>

values( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
values(  ) &rarr; Object<br>
values( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object<br>
***
<a name="valuesAlias"></a>
# valuesAlias
valuesAlias( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

copy the data into a 1-D array.  Rank 2 and 3 dataset array are then
 aliased with the highest dimension the most tightly packed.

### Parameters:
name - a String
<br>result - a double[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=valuesAlias&unscoped_q=valuesAlias">[search for examples]</a>

