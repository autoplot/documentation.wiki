# org.das2.dataset.DefaultTableDataSet
DefaultTableDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xTags, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> xUnits, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> yTags, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> yUnits, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> zValues, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> zValuesMap, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> zUnitsMap, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties )
Creates a new instance of DefaultTableDataSet for tables where the
 table geometry changes, and the DataSet contains multiple planes.

DefaultTableDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xTags, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> xUnits, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> yTags, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> yUnits, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> zValues, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> zUnits, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> properties )
Creates a DefaultTableDataSet when the table geometry changes.

***
<a name="createSimple"></a>
# createSimple
createSimple( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> xTags, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> yTags, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> zValues ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DefaultTableDataSet.html">org.das2.dataset.DefaultTableDataSet</a>



### Parameters:
xTags - a double[]
<br>yTags - a double[]
<br>zValues - a double[][]

### Returns:
org.das2.dataset.DefaultTableDataSet


<a href="https://github.com/autoplot/dev/search?q=createSimple&unscoped_q=createSimple">[search for examples]</a>

***
<a name="dump"></a>
# dump
dump( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/PrintStream.html">java.io.PrintStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a PrintStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dump&unscoped_q=dump">[search for examples]</a>

***
<a name="getDatum"></a>
# getDatum
getDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
i - a int
<br>j - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getDatum&unscoped_q=getDatum">[search for examples]</a>

***
<a name="getDouble"></a>
# getDouble
getDouble( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int
<br>j - a int
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getDouble&unscoped_q=getDouble">[search for examples]</a>

***
<a name="getDoubleScan"></a>
# getDoubleScan
getDoubleScan( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i - a int
<br>units - a Units

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=getDoubleScan&unscoped_q=getDoubleScan">[search for examples]</a>

***
<a name="getInt"></a>
# getInt
getInt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
i - a int
<br>j - a int
<br>units - a Units

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getInt&unscoped_q=getInt">[search for examples]</a>

***
<a name="getPlanarView"></a>
# getPlanarView
getPlanarView( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> planeID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
planeID - a String

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=getPlanarView&unscoped_q=getPlanarView">[search for examples]</a>

***
<a name="getPlaneIds"></a>
# getPlaneIds
getPlaneIds(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=getPlaneIds&unscoped_q=getPlaneIds">[search for examples]</a>

***
<a name="getScan"></a>
# getScan
getScan( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
i - a int

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getScan&unscoped_q=getScan">[search for examples]</a>

***
<a name="getYLength"></a>
# getYLength
getYLength( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getYLength&unscoped_q=getYLength">[search for examples]</a>

***
<a name="getYTagDatum"></a>
# getYTagDatum
getYTagDatum( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Parameters:
table - a int
<br>j - a int

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getYTagDatum&unscoped_q=getYTagDatum">[search for examples]</a>

***
<a name="getYTagDouble"></a>
# getYTagDouble
getYTagDouble( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
table - a int
<br>j - a int
<br>units - a Units

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getYTagDouble&unscoped_q=getYTagDouble">[search for examples]</a>

***
<a name="getYTagInt"></a>
# getYTagInt
getYTagInt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a int
<br>j - a int
<br>units - a Units

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getYTagInt&unscoped_q=getYTagInt">[search for examples]</a>

***
<a name="getYTags"></a>
# getYTags
getYTags( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/DatumVector.html">org.das2.datum.DatumVector</a>



### Parameters:
table - a int

### Returns:
org.das2.datum.DatumVector


<a href="https://github.com/autoplot/dev/search?q=getYTags&unscoped_q=getYTags">[search for examples]</a>

***
<a name="printDebugInfo"></a>
# printDebugInfo
printDebugInfo( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/PrintStream.html">java.io.PrintStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
out - a PrintStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=printDebugInfo&unscoped_q=printDebugInfo">[search for examples]</a>

***
<a name="tableCount"></a>
# tableCount
tableCount(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=tableCount&unscoped_q=tableCount">[search for examples]</a>

***
<a name="tableEnd"></a>
# tableEnd
tableEnd( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=tableEnd&unscoped_q=tableEnd">[search for examples]</a>

***
<a name="tableOfIndex"></a>
# tableOfIndex
tableOfIndex( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
i - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=tableOfIndex&unscoped_q=tableOfIndex">[search for examples]</a>

***
<a name="tableStart"></a>
# tableStart
tableStart( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> table ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
table - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=tableStart&unscoped_q=tableStart">[search for examples]</a>

***
<a name="toQDataSet"></a>
# toQDataSet
toQDataSet(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/AbstractDataSet.html">org.das2.qds.AbstractDataSet</a>

this is a highly-interleaved table, and if we sort it out and create a 
 optimal QDataSet, it's better.

### Returns:
a QDataSet version of the data

<a href="https://github.com/autoplot/dev/search?q=toQDataSet&unscoped_q=toQDataSet">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

