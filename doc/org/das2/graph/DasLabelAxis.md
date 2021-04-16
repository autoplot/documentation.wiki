# org.das2.graph.DasLabelAxis
DasLabelAxis( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> labels, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation )


DasLabelAxis( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> labels, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation )


***
<a name="createAttachedAxis"></a>
# createAttachedAxis
createAttachedAxis( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasRow.html">org.das2.graph.DasRow</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasColumn.html">org.das2.graph.DasColumn</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a>



### Parameters:
row - a DasRow
<br>column - a DasColumn

### Returns:
org.das2.graph.DasAxis


<a href="https://github.com/autoplot/dev/search?q=createAttachedAxis&unscoped_q=createAttachedAxis">[search for examples]</a>

createAttachedAxis( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> orientation ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis.html">org.das2.graph.DasAxis</a><br>
***
<a name="findTick"></a>
# findTick
findTick( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xDatum, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> direction, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> minor ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
xDatum - a Datum
<br>direction - a double
<br>minor - a boolean

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=findTick&unscoped_q=findTick">[search for examples]</a>

***
<a name="getAffineTransform"></a>
# getAffineTransform
getAffineTransform( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/DasAxis/Memento.html">org.das2.graph.DasAxis.Memento</a> memento, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/AffineTransform.html">java.awt.geom.AffineTransform</a> at ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/geom/AffineTransform.html">java.awt.geom.AffineTransform</a>



### Parameters:
memento - a DasAxis.Memento
<br>at - a AffineTransform

### Returns:
java.awt.geom.AffineTransform


<a href="https://github.com/autoplot/dev/search?q=getAffineTransform&unscoped_q=getAffineTransform">[search for examples]</a>

***
<a name="getInterItemSpace"></a>
# getInterItemSpace
getInterItemSpace(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getInterItemSpace&unscoped_q=getInterItemSpace">[search for examples]</a>

***
<a name="getItemMax"></a>
# getItemMax
getItemMax( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the maximum pixel location  of the bin allocated to the Datum.

### Parameters:
d - a Datum

### Returns:
pixel location of the max.

<a href="https://github.com/autoplot/dev/search?q=getItemMax&unscoped_q=getItemMax">[search for examples]</a>

***
<a name="getItemMin"></a>
# getItemMin
getItemMin( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get the minimum pixel location of the bin allocated to the Datum.

### Parameters:
d - a Datum

### Returns:
pixel location of the min.

<a href="https://github.com/autoplot/dev/search?q=getItemMin&unscoped_q=getItemMin">[search for examples]</a>

***
<a name="getLabelPositions"></a>
# getLabelPositions
getLabelPositions(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int[]


<a href="https://github.com/autoplot/dev/search?q=getLabelPositions&unscoped_q=getLabelPositions">[search for examples]</a>

***
<a name="getOutsidePadding"></a>
# getOutsidePadding
getOutsidePadding(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Getter for property outsidePadding.

### Returns:
Value of property outsidePadding.

<a href="https://github.com/autoplot/dev/search?q=getOutsidePadding&unscoped_q=getOutsidePadding">[search for examples]</a>

***
<a name="getTickV"></a>
# getTickV
getTickV(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/TickVDescriptor.html">org.das2.graph.TickVDescriptor</a>



### Returns:
org.das2.graph.TickVDescriptor


<a href="https://github.com/autoplot/dev/search?q=getTickV&unscoped_q=getTickV">[search for examples]</a>

***
<a name="invTransform"></a>
# invTransform
invTransform( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
d - a double

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=invTransform&unscoped_q=invTransform">[search for examples]</a>

***
<a name="isFloppyItemSpacing"></a>
# isFloppyItemSpacing
isFloppyItemSpacing(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property floppyltemSpacing.

### Returns:
Value of property floppyltemSpacing.

<a href="https://github.com/autoplot/dev/search?q=isFloppyItemSpacing&unscoped_q=isFloppyItemSpacing">[search for examples]</a>

***
<a name="setFloppyItemSpacing"></a>
# setFloppyItemSpacing
setFloppyItemSpacing( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> floppyItemSpacing ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property floppyltemSpacing.

### Parameters:
floppyItemSpacing - New value of property floppyltemSpacing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFloppyItemSpacing&unscoped_q=setFloppyItemSpacing">[search for examples]</a>

***
<a name="setLabelFormatter"></a>
# setLabelFormatter
setLabelFormatter( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/format/DatumFormatter.html">org.das2.datum.format.DatumFormatter</a> df ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

vg1pws needed a way to explicitly set this.

### Parameters:
df - a DatumFormatter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLabelFormatter&unscoped_q=setLabelFormatter">[search for examples]</a>

***
<a name="setOutsidePadding"></a>
# setOutsidePadding
setOutsidePadding( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> outsidePadding ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property outsidePadding.

### Parameters:
outsidePadding - New value of property outsidePadding.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setOutsidePadding&unscoped_q=setOutsidePadding">[search for examples]</a>

***
<a name="transform"></a>
# transform
transform( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
value - a double
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=transform&unscoped_q=transform">[search for examples]</a>

***
<a name="update"></a>
# update
update( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/graph/event/DasUpdateEvent.html">org.das2.graph.event.DasUpdateEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a DasUpdateEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=update&unscoped_q=update">[search for examples]</a>

***
<a name="updateTickV"></a>
# updateTickV
updateTickV(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updateTickV&unscoped_q=updateTickV">[search for examples]</a>

