# org.autoplot.jythonsupport.PyQDataSetPyQDataSet wraps a QDataSet to provide Python operator overloading and
 indexing.  For example, the Python plus "+" operator is implemented in the
 method "__add__", and ds[0,:] is implemented in __getitem__ and __setitem__.
 The class PyQDataSetAdapter is responsible for creating the PyQDataSet when
 a QDataSet is brought into the Python interpreter.
PyQDataSet( )


PyQDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds )
Note getDataSet will always provide a writable dataset.

***
<a name="__abs__"></a>
# __abs__
__abs__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__abs__&unscoped_q=__abs__">[search for examples]</a>

***
<a name="__add__"></a>
# __add__
__add__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/PyQDataSet.html">org.autoplot.jythonsupport.PyQDataSet</a>



### Parameters:
arg0 - a PyObject

### Returns:
org.autoplot.jythonsupport.PyQDataSet


<a href="https://github.com/autoplot/dev/search?q=__add__&unscoped_q=__add__">[search for examples]</a>

***
<a name="__and__"></a>
# __and__
__and__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__and__&unscoped_q=__and__">[search for examples]</a>

***
<a name="__coerce_ex__"></a>
# __coerce_ex__
__coerce_ex__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; Object



### Parameters:
arg0 - a PyObject

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=__coerce_ex__&unscoped_q=__coerce_ex__">[search for examples]</a>

