# org.autoplot.pdsppi.PDSPPIDBClass containing the logic for communicating with the PDS-PPI database.
PDSPPIDB( )


***
<a name="PDSPPI"></a>
# PDSPPI



***
<a name="checkTimeSeriesBrowse"></a>
# checkTimeSeriesBrowse
checkTimeSeriesBrowse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

parameterize the URI so that any number of files can be read in.  For example,
<blockquote><pre><small>
 vap+pdsppi:sc=Cassini&id=PPI/CO-S-MIMI-4-LEMMS-CALIB-V1.0/DATA/LACCAVG0_1MIN/2006/LACCAVG0_1MIN_2006269_01&param=E0
</small></pre></blockquote>
 would result in 
<blockquote><pre><small>
vap+pdsppi:sc=Cassini&id=PPI/CO-S-MIMI-4-LEMMS-CALIB-V1.0/DATA/LACCAVG0_1MIN/$Y/LACCAVG0_1MIN_$Y$j_01&param=E0
</small></pre></blockquote>

### Parameters:
uri - a String

### Returns:
the aggregation URI or null.

<a href="https://github.com/autoplot/dev/search?q=checkTimeSeriesBrowse&unscoped_q=checkTimeSeriesBrowse">[search for examples]</a>

***
<a name="getIds"></a>
# getIds
getIds(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getIds&unscoped_q=getIds">[search for examples]</a>

getIds( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/regex/Pattern.html">java.util.regex.Pattern</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
getIds( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> constraint, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> reqPrefix ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getInstance"></a>
# getInstance
getInstance(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pdsppi/PDSPPIDB.html">org.autoplot.pdsppi.PDSPPIDB</a>



### Returns:
org.autoplot.pdsppi.PDSPPIDB


<a href="https://github.com/autoplot/dev/search?q=getInstance&unscoped_q=getInstance">[search for examples]</a>

***
<a name="getParams"></a>
# getParams
getParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return a list of the plottable parameter datasets within the ID.
 TODO: this loads the entire dataset, this will be fixed.

### Parameters:
id - a String
<br>mon - a ProgressMonitor

### Returns:
Map label->title of the params.

<a href="https://github.com/autoplot/dev/search?q=getParams&unscoped_q=getParams">[search for examples]</a>

***
<a name="getSpacecraft"></a>
# getSpacecraft
getSpacecraft(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the spacecraft.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String[].html">java.lang.String[]</a>


<a href="https://github.com/autoplot/dev/search?q=getSpacecraft&unscoped_q=getSpacecraft">[search for examples]</a>

***
<a name="isPlottable"></a>
# isPlottable
isPlottable( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the name appears to be a plottable id.

### Parameters:
ds - name from their filesystem that ends with .lbl, .tab, etc.

### Returns:
true if the id appears to be plottable.

<a href="https://github.com/autoplot/dev/search?q=isPlottable&unscoped_q=isPlottable">[search for examples]</a>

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
<a name="removeExtraSlashes"></a>
# removeExtraSlashes
removeExtraSlashes( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

apparently the id needs to have underscores where there are slashes...  e.g.
 PPI/CO-E/J/S/SW-CAPS-5-DDR-ELE-MOMENTS-V1.0 -> PPI/CO-E_J_S_SW-CAPS-5-DDR-ELE-MOMENTS-V1.0

### Parameters:
root - like PPI/CO-E/J/S/SW-CAPS-5-DDR-ELE-MOMENTS-V1.0/

### Returns:
result like PPI/CO-E_J_S_SW-CAPS-5-DDR-ELE-MOMENTS-V1.0

<a href="https://github.com/autoplot/dev/search?q=removeExtraSlashes&unscoped_q=removeExtraSlashes">[search for examples]</a>

