# org.autoplot.das2Stream.Das2StreamDataSourceFormatFormat the data into das2 streams.
Das2StreamDataSourceFormat( )


***
<a name="canFormat"></a>
# canFormat
canFormat( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
ds - a QDataSet

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=canFormat&unscoped_q=canFormat">[search for examples]</a>

***
<a name="formatData"></a>
# formatData
formatData( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> data, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
url - a String
<br>data - a QDataSet
<br>mon - a ProgressMonitor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=formatData&unscoped_q=formatData">[search for examples]</a>

***
<a name="getBinary"></a>
# getBinary
getBinary( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
uri - a String

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getBinary&unscoped_q=getBinary">[search for examples]</a>

***
<a name="getDescription"></a>
# getDescription
getDescription(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDescription&unscoped_q=getDescription">[search for examples]</a>

***
<a name="getFracSeconds"></a>
# getFracSeconds
getFracSeconds( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get the fractional seconds value for das2 text streams from an Autoplot URI

### Parameters:
uri - An Autoplot URI string

### Returns:
an integer from 0 to 12

<a href="https://github.com/autoplot/dev/search?q=getFracSeconds&unscoped_q=getFracSeconds">[search for examples]</a>

***
<a name="getSigDigits"></a>
# getSigDigits
getSigDigits( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get the number of general significant digits for das2 text streams from an 
 Autoplot URI

### Parameters:
uri - An Autoplot URI string

### Returns:
an integer from 2 to 14

<a href="https://github.com/autoplot/dev/search?q=getSigDigits&unscoped_q=getSigDigits">[search for examples]</a>

***
<a name="getVersion"></a>
# getVersion
getVersion( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Get the das2 stream version value from an Autoplot URI

### Parameters:
uri - an Autoplot URI string

### Returns:
a string representing the version value.  Only the strings
         QdsToD2sStream.FORMAT_2_2 or QdsToD2sStream.FORMAT_2_3_BASIC are returned

<a href="https://github.com/autoplot/dev/search?q=getVersion&unscoped_q=getVersion">[search for examples]</a>

***
<a name="setOptions"></a>
# setOptions
setOptions( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/URISplit.html">org.autoplot.datasource.URISplit</a> lSplit, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> version, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> binary, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sigdigit, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fracsec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/URISplit.html">org.autoplot.datasource.URISplit</a>

Add Das2 export options into a split autoplot URI

### Parameters:
lSplit - a URISplit
<br>version - A version string, one of QdsToD2sStream.FORMAT_2_2, 
                QdsToD2sStream.FORMAT_2_3_BASIC, etc
<br>binary - True if a binary stream should be generated
<br>sigdigit - The number of significant digits to use for general text data output
<br>fracsec - The number of fractional seconds to use for general text time output

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/URISplit.html">org.autoplot.datasource.URISplit</a>


<a href="https://github.com/autoplot/dev/search?q=setOptions&unscoped_q=setOptions">[search for examples]</a>

