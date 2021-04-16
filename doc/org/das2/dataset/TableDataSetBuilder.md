# org.das2.dataset.TableDataSetBuilderHandles 1-N planes of table data.

 Update Note:  Historically by default there was an un-named plane, that was always
               present in the builder.  I removed that so that all planes could have a
               name, it probably breaks lots of stuff so extensive tests are needed
               before this change is committed. -cwp 2014-09-22
TableDataSetBuilder( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> xUnits, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> yUnits, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits )
Creates a new instance of TableDataSetBuilder with a default plane
 A single plane with the empty string as it's name is defined.

TableDataSetBuilder( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> xUnits, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> yUnits, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name )
Creates a new instance of TableDataSetBuilder with a named default plane

***
<a name="addPlane"></a>
# addPlane
addPlane( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>zUnits - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPlane&unscoped_q=addPlane">[search for examples]</a>

addPlane( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addProperties"></a>
# addProperties
addProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> map ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
map - a java.util.Map

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addProperties&unscoped_q=addProperties">[search for examples]</a>

***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a> tds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tds - a TableDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object



### Parameters:
name - a String

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getXLength"></a>
# getXLength
getXLength(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getXLength&unscoped_q=getXLength">[search for examples]</a>

***
<a name="getXTag"></a>
# getXTag
getXTag( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getXTag&unscoped_q=getXTag">[search for examples]</a>

***
<a name="insertYScan"></a>
# insertYScan
insertYScan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> z ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
x - a Datum
<br>y - a DatumVector
<br>z - a DatumVector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=insertYScan&unscoped_q=insertYScan">[search for examples]</a>

insertYScan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> y, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> z, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> planeId ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
insertYScan( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> xTag, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> yTags, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a> scans, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> planeIDs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setPlaneProperties"></a>
# setPlaneProperties
setPlaneProperties( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
table - a int
<br>properties - a java.util.Map

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlaneProperties&unscoped_q=setPlaneProperties">[search for examples]</a>

***
<a name="setProperty"></a>
# setProperty
setProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>value - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setProperty&unscoped_q=setProperty">[search for examples]</a>

setProperty( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setXUnits"></a>
# setXUnits
setXUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
units - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setXUnits&unscoped_q=setXUnits">[search for examples]</a>

***
<a name="setYUnits"></a>
# setYUnits
setYUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
units - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setYUnits&unscoped_q=setYUnits">[search for examples]</a>

***
<a name="setZUnits"></a>
# setZUnits
setZUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
units - a Units

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setZUnits&unscoped_q=setZUnits">[search for examples]</a>

setZUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> planeID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="toTableDataSet"></a>
# toTableDataSet
toTableDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/TableDataSet.html">org.das2.dataset.TableDataSet</a>



### Returns:
org.das2.dataset.TableDataSet


<a href="https://github.com/autoplot/dev/search?q=toTableDataSet&unscoped_q=toTableDataSet">[search for examples]</a>

