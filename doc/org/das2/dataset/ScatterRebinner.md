# org.das2.dataset.ScatterRebinner
ScatterRebinner( )


***
<a name="CreateTemplateBox"></a>
# CreateTemplateBox
CreateTemplateBox( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xHardBinPlus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xHardBinMinus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yHardBinPlus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yHardBinMinus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xSoftRad, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ySoftRad ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
xHardBinPlus - a int
<br>xHardBinMinus - a int
<br>yHardBinPlus - a int
<br>yHardBinMinus - a int
<br>xSoftRad - a int
<br>ySoftRad - a int

### Returns:
double[][]


<a href="https://github.com/autoplot/dev/search?q=CreateTemplateBox&unscoped_q=CreateTemplateBox">[search for examples]</a>

***
<a name="EllipseValue"></a>
# EllipseValue
EllipseValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xDist, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yDist, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xR, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> yR ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
xDist - a int
<br>yDist - a int
<br>xR - a double
<br>yR - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=EllipseValue&unscoped_q=EllipseValue">[search for examples]</a>

***
<a name="InBinPlusMinuxHardEdgeBox"></a>
# InBinPlusMinuxHardEdgeBox
InBinPlusMinuxHardEdgeBox( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xPlusMinus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yPlusMinus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xHardBinPlus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xHardBinMinus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yHardBinPlus, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yHardBinMinus ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
xPlusMinus - a int
<br>yPlusMinus - a int
<br>xHardBinPlus - a int
<br>xHardBinMinus - a int
<br>yHardBinPlus - a int
<br>yHardBinMinus - a int

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=InBinPlusMinuxHardEdgeBox&unscoped_q=InBinPlusMinuxHardEdgeBox">[search for examples]</a>

***
<a name="InEllipseCutoff"></a>
# InEllipseCutoff
InEllipseCutoff( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> xDist, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> yDist, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xR, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> yR ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
xDist - a int
<br>yDist - a int
<br>xR - a double
<br>yR - a double

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=InEllipseCutoff&unscoped_q=InEllipseCutoff">[search for examples]</a>

***
<a name="getBinWidths"></a>
# getBinWidths
getBinWidths( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> rebinDesc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
rebinDesc - a RebinDescriptor

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=getBinWidths&unscoped_q=getBinWidths">[search for examples]</a>

***
<a name="getCadenceValues"></a>
# getCadenceValues
getCadenceValues( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> binWidths, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> CadenceValue, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> maxSep ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
binWidths - a double[]
<br>CadenceValue - a double
<br>maxSep - a int

### Returns:
int[]


<a href="https://github.com/autoplot/dev/search?q=getCadenceValues&unscoped_q=getCadenceValues">[search for examples]</a>

***
<a name="rebin"></a>
# rebin
rebin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> zds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddX, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddY, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddZ ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
zds - a QDataSet
<br>ddX - a RebinDescriptor
<br>ddY - a RebinDescriptor
<br>ddZ - a RebinDescriptor

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=rebin&unscoped_q=rebin">[search for examples]</a>

