# org.das2.event.CutoffMouseModule
CutoffMouseModule( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetConsumer.html">org.das2.dataset.DataSetConsumer</a> consumer )


***
<a name="addDataSetUpdateListener"></a>
# addDataSetUpdateListener
addDataSetUpdateListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetUpdateListener.html">org.das2.dataset.DataSetUpdateListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a DataSetUpdateListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addDataSetUpdateListener&unscoped_q=addDataSetUpdateListener">[search for examples]</a>

***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Registers PropertyChangeListener to receive events.

### Parameters:
listener - The listener to register.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="cutoff"></a>
# cutoff
cutoff( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> slopeMin, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nave, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> mult, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> levelMin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

slopeMin in the y units of ds.
 levelMin in the y units of ds.
 mult=-1 high cutoff, =1 low cutoff

### Parameters:
ds - a QDataSet
<br>slopeMin - a Datum
<br>nave - a int
<br>mult - a int
<br>levelMin - a Datum

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=cutoff&unscoped_q=cutoff">[search for examples]</a>

***
<a name="getLevelMin"></a>
# getLevelMin
getLevelMin(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Getter for property levelMin.

### Returns:
Value of property levelMin.

<a href="https://github.com/autoplot/dev/search?q=getLevelMin&unscoped_q=getLevelMin">[search for examples]</a>

***
<a name="getNave"></a>
# getNave
getNave(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Getter for property nave.

### Returns:
Value of property nave.

<a href="https://github.com/autoplot/dev/search?q=getNave&unscoped_q=getNave">[search for examples]</a>

***
<a name="getSlicer"></a>
# getSlicer
getSlicer( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasPlot.html">org.das2.graph.DasPlot</a> plot, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSetConsumer.html">org.das2.dataset.TableDataSetConsumer</a> consumer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/event/DataPointSelectionListener.html">org.das2.event.DataPointSelectionListener</a>



### Parameters:
plot - a DasPlot
<br>consumer - a TableDataSetConsumer

### Returns:
org.das2.event.DataPointSelectionListener


<a href="https://github.com/autoplot/dev/search?q=getSlicer&unscoped_q=getSlicer">[search for examples]</a>

***
<a name="getSlopeMin"></a>
# getSlopeMin
getSlopeMin(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

Getter for property slopeMin.

### Returns:
Value of property slopeMin.

<a href="https://github.com/autoplot/dev/search?q=getSlopeMin&unscoped_q=getSlopeMin">[search for examples]</a>

***
<a name="getXResolution"></a>
# getXResolution
getXResolution(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getXResolution&unscoped_q=getXResolution">[search for examples]</a>

***
<a name="isLowCutoff"></a>
# isLowCutoff
isLowCutoff(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property lowCutoff.

### Returns:
Value of property lowCutoff.

<a href="https://github.com/autoplot/dev/search?q=isLowCutoff&unscoped_q=isLowCutoff">[search for examples]</a>

***
<a name="removeDataSetUpdateListener"></a>
# removeDataSetUpdateListener
removeDataSetUpdateListener( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetUpdateListener.html">org.das2.dataset.DataSetUpdateListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a DataSetUpdateListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeDataSetUpdateListener&unscoped_q=removeDataSetUpdateListener">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes PropertyChangeListener from the list of listeners.

### Parameters:
listener - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="setLevelMin"></a>
# setLevelMin
setLevelMin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> levelMin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property levelMin.

### Parameters:
levelMin - New value of property levelMin.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLevelMin&unscoped_q=setLevelMin">[search for examples]</a>

***
<a name="setLowCutoff"></a>
# setLowCutoff
setLowCutoff( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> lowCutoff ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property lowCutoff.

### Parameters:
lowCutoff - New value of property lowCutoff.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLowCutoff&unscoped_q=setLowCutoff">[search for examples]</a>

***
<a name="setNave"></a>
# setNave
setNave( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> nave ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property nave.

### Parameters:
nave - New value of property nave.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setNave&unscoped_q=setNave">[search for examples]</a>

***
<a name="setSlopeMin"></a>
# setSlopeMin
setSlopeMin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> slopeMin ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property slopeMin.

### Parameters:
slopeMin - New value of property slopeMin.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSlopeMin&unscoped_q=setSlopeMin">[search for examples]</a>

***
<a name="setXResolution"></a>
# setXResolution
setXResolution( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xResolution ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
xResolution - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setXResolution&unscoped_q=setXResolution">[search for examples]</a>

