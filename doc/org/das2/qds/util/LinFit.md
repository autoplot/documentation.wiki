# org.das2.qds.util.LinFitLinear Fit routine. This will allow errors on the Y values, and will report
 chi squared.

 Borrowed from pamguard, https://sourceforge.net/projects/pamguard/.
LinFit( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> y )
do fit with uniform weights or weight=0 where fill is found.

LinFit( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> x, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> y, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> sig )
do fit with weights. X and Y must not contain fill where sig&gt;0.

***
<a name="getA"></a>
# getA
getA(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the result A, the intercept, of the fit y = A + B * x

### Returns:
the result A of the fit y = A + B * x

<a href="https://github.com/autoplot/dev/search?q=getA&unscoped_q=getA">[search for examples]</a>

***
<a name="getB"></a>
# getB
getB(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the result B, the slope, of the fit y = A + B * x

### Returns:
the result B of the fit y = A + B * x

<a href="https://github.com/autoplot/dev/search?q=getB&unscoped_q=getB">[search for examples]</a>

***
<a name="getChi2"></a>
# getChi2
getChi2(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the Chi-Squared result from the fit.

### Returns:
the Chi-Squared result from the fit.

<a href="https://github.com/autoplot/dev/search?q=getChi2&unscoped_q=getChi2">[search for examples]</a>

***
<a name="getIntercept"></a>
# getIntercept
getIntercept(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

return the intercept (A of linear fit equation) as a datum with units of y.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>


<a href="https://github.com/autoplot/dev/search?q=getIntercept&unscoped_q=getIntercept">[search for examples]</a>

***
<a name="getQ"></a>
# getQ
getQ(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getQ&unscoped_q=getQ">[search for examples]</a>

***
<a name="getSiga"></a>
# getSiga
getSiga(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getSiga&unscoped_q=getSiga">[search for examples]</a>

***
<a name="getSigb"></a>
# getSigb
getSigb(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getSigb&unscoped_q=getSigb">[search for examples]</a>

***
<a name="getSlope"></a>
# getSlope
getSlope(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

return the slope (B of linear fit equation) as a datum with units of Yunits/Xunits. Note the current
 version of the library is unable to do many unit calculations.

### Returns:
the slope as a Datum with units.

<a href="https://github.com/autoplot/dev/search?q=getSlope&unscoped_q=getSlope">[search for examples]</a>

