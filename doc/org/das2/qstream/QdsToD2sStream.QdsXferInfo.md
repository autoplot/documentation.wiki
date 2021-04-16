# org.das2.qstream.QdsToD2sStream.QdsXferInfoDetermine and hold the information needed to transfer values out of a
 given QDataSet into a byte buffer.  The byte order is always native 
 endian
***
<a name="name"></a>
# name
name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Get a size independent type name

### Returns:
the type with any size information stripped off

<a href="https://github.com/autoplot/dev/search?q=name&unscoped_q=name">[search for examples]</a>

***
<a name="size"></a>
# size
size(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
the size in bytes of each output value

<a href="https://github.com/autoplot/dev/search?q=size&unscoped_q=size">[search for examples]</a>

***
<a name="xSliceBytes"></a>
# xSliceBytes
xSliceBytes( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get the number of bytes needed to hold an x-slice of a single

### Parameters:
i - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=xSliceBytes&unscoped_q=xSliceBytes">[search for examples]</a>

***
<a name="xSliceItems"></a>
# xSliceItems
xSliceItems( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get the number items in a single X-axis slice of this dataset the
 X-axis is synonymous with the QDataSet 0th axis for now.

### Parameters:
i - - The X point at which to get the items

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=xSliceItems&unscoped_q=xSliceItems">[search for examples]</a>

