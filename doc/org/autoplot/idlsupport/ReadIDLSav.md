# org.autoplot.idlsupport.ReadIDLSavRead data from IDL Save Files.  This was written using
 http://www.physics.wisc.edu/~craigm/idl/savefmt/node20.html
 https://cow.physics.wisc.edu/~craigm/idl/savefmt.pdf
 and https://github.com/scipy/scipy/blob/master/scipy/io/idl.py
 for reference, and with no involvement from individuals at
 Harris Geospacial.  No warrenties are implied and this must
 be used at your own risk.
ReadIDLSav( )


***
<a name="isArray"></a>
# isArray
isArray( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the name refers to an array

### Parameters:
in - ByteBuffer for the entire file
<br>name - the variable name

### Returns:
td.isStructure();

<a href="https://github.com/autoplot/dev/search?q=isArray&unscoped_q=isArray">[search for examples]</a>

***
<a name="isStructure"></a>
# isStructure
isStructure( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the name refers to a structure

### Parameters:
in - ByteBuffer for the entire file
<br>name - the variable name

### Returns:
true if the name refers to a structure

<a href="https://github.com/autoplot/dev/search?q=isStructure&unscoped_q=isStructure">[search for examples]</a>

***
<a name="readArrayDataIntoArrayOfArrays"></a>
# readArrayDataIntoArrayOfArrays
readArrayDataIntoArrayOfArrays( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/idlsupport/ReadIDLSav/ArrayData.html">org.autoplot.idlsupport.ReadIDLSav.ArrayData</a> data ) &rarr; Object

read the data into 1-D and 2-D arrays.  This is provided for reference, but 
 can be extended to 3-D and higher arrays, if the need arrises.

### Parameters:
data - a ReadIDLSav.ArrayData

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=readArrayDataIntoArrayOfArrays&unscoped_q=readArrayDataIntoArrayOfArrays">[search for examples]</a>

***
<a name="readFileIntoByteBuffer"></a>
# readFileIntoByteBuffer
readFileIntoByteBuffer( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a>



### Parameters:
f - a File

### Returns:
java.nio.ByteBuffer


<a href="https://github.com/autoplot/dev/search?q=readFileIntoByteBuffer&unscoped_q=readFileIntoByteBuffer">[search for examples]</a>

***
<a name="readStructDesc"></a>
# readStructDesc
readStructDesc( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> rec ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/idlsupport/ReadIDLSav/StructDesc.html">org.autoplot.idlsupport.ReadIDLSav.StructDesc</a>



### Parameters:
rec - a ByteBuffer

### Returns:
org.autoplot.idlsupport.ReadIDLSav.StructDesc


<a href="https://github.com/autoplot/dev/search?q=readStructDesc&unscoped_q=readStructDesc">[search for examples]</a>

***
<a name="readTagDesc"></a>
# readTagDesc
readTagDesc( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/idlsupport/ReadIDLSav/TagDesc.html">org.autoplot.idlsupport.ReadIDLSav.TagDesc</a>

scan through the IDLSav and retrieve information about the array.

### Parameters:
in - the idlsav loaded into a ByteBuffer.
<br>name - the name of the array

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/idlsupport/ReadIDLSav/TagDesc.html">org.autoplot.idlsupport.ReadIDLSav.TagDesc</a>


<a href="https://github.com/autoplot/dev/search?q=readTagDesc&unscoped_q=readTagDesc">[search for examples]</a>

***
<a name="readVar"></a>
# readVar
readVar( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; Object

scan through the IDLSav and return just the one variable.

### Parameters:
in - a ByteBuffer
<br>name - a String

### Returns:
a Object


<a href="https://github.com/autoplot/dev/search?q=readVar&unscoped_q=readVar">[search for examples]</a>

***
<a name="readVarNames"></a>
# readVarNames
readVarNames( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

list the names in the IDLSav file.  This is only the supported
 variable types.

### Parameters:
in - a ByteBuffer

### Returns:
the names found.

<a href="https://github.com/autoplot/dev/search?q=readVarNames&unscoped_q=readVarNames">[search for examples]</a>

***
<a name="readVars"></a>
# readVars
readVars( <a href="https://docs.oracle.com/javase/9/docs/api/java/nio/ByteBuffer.html">java.nio.ByteBuffer</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>



### Parameters:
in - a ByteBuffer

### Returns:
java.util.Map


<a href="https://github.com/autoplot/dev/search?q=readVars&unscoped_q=readVars">[search for examples]</a>

