# org.autoplot.dods.DodsAdapter
DodsAdapter( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> source, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> variable )
Creates a new instance of DodsAdapter

***
<a name="getAddOffset"></a>
# getAddOffset
getAddOffset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Getter for property addOffset.

### Returns:
Value of property addOffset.

<a href="https://github.com/autoplot/dev/search?q=getAddOffset&unscoped_q=getAddOffset">[search for examples]</a>

***
<a name="getConstraint"></a>
# getConstraint
getConstraint(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the constraint, such as "?sst[0:100:1811][0:10:35][0:10:71]"

### Returns:
the constraint

<a href="https://github.com/autoplot/dev/search?q=getConstraint&unscoped_q=getConstraint">[search for examples]</a>

***
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> attributes ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

This is the code that converts the OpenDAP structures and data types into QDataSet

### Parameters:
attributes - a java.util.Map

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

***
<a name="getDepend0Name"></a>
# getDepend0Name
getDepend0Name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property depend0Name.

### Returns:
Value of property depend0Name.

<a href="https://github.com/autoplot/dev/search?q=getDepend0Name&unscoped_q=getDepend0Name">[search for examples]</a>

***
<a name="getDepend1Name"></a>
# getDepend1Name
getDepend1Name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Getter for property depend1Name.

### Returns:
Value of property depend1Name.

<a href="https://github.com/autoplot/dev/search?q=getDepend1Name&unscoped_q=getDepend1Name">[search for examples]</a>

***
<a name="getDependName"></a>
# getDependName
getDependName( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Indexed getter for property dependName.

### Parameters:
index - Index of the property.

### Returns:
Value of the property at <CODE>index</CODE>.

<a href="https://github.com/autoplot/dev/search?q=getDependName&unscoped_q=getDependName">[search for examples]</a>

***
<a name="getDimProperties"></a>
# getDimProperties
getDimProperties( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/HashMap.html">java.util.HashMap</a>



### Parameters:
i - a int

### Returns:
java.util.HashMap


<a href="https://github.com/autoplot/dev/search?q=getDimProperties&unscoped_q=getDimProperties">[search for examples]</a>

***
<a name="getDimUnits"></a>
# getDimUnits
getDimUnits( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>

Indexed getter for property dimUnits, which specifies the units of a dimension tag.

### Parameters:
index - Index of the property.

### Returns:
Value of the property at <CODE>index</CODE>.

<a href="https://github.com/autoplot/dev/search?q=getDimUnits&unscoped_q=getDimUnits">[search for examples]</a>

***
<a name="getScaleFactor"></a>
# getScaleFactor
getScaleFactor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Getter for property scaleFactor.

### Returns:
Value of property scaleFactor.

<a href="https://github.com/autoplot/dev/search?q=getScaleFactor&unscoped_q=getScaleFactor">[search for examples]</a>

***
<a name="getSource"></a>
# getSource
getSource(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>



### Returns:
java.net.URL


<a href="https://github.com/autoplot/dev/search?q=getSource&unscoped_q=getSource">[search for examples]</a>

***
<a name="getUnits"></a>
# getUnits
getUnits(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a>

Getter for property units.

### Returns:
Value of property units.

<a href="https://github.com/autoplot/dev/search?q=getUnits&unscoped_q=getUnits">[search for examples]</a>

***
<a name="getVariable"></a>
# getVariable
getVariable(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the variable, such as "sst"

### Returns:
the variable

<a href="https://github.com/autoplot/dev/search?q=getVariable&unscoped_q=getVariable">[search for examples]</a>

***
<a name="loadDataset"></a>
# loadDataset
loadDataset( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> attr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Load the dataset.

### Parameters:
mon - progress monitor
<br>attr - look for hints in attr about the length of the load.  Virbo/TSDS put a recCount for sequences.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=loadDataset&unscoped_q=loadDataset">[search for examples]</a>

***
<a name="putAllProperties"></a>
# putAllProperties
putAllProperties( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
p - a java.util.Map

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putAllProperties&unscoped_q=putAllProperties">[search for examples]</a>

***
<a name="setAddOffset"></a>
# setAddOffset
setAddOffset( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> addOffset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property addOffset.

### Parameters:
addOffset - New value of property addOffset.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAddOffset&unscoped_q=setAddOffset">[search for examples]</a>

***
<a name="setConstraint"></a>
# setConstraint
setConstraint( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
c - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setConstraint&unscoped_q=setConstraint">[search for examples]</a>

***
<a name="setDepend0Name"></a>
# setDepend0Name
setDepend0Name( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> depend0Name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property depend0Name.

### Parameters:
depend0Name - New value of property depend0Name.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDepend0Name&unscoped_q=setDepend0Name">[search for examples]</a>

***
<a name="setDepend1Name"></a>
# setDepend1Name
setDepend1Name( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> depend1Name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property depend1Name.

### Parameters:
depend1Name - New value of property depend1Name.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDepend1Name&unscoped_q=setDepend1Name">[search for examples]</a>

***
<a name="setDependName"></a>
# setDependName
setDependName( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dependName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Indexed setter for property dependName.

### Parameters:
index - Index of the property.
<br>dependName - New value of the property at <CODE>index</CODE>.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDependName&unscoped_q=setDependName">[search for examples]</a>

***
<a name="setDimProperties"></a>
# setDimProperties
setDimProperties( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> dim, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dim - a int
<br>p - a java.util.Map

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDimProperties&unscoped_q=setDimProperties">[search for examples]</a>

***
<a name="setDimUnits"></a>
# setDimUnits
setDimUnits( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> dimUnits ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Specifies the units of a dimension tag.

### Parameters:
index - Index of the property.
<br>dimUnits - New value of the property at <CODE>index</CODE>.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDimUnits&unscoped_q=setDimUnits">[search for examples]</a>

***
<a name="setScaleFactor"></a>
# setScaleFactor
setScaleFactor( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> scaleFactor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property scaleFactor.

### Parameters:
scaleFactor - New value of property scaleFactor.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setScaleFactor&unscoped_q=setScaleFactor">[search for examples]</a>

***
<a name="setUnits"></a>
# setUnits
setUnits( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> units ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property units.

### Parameters:
units - New value of property units.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUnits&unscoped_q=setUnits">[search for examples]</a>

***
<a name="setValidRange"></a>
# setValidRange
setValidRange( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
min - a double
<br>max - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setValidRange&unscoped_q=setValidRange">[search for examples]</a>