***
<a name="__delattr__"></a>
# __delattr__
__delattr__( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> attr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
attr - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=__delattr__&unscoped_q=__delattr__">[search for examples]</a>

***
<a name="__div__"></a>
# __div__
__div__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__div__&unscoped_q=__div__">[search for examples]</a>

***
<a name="__eq__"></a>
# __eq__
__eq__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__eq__&unscoped_q=__eq__">[search for examples]</a>

***
<a name="__findattr__"></a>
# __findattr__
__findattr__( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
name - a String

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__findattr__&unscoped_q=__findattr__">[search for examples]</a>

***
<a name="__float__"></a>
# __float__
__float__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyFloat.html">PyFloat</a>



### Returns:
PyFloat


<a href="https://github.com/autoplot/dev/search?q=__float__&unscoped_q=__float__">[search for examples]</a>

***
<a name="__floordiv__"></a>
# __floordiv__
__floordiv__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__floordiv__&unscoped_q=__floordiv__">[search for examples]</a>

***
<a name="__ge__"></a>
# __ge__
__ge__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__ge__&unscoped_q=__ge__">[search for examples]</a>

***
<a name="__getitem__"></a>
# __getitem__
__getitem__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>

This implements the Python indexing, such as data[4,:,3:5].  Note this
 includes many QDataSet operations: a single index represents a slice, a 
 range like 3:5 is a trim, an array is a sort, and a colon leaves a dimension
 alone.  See http://autoplot.org/developer.python.indexing

 TODO: preserve metadata
 TODO: verify all index types.

### Parameters:
arg0 - various python types http://autoplot.org/developer.python.indexing

### Returns:
element or subset of data.

<a href="https://github.com/autoplot/dev/search?q=__getitem__&unscoped_q=__getitem__">[search for examples]</a>

***
<a name="__gt__"></a>
# __gt__
__gt__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__gt__&unscoped_q=__gt__">[search for examples]</a>

***
<a name="__int__"></a>
# __int__
__int__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__int__&unscoped_q=__int__">[search for examples]</a>

***
<a name="__iter__"></a>
# __iter__
__iter__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__iter__&unscoped_q=__iter__">[search for examples]</a>

***
<a name="__le__"></a>
# __le__
__le__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__le__&unscoped_q=__le__">[search for examples]</a>

***
<a name="__len__"></a>
# __len__
__len__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=__len__&unscoped_q=__len__">[search for examples]</a>

***
<a name="__long__"></a>
# __long__
__long__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyLong.html">PyLong</a>



### Returns:
PyLong


<a href="https://github.com/autoplot/dev/search?q=__long__&unscoped_q=__long__">[search for examples]</a>

***
<a name="__lt__"></a>
# __lt__
__lt__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__lt__&unscoped_q=__lt__">[search for examples]</a>

***
<a name="__mod__"></a>
# __mod__
__mod__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__mod__&unscoped_q=__mod__">[search for examples]</a>

***
<a name="__mul__"></a>
# __mul__
__mul__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__mul__&unscoped_q=__mul__">[search for examples]</a>

***
<a name="__ne__"></a>
# __ne__
__ne__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__ne__&unscoped_q=__ne__">[search for examples]</a>

***
<a name="__neg__"></a>
# __neg__
__neg__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__neg__&unscoped_q=__neg__">[search for examples]</a>

***
<a name="__nonzero__"></a>
# __nonzero__
__nonzero__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=__nonzero__&unscoped_q=__nonzero__">[search for examples]</a>

***
<a name="__or__"></a>
# __or__
__or__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
o - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__or__&unscoped_q=__or__">[search for examples]</a>

***
<a name="__pos__"></a>
# __pos__
__pos__(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__pos__&unscoped_q=__pos__">[search for examples]</a>

***
<a name="__pow__"></a>
# __pow__
__pow__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__pow__&unscoped_q=__pow__">[search for examples]</a>

***
<a name="__radd__"></a>
# __radd__
__radd__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__radd__&unscoped_q=__radd__">[search for examples]</a>

***
<a name="__rdiv__"></a>
# __rdiv__
__rdiv__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rdiv__&unscoped_q=__rdiv__">[search for examples]</a>

***
<a name="__rfloordiv__"></a>
# __rfloordiv__
__rfloordiv__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rfloordiv__&unscoped_q=__rfloordiv__">[search for examples]</a>

***
<a name="__rmod__"></a>
# __rmod__
__rmod__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rmod__&unscoped_q=__rmod__">[search for examples]</a>

***
<a name="__rmul__"></a>
# __rmul__
__rmul__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rmul__&unscoped_q=__rmul__">[search for examples]</a>

***
<a name="__rpow__"></a>
# __rpow__
__rpow__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rpow__&unscoped_q=__rpow__">[search for examples]</a>

***
<a name="__rsub__"></a>
# __rsub__
__rsub__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__rsub__&unscoped_q=__rsub__">[search for examples]</a>

***
<a name="__setattr__"></a>
# __setattr__
__setattr__( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
name - a String
<br>value - a PyObject

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=__setattr__&unscoped_q=__setattr__">[search for examples]</a>

***
<a name="__setitem__"></a>
# __setitem__
__setitem__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Assign the values to the indeces specified.  
 Note, if the value has units and the PyQDataSet does not yet have units, 
 then the units are assigned.
 See http://autoplot.org/developer.python.indexing

### Parameters:
arg0 - the indeces
<br>arg1 - the values to assign

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=__setitem__&unscoped_q=__setitem__">[search for examples]</a>

***
<a name="__sub__"></a>
# __sub__
__sub__( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
arg0 - a PyObject

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=__sub__&unscoped_q=__sub__">[search for examples]</a>

***
<a name="__tojava__"></a>
# __tojava__
__tojava__( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> c ) &rarr; Object

This is what does the magical coersion, see https://sourceforge.net/p/autoplot/bugs/1861/

### Parameters:
c - the class needed.

### Returns:
instance of the class if available.

<a href="https://github.com/autoplot/dev/search?q=__tojava__&unscoped_q=__tojava__">[search for examples]</a>

***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/PyQDataSet.html">org.autoplot.jythonsupport.PyQDataSet</a>



### Parameters:
arg0 - a PyObject

### Returns:
org.autoplot.jythonsupport.PyQDataSet


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

***
<a name="getQDataSet"></a>
# getQDataSet
getQDataSet(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=getQDataSet&unscoped_q=getQDataSet">[search for examples]</a>

***
<a name="getSerialNumber"></a>
# getSerialNumber
getSerialNumber(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the serial number.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getSerialNumber&unscoped_q=getSerialNumber">[search for examples]</a>

***
<a name="invoke"></a>
# invoke
invoke( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a>



### Parameters:
name - a String

### Returns:
PyObject


<a href="https://github.com/autoplot/dev/search?q=invoke&unscoped_q=invoke">[search for examples]</a>

invoke( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a><br>
invoke( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg1, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> arg2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a><br>
invoke( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> args, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> keywords ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a><br>
invoke( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/PyObject.html">PyObject</a><br>
***
<a name="isNumberType"></a>
# isNumberType
isNumberType(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isNumberType&unscoped_q=isNumberType">[search for examples]</a>

***
<a name="putProperty"></a>
# putProperty
putProperty( <a href="https://docs.oracle.com/javase/9/docs/api/PyString.html">PyString</a> prop, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
prop - a PyString
<br>value - a Object

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putProperty&unscoped_q=putProperty">[search for examples]</a>

putProperty( <a href="https://docs.oracle.com/javase/9/docs/api/PyString.html">PyString</a> prop, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="putValue"></a>
# putValue
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
value - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putValue&unscoped_q=putValue">[search for examples]</a>

putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
putValue( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

