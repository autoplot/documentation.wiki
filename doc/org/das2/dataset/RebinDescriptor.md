# org.das2.dataset.RebinDescriptorThe RebinDescriptor will quickly look up which 1-D bin a Datum is
 in.  This is not thread-safe, and must be used by only one thread during its
 lifetime.
RebinDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nBin, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isLog )


RebinDescriptor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nBin, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isLog )


***
<a name="FIRSTORLAST"></a>
# FIRSTORLAST



***
<a name="MINUSONE"></a>
# MINUSONE



***
<a name="EXTRAPOLATE"></a>
# EXTRAPOLATE



***
<a name="binCenter"></a>
# binCenter
binCenter( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
ibin - a int
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=binCenter&unscoped_q=binCenter">[search for examples]</a>

binCenter( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a><br>
***
<a name="binCenters"></a>
# binCenters
binCenters(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=binCenters&unscoped_q=binCenters">[search for examples]</a>

***
<a name="binCentersDV"></a>
# binCentersDV
binCentersDV(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=binCentersDV&unscoped_q=binCentersDV">[search for examples]</a>

***
<a name="binStart"></a>
# binStart
binStart( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
ibin - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=binStart&unscoped_q=binStart">[search for examples]</a>

binStart( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="binStarts"></a>
# binStarts
binStarts(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the bin starts of all bins, in units of <tt>getUnits()</tt>

### Returns:
the bin starts of all bins

<a href="https://github.com/autoplot/dev/search?q=binStarts&unscoped_q=binStarts">[search for examples]</a>

***
<a name="binStop"></a>
# binStop
binStop( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
ibin - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=binStop&unscoped_q=binStop">[search for examples]</a>

binStop( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ibin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="binStops"></a>
# binStops
binStops(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the bin stops of all bins, in units of <tt>getUnits()</tt>

### Returns:
the bin stops of all bins

<a href="https://github.com/autoplot/dev/search?q=binStops&unscoped_q=binStops">[search for examples]</a>

***
<a name="binWidth"></a>
# binWidth
binWidth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=binWidth&unscoped_q=binWidth">[search for examples]</a>

***
<a name="binWidthDatum"></a>
# binWidthDatum
binWidthDatum(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=binWidthDatum&unscoped_q=binWidthDatum">[search for examples]</a>

***
<a name="createSubsumingRebinDescriptor"></a>
# createSubsumingRebinDescriptor
createSubsumingRebinDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddY, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> ymin, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> ymax ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a>



### Parameters:
ddY - a RebinDescriptor
<br>ymin - a Datum
<br>ymax - a Datum

### Returns:
org.das2.dataset.RebinDescriptor


<a href="https://github.com/autoplot/dev/search?q=createSubsumingRebinDescriptor&unscoped_q=createSubsumingRebinDescriptor">[search for examples]</a>

***
<a name="getUnits"></a>
# getUnits
getUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>



### Returns:
org.das2.datum.Units


<a href="https://github.com/autoplot/dev/search?q=getUnits&unscoped_q=getUnits">[search for examples]</a>

***
<a name="isLog"></a>
# isLog
isLog(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLog&unscoped_q=isLog">[search for examples]</a>

***
<a name="numberOfBins"></a>
# numberOfBins
numberOfBins(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=numberOfBins&unscoped_q=numberOfBins">[search for examples]</a>

***
<a name="putDepDataSet"></a>
# putDepDataSet
putDepDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/MutablePropertyDataSet.html">org.das2.qds.MutablePropertyDataSet</a> result, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddX, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddY ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

taken from AverageTableRebinner

### Parameters:
ds - the original dataset
<br>result - the rank 2 rebin target.
<br>ddX - the descriptor, or null.
<br>ddY - the descriptor, or null.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putDepDataSet&unscoped_q=putDepDataSet">[search for examples]</a>

***
<a name="setOutOfBoundsAction"></a>
# setOutOfBoundsAction
setOutOfBoundsAction( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> action ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
action - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOutOfBoundsAction&unscoped_q=setOutOfBoundsAction">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="whichBin"></a>
# whichBin
whichBin( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
x - a double
<br>units - a Units

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=whichBin&unscoped_q=whichBin">[search for examples]</a>

