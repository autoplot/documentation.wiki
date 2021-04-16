# org.das2.graph.PitchAngleDistributionRendererDraws a pitch angle distribution, which is a spectrogram wrapped around an origin.  Datasets must
 be of the form Z[Angle,Radius].  The dataset Angle must be in radians (Units.radians or dimensionless), or 
 have units Units.degrees.  Note, at one time it would guess the angles dimension, but this was unreliable and was
 removed.
PitchAngleDistributionRenderer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> cb )


***
<a name="PROP_ORIGINNORTH"></a>
# PROP_ORIGINNORTH

if true, then angle=0 is in the positive Y direction, otherwise
 it is in the positive x direction

***
<a name="PROP_CLOCKWISE"></a>
# PROP_CLOCKWISE



***
<a name="PROP_ORIGIN"></a>
# PROP_ORIGIN

One of "", "N", "S", "E", "W"

***
<a name="PROP_DRAWPOLARAXES"></a>
# PROP_DRAWPOLARAXES



***
<a name="PROP_MIRROR"></a>
# PROP_MIRROR



***
<a name="acceptsData"></a>
# acceptsData
acceptsData( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

accepts data that is rank 2 and not a timeseries.  Angles
 may be in radians or in Units.degrees.  
 ds[Energy,Pitch] or ds[Pitch,Energy] where Pitch is in:
   Units.degrees, Units.radians, or dimensionless and -2*PI to 2*PI.

### Parameters:
ds - a QDataSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=acceptsData&unscoped_q=acceptsData">[search for examples]</a>

***
<a name="doAutorange"></a>
# doAutorange
doAutorange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> tds ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
tds - a QDataSet

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=doAutorange&unscoped_q=doAutorange">[search for examples]</a>

***
<a name="getControl"></a>
# getControl
getControl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getControl&unscoped_q=getControl">[search for examples]</a>

***
<a name="getListIcon"></a>
# getListIcon
getListIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a>



### Returns:
javax.swing.Icon


<a href="https://github.com/autoplot/dev/search?q=getListIcon&unscoped_q=getListIcon">[search for examples]</a>

***
<a name="getOrigin"></a>
# getOrigin
getOrigin(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getOrigin&unscoped_q=getOrigin">[search for examples]</a>

***
<a name="isClockwise"></a>
# isClockwise
isClockwise(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

true if increasing angle corresponds to clockwise when not mirror.

### Returns:
true if increasing angle corresponds to clockwise

<a href="https://github.com/autoplot/dev/search?q=isClockwise&unscoped_q=isClockwise">[search for examples]</a>

***
<a name="isDrawPolarAxes"></a>
# isDrawPolarAxes
isDrawPolarAxes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDrawPolarAxes&unscoped_q=isDrawPolarAxes">[search for examples]</a>

***
<a name="isMirror"></a>
# isMirror
isMirror(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isMirror&unscoped_q=isMirror">[search for examples]</a>

***
<a name="isOriginNorth"></a>
# isOriginNorth
isOriginNorth(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isOriginNorth&unscoped_q=isOriginNorth">[search for examples]</a>

***
<a name="render"></a>
# render
render( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html">java.awt.Graphics2D</a> g1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> xAxis, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a> yAxis ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
g1 - a Graphics2D
<br>xAxis - a DasAxis
<br>yAxis - a DasAxis

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=render&unscoped_q=render">[search for examples]</a>

***
<a name="setClockwise"></a>
# setClockwise
setClockwise( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> clockwise ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

true if increasing angle corresponds to clockwise when not mirror.

### Parameters:
clockwise - true if increasing angle corresponds to clockwise

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setClockwise&unscoped_q=setClockwise">[search for examples]</a>

***
<a name="setColorBar"></a>
# setColorBar
setColorBar( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColorBar.html">org.das2.graph.DasColorBar</a> colorBar ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
colorBar - a DasColorBar

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setColorBar&unscoped_q=setColorBar">[search for examples]</a>

***
<a name="setControl"></a>
# setControl
setControl( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setControl&unscoped_q=setControl">[search for examples]</a>

***
<a name="setDrawPolarAxes"></a>
# setDrawPolarAxes
setDrawPolarAxes( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> drawPolarAxes ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
drawPolarAxes - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDrawPolarAxes&unscoped_q=setDrawPolarAxes">[search for examples]</a>

***
<a name="setMirror"></a>
# setMirror
setMirror( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> mirror ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
mirror - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setMirror&unscoped_q=setMirror">[search for examples]</a>

***
<a name="setOrigin"></a>
# setOrigin
setOrigin( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> origin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
origin - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOrigin&unscoped_q=setOrigin">[search for examples]</a>

***
<a name="setOriginNorth"></a>
# setOriginNorth
setOriginNorth( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> originNorth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
originNorth - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOriginNorth&unscoped_q=setOriginNorth">[search for examples]</a>

