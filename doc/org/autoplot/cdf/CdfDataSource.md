# org.autoplot.cdf.CdfDataSourceCDF data source based on Nand Lal's pure-Java
 CDF reader.  CDF, or Common Data Format, is a NASA data format.
CdfDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri )


***
<a name="timer"></a>
# timer

To resolve bug 1002 we unload the cache after 10 seconds.  Joe at Aerospace had a problem where
 he couldn't kill a lingering autoplot process and then couldn't get at the file because it held a reference to the
 file.  Now we automatically unload all the cached files.  I did look at just disabling the cache, but the file is
 open and closed three times during the load.  See http://sourceforge.net/p/autoplot/bugs/1002.

***
<a name="checkCdf"></a>
# checkCdf
checkCdf( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> cdfFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

check if the file really is a CDF, and throw IllegalArgumentException if it is not.
 NetCDF files occasionally use the extension .cdf.

### Parameters:
cdfFile - a CDF file (or not)

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkCdf&unscoped_q=checkCdf">[search for examples]</a>

***
<a name="getCdfFile"></a>
# getCdfFile
getCdfFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fileName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/gov/nasa/gsfc/spdf/cdfj/CDFReader.html">gov.nasa.gsfc.spdf.cdfj.CDFReader</a>

get the abstract access object to the given CDF file.  This provides read-only access to the file, and a cache
 is used to limit the number of references managed.
 See bug http://sourceforge.net/p/autoplot/bugs/922/

 The result returns a CDF object which contains a read-only memory-mapped byte buffer.

### Parameters:
fileName - a String

### Returns:
the CDF reference used to access the file

<a href="https://github.com/autoplot/dev/search?q=getCdfFile&unscoped_q=getCdfFile">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> attr1 ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
mon - a ProgressMonitor

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="getMetadataModel"></a>
# getMetadataModel
getMetadataModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>

{@inheritDoc }

### Returns:
an IstpMetadataModel
### See Also:
<a href='IstpMetadataModel.md'>IstpMetadataModel</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getMetadataModel&unscoped_q=getMetadataModel">[search for examples]</a>

***
<a name="printCacheReport"></a>
# printCacheReport
printCacheReport(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=printCacheReport&unscoped_q=printCacheReport">[search for examples]</a>

